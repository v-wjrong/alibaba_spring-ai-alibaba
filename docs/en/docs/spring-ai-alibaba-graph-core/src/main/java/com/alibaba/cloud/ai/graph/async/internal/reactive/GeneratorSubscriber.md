# Basic Information

|      |      |
|------|------|
| Name | GeneratorSubscriber |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/async/internal/reactive/GeneratorSubscriber.java |
| Package Name | com.alibaba.cloud.ai.graph.async.internal.reactive |
| Dependencies | ['com.alibaba.cloud.ai.graph.async.AsyncGenerator', 'com.alibaba.cloud.ai.graph.async.AsyncGeneratorQueue', 'java.util.Optional', 'java.util.concurrent.BlockingQueue', 'java.util.concurrent.Flow', 'java.util.function.Supplier'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GeneratorSubscriber | class |  |



## Class GeneratorSubscriber

|      |      |
|------|------|
| Access Modifier | @Deprecated;public |
| Type | class |
| Name | GeneratorSubscriber |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| mapResult | Supplier<Object> |  |
| delegate | AsyncGeneratorQueue.Generator<T> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| mapResult | Optional<Supplier<Object>> |  |
| onNext | void |  |
| onSubscribe | void |  |
| onError | void |  |
| onComplete | void |  |
| next | Data<T> |  |




