# Basic Information

|      |      |
|------|------|
| Name | KeyStrategyFactoryBuilder |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/KeyStrategyFactoryBuilder.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['java.util.HashMap', 'java.util.Map', 'java.util.function.Function', 'java.util.function.Predicate', 'java.util.regex.Pattern'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| KeyStrategyFactoryBuilder | class |  |



## Class KeyStrategyFactoryBuilder

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | KeyStrategyFactoryBuilder |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| strategies = new HashMap<>() | Map<String, KeyStrategy> |  |
| defaultStrategy = KeyStrategy.REPLACE | KeyStrategy |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| addPrefixStrategy | KeyStrategyFactoryBuilder |  |
| getStrategyCount | int |  |
| removeStrategy | KeyStrategyFactoryBuilder |  |
| addCustomStrategy | KeyStrategyFactoryBuilder |  |
| addStrategy | KeyStrategyFactoryBuilder |  |
| defaultStrategy | KeyStrategyFactoryBuilder |  |
| addStrategies | KeyStrategyFactoryBuilder |  |
| addStrategy | KeyStrategyFactoryBuilder |  |
| addSuffixStrategy | KeyStrategyFactoryBuilder |  |
| addPatternStrategy | KeyStrategyFactoryBuilder |  |
| addPredicateStrategy | KeyStrategyFactoryBuilder |  |
| addContainsStrategy | KeyStrategyFactoryBuilder |  |
| clearStrategies | KeyStrategyFactoryBuilder |  |
| hasStrategy | boolean |  |
| getStrategies | Map<String, KeyStrategy> |  |
| build | KeyStrategyFactory |  |




