## Table of Contents
- [Introduction](#Introduction)
  - [General Specifications](#GeneralSpecs)
  - [WebSockets](#WebSockets)
  - [HTTP](#HTTP)
- [Configuration service API](#configurationServiceAPI)
  - [createRepository](#createRepository)
  - [createEntry](#createEntry)
  - [readEntry](#readEntry)
  - [readList](#readList)
  - [deleteEntry](#deleteEntry)


# Introduction
The OM2 Configuration service API offers to create and manage the separate repositories purposed for metadata (entries) record and storage.

The underlying technology used is [Scalecube](http://scalecube.io/) a Novel Open-source application-platform that addresses inherent challenges involved in the development of distributed computing.

Configuration service API supports a few connection protocols: 
* **WebSockets** 
* **RSocket** 
* **HTTP**

Highest throughput and lowest latency are achieved by using WebSockets
  
Any request body should be a valid `JSON`, non-valid `JSON` objects will be ignored. 

Within the `valid JSON` please be aware that:
* System ignores any additional parameter that was sent on request body but was not specified in this document.
* In case of the same multiple parameters (keys) sent with different values, the system will always use the last value provided.


**Sandbox**
* Navigate to [Scalecube Sandbox](http://scalecube.io/api-sandbox/app/index.html)
* Set the transport (connection protocol) to be used for (RSocket either WebSocket)
* Click on the Settings button then set Sandbox endpoint which is referred to related transport: 
1. **WebSocket:** `wss://configuration-service-ws.genesis.om2.com`
1. **RSocket:** `wss://configuration-service-rs.genesis.om2.com`
* Enter the message body in the text area
* Click on the `Connect` button and push the `Send` button
* Note: You can import few samples by clicking on Import icon and paste this sample [Json file](https://raw.githubusercontent.com/jivygroup/api-sandbox-data/master/configurationService.json) url

How to connect via **HTTP** will be listed below

## <a name="GeneralSpecs"></a>General Specifications

### <a name="GeneralSpecs"></a>General Specifications WebSockets

**Request Parameters**  

Parameter|	Type|	Description
---|---|---
q|String|qualifier, contains the method for the specific API call.
sid|Int|stream identifier, for each WebSocket connection this is a unique identifier for the API call. Please note that as long as the sid was not ended (either by the Service or by the consumer) this can’t be used again on the same WebSocket connection
d|Json|data object, contain the request body


```javascript
{
    "q": "/configuration/createRepository",
    "sid": 1,
    "d": {
        "apiKey": "API-KEY",
        "repository": "REPO-NAME"
    }
} 
```

**Success Response**  
The response will always include the `q` and `sid` parameters from the request and the `d` parameter with the response body. 

```javascript
{
    "q":"/configuration/createRepository",
    "sid":1,
    "d":{}
}
```

All the streams are **short-living** thus additional response will be sent promptly upon stream closure with success, this message will include `sid` with request sid and `sig:1`.  

```javascript
{ 
  "sig":1, 
  "sid":1 
} 
```
**Response With Failure**  
There is no specific error architecture implemented for the Service exceptions thus they are handled by Scalecube services and always be the default error code`500`
The response will always include the below parameters: 

Parameter|Description
---|---
sig|signal will be equal to "2" 
q|always /io.scalecube.services.error/`500`, which is internal by the default (handled by Scalecube)
sid|from request 
d|data that contain errorCode:`500` and related errorMessage

```javascript
{ 
   "sig":2, 
   "q":"/io.scalecube.services.error/500", 
   "sid":1, 
   "d": 
     { 
       "errorCode":500, 
       "errorMessage":"Repository with name: 'REPO-NAME' already exists" 
     } 
} 
```
**Manual Stream Closure** (`OPTIONAL` since all the streams are short-living thus can't be performed) 
In order to close active stream need to send a `cancel` message with `sig:3` and `sid` with the related stream id to be closed.

```javascript
{ 
    "sig":3, 
    "sid":1
} 
```

sig parameter summary table:

sig|Description
---|---
1|Stream closed with success
2|Stream closed with failure
3|Stream was cancelled (closed) due to the consumer request

### RSocket 
Request / Responce / Failure structure relates to WebSockets and quite similiar to it:

**Request**
```javascript
{
    "metadata": {
        "q": "/configuration/createRepository"
    },
    "data": {
        "apiKey": "API-KEY",
        "repository": "REPO-NAME"
    }
}
```
**Successful Response**
```javascript
{
    "data":{},
    "metadata":{
                 "q":"/configuration/createRepository"
    }
}
```
**Response With Failure**
```javascript
{
    "data": {
		"errorCode": 500,
		"errorMessage": "Repository with name: 'REPO-NAME' already exists"
    },
    "metadata": {
		"q": "/io.scalecube.services.error/500"
    }
}
```
### HTTP
All the connectivity is done via HTTP`S`.
Below is to be set for using this protocol properly:
 
* "endpoint url": host address/method. 
* "method": POST
* "headers": Content-Type application/json
* "body": request body

**Request**
```javascript
POST /configuration/createRepository
Content-Type: application/json
Host: https://configuration-service-http.genesis.om2.com
{"apiKey": "API-KEY", "repository": "REPO-NAME"}

```
**Successful Response**
```javascript
HTTP/1.1 200
status: 200
Date: Tue, 21 May 2019 12:38:14 GMT
Content-Type text/plain; charset=utf-8
content-length: 2
Connection: keep-alive
Vary Accept-Encoding
{}
```
**Response With Failure**
```javascript
HTTP/1.1 500
status: 500
Date: Tue, 21 May 2019 12:40:47 GMT
Content-Type text/plain; charset=utf-8
content-length: 77
Connection: keep-alive
Vary Accept-Encoding
{"errorCode":500,"errorMessage":"Repository with name: 'REPO-NAME' already exists"}
```

# <a name="configurationServiceAPI"></a>Configuration Service API
## createRepository

API-description


Endpoint: `/configuration/createRepository`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
userId|	String|	Reference data only which is not being used in the exchange
OrderType|Enum|Order type Limit or Market
OrderSide|Enum|Order side Buy or Sell
instrument|String|Instrument identifier
quantity|Decimal|Order quantity
price `optional`|Decimal|The price of the Limit order. For Market order this will not be sent.

**Response Parameters**

Parameter|	Type|	Description
---|---|---
orderId|Long|	Exchange Order ID
orderStatus|String|Order status: Pending

**Error Codes**

Code|Message
---|---
1000|`Missing fields: [Fieldname]`
1001|`Order must contain a positive quantity` or   <br>`Market order must not specify price` or <br>`Limit order must contain a positive price` or<br>`Wrong orderType` or<br>`Wrong side`
1002|`brokerOrderId is already in use`
1003|`Market is closed`
1004|`Instrument trading is not allowed` 
1005|`Price precision is[PricePrecision]` or<br> `Quantity precision is[QuantityPrecision]`
1006|`Minimum order quantity is [MinOrderQuantity]` or<br>`Maximum order quantity is [MaxOrderQuantity]`
1010|`Instrument [Instrument] not found`


<details>
<summary><b>Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/createRepository",
	"sid": 1,
	"d":{
		   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/createRepository",
	"sid":1,
	"d":{}
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		   
	}
}
```
</details>

## createEntry

API-description


Endpoint: `/configuration/createEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
userId|	String|	Reference data only which is not being used in the exchange
OrderType|Enum|Order type Limit or Market
OrderSide|Enum|Order side Buy or Sell
instrument|String|Instrument identifier
quantity|Decimal|Order quantity
price `optional`|Decimal|The price of the Limit order. For Market order this will not be sent.

**Response Parameters**

Parameter|	Type|	Description
---|---|---
orderId|Long|	Exchange Order ID
orderStatus|String|Order status: Pending

**Error Codes**

Code|Message
---|---
1000|`Missing fields: [Fieldname]`
1001|`Order must contain a positive quantity` or   <br>`Market order must not specify price` or <br>`Limit order must contain a positive price` or<br>`Wrong orderType` or<br>`Wrong side`
1002|`brokerOrderId is already in use`
1003|`Market is closed`
1004|`Instrument trading is not allowed` 
1005|`Price precision is[PricePrecision]` or<br> `Quantity precision is[QuantityPrecision]`
1006|`Minimum order quantity is [MinOrderQuantity]` or<br>`Maximum order quantity is [MaxOrderQuantity]`
1010|`Instrument [Instrument] not found`


<details>
<summary><b>Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/createEntry,
	"sid": 1,
	"d":{
		   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/createEntry",
	"sid":1,
	"d":{}
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		   
	}
}
```
</details>

## readEntry

API-description


Endpoint: `/configuration/readEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
userId|	String|	Reference data only which is not being used in the exchange
OrderType|Enum|Order type Limit or Market
OrderSide|Enum|Order side Buy or Sell
instrument|String|Instrument identifier
quantity|Decimal|Order quantity
price `optional`|Decimal|The price of the Limit order. For Market order this will not be sent.

**Response Parameters**

Parameter|	Type|	Description
---|---|---
orderId|Long|	Exchange Order ID
orderStatus|String|Order status: Pending

**Error Codes**

Code|Message
---|---
1000|`Missing fields: [Fieldname]`
1001|`Order must contain a positive quantity` or   <br>`Market order must not specify price` or <br>`Limit order must contain a positive price` or<br>`Wrong orderType` or<br>`Wrong side`
1002|`brokerOrderId is already in use`
1003|`Market is closed`
1004|`Instrument trading is not allowed` 
1005|`Price precision is[PricePrecision]` or<br> `Quantity precision is[QuantityPrecision]`
1006|`Minimum order quantity is [MinOrderQuantity]` or<br>`Maximum order quantity is [MaxOrderQuantity]`
1010|`Instrument [Instrument] not found`


<details>
<summary><b>Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/readEntry",
	"sid": 1,
	"d":{
		   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/readEntry",
	"sid":1,
	"d":{}
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		   
	}
}
```
</details>

## readList

API-description


Endpoint: `/configuration/readList`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
userId|	String|	Reference data only which is not being used in the exchange
OrderType|Enum|Order type Limit or Market
OrderSide|Enum|Order side Buy or Sell
instrument|String|Instrument identifier
quantity|Decimal|Order quantity
price `optional`|Decimal|The price of the Limit order. For Market order this will not be sent.

**Response Parameters**

Parameter|	Type|	Description
---|---|---
orderId|Long|	Exchange Order ID
orderStatus|String|Order status: Pending

**Error Codes**

Code|Message
---|---
1000|`Missing fields: [Fieldname]`
1001|`Order must contain a positive quantity` or   <br>`Market order must not specify price` or <br>`Limit order must contain a positive price` or<br>`Wrong orderType` or<br>`Wrong side`
1002|`brokerOrderId is already in use`
1003|`Market is closed`
1004|`Instrument trading is not allowed` 
1005|`Price precision is[PricePrecision]` or<br> `Quantity precision is[QuantityPrecision]`
1006|`Minimum order quantity is [MinOrderQuantity]` or<br>`Maximum order quantity is [MaxOrderQuantity]`
1010|`Instrument [Instrument] not found`


<details>
<summary><b>Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/readList",
	"sid": 1,
	"d":{
		   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/readList",
	"sid":1,
	"d":{}
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		   
	}
}
```
</details>

## deleteEntry

API-description


Endpoint: `/configuration/deleteEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
userId|	String|	Reference data only which is not being used in the exchange
OrderType|Enum|Order type Limit or Market
OrderSide|Enum|Order side Buy or Sell
instrument|String|Instrument identifier
quantity|Decimal|Order quantity
price `optional`|Decimal|The price of the Limit order. For Market order this will not be sent.

**Response Parameters**

Parameter|	Type|	Description
---|---|---
orderId|Long|	Exchange Order ID
orderStatus|String|Order status: Pending

**Error Codes**

Code|Message
---|---
1000|`Missing fields: [Fieldname]`
1001|`Order must contain a positive quantity` or   <br>`Market order must not specify price` or <br>`Limit order must contain a positive price` or<br>`Wrong orderType` or<br>`Wrong side`
1002|`brokerOrderId is already in use`
1003|`Market is closed`
1004|`Instrument trading is not allowed` 
1005|`Price precision is[PricePrecision]` or<br> `Quantity precision is[QuantityPrecision]`
1006|`Minimum order quantity is [MinOrderQuantity]` or<br>`Maximum order quantity is [MaxOrderQuantity]`
1010|`Instrument [Instrument] not found`


<details>
<summary><b>Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/deleteEntry",
	"sid": 1,
	"d":{
		   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/deleteEntry",
	"sid":1,
	"d":{}
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		   
	}
}
```
</details>