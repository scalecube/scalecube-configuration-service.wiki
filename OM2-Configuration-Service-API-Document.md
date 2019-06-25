## Table of Contents
- [Introduction](#Introduction)
  - [General Specifications](#GeneralSpecs)
     - [WebSockets](#WebSockets)
     - [HTTP](#HTTP)
- [Configuration service API](#configurationServiceAPI)
  - [createRepository](#createRepository)
  - [createEntry](#createEntry)
  - [updateEntry](#updateEntry)
  - [readEntry](#readEntry)
  - [readList](#readList)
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

This operation enables to create the specified Repository for collecting and storing the relevant entries (metadata) and requires a write permission level granted for `Owner API key` role only

Endpoint: `/configuration/createRepository`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	Object|	The requested API key (token) which assigned with a relevant role (permission level)
repository|String|Specified name of the repository

**Response Parameters**

Parameter|	Type|	Description
---|---|---
{}|String|	Acknowledgment (empty string)

**Error Codes**

Code|Message
---|---
500|`Permission denied (invalid permission level for specified API key)`
<details>

<summary><b>Samples</b></summary>  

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

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		"errorCode":500,
                "errorMessage":"Permission denied"   
	}
}
```
</details>

## createEntry

This operation enables to save a specific entry (metadata setting(s)) applying the related key in the relevant Repository. This method requires a write level permission granted for managers' `API keys` with related roles `Owner` either `Admin` only.

Endpoint: `/configuration/createEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	Object|	The requested API key (token) which assigned with a relevant role (permission level)
repository|String| Specified name of the repository
key|String|Specified key name for relevant configuration settings (objects) in the repository
value|JsonNode|Specified node of settings (objects) to be stored in the related repository

**Response Parameters**

Parameter|	Type|	Description
---|---|---
{}|String| Acknowledgment (empty string)

**Error Codes**

Code|Message
---|---
500|`repository: 'Name' not found (invalid repository)`
<details>

<summary><b>Samples</b></summary>  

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
	"d":{}
        {
        "sig":1,
        "sid":1
        }
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		"errorCode":500,
                "errorMessage":"repository: 'Name' not found"   
	}
}
```
</details>

## updateEntry

This operation enables to update (edit) a specific entry (metadata setting(s)) applying the related key in the relevant Repository. This method requires a write level permission granted for managers' `API keys` with related roles `Owner` either `Admin` only.

Endpoint: `/configuration/updateEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	Object|	The requested API key (token) which assigned with a relevant role (permission level)
repository|String| Specified name of the repository
key|String|Specified key name for relevant configuration settings (objects) in the repository
value|JsonNode|Specified node of settings (objects) to be updated in the related repository

**Response Parameters**

Parameter|	Type|	Description
---|---|---
{}|String| Acknowledgment (empty string)

**Error Codes**

Code|Message
---|---
500|`key: 'Name' not found (invalid key)`
<details>

<summary><b>Samples</b></summary>  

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
	"d":{}
        {
        "sig":1,
        "sid":1
        }
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		"errorCode":500,
                "errorMessage":"key: 'Name' not found"   
	}
}
```
</details>

## readEntry

This operation enables to get specific entry (setting - single object) by retrieving a specified key from the relevant Repository. This method requires a read level permission which is granted for all related `API key` roles (`Owner | Admin | Member`)

Endpoint: `/configuration/readEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	Object|	The requested API key (token) which assigned with a relevant role (permission level)
repository|String| Specified name of the repository
key|String|Specified key name for relevant configuration settings (objects) in the repository

**Response Parameters**

Parameter|	Type|	Description
---|---|---
value|Object|Json of settings (object) stored in the repository
key|String|Specified key name for relevant configuration setting (object) in the repository

**Error Codes**

Code|Message
---|---
500|`Please specify 'apiKey'`
500|`Please specify 'repository'`
500|`Please specify 'key'`

<details>
<summary><b>Samples</b></summary>  

**Request**  

```javascript
{
	"q":"/configuration/readEntry",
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
	"q":"/configuration/readEntry",
	"sid":1,
	"d":{
        "value": {
                   "name": "Gold",
                   "instrument": "XAU",
                   "DecimalPrecision" : "2",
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

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		"errorCode":500,
                "errorMessage":"Please specify 'repository'"   
	}
}
```
</details>

## readList

This operation enables to get all entries (setting(s) - an array of objects) by retrieving all the keys from the relevant Repository. This method requires a read level permission which is granted for all related `API key` roles `(Owner | Admin | Member)`

Endpoint: `/configuration/readList`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	Object|	The requested API key (token) which assigned with a relevant role (permission level)
repository|String| Specified name of the repository

**Response Parameters**

Parameter|	Type|	Description
---|---|---
entries|Object[]|List of all entries from the relevant configuration settings in the repository (Array of Objects)
value|Object|Json node of settings (objects) stored in the repository
key|String|Specified key name for relevant configuration settings (objects) in the repository

**Error Codes**

Code|Message
---|---
500|`Token verification failed`


<details>
<summary><b>Samples</b></summary>  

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
	"d":{
               "entries": [
                 {
                   "value": {
                              "instrumentInstance": {
                              "name": "Bitcoin",
                              "instrument": "BTC",
                              "DecimalPrecision" : "2",
                              "Rounding": "down"
                   },
                   "key": "specifiedKeyName"
                   }
                 },
                 {
                   "value": {
                              "instrumentInstance": {
                              "name": "Gold",
                              "instrument": "XAU",
                              "DecimalPrecision" : "2",
                              "Rounding": "down"
                   },
                   "key": "specifiedKeyName2"
                   }
                 },
                 {
                   "value": {
                              "instrumentInstance": {
                              "name": "USOIL",
                              "instrument": "OIL",
                              "DecimalPrecision" : "2",
                              "Rounding": "down"
                   },
                   "key": "specifiedKeyName3"
                   }
                 }
                 ]
             }
    }
    {
        "sig":1,
        "sid":1
    }
}
```

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		 "errorCode":500,
                 "errorMessage":"Token verification failed"   
	}
}
```
</details>

## deleteEntry

This operation enables to delete a specific entry (setting(s) - single object) which relates to relevant key in the Repository. This method requires a write level permission granted for managers' `API keys` with related roles `Owner` either `Admin` only

Endpoint: `/configuration/deleteEntry`

**Request Parameters**

Parameter|	Type|	Description
---|---|---
apiKey|	Object|	The requested API key (token) which assigned with a relevant role (permission level)
repository|String| Specified name of the repository
key|String|Specified key name for relevant configuration settings (objects) in the repository

**Response Parameters**

Parameter|Type|	Description
---|---|---
{}|String| Acknowledgment (empty string)

**Error Codes**

Code|Message
---|---
500|`key:'Name' not found`

<details>
<summary><b>Samples</b></summary>  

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

**Failure Response**
```javascript
{
	"sig":2,
	"q":"/io.scalecube.services.error/500",
	"sid":1,
	"d":{
		"errorCode":500,
                "errorMessage":"key:'Name' not found"   
	}
}
```
</details>