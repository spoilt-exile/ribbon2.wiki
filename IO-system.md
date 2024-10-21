## Concept

Import and export operations should be separated among two kind of modules: importers and exporters. 

Importers by design will introduce core with abstract implementation for queue and sending messages. Implementation of import will be contained in specific protocol modules (as shared libraries).

Exporters will introduce similar structure.

Scaling of each type of modules can be done by adding a new instance of exchange module or by enabling additional protocol on less loaded instance.

## Register

All importers/exporters should be registered in gateway module. It will be done in unified manner.

Register topic: `Ribbon.IO.Register`  
Register message payload:
```json
{
   "id": "import:mail",
   "type": "IMPORT",
   "protocol": "mail",
   "requiredConfigKeys": ["mailHost", "mailUsername", "mailPassword"...],
   "schemes": {
      "agency-mail": {
         "status": "OK"
      }
   }
}
```

All IO modules should send registration on startup or by demand from gateway (topic `Ribbon.Global.IOForceRegister`);

## Config

Applied config on import or export protocol called scheme. All scheme method will handled by following topic.

Scheme push topic: `Ribbon.IO.SaveScheme.$type.$protocol`  
Scheme save payload:
```json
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
     - `generalTemplate` - template for formatting export message (optional);
     - `generalErrorHandling` - strategy for error hanlding durin IO: `RAISE_ADM_ERROR` - notify system and admin by updating state of scheme and sending service message; `RAISE_ERROR` - notify system and update state without sending any messages; `DROP_ERROR` - don't notify system or admin (see chapter below);

All messaged topics for scheme operations should be specific for type of module and protocol.

Also there is `Ribbon.IO.GetScheme.$type.$protocol` topic to get scheme and `Ribbon.IO.SchemeDelete.$type.$protocol` to delete scheme.

For export there is also topic to assing export scheme to directory: `Ribbon.IO.ExportSchemeAssign.$protocol` with directory and scheme name in content. Exporter will check if scheme and directory exist and put this directory into export list.

## Import process

In general import routine should run in cycle and sleep for timeout period before processing messages. When new messages is available in protocol source it will post it on preconfigured directory and make sure that protocol will not add this message as new on next run. It can be done by removing message, marking their id or tracking data of message.

## Export process

In opposite to import export will work around notifications. Export engine should check if message directories listed in export directory list. Then exporter will place message to queue and save to database. Separate job scans queue and finds messages passed release date and exports them.

Release date and time of the message can be adjusted by using `EMBARGO` message property. It allows to specify time and date in property value as string in format ISO-8601 `YYYY-MM-DDThh:mm:ss±hh:mm`. For example: `2023-03-05T01:20:00+02:00`. By default or in case if embargo property value can't be parsed as date current date and time will be used during placing message in queue. So it will be exported on very next queue scan.

After completion exporter will mark messages by properties and call message module to do the same.

For additional formatting of message new feature were introduced: export message templates. Export engine now supports Freemarker templates in scheme config. Template can defined by config key `generalTemplate` and should be properly escaped for json string.

List of available params for templating:
 - `${message}` - exported message (see `MessageModel` class);
 - `${copyright}` - copyright extracted from message properties (always available or equals to `createdBy` in message);
 - `${exportDate}` - date and time when message gets to export queue;
 - `${exportDirectory}` - name of directory from which message is exported;
 - `${exportScheme}` - name of scheme which initiated export;
 - `${exportSchemeProtocol}` - name of export protocol;

Example of export template:
```
UID: ${message.uid}
HEADER: ${message.header}
TAGS: ${message.tags?join("-")?upper_case}

${message.content}

${(exportDate).format('yyyy-MM-dd HH:mm:ss')}         ${copyright}
${exportDirectory}    ${exportSchemeProtocol}
```

Processed message: 
```
UID: 28969eab-f9f8-4d1d-9028-a464ef623740
HEADER: Test header
TAGS: RIBBON-SYSTEM-TEST-EXPORT

This is basic content of test message.

Message will be exported.

2022-02-24 05:00:00         Ukrinform
System.Test    test
```

## Error handling

Import and export can produce numerous errors which can silently corrupt communication between system and outer world. In order to notify admins and other personel all IO modules will also constains status linked to schemes. Additional meassure for notifications: releasing service messages to system.

All status data should be saved in runtime and shouldn't be saved in db along with scheme. Status contains enumeration: `OK` and `ERROR` also with string description of an error. Status date should be contained on gateway and IO module instance and synced via message `Ribbon.IO.SchemeStatusUpdate` with following payload:

```json
[
   {
      "id": "import:mail",
      "type": "IMPORT",
      "protocol": "mail",
      "scheme": "agency-mail",
      "status": "ERROR",
      "errorDescription": "Unable to connect to mail server."
   }
]
```

Releasing service messages to system should be enabled only for crucial IO streams. Directory for service messages can be defined by exchanger unit config and can't be overriden.

Gateway should run watchdog thread to ensure none of registered IO modules disconnections. If disonnected module had schemes with error handling strategy `RAISE_ADM_ERROR` it should release message by itself.

## Scaling IO

By now each instance of importer/exporter supports only single type of protocol to process. Adding new protocol to IO will require deployment of additional node.

In theory IO process can be scaled by adding a new node to with same protocol. But it also requires connection to same db. In case of different nodes with same protocol and different databases it's not possible to update or delete scheme. Since gateway doesn't know which node contains which IO scheme.
