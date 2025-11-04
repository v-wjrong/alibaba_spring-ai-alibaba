# Basic Information

|      |      |
|------|------|
| Name | ToolCallLimitHook |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/toolcalllimit/ToolCallLimitHook.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.hook.toolcalllimit |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ToolCallLimitHook | class |  |



## Class ToolCallLimitHook

|      |      |
|------|------|
| Access Modifier | @HookPositions({HookPosition.BEFORE_MODEL, HookPosition.AFTER_MODEL});public |
| Type | class |
| Name | ToolCallLimitHook |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| exitBehavior | ExitBehavior |  |
| runLimit | Integer |  |
| threadLimit | Integer |  |
| RUN_COUNT_KEY_PREFIX = "__tool_call_limit_run_count__" | String |  |
| toolName | String |  |
| THREAD_COUNT_KEY_PREFIX = "__tool_call_limit_thread_count__" | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| resetRunCount | Map<String, Object> |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |
| buildLimitExceededMessage | String |  |
| getName | String |  |
| beforeModel | CompletableFuture<Map<String, Object>> |  |
| builder | Builder |  |
| getRunCountKey | String |  |
| canJumpTo | List<JumpTo> |  |
| getThreadCountKey | String |  |




