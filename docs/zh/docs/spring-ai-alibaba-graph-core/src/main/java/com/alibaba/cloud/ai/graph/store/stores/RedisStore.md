# 基础信息

|      |      |
|------|------|
| 名称 | RedisStore |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/RedisStore.java |
| 包名 | com.alibaba.cloud.ai.graph.store.stores |
| 依赖项 | ['com.alibaba.cloud.ai.graph.store', 'com.alibaba.cloud.ai.graph.store.constant.StoreConstant', 'com.fasterxml.jackson.databind.ObjectMapper', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| RedisStore | class |  |



## 类 RedisStore

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | RedisStore |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| objectMapper | ObjectMapper |  |
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |
| keyPrefix | String |  |
| redisLikeStorage | Map<String, String> |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




