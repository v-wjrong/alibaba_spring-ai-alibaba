# 基础信息

|      |      |
|------|------|
| 名称 | EnhancedParallelResultAggregator |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/node/EnhancedParallelResultAggregator.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.node |
| 依赖项 | ['com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.action.NodeAction', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.agent.flow.agent.ParallelAgent', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| EnhancedParallelResultAggregator | class |  |



## 类 EnhancedParallelResultAggregator

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | EnhancedParallelResultAggregator |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| outputKey | String |  |
| logger = LoggerFactory.getLogger(EnhancedParallelResultAggregator.class) | Logger |  |
| mergeStrategy | Object |  |
| subAgents | List<BaseAgent> |  |
| maxConcurrency | Integer |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| apply | Map<String, Object> |  |




