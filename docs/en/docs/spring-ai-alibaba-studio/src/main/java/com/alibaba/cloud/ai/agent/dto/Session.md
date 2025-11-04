# Basic Information

|      |      |
|------|------|
| Name | Session |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/dto/Session.java |
| Package Name | com.alibaba.cloud.ai.agent.dto |
| Dependencies | ['java.time.Duration', 'java.time.Instant', 'com.fasterxml.jackson.annotation.JsonCreator', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.databind.annotation.JsonDeserialize', 'com.google.errorprone.annotations.CanIgnoreReturnValue'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Session | class |  |



## Class Session

|      |      |
|------|------|
| Access Modifier | @JsonDeserialize(builder = Session.Builder.class);public final |
| Type | class |
| Name | Session |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| lastUpdateTime | Instant |  |
| appName | String |  |
| id | String |  |
| userId | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| builder | Builder |  |
| appName | String |  |
| lastUpdateTime | void |  |
| id | String |  |
| userId | String |  |
| lastUpdateTime | Instant |  |
| getLastUpdateTimeAsDouble | double |  |
| toString | String |  |




