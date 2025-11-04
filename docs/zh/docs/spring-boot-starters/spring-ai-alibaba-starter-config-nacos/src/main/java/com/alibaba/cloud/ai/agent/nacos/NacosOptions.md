# 基础信息

|      |      |
|------|------|
| 名称 | NacosOptions |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/NacosOptions.java |
| 包名 | com.alibaba.cloud.ai.agent.nacos |
| 依赖项 | ['java.util.Properties', 'com.alibaba.cloud.ai.mcp.nacos.service.NacosMcpOperationService', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.client.config.NacosConfigService', 'com.alibaba.nacos.common.utils.StringUtils', 'com.alibaba.nacos.maintainer.client.ai.AiMaintainerService', 'com.alibaba.nacos.maintainer.client.ai.NacosAiMaintainerServiceImpl', 'lombok.Data'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosOptions | class |  |



## 类 NacosOptions

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | NacosOptions |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| agentBaseEncrypted | boolean |  |
| nacosConfigService | NacosConfigService |  |
| mcpServersEncrypted | boolean |  |
| mcpOperationService | NacosMcpOperationService |  |
| modelEncrypted | boolean |  |
| promptKey | String |  |
| nacosAiMaintainerService | AiMaintainerService |  |
| encrypted | boolean |  |
| promptEncrypted | boolean |  |
| observationConfiguration | ObservationConfiguration |  |
| agentName | String |  |
| mcpNamespace | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| encryptParamInit | void |  |




