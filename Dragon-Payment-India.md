# API 文档
![image](https://github.com/dragonPayment/docs/blob/main/Dragon%20%E6%94%B6%E9%93%B6%E5%8F%B0%2B%E4%B8%80%E7%B1%BB.png)

**Telegram** : xunger88

**api请求地址** : https://dragon.upi/api

## 验签说明

1.您需要按升序对所有参数进行排序，并添加“&”符号作为分隔符( **去除值为空字段，为空字段不参与签名** )

 输出如下：
```
key1=1&key2=usuua&key3=https://www.fasfrt.com/&key4=test123460111&key5=https://pay.asqwwqqwas.com/pay/index.html&timestamp=202105042345123&key6=12122112
```

2.将secret拼接在字符串最后

输出如下：
```
key1=1&key2=usuua&key3=https://www.fasfrt.com/&key4=test123460111&key5=https://pay.asqwwqqwas.com/pay/index.html&timestamp=202105042345123&key6=12122112&secret=123123
```

3.用md5方式16进制加密

输出如下：
```
7280f1678b688e0973b5e70b1c8ad423
```

4.将MD5后得值转大写

```
7280F1678B688E0973B5E70B1C8AD423
```


## 余额查询


**接口地址**:`/inr/balance/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "sign": "",
  "timestamp": ""
}
```


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|timestamp|时间戳(时区:上海时区,单位:毫秒)，每次提交3s内有效|query|true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|JSONObject|
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码1|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;balance|商户余额|string||
|&emsp;&emsp;platDate|平台时间|string||
|&emsp;&emsp;sign|sign|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 1,
	"data": {
		"balance": "100",
		"platDate": "",
		"sign": ""
	},
	"msg": ""
}
```


## 代付


**接口地址**:`/inr/payment`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "amount": "",
  "appKey": "",
  "callbackUrl": "",
  "cardNo": "",
  "ifsc": "",
  "nonce": "",
  "orderId": "",
  "param": "",
  "personName": "",
  "sign": "",
  "timestamp": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|vo|vo|body|true|JSONObject|JSONObject|
|&emsp;&emsp;amount|代付金额||true|string||
|&emsp;&emsp;appKey|appKey||true|string||
|&emsp;&emsp;callbackUrl|回调地址||true|string||
|&emsp;&emsp;cardNo|卡号||true|string||
|&emsp;&emsp;ifsc|ifsc||true|string||
|&emsp;&emsp;nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||true|string||
|&emsp;&emsp;orderId|商户订单号||true|string||
|&emsp;&emsp;param|额外参数||true|string||
|&emsp;&emsp;personName|收款人姓名||true|string||
|&emsp;&emsp;sign|sign||true|string||
|&emsp;&emsp;timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效||true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«JSONObject»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;amount|代付金额-字符串传递,避免损失精度|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderId|商户订单号|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 1,
	"data": {
		"amount": "",
		"commission": "",
		"orderId": ""
	},
	"msg": ""
}
```


## 代付查询

**接口地址**:`/inr/payment/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "orderId": "",
  "sign": "",
  "timestamp": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效|query|true|string||
|orderId|商户订单号|query|true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«JSONObject»|
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;amount|代付金额|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;msg|失败信息，成功返回success,失败返回失败原因|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;status|代付状态（0:代付中,1:成功,2:失败）|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"amount": "",
		"commission": "",
		"msg": "",
		"orderId": "",
		"param": "",
		"sign": "",
		"status": ""
	},
	"msg": ""
}
```


## 代收


**接口地址**:`/inr/recharge`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求示例**:


```javascript
{
  "appKey": "",
  "callbackUrl": "",
  "nonce": "",
  "orderAmount": "",
  "orderId": "",
  "param": "",
  "sign": "",
  "skipUrl": "",
  "timestamp": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|vo|vo|body|true|JSONObject|JSONObject|
|&emsp;&emsp;appKey|appKey||true|string||
|&emsp;&emsp;callbackUrl|回调地址||true|string||
|&emsp;&emsp;nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||true|string||
|&emsp;&emsp;orderAmount|订单金额-字符串传递,避免损失精度||true|string||
|&emsp;&emsp;orderId|商户订单号||true|string||
|&emsp;&emsp;param|额外参数||true|string||
|&emsp;&emsp;sign|sign||true|string||
|&emsp;&emsp;skipUrl|跳转地址||true|string||
|&emsp;&emsp;timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效||true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«JSONObject»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;rechargeUrl|付款地址|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"orderAmount": "",
		"orderId": "",
		"rechargeUrl": ""
	},
	"msg": ""
}
```


## 代收查询

**接口地址**:`/inr/recharge/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "orderId": "",
  "sign": "",
  "timestamp": ""
}
```

**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效|query|true|string||
|orderId|商户订单号|query|true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«CollectionCallVO»|
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;amount|实收金额|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderAmount|订单金额|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;status|代收状态（0:失败,1:成功）|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"amount": "",
		"commission": "",
		"orderAmount": "",
		"orderId": "",
		"param": "",
		"sign": "",
		"status": ""
	},
	"msg": ""
}
```


## utr补单


**接口地址**:`/inr/utr/order`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "orderId": "",
  "sign": "",
  "timestamp": "",
  "utr": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|vo|vo|body|true|JSONObject|JSONObject|
|&emsp;&emsp;appKey|appKey||true|string||
|&emsp;&emsp;nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||true|string||
|&emsp;&emsp;orderId|商户订单号||true|string||
|&emsp;&emsp;sign|sign||true|string||
|&emsp;&emsp;timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效||true|string||
|&emsp;&emsp;utr|utr||true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«UtrOrderCallVO»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;msg|补单描述|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;sign||string||
|&emsp;&emsp;spayId|平台订单号|string||
|&emsp;&emsp;status|补单状态：1补单成功，2补单失败|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"msg": "",
		"orderId": "",
		"sign": "",
		"spayId": "",
		"status": ""
	},
	"msg": ""
}
```


## utr查询


**接口地址**:`/inr/utr/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "sign": "",
  "timestamp": "",
  "utr": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效|query|true|string||
|utr|utr|query|true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«JSONObject»|
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;msg|utr描述|string||
|&emsp;&emsp;orderId|当状态等于1时，且匹配单号为你方订单号时返回|string||
|&emsp;&emsp;sign||string||
|&emsp;&emsp;status|utr状态：0未收到，1已匹配，2可补单|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 1,
	"data": {
		"msg": "",
		"orderId": "",
		"sign": "",
		"status": ""
	},
	"msg": ""
}
```


## 代付回调


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|&emsp;&emsp;amount|代付金额|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;msg|失败信息，成功返回success,失败返回失败原因|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;status|代付状态（0:代付中,1:成功,2:失败）|string||



**请求示例**:
```javascript
{
                "amount": "",
		"commission": "",
		"msg": "",
		"orderId": "",
		"param": "",
		"sign": "",
		"status": ""
}
```

**响应示例**:

收到回调，无论订单成功或失败，请立即返回字符串 success ,否则会认为请求失败，将会每间隔3s连续请求3次

```javascript
success
```


## 代收回调


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|&emsp;&emsp;amount|实收金额|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderAmount|订单金额|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;status|代收状态（0:失败,1:成功）|string||


**请求示例**:
```javascript
{
                "amount": "",
		"commission": "",
		"orderAmount": "",
		"orderId": "",
		"param": "",
		"sign": "",
		"status": ""
}
```


**响应示例**:

收到回调，无论订单成功或失败，请立即返回字符串 success ,否则会认为请求失败，将会每间隔3s连续请求3次

```javascript
success
```