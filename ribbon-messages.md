# Ribbon system API/message table

| URL | Message ID | Description | Module | Notification |
|-----|------------|-------------|--------|--------------|
|`POST auth`|-|User authentication|`GATEWAY`|`Ribbon.Notification.UserAuthenticated`|
|`GET api/user/current`|-|Gets current user|`GATEWAY`|-|
|`POST api/user`|-|Creates user|`GATEWAY`|`Ribbon.Notification.UserCreated`|
|`PUT api/user`|-|Updates user|`GATEWAY`|`Ribbon.Notification.UserUpdated`|
|`DELETE api/user?login={login}`|-|Deletes user|`GATEWAY`|`Ribbon.Notification.UserDeleted`|
|`GET api/user?page={page}&size={size}`|-|Get certain page of user with specified size.|`GATEWAY`|-|
|`GET api/user?login={login}`|-|Get user by login|`GATEWAY`|-|
|`POST api/group`|-|Create user group|`GATEWAY`|`Ribbon.Notification.GroupCreated`|
|`PUT api/group`|-|Updates group|`GATEWAY`|`Ribbon.Notification.GroupUpdated`|
|`DELETE api/group?name={name}`|-|Deletes group|`GATEWAY`|`Ribbon.Notification.GroupDeleted`|
|`GET api/groupr?page={page}&size={size}`|-|Get certain page of user groups with specified size.|`GATEWAY`|-|
|`GET api/group?name={name}`|-|Get group by name|`GATEWAY`|-|
|`POST api/directory`|`Ribbon.Directory.Create`|Creates directory for messages|`MESSAGE`|`Ribbon.Notification.DirectoryCreated`|
|`PUT api/directory`|`Ribbon.Directory.Update`|Updates directory for messages|`MESSAGE`|`Ribbon.Notification.DirectoryUpdated`|
|`DELETE api/directory?path={path}`|`Ribbon.Directory.Delete`|Deletes directory for messages|`MESSAGE`|`Ribbon.Notification.DirectoryDeleted`|
|`GET api/directory/tree`|`Ribbon.Directory.GetTree`|Get all directories in tree format|`MESSAGE`|-|
|`GET api/directory?path={path}`|`Ribbon.Directory.GetByName`|Get directory by path|`MESSAGE`|-|
|`POST api/message`|`Ribbon.Message.Post`|Post message on specefied directories|`MESSAGE`|`Ribbon.Notification.MessagePosted`, `Ribbon.Stroke.MessagePosted`|
|`PUT api/message`|`Ribbon.Message.Edit`|Edit existing message|`MESSAGE`|`Ribbon.Notification.MessageEdited`, `Ribbon.Stroke.MessageEdited`|
|`DELETE api/message?id={id}`|`Ribbon.Message.Delete`|Deletes message|`MESSAGE`|`Ribbon.Notification.MessageDeleted`, `Ribbon.Stroke.MessageDeleted`|
|`GET api/message?page={page}&size={size}`|`Ribbon.Message.GetPaged`|Get certain page of messages with specified size.|`MESSAGE`|-|
|`GET api/message?id={id}`|`Ribbon.Message.GetById`|Get message by id|`MESSAGE`|-|