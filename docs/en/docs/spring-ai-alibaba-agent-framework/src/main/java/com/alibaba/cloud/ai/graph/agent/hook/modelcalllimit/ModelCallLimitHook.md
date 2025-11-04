# Basic Information

|      |      |
|------|------|
| Name | ModelCallLimitHook |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/modelcalllimit/ModelCallLimitHook.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.hook.modelcalllimit |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ModelCallLimitHook | class |  |



## Class ModelCallLimitHook

|      |      |
|------|------|
| Access Modifier | @HookPositions({HookPosition.BEFORE_MODEL, HookPosition.AFTER_MODEL});public |
| Type | class |
| Name | ModelCallLimitHook |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| threadLimit | Integer |  |
| exitBehavior | ExitBehavior |  |
| RUN_COUNT_KEY = "__model_call_limit_run_count__" | String |  |
| runLimit | Integer |  |
| THREAD_COUNT_KEY = "__model_call_limit_thread_count__" | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| buildLimitExceededMessage | String |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |
| builder | Builder |  |
| beforeModel | CompletableFuture<Map<String, Object>> |  |
| resetRunCount | Map<String, Object> |  |
| getName | String |  |
| canJumpTo | List<JumpTo> |  |




