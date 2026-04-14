[comment]: # ({6e32ec39-6e32ec39})
# 2 Scheduled reports

[comment]: # ({/6e32ec39-6e32ec39})

[comment]: # ({5dd2104f-94e249fa})
#### Overview

In *Reports → Scheduled reports*, users with sufficient permissions can [configure](/manual/config/reports) scheduled generation of PDF versions of the dashboards, which will be sent by email to specified recipients.

![](../../../../../assets/en/manual/web_interface/scheduled_overview.png){width="600"}

The opening screen displays information about scheduled reports, which can be filtered out for easy navigation - see [Using filter](#using_filter) section below.

Displayed data:

|Column|Description|
|--|--------|
|*Name*|Name of the report. Clicking it opens the report [configuration form](/manual/config/reports#configuration).|
|*Owner*|User who created the report.|
|*Repeats*|Report generation frequency (daily/weekly/monthly/yearly).|
|*Period*|Time period for which the report is prepared (previous day, week, month, or year).|
|*Last sent*|The date and time when the latest report has been sent.|
|*Status*|Current status of the report (enabled/disabled/expired). Users with sufficient permissions can change the status by clicking it - from "Enabled" to "Disabled" (and back); from "Expired" to "Disabled" (and back). For users with insufficient rights, the status is not clickable.|
|*Info*|Displays informative icons:<br>A red icon indicates that report generation has failed; hovering over it will display a tooltip with the error information.<br>A yellow icon indicates that a report was generated, but sending to some (or all) recipients has failed or that a report is expired; hovering over it will display a tooltip with additional information.|

[comment]: # ({/5dd2104f-94e249fa})

[comment]: # ({e652beae-39dd2c80})
##### Using filter

You may use the filter to narrow down the list of reports. For better search performance, data is searched with macros unresolved.

The following filtering options are available:

-   *Name* - partial name match is allowed
-   *Show* - created by current user or all reports
-   *Status* - select between "Any" (show all reports), "Enabled", "Disabled", or "Expired"

The filter is located below the *Scheduled reports* section name. It can be opened and collapsed by clicking the *Filter* tab in the upper right corner.

[comment]: # ({/e652beae-39dd2c80})

[comment]: # ({05022589-814fdf02})
##### Mass update

Sometimes you may want to delete or change the status of a number of reports at once. Instead of opening each individual report for editing, you may use the mass update function for that.

To mass-update some reports, do the following:

-   Mark the checkboxes of the reports to update in the list
-   Click the required button below the list to make the changes (*Enable*, *Disable*, or *Delete*)

[comment]: # ({/05022589-814fdf02})
