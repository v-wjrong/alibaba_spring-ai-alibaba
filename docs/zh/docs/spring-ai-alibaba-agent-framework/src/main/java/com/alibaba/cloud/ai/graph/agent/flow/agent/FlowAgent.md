# 基础信息

|      |      |
|------|------|
| 名称 | FlowAgent |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/FlowAgent.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.agent |
| 依赖项 | ['java.util.List', 'java.util.Map', 'com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.CompiledGraph', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowGraphBuilder', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.scheduling.ScheduleConfig', 'com.alibaba.cloud.ai.graph.scheduling.ScheduledAgentTask', 'com.alibaba.cloud.ai.graph.utils.Messageutils.convertToMessages'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| FlowAgent | class |  |



## 类 FlowAgent

|      |      |
|------|------|
| 访问范围 | public abstract |
| 类型 | class |
| 名称 | FlowAgent |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| interruptBefore | List<String> |  |
| subAgents | List<Agent> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| createInputMap | Map<String, Object> |  |
| compileConfig | CompileConfig |  |
| asStateGraph | StateGraph |  |
| schedule | ScheduledAgentTask |  |
| subAgents | List<Agent> |  |
| buildSpecificGraph | StateGraph |  |
| initGraph | StateGraph |  |




