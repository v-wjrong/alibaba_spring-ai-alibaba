# 基础信息

|      |      |
|------|------|
| 名称 | CompiledGraph |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/CompiledGraph.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.action.Command', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.exception.Errors', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.exception.RunnableErrors', 'com.alibaba.cloud.ai.graph.internal.edge.Edge', 'com.alibaba.cloud.ai.graph.internal.edge.EdgeValue', 'com.alibaba.cloud.ai.graph.internal.node.ParallelNode', 'com.alibaba.cloud.ai.graph.internal.node.Node', 'com.alibaba.cloud.ai.graph.scheduling.ScheduleConfig', 'com.alibaba.cloud.ai.graph.scheduling.ScheduledAgentTask', 'com.alibaba.cloud.ai.graph.state.StateSnapshot', 'java.io.IOException', 'java.util.Collection', 'java.util.HashMap', 'java.util.LinkedHashMap', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.Set', 'java.util.function.Function', 'java.util.function.Supplier', 'java.util.stream.Collectors', 'java.util.stream.Stream', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux', 'reactor.core.publisher.Mono', 'com.alibaba.cloud.ai.graph.StateGraph.END', 'com.alibaba.cloud.ai.graph.StateGraph.Edges', 'com.alibaba.cloud.ai.graph.StateGraph.Nodes', 'com.alibaba.cloud.ai.graph.StateGraph.START', 'java.lang.String.format', 'java.util.stream.Collectors.toList'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CompiledGraph | class |  |



## 类 CompiledGraph

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | CompiledGraph |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| keyStrategyMap | Map<String, KeyStrategy> |  |
| maxIterations = 25 | int |  |
| edges = new LinkedHashMap<>() | Map<String, EdgeValue> |  |
| INTERRUPT_AFTER = "__INTERRUPTED__" | String |  |
| nodeFactories = new LinkedHashMap<>() | Map<String, Node.ActionFactory> |  |
| stateGraph | StateGraph |  |
| processedData | ProcessedNodesEdgesAndConfig |  |
| compileConfig | CompileConfig |  |
| log = LoggerFactory.getLogger(CompiledGraph.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| lastStateOf | Optional<StateSnapshot> |  |
| addCheckpoint | Optional<Checkpoint> |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| cloneState | OverAllState |  |
| updateState | RunnableConfig |  |
| getInitialState | Map<String, Object> |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| stream | Flux<NodeOutput> |  |
| stream | Flux<NodeOutput> |  |
| shouldInterruptBefore | boolean |  |
| updateState | RunnableConfig |  |
| stateOf | Optional<StateSnapshot> |  |
| getNodeAction | AsyncNodeActionWithConfig |  |
| cloneState | OverAllState |  |
| getEntryPoint | Command |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| invoke | Optional<OverAllState> |  |
| stream | Flux<NodeOutput> |  |
| getState | StateSnapshot |  |
| invokeAndGetResponse | GraphResponse<NodeOutput> |  |
| setMaxIterations | void |  |
| invoke | Optional<OverAllState> |  |
| invokeAndGetResponse | GraphResponse<NodeOutput> |  |
| nextNodeId | Command |  |
| invoke | Optional<OverAllState> |  |
| streamFromInitialNode | Flux<NodeOutput> |  |
| graphResponseStream | Flux<GraphResponse<NodeOutput>> |  |
| getMaxIterations | int |  |
| getEdge | EdgeValue |  |
| schedule | ScheduledAgentTask |  |
| getKeyStrategyMap | Map<String, KeyStrategy> |  |
| streamSnapshots | Flux<NodeOutput> |  |
| graphResponseStream | Flux<GraphResponse<NodeOutput>> |  |
| shouldInterruptAfter | boolean |  |
| getStateHistory | Collection<StateSnapshot> |  |
| nextNodeId | Command |  |
| stateCreate | OverAllState |  |
| getGraph | GraphRepresentation |  |
| getGraph | GraphRepresentation |  |
| getGraph | GraphRepresentation |  |




