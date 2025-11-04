# Basic Information

|      |      |
|------|------|
| Name | A2aRemoteAgent |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/a2a/A2aRemoteAgent.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.a2a |
| Dependencies | ['com.alibaba.cloud.ai.graph', 'com.alibaba.cloud.ai.graph.SubGraphNode', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.internal.node.Node', 'com.alibaba.cloud.ai.graph.scheduling.ScheduleConfig', 'com.alibaba.cloud.ai.graph.scheduling.ScheduledAgentTask', 'com.alibaba.cloud.ai.graph.state.strategy.AppendStrategy', 'io.a2a.spec.AgentCard', 'java.util.HashMap', 'java.util.Objects', 'java.util.logging.Logger'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aRemoteAgent | class |  |



## Class A2aRemoteAgent

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | A2aRemoteAgent |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| agentCard | AgentCardWrapper |  |
| logger = Logger.getLogger(A2aRemoteAgent.class.getName()) | Logger |  |
| shareState | boolean |  |
| streaming | boolean |  |
| instruction | String |  |
| keyStrategyFactory | KeyStrategyFactory |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| builder | Builder |  |
| schedule | ScheduledAgentTask |  |
| initGraph | StateGraph |  |
| asNode | Node |  |




