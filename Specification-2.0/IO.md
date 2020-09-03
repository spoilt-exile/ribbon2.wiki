## Status: CONCEPT

## Concept

Import and export operations should be separated among two kind of modules: importers and exporters. 

Importers by design will introduce core with abstract implementation for queue and sending messages. Implementation of import will be contained in specific protocol modules (as shared libraries). Importer will allow to activate only one single protocol for import. It will result in scheme where is one importer present per protocol to process.

Exporters will introduce similar structure but it will activate all available protocols. Scaling can be done by adding another exporter.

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
   "schemes": ["agency-mail"]
}
```

All IO modules should send registration on startup or by demand from gateway (topic `Ribbon.Global.IOForceRegister`);

## Config

Applied config on import or export protocol called scheme. All scheme method will handled by following topic.

Scheme push topic: `Ribbon.IO.SchemePush`  
Shecme push payload:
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

Since import module separated to several running modules each import scheme message will be having protocol specific topic like `Ribbon.IO.SchemePush.mail`.

Also there is `Ribbon.IO.SchemePop` topic to get scheme and `Ribbon.IO.SchemeRemove` to delete scheme.

For export there is also topic to assing export scheme to directory: `Ribbon.IO.ExportSchemeAssign` with directory name in content. Exporter will check if scheme and directory exist and put this directory into export list.

## Import process

In general import routine should run in cycle and sleep for tmeout period before processing messages. When new messages is available in protocol source it will post it on preconfigured directory and make sure that protocol will not add this message as new on next run. It can be done by removing message, marking their id or tracking data of message.

## Export process

In opposite to import export will work around notifications. Export engine should check if message directories listed in export directory list. Then exporter will launch process of export scheme by scheme. After completion exporter will mark messages by properties (TBD) and call message module to do the same.