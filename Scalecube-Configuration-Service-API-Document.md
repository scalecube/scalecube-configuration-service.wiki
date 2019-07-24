## Table of Contents
 - [Introduction](#Introduction)
   - [General Specifications](#GeneralSpecs)     
 - [Write API](#WriteAPI)
    - [createRepository](#createRepository)
    - [createEntry](#createEntry)
    - [updateEntry](#updateEntry)
    - [deleteEntry](#deleteEntry)
 - [Read API](#ReadAPI)
    - [readEntry](#readEntry)
    - [readList](#readList)
    - [readEntryHistory](#readEntryHistory)
 - [Error Codes](#ErrorCodes)


# Introduction
The Scalecube Configuration service API offers to create and manage a separate repositories for metadata (entries) record and storage.


Configuration service API supports few connection protocols: 
* **WebSockets** 
* **RSocket** 
* **HTTP**

Highest throughput and lowest latency are achieved by using WebSockets
  
Any request body should be a valid `JSON`, non-valid `JSON` objects will be ignored. 

Within the `valid JSON` please be aware that:
* System ignores any additional parameter that was sent on request body but was not specified in this document.
* In case of the same multiple parameters (keys) sent with different values, the system will always use the last value provided.

### **Sandbox**
* Navigate to [Scalecube Sandbox](http://scalecube.io/api-sandbox/app/index.html)
* Set the transport (connection protocol) to be used for (RSocket either WebSocket)
* Click on the Settings button then set Sandbox endpoint which is referred to related transport: 
1. **WebSocket:** `wss://configuration-service-ws.genesis.om2.com`
1. **RSocket:** `wss://configuration-service-rs.genesis.om2.com`
* Enter the message body in the text area
* Click on the `Connect` button and push the `Send` button
* Note: You can import few samples by clicking on Import icon and paste this sample [Json file](https://raw.githubusercontent.com/jivygroup/api-sandbox-data/master/configurationService.json) url

How to connect via **HTTP** will be listed below

<details><summary><a name="GeneralSpecs"></a><b>General Specifications</b></summary>

### **WebSockets**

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

### **RSocket**

Request / Response / Failure structure are very close to WebSockets
 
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

### **HTTP**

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

</details>

# <a name="writeAPI"></a>Write API

## createRepository  

This operation enables to create the specified Repository for collecting and storing the relevant entries.
Allowed role: `Owner`.

Endpoint: `/configuration/createRepository`

**Request Parameters**

Parameter|Type|Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 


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
value|Json|Specified value for the key/ value entry. Note, this can be an array of Json

**Response Parameters**

Parameter|	Type|	Description
---|---|---
version|Integer|`1` fixed version for all new entries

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
	"d":{
		"version":1
	}
}


```
</details>


## updateEntry

This operation enables to update a specific key/ entry from particular Repository.
Note: By updating entry the version is increased but the previous version remains in the system. 

Allowed roles: `Owner` or `Admin`.


Endpoint: `/configuration/updateEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 
key|String|Specified key name for the key/ value entry 
value|Json|Specified value for the key/ value entry. Note, this can be an array of Json 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
version|Integer|New version number for the specific key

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
                "value": {"NEW":"JSON-DATA"}   
	}
}
```

**Success Response**
```javascript
{
	"q":"/configuration/updateEntry",
	"sid":1,
	"d":
	{
	    "version":7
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
}
```
</details>

# <a name="readAPI"></a>Read API


## readEntry

This method enables to get a specific entry. 
By default, it will return the latest version of the key unless specific version was requested. 

Allowed roles: `Owner` or `Admin` or `Member`.

Endpoint: `/configuration/readEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 
key|String|Specified key name for the key/ value entry 
version `optional` |Integer|Specific version of the key

**Response Parameters**

Parameter|	Type|	Description
---|---|---
value|Json|Specified value for the key/ value entry. Note, this can be an array of Json 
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
}
```
</details>


## readList

This method enables to get all entries for the required Repository.
By default, it will return the latest version of the keys unless specific version was requested, in such case only keys with the requested version will be returned.

Allowed roles: `Owner` or `Admin` or `Member`.

Endpoint: `/configuration/readList`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name 
version `optional` |Integer|Specific version of the keys


**Response Parameters**

Parameter|	Type|	Description
---|---|---
JsonArray|Json[]|List of all key/value entries in the repository (Array of Json)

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
}
```
</details>

## readEntryHistory

This method enables to get all the versions per a specific entry. 
Allowed roles: `Owner` or `Admin` or `Member`.

Endpoint: `/configuration/readEntryHistory`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	String|The requested API key
repository|String|Repository name
key|String|Specified key name for the key/ value entry 

**Response Parameters**

Parameter|	Type|	Description
---|---|---
JsonArray|Json[]|List of all key/value entries in the repository (Array of Json)

<details>

<summary><b>WS Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/readEntryHistory",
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
	"q":"/configuration/readEntryHistory",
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

}
```
</details>

## <a name="ErrorCodes"></a>Error Codes

The below error message are common for the configuration service API. 
**Error Codes**

Code|Message|Description
---|---|---
500|`Token verification failed`| invalid Token (API key)
500|`Permission denied`| invalid permission level for the specified API key
500|`Please specify 'apiKey'`| required field is missed
500|`Please specify 'repository'`| required field is missed
500|`Please specify 'key'`| required field is missed
500|`Repository with name: 'REPO-NAME' already exists`|specified repository currently in use for the particular organization
500|`Repository 'REPO-NAME' key 'KEY-NAME' already exists`|specified key already exists in the particular repository
500|`Repository 'REPO-NAME' not found`|specified repository doesn't exist
500|`Repository 'REPO-NAME' or its key 'KEY-NAME' not found`|specified repository either key doesn't exist in the particular repository
500|`Key 'KEY-NAME' version '999999' not found`|specified version number doesn't exist in the particular repository (applied only for `readEntry` method)
500|`Failed to decode data on message q=/configuration/readEntry`| version filed isn't the `int` datatype         
500|`Failed to decode data on message q=/configuration/readList` | version filed isn't the `int` datatype
