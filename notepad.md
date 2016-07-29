#temp stuff until I get my cluster back up

Use this for now to get me my flows

```
# from a1.docs <or where ever node-red is running>
[vagrant@a1 tmp]$ docker cp [container-id]:/usr/src/app/flows.json /tmp

# from git bash
$ cd ~/git-repos/demo-node-red-on-dcos/mkContainers/noderedsvr/noderedcfg 

$ scp vagrant@a1.dcos:/tmp/flows.json .
vagrant@a1.dcos's password:

```

router flows work :

The start of a shopify tab
```
[{"id":"ad9e295f.5bcab8","type":"http request","z":"bce40f84.281f9","name":"","method":"GET","ret":"txt","url":"","tls":"","x":580,"y":174,"wires":[[]]}]
```

OLD FLOWS
```
[
  {
    "type": "tab",
    "id": "1cacabe3.36b064",
    "label": "test flow",
    "_def": {
      "defaults": {
        "label": {
          "value": ""
        }
      }
    }
  },
  {
    "type": "tab",
    "id": "30862bdd.356764",
    "label": "Service 0",
    "_def": {
      "defaults": {
        "label": {
          "value": ""
        }
      }
    }
  },
  {
    "type": "tab",
    "id": "729a1d56.28c084",
    "label": "Service 1",
    "_def": {
      "defaults": {
        "label": {
          "value": ""
        }
      }
    }
  },
  {
    "id": "96dab6d0.713318",
    "type": "amqp-server",
    "z": "1cacabe3.36b064",
    "host": "p1.dcos",
    "port": "10003",
    "vhost": "demo-vhost",
    "keepalive": "30",
    "usetls": false,
    "verifyservercert": true,
    "usetopology": false,
    "topology": "{\n\t\"exchanges\": [\n\t\t{\"name\": \"exchange1\", \"type\": \"direct\", \"options\": {\"durable\": false}},\n\t\t{\"name\": \"exchange2\"}\n\t],\n\t\"queues\": [\n\t\t{\"name\": \"queue1\", \"options\": {\"messageTtl\": 60000}},\n\t\t{\"name\": \"queue2\"}\n\t],\n\t\"bindings\": [\n\t\t{\"source\": \"exchange1\", \"queue\": \"queue1\", \"pattern\": \"debug\", \"args\": {}},\n\t\t{\"source\": \"exchange1\", \"exchange\": \"exchange2\", \"pattern\": \"error\"},\n\t\t{\"source\": \"exchange2\", \"queue\": \"queue2\"}\n\t]\n}"
  },
  {
    "id": "db918295.0d84c",
    "type": "debug",
    "z": "1cacabe3.36b064",
    "name": "",
    "active": true,
    "console": "false",
    "complete": "payload.trace",
    "x": 1001.5,
    "y": 373.8500061035156,
    "wires": []
  },
  {
    "id": "32207a6f.26d7c6",
    "type": "amqp in",
    "z": "1cacabe3.36b064",
    "name": "",
    "topic": "",
    "iotype": "4",
    "ioname": "chrq",
    "server": "96dab6d0.713318",
    "x": 81.5,
    "y": 273.8500061035156,
    "wires": [
      [
        "ede6a840.414ac8"
      ]
    ]
  },
  {
    "id": "ede6a840.414ac8",
    "type": "function",
    "z": "1cacabe3.36b064",
    "name": "restore FC",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", restore FC\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 161.5,
    "y": 373.8500061035156,
    "wires": [
      [
        "86cc44b7.632688"
      ]
    ]
  },
  {
    "id": "86cc44b7.632688",
    "type": "switch",
    "z": "1cacabe3.36b064",
    "name": "select org",
    "property": "payload.org",
    "propertyType": "msg",
    "rules": [
      {
        "t": "eq",
        "v": "org1",
        "vt": "str"
      },
      {
        "t": "eq",
        "v": "org2",
        "vt": "str"
      }
    ],
    "checkall": "true",
    "outputs": 2,
    "x": 331.5,
    "y": 373.8500061035156,
    "wires": [
      [
        "3b68b2bc.eac3ae"
      ],
      [
        "80eaf366.54fb2"
      ]
    ]
  },
  {
    "id": "3b68b2bc.eac3ae",
    "type": "switch",
    "z": "1cacabe3.36b064",
    "name": "org1 select service",
    "property": "payload.service",
    "propertyType": "msg",
    "rules": [
      {
        "t": "eq",
        "v": "s0",
        "vt": "str"
      },
      {
        "t": "eq",
        "v": "s1",
        "vt": "str"
      },
      {
        "t": "eq",
        "v": "s2",
        "vt": "str"
      }
    ],
    "checkall": "true",
    "outputs": 3,
    "x": 526,
    "y": 277.29998779296875,
    "wires": [
      [
        "14e8845e.2a760c"
      ],
      [
        "117d00e2.59210f"
      ],
      [
        "cb25da9d.b25ae8"
      ]
    ]
  },
  {
    "id": "80eaf366.54fb2",
    "type": "switch",
    "z": "1cacabe3.36b064",
    "name": "org2 select service",
    "property": "payload.service",
    "propertyType": "msg",
    "rules": [
      {
        "t": "eq",
        "v": "s0",
        "vt": "str"
      },
      {
        "t": "eq",
        "v": "s1",
        "vt": "str"
      },
      {
        "t": "eq",
        "v": "s2",
        "vt": "str"
      }
    ],
    "checkall": "true",
    "outputs": 3,
    "x": 521.5,
    "y": 453.8500061035156,
    "wires": [
      [
        "db64c5ca.475cf8"
      ],
      [
        "95e7b4fe.47d908"
      ],
      [
        "6fe1d490.ac855c"
      ]
    ]
  },
  {
    "id": "14e8845e.2a760c",
    "type": "function",
    "z": "1cacabe3.36b064",
    "name": "o1 s0",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", o1s0 STOP\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 721.5,
    "y": 213.85000610351562,
    "wires": [
      [
        "db918295.0d84c"
      ]
    ]
  },
  {
    "id": "117d00e2.59210f",
    "type": "function",
    "z": "1cacabe3.36b064",
    "name": "o1 s1",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", o1s1 STOP\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 721.5,
    "y": 273.8500061035156,
    "wires": [
      [
        "db918295.0d84c"
      ]
    ]
  },
  {
    "id": "cb25da9d.b25ae8",
    "type": "function",
    "z": "1cacabe3.36b064",
    "name": "o1 s2",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", o1s2 STOP\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 721.5,
    "y": 333.8500061035156,
    "wires": [
      [
        "db918295.0d84c"
      ]
    ]
  },
  {
    "id": "db64c5ca.475cf8",
    "type": "function",
    "z": "1cacabe3.36b064",
    "name": "o2 s0",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", o2s0 STOP\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 721.5,
    "y": 393.8500061035156,
    "wires": [
      [
        "db918295.0d84c"
      ]
    ]
  },
  {
    "id": "95e7b4fe.47d908",
    "type": "function",
    "z": "1cacabe3.36b064",
    "name": "o2 s1",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", o2s1 STOP\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 721.5,
    "y": 453.8500061035156,
    "wires": [
      [
        "db918295.0d84c"
      ]
    ]
  },
  {
    "id": "6fe1d490.ac855c",
    "type": "function",
    "z": "1cacabe3.36b064",
    "name": "o2 s2",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", o2s2 STOP\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 721.5,
    "y": 513.8500061035156,
    "wires": [
      [
        "db918295.0d84c"
      ]
    ]
  },
  {
    "id": "4f6d5812.3cf9f8",
    "type": "amqp out",
    "z": "30862bdd.356764",
    "name": "",
    "routingkey": "",
    "iotype": "4",
    "ioname": "chrq",
    "server": "96dab6d0.713318",
    "x": 310,
    "y": 160,
    "wires": []
  },
  {
    "id": "1c76a3cd.a3030c",
    "type": "inject",
    "z": "30862bdd.356764",
    "name": "s0 faker",
    "topic": "",
    "payload": "{   \"organizationId\": \"org1\",   \"eventId\": \"eventId-GUID\",   \"eventDateTime\": \"20170205T23:25:32.000+0000\",   \"eventType\": \"INIT\",   \"documentType\": \"ORDER\",   \"documentName\": \"fileName123.dat\",   \"serviceInstanceId\": \"serviceInstanc-GUID\",   \"serviceName\": \"Fake Order Gateway Service\",   \"serviceType\": \"FTP-Protocol\",   \"serviceLocation\": \"DC01.US\",   \"flowContext\": {     \"testProdFlag\": \"TEST\",     \"accountCode\": \"ACCT123\"   },   \"payloadAttachments\": [     {       \"fileName\": \"fileName123.dat\",       \"fileStorageId\": \"storage-GUID\",       \"charEncoding\": \"UTF-8\"     }   ] }",
    "payloadType": "json",
    "repeat": "",
    "crontab": "",
    "once": false,
    "x": 120,
    "y": 140,
    "wires": [
      [
        "4f6d5812.3cf9f8"
      ]
    ]
  },
  {
    "id": "52d99d1b.825c54",
    "type": "comment",
    "z": "30862bdd.356764",
    "name": "Service 0 ",
    "info": "# Service 0\nService 0 is a flow initiator. Data from an external system is received by the service \nand sent to the router for where a bespoke flow is performed.\n\nA flow initiator encapsulates access to the routing service. This can take on many forms.\nHere are a few examples:\n* API to access an external system\n* an internet protocol such as FTP can accept data from a put or perfomr a get to retreive data.\n* files system collection\n* API to access an external system\n\n## Flow Initiation Message Construction \nOnce data is recieved by the service it must construct a *Flow Initiation Message* and then\nsend the message to the router exchange to initiate the flow\n\nHere is the fake order message we will use to start the flow\n\n```\n{\n  \"organizationId\": \"org1\",\n  \"eventId\": \"eventId-GUID\",\n  \"eventDateTime\": \"20170205T23:25:32.000+0000\",\n  \"eventType\": \"INIT\",\n  \"documentType\": \"ORDER\",\n  \"documentName\": \"fileName123.dat\",\n  \"serviceInstanceId\": \"serviceInstanc-GUID\",\n  \"serviceName\": \"Fake Order Gateway Service\",\n  \"serviceType\": \"FTP-Protocol\",\n  \"serviceLocation\": \"DC01.US\",\n  \"flowContext\": {\n    \"testProdFlag\": \"TEST\",\n    \"accountCode\": \"ACCT123\"\n  },\n  \"payloadAttachments\": [\n    {\n      \"fileName\": \"fileName123.dat\",\n      \"fileStorageId\": \"storage-GUID\",\n      \"charEncoding\": \"UTF-8\"\n    }\n  ]\n}\n```\n\nHere is the schemp for an initial flow message\n\n```\n{\n  \"$schema\": \"http://json-schema.org/draft-04/schema#\",\n  \"title\": \"Flow Initiation\",\n  \"description\": \"The first message in a flow\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"organizationId\": {\n      \"description\": \"A unique Id for the organization that owns this message.\",\n      \"type\": \"string\"\n    },\n    \"eventId\": {\n      \"description\": \"A globally unique ID for this event.  This will be used for tracking\",\n      \"type\": \"string\"\n    },\n    \"eventDateTime\": {\n      \"description\": \"The date and time on which this event occurred.\",\n      \"type\": \"string\"\n    },\n    \"eventType\": {\n      \"description\": \"The type of event such as INIT, ROUTE,  or TERM \",\n      \"type\": \"string\"\n    },\n    \"senderId\": {\n      \"description\": \"The senderId is specific to the initiating service and may not be globally unique.  For example, with an FTP put the senderId might be the ftp user name.\",\n      \"type\": \"string\"\n    },\n    \"receiverId\": {\n      \"description\": \"The receiverId is specific to the initiating service and may not be globally unique.  For example, with an FTP put the receierId might be the target folder name.\",\n      \"type\": \"string\"\n    },\n    \"documentType\": {\n      \"description\": \"The payload type i.e. 850, ORDER, or it could be more generic such as FILE or BATCH\",\n      \"type\": \"string\"\n    },\n    \"documentName\": {\n      \"description\": \"A name for the payload type such as an Order Number, a File Name, a Batch ID etc.\",\n      \"type\": \"string\"\n    },\n    \"serviceInstanceId\": {\n      \"description\": \"The unique identifier for the initiating service, similar to docker containerId \",\n      \"type\": \"string\"\n    },\n    \"serviceName\": {\n      \"description\": \"The name of the initiating service, similar to docker container name\",\n      \"type\": \"string\"\n    },\n    \"serviceType\": {\n      \"description\": \"The initiating service type, i.e. FTP, AS2, File Gateway, XYX Connector, etc...\",\n      \"type\": \"string\"\n    },\n    \"serviceLocation\": {\n      \"description\": \"The location associated with the initiating service instance.\",\n      \"type\": \"string\"\n    },\n    \"flowContext\": {\n      \"type\": \"object\",\n      \"additionalProperties\": {\n        \"type\": \"string\",\n        \"description\": \"string values\"\n      }\n    },\n    \"payloadAttachments\": {\n      \"type\": \"array\",\n      \"items\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"fileName\": {\n            \"type\": \"string\",\n            \"description\": \"The file name\",\n            \"required\": true\n          },\n          \"fileStorageId\": {\n            \"type\": \"string\",\n            \"description\": \"A unique storage id used to retrieve the file if needed\",\n            \"required\": true\n          },\n          \"charEncoding\": {\n            \"type\": \"string\",\n            \"description\": \"A unique storage id used to retrieve the file if needed\",\n            \"required\": true\n          },\n          \"mimeType\": {\n            \"type\": \"string\",\n            \"description\": \"A unique storage id used to retrieve the file if needed\",\n            \"required\": false\n          }\n        },\n        \"description\": \"the value\",\n        \"required\": true\n      }\n    }\n  },\n  \"required\": [\n    \"organizationId\",\n    \"eventID\",\n    \"eventDateTime\",\n    \"eventType\",\n    \"serviceName\",\n    \"serviceType\"\n  ]\n}\n```\n\n\n",
    "x": 114,
    "y": 83,
    "wires": []
  },
  {
    "id": "da2fc247.79a0a",
    "type": "amqp in",
    "z": "729a1d56.28c084",
    "name": "",
    "topic": "",
    "iotype": "4",
    "ioname": "s1q",
    "server": "96dab6d0.713318",
    "x": 90,
    "y": 100,
    "wires": [
      [
        "c6f14a7b.d82648"
      ]
    ]
  },
  {
    "id": "5b6f83e4.53e71c",
    "type": "amqp out",
    "z": "729a1d56.28c084",
    "name": "",
    "routingkey": "",
    "iotype": "4",
    "ioname": "chrq",
    "server": "96dab6d0.713318",
    "x": 430,
    "y": 100,
    "wires": []
  },
  {
    "id": "c6f14a7b.d82648",
    "type": "function",
    "z": "729a1d56.28c084",
    "name": "s1 service",
    "func": "var trace = String(msg.payload.trace);\ntrace = trace.concat(\", s1 EXEC\");\nmsg.payload.trace = trace;\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 250,
    "y": 120,
    "wires": [
      [
        "5b6f83e4.53e71c"
      ]
    ]
  },
  {
    "id": "af38f68a.1a0cd8",
    "type": "comment",
    "z": "729a1d56.28c084",
    "name": "service 1",
    "info": "This is the comment for service 1",
    "x": 100,
    "y": 40,
    "wires": []
  }
]

```