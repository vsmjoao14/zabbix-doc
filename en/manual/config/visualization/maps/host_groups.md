[comment]: # ({5954ce5d-5954ce5d})
# 2 Host group elements

[comment]: # ({/5954ce5d-5954ce5d})

[comment]: # ({00017d0d-134d1a9e})
#### Overview

This section explains how to add a [*Host group*](/manual/config/hosts/host_groups) type element when configuring a [network map](/manual/config/visualization/maps/map).

[comment]: # ({/00017d0d-134d1a9e})

[comment]: # ({5053ceb8-cc7d692a})
#### Configuration

![](../../../../../assets/en/manual/config/visualization/maps/map_host_group.png){width="600"}

All mandatory input fields are marked with a red asterisk.

This table consists of parameters typical for *Host group* element type:

|Parameter|Description|
|--|--------|
|*Type*|Select Type of the element:<br>**Host group** - Icon representing the status of all triggers of all hosts belonging to the selected group.|
|*Show*|Show options:<br>**Host group** - Selecting this option will result as one single icon displaying corresponding information about the certain host group.<br>**Host group elements** - Selecting this option will result as multiple icons displaying corresponding information about every single element (host) of the certain host group.|
|*Area type*|This setting is available if *Show* is set to *Host group elements*:<br>**Fit to map** - All host group elements are equally placed within the map.<br>**Custom size** - A manual setting of the map area for all the host group elements to be displayed.|
|*Area size*|This setting is available if *Area type* is set to *Custom size*:<br>**Width** - Value in pixels to specify the map area width.<br>**Height** - Value in pixels to specify the map area height.|
|*Placing algorithm*|**Grid** - Only available option of displaying all the host group elements.|
|*Label*|Icon label, any string.<br>[Macros](/manual/config/macros) and multiline strings can be used in labels.<br>If the type of the map element is *Host group* specifying certain macros has an impact on the map view displaying corresponding information about every single host. For example, if [{HOST.IP}](/manual/appendix/macros/supported_by_location#hosts) macro is used, the edit map view will only display the macro {HOST.IP} itself while map view will include and display each host's unique IP address.|

[comment]: # ({/5053ceb8-cc7d692a})

[comment]: # ({83ccaf8c-a843184c})
#### Viewing host group elements

This option is available if the *Host group elements* show option is chosen. 
When selecting *Host group elements* as the *show* option, you will at first see only one icon for the host group. 
However, when you save the map and then go to the map view, you will see that the map includes all the elements (hosts) of the certain host group:

|Map editing view|Map view|
|----------------|--------|
|![](../../../../../assets/en/manual/config/visualization/maps/map_host_group_conf.png){width="450"}|![](../../../../../assets/en/manual/config/visualization/maps/map_host_group_view.png){width="450"}|

Notice how the [{HOST.HOST}](/manual/appendix/macros/supported_by_location#hosts) macro is used. 
In map editing, the macro name is unresolved, while in map view all the unique names of the hosts are displayed.

[comment]: # ({/83ccaf8c-a843184c})
