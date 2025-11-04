# Basic Information

|      |      |
|------|------|
| Name | GraphRunnerContext |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/GraphRunnerContext.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.action.Command', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.exception.RunnableErrors', 'com.alibaba.cloud.ai.graph.internal.node.SubCompiledGraphNodeAction', 'com.alibaba.cloud.ai.graph.state.StateSnapshot', 'com.alibaba.cloud.ai.graph.utils.SystemClock', 'com.alibaba.cloud.ai.graph.utils.TypeRef', 'org.springframework.util.CollectionUtils', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.concurrent.atomic.AtomicInteger', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'com.alibaba.cloud.ai.graph.StateGraph.END', 'com.alibaba.cloud.ai.graph.StateGraph.NODE_AFTER', 'com.alibaba.cloud.ai.graph.StateGraph.NODE_BEFORE', 'com.alibaba.cloud.ai.graph.StateGraph.START', 'com.alibaba.cloud.ai.graph.StateGraph.ERROR', 'java.lang.String.format', 'java.util.Optional.ofNullable'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GraphRunnerContext | class |  |



## Class GraphRunnerContext

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GraphRunnerContext |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| nextNodeId | String |  |
| INTERRUPT_AFTER = "__INTERRUPTED__" | String |  |
| compiledGraph | CompiledGraph |  |
| currentNodeId | String |  |
| overallState | OverAllState |  |
| resumeFrom | String |  |
| returnFromEmbed | ReturnFromEmbed |  |
| log = LoggerFactory.getLogger(GraphRunner.class) | Logger |  |
| iteration = new AtomicInteger(0) | AtomicInteger |  |
| config | RunnableConfig |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| setReturnFromEmbedWithValue | void |  |
| getCurrentStateData | Map<String, Object> |  |
| shouldInterruptBefore | boolean |  |
| buildOutput | NodeOutput |  |
| getEntryPoint | Command |  |
| isMaxIterationsReached | boolean |  |
| mergeIntoCurrentState | void |  |
| buildNodeOutput | NodeOutput |  |
| setCurrentNodeId | void |  |
| buildCurrentNodeOutput | NodeOutput |  |
| nextNodeId | Command |  |
| getCurrentNodeId | String |  |
| cloneState | OverAllState |  |
| isEndNode | boolean |  |
| addCheckpoint | Optional<Checkpoint> |  |
| setOverallState | void |  |
| getOverallState | OverAllState |  |
| initializeFromResume | void |  |
| setNextNodeId | void |  |
| shouldInterruptAfter | boolean |  |
| stateCreate | OverAllState |  |
| doListeners | void |  |
| nextNodeId | Command |  |
| getResumeFrom | String |  |
| getNextNodeId | String |  |
| shouldStop | boolean |  |
| getNodeAction | AsyncNodeActionWithConfig |  |
| getKeyStrategyMap | Map<String, KeyStrategy> |  |
| initializeFromStart | void |  |
| getCompiledGraph | CompiledGraph |  |
| shouldInterrupt | boolean |  |
| setConfig | void |  |
| setResumeFrom | void |  |
| getConfig | RunnableConfig |  |
| isStartNode | boolean |  |
| getResumeFromAndReset | Optional<String> |  |
| getReturnFromEmbedAndReset | Optional<ReturnFromEmbed> |  |




