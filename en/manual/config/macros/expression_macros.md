[comment]: # ({fea50b39-b9198e3b})
# 6 Expression macros

[comment]: # ({/fea50b39-b9198e3b})

[comment]: # ({18702d06-e27300f7})
#### Overview

Expression macros let you perform calculations in fields.

Their value is calculated by first resolving any inner macros and then evaluating the resulting expression.

Syntax:

```html
{?EXPRESSION}
```

`EXPRESSION` uses the same syntax and supports the same [functions](/manual/appendix/functions) as [trigger expressions](/manual/config/triggers/expression).

Example:

```html
{?trendavg(/host/item1,1M:now/M)/trendavg(/host/item1,1M:now/M-1y)*100}
```

For locations that support expression macros, search for "{?EXPRESSION}" in the [supported macro](/manual/appendix/macros/supported_by_location) table.

Notes on usage:

-   Use [{HOST.HOST<1-9>}](/manual/appendix/macros/supported_by_location#hosthost) and [{ITEM.KEY<1-9>}](/manual/appendix/macros/supported_by_location#itemkey) macros to reference hosts and items—for example, `{?max(/{HOST.HOST}/{ITEM.KEY},3h)}`
-   In templates, use [{HOST.HOST<1-9>}](/manual/appendix/macros/supported_by_location#hosthost) macros or omit the host altogether for the first host—for example, `{?avg(//item1,1h)}`—instead of template names, as template names are not replaced with host names during [template linking](/manual/config/templates/linking).

See also [Trigger expression examples](/manual/config/triggers/expression#example_18) for an example of using an expression macro in an event name.

[comment]: # ({/18702d06-e27300f7})
