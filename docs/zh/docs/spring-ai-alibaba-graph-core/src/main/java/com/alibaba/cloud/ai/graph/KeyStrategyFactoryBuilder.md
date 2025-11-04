# 基础信息

|      |      |
|------|------|
| 名称 | KeyStrategyFactoryBuilder |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/KeyStrategyFactoryBuilder.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['java.util.HashMap', 'java.util.Map', 'java.util.function.Function', 'java.util.function.Predicate', 'java.util.regex.Pattern'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| KeyStrategyFactoryBuilder | class |  |



## 类 KeyStrategyFactoryBuilder

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | KeyStrategyFactoryBuilder |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| strategies = new HashMap<>() | Map<String, KeyStrategy> |  |
| defaultStrategy = KeyStrategy.REPLACE | KeyStrategy |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




