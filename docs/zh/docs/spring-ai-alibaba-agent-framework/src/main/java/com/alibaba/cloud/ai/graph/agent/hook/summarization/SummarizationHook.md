# 基础信息

|      |      |
|------|------|
| 名称 | SummarizationHook |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/summarization/SummarizationHook.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook.summarization |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.HookPositions', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'com.alibaba.cloud.ai.graph.agent.hook.TokenCounter', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.SystemMessage', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.Prompt', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.concurrent.CompletableFuture', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| SummarizationHook | class |  |



## 类 SummarizationHook

|      |      |
|------|------|
| 访问范围 | @HookPositions({HookPosition.BEFORE_MODEL});public |
| 类型 | class |
| 名称 | SummarizationHook |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| messagesToKeep | int |  |
| log = LoggerFactory.getLogger(SummarizationHook.class) | Logger |  |
| DEFAULT_MESSAGES_TO_KEEP = 20 | int |  |
| SUMMARY_PREFIX = "## Previous conversation summary:" | String |  |
| model | ChatModel |  |
| summaryPrompt | String |  |
| maxTokensBeforeSummary | Integer |  |
| tokenCounter | TokenCounter |  |
| DEFAULT_SUMMARY_PROMPT =			"<role>\nContext Extraction Assistant\n</role>\n\n" +					"<primary_objective>\n" +					"Your sole objective in this task is to extract the highest quality/most relevant context " +					"from the conversation history below.\n</primary_objective>\n\n" +					"<instructions>\n" +					"The conversation history below will be replaced with the context you extract in this step. " +					"Extract and record all of the most important context from the conversation history.\n" +					"Respond ONLY with the extracted context. Do not include any additional information.\n" +					"</instructions>\n\n" +					"<messages>\nMessages to summarize:\n%s\n</messages>" | String |  |
| summaryPrefix | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| findSafeCutoff | int |  |
| createSummary | String |  |
| builder | Builder |  |
| beforeModel | CompletableFuture<Map<String, Object>> |  |
| getRoleName | String |  |
| getName | String |  |
| canJumpTo | List<JumpTo> |  |




