[comment]: # aside:2

[comment]: # ({c179cb27-c179cb27})
# dashboard.create

[comment]: # ({/c179cb27-c179cb27})

[comment]: # ({62480fae-00970602})
### Description

`object dashboard.create(object/array dashboards)`

This method allows to create new dashboards.

::: noteclassic
This method is available to users of any type. Permissions
to call the method can be revoked in user role settings. See [User
roles](/manual/web_interface/frontend_sections/users/user_roles)
for more information.
:::

[comment]: # ({/62480fae-00970602})

[comment]: # ({db685496-df2301b4})
### Parameters

`(object/array)` Dashboards to create.

Additionally to the [standard dashboard properties](object#dashboard),
the method accepts the following parameters.

|Parameter|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|pages|array|[Dashboard pages](object#dashboard-page) to be created for the dashboard. Dashboard pages will be ordered in the same order as specified.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *required*|
|users|array|[Dashboard user](object#dashboard-user) shares to be created on the dashboard.|
|userGroups|array|[Dashboard user group](object#dashboard-user-group) shares to be created on the dashboard.|

[comment]: # ({/db685496-df2301b4})

[comment]: # ({f460a18e-f460a18e})
### Return values

`(object)` Returns an object containing the IDs of the created
dashboards under the `dashboardids` property. The order of the returned
IDs matches the order of the passed dashboards.

[comment]: # ({/f460a18e-f460a18e})

[comment]: # ({b41637d2-b41637d2})
### Examples

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({edddc7a0-b33dc2ee})
#### Creating a dashboard

Create a dashboard named "My dashboard" with one Problems widget with
tags and using two types of sharing (user group and user) on a single
dashboard page.

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "dashboard.create",
    "params": {
        "name": "My dashboard",
        "display_period": 30,
        "auto_start": 1,
        "pages": [
            {
                "widgets": [
                    {
                        "type": "problems",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 1,
                                "name": "tags.0.tag",
                                "value": "service"
                            },
                            {
                                "type": 0,
                                "name": "tags.0.operator",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "tags.0.value",
                                "value": "zabbix_server"
                            }
                        ]
                    }
                ]
            }
        ],
        "userGroups": [
            {
                "usrgrpid": "7",
                "permission": 2
            }
        ],
        "users": [
            {
                "userid": "4",
                "permission": 3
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
        "dashboardids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/edddc7a0-b33dc2ee})

[comment]: # ({9c4ba6ce-299ae089})
### See also

-   [Dashboard page](object#dashboard-page)
-   [Dashboard widget](object#dashboard-widget)
-   [Dashboard widget field](object#dashboard-widget-field)
-   [Dashboard user](object#dashboard-user)
-   [Dashboard user group](object#dashboard-user-group)

[comment]: # ({/9c4ba6ce-299ae089})

[comment]: # ({7d488f32-7d488f32})
### Source

CDashboard::create() in
*ui/include/classes/api/services/CDashboard.php*.

[comment]: # ({/7d488f32-7d488f32})
