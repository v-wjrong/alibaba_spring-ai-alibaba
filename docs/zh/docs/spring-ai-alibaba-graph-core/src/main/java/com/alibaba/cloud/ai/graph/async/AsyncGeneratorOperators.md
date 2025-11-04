# 基础信息

|      |      |
|------|------|
| 名称 | AsyncGeneratorOperators |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/async/AsyncGeneratorOperators.java |
| 包名 | com.alibaba.cloud.ai.graph.async |
| 依赖项 | ['java.util.List', 'java.util.concurrent.CompletableFuture', 'java.util.concurrent.Executor', 'java.util.function.BiConsumer', 'java.util.function.Consumer', 'java.util.function.Function', 'java.util.function.Predicate', 'java.util.concurrent.CompletableFuture.completedFuture'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AsyncGeneratorOperators | interface |  |



## 类 AsyncGeneratorOperators

|      |      |
|------|------|
| 访问范围 | @Deprecated;public |
| 类型 | interface |
| 名称 | AsyncGeneratorOperators |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| flatMap | AsyncGenerator<U> |  |
| executor | Executor |  |
| map | AsyncGenerator<U> |  |
| next | AsyncGenerator.Data<E> |  |
| filter | AsyncGenerator<E> |  |
| forEachAsync | CompletableFuture<Object> |  |
| collectAsync | CompletableFuture<R> |  |




