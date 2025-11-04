# Basic Information

|      |      |
|------|------|
| Name | ParallelAgent |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/ParallelAgent.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.flow.agent |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowAgentBuilder', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowGraphBuilder', 'com.alibaba.cloud.ai.graph.agent.flow.enums.FlowAgentEnum', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.HashMap', 'java.util.HashSet', 'java.util.List', 'java.util.Map', 'java.util.Set'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ParallelAgent | class |  |



## Class ParallelAgent

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ParallelAgent |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| maxConcurrency | Integer |  |
| mergeStrategy | MergeStrategy |  |
| logger = LoggerFactory.getLogger(ParallelAgent.class) | Logger |  |
| mergeOutputKey | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| mergeStrategy | MergeStrategy |  |
| mergeOutputKey | String |  |
| builder | ParallelAgentBuilder |  |
| maxConcurrency | Integer |  |
| buildSpecificGraph | StateGraph |  |




