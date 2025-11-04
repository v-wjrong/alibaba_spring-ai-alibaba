# Basic Information

|      |      |
|------|------|
| Name | RedisStore |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/RedisStore.java |
| Package Name | com.alibaba.cloud.ai.graph.store.stores |
| Dependencies | ['com.alibaba.cloud.ai.graph.store', 'com.alibaba.cloud.ai.graph.store.constant.StoreConstant', 'com.fasterxml.jackson.databind.ObjectMapper', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| RedisStore | class |  |



## Class RedisStore

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | RedisStore |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| objectMapper | ObjectMapper |  |
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |
| keyPrefix | String |  |
| redisLikeStorage | Map<String, String> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getItem | Optional<StoreItem> |  |
| isEmpty | boolean |  |
| clear | void |  |
| createRedisKey | String |  |
| getAllItems | List<StoreItem> |  |
| listNamespaces | List<String> |  |
| deleteItem | boolean |  |
| searchItems | StoreSearchResult |  |
| putItem | void |  |
| size | long |  |




