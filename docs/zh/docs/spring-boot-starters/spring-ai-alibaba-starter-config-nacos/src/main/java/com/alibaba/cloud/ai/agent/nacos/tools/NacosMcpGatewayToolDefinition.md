# 基础信息

|      |      |
|------|------|
| 名称 | NacosMcpGatewayToolDefinition |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/tools/NacosMcpGatewayToolDefinition.java |
| 包名 | com.alibaba.cloud.ai.agent.nacos.tools |
| 依赖项 | ['com.alibaba.nacos.api.ai.model.mcp.McpServerRemoteServiceConfig', 'com.alibaba.nacos.api.ai.model.mcp.McpToolMeta', 'com.alibaba.nacos.common.utils.JacksonUtils', 'com.alibaba.nacos.common.utils.StringUtils', 'com.fasterxml.jackson.annotation.JsonIgnoreProperties', 'org.springframework.ai.tool.support.ToolUtils', 'org.springframework.util.Assert'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosMcpGatewayToolDefinition | class |  |



## 类 NacosMcpGatewayToolDefinition

|      |      |
|------|------|
| 访问范围 | @JsonIgnoreProperties(ignoreUnknown = true);public |
| 类型 | class |
| 名称 | NacosMcpGatewayToolDefinition |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| toolMeta | McpToolMeta |  |
| remoteServerConfig | McpServerRemoteServiceConfig |  |
| inputSchema | Object |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getProtocol | String |  |
| getName | String |  |
| getEnabled | Boolean |  |
| getInputSchema | Object |  |
| setDescription | void |  |
| name | String |  |
| setRemoteServerConfig | void |  |
| setVersion | void |  |
| getDescription | String |  |
| setEnabled | void |  |
| inputSchema | String |  |
| description | String |  |
| getRemoteServerConfig | McpServerRemoteServiceConfig |  |
| setInputSchema | void |  |
| getVersion | String |  |
| builder | Builder |  |
| setName | void |  |
| setProtocol | void |  |
| getToolMeta | McpToolMeta |  |
| setToolMeta | void |  |




