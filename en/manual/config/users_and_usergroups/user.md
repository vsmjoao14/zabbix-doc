[comment]: # ({6f10822d-6f10822d})
# 1 Configuring a user

[comment]: # ({/6f10822d-6f10822d})

[comment]: # ({1b3b13d9-5f8fb5e5})
#### Overview

The initial Zabbix installation has two predefined users:

-   *Admin* - a Zabbix
    [superuser](/manual/config/users_and_usergroups/permissions#user_types)
    with full permissions.
-   *guest* - a special Zabbix
    [user](/manual/config/users_and_usergroups/permissions#user_types).
    The 'guest' user is disabled by default. If you add it to the Guests
    user group, you may log in with this user and access monitoring pages in Zabbix.
    Note that by default, 'guest' has no permissions on
    Zabbix objects.

To configure a user:

-   Go to *Users → Users*.
-   Click on *Create user* (or on a user name to edit an existing
    user).
-   Edit user attributes in the form.

[comment]: # ({/1b3b13d9-5f8fb5e5})

[comment]: # ({12b16e04-2b69e181})
#### General attributes

The *User* tab contains general user attributes:

![](../../../../assets/en/manual/config/user.png){width="600"}

All mandatory input fields are marked with a red asterisk.

|Parameter|Description|
|--|--------|
|*Username*|Unique username, used as the login name.|
|*Name*|User first name (optional).<br>If not empty, visible in acknowledgment information and notification recipient information.|
|*Last name*|User last name (optional).<br>If not empty, visible in acknowledgment information and notification recipient information.|
|*Groups*|Select [user groups](usergroup) the user belongs to. This field is auto-complete so starting to type the name of a user group will offer a dropdown of matching groups. Scroll down to select. Alternatively, click on *Select* to add groups. Click on 'x' to remove the selected.<br>Adherence to user groups determines what host groups and hosts the user will have [access to](permissions).|
|*Password*|Two fields for entering the user password, or a *Change password* button if the user already exists.<br>Clicking on the *Change password* button opens two fields for entering a new password.<br>For the user with the *Super admin role* changing own password, clicking on the *Change password* button opens an additional field for entering the current (old) password.<br>On a successful password change, the user for which the password was changed will be logged out of all active sessions.<br>Note that the password can only be changed for users using Zabbix [internal authentication](/manual/web_interface/frontend_sections/users/authentication#default-authentication).|
|*Language*|Language of the Zabbix frontend.<br>The php gettext extension is required for the translations to work.|
|*Time zone*|Select the time zone to override global [time zone](/manual/web_interface/time_zone#overview) on user level or select **System default** to use global time zone settings.|
|*Theme*|Defines how the frontend looks like:<br>**System default** - use default system settings<br>**Blue** - standard blue theme<br>**Dark** - alternative dark theme<br>**High-contrast light** - light theme with high contrast<br>**High-contrast dark** - dark theme with high contrast|
|*Auto-login*|Mark this checkbox to make Zabbix remember the user and log the user in automatically for 30 days. <br>When logging in with [*Remember for 30 days*](/manual/quickstart/login#persistent-login):<br>- Auto-logout is reset (session persists for 30 days).<br>- Auto-login is enabled for seamless re-authentication.<br>When logging in without *Remember for 30 days*:<br>- Auto-login is enabled for seamless re-authentication.<br>- Auto-logout remains governed by the standard timeout setting. <br>Browser cookies are used for this.|
|*Auto-logout*|With this checkbox marked the user will be logged out automatically, after the set amount of seconds (minimum 90 seconds, maximum 1 day).<br>Note, that this setting is overridden if [*Remember for 30 days*](/manual/quickstart/login#persistent-login) is enabled, as the session is extended for the full period.<br>[Time suffixes](/manual/appendix/suffixes) are supported, e.g. 90s, 5m, 2h, 1d.<br>Note that this option will not work:<br>\* If the "Show warning if Zabbix server is down" global configuration option is enabled and Zabbix frontend is kept open.<br>\* When Monitoring menu pages perform background information refreshes.<br>\* If logging in with the *Remember me for 30 days* option checked.|
|*Refresh*|Set the refresh rate used for graphs, plain text data, etc. Can be set to 0 to disable.<br>[Time suffixes](/manual/appendix/suffixes) are supported, e.g. 90s, 5m, 1h.|
|*Rows per page*|You can determine how many rows per page will be displayed in lists.|
|*URL (after login)*|You can make Zabbix transfer the user to a specific URL after successful login, for example, to *Problems* page.|

[comment]: # ({/12b16e04-2b69e181})

[comment]: # ({6e290608-f35e11e2})
#### User media

The *Media* tab contains a listing of all media defined for the user.
Media are used for sending notifications. 

![](../../../../assets/en/manual/config/user_media.png){width="600"}

Click on *Add* to assign media to the user.

If the media type has been disabled:

-   A yellow info icon is displayed after the name.
-   *Disabled* is displayed in the Status column.

See the [Media types](/manual/config/notifications/media#user_media)
section for details on configuring user media.

[comment]: # ({/6e290608-f35e11e2})

[comment]: # ({07399e01-bc3b9c76})
#### Permissions

The *Permissions* tab contains information on the following elements:

-   User role (mandatory for any newly created user) that can only be changed by a *Super admin* type user.

::: noteimportant
Users cannot be created without a [user role](/manual/config/users_and_usergroups/permissions#user-roles) (except with Zabbix [User API](/manual/api/reference/user/object)).
Previously created users which do not have a role may still be edited without assigning a role to them.
However, once a role is assigned, it can only be changed, not removed.
<br><br>
Note that users without a role can log into Zabbix only using [LDAP](/manual/web_interface/frontend_sections/users/authentication/ldap) or [SAML](/manual/web_interface/frontend_sections/users/authentication/saml) authentication, provided their LDAP/SAML information matches the user group mappings configured in Zabbix.
:::

-   User type (*User*, *Admin*, *Super admin*) that is defined in the user role configuration.
-   Host and template groups that the user has access to.
    -   *User* and *Admin* type users, by default, do not have access to any groups, templates, and hosts.
        To grant such access, users must be included in user groups configured with permissions to the relevant entities.
-   Access rights to sections and elements of Zabbix frontend, modules, and API methods.
    -   Elements with allowed access are displayed in green color, while those with denied access - in light gray color.
-   Rights to perform specific actions.
    -   Actions that the user is allowed to perform are displayed in green color, while those that are denied - in light gray color.

See the [Permissions](permissions) page for details.

[comment]: # ({/07399e01-bc3b9c76})
