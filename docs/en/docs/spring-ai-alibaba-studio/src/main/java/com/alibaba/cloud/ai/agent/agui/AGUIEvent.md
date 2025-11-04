# Basic Information

|      |      |
|------|------|
| Name | AGUIEvent |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/agui/AGUIEvent.java |
| Package Name | com.alibaba.cloud.ai.agent.agui |
| Dependencies | ['java.util.List', 'java.util.Objects', 'com.fasterxml.jackson.annotation.JsonInclude', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonSubTypes', 'com.fasterxml.jackson.annotation.JsonTypeInfo'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AGUIEvent | interface |  |



## Class AGUIEvent

|      |      |
|------|------|
| Access Modifier | @JsonTypeInfo(;		use = JsonTypeInfo.Id.NAME, // Use enum names for type;		include = JsonTypeInfo.As.EXISTING_PROPERTY, // Use existing 'type' property for dispatch;		property = "type", // The property in JSON that holds the type identifier;		visible = true // Make the 'type' property accessible after deserialization;);@JsonSubTypes({;		@JsonSubTypes.Type(value = AGUIEvent.TextMessageStartEvent.class, name = "TEXT_MESSAGE_START"),;		@JsonSubTypes.Type(value = AGUIEvent.TextMessageContentEvent.class, name = "TEXT_MESSAGE_CONTENT"),;		@JsonSubTypes.Type(value = AGUIEvent.TextMessageEndEvent.class, name = "TEXT_MESSAGE_END"),;		@JsonSubTypes.Type(value = AGUIEvent.ToolCallStartEvent.class, name = "TOOL_CALL_START"),;		@JsonSubTypes.Type(value = AGUIEvent.ToolCallArgsEvent.class, name = "TOOL_CALL_ARGS"),;		@JsonSubTypes.Type(value = AGUIEvent.ToolCallEndEvent.class, name = "TOOL_CALL_END"),;		@JsonSubTypes.Type(value = AGUIEvent.ToolCallChunkEvent.class, name = "TOOL_CALL_CHUNK"),;		@JsonSubTypes.Type(value = AGUIEvent.StateSnapshotEvent.class, name = "STATE_SNAPSHOT"),;		@JsonSubTypes.Type(value = AGUIEvent.StateDeltaEvent.class, name = "STATE_DELTA"),;		@JsonSubTypes.Type(value = AGUIEvent.MessagesSnapshotEvent.class, name = "MESSAGES_SNAPSHOT"),;		@JsonSubTypes.Type(value = AGUIEvent.CustomEvent.class, name = "CUSTOM"),;		@JsonSubTypes.Type(value = AGUIEvent.RunStartedEvent.class, name = "RUN_STARTED"),;		@JsonSubTypes.Type(value = AGUIEvent.RunFinishedEvent.class, name = "RUN_FINISHED"),;		@JsonSubTypes.Type(value = AGUIEvent.RunErrorEvent.class, name = "RUN_ERROR"),;		@JsonSubTypes.Type(value = AGUIEvent.StepStartedEvent.class, name = "STEP_STARTED"),;		@JsonSubTypes.Type(value = AGUIEvent.StepFinishedEvent.class, name = "STEP_FINISHED");});@JsonInclude(JsonInclude.Include.NON_NULL) // Excludes null fields during serialization;public |
| Type | interface |
| Name | AGUIEvent |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| type | EventType |  |
| timestamp | Long |  |




