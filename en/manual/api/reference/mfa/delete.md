[comment]: # ({50bd85c3-1bd3a3e7})
# mfa.delete

[comment]: # ({/50bd85c3-1bd3a3e7})

[comment]: # ({bca17295-1181376c})
### Description

`object mfa.delete(array mfaids)`

This method allows to delete MFA methods.

::: noteclassic
This method is only available to *Super admin* user type.
Permissions to call the method can be revoked in user role settings.
See [User roles](/manual/web_interface/frontend_sections/users/user_roles) for more information.
:::

[comment]: # ({/bca17295-1181376c})

[comment]: # ({88b5e06a-af24f7d3})
### Parameters

`(array)` IDs of the MFA methods to delete.

[comment]: # ({/88b5e06a-af24f7d3})

[comment]: # ({c5d814df-77911e4e})
### Return values

`(object)` Returns an object containing the IDs of the deleted MFA methods under the `mfaids` property.

[comment]: # ({/c5d814df-77911e4e})

[comment]: # ({b41637d2-1f534df2})
### Examples

[comment]: # ({/b41637d2-1f534df2})

[comment]: # ({af5bb4e5-f8dd21c2})
#### Deleting MFA methods

Delete an MFA method.

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "mfa.delete",
    "params": [
        "2"
    ],
    "id": 1
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "mfaids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/af5bb4e5-f8dd21c2})

[comment]: # ({360af830-7d786af5})
### Source

CMfa::delete() in *ui/include/classes/api/services/CMfa.php*.

[comment]: # ({/360af830-7d786af5})
