# 基础信息

|      |      |
|------|------|
| 名称 | ConditionLoopStrategy |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/loop/ConditionLoopStrategy.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.agent.loop |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.SystemMessage', 'java.util.List', 'java.util.Map', 'java.util.function.Predicate'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ConditionLoopStrategy | class |  |



## 类 ConditionLoopStrategy

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ConditionLoopStrategy |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| messagePredicate | Predicate<List<Message>> |  |
| maxCount = maxLoopCount() | int |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| loopInit | Map<String, Object> |  |
| loopDispatch | Map<String, Object> |  |




