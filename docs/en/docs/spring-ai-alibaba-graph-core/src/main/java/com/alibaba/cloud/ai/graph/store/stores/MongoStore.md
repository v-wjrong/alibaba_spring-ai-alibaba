# Basic Information

|      |      |
|------|------|
| Name | MongoStore |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/MongoStore.java |
| Package Name | com.alibaba.cloud.ai.graph.store.stores |
| Dependencies | ['com.alibaba.cloud.ai.graph.store', 'com.fasterxml.jackson.databind.ObjectMapper', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| MongoStore | class |  |



## Class MongoStore

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | MongoStore |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| objectMapper | ObjectMapper |  |
| mongoLikeCollection | Map<String, Map<String, Object>> |  |
| collectionName | String |  |
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |

### Method List

| Name  | Type  | Description |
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




