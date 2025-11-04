# 基础信息

|      |      |
|------|------|
| 名称 | SerializerMapper |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/std/SerializerMapper.java |
| 包名 | com.alibaba.cloud.ai.graph.serializer.std |
| 依赖项 | ['com.alibaba.cloud.ai.graph.serializer.Serializer', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.stream.Collectors', 'java.lang.String.format'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| SerializerMapper | class |  |



## 类 SerializerMapper

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | SerializerMapper |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| _serializers = new HashMap<>() | Map<Key, Serializer<?>> |  |
| DEFAULT_SERIALIZER = new Serializer<Object>() {		@Override		public void write(Object object, ObjectOutput out) throws IOException {			out.writeObject(object);		}		@Override		public Object read(ObjectInput in) throws IOException, ClassNotFoundException {			return in.readObject();		}	} | Serializer<Object> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| register | SerializerMapper |  |
| getSerializer | Optional<Serializer<Object>> |  |
| objectInputWithMapper | ObjectInput |  |
| unregister | boolean |  |
| getDefaultSerializer | Serializer<Object> |  |
| getSerializer | Optional<Serializer<Object>> |  |
| objectOutputWithMapper | ObjectOutput |  |
| toString | String |  |




