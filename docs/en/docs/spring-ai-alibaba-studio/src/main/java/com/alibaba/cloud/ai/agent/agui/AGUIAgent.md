# Basic Information

|      |      |
|------|------|
| Name | AGUIAgent |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/agui/AGUIAgent.java |
| Package Name | com.alibaba.cloud.ai.agent.agui |
| Dependencies | ['com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.util.StringUtils', 'java.util.List', 'java.util.Optional', 'java.util.concurrent.atomic.AtomicReference', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux', 'reactor.core.publisher.Mono', 'reactor.core.scheduler.Schedulers', 'java.util.Objects.requireNonNull'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AGUIAgent | class |  |



## Class AGUIAgent

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AGUIAgent |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| streamingId = new AtomicReference<>() | AtomicReference<String> |  |
| log = LoggerFactory.getLogger(AGUIAgent.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| buildGraphInput | UserMessage |  |
| run | Flux<? extends AGUIEvent> |  |
| nodeOutputToText | Optional<String> |  |
| newMessageId | String |  |




