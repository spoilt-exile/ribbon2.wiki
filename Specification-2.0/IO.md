## Status: IN_IMPLEMENTATION

## Changes
 - (2020-05-09) introduced new concept for import and message topics;
 - (2020-08-09) added scheme status and API;
 - (2020-12-08) refactor of registration and status sections;
 - (2021-01-08) adding notes about scaling and refresh API section;
 - (2021-01-11) remove status API for current phase;

## Concept

Import and export operations should be separated among two kind of modules: importers and exporters. 

Importers by design will introduce core with abstract implementation for queue and sending messages. Implementation of import will be contained in specific protocol modules (as shared libraries).

Exporters will introduce similar structure.

Scaling of each type of modules can be done by adding a new instance of exchange module or by enabling additional protocol on less loaded instance.

## Register

All importers/exporters should be registered in gateway module. It will be done in unified manner.

Register topic: `Ribbon.IO.Register`  
Register message payload:
```java
{
   "id": "import:mail",
   "type": "IMPORT",
   "protocol": "mail",
   "requiredConfigKeys": ["mailHost", "mailUsername", "mailPassword"...],
   "node": "ribbon2-import-plain-1",
   "nodePort": 9200,
   "schemes": ["agency-mail"]
}
```

All IO modules should send registration on startup or by demand from gateway (topic `Ribbon.Global.IOForceRegister`);

## Config

Applied config on import or export protocol called scheme. All scheme method will handled by following topic.

Scheme push topic: `Ribbon.IO.SaveScheme.$type.$protocol`  
Scheme save payload:
```java
{
   "name": "agency-mail",
   "id": "import:mail",
   "type": "IMPORT",
   "protocol": "mail",
   "config": {
      "generalTimeout": 3,
      "generalDirectory": "Income.AgencyMail",
      "mailHost": "host.example.com",
      "mailUsername": "importer",
      "mailPassword": "password",
      ...
   }
}
```
where:
 - `name` - name of the scheme which will be used on furter config (for exports mainly);
 - `id` - id of the module;
 - `type` - type of the scheme;
 - `protocol` - protocol to be processed by scheme;
 - `config` - config of scheme. Should contain all keys from `requiredConfigKeys` on registration. Also it can contain several general config keys like: 
     - `generalTimeout` - timeout for import queue before another attempt;
     - `generalDirectory` - name of directory to add message to on import. Can be overriden by import module logic;
     - `generalPostExceptionDirectory` - name of the directory to post there stacktraces of the exceptions during IO operations. Useful for debug;

All messaged topics for scheme operations should be specific for type of module and protocol.

Also there is `Ribbon.IO.GetScheme.$type.$protocol` topic to get scheme and `Ribbon.IO.SchemeDelete.$type.$protocol` to delete scheme.

For export there is also topic to assing export scheme to directory: `Ribbon.IO.ExportSchemeAssign.$protocol` with directory and scheme name in content. Exporter will check if scheme and directory exist and put this directory into export list.

## Import process

In general import routine should run in cycle and sleep for timeout period before processing messages. When new messages is available in protocol source it will post it on preconfigured directory and make sure that protocol will not add this message as new on next run. It can be done by removing message, marking their id or tracking data of message.

## Export process

In opposite to import export will work around notifications. Export engine should check if message directories listed in export directory list. Then exporter will launch process of export scheme by scheme. After completion exporter will mark messages by properties (TBD) and call message module to do the same.

## Scaling IO

By now each instance of importer/exporter supports only single type of protocol to process. Adding new protocol to IO will require deployment of additional node.

In theory IO process can be scaled by adding a new node to with same protocol. But it also requires connection to same db. In case of different nodes with same protocol and different databases it's not possible to update or delete scheme. Since gateway doesn't know which node contains which IO scheme.

## Status of IO

**Note: should not be implemented on current phase.**

To keep track of all IO operations across all instances gateway will be used. During registration IO will send id of node and gateway should save it in memory. After it each import node will send update (by message topic `Ribbon.IO.Notification.SchemeStatusUpdated`) in short periods of time (for example in 5 min period) or in case of the error immediately. Gateway will update in-memory record to current status.

Current status will be available via API.

Status update topic: `Ribbon.IO.Notification.SchemeStatusUpdated`  
Status payload:
```java
{
   "node": "ribbon2-import-plain-1",
   "nodePort": 9200,
   "id": "import:mail",
   "scheme": "agency-mail",
   "status": "OK",
   "statusUpdated" "2020-12-12T23:59:59.000Z",
   "statusMessage": "Message '5458904389082' imported."
}
```

## API

To access schemes, and status following API methods will be used:

**Operation: get available protocols.**  
Method: `GET /{apiUrl}/api/io/protocols`  
Response:  
```java
[
   {
      "id": "import:mail",
      "type": "IMPORT",
      "protocol": "mail",
      "requiredConfigKeys": ["mailHost", "mailUsername", "mailPassword"...]
   },
   {
      "id": "import:plain",
      "type": "IMPORT",
      "protocol": "plain",
      "requiredConfigKeys": ["path", "charset", "format"...]
   }
]
```

**Operation: create/update scheme.**  
Method: `POST {apiUrl}/api/io/scheme`  
Payload: 
```java
{
   "id": "import:mail",
   "scheme": "import-gmail",
   "config": [
      "mailHost": "imap.gmail.com", 
      "mailUsername": "username", 
      "mailPassword": "password"
      ...
   ]
}
```
Response: same scheme payload.

**Operation: get schemes.**  
Method: `GET /api/io/scheme`
Response: 
```java
[
   {
      "id": "import:mail",
      "type": "IMPORT",
      "protocol": "mail",
      "scheme": "import-gmail"
   }
]
```

**Operation: get scheme with config.**  
Method: `GET /api/io/scheme/:type/:protocol/:name`  
Path variables: `:type` - as type of IO, `:protocol` as protocol of scheme and `:name` as name of scheme;  
Response: 
```java
{
   "id": "import:mail",
   "scheme": "import-gmail",
   "config": [
      "mailHost": "imap.gmail.com", 
      "mailUsername": "username", 
      "mailPassword": "password"
      ...
   ],
   "status": "OK"
}
```

**Operation: delete scheme.**  
Method: `DELETE /api/io/scheme/:type/:protocol/:name`  
Path variables: `:type` - as type of IO, `:protocol` as protocol of scheme and `:name` as name of scheme;  
Response: raw status code 200.

**Operation: assign export scheme to directory**  
Method: `POST /api/io/export/scheme/:protocol/:name/assign/:dir`  
Path variables: `:protocol` as protocol of scheme, `:name` as name of scheme and `:dir` as name of directory to assign;  
Response: raw status code 200.