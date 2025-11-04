# Basic Information

|      |      |
|------|------|
| Name | PIIDetectors |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/hook/pii/PIIDetectors.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.hook.pii |
| Dependencies | ['java.net.InetAddress', 'java.util.ArrayList', 'java.util.List', 'java.util.regex.Matcher', 'java.util.regex.Pattern'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PIIDetectors | class |  |



## Class PIIDetectors

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | PIIDetectors |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| MAC_ADDRESS_PATTERN =			Pattern.compile("\\b([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})\\b") | Pattern |  |
| URL_PATTERN =			Pattern.compile("\\bhttps?://[\\w\\-]+(\\.[\\w\\-]+)+[/#?]?.*?\\b") | Pattern |  |
| IPV4_PATTERN =			Pattern.compile("\\b(?:[0-9]{1,3}\\.){3}[0-9]{1,3}\\b") | Pattern |  |
| CREDIT_CARD_PATTERN =			Pattern.compile("\\b\\d{4}[\\s-]?\\d{4}[\\s-]?\\d{4}[\\s-]?\\d{4}\\b") | Pattern |  |
| EMAIL_PATTERN =			Pattern.compile("\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Z|a-z]{2,}\\b") | Pattern |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| creditCardDetector | PIIDetector |  |
| macAddressDetector | PIIDetector |  |
| ipDetector | PIIDetector |  |
| emailDetector | PIIDetector |  |
| urlDetector | PIIDetector |  |
| regexDetector | PIIDetector |  |
| passesLuhn | boolean |  |




