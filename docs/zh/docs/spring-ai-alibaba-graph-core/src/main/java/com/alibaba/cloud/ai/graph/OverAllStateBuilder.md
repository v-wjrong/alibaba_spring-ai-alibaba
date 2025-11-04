# 基础信息

|      |      |
|------|------|
| 名称 | OverAllStateBuilder |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/OverAllStateBuilder.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy', 'com.alibaba.cloud.ai.graph.store.Store', 'com.alibaba.cloud.ai.graph.utils.SerializationUtils', 'org.springframework.util.CollectionUtils', 'java.util.HashMap', 'java.util.Map'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| OverAllStateBuilder | class |  |



## 类 OverAllStateBuilder

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | OverAllStateBuilder |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| data = new HashMap<>() | Map<String, Object> |  |
| keyStrategies = new HashMap<>() | Map<String, KeyStrategy> |  |
| resume = false | Boolean |  |
| store | Store |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| withKeyStrategies | OverAllStateBuilder |  |
| builder | OverAllStateBuilder |  |
| withKeyStrategy | OverAllStateBuilder |  |
| withData | OverAllStateBuilder |  |
| putData | OverAllStateBuilder |  |
| setResume | OverAllStateBuilder |  |
| withStore | OverAllStateBuilder |  |
| build | OverAllState |  |




