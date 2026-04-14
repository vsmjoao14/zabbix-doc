[comment]: # ({9b3e99c3-64e71448})
# 2 LDAP

[comment]: # ({/9b3e99c3-64e71448})

[comment]: # ({d8164d18-28a1e9c5})
#### Overview

External LDAP [authentication](/manual/web_interface/frontend_sections/users/authentication) can be used to check user names and passwords.

Zabbix LDAP authentication works at least with Microsoft Active Directory and OpenLDAP.

If only LDAP sign-in is configured, then the user must also exist in Zabbix, however, its Zabbix password will not be used.
If authentication is successful, then Zabbix will match a local username with the username attribute returned by LDAP.

[comment]: # ({/d8164d18-28a1e9c5})

[comment]: # ({fffd400f-3654e16b})

#### User provisioning

It is possible to configure JIT (just-in-time) **user provisioning** for LDAP users.
In this case, it is not required that a user already exists in Zabbix.
The user account can be created when the user logs into Zabbix for the first time.

When an LDAP user enters their LDAP login and password, Zabbix checks the *default* LDAP server if this user exists.
If the user exists and does not have an account in Zabbix yet, a new user is created in Zabbix and the user is able to log in.

A user created via JIT provisioning is associated with the LDAP server (directory) that is set as the default at the time of creation.
Changing the default LDAP server later does not change or update the LDAP server linked to users that were already provisioned.

:::noteimportant
If JIT provisioning is enabled, a user group for deprovisioned users must be specified in the *Authentication* tab.
:::

JIT provisioning also allows to update provisioned user accounts based on changes in LDAP.
For example, if a user is moved from one LDAP group to another, the user will also be moved from one group to another in Zabbix; if a user is removed from an LDAP group, the user will also be removed from the group in Zabbix and, if not belonging to any other group, added to the user group for deprovisioned users.
Provisioned user accounts are updated based on the configured [provisioning period](#configuration) or when the user logs into Zabbix.

Note that background provisioning is done by Zabbix frontend when the user is interacting with it or at least has an open frontend page in the browser.
There are no dedicated background processes to provision users.

LDAP supports three ways to bind to the directory for authentication and searches:

-   Anonymous binding — no *Bind DN* / *Bind password* is provided and the LDAP server allows anonymous queries.
-   Dedicated bind user (service account) — a specific LDAP account is set in *Bind DN* / *Bind password* and is used by Zabbix for searching and provisioning.
This is the recommended and most flexible option because Zabbix can perform searches and background provisioning without end-user credentials.
-   Direct user binding — Zabbix performs the bind using the credentials the user enters at login (no *Bind DN* / *Bind password* configured); this is configured by including a placeholder such as `uid=%{user}` in the Base DN.
In this mode Zabbix only has access to the user's password during the interactive login.
As a result, provisioning actions that require authenticating to LDAP outside of the user's login session (for example, using the [*Provision now*](/manual/web_interface/frontend_sections/users/user_list#mass-editing-options) button or running background provisioning when the user is not actively logged in) cannot authenticate and therefore will not work.
Provisioning and updates for direct user binding happen only at the moment the user logs in.

[comment]: # ({/fffd400f-3654e16b})

[comment]: # ({df61670c-c7234b3e})

#### Multiple servers

Several LDAP servers can be defined, if necessary.
For example, a different server can be used to authenticate a different user group.
Once LDAP servers are configured, in [user group](/manual/config/users_and_usergroups/usergroup#configuration) configuration it becomes possible to select the required LDAP server for the respective user group.

If a user is in multiple user groups and multiple LDAP servers, the first server in the list of LDAP servers sorted by name in ascending order will be used for authentication.

[comment]: # ({/df61670c-c7234b3e})

[comment]: # ({4f56263d-e085db50})

#### Configuration

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_ldap.png)

Configuration parameters:

|Parameter|Description|
|--|--------|
|*Enable LDAP authentication*|Mark the checkbox to enable LDAP authentication.|
|*Enable JIT provisioning*|Mark the checkbox to enable JIT provisioning.|
|*Servers*|Click on *Add* to configure an LDAP server (see [LDAP server configuration](#ldap-server-configuration) below).|
|*Case-sensitive login*|Unmark the checkbox to disable case-sensitive login for usernames (enabled by default).<br>Disabling case-sensitive login allows, for example, to log in as "admin" even if the Zabbix user is "Admin" or "ADMIN".<br>Please note that if case-sensitive login is disabled and there are multiple Zabbix users with similar usernames (e.g., Admin and admin), the login for those users will always be denied with the following error message: "Authentication failed: supplied credentials are not unique."|
|*Provisioning period*|Set the provisioning period, i.e. how often the logged in user will be provisioned while working with the frontend.|

[comment]: # ({/4f56263d-e085db50})

[comment]: # ({38568a3e-9c2f07ee})

#### LDAP server configuration

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_ldap_server.png)

LDAP server configuration parameters:

|Parameter|Description|
|--|--------|
|*Name*|Name of the LDAP server in Zabbix configuration.|
|*Host*|Hostname, IP or URI of the LDAP server. Examples: ldap.example.com, 127.0.0.1, ldap://ldap.example.com<br>For secure LDAP server, use *ldaps* protocol and hostname. Example: ldaps://ldap.example.com<br>With OpenLDAP 2.x.x and later, a full LDAP URI of the form ldap://hostname:port or ldaps://hostname:port may be used.|
|*Port*|Port of the LDAP server. Default is 389.<br>For secure LDAP connection port number is normally 636.<br>Not used when using full LDAP URIs.|
|*Base DN*|Base path to user accounts in LDAP server:<br>ou=Users,ou=system (for OpenLDAP),<br>DC=company,DC=com (for Microsoft Active Directory)<br> uid=%{user},dc=example,dc=com (for direct user binding, see a note below)|
|*Search attribute*|LDAP account attribute used for search:<br>uid (for OpenLDAP),<br>sAMAccountName (for Microsoft Active Directory)|
|*Bind DN*|LDAP account for binding and searching over the LDAP server, examples:<br>uid=ldap\_search,ou=system (for OpenLDAP),<br>CN=ldap\_search,OU=user\_group,DC=company,DC=com (for Microsoft Active Directory)<br>Anonymous binding is also supported. Note that anonymous binding potentially opens up domain configuration to unauthorized users (information about users, computers, servers, groups, services, etc.). For security reasons, disable anonymous binds on LDAP hosts and use authenticated access instead.|
|*Bind password*|LDAP password of the account for binding and searching over the LDAP server.|
|*Description*|Description of the LDAP server.|
|*Configure JIT provisioning*|Mark this checkbox to show options related to JIT provisioning.|
|*Group configuration*|Select the group configuration method:<br>**memberOf** - by searching users and their group membership attribute<br>**groupOfNames** - by searching groups through the member attribute<br>Note that memberOf is preferable as it is faster; use groupOfNames if your LDAP server does not support `memberOf` or group filtering is required.|
|*Group name attribute*|Specify the attribute to get the group name from all objects in the `memberOf` attribute (see the *User group membership attribute* field)<br>The group name is necessary for user group mapping.|
|*User group membership attribute*|Specify the attribute that contains information about the groups that the user belongs to (e.g. `memberOf`).<br>For example, the memberOf attribute may hold information like this: `memberOf=cn=zabbix-admin,ou=Groups,dc=example,dc=com`<br>This field is available only for the memberOf method.|
|*User name attribute*|Specify the attribute that contains the user's first name.|
|*User last name attribute*|Specify the attribute that contains the user's last name.|
|*User group mapping*|Map an LDAP user group pattern to Zabbix user group and user role.<br>This is required to determine what user group/role the provisioned user will get in Zabbix.<br>Click on *Add* to add a mapping.<br>The *LDAP group pattern* field supports wildcards. The group name must match an existing group.<br>If an LDAP user matches several Zabbix user groups, the user becomes a member of all of them.<br>If a user matches several Zabbix user roles, the user will get the one with the highest permission level among them.|
|*Media type mapping*|Map the user's LDAP [media](/manual/config/notifications/media) attributes (e.g. email) to Zabbix user media for sending notifications (the attribute value is used as the media [*Send to*](/manual/config/notifications/media#user-media) field).|
|*Advanced configuration*|Click on the *Advanced configuration* label to display advanced configuration options (see below).|
|*StartTLS*|Mark the checkbox to use the StartTLS operation when connecting to LDAP server. The connection will fall if the server doesn't support StartTLS.<br>StartTLS cannot be used with servers that use the *ldaps* protocol.|
|*Search filter*|Define a custom string when authenticating a user in LDAP. The following placeholders are supported:<br>`%{attr}` - search attribute name (uid, sAMAccountName)<br>`%{user}` - user username value to authenticate<br>For example, to carry out a case-sensitive search within the case-insensitive LDAP or Microsoft Active Directory environment, the string can be defined as follows:<br>`(%{attr}:caseExactMatch:=%{user})`.<br>If the filter is not customized, LDAP will use the default: `(%{attr}=%{user})`.|

::: noteclassic
To configure an LDAP server for **direct user binding**, append an attribute uid=%{user} to the *Base DN* parameter (for example,*uid=%{user},dc=example,dc=com*) and leave *BindDN* and *Bind password* parameters empty.
When authenticating, a placeholder %{user} will be replaced by the username entered during login.<br>
With direct user binding Zabbix only has access to the user's credentials during the interactive login.
Therefore, provisioning tasks that operate without an interactive login (for example, the *Provision now* button or the [`user.provision`](/manual/api/reference/user/provision) API method) will ignore users that authenticate using direct user binding because Zabbix cannot bind on their behalf.
Use anonymous binding or a dedicated bind user (service account) if you need provisioning and LDAP searches to work from the frontend without requiring the end-user to be logged in.
:::

The following fields are specific to "groupOfNames" as the *Group configuration* method:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_ldap_server2.png)

|Parameter|Description|
|--|--------|
|*Group base DN*|Base path to the groups in LDAP server.|
|*Group name attribute*|Specify the attribute to get the group name in the specified base path to groups.<br>The group name is necessary for user group mapping.|
|*Group member attribute*|Specify the attribute that contains information about the members of the group in LDAP (e.g. `member`).|
|*Reference attribute*|Specify the reference attribute for the group filter (see the *Group filter* field).<br>Then use `%{ref}` in the group filter to get values for the attribute specified here.|
|*Group filter*|Specify the filter to retrieve the group that the user is member of.<br>For example, `(member=uid=%{ref},ou=Users,dc=example,dc=com)` will match "User1" if the member attribute of the group is `uid=User1,ou=Users,dc=example,dc=com` and will return the group that "User1" is a member of.|

::: notewarning
In case of trouble with certificates, to make a secure LDAP connection (ldaps) work you may need to add a `TLS_REQCERT allow` line to the /etc/openldap/ldap.conf configuration file.
It may decrease the security of connection to the LDAP catalog.
:::

::: notetip
It is recommended to create a separate LDAP account (*Bind DN*) to perform binding and searching over the LDAP server with minimal privileges in the LDAP instead of using real user accounts (used for logging in Zabbix frontend).<br>
Such an approach provides more security and does not require changing the *Bind password* when the user changes his own password in the LDAP server.<br>
In the table above it's the *ldap\_search* account name.
:::

[comment]: # ({/38568a3e-9c2f07ee})

[comment]: # ({6b688a6e-5c3e92b7})

##### Testing access

The *Test* button allows to test user access:

|Parameter|Description|
|--|--------|
|*Login*|LDAP user name to test (prefilled with the current user name from Zabbix frontend). This user name must exist in the LDAP server.<br>Zabbix will not activate LDAP authentication if it is unable to authenticate the test user.|
|*User password*|LDAP user password to test.|

[comment]: # ({/6b688a6e-5c3e92b7})
