# Basic Information

|      |      |
|------|------|
| Name | ToolRetryInterceptor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/toolretry/ToolRetryInterceptor.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.interceptor.toolretry |
| Dependencies | ['com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'java.util.Arrays', 'java.util.HashSet', 'java.util.Set', 'java.util.function.Function', 'java.util.function.Predicate', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ToolRetryInterceptor | class |  |



## Class ToolRetryInterceptor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ToolRetryInterceptor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| retryOn | Predicate<Exception> |  |
| log = LoggerFactory.getLogger(ToolRetryInterceptor.class) | Logger |  |
| errorFormatter | Function<Exception, String> |  |
| jitter | boolean |  |
| initialDelayMs | long |  |
| backoffFactor | double |  |
| maxDelayMs | long |  |
| toolNames | Set<String> |  |
| maxRetries | int |  |
| onFailure | OnFailureBehavior |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getName | String |  |
| calculateDelay | long |  |
| builder | Builder |  |
| interceptToolCall | ToolCallResponse |  |




