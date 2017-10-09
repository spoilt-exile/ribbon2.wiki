# Ribbon system API/message table

| URL | Message ID | Description | Module | Notification |
|-----|------------|-------------|--------|--------------|
|`POST auth`|-|User authentication|`GATEWAY`|-|
|`GET api/user/current`|-|Gets current user|`GATEWAY`|-|
|`POST api/user`|-|Creates user|`GATEWAY`|-|
|`PUT api/user`|-|Updates user|`GATEWAY`|-|
|`DELETE api/user?login={login}`|-|Deletes user|`GATEWAY`|-|
|`GET api/user?page={page}&size={size}`|-|Get certain page of user with specified size.|`GATEWAY`|-|
|`GET api/user?login={login}`|-|Get user by login|`GATEWAY`|-|
|`POST api/group`|-|Create user group|`GATEWAY`|-|
|`PUT api/group`|-|Updates group|`GATEWAY`|-|
|`DELETE api/group?name={name}`|-|Deletes group|`GATEWAY`|-|
|`GET api/groupr?page={page}&size={size}`|-|Get certain page of user groups with specified size.|`GATEWAY`|-|
|`GET api/group?name={name}`|-|Get group by name|`GATEWAY`|-|
|`POST api/directory`|`Ribbon.Directory.Create`|Creates directory for messages|`DIRECTORY`|`Ribbon.Notification.DirectoryCreated`|
|`PUT api/directory`|`Ribbon.Directory.Update`|Updates directory for messages|`DIRECTORY`|`Ribbon.Notification.DirectoryUpdated`|
|`DELETE api/directory?path={path}`|`Ribbon.Directory.Delete`|Deletes directory for messages|`DIRECTORY`|`Ribbon.Notification.DirectoryDeleted`|
|`GET api/directory/tree`|`Ribbon.Directory.GetTree`|Get all directories in tree format|`DIRECTORY`|-|
|`GET api/directory?path={path}`|`Ribbon.Directory.GetByName`|Get directory by path|`DIRECTORY`|-|
|`POST api/message`|`Ribbon.Message.Post`|Post message on specefied directories|`MESSAGE`|`Ribbon.Notification.MessagePosted`|
|`PUT api/message`|`Ribbon.Message.Edit`|Edit existing message|`MESSAGE`|`Ribbon.Notification.MessageEdited`|
|`DELETE api/message?id={id}`|`Ribbon.Message.Delete`|Deletes message|`MESSAGE`|`Ribbon.Notification.MessageDeleted`|
|`GET api/message?page={page}&size={size}`|`Ribbon.Message.GetPaged`|Get certain page of messages with specified size.|`MESSAGE`|-|
|`GET api/message?id={id}`|`Ribbon.Message.GetById`|Get message by id|`MESSAGE`|-|

## Cross connections
|From module|Message|To module|Description|
|-----------|-------|---------|-----------|
|`GATEWAY`|`Ribbon.Bus.CheckDirectoryAcccess`|`DIRECTORY`|Checks if user has access to specified directory|