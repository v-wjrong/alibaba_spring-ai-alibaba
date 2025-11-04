# 基础信息

|      |      |
|------|------|
| 名称 | AgentCardConverterUtil |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/registry/nacos/utils/AgentCardConverterUtil.java |
| 包名 | com.alibaba.cloud.ai.a2a.registry.nacos.utils |
| 依赖项 | ['java.util.List', 'java.util.Map', 'java.util.stream.Collectors', 'com.alibaba.nacos.api.ai.model.a2a.AgentCapabilities', 'com.alibaba.nacos.api.ai.model.a2a.AgentCard', 'com.alibaba.nacos.api.ai.model.a2a.AgentInterface', 'com.alibaba.nacos.api.ai.model.a2a.AgentProvider', 'com.alibaba.nacos.api.ai.model.a2a.AgentSkill', 'com.alibaba.nacos.api.ai.model.a2a.SecurityScheme', 'com.alibaba.nacos.common.utils.JacksonUtils', 'com.fasterxml.jackson.core.type.TypeReference'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AgentCardConverterUtil | class |  |



## 类 AgentCardConverterUtil

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AgentCardConverterUtil |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| convertToNacosAgentCard | AgentCard |  |
| convertToNacosAgentCapabilities | AgentCapabilities |  |
| convertToNacosAgentInterfaces | List<AgentInterface> |  |
| convertToNacosAgentSkill | AgentSkill |  |
| convertToA2aAgentCapabilities | io.a2a.spec.AgentCapabilities |  |
| transferAgentInterface | io.a2a.spec.AgentInterface |  |
| convertToA2aAgentInterfaces | List<io.a2a.spec.AgentInterface> |  |
| convertToA2aAgentCard | io.a2a.spec.AgentCard |  |
| transferAgentSkill | io.a2a.spec.AgentSkill |  |
| convertToA2aAgentSecuritySchemes | Map<String, io.a2a.spec.SecurityScheme> |  |
| convertToNacosAgentInterface | AgentInterface |  |
| convertToNacosAgentProvider | AgentProvider |  |
| convertToA2aAgentSkills | List<io.a2a.spec.AgentSkill> |  |
| convertToA2aAgentProvider | io.a2a.spec.AgentProvider |  |
| convertToNacosSecuritySchemes | Map<String, SecurityScheme> |  |




