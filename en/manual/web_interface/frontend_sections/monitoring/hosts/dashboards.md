[comment]: # ({e4af05b0-3120273f})
# 2 Host dashboards

[comment]: # ({/e4af05b0-3120273f})

[comment]: # ({936eb854-6ace3ad8})
#### Overview

Host dashboards look similar to [global dashboards](/manual/web_interface/frontend_sections/dashboards);
however, host dashboards lack an [owner](/manual/web_interface/frontend_sections/dashboards#creating-a-dashboard) and display data only for the selected host.

![](../../../../../../assets/en/manual/config/visualization/host_dashboards.png){width="600"}

When viewing host dashboards, you can switch between the configured dashboards by clicking:

- the dashboard tabs;
- the ![](../../../../../../assets/en/manual/config/visualization/arrow_left.png) ![](../../../../../../assets/en/manual/config/visualization/arrow_right.png) arrow buttons under the header;
- the ![](../../../../../../assets/en/manual/config/visualization/arrow_down.png) arrow button under the header, which will display the full list of host dashboards available.

To switch to the *Monitoring → Hosts* section, click the *All hosts* navigation link under the header in the upper left corner.

[comment]: # ({/936eb854-6ace3ad8})

[comment]: # ({9b18cda1-80602f76})
#### Configuration

Host dashboards are configured at the [template](/manual/config/templates/template#adding-dashboards) level.
Once a template is linked to a host, host dashboards are generated for that host.
Note that host dashboards *cannot* be configured in the [*Dashboards*](/manual/web_interface/frontend_sections/dashboards) section, which is reserved for global dashboards.

Widgets of host dashboards can also be configured only at the [template](/manual/config/templates/template#adding-dashboards) level, except for changing the [refresh interval](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters).
Moreover, widgets of host dashboards can only be copied to other host dashboards within the same template.
Note that widgets from global dashboards *cannot* be copied to host dashboards.

::: noteclassic
Host dashboards used to be host screens before Zabbix 5.2.
When importing an older template that contains screens, the screen import will be ignored.
:::

[comment]: # ({/9b18cda1-80602f76})

[comment]: # ({2c070e45-42cd2a89})
#### Access

Host dashboards can be accessed:

- after searching for a host name in [global search](/manual/web_interface/global_search) (click the *Dashboards* link provided in the search results);
- after clicking a host name in *Inventory → [Hosts](/manual/web_interface/frontend_sections/inventory/hosts)* (click the *Dashboards* link provided in the host overview);
- from the [host menu](/manual/web_interface/menu/host_menu) by clicking *Dashboards*.

![](../../../../../../assets/en/manual/config/visualization/host_menu_dashboards.png)

Note that host dashboards *cannot* be directly accessed in the *[Dashboards](/manual/web_interface/frontend_sections/dashboards)* section, which is reserved for global dashboards.

[comment]: # ({/2c070e45-42cd2a89})
