# How to alter custom types

Go to IMPEX (via Mercant Center) to the API Playground.

### Create a custom type
Impex: Endpoint `Types`, Command `Create`

Payload (See https://docs.commercetools.com/http-api-projects-types#typedraft):

```jsonc
{
    "key": "channel-neighborhoods",
    "name": {
        "de-de": "Channel mit Kiezen",
        "en-us": "Channel with Neighborhoods"
    },
    "resourceTypeIds": [
        "channel" // what Objects should be using this custom type
    ],
    "fieldDefinitions": [
        // list of field definitions
    ]
}
```

Example field definitions
```jsonc
[{
    "type": {
        "name": "Set",
        "elementType": {
            "name": "String"
        }
    },
    "name": "neighborhood",
    "required": false,
    "label": {
        "de": "Kiez",
        "en": "Neighborhood"
    },
    "inputHint": "SingleLine"
},{
    "type": {
        "name": "String"
    },
    "name": "profileImageURL",
    "required": false,
    "label": {
        "de": "Profilbild",
        "en": "Profile picture"
    },
    "inputHint": "SingleLine"
}]
```


### Update a custom type
Impex: Endpoint `Types`, Command `Update`, Ressource ID (Get by querying previous channels)

Payload (See https://docs.commercetools.com/http-api-projects-types#typedraft):

```jsonc
{
    "version": 6, // must match latest version. query channel
    "actions": [
        {
            "action": "addFieldDefinition",
            "fieldDefinition": {
                //..
            }
        },
        {
            "action": "addFieldDefinition",
            "fieldDefinition": {
                // ..
        }
    ]
}
```
