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

**终态数据的「状态」与「内容」不是原子更新的，且两套数据源对「未执行节点」的语义不一致**：

1. `stop()` 第 4 步先把 `pipeline_run.status` 置为 Cancelled（终态），第 5 步才异步落地 `pipeline_task_run`；
   中间窗口期内 SSE 查到终态，走 `buildTerminalWorkflowDetail` 从空的 task_run 组装出空 `status.nodes`，
   前端渲染为全部 Waiting。
2. `handleTerminal` 落地 task_run 后不 bump revision，SSE 没有触发条件主动推送修正数据，
   导致错误画面持续到下一次连接重建。
3. `landTaskRuns` 只落地已产生 Pod 的节点，Argo 为未调度节点创建的 `Omitted` 节点**不入库**；
   而非终态推送用的 snapshot 里是有的。终态从 snapshot 切到 task_run 后 Omitted 丢失，
   前端按「无运行实例」兜底成 Waiting。snapshot 又会被清理，不能作为终态数据源。

## 5. 解决方案

三处改动，分别解决「推错」「不纠正」「Omitted 丢失」。

### 5.0 第一版方案的回归（Omitted 变 Waiting）

第一版只做了两件事：终态 task_run 为空时**回退 snapshot** + 落地后 bump revision。
上线后出现新现象：终止后**短暂显示 Omitted，几秒后变成 Waiting**。

原因是两套数据源语义不同：

| 数据源 | Omitted 节点 | 持久性 |
| --- | --- | --- |
| `snapshot`（Argo 原始 Workflow） | ✅ 有（Argo 为未调度节点创建 `phase=Omitted` 的 Pod 节点） | ❌ 会被清理 |
| `pipeline_task_run`（`landTaskRuns` 落地） | ❌ 没有（只落已产生 Pod 的节点，Omitted 不入库） | ✅ 持久 + 带日志 |

窗口期回退 snapshot 时 Omitted 是对的；落地后 bump revision → SSE 切到 task_run 权威数据
→ Omitted 节点查不到 → 前端按「无运行实例」渲染为 Waiting。**回退 snapshot 本身也是在
依赖一个会被清理的数据源**，治标不治本。

正确做法：终态展示需要的是「task_run 的持久性 + Omitted 的完整性」，
应在组装 task_run 数据时**按模板 DAG 补齐 Omitted**，彻底不依赖 snapshot。

### 5.1 终态组装：按模板 DAG 补 Omitted，不依赖 snapshot

`PipelineRunSseService#buildTerminalWorkflowDetail`：组装完 task_run 节点后，遍历
**入口模板**的 `dag.tasks`（与前端 `workflowFlow#getEntrypointTasks` 取数逻辑一致），
凡是 task_run 里没有对应 `taskCode` 的，补一个 `phase=Omitted` 的 Pod 节点：

```java
int omitted = 0;
for (String taskName : listEntrypointDagTaskNames(tplSpec)) {
    if (!nodes.has(taskName)) {
        ObjectNode node = nodes.putObject(taskName);
        node.put("id", taskName);
        node.put("name", run.getName() + "." + taskName);
        node.put("displayName", taskName);
        node.put("type", "Pod");
        node.put("phase", PipelineTaskRunStatusEnum.OMITTED.getCode());
        omitted++;
    }
}
```

DAG 骨架来自 `pipeline_template_version.templateDetail`（随版本持久化，不受 snapshot 清理影响）。
终态分支**不再读取 snapshot**。

### 5.2 pushLoop：终态但未落地时不推 DTO，等落地再推

补 Omitted 有一个前提：task_run 必须已落地。窗口期 task_run 为空时若按 DAG 补 Omitted，
会把**已成功的节点也误标为 Omitted**——所以不能靠 5.1 处理窗口期。

而窗口期又**不能推送任何终态 DTO**，因为前后端都把「收到终态」当作结束信号：

- 前端 `TERMINAL_PHASES.has(dto.status)` → `closeSse()`；
- 后端 `pushLoop` `terminal → break`。

一旦窗口期推了一个不完整的终态 DTO，连接双向关闭，落地后再推也无人接收。

`PipelineRunSseService#pushLoop` 增加就绪判定：

```java
boolean terminalNotReady = false;
if (terminal && !isTaskRunLanded(run)) {
    if (terminalFirstSeenAt < 0) terminalFirstSeenAt = System.currentTimeMillis();
    if (System.currentTimeMillis() - terminalFirstSeenAt < terminalReadyMaxWaitMillis) {
        terminalNotReady = true;   // 只发心跳，不记录 lastRevision，不 break
    } else {
        log.warn("终态数据就绪等待超时（{}ms），强制推送", ...);
    }
}
if (terminalNotReady) {
    sendOk = sendHeartbeat(emitter);
} else if (revisionChanged || lastRevision == -1) {
    ...  // 正常组装并推送
    lastRevision = ...;
}
...
if (terminal && !terminalNotReady) break;   // 只在推送过完整数据后结束
```

- `isTaskRunLanded(run)`：`pipeline_task_run` 有记录即视为落地完成；
- 未就绪时不记录 `lastRevision`，这样落地后 5.3 的 revision bump 能触发推送；
- 60s 兜底强制推送，避免 task_run 极端为空（如所有节点都未调度）时永久等待。

效果：窗口期内前端保持上一帧（Running 时的节点画面，节点状态正确），落地后收到
一次性完整的终态数据，全程不会出现错误画面，也不会断连。

### 5.3 handleTerminal：落地后刷新 revision，触发 SSE 主动推送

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

### 5.4 前端：状态标签优先取 DTO 顶层 status

`PipelineDetail.vue#currentPhase` 原为 `detail.status.phase ?? runDto.status`。
窗口期 `workflowDetail` 不更新时 `detail` 停在 Running 帧，标签会滞后；
改为优先取 `runDto.status`（平台权威状态），与 SSE 终态判断 `TERMINAL_PHASES.has(dto.status)` 对齐。

### 5.5 三处如何配合

| 阶段 | 数据源 | 节点画面 | 触发 |
| --- | --- | --- | --- |
| 终止前 | snapshot（Argo 实时） | 实时 | revision 变化 |
| 终止后、落地前（窗口期） | 不推送 | 保持上一帧 | 心跳 |
| 落地后 | task_run + DAG 补 Omitted | 完整终态 | 5.3 bump revision → 下一轮推送 → 关闭连接 |

## 6. 验证

编译通过：

```
mvn -pl pipeline-server-service -am compile      # 后端
npm run type-check                               # 前端
```

手工验证步骤（需 Argo 环境）：

1. 触发一条多节点流水线，等前几个节点 Succeeded；
2. 打开执行详情页保持 SSE 连接，点击「终止」；
3. 观察：已成功的节点应**保持 Succeeded**，后续未执行节点显示 **Omitted**（灰色），
   正在被终止的节点显示 Failed；**不应出现「全部 Waiting」**，也不应「Omitted 闪成 Waiting」；
4. 窗口期（`handleTerminal` 落地前，≤5s）节点画面保持终止前一帧，顶部状态标签变「已取消」；
5. 落地后 SSE 推送一次完整终态数据并关闭连接（后端日志依次出现
   `终态数据尚未就绪，等待 task_run 落地` → `SSE 推送任务结束（终态）`）；
6. 手动刷新页面，节点状态与第 5 步一致（终态不再依赖 snapshot，清理后依旧正确）。

## 7. 要点小结

- 前端的 `Waiting` 是「运行实例不存在」的兜底值，不是 Argo phase；「全 Waiting」= 后端推了空 `status.nodes`。
- 平台扩展终态（Cancelled）由 `stop()` **同步**写入 DB，而节点数据（task_run）由 `handleTerminal`
  **异步**落地，两者之间有窗口期；SSE 以 DB status 作为「数据就绪」的判据是错误的。
- **终态 DTO 是一次性信号**：前端收到就关 SSE，后端推完就 break。所以终态 DTO 必须一次性推对，
  数据没就绪时宁可不推（发心跳），也不能推半成品。
- 两套数据源语义不同：snapshot 是 Argo 原始全量（含 Omitted，会被清理），task_run 是持久权威
  （不含 Omitted，带日志）。终态展示 = task_run + 模板 DAG 补 Omitted，**不要依赖 snapshot**。
- 修复原则：**数据源切换必须以数据实际就绪为准，而非状态字段**；任何落地动作都应刷新 revision，
  让 SSE 有明确的推送触发点。
- 排查这类「状态对、数据错」的问题，先画清楚每个写入步骤的时序，再找 SSE / 轮询读取落在哪个区间。

## 8. 涉及文件

| 文件 | 说明 |
| --- | --- |
| `pipeline-server-service/.../service/sse/PipelineRunSseService.java` | `buildTerminalWorkflowDetail`：按 DAG 补 Omitted（5.1）；`pushLoop`：终态未就绪只发心跳（5.2） |
| `pipeline-server-service/.../service/impl/PipelineRunSyncServiceImpl.java` | `handleTerminal`：落地后刷新 revision（5.3） |
| `pipeline-server-service/.../service/impl/PipelineRunServiceImpl.java` | `stop`：先置终态再异步落地，窗口期来源（未改动，理解时序需要） |
| `pipeline-frontend/src/views/argo/PipelineDetail.vue` | `currentPhase`：优先取 DTO 顶层 status（5.4） |
| `pipeline-frontend/src/utils/workflowFlow.ts` | `buildTaskNodes`：`runtime?.phase ?? WAITING_PHASE` 兜底逻辑（未改动） |
| `pipeline-frontend/src/components/flow/PipelineFlowNode.vue` | `Omitted` 已有灰色 info 样式且不可查看日志（未改动） |
