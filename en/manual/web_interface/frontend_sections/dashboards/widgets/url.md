[comment]: # ({935965bf-8f310831})
# 29 URL

[comment]: # ({/935965bf-8f310831})

[comment]: # ({de63a307-de63a307})
#### Overview

This widget displays the content retrieved from the specified URL.

[comment]: # ({/de63a307-de63a307})

[comment]: # ({4a57b058-b6837968})
#### Configuration

To configure, select *URL* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/url.png)

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*URL*|Enter the URL to display (up to 2048 characters).<br>External URLs must start with `http://` or `https://`.<br>Internal URLs support relative paths (for example, `zabbix.php?action=report.status`).<br>{HOST.\*} macros are supported.|
|*Override host*|Select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|

::: noteimportant
Browsers might not load an HTTP page configured in
the widget if Zabbix frontend is accessed over HTTPS.
:::

[comment]: # ({/4a57b058-b6837968})
