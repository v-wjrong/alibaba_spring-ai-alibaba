# Basic Information

|      |      |
|------|------|
| Name | GrepSearchTool |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/tools/GrepSearchTool.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.tools |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonPropertyDescription', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.function.FunctionToolCallback', 'java.io', 'java.nio.charset.StandardCharsets', 'java.nio.file', 'java.nio.file.attribute.BasicFileAttributes', 'java.util', 'java.util.concurrent.TimeUnit', 'java.util.function.BiFunction', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'java.util.regex.PatternSyntaxException', 'java.util.stream.Collectors'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GrepSearchTool | class |  |



## Class GrepSearchTool

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GrepSearchTool |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| rootPath | Path |  |
| useRipgrep | boolean |  |
| maxFileSizeBytes | long |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| javaSearch | Map<String, List<MatchInfo>> |  |
| isValidIncludePattern | boolean |  |
| validateAndResolvePath | Path |  |
| ripgrepSearch | Map<String, List<MatchInfo>> |  |
| apply | String |  |
| matchIncludePattern | boolean |  |
| formatResults | String |  |
| builder | Builder |  |




