[comment]: # ({c289fd9d-c289fd9d})
# httptest.update

[comment]: # ({/c289fd9d-c289fd9d})

[comment]: # ({d8b8edbd-b09ad465})
### Description

`object httptest.update(object/array webScenarios)`

This method allows to update existing web scenarios.

::: noteclassic
This method is only available to *Admin* and *Super admin*
user types. Permissions to call the method can be revoked in user role
settings. See [User
roles](/manual/web_interface/frontend_sections/users/user_roles)
for more information.
:::

[comment]: # ({/d8b8edbd-b09ad465})

[comment]: # ({e02b96f6-83b60d28})
### Parameters

`(object/array)` Web scenario properties to be updated.

The `httptestid` property must be defined for each web scenario, all
other properties are optional. Only the passed properties will be
updated, all others will remain unchanged.

Additionally to the [standard web scenario
properties](object#web-scenario), the method accepts the following
parameters.

|Parameter|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|steps|array|[Scenario steps](/manual/api/reference/httptest/object#scenario-step) to replace existing steps.|
|tags|array|[Web scenario tags](/manual/api/reference/httptest/object#web-scenario-tag).|

[comment]: # ({/e02b96f6-83b60d28})

[comment]: # ({02282fdb-02282fdb})
### Return values

`(object)` Returns an object containing the IDs of the updated web
scenarios under the `httptestid` property.

[comment]: # ({/02282fdb-02282fdb})

[comment]: # ({b41637d2-b41637d2})
### Examples

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({6fefc423-4c3bf00e})
#### Enabling a web scenario

Enable a web scenario, that is, set its status to "0".

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "httptest.update",
    "params": {
        "httptestid": "5",
        "status": 0
    },
    "id": 1
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "httptestids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/6fefc423-4c3bf00e})

[comment]: # ({a776cebb-e8ca015f})
### See also

-   [Scenario step](object#scenario-step)

[comment]: # ({/a776cebb-e8ca015f})

[comment]: # ({628fc1ff-628fc1ff})
### Source

CHttpTest::update() in *ui/include/classes/api/services/CHttpTest.php*.

[comment]: # ({/628fc1ff-628fc1ff})
