# Basic Information

|      |      |
|------|------|
| Name | MongoSaver |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/savers/MongoSaver.java |
| Package Name | com.alibaba.cloud.ai.graph.checkpoint.savers |
| Dependencies | ['com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.mongodb.BasicDBObject', 'com.mongodb.ClientSessionOptions', 'com.mongodb.TransactionOptions', 'com.mongodb.WriteConcern', 'com.mongodb.client.ClientSession', 'com.mongodb.client.MongoClient', 'com.mongodb.client.MongoCollection', 'com.mongodb.client.MongoDatabase', 'com.mongodb.client.model.Filters', 'com.mongodb.client.model.ReplaceOptions', 'com.mongodb.client.result.InsertOneResult', 'org.bson.Document', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.Collection', 'java.util.Collections', 'java.util.LinkedList', 'java.util.List', 'java.util.NoSuchElementException', 'java.util.Objects', 'java.util.Optional', 'java.util.stream.IntStream', 'java.lang.String.format'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| MongoSaver | class |  |



## Class MongoSaver

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | MongoSaver |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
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

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| list | Collection<Checkpoint> |  |
| get | Optional<Checkpoint> |  |
| put | RunnableConfig |  |
| clear | boolean |  |




