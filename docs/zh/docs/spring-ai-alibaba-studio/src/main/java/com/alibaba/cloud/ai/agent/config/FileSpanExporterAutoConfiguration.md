# 基础信息

|      |      |
|------|------|
| 名称 | FileSpanExporterAutoConfiguration |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-studio/src/main/java/com/alibaba/cloud/ai/agent/config/FileSpanExporterAutoConfiguration.java |
| 包名 | com.alibaba.cloud.ai.agent.config |
| 依赖项 | ['com.alibaba.cloud.ai.agent.oltp.OtlpFileSpanExporter', 'com.alibaba.cloud.ai.agent.oltp.OtlpFileSpanExporterProvider', 'org.springframework.boot.actuate.autoconfigure.tracing.ConditionalOnEnabledTracing', 'org.springframework.boot.autoconfigure.condition.ConditionalOnClass', 'org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean', 'org.springframework.context.annotation.Bean', 'org.springframework.context.annotation.Configuration'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| FileSpanExporterAutoConfiguration | class |  |



## 类 FileSpanExporterAutoConfiguration

|      |      |
|------|------|
| 访问范围 | @Configuration;@ConditionalOnClass({OtlpFileSpanExporter.class});public |
| 类型 | class |
| 名称 | FileSpanExporterAutoConfiguration |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| outputSpanExporter | OtlpFileSpanExporter |  |




