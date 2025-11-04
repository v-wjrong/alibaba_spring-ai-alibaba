# 基础信息

|      |      |
|------|------|
| 名称 | MongoStore |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/MongoStore.java |
| 包名 | com.alibaba.cloud.ai.graph.store.stores |
| 依赖项 | ['com.alibaba.cloud.ai.graph.store', 'com.fasterxml.jackson.databind.ObjectMapper', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| MongoStore | class |  |



## 类 MongoStore

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | MongoStore |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| objectMapper | ObjectMapper |  |
| mongoLikeCollection | Map<String, Map<String, Object>> |  |
| collectionName | String |  |
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| createDocumentId | String |  |
| getAllItems | List<StoreItem> |  |
| listNamespaces | List<String> |  |
| clear | void |  |
| searchItems | StoreSearchResult |  |
| getItem | Optional<StoreItem> |  |
| size | long |  |
| isEmpty | boolean |  |
| putItem | void |  |
| deleteItem | boolean |  |
| documentToStoreItem | StoreItem |  |




