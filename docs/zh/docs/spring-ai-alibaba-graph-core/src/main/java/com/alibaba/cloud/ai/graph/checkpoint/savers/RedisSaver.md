# 基础信息

|      |      |
|------|------|
| 名称 | RedisSaver |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/RedisSaver.java |
| 包名 | com.alibaba.cloud.ai.graph.checkpoint.savers |
| 依赖项 | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.JsonMappingException', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.datatype.jdk8.Jdk8Module', 'org.redisson.api.RBucket', 'org.redisson.api.RLock', 'org.redisson.api.RedissonClient', 'java.util.Collection', 'java.util.LinkedList', 'java.util.List', 'java.util.NoSuchElementException', 'java.util.Optional', 'java.util.Objects', 'java.util.concurrent.TimeUnit', 'java.util.stream.IntStream', 'java.lang.String.format'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| RedisSaver | class |  |



## 类 RedisSaver

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | RedisSaver |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| PREFIX = "graph:checkpoint:content:" | String |  |
| redisson | RedissonClient |  |
| objectMapper | ObjectMapper |  |
| LOCK_PREFIX = "graph:checkpoint:lock:" | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| configureObjectMapper | ObjectMapper |  |
| get | Optional<Checkpoint> |  |
| list | Collection<Checkpoint> |  |
| clear | boolean |  |
| put | RunnableConfig |  |




