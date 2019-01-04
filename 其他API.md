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


## 获取账户信息

```
POST /v1/api/open/order/detail
```
### 请求参数:
|参数名称|是否必须|类型|描述|默认值|取值范围
|---|---|----|----|---|---|
|outOrderSn|是|string| 商户订单号||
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
|approveStatus|string||
|appealTime|string||
|sysType|string||
|payTime|string||
|appealStatus|string||
|cancelStatus|string||
|dealPrice|string||
|idNumber|string||
|type|string||
|appealDealTime|string||
|total|string||
|varietyId|string||
|endPayTime|string||
|currency|string||
|approveTime|string||
|applyTime|string||
|providerName|string||
|amount|string||
|paymentJson|string||
|merchantFee|string||
|mobile|string||
|confirmTime|string||
|appeal|string||
|appealId|string||
|endConfirmTime|string||
|outUid|string||
|cancelTime|string||
|createTime|string||
|varietyCode|string||
|outOrderSn|string||
|name|string||
|tradeSn|string||
|tradeId|string||
|paymentInfo|string||
|status|string||
|otcOrderSn|string||

### 请求示例:
```
{
    "outOrderSn":"os234234234",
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
	"code":200,
	"body":{
		"approveStatus":2,
		"sysType":2,
		"appealStatus":1,
		"dealPrice":"7.00",
		"idNumber":"150981197202284550",
		"type":1,
		"total":"7000.00",
		"varietyId":1,
		"endPayTime":4158298,
		"currency":1,
		"approveTime":1546576293000,
		"applyTime":1546576293000,
		"providerName":"xxxx",
		"amount":"1000.00000000",
		"paymentJson":[
			{
				"number":"18811478037",
				"name":"xxxx",
				"type":2,
				"url":"http://www.xxx.com/pay/7b9aaef27a1af3550e06f65174ab79d6%21small?OSSAccessKeyId=LTAIMoSidU9xd2Nv&Signature=JkxOYZ0hIoEQhMecdrRCPwBP3vo%3D&Expires=1546578093"
			},
			{
				"number":"6222620910029698556",
				"bank":"交通银行",
				"name":"xxxx,
				"bankName":"支行",
				"type":3
			}
		],
		"merchantFee":"0.00",
		"mobile":"",
		"outUid":"121212",
		"createTime":1546576293000,
		"varietyCode":"usdt",
		"outOrderSn":"7274c0c3-899b-4c7f-8f0c-743b0fd2c4c2",
		"name":"xxxx",
		"tradeSn":"B00000212",
		"tradeId":212,
		"status":2,
		"otcOrderSn":"OTC00164250"
	}
}
```


