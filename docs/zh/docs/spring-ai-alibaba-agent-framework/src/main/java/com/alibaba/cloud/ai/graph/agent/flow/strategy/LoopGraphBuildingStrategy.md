# 基础信息

|      |      |
|------|------|
| 名称 | LoopGraphBuildingStrategy |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/strategy/LoopGraphBuildingStrategy.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.strategy |
| 依赖项 | ['com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.KeyStrategyFactory', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.flow.agent.LoopAgent', 'com.alibaba.cloud.ai.graph.agent.flow.agent.loop.LoopStrategy', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowGraphBuilder', 'com.alibaba.cloud.ai.graph.agent.flow.enums.FlowAgentEnum', 'com.alibaba.cloud.ai.graph.agent.flow.node.TransparentNode', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy', 'java.util.List', 'java.util.Map', 'java.util.stream.Collectors', 'java.util.stream.Stream', 'com.alibaba.cloud.ai.graph.StateGraph.END', 'com.alibaba.cloud.ai.graph.StateGraph.START', 'com.alibaba.cloud.ai.graph.action.AsyncEdgeAction.edge_async', 'com.alibaba.cloud.ai.graph.action.AsyncNodeAction.node_async'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| LoopGraphBuildingStrategy | class |  |



## 类 LoopGraphBuildingStrategy

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | LoopGraphBuildingStrategy |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getStrategyType | String |  |
| buildGraph | StateGraph |  |
| generateKeyStrategyFactory | KeyStrategyFactory |  |
| validateConfig | void |  |




