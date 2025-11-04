# Basic Information

|      |      |
|------|------|
| Name | ConditionLoopStrategy |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/loop/ConditionLoopStrategy.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.flow.agent.loop |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.SystemMessage', 'java.util.List', 'java.util.Map', 'java.util.function.Predicate'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ConditionLoopStrategy | class |  |



## Class ConditionLoopStrategy

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ConditionLoopStrategy |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| messagePredicate | Predicate<List<Message>> |  |
| maxCount = maxLoopCount() | int |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| loopInit | Map<String, Object> |  |
| loopDispatch | Map<String, Object> |  |




