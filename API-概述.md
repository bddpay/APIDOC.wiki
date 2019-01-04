通过网关+API的方式实现OTC的对接  

1. 出金
2. 入金 
3. 同步资产

订单接口列表和申诉接口列表，要进行签名调用。

概览

## 网关&接口列表
| 接口名称 | 请求方法   | 访问方式| 类型  |描述|需要验签
| ---|---| ---- | ---- |---- | ---  |
| 获取账户信息 | [/v1/api/open/account](https://github.com/bddpay/APIDOC/wiki/%E5%85%B6%E4%BB%96API%E6%8E%A5%E5%8F%A3#%E8%8E%B7%E5%8F%96%E8%B4%A6%E6%88%B7%E4%BF%A1%E6%81%AF)|API|POST  Content-Type:application-json|获取账户信息|Y|
| 获取币种参考价 | [/v1/api/open/price](https://github.com/bddpay/APIDOC/wiki/%E5%85%B6%E4%BB%96API%E6%8E%A5%E5%8F%A3#%E6%9F%A5%E8%AF%A2%E4%BB%B7%E6%A0%BC%E6%8E%A5%E5%8F%A3)|API|POST Content-Type:application-json|获取币种参考价|Y|
| 订单详情 | [/v1/api/open/order/detail](https://github.com/bddpay/APIDOC/wiki/%E5%85%B6%E4%BB%96API%E6%8E%A5%E5%8F%A3#%E8%8E%B7%E5%8F%96%E8%AE%A2%E5%8D%95%E8%AF%A6%E6%83%85)|API|POST Content-Type:application-json|获取币种参考价|Y|
| 出金下单 | [/v1/api/open/order/sell](https://github.com/bddpay/APIDOC/wiki/%E5%87%BA%E9%87%91#%E5%87%BA%E9%87%91%E4%B8%8B%E5%8D%95%E5%9B%BE%E4%B8%AD%E7%AC%AC2%E6%AD%A5)|API|POST Content-Type:application-json|卖币下单|Y|
| 出金订单详情 | [/gateway/v1/receive](https://github.com/bddpay/APIDOC/wiki/%E5%87%BA%E9%87%91#%E7%BD%91%E5%85%B3%E5%87%BA%E9%87%91%E8%AE%A2%E5%8D%95%E8%AF%A6%E6%83%85-%E5%9B%BE%E4%B8%AD%E7%AC%AC5%E6%AD%A5)|网关|GET|卖币下单|Y|
| 入金下单 & 详情 | [/gateway/v1/pay](https://github.com/bddpay/APIDOC/wiki/%E5%85%A5%E9%87%91#%E7%BD%91%E5%85%B3%E4%B8%8B%E5%8D%95%E8%AE%A2%E5%8D%95%E8%AF%A6%E6%83%85-%E5%9B%BE%E4%B8%AD%E7%AC%AC2%E6%AD%A5)|网关|GET|卖币下单|Y|