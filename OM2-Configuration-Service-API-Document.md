## Table of Contents
- [Introduction](#Introduction)
  - [General Specifications](#GeneralSpecs)
    - [Error Codes](#ErrorCodes)
    - [WebSockets](#WebSockets)
    - [HTTP](#HTTP)
     
- [Configuration service API](#configurationServiceAPI)
  - [createRepository](#createRepository)
  - [createEntry](#createEntry)
  - [readEntry](#readEntry)
  - [readList](#readList)
  - [readEntryHistory](#readEntryHistory)
  - [updateEntry](#updateEntry)
  - [deleteEntry](#deleteEntry)




# Introduction
The OM2 Configuration service API offers to create and manage the separate repositories purposed for metadata (entries) record and storage.

The underlying technology used is [Scalecube](http://scalecube.io/) a Novel Open-source application-platform that addresses inherent challenges involved in the development of distributed computing.

Configuration service API supports a few connection protocols: 
* **WebSockets** 
* **RSocket** which is the part of WebSocket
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

### <a name="ErrorCodes"></a>Error Codes

There is no specific error architecture implemented for the Service exceptions thus they are handled by **Scalecube** services and always be the default error code`500`. Thus below are listed all the related error messages which could be common with related methods (endpoints):

**Error Codes**

Code|Message|Description
---|---|---
500|`Token verification failed`| invalid Token
500|`Permission denied`| invalid permission level for the specified API key
500|`Please specify 'apiKey'`| required field is missed
500|`Please specify 'repository'`| required field is missed
500|`Please specify 'key'`| required field is missed
500|`Repository with name: 'REPO-NAME' already exists`|specified repository currently in use for the particular organization
500|`Repository 'REPO-NAME' key 'KEY-NAME' already exists`|specified key already exists in the particular repository
500|`Repository 'REPO-NAME' key 'KEY-NAME' not found`|specified key doesn't exist in the particular repository either specified repository doesn't exist
500|`Key 'KEY-NAME' version '999999' not found`|specified version number doesn't exist in the particular repository (applied only for `readEntry` method)
500|`Failed to decode data on message q=/configuration/readEntry`| version filed isn't the `int` datatype
500|`Failed to decode data on message q=/configuration/readList`| version filed isn't the `int` datatype


### WebSockets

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

The response will always include the below parameters: 

Parameter|Description
---|---
sig|signal will be equal to "2" 
q|always /io.scalecube.services.error/`500`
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

# RSocket which use the WebSocket as an integral part for connecting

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

### <a name="HTTP"></a>HTTP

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

#<a name="configurationServiceAPI"></a>Configuration Service API

## createRepository  

This operation enables to create the specified Repository for collecting and storing the relevant entries.
Allowed role: `Owner`.

Endpoint: `/configuration/createRepository`

**Request Parameters**

Parameter|Type|Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
{}|String|Acknowledgment (Empty object)

<details>

<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/createRepository",
	"sid": 1,
	"d":{
	        "apiKey": "API-KEY",
                "repository": "REPO-NAME"   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/createRepository",
	"sid":1,
	"d":{}
        {
        "sig":1,
        "sid":1
        }
}
```
</details>


## createEntry

This operation enables to create (insert) only new key/ value entry in the relevant Repository. 
Allowed roles: `Owner` or `Admin`.

Endpoint: `/configuration/createEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 
key|String|Specified key name for the key/ value entry 
value|Json|Specified value for the key/ value entry 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
verrsion|String|`1` - default version for each new key

<details>

<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/createEntry,
	"sid": 1,
	"d":{
		"apiKey": "API-KEY",
                "repository": "REPO-NAME",
                "key": "KEY-NAME",
                "value": "JSON-DATA"   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/createEntry",
	"sid":1,
	"d":{"version":1}
        {
        "sig":1,
        "sid":1
        }
}
```
</details>


## readEntry

This operation enables to get a specific entry assigning the required version either get the last entry version if related version key is not specified. If the specific version doesn't exist then the rellevant `error` message will be returned.
Allowed roles: `Owner` or `Admin` or `Member`.

Endpoint: `/configuration/readEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 
key|String|Specified key name for the key/ value entry 
version|int|Specified version for related key in particular repository

**Response Parameters**

Parameter|	Type|	Description
---|---|---
value|Json|Specified value for the key/ value entry 
key|String|Specified key name for the key/ value entry 

<details>
<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/readEntry",
	"sid": 1,
	"d":{
                "apiKey": "API-TOKEN",
                "repository": "specifiedRepoName",
                "key": "specifiedKeyName"
                "version": 2
        }
}
```

**Success Response**
```javascript
{
	"q":"/configuration/readEntry",
	"sid":1,
	"d":{
        "value": {
                   "name": "Euro",
                   "instrument": "EUR",
                   "DecimalPrecision" : "4",
                   "Rounding": "down"
                 },
        "key": "specifiedKeyName"
        }
    }

    {
         "sig":1,
         "sid":1
    }
}
```
</details>


## readList

This operation enables to get all the keys and related entries with a particular (specified) version per each key within the required Repository. Either if the version is not specified - to get all the keys and related entries with the last version per each key for the required Repository. If the specific version doesn't exist then the `empty array` will be returned.  
Allowed roles: `Owner` or `Admin` or `Member`.

Endpoint: `/configuration/readList`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
entries|Json[]|List of all key/value entries in the repository (Array of Json)

<details>

<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/readList",
	"sid": 1,
	"d":{
                 "apiKey": "API-KEY",
                 "repository": "REPO-NAME"
                 "version": 3
        }
}
```

**Success Response**
```javascript
{
	"q":"/configuration/readList",
	"sid":1,
	"d":[{
	"value": {
		"XAU": "gold-3"
	},
	"key": "Gold"
}, {
	"value": {
		"BTC": {
			"bitcoin": "BTC-3"
		}
	},
	"key": "Crypto"
}]
             }
    }
    {
        "sig":1,
        "sid":1
    }
}
```
</details>

## readEntryHistory

This operation enables to get all the entries versions per a specific key within the required Repository. 
Allowed roles: `Owner` or `Admin` or `Member`.

Endpoint: `/configuration/readEntryHistory`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
entries|Json[]|List of all key/value entries in the repository (Array of Json)

<details>

<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/readList",
	"sid": 1,
	"d":{
                 "apiKey": "API-KEY",
                 "repository": "REPO-NAME"
        }
}
```

**Success Response**
```javascript
{
	"q":"/configuration/readList",
	"sid":1,
	"d":[{
	"version": 1,
	"value": {
		"BTC": "some-instrument-1"
	}
}, {
	"version": 2,
	"value": {
		"BTC": {
			"bitcoin": "BTC-3"
		}
}, {
	"version": 3,
	"value": {
		"BTC": {
			"bitcoin": "BTC-3",
                        "symbol": "BTC"
		}
}, {
	"version": 4,
	"value": {
		"BTC": {
			"brokerOrderId": "BTC-3",
                        "symbol": "BTC",
                        "quotedCurrency": 
		}
}, {
	"version": 5,
	"value": {
	                "quoteCurrency": "USD",
	                "quantityPrecision": 9,
	                "symbol": "BTCUSD",
	                "pricePrecision": 10,
	                "minQuantity": 0.000001,
	                "calendarId": "C1",
	                "maxQuantity": 500,
	                "instrumentDescription": "Bitcoin vs USD"
}
}, {
	                "version": 6,
	                "value": {
	                "quoteCurrency": "USD",
	                "quantityPrecision": 9,
	                "symbol": "BTCUSD",
	                "pricePrecision": 10,
	                "minQuantity": 0.000001,
	                "calendarId": "C1",
	                "maxQuantity": 500,
	                "instrumentDescription": "Bitcoin vs USD",
	                "status": "Active"
}
}]
    {
        "sig":1,
        "sid":1
    }
}
```
</details>


## updateEntry

This operation enables to update a specific entry per particular key within the required repository. Nothing will be overwritten, only the version will increase by `1`.
Allowed roles: `Owner` or `Admin`.


Endpoint: `/configuration/updateEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 
key|String|Specified key name for the key/ value entry 
value|Json|Specified value for the key/ value entry 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
verrsion|String|`n`(where n - current version which equals `n+1`) - curent version which incrementaly increased per specific key

<details>

<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/updateEntry,
	"sid": 1,
	"d":{
		"apiKey": "API-KEY",
                "repository": "REPO-NAME",
                "key": "KEY-NAME",
                "value": "JSON-DATA"   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/updateEntry",
	"sid":1,
	"d":{"version":7}
        {
        "sig":1,
        "sid":1
        }
}
```
</details>


## deleteEntry

This operation enables to delete a specific key/ entry from particular Repository.
Allowed roles: `Owner` or `Admin`.

Endpoint: `/configuration/deleteEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 
key|String|Specified key name for the key/ value entry 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
{}|String|Acknowledgment (Empty object)

<details>
<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/deleteEntry",
	"sid": 1,
	"d":{
		"apiKey": "API-TOKEN",
                "repository": "specifiedRepoName",
                "key": "specifiedKeyName"   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/deleteEntry",
	"sid":1,
	"d":{}
    {
        "sig":1,
        "sid":1
    }
}
```
</details>