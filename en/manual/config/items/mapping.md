[comment]: # ({2224a200-e8992262})
# 8 Value mapping

[comment]: # ({/2224a200-e8992262})

[comment]: # ({cb8222c8-2d2da55e})
#### Overview

Value mapping allows configuring a more user-friendly representation of received values using mappings between numeric/string values and string representations.

For example, when an item's value is "0" or "1," value mappings can be used to represent these values in a more user-friendly manner:

-   0 → Not Available
-   1 → Available

Value mappings for data backup types could be configured as follows:

-   F → Full
-   D → Differential
-   I → Incremental

Value ranges for voltage could be configured as follows:

-   \<=209 → Low
-   210-230 → OK
-   \>=231 → High

Value mapping is used in Zabbix frontend and notifications sent by media types.

::: noteimportant
Substitution of the received value with the configured representation is performed both in Zabbix frontend and server;
however, the server handles substitution only in the following cases:<br><br>

- when populating [host inventory](/manual/config/hosts/inventory#inventory-overview);
- when expanding [supported macros](/manual/appendix/macros/supported_by_location) {ITEM.VALUE}, {ITEM.LASTVALUE}, {EVENT.OPDATA}, and {EVENT.CAUSE.OPDATA}.
:::

Value mappings are set up on templates or hosts.
Once configured, they are available for all items within the respective template or host.
When [configuring items](/manual/config/items/item#configuration), specify the name of a previously configured value mapping in the *Value mapping* parameter.

::: noteclassic
There is no value map inheritance - hosts and templates do not inherit value mappings from linked templates.
Template items on a host will continue to use the value mappings configured on the template.
:::

::: noteclassic
Value mappings can be used with items having *Numeric (unsigned)*, *Numeric (float)*, and *Character* types of information.
:::

Value mappings are exported/imported with the respective template or host.
They can also be mass-updated using the [host](/manual/config/hosts/hostupdate) and [template](/manual/config/templates/mass) mass update forms.

[comment]: # ({/cb8222c8-2d2da55e})

[comment]: # ({158cd610-18d7ef55})
#### Configuration

To configure a value mapping, follow these steps:

1\. Open the host or template configuration form.

2\. In the *Value mapping* tab, click *Add* to add a new value mapping, or click on the name of an existing mapping to edit it.

![](../../../../assets/en/manual/config/items/value_mapping.png)

Parameters of a value mapping:

|Parameter|<|Description|
|-|----------|----------------------------------------|
|*Name*|<|Unique name for the set of value mappings.|
|*Mappings*|<|Individual rules for mapping numeric/string values to string representations.<br><br>Mapping is applied in the order of the rules that can be reordered by dragging.|
| |*Type*|Mapping type:<br>**equals** - equal values will be mapped;<br>**is greater than or equals** - equal or greater values will be mapped;<br>**is less than or equals** - equal or smaller values will be mapped;<br>**in range** - values in range will be mapped; the range is expressed as <number1>-<number2> or <number>; multiple ranges are supported (for example, 1-10,101-110,201);<br>**regexp** - values corresponding to the [regular expression](/manual/regular_expressions) will be mapped (global regular expressions are not supported);<br>**default** - all outstanding values will be mapped, other than those with specific mappings.<br><br>For mapping ranges, only numeric value types (*is greater than or equals*, *is less than or equals*, *in range*) are supported.|
|^|*Value*|Incoming value (may contain a range or regular expression, depending on the mapping type).|
|^|*Mapped to*|String representation (up to 64 characters) for the incoming value.|

All mandatory input fields are marked with a red asterisk.

When viewing the value mapping in the list, only the first three mappings are visible, with three dots indicating that more mappings exist.

![](../../../../assets/en/manual/config/items/value_map_list.png)

[comment]: # ({/158cd610-18d7ef55})

[comment]: # ({74c7cb6d-6241051d})
#### Value mapping example

One of the predefined agent items *Zabbix agent ping* uses a template-level value mapping "Zabbix agent ping status" to display its values.

![](../../../../assets/en/manual/config/items/value_mapping2.png)

In the item [configuration form](/manual/config/items/item#configuration), you can find a reference to this value mapping in the *Value mapping* field:

![](../../../../assets/en/manual/config/items/item_value_mapping.png)

This mapping is used in the *Monitoring* → *Latest data* section to display "Up" (with the raw value in parentheses).

![](../../../../assets/en/manual/config/items/value_display.png){width="600"}

::: noteclassic
In the *Latest data* section, displayed values are shortened to 20 symbols.
If value mapping is used, this shortening is not applied to the mapped value but only to the raw value (displayed in parentheses).
:::

Without a predefined value mapping, you would only see "1", which might be challenging to understand.

![](../../../../assets/en/manual/config/items/value_display2.png){width="600"}

[comment]: # ({/74c7cb6d-6241051d})
