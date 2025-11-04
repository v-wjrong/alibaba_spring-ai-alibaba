# Basic Information

|      |      |
|------|------|
| Name | FlowAgent |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/FlowAgent.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.flow.agent |
| Dependencies | ['java.util.List', 'java.util.Map', 'com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.CompiledGraph', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowGraphBuilder', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.scheduling.ScheduleConfig', 'com.alibaba.cloud.ai.graph.scheduling.ScheduledAgentTask', 'com.alibaba.cloud.ai.graph.utils.Messageutils.convertToMessages'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| FlowAgent | class |  |



## Class FlowAgent

|      |      |
|------|------|
| Access Modifier | public abstract |
| Type | class |
| Name | FlowAgent |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| interruptBefore | List<String> |  |
| subAgents | List<Agent> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| createInputMap | Map<String, Object> |  |
| compileConfig | CompileConfig |  |
| asStateGraph | StateGraph |  |
| schedule | ScheduledAgentTask |  |
| subAgents | List<Agent> |  |
| buildSpecificGraph | StateGraph |  |
| initGraph | StateGraph |  |




