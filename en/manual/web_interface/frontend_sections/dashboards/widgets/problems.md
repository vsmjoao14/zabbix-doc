[comment]: # ({41272003-791a9202})
# 22 Problems

[comment]: # ({/41272003-791a9202})

[comment]: # ({6510ba52-a5eba2b2})
#### Overview

In this widget you can display current problems.
The information in this widget is similar to *Monitoring* > *Problems*.

Up to 1000 records can be displayed (100 before Zabbix 7.0.6).

[comment]: # ({/6510ba52-a5eba2b2})

[comment]: # ({a2029924-e51a32f4})
#### Configuration

To configure, select *Problems* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/problems_widget.png){width="600"}

You can limit how many problems are displayed in the widget in various ways - by problem status, problem name, severity, host group, host, event tag, acknowledgment status, etc.

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Show*|Filter by problem status:<br>**Recent problems** - unresolved and recently resolved problems are displayed (default);<br>**Problems** - unresolved problems are displayed;<br>**History** - history of all events is displayed.|
|*Host groups*|Select host groups to display problems of in the widget.<br>Alternatively, select a compatible widget as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for host groups.<br>This field is auto-complete, so starting to type the name of a group will offer a dropdown of matching groups.<br>Specifying a parent host group implicitly selects all nested host groups.<br>Problems from these host groups will be displayed in the widget; if no host groups are entered, problems from all host groups will be displayed.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Exclude host groups*|Select host groups to hide problems of from the widget.<br>This field is auto-complete, so starting to type the name of a group will offer a dropdown of matching groups.<br>Specifying a parent host group implicitly selects all nested host groups.<br>Problems from these host groups will not be displayed in the widget. For example, hosts 001, 002, 003 may be in Group A and hosts 002, 003 in Group B as well. If we select to *show* Group A and *exclude* Group B at the same time, only problems from host 001 will be displayed in the widget.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Select hosts to display problems of in the widget.<br>Alternatively, select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This field is auto-complete, so starting to type the name of a host will offer a dropdown of matching hosts.<br>If no hosts are entered, problems of all hosts will be displayed.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Problem*|You can limit the number of problems displayed by their name.<br>If you enter a string here, only those problems whose name contains the entered string will be displayed.<br>Macros are not expanded.|
|*Severity*|Mark problem severities to filter problems to be displayed in the widget.<br>If no severities are marked, all problems will be displayed.|
|*Problem tags*|Specify problem tags to limit the number of problems displayed in the widget.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set. Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the *Or* condition;<br>**Or** - enough if one condition is met.<br><br>When filtered, the tags specified here will be displayed first with the problem, unless overridden by the *Tag display priority* (see below) list.|
|*Show tags*|Select the number of displayed tags:<br>**None** - no *Tags* column;<br>**1** - *Tags* column contains one tag;<br>**2** - *Tags* column contains two tags;<br>**3** - *Tags* column contains three tags.<br>To see all tags for the problem roll your mouse over the three dots icon.|
|*Tag name*|Select tag name display mode:<br>**Full** - tag names and values are displayed in full;<br>**Shortened** - tag names are shortened to 3 symbols, but tag values are displayed in full;<br>**None** - only tag values are displayed; no names.|
|*Tag display priority*|Enter tag display priority for a problem, as a comma-separated list of tags.<br>Only tag names should be used, no values.<br>Example: `Services,Applications,Application`<br>The tags of this list will always be displayed first, overriding the natural ordering by alphabet.|
|*Show operational data*|Select the mode for displaying [operational data](/manual/web_interface/frontend_sections/monitoring/problems#operational_data_of_problems):<br>**None** - no operational data is displayed;<br>**Separately** - operational data is displayed in a separate column;<br>**With problem name** - append operational data to the problem name, using parentheses for the operational data.|
|*Show symptoms*|Mark the checkbox to display in its own line problems classified as symptoms.|
|*Show suppressed problems*|Mark the checkbox to display problems that would otherwise be suppressed (not shown) because of host maintenance or single [problem suppression](/manual/acknowledgment/suppression).|
|*Acknowledgement status*|Filter to display all problems, unacknowledged problems only, or acknowledged problems only. Mark the additional checkbox to filter out those problems ever acknowledged by you.|
|*Sort entries by*|Sort entries by:<br>**Time** (descending or ascending);<br>**Severity** (descending or ascending);<br>**Problem name** (descending or ascending);<br>**Host** (descending or ascending).<br><br>Sorting entries by **Host** (descending or ascending) is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Show timeline*|Mark the checkbox to display a visual timeline.|
|*Highlight whole row*|Mark the checkbox to highlight the full line for unresolved problems. The problem severity color is used for highlighting.<br>*Highlight whole row* is not available in the high-contrast themes.<br>This option is supported since Zabbix 7.0.19.|
|*Show lines*|Specify the number of problem lines to display.|

[comment]: # ({/a2029924-e51a32f4})

[comment]: # ({c3ab299c-699e3996})

#### Using the widget

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/problems_widget_view.png){width="600"}

Problems widget offers quick access to additional information:

- Click on the problem date (in the Time column) or the recovery date (in the Recovery Time column) to view [event details](/manual/web_interface/frontend_sections/monitoring/problems#viewing-details).
- If the Info field is not empty, hover over the displayed icon to view additional details.
- Click on the host name to open the [host menu](/manual/web_interface/menu/host_menu).
- Click on the problem name to open the [event menu](/manual/web_interface/menu/event_menu).
- Hover over or click on the problem duration to view [problem event popup](#problem-event-popup).
- Pressing Update opens an [Update problem](/manual/acknowledgment#updating-problems) window.
- Hover over or press on the gray arrow icon in Actions column to view list of executed actions.

##### Problem event popup

The problem event popup includes the list of problem events for this trigger and, if defined, the trigger description and a clickable URL.

![](../../../../../../assets/en/manual/web_interface/problem_event_popup.png){width="600"}

To bring up the problem event popup:

-   Roll a mouse over the problem duration in the *Duration* column of the *Problems* widget.
The popup disappears once you remove the mouse from the duration.
-   Click on the duration in the *Duration* column of the *Problems* widget.
The popup disappears only if you click on the duration again.

[comment]: # ({/c3ab299c-699e3996})
