# 基础信息

|      |      |
|------|------|
| 名称 | ParallelAgent |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/flow/agent/ParallelAgent.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.flow.agent |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowAgentBuilder', 'com.alibaba.cloud.ai.graph.agent.flow.builder.FlowGraphBuilder', 'com.alibaba.cloud.ai.graph.agent.flow.enums.FlowAgentEnum', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.HashMap', 'java.util.HashSet', 'java.util.List', 'java.util.Map', 'java.util.Set'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ParallelAgent | class |  |



## 类 ParallelAgent

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ParallelAgent |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| maxConcurrency | Integer |  |
| mergeStrategy | MergeStrategy |  |
| logger = LoggerFactory.getLogger(ParallelAgent.class) | Logger |  |
| mergeOutputKey | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| mergeStrategy | MergeStrategy |  |
| mergeOutputKey | String |  |
| builder | ParallelAgentBuilder |  |
| maxConcurrency | Integer |  |
| buildSpecificGraph | StateGraph |  |




