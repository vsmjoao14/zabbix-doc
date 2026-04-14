[comment]: # ({70a6015a-70a6015a})
# 5 User parameters

[comment]: # ({/70a6015a-70a6015a})

[comment]: # ({727ff70a-9a4b2756})
#### Overview

Sometimes you may want to run an agent check that does not come
predefined with Zabbix. This is where user parameters come to help.

You may write a command that retrieves the data you need and include it
in the user parameter in the [agent configuration
file](/manual/appendix/config/zabbix_agentd) ('UserParameter'
configuration parameter).

A user parameter has the following syntax:

    UserParameter=<key>,<command>

As you can see, a user parameter also contains a key. The key will be
necessary when configuring an item. Enter a key of your choice that will
be easy to reference (it must be unique within a host).

Restart the agent or use the agent [runtime
control](/manual/concepts/agent#runtime_control) option to pick up the
new parameter, e. g.:

    zabbix_agentd -R userparameter_reload

Then, when [configuring an item](/manual/config/items/item), enter the key to reference the
command from the user parameter you want executed.

User parameters are commands executed by Zabbix agent.
Note that up to 16MB of data can be returned before [item value preprocessing](/manual/config/items/preprocessing) steps.

**/bin/sh** is used as a command line interpreter under UNIX operating systems.
User parameters obey the agent check timeout; if timeout is reached the forked user parameter process is terminated.

See also:

-   [Step-by-step
    tutorial](/manual/config/items/userparameters/extending_agent) on
    making use of user parameters
-   [Command execution](/manual/appendix/command_execution)

[comment]: # ({/727ff70a-9a4b2756})

[comment]: # ({53dfad45-53dfad45})
##### Examples of simple user parameters

A simple command:

    UserParameter=ping,echo 1

The agent will always return '1' for an item with 'ping' key.

A more complex example:

    UserParameter=mysql.ping,mysqladmin -uroot ping | grep -c alive

The agent will return '1', if MySQL server is alive, '0' - otherwise.

[comment]: # ({/53dfad45-53dfad45})

[comment]: # ({64b08883-e619711f})
#### Flexible user parameters

Flexible user parameters accept parameters with the key. This way a
flexible user parameter can be the basis for creating several items.

Flexible user parameters have the following syntax:

    UserParameter=key[*],command

|Parameter|Description|
|--|--------|
|**Key**|Unique item key. The \[\*\] defines that this key accepts parameters within the brackets.<br>Parameters are given when configuring the item.|
|**Command**|Command to be executed to evaluate value of the key.<br>*For flexible user parameters only*:<br>You may use positional references $1…$9 in the command to refer to the respective parameter in the item key.<br>Zabbix parses the parameters enclosed in \[ \] of the item key and substitutes $1,...,$9 in the command accordingly.<br>$0 will be substituted by the original command (prior to expansion of $0,...,$9) to be run.<br>Positional references are interpreted regardless of whether they are enclosed between double (") or single (') quotes.<br>To use positional references unaltered, specify a double dollar sign - for example, awk '{print $$2}'. In this case `$$2` will actually turn into `$2` when executing the command.|

::: noteimportant
Positional references with the $ sign are searched
for and replaced by Zabbix agent only for flexible user parameters. For
simple user parameters, such reference processing is skipped and,
therefore, any $ sign quoting is not necessary.
:::

::: noteimportant
Certain characters are not allowed in user parameters by default.
For the complete list of characters, see [UnsafeUserParameters](/manual/appendix/config/zabbix_agentd#unsafeuserparameters).
:::

[comment]: # ({/64b08883-e619711f})

[comment]: # ({5c6e8e3c-5c6e8e3c})
##### Example 1

Something very simple:

    UserParameter=ping[*],echo $1

We may define unlimited number of items for monitoring all having format
ping\[something\].

-   ping\[0\] - will always return '0'
-   ping\[aaa\] - will always return 'aaa'

[comment]: # ({/5c6e8e3c-5c6e8e3c})

[comment]: # ({db2a6e16-db2a6e16})
##### Example 2

Let's add more sense!

    UserParameter=mysql.ping[*],mysqladmin -u$1 -p$2 ping | grep -c alive

This parameter can be used for monitoring availability of MySQL
database. We can pass user name and password:

    mysql.ping[zabbix,our_password]

[comment]: # ({/db2a6e16-db2a6e16})

[comment]: # ({dd3ac3fa-dd3ac3fa})
##### Example 3

How many lines matching a regular expression in a file?

    UserParameter=wc[*],grep -c "$2" $1

This parameter can be used to calculate number of lines in a file.

    wc[/etc/passwd,root]
    wc[/etc/services,zabbix]

[comment]: # ({/dd3ac3fa-dd3ac3fa})

[comment]: # ({f7cfa576-a5d86054})
#### Command result

The return value of the command is a standard output together with a standard error produced by the command.

::: noteimportant
An item that returns text (character, log, or text type of information) will not become unsupported in case of a standard error output.
:::

The return value is limited to 16MB (including trailing whitespace that is truncated); [database limits](/manual/config/items/item#text-data-limits) also apply.

User parameters that return text (character, log, or text type of information) can also return a whitespace.
In case of an invalid result, the item will become unsupported.

[comment]: # ({/f7cfa576-a5d86054})
