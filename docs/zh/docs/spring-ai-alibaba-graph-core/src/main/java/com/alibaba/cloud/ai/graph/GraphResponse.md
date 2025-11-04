# 基础信息

|      |      |
|------|------|
| 名称 | GraphResponse |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/GraphResponse.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['java.util.HashMap', 'java.util.Map', 'java.util.Optional', 'java.util.concurrent.CompletableFuture', 'java.util.concurrent.CompletableFuture.completedFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GraphResponse | class |  |



## 类 GraphResponse

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GraphResponse |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| output | CompletableFuture<E> |  |
| metadata | Map<String, Object> |  |
| resultValue | Object |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getMetadata | T |  |
| isError | boolean |  |
| done | GraphResponse<E> |  |
| error | GraphResponse<E> |  |
| done | GraphResponse<E> |  |
| addMetadata | void |  |
| getAllMetadata | Map<String, Object> |  |
| done | GraphResponse<E> |  |
| of | GraphResponse<E> |  |
| of | GraphResponse<E> |  |
| resultValue | Optional<Object> |  |
| getOutput | CompletableFuture<E> |  |
| isDone | boolean |  |
| of | GraphResponse<E> |  |
| getMetadata | Object |  |
| of | GraphResponse<E> |  |
| error | GraphResponse<E> |  |
| hasMetadata | boolean |  |
| removeMetadata | Object |  |




