# 基础信息

|      |      |
|------|------|
| 名称 | PIIDetectionHook |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/pii/PIIDetectionHook.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook.pii |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'java.util.ArrayList', 'java.util.Comparator', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PIIDetectionHook | class |  |



## 类 PIIDetectionHook

|      |      |
|------|------|
| 访问范围 | @HookPositions({HookPosition.BEFORE_MODEL, HookPosition.AFTER_MODEL});public |
| 类型 | class |
| 名称 | PIIDetectionHook |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| applyToOutput | boolean |  |
| applyToInput | boolean |  |
| piiType | PIIType |  |
| detector | PIIDetector |  |
| strategy | RedactionStrategy |  |
| applyToToolResults | boolean |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| canJumpTo | List<JumpTo> |  |
| getName | String |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |
| processText | ProcessResult |  |
| builder | Builder |  |
| processMessage | Message |  |
| beforeModel | CompletableFuture<Map<String, Object>> |  |
| maskValue | String |  |
| processContent | AssistantMessage |  |
| hashValue | String |  |
| processToolResponse | ToolResponseMessage |  |
| getDefaultDetector | PIIDetector |  |
| processContent | UserMessage |  |
| applyStrategy | String |  |




