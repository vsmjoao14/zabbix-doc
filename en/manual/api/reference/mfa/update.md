[comment]: # ({f912816c-e746444a})
# mfa.update

[comment]: # ({/f912816c-e746444a})

[comment]: # ({1b80078d-ee53ce7f})
### Description

`object mfa.update(object/array MFA methods)`

This method allows to update existing MFA methods.

::: noteclassic
This method is only available to *Super admin* user type.
Permissions to call the method can be revoked in user role settings.
See [User roles](/manual/web_interface/frontend_sections/users/user_roles) for more information.
:::

[comment]: # ({/1b80078d-ee53ce7f})

[comment]: # ({868e083d-f56c8360})
### Parameters

`(object/array)` MFA method properties to be updated.

The `mfaid` property must be defined for each item, all other properties are optional.
Only the passed properties will be updated, all others will remain unchanged.

The method accepts MFA methods with the [standard MFA method properties](/manual/api/reference/mfa/object#mfa).

[comment]: # ({/868e083d-f56c8360})

[comment]: # ({58808643-bef7411b})
### Return values

`(object)` Returns an object containing the IDs of the updated MFA methods under the `mfaids` property.

[comment]: # ({/58808643-bef7411b})

[comment]: # ({b41637d2-d2694a5b})
### Examples

[comment]: # ({/b41637d2-d2694a5b})

[comment]: # ({67a32e97-293227b3})
#### Updating method properties

Update the hash function for generating TOTP codes and the verification code length for the "Zabbix TOTP" MFA method utilizing time-based one-time passwords (TOTP).

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "mfa.update",
    "params": {
        "mfaid": "1",
        "hash_function": 3,
        "code_length": 8
    },
    "id": 1
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "mfaids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/67a32e97-293227b3})

[comment]: # ({d257758d-55e7adae})
### Source

CMfa::update() in *ui/include/classes/api/services/CMfa.php*.

[comment]: # ({/d257758d-55e7adae})
