# Basic Information

|      |      |
|------|------|
| Name | EnhancedParallelResultAggregator |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/node/EnhancedParallelResultAggregator.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.flow.node |
| Dependencies | ['com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.action.NodeAction', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.agent.flow.agent.ParallelAgent', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| EnhancedParallelResultAggregator | class |  |



## Class EnhancedParallelResultAggregator

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | EnhancedParallelResultAggregator |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| outputKey | String |  |
| logger = LoggerFactory.getLogger(EnhancedParallelResultAggregator.class) | Logger |  |
| mergeStrategy | Object |  |
| subAgents | List<BaseAgent> |  |
| maxConcurrency | Integer |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| apply | Map<String, Object> |  |




