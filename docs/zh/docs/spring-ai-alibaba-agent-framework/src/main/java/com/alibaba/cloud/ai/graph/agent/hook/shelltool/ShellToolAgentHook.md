# 基础信息

|      |      |
|------|------|
| 名称 | ShellToolAgentHook |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/shelltool/ShellToolAgentHook.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook.shelltool |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.AgentHook', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.HookType', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ToolInjection', 'com.alibaba.cloud.ai.graph.agent.tools.ShellTool', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.tool.ToolCallback', 'java.lang.reflect.Field', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ShellToolAgentHook | class |  |



## 类 ShellToolAgentHook

|      |      |
|------|------|
| 访问范围 | @HookPositions({HookPosition.BEFORE_AGENT, HookPosition.AFTER_AGENT});public |
| 类型 | class |
| 名称 | ShellToolAgentHook |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| shellTool | ShellTool |  |
| log = LoggerFactory.getLogger(ShellToolAgentHook.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getShellTool | ShellTool |  |
| getHookType | HookType |  |
| extractShellTool | ShellTool |  |
| getName | String |  |
| injectTool | void |  |
| beforeAgent | CompletableFuture<Map<String, Object>> |  |
| canJumpTo | List<JumpTo> |  |
| afterAgent | CompletableFuture<Map<String, Object>> |  |
| getRequiredToolName | String |  |
| getRequiredToolType | Class<? extends ToolCallback> |  |




