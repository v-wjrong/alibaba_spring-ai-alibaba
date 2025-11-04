# Basic Information

|      |      |
|------|------|
| Name | SerializerMapper |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/std/SerializerMapper.java |
| Package Name | com.alibaba.cloud.ai.graph.serializer.std |
| Dependencies | ['com.alibaba.cloud.ai.graph.serializer.Serializer', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.stream.Collectors', 'java.lang.String.format'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| SerializerMapper | class |  |



## Class SerializerMapper

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | SerializerMapper |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| _serializers = new HashMap<>() | Map<Key, Serializer<?>> |  |
| DEFAULT_SERIALIZER = new Serializer<Object>() {		@Override		public void write(Object object, ObjectOutput out) throws IOException {			out.writeObject(object);		}		@Override		public Object read(ObjectInput in) throws IOException, ClassNotFoundException {			return in.readObject();		}	} | Serializer<Object> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| register | SerializerMapper |  |
| getSerializer | Optional<Serializer<Object>> |  |
| objectInputWithMapper | ObjectInput |  |
| unregister | boolean |  |
| getDefaultSerializer | Serializer<Object> |  |
| getSerializer | Optional<Serializer<Object>> |  |
| objectOutputWithMapper | ObjectOutput |  |
| toString | String |  |




