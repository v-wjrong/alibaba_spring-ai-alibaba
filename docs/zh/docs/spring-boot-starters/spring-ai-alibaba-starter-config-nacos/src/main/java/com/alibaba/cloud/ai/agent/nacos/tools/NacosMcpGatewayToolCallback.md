# 基础信息

|      |      |
|------|------|
| 名称 | NacosMcpGatewayToolCallback |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/tools/NacosMcpGatewayToolCallback.java |
| 包名 | com.alibaba.cloud.ai.agent.nacos.tools |
| 依赖项 | ['java.util.HashMap', 'java.util.Iterator', 'java.util.List', 'java.util.Map', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'com.alibaba.cloud.ai.agent.nacos.vo.McpServersVO', 'com.alibaba.cloud.ai.mcp.nacos.service.NacosMcpOperationService', 'com.alibaba.nacos.api.ai.model.mcp.McpEndpointInfo', 'com.alibaba.nacos.api.ai.model.mcp.McpServerRemoteServiceConfig', 'com.alibaba.nacos.api.ai.model.mcp.McpServiceRef', 'com.alibaba.nacos.api.config.listener.AbstractListener', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.common.utils.JacksonUtils', 'com.alibaba.nacos.shaded.com.google.common.collect.Maps', 'com.fasterxml.jackson.annotation.JsonInclude.Include', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.databind.DeserializationFeature', 'com.fasterxml.jackson.databind.JsonNode', 'com.fasterxml.jackson.databind.ObjectMapper', 'io.modelcontextprotocol.client.McpClient', 'io.modelcontextprotocol.client.McpSyncClient', 'io.modelcontextprotocol.client.transport.HttpClientSseClientTransport', 'io.modelcontextprotocol.spec.McpSchema', 'io.modelcontextprotocol.spec.McpSchema.CallToolResult', 'io.modelcontextprotocol.spec.McpSchema.InitializeResult', 'io.modelcontextprotocol.spec.McpSchema.TextContent', 'org.apache.poi.util.StringUtil', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.definition.ToolDefinition', 'org.springframework.lang.NonNull', 'org.springframework.util.CollectionUtils', 'org.springframework.util.StringUtils'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosMcpGatewayToolCallback | class |  |



## 类 NacosMcpGatewayToolCallback

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | NacosMcpGatewayToolCallback |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nacosMcpOperationService | NacosMcpOperationService |  |
| toolDefinition | NacosMcpGatewayToolDefinition |  |
| nacosConfigContent = new HashMap<>() | HashMap<String, String> |  |
| logger = LoggerFactory.getLogger(NacosMcpGatewayToolCallback.class) | Logger |  |
| objectMapper = new ObjectMapper() | ObjectMapper |  |
| NACOS_TEMPLATE_PATTERN = Pattern			.compile("\\{\\{\\s*\\$\\{nacos\\.([^}]+)\\}(\\.[\\w]+(?:\\.[\\w]+)*)?\\s*}}") | Pattern |  |
| TEMPLATE_PATTERN = Pattern.compile("\\{\\{\\s*(\\.[\\w]+(?:\\.[\\w]+)*)\\s*\\}\\}") | Pattern |  |
| nacosConfigListeners = new HashMap<>() | HashMap<String, AbstractListener> |  |
| mcpServerVO | McpServersVO.McpServerVO |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| handleMcpStreamProtocol | String |  |
| call | String |  |
| extractJsonValueFromNacos | String |  |
| getToolDefinition | ToolDefinition |  |
| getConfigContent | String |  |
| processNacosConfigRefTemplate | String |  |
| call | String |  |
| resolveNacosReference | String |  |
| close | void |  |
| resolvePathValue | String |  |
| processTemplateString | String |  |




