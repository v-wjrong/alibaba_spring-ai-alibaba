# Basic Information

|      |      |
|------|------|
| Name | FlowGraphBuildingStrategy |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/strategy/FlowGraphBuildingStrategy.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.flow.strategy |
| Dependencies | ['com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.agent.flow.agent.FlowAgent', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowGraphBuilder', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.KeyStrategyFactory', 'com.alibaba.cloud.ai.graph.state.strategy.AppendStrategy', 'com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy', 'java.util.HashMap', 'java.util.Map'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| FlowGraphBuildingStrategy | interface |  |



## Class FlowGraphBuildingStrategy

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | FlowGraphBuildingStrategy |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| processAgentKeyStrategies | void |  |
| generateKeyStrategyFactory | KeyStrategyFactory |  |
| getStrategyType | String |  |
| validateConfig | void |  |
| buildGraph | StateGraph |  |
| processOutputKey | void |  |
| addSubAgentNode | void |  |




