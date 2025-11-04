# Basic Information

|      |      |
|------|------|
| Name | NacosMcpGatewayToolCallback |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/tools/NacosMcpGatewayToolCallback.java |
| Package Name | com.alibaba.cloud.ai.agent.nacos.tools |
| Dependencies | ['java.util.HashMap', 'java.util.Iterator', 'java.util.List', 'java.util.Map', 'java.util.regex.Matcher', 'java.util.regex.Pattern', 'com.alibaba.cloud.ai.agent.nacos.vo.McpServersVO', 'com.alibaba.cloud.ai.mcp.nacos.service.NacosMcpOperationService', 'com.alibaba.nacos.api.ai.model.mcp.McpEndpointInfo', 'com.alibaba.nacos.api.ai.model.mcp.McpServerRemoteServiceConfig', 'com.alibaba.nacos.api.ai.model.mcp.McpServiceRef', 'com.alibaba.nacos.api.config.listener.AbstractListener', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.common.utils.JacksonUtils', 'com.alibaba.nacos.shaded.com.google.common.collect.Maps', 'com.fasterxml.jackson.annotation.JsonInclude.Include', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.databind.DeserializationFeature', 'com.fasterxml.jackson.databind.JsonNode', 'com.fasterxml.jackson.databind.ObjectMapper', 'io.modelcontextprotocol.client.McpClient', 'io.modelcontextprotocol.client.McpSyncClient', 'io.modelcontextprotocol.client.transport.HttpClientSseClientTransport', 'io.modelcontextprotocol.spec.McpSchema', 'io.modelcontextprotocol.spec.McpSchema.CallToolResult', 'io.modelcontextprotocol.spec.McpSchema.InitializeResult', 'io.modelcontextprotocol.spec.McpSchema.TextContent', 'org.apache.poi.util.StringUtil', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.definition.ToolDefinition', 'org.springframework.lang.NonNull', 'org.springframework.util.CollectionUtils', 'org.springframework.util.StringUtils'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosMcpGatewayToolCallback | class |  |



## Class NacosMcpGatewayToolCallback

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | NacosMcpGatewayToolCallback |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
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

### Method List

| Name  | Type  | Description |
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




