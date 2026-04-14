[comment]: # ({d06988c6-92acb257})
# 12 What's new in Zabbix 7.0.7

[comment]: # ({/d06988c6-92acb257})

[comment]: # ({17a278b9-59850d67})
#### Filter media type usage in actions

The *Display actions* option has been added to the [media types](/manual/web_interface/frontend_sections/alerts/mediatypes#using-filter) filter.
You may now use the filter to display actions in the *Used in actions* column based on the scope of their media type usage (defined by the *Send to media type* parameter in action [operation details](/manual/config/notifications/action/operation#operation-details)).

Additionally, the action [operation details](/manual/config/notifications/action/operation#operation-details) parameter *Send only to* has been renamed to *Send to media type*, and its option *All* has been renamed to *All available*.

[comment]: # ({/17a278b9-59850d67})

[comment]: # ({f37041e3-a95941f3})
#### Automatic broadcasting of first entity in widgets

Widgets supporting entity selection (e.g., *Item navigator*) now automatically broadcast data for the first available entity, without the need to select the entity first.
For details, see [Widget behavior](/manual/web_interface/frontend_sections/dashboards/widgets#widget-behavior).

[comment]: # ({/f37041e3-a95941f3})

[comment]: # ({ebf7716c-8de21223})

#### Identifying items with highest preprocessing task queue

A top.peak property has been added to the [diaginfo](/manual/concepts/server#runtime-control) output allowing to identify items with the highest preprocessing task queue.

[comment]: # ({/ebf7716c-8de21223})

[comment]: # ({ac545e4e-f5456fb9})
#### Templates

All templates have been updated to reintroduce trigger name prefixes that were removed in Zabbix 7.0.0.

For other changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.7).

[comment]: # ({/ac545e4e-f5456fb9})
