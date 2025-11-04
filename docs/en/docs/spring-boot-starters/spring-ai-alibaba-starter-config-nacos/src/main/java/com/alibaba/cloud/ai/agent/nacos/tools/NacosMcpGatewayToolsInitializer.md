# Basic Information

|      |      |
|------|------|
| Name | NacosMcpGatewayToolsInitializer |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/tools/NacosMcpGatewayToolsInitializer.java |
| Package Name | com.alibaba.cloud.ai.agent.nacos.tools |
| Dependencies | ['java.util.ArrayList', 'java.util.List', 'java.util.Map', 'com.alibaba.cloud.ai.agent.nacos.vo.McpServersVO', 'com.alibaba.cloud.ai.mcp.nacos.service.NacosMcpOperationService', 'com.alibaba.nacos.api.ai.model.mcp.McpServerDetailInfo', 'com.alibaba.nacos.api.ai.model.mcp.McpServerRemoteServiceConfig', 'com.alibaba.nacos.api.ai.model.mcp.McpTool', 'com.alibaba.nacos.api.ai.model.mcp.McpToolMeta', 'com.alibaba.nacos.api.ai.model.mcp.McpToolSpecification', 'org.apache.commons.collections.CollectionUtils', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.tool.ToolCallback'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosMcpGatewayToolsInitializer | class |  |



## Class NacosMcpGatewayToolsInitializer

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | NacosMcpGatewayToolsInitializer |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| nacosMcpOperationService | NacosMcpOperationService |  |
| mcpServers | List<McpServersVO.McpServerVO> |  |
| logger = LoggerFactory.getLogger(NacosMcpGatewayToolsInitializer.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| parseToolsFromMcpServerDetailInfo | List<ToolCallback> |  |
| initializeTools | List<ToolCallback> |  |




