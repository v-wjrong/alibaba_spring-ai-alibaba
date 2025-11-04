# 基础信息

|      |      |
|------|------|
| 名称 | BaseAgent |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/BaseAgent.java |
| 包名 | com.alibaba.cloud.ai.graph.agent |
| 依赖项 | ['com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.internal.node.Node', 'java.lang.reflect.Type'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| BaseAgent | class |  |



## 类 BaseAgent

|      |      |
|------|------|
| 访问范围 | public abstract |
| 类型 | class |
| 名称 | BaseAgent |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| outputKeyStrategy | KeyStrategy |  |
| outputType | Class<?> |  |
| includeContents | boolean |  |
| returnReasoningContents | boolean |  |
| inputType | Type |  |
| outputKey | String |  |
| inputSchema | String |  |
| outputSchema | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| isIncludeContents | boolean |  |
| getOutputKey | String |  |
| getInputSchema | String |  |
| getOutputSchema | String |  |
| asNode | Node |  |
| getOutputKeyStrategy | KeyStrategy |  |
| setInputType | void |  |
| setOutputSchema | void |  |
| setOutputKeyStrategy | void |  |
| getInputType | Type |  |
| setOutputKey | void |  |
| setInputSchema | void |  |
| setIncludeContents | void |  |
| isReturnReasoningContents | boolean |  |
| setReturnReasoningContents | void |  |




