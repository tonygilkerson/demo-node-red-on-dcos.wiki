# The Init ReamMe

# Initiators 

Data from an external system is received by and endpoint and sent to the router 
where a bespoke flow is performed.  

## Flow Initiation Message Construction 
Once data is recieved from the endpoint the connector must construct a *Flow Initiation Message* 
and then that message to the router exchange to initiate the flow

Here is the fake order message we will use to start the flow

```
{
  "accountId": "acct1",
  "locationId": "loc1",
  "deviceId": "dev1",
  "destination": "SHOPIFY",
  "routeAction": "START",
  "documentType": "ITEMS",
  "documentName": "items123.dat",
  "flowSesionId": "flowSessionId-GUID",
  "eventId": "eventId-GUID",
  "eventDateTime": "20170205T23:25:32.000+0000",
  "eventType": "ERP",
  "flowContext": {
    "testProdFlag": "TEST",
    "altBillingAccount": "acct999"
  },
  "payloadAttachments": [
    {
      "fileName": "items123.dat",
      "fileStorageId": "items123-storage-GUID",
      "charEncoding": "UTF-8",
      "fileType": "ITEM"
    }
  ]
}


```

Here is the schemp for an initial flow message

```
{
      "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "Flow Initiation",
  "description": "The first message in a flow",
  "type": "object",
  "properties": {
    "accountId": {
      "description": "A unique Id for the organization that owns this message.",
      "type": "string"
    },
    "locationId": {
      "description": "A unique Id for the device location.",
      "type": "string"
    },
    "deviceId": {
      "description": "A unique Id for the device.",
      "type": "string"
    },  
    "destination": {
      "description": "The destinaton such as SHOPIFY, EBAY, AMAZON, etc...",
      "type": "string"
    },
    "routeAction": {
      "description": "START - start a flow, ROUTE - continue an existing flow, END - end a flow.",
      "type": "string"
    },
    "documentType": {
      "description": "The payload type i.e. ORDERS, ITEMS, SALES, etc..",
      "type": "string"
    },
    "documentName": {
      "description": "A name for the payload type such as an Order Number, a File Name, a Batch ID etc.",
      "type": "string"
    },    
    "flowSessionId": {
      "description": "A globally unique ID for this flow.  This will be used for tracking",
      "type": "string"
    },    
    "eventId": {
      "description": "A globally unique ID for this event.  This will be used for tracking",
      "type": "string"
    },
    "eventDateTime": {
      "description": "The date and time on which this event occurred.",
      "type": "string"
    },
    "eventType": {
      "description": "The type of event such as ERP, ORDER_PROCESSING, ITEM_PROCESSING, SUPPLIER_PROCESSING etc.. ",
      "type": "string"
    },
    "flowContext": {
      "type": "object",
      "additionalProperties": {
        "type": "string",
        "description": "string values"
      }
    },
    "payloadAttachments": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "fileName": {
            "type": "string",
            "description": "The file name",
            "required": true
          },
          "fileStorageId": {
            "type": "string",
            "description": "A unique storage id used to retrieve the file if needed",
            "required": true
          },
          "charEncoding": {
            "type": "string",
            "description": "the char encodeing of the file",
            "required": true
          },
          "fileType": {
            "type": "string",
            "description": "file type such as, ITEMS, ORDERS, SALES ",
            "required": false
          }
        },
        "description": "the value",
        "required": true
      }
    }
  },
  "required": [
    "accountId",
    "locationId",
    "routeAction",
    "deviceId",
    "eventId",
    "eventDateTime",
    "eventType"
  ]
}
```



# GetItem Flow
