[comment]: # ({bba949fc-bba949fc})
# 3 User settings

[comment]: # ({/bba949fc-bba949fc})

[comment]: # ({2cdeed04-2f38d1c3})
#### Overview

Depending on user role permissions, the *User settings* section may contain the following pages:

-   *Profile* or *User profile* - for customizing certain Zabbix frontend features.
-   *API tokens* - for managing API tokens assigned to the current user.

The list of available pages appears upon clicking the ![](../../../assets/en/manual/web_interface/user_profile.png) user icon near the bottom of the Zabbix menu (not available for the *guest* user).
It is also possible to switch between pages by using the title dropdown in the top left corner.

|   |   |
|---|---|
|![](../../../assets/en/manual/web_interface/user_settings_menu.png){width="300"}|![](../../../assets/en/manual/web_interface/user_settings_selector.png){width="300"}|
|Third-level menu.|Title dropdown.|

[comment]: # ({/2cdeed04-2f38d1c3})

[comment]: # ({a1bb3a9a-8fcf9738})
#### User profile

The *User profile* section provides options to set a custom interface language, color theme, number of rows displayed in the lists, etc.
The changes made here will be applied to the current user only.

The *User* tab allows you to set various user preferences.

![profile.png](../../../assets/en/manual/web_interface/profile.png){width="600"}

|Parameter|Description|
|--|--------|
|*Password*|Click on the *Change password* button to open three fields: *Old password*, *New password*, *New password (once again)*.<br>On a successful password change, the user will be logged out of all active sessions.<br>Note that the password can only be changed for users using Zabbix [internal authentication](/manual/web_interface/frontend_sections/users/authentication#default-authentication).|
|*Language*|Select the interface language of your choice or select **System default** to use default system settings.<br>Selecting *English (en_US)* will also enable the US time/date format in the frontend.<br>For more information, see [Installation of additional frontend languages](/manual/appendix/install/locales).|
|*Time zone*|Select the time zone to override the global [time zone](/manual/web_interface/time_zone#overview) on the user level or select **System default** to use global time zone settings.|
|*Theme*|Select a color theme specifically for your profile:<br>**System default** - use default system settings;<br>**Blue** - standard blue theme;<br>**Dark** - alternative dark theme;<br>**High-contrast light** - light theme with high contrast;<br>**High-contrast dark** - dark theme with high contrast.|
|*Auto-login*|Mark this checkbox to make Zabbix remember you and log you in automatically for 30 days. <br>When logging in with [*Remember for 30 days*](/manual/quickstart/login#persistent-login) enabled:<br>- Auto-logout timer is reset (session persists until the 30-day period ends).<br>- Auto-login is enabled on subsequent visits within 30 days. <br>When logging in without *Remember for 30 days*:<br>- Auto-login parameter is cleared.<br>- Auto-logout follows the configured timeout as usual.<br>Browser cookies are used for this.|
|*Auto-logout*|With this checkbox marked, you will be logged out automatically after the set amount of seconds (minimum 90 seconds, maximum 1 day).<br>Note, that if logging in with [*Remember for 30 days*](/manual/quickstart/login#persistent-login) enabled, the auto-logout timer is overridden, keeping your session active for the full period.<br>[Time suffixes](/manual/appendix/suffixes) are supported, for example: 90s, 5m, 2h, 1d.<br>Note that this option will not work in the following cases:<br>\* When the [*Monitoring*](/manual/web_interface/frontend_sections/monitoring) menu pages perform background information refreshes. In case pages that are refreshing data in a specific time interval (dashboards, graphs, latest data, etc.) are left open, the session lifetime is extended, respectively disabling the auto-logout feature.<br>\* If logging in with the [*Remember me for 30 days*](/manual/installation/frontend#log-in) option checked.<br>\* When authentication is performed via an SSO Identity Provider (IdP), auto-logout ends only the Zabbix session. The SSO session with the IdP remains active, so the user may be able to log back in without entering a password.<br>*Auto-logout* can also accept "0", meaning that the auto-logout feature becomes disabled after profile settings update.|
|*Refresh*|Set how often the information on the [*Monitoring*](/manual/web_interface/frontend_sections/monitoring) menu pages will be refreshed (minimum 0 seconds, maximum 1 hour).<br>[Time suffixes](/manual/appendix/suffixes) are supported, for example: 30s, 90s, 1m, 1h.|
|*Rows per page*|Set how many rows will be displayed per page in the lists. Fewer rows (and fewer records to display) result in faster loading times.|
|*URL (after login)*|Set a specific URL to be displayed after login. Instead of the default *Dashboards*, it can be, for example, the URL of *Monitoring* > *Triggers*.|

The *Media* tab allows you to specify [media details](/manual/config/notifications/media#user_media) for the user, such as media types and addresses to use and when to use them to deliver notifications.

![profile\_b.png](../../../assets/en/manual/web_interface/profile_b.png){width="600"}

If the media type has been disabled:

-   a yellow info icon is displayed after the name;
-   "Disabled" is displayed in the *Status* column.

::: noteclassic
Only *Admin* and *Super admin* type [users](/manual/config/users_and_usergroups/permissions#user-types) can change their own media details.
:::

Note that for provisioned users:

-    provisioned user media cannot be deleted; 
-    provisioned user media can be disabled/enabled;
-    such provisioned user media fields as *When active*, *Use if severity* and *Enabled* can be manually edited;
-    additional user media can be added (for example, additional email addresses) for provisioned users manually;
-    manually added user media can be deleted.

The *Frontend notifications* tab allows you to set [global notifications](/manual/web_interface/user_profile/global_notifications).

[comment]: # ({/a1bb3a9a-8fcf9738})

[comment]: # ({1ecd28f0-960ba61e})
#### API tokens

The *API tokens* section allows you to view tokens assigned to the user, edit token details and [create new tokens](/manual/web_interface/frontend_sections/users/api_tokens).
This section is available to a user only if the *Manage API tokens* action is allowed in the [user role](/manual/web_interface/frontend_sections/users/user_roles) settings.

![](../../../assets/en/manual/web_interface/user_tokens.png){width="600"}

You can filter API tokens by name, expiry date, or status (*Enabled/Disabled*).
Click on the token status in the list to quickly enable/disable a token.
You can also enable/disable multiple tokens at once by selecting them in the list and then clicking on the *Enable/Disable* buttons below the list.

::: noteimportant
Users cannot view the *Auth token* value of the tokens assigned to them in Zabbix.
The *Auth token* value is displayed only once - immediately after creating a token.
If the token has been lost, it has to be regenerated.
:::

[comment]: # ({/1ecd28f0-960ba61e})
