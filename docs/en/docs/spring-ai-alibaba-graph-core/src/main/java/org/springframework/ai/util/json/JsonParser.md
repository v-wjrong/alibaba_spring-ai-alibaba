# Basic Information

|      |      |
|------|------|
| Name | JsonParser |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/org/springframework/ai/util/json/JsonParser.java |
| Package Name | org.springframework.ai.util.json |
| Dependencies | ['java.lang.reflect.Type', 'java.math.BigDecimal', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.core.JsonToken', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.DeserializationFeature', 'com.fasterxml.jackson.databind.JavaType', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.databind.SerializationFeature', 'com.fasterxml.jackson.databind.json.JsonMapper', 'org.springframework.ai.util.JacksonUtils', 'org.springframework.lang.Nullable', 'org.springframework.util.Assert', 'org.springframework.util.ClassUtils'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| JsonParser | class |  |



## Class JsonParser

|      |      |
|------|------|
| Access Modifier | public final |
| Type | class |
| Name | JsonParser |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| OBJECT_MAPPER = JsonMapper.builder()			.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)			.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS)			.addModules(JacksonUtils.instantiateAvailableModules())			.build() | ObjectMapper |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| toJson | String |  |
| toTypedObject | Object |  |
| fromJson | T |  |
| fromJson | T |  |
| fromJson | T |  |
| isPrimitiveOrWrapper | boolean |  |
| getObjectMapper | ObjectMapper |  |
| isValidJson | boolean |  |




