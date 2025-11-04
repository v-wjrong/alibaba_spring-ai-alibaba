# 基础信息

|      |      |
|------|------|
| 名称 | ToolCallLimitHook |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/toolcalllimit/ToolCallLimitHook.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook.toolcalllimit |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ToolCallLimitHook | class |  |



## 类 ToolCallLimitHook

|      |      |
|------|------|
| 访问范围 | @HookPositions({HookPosition.BEFORE_MODEL, HookPosition.AFTER_MODEL});public |
| 类型 | class |
| 名称 | ToolCallLimitHook |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| exitBehavior | ExitBehavior |  |
| runLimit | Integer |  |
| threadLimit | Integer |  |
| RUN_COUNT_KEY_PREFIX = "__tool_call_limit_run_count__" | String |  |
| toolName | String |  |
| THREAD_COUNT_KEY_PREFIX = "__tool_call_limit_thread_count__" | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




