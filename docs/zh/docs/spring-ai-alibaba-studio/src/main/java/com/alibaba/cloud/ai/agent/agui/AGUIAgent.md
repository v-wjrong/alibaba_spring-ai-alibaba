# 基础信息

|      |      |
|------|------|
| 名称 | AGUIAgent |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/agui/AGUIAgent.java |
| 包名 | com.alibaba.cloud.ai.agent.agui |
| 依赖项 | ['com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.util.StringUtils', 'java.util.List', 'java.util.Optional', 'java.util.concurrent.atomic.AtomicReference', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux', 'reactor.core.publisher.Mono', 'reactor.core.scheduler.Schedulers', 'java.util.Objects.requireNonNull'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AGUIAgent | class |  |



## 类 AGUIAgent

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AGUIAgent |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| streamingId = new AtomicReference<>() | AtomicReference<String> |  |
| log = LoggerFactory.getLogger(AGUIAgent.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| buildGraphInput | UserMessage |  |
| run | Flux<? extends AGUIEvent> |  |
| nodeOutputToText | Optional<String> |  |
| newMessageId | String |  |




