# 基础信息

|      |      |
|------|------|
| 名称 | FlowGraphBuildingStrategyRegistry |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/strategy/FlowGraphBuildingStrategyRegistry.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.strategy |
| 依赖项 | ['java.util.concurrent.ConcurrentHashMap', 'java.util.Map', 'java.util.Set'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| FlowGraphBuildingStrategyRegistry | class |  |



## 类 FlowGraphBuildingStrategyRegistry

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | FlowGraphBuildingStrategyRegistry |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| INSTANCE = new FlowGraphBuildingStrategyRegistry() | FlowGraphBuildingStrategyRegistry |  |
| strategies = new ConcurrentHashMap<>() | Map<String, FlowGraphBuildingStrategy> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| hasStrategy | boolean |  |
| unregisterStrategy | FlowGraphBuildingStrategy |  |
| getStrategy | FlowGraphBuildingStrategy |  |
| getRegisteredTypes | Set<String> |  |
| clear | void |  |
| getInstance | FlowGraphBuildingStrategyRegistry |  |
| registerStrategy | void |  |
| registerDefaultStrategies | void |  |




