[comment]: # ({2444c88a-2091b9ba})
# 8 Geomap

[comment]: # ({/2444c88a-2091b9ba})

[comment]: # ({4603440c-ea309297})
#### Overview

Geomap widget displays hosts as markers on a geographical map using open-source JavaScript interactive maps library Leaflet.

::: noteclassic
Zabbix offers multiple predefined map tile service providers and an option to add a custom tile service provider or even host tiles themselves (configurable in the *Administration > General > Geographical maps* [menu section](/manual/web_interface/frontend_sections/administration/general#geographical_maps)).
:::

[comment]: # ({/4603440c-ea309297})

[comment]: # ({8153884d-8e1da957})
By default, the widget displays all enabled hosts that have valid coordinates defined in their [inventory](/manual/config/hosts/inventory).
It is possible to configure host filtering in the widget parameters.

The valid host coordinates are: 

- Latitude: from -90 to 90 (can be integer or float number) 
- Longitude: from -180 to 180 (can be integer or float number) 

[comment]: # ({/8153884d-8e1da957})

[comment]: # ({98ed7bd1-08db40dc})
#### Configuration

To add the widget, select *Geomap* as type.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/geomap.png)

[comment]: # ({/98ed7bd1-08db40dc})

[comment]: # ({bd432379-e0aba304})
In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Host groups*|Select host groups to be displayed on the map.<br>Alternatively, select a compatible widget as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for host groups.<br>This field is auto-complete, so starting to type the name of a group will offer a dropdown of matching groups.<br>If nothing is selected in both *Host groups* and *Hosts* fields, all hosts with valid coordinates will be displayed.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Select hosts to be displayed on the map.<br>Alternatively, select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This field is auto-complete, so starting to type the name of a host will offer a dropdown of matching hosts.<br>If nothing is selected in both *Host groups* and *Hosts* fields, all hosts with valid coordinates will be displayed.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Tags*|Specify tags to limit the number of hosts displayed in the widget.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set. Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the *Or* condition;<br>**Or** - enough if one condition is met.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Initial view*|Comma-separated center coordinates and an optional zoom level to display when the widget is initially loaded in the format `<latitude>,<longitude>,<zoom>`<br>If initial zoom is specified, the Geomap widget is loaded at the given zoom level. Otherwise, initial zoom is calculated as half of the [max zoom](/manual/web_interface/frontend_sections/administration/general#geographical_maps) for the particular tile provider.<br>The initial view is ignored if the default view is set (see below).<br>Examples:<br>40.6892494,-74.0466891<br>40.6892494,-122.0466891|

[comment]: # ({/bd432379-e0aba304})

[comment]: # ({67de882a-620ce415})
Host markers displayed on the map have the color of the host's most serious problem and green color if a host has no problems.
Clicking on a host marker allows viewing the host's visible name and the number of
unresolved problems grouped by severity.
Clicking on the visible name will open [host menu](/manual/web_interface/menu/host_menu).

Hosts displayed on the map can be filtered by problem severity.
Press on the filter icon in the widget's upper right corner and mark the required severities.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/geomap_widget_filter.png)

[comment]: # ({/67de882a-620ce415})

[comment]: # ({8d80d372-e9bb04a4})
It is possible to zoom in and out the map by using the plus and minus buttons in the widget's upper left corner or by using the mouse scroll wheel or touchpad.
To set the current view as default, right-click anywhere on the map and select *Set this view as default*.
This setting will override *Initial view* widget parameter for the current user.
To undo this action, right-click anywhere on the map again and select *Reset to initial view*.

When *Initial view* or *Default view* is set, you can return to this view at any time by pressing on the home icon on the left.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/geomap_widget3.png)

[comment]: # ({/8d80d372-e9bb04a4})
