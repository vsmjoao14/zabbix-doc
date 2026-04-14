[comment]: # ({04928fa3-04928fa3})
# discoveryrule.copy

[comment]: # ({/04928fa3-04928fa3})

[comment]: # ({4ab80a1a-9c0108a2})

::: noteimportant
This method is deprecated and will be removed in the future.
Instead, you can configure LLD rules on templates and apply these templates to other templates or hosts, effectively copying the LLD rules to the specified targets.
:::

[comment]: # ({/4ab80a1a-9c0108a2})

[comment]: # ({67be7f89-8ae93b5b})
### Description

`object discoveryrule.copy(object parameters)`

This method allows to copy LLD rules with all of the prototypes to the
given hosts.

::: noteclassic
This method is only available to *Admin* and *Super admin*
user types. Permissions to call the method can be revoked in user role
settings. See [User
roles](/manual/web_interface/frontend_sections/users/user_roles)
for more information.
:::

[comment]: # ({/67be7f89-8ae93b5b})

[comment]: # ({f027c7b5-47295f20})
### Parameters

`(object)` Parameters defining the LLD rules to copy and the target
hosts.

|Parameter|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|discoveryids|array|IDs of the [LLD rules](/manual/api/reference/discoveryrule/object#lld-rule) to be copied.|
|hostids|array|IDs of the [hosts](/manual/api/reference/host/object#host) to copy the LLD rules to.|

[comment]: # ({/f027c7b5-47295f20})

[comment]: # ({b8760eee-b8760eee})
### Return values

`(boolean)` Returns `true` if the copying was successful.

[comment]: # ({/b8760eee-b8760eee})

[comment]: # ({b41637d2-b41637d2})
### Examples

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4bc5adc2-91be874e})
#### Copy an LLD rule to multiple hosts

Copy an LLD rule to two hosts.

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "discoveryrule.copy",
    "params": {
        "discoveryids": [
            "27426"
        ],
        "hostids": [
            "10196",
            "10197"
        ]
    },
    "id": 1
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "result": true,
    "id": 1
}
```

[comment]: # ({/4bc5adc2-91be874e})

[comment]: # ({823f655b-8870f994})
### Source

CDiscoveryRule::copy() in
*ui/include/classes/api/services/CDiscoveryRule.php*.

[comment]: # ({/823f655b-8870f994})
