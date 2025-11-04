# 基础信息

|      |      |
|------|------|
| 名称 | HumanInTheLoopHook |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/hip/HumanInTheLoopHook.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook.hip |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.action.InterruptableAction', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata.ToolFeedback', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata.ToolFeedback.FeedbackResult', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'com.alibaba.cloud.ai.graph.state.RemoveByHash', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional', 'java.util.concurrent.CompletableFuture', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| HumanInTheLoopHook | class |  |



## 类 HumanInTheLoopHook

|      |      |
|------|------|
| 访问范围 | @HookPositions(HookPosition.AFTER_MODEL);public |
| 类型 | class |
| 名称 | HumanInTheLoopHook |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| approvalOn | Map<String, ToolConfig> |  |
| log = LoggerFactory.getLogger(HumanInTheLoopHook.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getName | String |  |
| afterModel | CompletableFuture<Map<String, Object>> |  |
| builder | Builder |  |
| apply | CompletableFuture<Map<String, Object>> |  |
| validateFeedback | boolean |  |
| canJumpTo | List<JumpTo> |  |
| interrupt | Optional<InterruptionMetadata> |  |




