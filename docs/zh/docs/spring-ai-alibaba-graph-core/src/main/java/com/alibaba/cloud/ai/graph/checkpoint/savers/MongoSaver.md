# 基础信息

|      |      |
|------|------|
| 名称 | MongoSaver |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/MongoSaver.java |
| 包名 | com.alibaba.cloud.ai.graph.checkpoint.savers |
| 依赖项 | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.mongodb.BasicDBObject', 'com.mongodb.ClientSessionOptions', 'com.mongodb.TransactionOptions', 'com.mongodb.WriteConcern', 'com.mongodb.client.ClientSession', 'com.mongodb.client.MongoClient', 'com.mongodb.client.MongoCollection', 'com.mongodb.client.MongoDatabase', 'com.mongodb.client.model.Filters', 'com.mongodb.client.model.ReplaceOptions', 'com.mongodb.client.result.InsertOneResult', 'org.bson.Document', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.Collection', 'java.util.Collections', 'java.util.LinkedList', 'java.util.List', 'java.util.NoSuchElementException', 'java.util.Objects', 'java.util.Optional', 'java.util.stream.IntStream', 'java.lang.String.format'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| MongoSaver | class |  |



## 类 MongoSaver

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | MongoSaver |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| logger = LoggerFactory.getLogger(MongoSaver.class) | Logger |  |
| DB_NAME = "check_point_db" | String |  |
| database | MongoDatabase |  |
| DOCUMENT_PREFIX = "mongo:checkpoint:document:" | String |  |
| objectMapper | ObjectMapper |  |
| client | MongoClient |  |
| DOCUMENT_CONTENT_KEY = "checkpoint_content" | String |  |
| COLLECTION_NAME = "checkpoint_collection" | String |  |
| txnOptions | TransactionOptions |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| list | Collection<Checkpoint> |  |
| get | Optional<Checkpoint> |  |
| put | RunnableConfig |  |
| clear | boolean |  |




