[comment]: # ({30b4a228-30b4a228})
# dservice.get

[comment]: # ({/30b4a228-30b4a228})

[comment]: # ({93275110-84c200be})
### Description

`integer/array dservice.get(object parameters)`

The method allows to retrieve discovered services according to the given
parameters.

::: noteclassic
This method is available to users of any type. Permissions
to call the method can be revoked in user role settings. See [User
roles](/manual/web_interface/frontend_sections/users/user_roles)
for more information.
:::

[comment]: # ({/93275110-84c200be})

[comment]: # ({bc4bd8fa-cdd07a5d})
### Parameters

`(object)` Parameters defining the desired output.

The method supports the following parameters.

|Parameter|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|dserviceids|ID/array|Return only discovered services with the given IDs.|
|dhostids|ID/array|Return only discovered services that belong to the given discovered hosts.|
|dcheckids|ID/array|Return only discovered services that have been detected by the given discovery checks.|
|druleids|ID/array|Return only discovered services that have been detected by the given discovery rules.|
|selectDRules|query|Return a [`drules`](/manual/api/reference/drule/object) property with an array of the discovery rules that detected the service.|
|selectDHosts|query|Return a [`dhosts`](/manual/api/reference/dhost/object) property with an array the discovered hosts that the service belongs to.|
|selectHosts|query|Return a [`hosts`](/manual/api/reference/host/object) property with the hosts with the same IP address and proxy as the service.<br><br>Supports `count`.|
|limitSelects|integer|Limits the number of records returned by subselects.<br><br>Applies to the following subselects:<br>`selectHosts` - result will be sorted by `hostid`.|
|sortfield|string/array|Sort the result by the given properties.<br><br>Possible values: `dserviceid`, `dhostid`, `ip`.|
|countOutput|boolean|These parameters are described in the [reference commentary](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|filter|object|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|search|object|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|

[comment]: # ({/bc4bd8fa-cdd07a5d})

[comment]: # ({7223bab1-7223bab1})
### Return values

`(integer/array)` Returns either:

-   an array of objects;
-   the count of retrieved objects, if the `countOutput` parameter has
    been used.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Examples

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b65bc2ec-09e9b2a3})
#### Retrieve services discovered on a host

Retrieve all discovered services detected on discovered host "11".

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "dservice.get",
    "params": {
        "output": "extend",
        "dhostids": "11"
    },
    "id": 1
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "dserviceid": "12",
            "dhostid": "11",
            "value": "",
            "port": "80",
            "status": "1",
            "lastup": "0",
            "lastdown": "1348650607",
            "dcheckid": "5",
            "ip": "192.168.1.134",
            "dns": "john.local"
        },
        {
            "dserviceid": "13",
            "dhostid": "11",
            "value": "",
            "port": "21",
            "status": "1",
            "lastup": "0",
            "lastdown": "1348650610",
            "dcheckid": "6",
            "ip": "192.168.1.134",
            "dns": "john.local"
        }
    ],
    "id": 1
}
```

[comment]: # ({/b65bc2ec-09e9b2a3})

[comment]: # ({6c01021b-2647a177})
### See also

-   [Discovered
    host](/manual/api/reference/dhost/object#discovered-host)
-   [Discovery
    check](/manual/api/reference/dcheck/object#discovery-check)
-   [Host](/manual/api/reference/host/object#host)

[comment]: # ({/6c01021b-2647a177})

[comment]: # ({76ef9e21-76ef9e21})
### Source

CDService::get() in *ui/include/classes/api/services/CDService.php*.

[comment]: # ({/76ef9e21-76ef9e21})
