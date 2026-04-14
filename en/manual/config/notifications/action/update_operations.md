[comment]: # ({6eb0119d-6eb0119d})
# 4 Update operations

[comment]: # ({/6eb0119d-6eb0119d})

[comment]: # ({eba5b6e1-68ae5c34})
#### Overview

Update operations are available in actions with the following event
sources:

-   *Triggers* - when problems are
    [updated](/manual/acknowledgment#updating_problems) by other users,
    i.e. commented upon, acknowledged, severity has been changed, closed
    (manually);
-   *Services* - when the severity of a service has changed but the
    service is still not recovered.

Please note that users do not receive notifications about their own updates.

Both messages and remote commands are supported in update operations.
While several operations can be added, escalation is not supported - all
operations are assigned to a single step and therefore will be performed
simultaneously.

[comment]: # ({/eba5b6e1-68ae5c34})

[comment]: # ({72c9350a-1379ee27})
#### Configuring an update operation

To configure an update operation, follow these steps:

1.  Go to the *Operations* tab in the [action configuration](/manual/config/notifications/action#configuring-an-action) form.

2.  To configure a new update operation, click *Add* in the *Update operations* section.
To edit an existing operation, click *Edit* next to the operation.

3.  Configure the [operation details](/manual/config/notifications/action/update_operations#update-operation-details).

![](../../../../../assets/en/manual/config/notifications/action_operation.png){width="600"}

[comment]: # ({/72c9350a-1379ee27})

[comment]: # ({acb4cc31-175ae116})
#### Update operation details

![](../../../../../assets/en/manual/config/update_operation_details.png)

Update operations offer the same set of parameters as [Recovery operations](/manual/config/notifications/action/recovery_operations#recovery-operation-details).

[comment]: # ({/acb4cc31-175ae116})
