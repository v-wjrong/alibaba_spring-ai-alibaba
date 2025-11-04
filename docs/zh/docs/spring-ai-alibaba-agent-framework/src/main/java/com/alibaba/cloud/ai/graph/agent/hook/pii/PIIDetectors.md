# 基础信息

|      |      |
|------|------|
| 名称 | PIIDetectors |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/pii/PIIDetectors.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.hook.pii |
| 依赖项 | ['java.net.InetAddress', 'java.util.ArrayList', 'java.util.List', 'java.util.regex.Matcher', 'java.util.regex.Pattern'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PIIDetectors | class |  |



## 类 PIIDetectors

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | PIIDetectors |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| MAC_ADDRESS_PATTERN =			Pattern.compile("\\b([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})\\b") | Pattern |  |
| URL_PATTERN =			Pattern.compile("\\bhttps?://[\\w\\-]+(\\.[\\w\\-]+)+[/#?]?.*?\\b") | Pattern |  |
| IPV4_PATTERN =			Pattern.compile("\\b(?:[0-9]{1,3}\\.){3}[0-9]{1,3}\\b") | Pattern |  |
| CREDIT_CARD_PATTERN =			Pattern.compile("\\b\\d{4}[\\s-]?\\d{4}[\\s-]?\\d{4}[\\s-]?\\d{4}\\b") | Pattern |  |
| EMAIL_PATTERN =			Pattern.compile("\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Z|a-z]{2,}\\b") | Pattern |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| creditCardDetector | PIIDetector |  |
| macAddressDetector | PIIDetector |  |
| ipDetector | PIIDetector |  |
| emailDetector | PIIDetector |  |
| urlDetector | PIIDetector |  |
| regexDetector | PIIDetector |  |
| passesLuhn | boolean |  |




