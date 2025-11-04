# Basic Information

|      |      |
|------|------|
| Name | AsyncGeneratorOperators |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/async/AsyncGeneratorOperators.java |
| Package Name | com.alibaba.cloud.ai.graph.async |
| Dependencies | ['java.util.List', 'java.util.concurrent.CompletableFuture', 'java.util.concurrent.Executor', 'java.util.function.BiConsumer', 'java.util.function.Consumer', 'java.util.function.Function', 'java.util.function.Predicate', 'java.util.concurrent.CompletableFuture.completedFuture'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AsyncGeneratorOperators | interface |  |



## Class AsyncGeneratorOperators

|      |      |
|------|------|
| Access Modifier | @Deprecated;public |
| Type | interface |
| Name | AsyncGeneratorOperators |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| flatMap | AsyncGenerator<U> |  |
| executor | Executor |  |
| map | AsyncGenerator<U> |  |
| next | AsyncGenerator.Data<E> |  |
| filter | AsyncGenerator<E> |  |
| forEachAsync | CompletableFuture<Object> |  |
| collectAsync | CompletableFuture<R> |  |




