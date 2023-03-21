Welcome to the docs wiki!
# 开发平台


**简介**:开发平台


**HOST**:s10.z100.vip:16095


**联系人**:donnie


**Version**:1.0


**接口路径**:/v2/api-docs?group=开发平台


[TOC]






# 印度-接口文档


## 余额查询


**接口地址**:`/inr/balance/query`


**请求方式**:`GET`


**请求数据类型**:`application/x-www-form-urlencoded`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|false|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|false|string||
|sign|sign|query|false|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效|query|false|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«MerchantQueryVO»|
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|MerchantQueryVO|MerchantQueryVO|
|&emsp;&emsp;balance|商户余额|string||
|&emsp;&emsp;platDate|平台时间|string||
|&emsp;&emsp;sign|sign|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"balance": "",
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


**响应数据类型**:`*/*`


**接口描述**:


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
|vo|vo|body|true|PaymentCreateInVO|PaymentCreateInVO|
|&emsp;&emsp;amount|代付金额||false|string||
|&emsp;&emsp;appKey|appKey||false|string||
|&emsp;&emsp;callbackUrl|回调地址||false|string||
|&emsp;&emsp;cardNo|卡号||false|string||
|&emsp;&emsp;ifsc|ifsc||false|string||
|&emsp;&emsp;nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||false|string||
|&emsp;&emsp;orderId|商户订单号||false|string||
|&emsp;&emsp;param|额外参数||false|string||
|&emsp;&emsp;personName|收款人姓名||false|string||
|&emsp;&emsp;sign|sign||false|string||
|&emsp;&emsp;timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效||false|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«PaymentOutVO»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|PaymentOutVO|PaymentOutVO|
|&emsp;&emsp;amount|代付金额-字符串传递,避免损失精度|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderId|商户订单号|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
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


**请求方式**:`GET`


**请求数据类型**:`application/x-www-form-urlencoded`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|false|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|false|string||
|sign|sign|query|false|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效|query|false|string||
|orderId||query|false|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«PaymentCallVO»|
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|PaymentCallVO|PaymentCallVO|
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
|vo|vo|body|true|CollectionCreateInVO|CollectionCreateInVO|
|&emsp;&emsp;appKey|appKey||false|string||
|&emsp;&emsp;callbackUrl|回调地址||false|string||
|&emsp;&emsp;nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||false|string||
|&emsp;&emsp;orderAmount|订单金额-字符串传递,避免损失精度||false|string||
|&emsp;&emsp;orderId|商户订单号||false|string||
|&emsp;&emsp;param|额外参数||false|string||
|&emsp;&emsp;sign|sign||false|string||
|&emsp;&emsp;skipUrl|跳转地址||false|string||
|&emsp;&emsp;timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效||false|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«CollectionOutVO»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|CollectionOutVO|CollectionOutVO|
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderAmount|订单金额-字符串传递,避免损失精度|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;rechargeUrl|付款地址|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"commission": "",
		"orderAmount": "",
		"orderId": "",
		"rechargeUrl": ""
	},
	"msg": ""
}
```


## 代收查询


**接口地址**:`/inr/recharge/query`


**请求方式**:`GET`


**请求数据类型**:`application/x-www-form-urlencoded`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|false|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|false|string||
|sign|sign|query|false|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效|query|false|string||
|orderId||query|false|string||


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
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|CollectionCallVO|CollectionCallVO|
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


**响应数据类型**:`*/*`


**接口描述**:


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
|vo|vo|body|true|UtrOrderVO|UtrOrderVO|
|&emsp;&emsp;appKey|appKey||false|string||
|&emsp;&emsp;nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||false|string||
|&emsp;&emsp;orderId|商户订单号||false|string||
|&emsp;&emsp;sign|sign||false|string||
|&emsp;&emsp;timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效||false|string||
|&emsp;&emsp;utr|utr||false|string||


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
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|UtrOrderCallVO|UtrOrderCallVO|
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


**请求方式**:`GET`


**请求数据类型**:`application/x-www-form-urlencoded`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|false|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|false|string||
|sign|sign|query|false|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效|query|false|string||
|utr|utr|query|false|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«UtrCallVO»|
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|UtrCallVO|UtrCallVO|
|&emsp;&emsp;msg|utr描述，例:UTR:33xxx未收到、UTR:333xxx,该UTR已正常匹配订单，请等待回调、UTR:33xxx该UTR可补单|string||
|&emsp;&emsp;orderId|当状态等于1时，且匹配单号为你方订单号时返回|string||
|&emsp;&emsp;sign||string||
|&emsp;&emsp;status|utr状态：0未收到，1已匹配，2可补单|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"msg": "",
		"orderId": "",
		"sign": "",
		"status": ""
	},
	"msg": ""
}
```


## 代付回调-参数form表单提交


**接口地址**:`/inr/xxx`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


暂无


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«PaymentCallVO»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|PaymentCallVO|PaymentCallVO|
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


## 代收回调-参数form表单提交


**接口地址**:`/inr/xxxx`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


暂无


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|R«CollectionCallVO»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|integer(int32)|
|data|响应对象|CollectionCallVO|CollectionCallVO|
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