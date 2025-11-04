# Basic Information

|      |      |
|------|------|
| Name | DatabaseStore |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/store/stores/DatabaseStore.java |
| Package Name | com.alibaba.cloud.ai.graph.store.stores |
| Dependencies | ['com.alibaba.cloud.ai.graph.store', 'com.fasterxml.jackson.databind.ObjectMapper', 'javax.sql.DataSource', 'java.sql', 'java.util', 'java.util.concurrent.locks.ReadWriteLock', 'java.util.concurrent.locks.ReentrantReadWriteLock', 'java.util.stream.Collectors'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| DatabaseStore | class |  |



## Class DatabaseStore

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | DatabaseStore |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| lock = new ReentrantReadWriteLock() | ReadWriteLock |  |
| dataSource | DataSource |  |
| objectMapper | ObjectMapper |  |
| tableName | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| isEmpty | boolean |  |
| initializeTable | void |  |
| listNamespaces | List<String> |  |
| size | long |  |
| createItemId | String |  |
| putItem | void |  |
| searchItems | StoreSearchResult |  |
| deleteItem | boolean |  |
| clear | void |  |
| getItem | Optional<StoreItem> |  |
| getAllItems | List<StoreItem> |  |
| resultSetToStoreItem | StoreItem |  |




