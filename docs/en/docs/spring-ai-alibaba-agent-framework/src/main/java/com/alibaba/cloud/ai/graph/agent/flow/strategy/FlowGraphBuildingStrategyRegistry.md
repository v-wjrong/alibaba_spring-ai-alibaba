# Basic Information

|      |      |
|------|------|
| Name | FlowGraphBuildingStrategyRegistry |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/strategy/FlowGraphBuildingStrategyRegistry.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.flow.strategy |
| Dependencies | ['java.util.concurrent.ConcurrentHashMap', 'java.util.Map', 'java.util.Set'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| FlowGraphBuildingStrategyRegistry | class |  |



## Class FlowGraphBuildingStrategyRegistry

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | FlowGraphBuildingStrategyRegistry |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| INSTANCE = new FlowGraphBuildingStrategyRegistry() | FlowGraphBuildingStrategyRegistry |  |
| strategies = new ConcurrentHashMap<>() | Map<String, FlowGraphBuildingStrategy> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| hasStrategy | boolean |  |
| unregisterStrategy | FlowGraphBuildingStrategy |  |
| getStrategy | FlowGraphBuildingStrategy |  |
| getRegisteredTypes | Set<String> |  |
| clear | void |  |
| getInstance | FlowGraphBuildingStrategyRegistry |  |
| registerStrategy | void |  |
| registerDefaultStrategies | void |  |




