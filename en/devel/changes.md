[comment]: # aside:4

[comment]: # ({a8ae085f-0288c9d9})
# Changes to extension development

This page lists all changes to developing custom Zabbix extensions.

[comment]: # ({/a8ae085f-0288c9d9})

[comment]: # ({f5740493-ac597f9b})
### Changes from 6.4 to 7.0

[comment]: # ({/f5740493-ac597f9b})

[comment]: # ({a450d340-b89e6d52})
[ZBXNEXT-8086](https://support.zabbix.com/browse/ZBXNEXT-8086) The `template_support` object key is no longer supported for the `manifest.json` file [`widget`](/devel/modules/file_structure/manifest#widget) parameter.
It is no longer required to determine whether a widget should be available on template dashboards, because, since Zabbix 7.0, template dashboards support all widgets.
For more information, see [What's new in Zabbix 7.0.0](/manual/introduction/whatsnew700#expanded-widget-availability-on-template-dashboards).

[comment]: # ({/a450d340-b89e6d52})

[comment]: # ({731401e3-046078fa})
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145), [ZBXNEXT-8683](https://support.zabbix.com/browse/ZBXNEXT-8683), [ZBXNEXT-8686](https://support.zabbix.com/browse/ZBXNEXT-8686) The following [CWidgetField](/devel/modules/widgets/configuration#cwidgetfield) form field classes have been created:

-   *CWidgetFieldTimePeriod*
-   *CWidgetFieldPatternSelect*
-   *CWidgetFieldPatternSelectItem*
-   *CWidgetFieldPatternSelectHost* (replaces *CWidgetFieldHostPatternSelect*)
-   *CWidgetFieldMultiSelectOverrideHost* (replaces *CWidgetFieldWidgetSelect*)

The *CWidgetFieldGraphDataSet* and *CWidgetFieldGraphOverride* classes have been removed.

For class description, refer to the [CWidgetField](/devel/modules/widgets/configuration#cwidgetfield) section.

[comment]: # ({/731401e3-046078fa})
