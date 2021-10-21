## Status: IMPLEMENTED

## Changes
 - (2020-23-06) Update of structure, add details about security;
 - (2020-26-07) Add uid for properties;

## Concept

Allow mark any message by property with type. This type describes on itself purpose and logic of the property. Some of them will be used in logic of the system and most of them just for additional information. Each property also contains uniquie id for processing.

## Structure

Property data structure:
```java
{
   "type": "MARK",
   "uid": "cc275807-ad65-4830-bbc6-1cdc1cb4388e"
   "createdBy": "user",
   "created": "2020-06-06T00:00:00Z",
   "content": "User noted this message"
}
```

Content of the property can be any string or even serialized json.

Proposed types of the properties:
 - `URGENT` - property with null content for urgent messages;
 - `MARK` - user marking on message;
 - `EMBARGO` - property with null contnet for messages which shouldn't be exported from the system;
 - `COPYRIGHT` - property with description of copyright for the message;
 - `RELOCATED` - property contains old directory which was deleted and message has to be relocated;
 - `IMPORTED` - property contains name of import scheme which imported this message;
 - `EXPORTED` - property contains name of export schame which exported this message;

## Workflow

Message properties is not a part of the message content. So system will provide call topic `Ribbon.Global.AddMessageProperty` which will not trigger update notification. This call topic doesn't require additional permissions since directory isn't take part in request. User must be authenticated.

Properties also can edited on message update but in this case notification will be sent anyway.

## Register

All message properties type should be registered on message module by topic `Ribbon.Property.Register` with folowing payload:
```java
{
   "tag": "import"
   "propertyTypes" [
      {
         "type": "IMPORTED",
         "description": "Imported message by scheme"
      }
   ]
}
```

Tag in payload represent type of module.