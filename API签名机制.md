# 获取签名用的Access Key和Secret Key
对于每一次HTTP或者HTTPS协议请求，我们会根据访问中的签名信息验证访问请求者身份。具体由使用Access Key和Secret Key对称加密验证实现。
其中Access Key是访问者身份，Secret Key是加密签名字符串和服务器端验证签名字符串的密钥，必须严格保密谨防泄露。

Access Key和Secret Key的获取通过

![](https://raw.githubusercontent.com/bddpay/APIDOC/master/intro_key.jpg)

# API签名方法
## 步骤 1. 构造规范化请求字符串

排序参数。排序规则以首字母顺序排序，排序参数包括 公共请求参数 和接口自定义参数，不包括公共请求参数中的 Signature 参数。
说明 当使用GET方法提交请求时，这些参数就是请求URL中的参数部分，即URL中 ? 之后由 & 连接的部分。
编码参数。使用UTF-8字符集按照 RFC3986 规则编码请求参数和参数取值，编码规则如下：
字符A~Z、a~z、0~9以及字符 -、_、.、~ 不编码。

其它字符编码成 %XY 的格式，其中 XY 是字符对应ASCII码的16进制。示例：半角双引号（"）对应 %22。

扩展的UTF-8字符，编码成 %XY%ZA… 的格式。

空格（ ）编码成 %20，而不是加号（+）。

该编码方式与 application/x-www-form-urlencoded MIME格式编码算法相似，但又有所不同。

如果您使用的是Java标准库中的 java.net.URLEncoder，可以先用标准库中 percentEncode 编码，随后将编码后的字符中加号（+）替换为 %20、星号（*）替换为 %2A、%7E 替换为波浪号（~），即可得到上述规则描述的编码字符串。

```
private static final String ENCODING = "UTF-8";
private static String percentEncode(String value) throws UnsupportedEncodingException {
return value != null ? URLEncoder.encode(value, ENCODING).replace("+", "%20").replace("*", "%2A").replace("%7E", "~") : null;
}
```

使用等号（=）连接编码后的请求参数和参数取值。
使用与号（&）连接编码后的请求参数，注意参数排序与 步骤1 一致。
现在，您得到了规范化请求字符串（CanonicalizedQueryString），其结构遵循 请求结构。

## 步骤 2. 构造签名字符串

构造待签名字符串 StringToSign。您可以同样使用 percentEncode 处理上一步构造的规范化请求字符串，规则如下：

```
StringToSign=
  HTTPMethod + "\n" + //HTTPMethod：发送请求的 HTTP 方法，例如 POST。
  HTTPHost  + "\n" + // 测试和正式地址不一样
  URI_PATH + "\n" + // 例如 获取账户信息  /v1/api/openotc/account
  CanonicalizedQueryString  //您的规范化请求字符串。例如 AccessKeyId=3dDnvhpbUP2I&SignatureMethod=HmacSHA256&SignatureVersion=1&Timestamp=2018-10-26T08%3A55%3A45&attach=%E8%AE%A2%E5%8D%95%20%2B%E7%BC%96%E5%8F%B79527&outOrderNo=20181026101528gqHSlFJ49BI7dPtNoE

```

## 步骤 3. 生成签名字符串

按照 RFC2104 的定义，计算待签名字符串 StringToSign 的HMAC-SHA256值。示例使用的是Java Base64编码方法。
Signature = encodeBase64String( HMAC-SHA256( SecretKey, StringToSign)，"UTF-8")


# 示例

## 签名参数

|参数名|描述|默认值|是否参与签名|示例值|
|---|---|---|---|---|
|AccessKeyId|KeyId| |是|3dDnvhpbUP2I|
|accessKeySecret|key| |是|QHqNZXZZ2XRm|
|SignatureVersion|签名版本|1|是|1|
|SignatureMethod|签名方法|HmacSHA256|是|HmacSHA256|
|Timestamp|UTC时间戳| |是|2018-10-26T08:55:45|
|Signature|签名结果| |否| |

## 签名步骤
* 组装参数列表字符串
* 组装待签名字符串
* 签名

### 组装参数列表字符串
* 把参与签名的签名参数加入原始参数列表
* 把新的参数列表的 key 按自然序排序
* 编码值 encodeURIComponent(value)
* 按 key1=value2&key2=values 拼接；

#### 示例：
参数列表：
```
{
    "outOrderNo": "20181026101528gqHSlFJ49BI7dPtNoE",
    "attach": "订单 +编号9527"
}
```
组装结果：
```
AccessKeyId=3dDnvhpbUP2I&SignatureMethod=HmacSHA256&SignatureVersion=1&Timestamp=2018-10-26T08%3A55%3A45&attach=%E8%AE%A2%E5%8D%95%20%2B%E7%BC%96%E5%8F%B79527&outOrderNo=20181026101528gqHSlFJ49BI7dPtNoE
```
说明：
encodeURIComponent(value) 与 javascript encodeURIComponent 函数结果一致，可在浏览器控制台用该函数测试；

### 组装待签名字符串
HTTP方法名大写、请求域名小写、请求URI、组装完的参数列表字符串，用 \n 组装成待签名的字符串；

#### 示例：
```
POST\nvcbotc.tzld.com\n/v1/api/openotc/order/buy\nAccessKeyId=3dDnvhpbUP2I&SignatureMethod=HmacSHA256&SignatureVersion=1&Timestamp=2018-10-26T08%3A55%3A45&attach=%E8%AE%A2%E5%8D%95%20%2B%E7%BC%96%E5%8F%B79527&outOrderNo=20181026101528gqHSlFJ49BI7dPtNoE
```

### 签名
encodeBase64String(HmacSHA256(strToSign, accessKeySecret), "UTF-8")
示例：
```
S4ErItdpKdHF4Rxwss3FZGBWJqkwT3iLzPIxfMrPzMU=
```

## 示例买币

### 原始参数：

```
{
  "outOrderNo": "201811011009150NOLpBHPBkwQqhfX16",
  "variety": "usdt",
  "currency": "CNY",
  "totalAmount": "100",
  "paymentType": "3"
}
```

### 每个请求都需要参与签名的参数，Timestamp：UTC时间 格式 2018-11-01T01:39:52

```
{
  "AccessKeyId": "jzbuptbq-vtnaauby-aj8q04vw-z1615",
  "SignatureMethod": "HmacSHA256",
  "SignatureVersion": 1,
  "Timestamp": "2018-11-01T01:39:52"
}

```

### 用于签名的参数

```
{
  "outOrderNo": "201811011009150NOLpBHPBkwQqhfX16",
  "variety": "usdt",
  "currency": "CNY",
  "totalAmount": "100",
  "paymentType": "3",
  "AccessKeyId": "jzbuptbq-vtnaauby-aj8q04vw-z1615",
  "SignatureMethod": "HmacSHA256",
  "SignatureVersion": 1,
  "Timestamp": "2018-11-01T01:39:52"
}

```

### 组装参数列表字符串

```
"AccessKeyId=jzbuptbq-vtnaauby-aj8q04vw-z1615&SignatureMethod=HmacSHA256&SignatureVersion=1&Timestamp=2018-11-01T01%3A39%3A52&currency=CNY&outOrderNo=201811011009150NOLpBHPBkwQqhfX16&paymentType=3&totalAmount=100&variety=usdt"

```

### 签名的字符串

```
"POST\nvcbotc.tzld.com\n/v1/api/openotc/order/buy\nAccessKeyId=jzbuptbq-vtnaauby-aj8q04vw-z1615&SignatureMethod=HmacSHA256&SignatureVersion=1&Timestamp=2018-11-01T01%3A39%3A52&currency=CNY&outOrderNo=201811011009150NOLpBHPBkwQqhfX16&paymentType=3&totalAmount=100&variety=usdt"

```

得到 qaUWgO36NYGTmlnuSAeNSBnm++y/QBuFaeX4sI4hOFw=


###  发送的请求 

Content-Type: application/json
        
{
  "outOrderNo": "201811011009150NOLpBHPBkwQqhfX16",
  "variety": "usdt",
  "currency": "CNY",
  "totalAmount": "100",
  "paymentType": "3",
  "AccessKeyId": "jzbuptbq-vtnaauby-aj8q04vw-z1615",
  "SignatureMethod": "HmacSHA256",
  "SignatureVersion": 1,
  "Timestamp": "2018-11-01T01:39:52",
  "Signature": "qaUWgO36NYGTmlnuSAeNSBnm++y/QBuFaeX4sI4hOFw="
}







