# 基础信息

|      |      |
|------|------|
| 名称 | AGUIMessage |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/agui/AGUIMessage.java |
| 包名 | com.alibaba.cloud.ai.agent.agui |
| 依赖项 | ['java.util.Date', 'java.util.Map', 'java.util.Objects', 'com.fasterxml.jackson.annotation.JsonIgnoreProperties', 'com.fasterxml.jackson.annotation.JsonInclude', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonSubTypes', 'com.fasterxml.jackson.annotation.JsonTypeInfo'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AGUIMessage | interface |  |



## 类 AGUIMessage

|      |      |
|------|------|
| 访问范围 | @JsonIgnoreProperties(ignoreUnknown = true) // Add this annotation;@JsonTypeInfo(;		use = JsonTypeInfo.Id.NAME,;		include = JsonTypeInfo.As.EXISTING_PROPERTY, // Use existing 'role' property for dispatch;		property = "type",;		visible = false // Make the 'role' property accessible after deserialization;);@JsonSubTypes({;		@JsonSubTypes.Type(value = AGUIMessage.TextMessage.class, name = "TextMessage"),;		@JsonSubTypes.Type(value = AGUIMessage.ActionExecutionMessage.class, name = "ActionExecutionMessage"),;		@JsonSubTypes.Type(value = AGUIMessage.ResultMessage.class, name = "ResultMessage"),;});@JsonInclude(JsonInclude.Include.NON_NULL) // Excludes null fields during serialization;public |
| 类型 | interface |
| 名称 | AGUIMessage |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| userMessage | TextMessage |  |
| id | String |  |
| createdAt | Date |  |




