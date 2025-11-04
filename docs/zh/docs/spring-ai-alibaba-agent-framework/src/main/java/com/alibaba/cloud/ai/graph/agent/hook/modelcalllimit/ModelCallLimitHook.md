# 基础信息

|      |      |
|------|------|
| 名称 | ModelCallLimitHook |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/modelcalllimit/ModelCallLimitHook.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook.modelcalllimit |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ModelCallLimitHook | class |  |



## 类 ModelCallLimitHook

|      |      |
|------|------|
| 访问范围 | @HookPositions({HookPosition.BEFORE_MODEL, HookPosition.AFTER_MODEL});public |
| 类型 | class |
| 名称 | ModelCallLimitHook |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| threadLimit | Integer |  |
| exitBehavior | ExitBehavior |  |
| RUN_COUNT_KEY = "__model_call_limit_run_count__" | String |  |
| runLimit | Integer |  |
| THREAD_COUNT_KEY = "__model_call_limit_thread_count__" | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| buildLimitExceededMessage | String |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |
| builder | Builder |  |
| beforeModel | CompletableFuture<Map<String, Object>> |  |
| resetRunCount | Map<String, Object> |  |
| getName | String |  |
| canJumpTo | List<JumpTo> |  |




