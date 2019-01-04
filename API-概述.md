通过网关+API的方式实现OTC的对接  

1. 出金
2. 入金 
3. 同步资产

订单接口列表和申诉接口列表，要进行签名调用。

概览

## 网关&接口列表
| 接口名称 | 请求方法   | 访问方式| 类型  |描述|需要验签
| ---|---| ---- | ---- |---- | ---  |
| 获取账户信息 | /v1/api/open/account|API|POST  Content-Type:application-json|获取账户信息|Y|
| 获取币种参考价 | /v1/api/open/price|API|POST Content-Type:application-json|获取币种参考价|Y|
| 订单详情 | /v1/api/open/order/detail|API|POST Content-Type:application-json|获取币种参考价|Y|
| 出金下单 | /v1/api/open/order/sell|API|POST Content-Type:application-json|卖币下单|Y|
| 出金订单详情 | /gateway/v1/receive|网关|GET|卖币下单|Y|
| 入金下单 & 详情 | /gateway/v1/pay|网关|GET|卖币下单|Y|