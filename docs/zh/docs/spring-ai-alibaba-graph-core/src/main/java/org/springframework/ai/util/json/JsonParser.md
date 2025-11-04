# 基础信息

|      |      |
|------|------|
| 名称 | JsonParser |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/org/springframework/ai/util/json/JsonParser.java |
| 包名 | org.springframework.ai.util.json |
| 依赖项 | ['java.lang.reflect.Type', 'java.math.BigDecimal', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.core.JsonToken', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.DeserializationFeature', 'com.fasterxml.jackson.databind.JavaType', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.databind.SerializationFeature', 'com.fasterxml.jackson.databind.json.JsonMapper', 'org.springframework.ai.util.JacksonUtils', 'org.springframework.lang.Nullable', 'org.springframework.util.Assert', 'org.springframework.util.ClassUtils'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| JsonParser | class |  |



## 类 JsonParser

|      |      |
|------|------|
| 访问范围 | public final |
| 类型 | class |
| 名称 | JsonParser |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| OBJECT_MAPPER = JsonMapper.builder()			.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)			.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS)			.addModules(JacksonUtils.instantiateAvailableModules())			.build() | ObjectMapper |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| toJson | String |  |
| toTypedObject | Object |  |
| fromJson | T |  |
| fromJson | T |  |
| fromJson | T |  |
| isPrimitiveOrWrapper | boolean |  |
| getObjectMapper | ObjectMapper |  |
| isValidJson | boolean |  |




