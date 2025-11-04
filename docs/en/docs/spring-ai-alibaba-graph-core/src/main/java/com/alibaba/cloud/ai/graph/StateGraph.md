# Basic Information

|      |      |
|------|------|
| Name | StateGraph |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/StateGraph.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.action.AsyncCommandAction', 'com.alibaba.cloud.ai.graph.action.AsyncEdgeAction', 'com.alibaba.cloud.ai.graph.action.AsyncNodeAction', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig', 'com.alibaba.cloud.ai.graph.checkpoint.savers.MemorySaver', 'com.alibaba.cloud.ai.graph.exception.Errors', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.internal.edge.Edge', 'com.alibaba.cloud.ai.graph.internal.edge.EdgeCondition', 'com.alibaba.cloud.ai.graph.internal.edge.EdgeValue', 'com.alibaba.cloud.ai.graph.internal.node.Node', 'com.alibaba.cloud.ai.graph.internal.node.SubCompiledGraphNode', 'com.alibaba.cloud.ai.graph.internal.node.SubStateGraphNode', 'com.alibaba.cloud.ai.graph.serializer.StateSerializer', 'com.alibaba.cloud.ai.graph.serializer.plain_text.PlainTextStateSerializer', 'com.alibaba.cloud.ai.graph.serializer.plain_text.jackson.SpringAIJacksonStateSerializer', 'com.alibaba.cloud.ai.graph.serializer.std.SpringAIStateSerializer', 'com.alibaba.cloud.ai.graph.state.AgentStateFactory', 'com.fasterxml.jackson.databind.ObjectMapper', 'java.util.ArrayList', 'java.util.Collection', 'java.util.HashMap', 'java.util.LinkedList', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.Set', 'java.util.LinkedHashSet', 'java.util.concurrent.CompletableFuture.completedFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| StateGraph | class |  |



## Class StateGraph

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | StateGraph |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| keyStrategyFactory | KeyStrategyFactory |  |
| ERROR = "__ERROR__" | String |  |
| edges = new Edges() | Edges |  |
| stateSerializer | StateSerializer |  |
| NODE_AFTER = "__NODE_AFTER__" | String |  |
| END = "__END__" | String |  |
| START = "__START__" | String |  |
| NODE_BEFORE = "__NODE_BEFORE__" | String |  |
| nodes = new Nodes() | Nodes |  |
| name | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| addNode | StateGraph |  |
| addEdge | StateGraph |  |
| compile | CompiledGraph |  |
| getStateFactory | AgentStateFactory<OverAllState> |  |
| addConditionalEdges | StateGraph |  |
| getKeyStrategyFactory | KeyStrategyFactory |  |
| addNode | StateGraph |  |
| addNode | StateGraph |  |
| addNode | StateGraph |  |
| addNode | StateGraph |  |
| validateGraph | void |  |
| addNode | StateGraph |  |
| compile | CompiledGraph |  |
| addConditionalEdges | StateGraph |  |
| getStateSerializer | StateSerializer |  |
| getName | String |  |
| getGraph | GraphRepresentation |  |
| getGraph | GraphRepresentation |  |
| getGraph | GraphRepresentation |  |




