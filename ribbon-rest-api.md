# Ribbon2 REST API

### General

Generic response structure for short status:
```
{
    "code": "ACCESS_ERROR",
    "message": "Access denied for directory 'System.Test'",
    "meta": {
        "directory": "System.Test"
    }
}
```
where:
 * `code`: general code of the response (see below complete list). Default `OK`;
 * `message`: rendered messaged from server;
 * `meta`: contains part of error meta information so client able to render it by itself;

**All errors will be returned with HTTP code above 400!**

### Auth

Method: `POST {apiUrl}/auth`
Normal result: `$encrypted_token`
Errors: `AUTH_LOGIN_ERROR` in case of incorrect credentials.

Use received token in `X-Ribbon-Auth` header to get access to secured API.

### Users

### Get current user

Method: `GET {apiUrl}/account/current`
Normal result:
```
{
    "login": "user",
    "firstName": "Test",
    "lastName": "User",
    "email": "user@example.com",
    "password": "0b97a41e125e1e2afd92a62b706c6003"
    "roles": [
        "user",
        "editor"
    ]
}
```
Errors: `AUTH_FORBIDDEN` if user were not log in.



### Directories

#### Get directories
Method: `GET {apiUrl}/directory/tree`
Normal result: complete tree of directories on server:
```
[
    {
        "name": "System",
        "fullName": "System",
        "description": "System post directory",
        "languages": ["EN", "RU"]
        "children": [
            {
                "name": "Test",
                "fullName": "System.Test",
                "description": "Post testing directory",
                "languages": ["EN", "RU", "UA"]
            }
        ]
    }
]
```
Errors: `AUTH_FORBIDDEN` if user were not log in.

#### Get single directory
Method: `GET {apiUrl}/directory/fullName`
Params: `$fullName` - full name (path) of directory (e.g. System.Test)
Normal result:
```
{
    "name": "System",
    "fullName": "System",
    "description": "System post directory",
    "languages": ["EN", "RU"],
    "accessEntries": [
        {
            "key": "User1",
            "groupPermission": false,
            "permissionDescriptor": [true, false, false]
        },
        {
            "key": "Group1",
            "groupPermission": true,
            "permissionDescriptor": [true, true, false]
        },
        {
            "key": "ALL",
            "groupPermission": true,
            "permissionDescriptor": [false, false, false]
        }
    ]
}
```
Errors: `AUTH_FORBIDDEN` if user were not log in, `NOT_FOUND` if there is no directory with specified path.`

#### Create/update directory
Method: `POST/PUT {apiUrl}/directory`
Request:
```
{
    "fullName": "System.Test.New",
    "description": "System post directory",
    "languages": ["EN", "RU"],
    "accessEntries": [...]
}
```
Errors: `AUTH_FORBIDDEN` if user were not log in, `ACCESS_DENIED` if user doesn't have permission to create directory.

#### Delete directory
Method: `DELETE {apiUrl}/directory/$fullName`
Params: `$fullName` - full name (path) of directory (e.g. System.Test)
Normal result: see generic responce above;
Errors: `AUTH_FORBIDDEN` if user were not log in, `ACCESS_DENIED` if user doesn't have permission to create directory, `DIRECTORY_IS_NOT_EMPTY` if directory contains some messages, `NOT_FOUND` if there is no directory with specified path.

### Messaging

#### Post message

Method: `POST {api/message}`
Multipart request: `head` with general message info, `body` for message body;
Head:
```
    "previousIndex": "0000000002",
    "directories": ["System.Test"],
    "header": "Test message",
    "tags": ["test", "message", "system"],
    "language": "EN",
    "mimeType": "text/plain"
    "properties": [
        {
            "type": "COPYRIGHT",
            "value": "AP"
        },
        {
            "type": "URGENT",
            "value": "true"
        }
    ],
    "attachments": [
        {
            "fileName": "1.jpg",
            "mimeType": "image/jpeg",
            "part": "1_jpeg"
        },
        {
            "fileName": "resolution.docx",
            "mimeType": "application/octet-stream",
            "part": "resolution_docx"
        }
    ]
```
Response: same message structure with initiated `index`, `date` and `previousAuthor` fields (if `previousIndex` were specified).
Errors: `AUTH_FORBIDDEN` if user were not log in, `ACCESS_DENIED` if user doesn't have access at least for one of the specified directories.

#### Edit message

Same as posting but need to specify `index` field in request. Body and attachment also would be edited.

#### Get message

Method: `{apiUrl}/message/$index?body=true&attachment=$hash`
Params: 
 * `$index` where index is id of message;
 * `body=true` - enables retrieving of message body;
 * `attachment=$hash` - retrieving message attachment with specified hash;
Response: if `body=true` parameter was not specified system will return only json descriptor of message, if body parameter active system will return content of the message with corresponded content type. In last case if attachment param specified system will return attachment.
Errors: `AUTH_FORBIDDEN` if user were not log in, `ACCESS_DENIED` if user doesn't have access at least for one of the specified directories, `NOT_FOUND` if message were deleted or else.

#### Delete message

Method: `DELETE {apiUrl}/message/$index`
Params: `$index` where index is id of message;
Normal result: generic response with header of deleted message;
Errors: `AUTH_FORBIDDEN` if user were not log in, `ACCESS_DENIED` if user doesn't have access at least for one of the specified directories, `NOT_FOUND` if message were deleted or else.