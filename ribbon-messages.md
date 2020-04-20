# Ribbon system API/message table

| URL | Call topic | Description | Module | Notification topic |
|-----|------------|-------------|--------|--------------------|
|`POST /auth`|-|User authentication|`GATEWAY`||
|`GET /api/account`|-|Get user|`GATEWAY`||
|`POST /api/user`|-|Create user|`GATEWAY`|`Ribbon.Global.Notification.UserCreated`|
|`PUT /api/user`|-|Update user|`GATEWAY`|`Ribbon.Global.Notification.UserUpdated`|
|`DELETE /api/user`|-|Delete user|`GATEWAY`|`Ribbon.Global.Notification.UserDeleted`|