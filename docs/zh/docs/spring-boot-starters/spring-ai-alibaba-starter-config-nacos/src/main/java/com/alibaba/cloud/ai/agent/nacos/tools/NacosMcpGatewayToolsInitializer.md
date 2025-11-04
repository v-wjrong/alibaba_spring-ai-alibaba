# 基础信息

|      |      |
|------|------|
| 名称 | NacosMcpGatewayToolsInitializer |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/tools/NacosMcpGatewayToolsInitializer.java |
| 包名 | com.alibaba.cloud.ai.agent.nacos.tools |
| 依赖项 | ['java.util.ArrayList', 'java.util.List', 'java.util.Map', 'com.alibaba.cloud.ai.agent.nacos.vo.McpServersVO', 'com.alibaba.cloud.ai.mcp.nacos.service.NacosMcpOperationService', 'com.alibaba.nacos.api.ai.model.mcp.McpServerDetailInfo', 'com.alibaba.nacos.api.ai.model.mcp.McpServerRemoteServiceConfig', 'com.alibaba.nacos.api.ai.model.mcp.McpTool', 'com.alibaba.nacos.api.ai.model.mcp.McpToolMeta', 'com.alibaba.nacos.api.ai.model.mcp.McpToolSpecification', 'org.apache.commons.collections.CollectionUtils', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.ai.tool.ToolCallback'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosMcpGatewayToolsInitializer | class |  |



## 类 NacosMcpGatewayToolsInitializer

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | NacosMcpGatewayToolsInitializer |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nacosMcpOperationService | NacosMcpOperationService |  |
| mcpServers | List<McpServersVO.McpServerVO> |  |
| logger = LoggerFactory.getLogger(NacosMcpGatewayToolsInitializer.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| parseToolsFromMcpServerDetailInfo | List<ToolCallback> |  |
| initializeTools | List<ToolCallback> |  |




