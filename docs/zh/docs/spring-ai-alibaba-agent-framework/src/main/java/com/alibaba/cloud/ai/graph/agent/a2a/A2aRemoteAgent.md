# 基础信息

|      |      |
|------|------|
| 名称 | A2aRemoteAgent |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/a2a/A2aRemoteAgent.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.a2a |
| 依赖项 | ['com.alibaba.cloud.ai.graph', 'com.alibaba.cloud.ai.graph.SubGraphNode', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.internal.node.Node', 'com.alibaba.cloud.ai.graph.scheduling.ScheduleConfig', 'com.alibaba.cloud.ai.graph.scheduling.ScheduledAgentTask', 'com.alibaba.cloud.ai.graph.state.strategy.AppendStrategy', 'io.a2a.spec.AgentCard', 'java.util.HashMap', 'java.util.Objects', 'java.util.logging.Logger'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| A2aRemoteAgent | class |  |



## 类 A2aRemoteAgent

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | A2aRemoteAgent |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| agentCard | AgentCardWrapper |  |
| logger = Logger.getLogger(A2aRemoteAgent.class.getName()) | Logger |  |
| shareState | boolean |  |
| streaming | boolean |  |
| instruction | String |  |
| keyStrategyFactory | KeyStrategyFactory |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| builder | Builder |  |
| schedule | ScheduledAgentTask |  |
| initGraph | StateGraph |  |
| asNode | Node |  |




