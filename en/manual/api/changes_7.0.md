[comment]: # ({84a4a3cf-a5338437})
# Appendix 3. Changes in 7.0

[comment]: # ({/84a4a3cf-a5338437})

[comment]: # ({1772a389-8c712475})
## 7.0.19

[comment]: # ({/1772a389-8c712475})

[comment]: # ({3f2cb649-999f1dbb})
#### dashboard

[ZBXNEXT-10143](https://support.zabbix.com/browse/ZBXNEXT-10143) Added new dashboard widget field `highlight_row` in [problems](/manual/api/reference/dashboard/widget_fields/problems) widget.

[comment]: # ({/3f2cb649-999f1dbb})

[comment]: # ({b52bde53-9a5dd1e1})
#### task

[ZBX-26202](https://support.zabbix.com/browse/ZBX-26202) `task.create`: *Admin* and *User* type users may now create 'Execute now' tasks.

[comment]: # ({/b52bde53-9a5dd1e1})

[comment]: # ({2f9fc557-a44f4ccb})
## 7.0.14

[comment]: # ({/2f9fc557-a44f4ccb})

[comment]: # ({6000b42f-31e2551c})
#### dashboard

[ZBX-25929](https://support.zabbix.com/browse/ZBX-25929) Removed dashboard widget fields `date_size`, `time_size`, `tzone_size` in [`clock`](/manual/api/reference/dashboard/widget_fields/clock) widget.

[comment]: # ({/6000b42f-31e2551c})

[comment]: # ({f46f2ba7-479b51f2})
## 7.0.11

[comment]: # ({/f46f2ba7-479b51f2})

[comment]: # ({1b4aaf5a-bfa6c20c})
#### API

[ZBX-22952](https://support.zabbix.com/browse/ZBX-22952) Added support for accepting headers in a case-insensitive way (e.g., `authorization`, `Authorization`, and `AUTHORIZATION` are treated the same).

[comment]: # ({/1b4aaf5a-bfa6c20c})

[comment]: # ({c7b79455-e93e91ae})
## 7.0.10

[comment]: # ({/c7b79455-e93e91ae})

[comment]: # ({e1f3ca18-15a4aff8})
#### alert

[ZBX-26023](https://support.zabbix.com/browse/ZBX-26023) `alert.get`: *Admin* and *User* type users may now retrieve "message" (0) type alert data about users in their user group.

[comment]: # ({/e1f3ca18-15a4aff8})

[comment]: # ({b0855b6c-45ab4889})
#### drule

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `drule.update`: It is no longer possible to delete a discovery rule check that is used in action condition. In such case, an error message is returned instead of automatically disabling the action.

[comment]: # ({/b0855b6c-45ab4889})

[comment]: # ({f2286b81-cec6709c})
#### host

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `host.delete`: It is no longer possible to delete a host that is used in action condition or operation. In such cases, an error message is returned instead of automatically disabling the action.

[comment]: # ({/f2286b81-cec6709c})

[comment]: # ({dc184a1e-96abd719})
#### hostgroup

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `hostgroup.delete`: It is no longer possible to delete a host group that is used in action condition or operation. In such cases, an error message is returned instead of automatically disabling the action.

[comment]: # ({/dc184a1e-96abd719})

[comment]: # ({8bcda643-cf461967})
#### template

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `template.delete`: It is no longer possible to delete a template that is used in action condition or operation. In such cases, an error message is returned instead of automatically disabling the action.

[comment]: # ({/8bcda643-cf461967})

[comment]: # ({53d5e8e6-8c4c13cb})
#### trigger

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `trigger.delete`: It is no longer possible to delete a trigger that is used in action condition. In such case, an error message is returned instead of automatically disabling the action.

[comment]: # ({/53d5e8e6-8c4c13cb})

[comment]: # ({38929f8e-9992de28})
## 7.0.9

[comment]: # ({/38929f8e-9992de28})

[comment]: # ({c523bd83-a9bd4561})
#### alert

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `alert.get`: Parameter `selectUsers` now returns data based on the restrictions added to `user.get` method.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `alert.get`: *Admin* and *User* type users may now retrieve "message" (0) type alert data only about their own user.

[comment]: # ({/c523bd83-a9bd4561})

[comment]: # ({84dfb90e-870e8693})
#### mediatype

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `mediatype.get`: Parameter `selectUsers` now returns data based on the restrictions added to `user.get` method.

[comment]: # ({/84dfb90e-870e8693})

[comment]: # ({2bf1dc49-b24983c6})
#### role

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `role.get`: Parameter `selectUsers` now returns data based on the restrictions added to `user.get` method.

[comment]: # ({/2bf1dc49-b24983c6})

[comment]: # ({7830cc95-bcddad7f})
#### user

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) Added new property `provisioned` to User object and user Media object.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) Properties `ts_provisioned`, `userdirectoryid`, and `userdirectory_mediaid` are now supported only for *Super admin* type users.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `user.get`: When requesting user media, permissions, or role information, *Admin* and *User* type users may retrieve data only about their own user.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `user.get`: *Admin* and *User* type users may now retrieve only the following [User object](/manual/api/reference/user/object) properties for their own user: `userid`, `attempt_clock`, `attempt_failed`, `attempt_ip`, `autologin`, `autologout`, `lang`, `name`, `provisioned`, `refresh`, `roleid`, `rows_per_page`, `surname`, `theme`, `timezone`, `url`, `username`. For users in their user group: `userid`, `name`, `surname`, `username`.

[comment]: # ({/7830cc95-bcddad7f})

[comment]: # ({e8dbde2c-43266671})
#### usergroup

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) Properties `mfaid` and `userdirectoryid` are now supported only for *Super admin* type users.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `usergroup.get`: Parameter `mfaids` is now supported only for *Super admin* type users.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `usergroup.get`: Parameter `selectUsers` now returns data based on the restrictions added to `user.get` method.

[comment]: # ({/e8dbde2c-43266671})

[comment]: # ({1dcfd8d3-016a4fce})
## 7.0.7

[comment]: # ({/1dcfd8d3-016a4fce})

[comment]: # ({2dda17f6-26fa1c5c})
#### API

[ZBX-25732](https://support.zabbix.com/browse/ZBX-25732) Added support for `Authorization` HTTP request header and `OPTIONS` HTTP request method in cross-origin requests ([CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)).

[comment]: # ({/2dda17f6-26fa1c5c})

[comment]: # ({04c523f5-c130beef})
## 7.0.6

[comment]: # ({/04c523f5-c130beef})

[comment]: # ({1bb8bec8-d2ab124b})
#### alert

[ZBXNEXT-9404](https://support.zabbix.com/browse/ZBXNEXT-9404) `alert.get`: *User* type users may now retrieve the following [Media type object](/manual/api/reference/mediatype/object) properties with the `selectMediatypes` parameter: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/1bb8bec8-d2ab124b})

[comment]: # ({832913c4-440fcd50})
#### mediatype

[ZBXNEXT-9404](https://support.zabbix.com/browse/ZBXNEXT-9404) `mediatype.get`: *User* type users may now retrieve the following [Media type object](/manual/api/reference/mediatype/object) properties: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/832913c4-440fcd50})

[comment]: # ({84acafd6-a8b05268})
#### user

[ZBXNEXT-9404](https://support.zabbix.com/browse/ZBXNEXT-9404) `user.get`: *User* type users may now retrieve the following [Media type object](/manual/api/reference/mediatype/object) properties with the `selectMediatypes` parameter: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/84acafd6-a8b05268})

[comment]: # ({3a5e28ba-d300cd1b})
## 7.0.4

[comment]: # ({/3a5e28ba-d300cd1b})

[comment]: # ({361cfef5-ae1c1898})
#### alert

[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `alert.get`: *Admin* type users may now retrieve only the following [Media type object](/manual/api/reference/mediatype/object) properties with the `selectMediatypes` parameter: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/361cfef5-ae1c1898})

[comment]: # ({60ab8930-46c46a9b})
#### mediatype

[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `mediatype.get`: Parameter `selectMessageTemplates` is now supported only for *Super admin* type users.<br>
[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `mediatype.get`: *Admin* type users may now retrieve only the following [Media type object](/manual/api/reference/mediatype/object) properties: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.<br>
[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `mediatype.get`: When requesting user-related information of media types, *Admin* type users may now retrieve only data about their own user.

[comment]: # ({/60ab8930-46c46a9b})

[comment]: # ({b8a4c29b-1f92132c})
#### user

[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `user.get`: *Admin* type users may now retrieve only the following [Media type object](/manual/api/reference/mediatype/object) properties with the `selectMediatypes` parameter: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/b8a4c29b-1f92132c})

[comment]: # ({4fd078a1-ca9d7f42})
## 7.0.1

[comment]: # ({/4fd078a1-ca9d7f42})

[comment]: # ({ba9c6fbf-6d808141})
#### dashboard

[ZBXNEXT-9215](https://support.zabbix.com/browse/ZBXNEXT-9215) Added new dashboard widget field `ds.0.itemids.0._reference` in [`svggraph`](/manual/api/reference/dashboard/widget_fields/graph#data-set) and [`piechart`](/manual/api/reference/dashboard/widget_fields/pie_chart#data-set) widgets.<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331) Added new dashboard widget field `stroke` in [`piechart`](/manual/api/reference/dashboard/widget_fields/pie_chart) widget.

[comment]: # ({/ba9c6fbf-6d808141})
