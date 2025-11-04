# Basic Information

|      |      |
|------|------|
| Name | RedisSaver |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/RedisSaver.java |
| Package Name | com.alibaba.cloud.ai.graph.checkpoint.savers |
| Dependencies | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.JsonMappingException', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.datatype.jdk8.Jdk8Module', 'org.redisson.api.RBucket', 'org.redisson.api.RLock', 'org.redisson.api.RedissonClient', 'java.util.Collection', 'java.util.LinkedList', 'java.util.List', 'java.util.NoSuchElementException', 'java.util.Optional', 'java.util.Objects', 'java.util.concurrent.TimeUnit', 'java.util.stream.IntStream', 'java.lang.String.format'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| RedisSaver | class |  |



## Class RedisSaver

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | RedisSaver |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| PREFIX = "graph:checkpoint:content:" | String |  |
| redisson | RedissonClient |  |
| objectMapper | ObjectMapper |  |
| LOCK_PREFIX = "graph:checkpoint:lock:" | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| configureObjectMapper | ObjectMapper |  |
| get | Optional<Checkpoint> |  |
| list | Collection<Checkpoint> |  |
| clear | boolean |  |
| put | RunnableConfig |  |




