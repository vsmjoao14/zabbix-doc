[comment]: # ({316af8fa-f9e8f670})
# templategroup.massupdate

[comment]: # ({/316af8fa-f9e8f670})

[comment]: # ({ba2bf0cc-b5ff62ed})
### Description

`object templategroup.massupdate(object parameters)`

This method allows to replace templates with the specified
ones in multiple template groups.

::: noteclassic
This method is only available to *Admin* and *Super admin*
user types. Permissions to call the method can be revoked in user role
settings. See [User
roles](/manual/web_interface/frontend_sections/users/user_roles)
for more information.
:::

[comment]: # ({/ba2bf0cc-b5ff62ed})

[comment]: # ({5a9efe78-3ff1a765})
### Parameters

`(object)` Parameters containing the IDs of the template groups to update
and the objects that should be updated.

|Parameter|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|groups|object/array|[Template groups](/manual/api/reference/templategroup/object#template-group) to be updated.<br><br>The template groups must have only the `groupid` property defined.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *required*|
|templates|object/array|[Templates](/manual/api/reference/template/object#template) to replace the current template on the given template groups.<br>All other template, except the ones mentioned, will be excluded from template groups.<br><br>The templates must have only the `templateid` property defined.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *required*|

[comment]: # ({/5a9efe78-3ff1a765})

[comment]: # ({9cf84bdf-2acda80b})
### Return values

`(object)` Returns an object containing the IDs of the updated template
groups under the `groupids` property.

[comment]: # ({/9cf84bdf-2acda80b})

[comment]: # ({b41637d2-6044f589})
### Examples

[comment]: # ({/b41637d2-6044f589})

[comment]: # ({c8b27a38-2f48a174})
#### Replacing templates in a template group

Replace all templates in a template group to ones mentioned templates.

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.massupdate",
    "params": {
        "groups": [
            {
                "groupid": "8"
            }
        ],
        "templates": [
            {
                "templateid": "40050"
            }
        ]
    },
    "id": 1
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "groupids": [
            "8",
        ]
    },
    "id": 1
}
```

[comment]: # ({/c8b27a38-2f48a174})

[comment]: # ({00455354-b67f136e})
### See also

-   [templategroup.update](update)
-   [templategroup.massadd](massadd)
-   [Template](/manual/api/reference/template/object#template)

[comment]: # ({/00455354-b67f136e})

[comment]: # ({052332f3-1d8a51d4})
### Source

CTemplateGroup::massUpdate() in
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/052332f3-1d8a51d4})
