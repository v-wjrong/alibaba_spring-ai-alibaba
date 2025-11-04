# 基础信息

|      |      |
|------|------|
| 名称 | ToolRetryInterceptor |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/toolretry/ToolRetryInterceptor.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.interceptor.toolretry |
| 依赖项 | ['com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'java.util.Arrays', 'java.util.HashSet', 'java.util.Set', 'java.util.function.Function', 'java.util.function.Predicate', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ToolRetryInterceptor | class |  |



## 类 ToolRetryInterceptor

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ToolRetryInterceptor |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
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

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getName | String |  |
| calculateDelay | long |  |
| builder | Builder |  |
| interceptToolCall | ToolCallResponse |  |




