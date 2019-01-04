## 查询价格接口

```
POST /v1/api/open/price
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|variety|是|string|币种|usdt|usdt|
|currency|是|string|法币类型||CNY|
|AccessKeyId|是|string|KeyId| |即Access Key， [如何获取Access Key](https://github.com/bddpay/APIDOC/wiki/API%E7%AD%BE%E5%90%8D%E6%9C%BA%E5%88%B6#%E8%8E%B7%E5%8F%96%E7%AD%BE%E5%90%8D%E7%94%A8%E7%9A%84access-key%E5%92%8Csecret-key)|
|SignatureVersion|是|int|签名版本|1|1|
|SignatureMethod|是|string|签名方法|HmacSHA256|HmacSHA256|
|Timestamp|是|string|UTC时间戳| |2018-10-26T08:55:45|
|Signature|是|string|签名| | [见API签名方法](https://github.com/bddpay/APIDOC/wiki/API%E7%AD%BE%E5%90%8D%E6%9C%BA%E5%88%B6#api%E7%AD%BE%E5%90%8D%E6%96%B9%E6%B3%95)|

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体，为订单信息 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
| variety|string| 币种代码|
| currency |string| 货币代码 |
| buy |string| 入金价格|
| sell |string| 出金价格|



### 请求示例:
```
{
    "variety": "usdt",
    "currency": "CNY"
   "AccessKeyId":"sdfsdfsd",
    "SignatureVersion":"1",
    "SignatureMethod":"HmacSHA256", 	
    "Timestamp":"2018-12-18T11:34:53",
    "Signature":"sdfsdfsdfsdsdf"
}
```
### 响应示例:
```
{
    "body": {
        "variety": "usdt",
        "currency": "CNY"
        "buy": "1000.00000000", 
        "sell": "1000.00000000"
    }, 
    "code": 200, 
    "msg": null
}
```

## 获取账户信息

```
POST /v1/api/open/account
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|AccessKeyId|是|string|KeyId| |即Access Key， [如何获取Access Key](https://github.com/bddpay/APIDOC/wiki/API%E7%AD%BE%E5%90%8D%E6%9C%BA%E5%88%B6#%E8%8E%B7%E5%8F%96%E7%AD%BE%E5%90%8D%E7%94%A8%E7%9A%84access-key%E5%92%8Csecret-key)|
|SignatureVersion|是|int|签名版本|1|1|
|SignatureMethod|是|string|签名方法|HmacSHA256|HmacSHA256|
|Timestamp|是|string|UTC时间戳| |2018-10-26T08:55:45|
|Signature|是|string|签名| | [见API签名方法](https://github.com/bddpay/APIDOC/wiki/API%E7%AD%BE%E5%90%8D%E6%9C%BA%E5%88%B6#api%E7%AD%BE%E5%90%8D%E6%96%B9%E6%B3%95)|

### 响应数据:

|参数名称|是否必须|类型|描述
|---|---|----|----|
|code|是|int|调用状态，成功 code = 200 |
|body|是|json| 消息体，为订单信息 |
|msg |否|string| 错误信息|

**body的数据**

|参数名称|类型|描述
|---|----|----|
| varietyCode|string| 币种代码|
| balance |string| 余额，余额=可用+冻结|
| available |string| 可用|
| freeze| string|冻结|

### 请求示例:
```
{
    "AccessKeyId":"sdfsdfsd",
    "SignatureVersion":"1",
    "SignatureMethod":"HmacSHA256", 	
    "Timestamp":"2018-12-18T11:34:53",
    "Signature":"sdfsdfsdfsdsdf"
}
```
### 响应示例:
```
{
    "body": [
        {
          varietyCode:"usdt",
          balance:"200",
          available:"100",
          freeze:"100"
        }
     ], 
    "code": 200, 
    "msg": null
}
```


