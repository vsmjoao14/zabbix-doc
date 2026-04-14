[comment]: # ({d12677af-d12677af})
# 3 Availability report

[comment]: # ({/d12677af-d12677af})

[comment]: # ({0f90316c-75fed46f})
#### Overview

In *Reports > Availability report* you can see what proportion of time each trigger has been in problem/ok state.
The percentage of time for each state is displayed.

Thus it is easy to determine the availability situation of various elements on your system.

![](../../../../../assets/en/manual/web_interface/availability_host.png){width="600"}

From the drop-down in the upper right corner, you can choose the selection mode - whether to display triggers by hosts or by triggers belonging to a template.

![](../../../../../assets/en/manual/web_interface/availability_trigger.png){width="600"}

The name of the trigger is a link to the latest events of that trigger.

[comment]: # ({/0f90316c-75fed46f})

[comment]: # ({2b00024e-f7f02710})
#### Using filter

The filter can help narrow down the number of hosts and/or triggers displayed.
For better search performance, data is searched with macros unresolved.

The filter is located below the *Availability report* section name.
It can be opened and collapsed by clicking on the *Filter* tab on the right.

[comment]: # ({/2b00024e-f7f02710})

[comment]: # ({fdc35d8a-51ddfece})
##### Filtering by trigger template

In the *By trigger template* mode results can be filtered by one or several parameters listed below.

|Parameter|Description|
|--|--------|
|*Template group*|Filter hosts by triggers that are inherited from templates belonging to the selected template group.|
|*Template*|Filter hosts by triggers that are inherited from the selected template, including nested templates.<br>If a nested template has its own triggers, those triggers will not be displayed.|
|*Template trigger*|Filter hosts by the selected trigger. Other triggers of the filtered hosts will not be displayed.|
|*Host group*|Filter hosts belonging to the selected host group.|

[comment]: # ({/fdc35d8a-51ddfece})

[comment]: # ({bde4a867-22214967})
##### Filtering by host

In the *By host* mode results can be filtered by a host or by the host group.
Specifying a parent host group implicitly selects all nested host groups.

[comment]: # ({/bde4a867-22214967})

[comment]: # ({cb773211-0533be8a})
#### Time period selector

The [*Time period* selector](/manual/web_interface/time_period_selector) allows to select often required periods with one mouse click.
The *Time period* selector can be expanded and collapsed by clicking the *Time period* tab next to the filter.

Clicking on *Show* in the Graph column displays a bar graph where availability information is displayed in bar format each bar representing a past week of the current year.

![](../../../../../assets/en/manual/web_interface/availability_bar.png){width="600"}

The green part of a bar stands for OK time and red for problem time.

[comment]: # ({/cb773211-0533be8a})

[comment]: # ({18cd7ff8-effect})
#### Effect of maintenance periods

[Maintenance](/manual/maintenance) does not automatically exclude time from the availability report.
Only maintenance [configured](/manual/maintenance#configuration) as *No data collection* stops polling (so no problems are generated) and therefore leaves the availability percentage unchanged for affected triggers.

[comment]: # ({/18cd7ff8-effect})
