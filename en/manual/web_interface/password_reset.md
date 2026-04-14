[comment]: # ({4de0e0fb-862df6f7})
# 12 Resetting password

[comment]: # ({/4de0e0fb-862df6f7})

[comment]: # ({2edac0a3-1ccf89df})
### Overview

This section describes the steps for resetting user passwords in Zabbix.

[comment]: # ({/2edac0a3-1ccf89df})

[comment]: # ({72f70ca6-f217f2e7})
### Steps

Turn to your Zabbix administrator if you have forgotten your Zabbix password and cannot log in. 

A Super administrator user can change passwords for all users in the user [configuration form](/manual/config/users_and_usergroups/user#general-attributes).

If a Super administrator has forgotten their password and cannot log in, the following SQL query must be run to apply the default password to the Super admin user (replace 'Admin' with the appropriate Super admin username):

    UPDATE users SET passwd = '$2a$10$ZXIvHAEP2ZM.dLXTm6uPHOMVlARXX7cqjbhM6Fn0cANzkCQBWpMrS' WHERE username = 'Admin';

After running this query, the user password will be set to *zabbix*. Make sure to change the default password on the first login.

[comment]: # ({/72f70ca6-f217f2e7})
