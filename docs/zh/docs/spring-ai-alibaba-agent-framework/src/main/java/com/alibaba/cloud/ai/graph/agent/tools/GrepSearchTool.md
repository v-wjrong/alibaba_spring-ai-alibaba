# 基础信息

|      |      |
|------|------|
| 名称 | GrepSearchTool |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/tools/GrepSearchTool.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.tools |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonPropertyDescription', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.function.FunctionToolCallback', 'java.io', 'java.nio.charset.StandardCharsets', 'java.nio.file', 'java.nio.file.attribute.BasicFileAttributes', 'java.util', 'java.util.concurrent.TimeUnit', 'java.util.function.BiFunction', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'java.util.regex.PatternSyntaxException', 'java.util.stream.Collectors'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GrepSearchTool | class |  |



## 类 GrepSearchTool

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GrepSearchTool |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| rootPath | Path |  |
| useRipgrep | boolean |  |
| maxFileSizeBytes | long |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| javaSearch | Map<String, List<MatchInfo>> |  |
| isValidIncludePattern | boolean |  |
| validateAndResolvePath | Path |  |
| ripgrepSearch | Map<String, List<MatchInfo>> |  |
| apply | String |  |
| matchIncludePattern | boolean |  |
| formatResults | String |  |
| builder | Builder |  |




