# Ribbon system API/message table

| URL | Call topic | Description | Module | Notification topic |
|-----|------------|-------------|--------|--------------------|
|`POST /auth`|-|User authentication|`GATEWAY`|-|
|`GET /api/account`|-|Get user|`GATEWAY`|-|
|`POST /api/user`|-|Create user|`GATEWAY`|`Ribbon.Global.Notification.UserCreated`|
|`PUT /api/user/:id`|-|Update user|`GATEWAY`|`Ribbon.Global.Notification.UserUpdated`|
|`DELETE /api/user`|-|Delete user|`GATEWAY`|`Ribbon.Global.Notification.UserDeleted`|
|`POST /api/group`|-|Create group|`GATEWAY`|`Ribbon.Global.Notification.GroupCreated`|
|`PUT /api/group`|-|Update group|`GATEWAY`|`Ribbon.Global.Notification.GroupUpdated`|
|`DELETE /api/group/:id`|-|Delete group|`GATEWAY`|`Ribbon.Global.Notification.GroupDeleted`|
|`POST /api/directory`|`Ribbon.Global.CreateDirectory`|Create directory|`DIRECTORY`|`Ribbon.Global.Notification.DirectoryCreated`|
|`PUT /api/directory`|`Ribbon.Global.UpdateDirectory`|Update directory|`DIRECTORY`|`Ribbon.Global.Notification.DirectoryUpdated`|
|`DELETE /api/directory/:path`|`Ribbon.Global.DeleteDirectory`|Delete directory|`DIRECTORY`|`Ribbon.Global.Notification.DirectoryDeleted`|
|`POST /api/directory/access/:path`|`Ribbon.Global.EditDirectoryAccess`|Edit directory access for user/groups|`DIRECTORY`|-|
|-|`Ribbon.Global.InitPermissions`|Init permissions for directories from other units|`DIRECTORY`|-|
|-|`Ribbon.Global.CheckDirectoryAccess`|Check access on directories by registered permission|`DIRECTORY`|-|
|`POST /api/message`|`Ribbon.Global.CreateMessage`|Create message|`MESSAGE`|`Ribbon.Global.Notification.MessageCreated`|
|`PUT /api/message`|`Ribbon.Global.UpdateMessage`|Update message|`MESSAGE`|`Ribbon.Global.Notification.MessageUpdated`|
|`DELETE /api/message/:uid`|`Ribbon.Global.DeleteMessage`|Delete message|`MESSAGE`|`Ribbon.Global.Notification.MessageDeleted`|