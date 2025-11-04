# Basic Information

|      |      |
|------|------|
| Name | HumanInTheLoopHook |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/hip/HumanInTheLoopHook.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.hook.hip |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.action.InterruptableAction', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata.ToolFeedback', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata.ToolFeedback.FeedbackResult', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'com.alibaba.cloud.ai.graph.state.RemoveByHash', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional', 'java.util.concurrent.CompletableFuture', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| HumanInTheLoopHook | class |  |



## Class HumanInTheLoopHook

|      |      |
|------|------|
| Access Modifier | @HookPositions(HookPosition.AFTER_MODEL);public |
| Type | class |
| Name | HumanInTheLoopHook |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| approvalOn | Map<String, ToolConfig> |  |
| log = LoggerFactory.getLogger(HumanInTheLoopHook.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getName | String |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |
| builder | Builder |  |
| apply | CompletableFuture<Map<String, Object>> |  |
| validateFeedback | boolean |  |
| canJumpTo | List<JumpTo> |  |
| interrupt | Optional<InterruptionMetadata> |  |




