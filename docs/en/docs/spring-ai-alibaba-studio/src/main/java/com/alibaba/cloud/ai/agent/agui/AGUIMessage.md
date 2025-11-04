# Basic Information

|      |      |
|------|------|
| Name | AGUIMessage |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/agui/AGUIMessage.java |
| Package Name | com.alibaba.cloud.ai.agent.agui |
| Dependencies | ['java.util.Date', 'java.util.Map', 'java.util.Objects', 'com.fasterxml.jackson.annotation.JsonIgnoreProperties', 'com.fasterxml.jackson.annotation.JsonInclude', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonSubTypes', 'com.fasterxml.jackson.annotation.JsonTypeInfo'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AGUIMessage | interface |  |



## Class AGUIMessage

|      |      |
|------|------|
| Access Modifier | @JsonIgnoreProperties(ignoreUnknown = true) // Add this annotation;@JsonTypeInfo(;		use = JsonTypeInfo.Id.NAME,;		include = JsonTypeInfo.As.EXISTING_PROPERTY, // Use existing 'role' property for dispatch;		property = "type",;		visible = false // Make the 'role' property accessible after deserialization;);@JsonSubTypes({;		@JsonSubTypes.Type(value = AGUIMessage.TextMessage.class, name = "TextMessage"),;		@JsonSubTypes.Type(value = AGUIMessage.ActionExecutionMessage.class, name = "ActionExecutionMessage"),;		@JsonSubTypes.Type(value = AGUIMessage.ResultMessage.class, name = "ResultMessage"),;});@JsonInclude(JsonInclude.Include.NON_NULL) // Excludes null fields during serialization;public |
| Type | interface |
| Name | AGUIMessage |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| userMessage | TextMessage |  |
| id | String |  |
| createdAt | Date |  |




