# Basic Information

|      |      |
|------|------|
| Name | PIIDetectionHook |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/pii/PIIDetectionHook.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.hook.pii |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'java.util.ArrayList', 'java.util.Comparator', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PIIDetectionHook | class |  |



## Class PIIDetectionHook

|      |      |
|------|------|
| Access Modifier | @HookPositions({HookPosition.BEFORE_MODEL, HookPosition.AFTER_MODEL});public |
| Type | class |
| Name | PIIDetectionHook |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| applyToOutput | boolean |  |
| applyToInput | boolean |  |
| piiType | PIIType |  |
| detector | PIIDetector |  |
| strategy | RedactionStrategy |  |
| applyToToolResults | boolean |  |

### Method List

| Name  | Type  | Description |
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




