## General

Exchanger module serves as launcher of import or export modules. By now each single instance of exchanger module should be configured to launch single IO module. Module hasn't any REST API method it only relies on message bus.

Exchanger module keeps it's own copy of directories for additional validation. 

## Configuration

Example:
```json
{
    "exchanger": {
        "enablePermissionCaching": true,
        "permissionCacheExpiry": 5,
        "importPermissions": [
            {
                "key": "canAssignImport",
                "description": "Can add import scheme on directory",
                "defaultValue": false
            }
        ],
        "exportPermissions": [
            {
                "key": "canAssignExport",
                "description": "Can add export scheme on directory",
                "defaultValue": false
            }
        ],
        "type": "IMPORT",
        "moduleClass": "tk.freaxsoftware.ribbon2.io.importer.plain.PlainImporter",
        "importConfig": {
            "threadPoolSize": 10
        },
        "exportConfig": {
            "queuePeriod": 120
        }
    },
    "db": {
        "jdbcUrl": "jdbc:postgresql://localhost:5432/ribbon2-exchange",
        "driver": "org.postgresql.ds.PGSimpleDataSource",
        "username": "ribbon2",
        "password": "ribbon2"
    }
}
```

List of params:
* `exchanger.enablePermissionCaching` - flag to enable permission caching. By enabling this mode system will cache success checks of permissions from directory module in order to reduce inter module comminications. Can be overriden by `EXCHANGER_ENABLE_PERMISSION_CACHIMG` variable;
* `exchanger.permissionCacheExpiry` - period of cache validity in minutes. WARNING: in case of rapid access edit it will result delay in applying changes. Can be overriden by `EXCHANGER_PERMISSION_CACHE_EXPIRY` variable;
* `exchanger.importPermissions` - list of permissions required for import;
* `exchanger.exportPermissions` - list of permissions required for export;
* `exchanger.type` - type of the IO operation for current exchanger instance: `IMPORT` or `EXPORT`. Can be overriden by `EXCHANGER_TYPE` variable;
* `exchanger.moduleClass` - full name of module class to launch (see IO module page). Can be overriden by `EXCHANGER_CLASS` variable;
* `exchanger.importConfig.threadPoolSize` - size of internal thread pool for image importing. Can be overriden by `EXCHANGER_IMPORT_THREAD_POOL_SIZE` variable;
* `exchanger.exportConfig.queuePeriod` - scan period for export message queue in seconds. Can be overriden by `EXCHANGER_EXPORT_QUEUE_PERIOD` variable;
* `db.*` - self-explainatory database settings. Settings can be override by following variables: `DB_JDBC_URL`, `DB_USERNAME` and `DB_PASSWORD`;

## Startup

Exchanger module can be started like normal Java application or in Docker image. Project contains ready-to-use Dockerfile.

During startup message module doesn't create any additional entities.
