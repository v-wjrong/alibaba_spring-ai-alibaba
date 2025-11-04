# Basic Information

|      |      |
|------|------|
| Name | ShellToolAgentHook |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/shelltool/ShellToolAgentHook.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.hook.shelltool |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.AgentHook', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.HookType', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ToolInjection', 'com.alibaba.cloud.ai.graph.agent.tools.ShellTool', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.tool.ToolCallback', 'java.lang.reflect.Field', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ShellToolAgentHook | class |  |



## Class ShellToolAgentHook

|      |      |
|------|------|
| Access Modifier | @HookPositions({HookPosition.BEFORE_AGENT, HookPosition.AFTER_AGENT});public |
| Type | class |
| Name | ShellToolAgentHook |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| shellTool | ShellTool |  |
| log = LoggerFactory.getLogger(ShellToolAgentHook.class) | Logger |  |

### Method List

| Name  | Type  | Description |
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




