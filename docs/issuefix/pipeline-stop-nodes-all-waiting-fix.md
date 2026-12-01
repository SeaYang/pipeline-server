# 流水线手动终止后节点状态短暂全部变为 Waiting 排查与修复

> 问题：执行详情页（`/pipeline/execute-detail/{name}`）流水线处于 Running 时手动点击「终止」，
> 页面上**所有节点**状态瞬间变为 `Waiting`（包括前面已经执行成功的节点），几秒后才恢复为
> 真实状态（Succeeded / Failed）。该现象非必现，但多次出现。

## 1. 背景

执行详情页的数据来源是 SSE：前端建立 `GET /pipeline-run/sse?pipelineRunName=...` 连接，
后端 `PipelineRunSseService#pushLoop` 每 5s 轮询一次 DB，当 `pipeline_run.revision` 变化时
组装 `PipelineRunDetailDTO` 推送 `detail` 事件，无变化时发心跳。

前端 DAG 渲染逻辑（`workflowFlow.ts#buildTaskNodes`）：

- 节点**全集**来自 `status.storedWorkflowTemplateSpec`（模板 DAG 定义，固定不变）；
- 每个节点的**状态**从 `status.nodes` 里按 taskName 查运行实例，**查不到则显示自定义的 `Waiting`**：

```ts
phase: runtime?.phase ?? WAITING_PHASE
```

因此「所有节点变 Waiting」的直接含义是：某次推送的 `workflowDetail.status.nodes` 为**空**。

后端组装 `workflowDetail` 有两条路径（`PipelineRunSseService#buildDetailDTO`）：

| DB 状态 | 数据源 | 说明 |
| --- | --- | --- |
| 非终态 | `pipeline_run_snapshot.detail` | 异步同步线程持续刷新的 Argo 原始 Workflow，`status.nodes` 完整 |
| 终态（Succeeded / Cancelled） | `pipeline_task_run` 表 | 由 `buildTerminalWorkflowDetail` 组装，`nodes` 来自 task_run 记录 |

## 2. 现象

1. 流水线 Running 中，前几个节点已 Succeeded，后续节点 Running / Waiting；
2. 点击「终止」→ 确认；
3. 页面瞬间**所有节点**（包括已成功的）变为 `Waiting`，顶部状态变「已取消」；
4. 几秒后（或手动刷新后）恢复为真实状态：前面 Succeeded，后面 Failed / 未执行。

## 3. 排查过程

### 3.1 定位 Waiting 的来源

`Waiting` 不是 Argo 原生 phase，是前端在 `status.nodes` 里找不到运行实例时的兜底值。
所以问题等价于「后端某次推送的 `status.nodes` 为空」。

### 3.2 梳理终止流程的写入时序

`PipelineRunServiceImpl#stop` 的关键步骤：

```java
// 3) Argo 未终态则 terminate
argoWorkflowAgent.terminateWorkflow(...);
// 4) 平台直接置 Cancelled  ← 同步写 DB，status 变终态，revision +1
update.setStatus(CANCELLED);
pipelineRunRepository.updateForSync(update);
// 5) 终态处理：等 Argo 稳定 + 落地 task_run  ← 异步耗时 0~30s
pipelineRunSyncService.handleTerminal(id);
```

`handleTerminal` 内部 `waitForArgoStable` 轮询等待 Argo 把 workflow 推到稳定态
（`terminate` 是异步操作），**最多等 30s**，然后才 `landTaskRuns` 把节点写入 `pipeline_task_run`。

### 3.3 还原竞态时间线

| 时间 | DB status | pipeline_task_run | SSE 推送内容 |
| --- | --- | --- | --- |
| t0 点击终止 | Running | 空（运行中不落地） | snapshot 路径，nodes 正常 |
| t1 第 4 步完成 | **Cancelled** | **仍为空** | revision 变了 → 走终态路径 → **nodes = {}** → **全部 Waiting** |
| t2 handleTerminal 落地 | Cancelled | 正常数据 | revision **未再变** → 只发心跳，**不推修正数据** |
| t3 用户刷新 / 重连 | Cancelled | 正常数据 | 新连接首次强制推送 → 恢复正常 |

### 3.4 为什么非必现

竞态是否命中取决于 SSE 轮询与 `handleTerminal` 耗时的相对时序：

- `waitForArgoStable` 至少等一个 Argo 同步周期，`fetchPodLogBestEffort` 抓 Pod 日志也耗时；
  Argo 响应慢 / Pod 多时窗口期拉长到数秒，SSE 5s 轮询正好撞上就触发；
- Argo 响应快时窗口期极短，SSE 下一次轮询时 task_run 已落地，看不到异常。

### 3.5 为什么恢复要等几秒而不是立刻

即使 t2 落地了 task_run，`handleTerminal` **不更新 revision**（只有 `applyWorkflow` 走
`updateForSync` 才自增）。SSE `pushLoop` 只在 `revisionChanged` 时推 `detail`，否则发心跳。
所以 t2 之后 SSE 不会主动推送修正数据，页面一直停在「全 Waiting」，直到连接重建
（手动刷新 / EventSource 自动重连）——恢复的触发点是**连接重建**，不是数据就绪。

## 4. 根因

**终态数据的「状态」与「内容」不是原子更新的**：

1. `stop()` 第 4 步先把 `pipeline_run.status` 置为 Cancelled（终态），第 5 步才异步落地 `pipeline_task_run`；
   中间窗口期内 SSE 查到终态，走 `buildTerminalWorkflowDetail` 从空的 task_run 组装出空 `status.nodes`，
   前端渲染为全部 Waiting。
2. `handleTerminal` 落地 task_run 后不 bump revision，SSE 没有触发条件主动推送修正数据，
   导致错误画面持续到下一次连接重建。

## 5. 解决方案

两处改动，分别解决「推错」和「不纠正」。

### 5.1 SSE 终态组装：task_run 为空时回退到 snapshot

`PipelineRunSseService#buildDetailDTO` 终态分支，组装后检查 `status.nodes` 是否为空，
为空则回退到 snapshot（最后一次 Argo 同步数据，节点状态真实），并用平台真实终态覆盖
snapshot 里的 Argo phase（stop 场景下 Argo 是 Failed，平台是 Cancelled）：

```java
if (terminal) {
    workflowDetail = buildTerminalWorkflowDetail(run, version);
    // 兜底：平台置终态（stop）先改 status 再异步落地 task_run，存在短暂窗口期 task_run 仍为空。
    // 此时组装出的 status.nodes 为空，前端会把所有节点渲染成 Waiting，故回退到 snapshot
    if (workflowDetail == null || isEmptyNodes(workflowDetail)) {
        JsonNode snapshotDetail = buildSnapshotWorkflowDetail(run.getId(), version);
        if (snapshotDetail != null) {
            JsonNode snapshotStatus = snapshotDetail.get("status");
            if (snapshotStatus instanceof ObjectNode) {
                ((ObjectNode) snapshotStatus).put("phase", run.getStatus());
            }
            workflowDetail = snapshotDetail;
        }
    }
}
```

效果：窗口期内 SSE 推的是最后一份 Argo 快照，节点状态正确（已成功的仍 Succeeded），
不再出现「全 Waiting」。

### 5.2 handleTerminal：落地后刷新 revision，触发 SSE 主动推送

`PipelineRunSyncServiceImpl#handleTerminal` 在事务内落地 task_run 后再 `updateForSync`
一次（只带 id + revision，所有业务字段为 null），复用其**乐观锁语义**纯 bump revision：

```java
new TransactionTemplate(transactionManager).executeWithoutResult(status -> {
    upsertSnapshot(pipelineRunId, workflow);
    landTaskRuns(pipelineRunId, workflow);
    PipelineRun bump = new PipelineRun();
    bump.setId(pipelineRunId);
    bump.setRevision(run.getRevision());
    int bumped = pipelineRunRepository.updateForSync(bump);
    if (bumped != 1) {
        log.info("终态落地后 revision 刷新未命中（已被其它写入刷新）, ...");
    }
});
```

为什么复用 `updateForSync` 而不是新写一条无条件 `revision + 1` 的 SQL：

- `updateForSync` 的 `WHERE revision = #{run.revision}` 是乐观锁，业务字段全为 null 时
  `<set>` 内只剩 `revision = revision + 1`，SQL 合法，语义等价于「仅自增 revision」；
- 保留 `WHERE revision` 校验可以**感知并发写入**：若 30s 等待期间 revision 已被其它写入
  （如 `applyWorkflow` 同步线程）改变，`rows = 0`，此处打日志而不重试——因为对方写入
  本身已刷新 revision，SSE 会由那次变更触发推送，数据同样正确；
- 无条件自增的 SQL 会掩盖并发冲突，且让 revision 失去「每次写入必对应一次数据变更」的语义。

> 说明：`handleTerminal` 开头 `selectById` 重新查库，此时 `stop()` 第 4 步已完成，
> `run.getRevision()` 是当前值，乐观锁可以命中。bump 放在同一事务内保证「落地 + 刷新」原子。

### 5.3 为什么两处都要改

- 只改 5.1：窗口期不推错数据，但落地后 SSE 仍不会主动推（revision 没变），
  前端停留在 snapshot（Argo phase 已被覆盖为 Cancelled，节点状态正确），
  直到下次连接重建才切到 task_run 数据。视觉上无问题，但数据源不是终态权威源。
- 只改 5.2：落地后会推正确数据，但窗口期内那一次推送仍然是「全 Waiting」，闪一下再恢复。
- 两者结合：窗口期推 snapshot 兜底，落地后立刻推权威数据，全程无错误画面。

## 6. 验证

编译通过：

```
mvn -pl pipeline-server-service -am compile
```

手工验证步骤（需 Argo 环境）：

1. 触发一条多节点流水线，等前几个节点 Succeeded；
2. 打开执行详情页保持 SSE 连接，点击「终止」；
3. 观察：已成功的节点应**保持 Succeeded**，后续节点变为 Failed / 未执行，
   不应出现「全部 Waiting」闪动；
4. 等待 ≤5s，SSE 应自动推送一次修正数据（可看后端日志 `SSE 推送任务结束（终态）`）；
5. 手动刷新页面，节点状态与第 4 步一致。

## 7. 要点小结

- 前端的 `Waiting` 是「运行实例不存在」的兜底值，不是 Argo phase；「全 Waiting」= 后端推了空 `status.nodes`。
- 平台扩展终态（Cancelled）由 `stop()` **同步**写入 DB，而节点数据（task_run）由 `handleTerminal`
  **异步**落地，两者之间有窗口期；SSE 以 DB status 作为「数据就绪」的判据是错误的。
- 修复原则：**数据源切换（snapshot → task_run）必须以数据实际就绪为准，而非状态字段**；
  同时任何落地动作都应刷新 revision，让 SSE 有明确的推送触发点。
- 排查这类「状态对、数据错」的问题，先画清楚每个写入步骤的时序，再找 SSE / 轮询读取落在哪个区间。

## 8. 涉及文件

| 文件 | 说明 |
| --- | --- |
| `pipeline-server-service/.../service/sse/PipelineRunSseService.java` | `buildDetailDTO`：终态 task_run 为空时回退 snapshot（本次修复 5.1） |
| `pipeline-server-service/.../service/impl/PipelineRunSyncServiceImpl.java` | `handleTerminal`：落地后刷新 revision（本次修复 5.2） |
| `pipeline-server-service/.../service/impl/PipelineRunServiceImpl.java` | `stop`：先置终态再异步落地，窗口期来源（未改动，理解时序需要） |
| `pipeline-frontend/src/utils/workflowFlow.ts` | `buildTaskNodes`：`runtime?.phase ?? WAITING_PHASE` 兜底逻辑（未改动） |
