# 基础信息

|      |      |
|------|------|
| 名称 | FlowGraphBuildingStrategy |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/strategy/FlowGraphBuildingStrategy.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.strategy |
| 依赖项 | ['com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.agent.flow.agent.FlowAgent', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowGraphBuilder', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.KeyStrategyFactory', 'com.alibaba.cloud.ai.graph.state.strategy.AppendStrategy', 'com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy', 'java.util.HashMap', 'java.util.Map'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| FlowGraphBuildingStrategy | interface |  |



## 类 FlowGraphBuildingStrategy

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | FlowGraphBuildingStrategy |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| processAgentKeyStrategies | void |  |
| generateKeyStrategyFactory | KeyStrategyFactory |  |
| getStrategyType | String |  |
| validateConfig | void |  |
| buildGraph | StateGraph |  |
| processOutputKey | void |  |
| addSubAgentNode | void |  |




