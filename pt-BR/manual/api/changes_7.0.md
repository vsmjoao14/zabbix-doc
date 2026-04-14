[comment]: # ({84a4a3cf-a5338437})
# Apêndice 3. Mudanças na versão 7.0

[comment]: # ({/84a4a3cf-a5338437})

[comment]: # ({1772a389-8c712475})
## 7.0.19

[comment]: # ({/1772a389-8c712475})

[comment]: # ({3f2cb649-999f1dbb})
#### dashboard

[ZBXNEXT-10143](https://support.zabbix.com/browse/ZBXNEXT-10143) Adicionado novo campo de widget de dashboard `highlight_row` no widget [problems](/manual/api/reference/dashboard/widget_fields/problems).

[comment]: # ({/3f2cb649-999f1dbb})

[comment]: # ({b52bde53-9a5dd1e1})
#### tarefa

[ZBX-26202](https://support.zabbix.com/browse/ZBX-26202) `task.create`: usuários dos tipos *Admin* e *User* agora podem criar tarefas 'Executar agora'.

[comment]: # ({/b52bde53-9a5dd1e1})

[comment]: # ({2f9fc557-a44f4ccb})
## 7.0.14

[comment]: # ({/2f9fc557-a44f4ccb})

[comment]: # ({6000b42f-31e2551c})
#### dashboard

[ZBX-25929](https://support.zabbix.com/browse/ZBX-25929) Removidos os campos do widget do dashboard `date_size`, `time_size`, `tzone_size` no widget [`clock`](/manual/api/reference/dashboard/widget_fields/clock).

[comment]: # ({/6000b42f-31e2551c})

[comment]: # ({f46f2ba7-479b51f2})
## 7.0.11

[comment]: # ({/f46f2ba7-479b51f2})

[comment]: # ({1b4aaf5a-bfa6c20c})
#### API

[ZBX-22952](https://support.zabbix.com/browse/ZBX-22952) Adicionado suporte para aceitar cabeçalhos de forma case-insensitive (por exemplo, `authorization`, `Authorization` e `AUTHORIZATION` são tratados da mesma forma).

[comment]: # ({/1b4aaf5a-bfa6c20c})

[comment]: # ({c7b79455-e93e91ae})
## 7.0.10

[comment]: # ({/c7b79455-e93e91ae})

[comment]: # ({e1f3ca18-15a4aff8})
#### alert

[ZBX-26023](https://support.zabbix.com/browse/ZBX-26023) `alert.get`: usuários dos tipos *Admin* e *User* agora podem recuperar dados de alerta do tipo "message" (0) sobre usuários em seu grupo de usuários.

[comment]: # ({/e1f3ca18-15a4aff8})

[comment]: # ({b0855b6c-45ab4889})
#### drule

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `drule.update`: Não é mais possível excluir uma verificação de regra de descoberta que é usada em uma condição de ação. Nesse caso, uma mensagem de erro é retornada em vez de desabilitar automaticamente a ação.

[comment]: # ({/b0855b6c-45ab4889})

[comment]: # ({f2286b81-cec6709c})
#### host

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `host.delete`: Não é mais possível excluir um host que é usado em uma condição ou operação de ação. Nesses casos, uma mensagem de erro é retornada em vez de desabilitar automaticamente a ação.

[comment]: # ({/f2286b81-cec6709c})

[comment]: # ({dc184a1e-96abd719})
#### hostgroup

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `hostgroup.delete`: Não é mais possível excluir um grupo de hosts que está sendo usado em uma condição ou operação de ação. Nesses casos, uma mensagem de erro é retornada em vez de desabilitar automaticamente a ação.

[comment]: # ({/dc184a1e-96abd719})

[comment]: # ({8bcda643-cf461967})
#### template

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `template.delete`: Não é mais possível excluir um template que está sendo usado em uma condição ou operação de ação. Nesses casos, uma mensagem de erro é retornada em vez de desabilitar automaticamente a ação.

[comment]: # ({/8bcda643-cf461967})

[comment]: # ({53d5e8e6-8c4c13cb})
#### trigger

[ZBX-23760](https://support.zabbix.com/browse/ZBX-23760) `trigger.delete`: Não é mais possível excluir um trigger que é usado em uma condição de ação. Nesse caso, uma mensagem de erro é retornada em vez de desabilitar automaticamente a ação.

[comment]: # ({/53d5e8e6-8c4c13cb})

[comment]: # ({38929f8e-9992de28})
## 7.0.9

[comment]: # ({/38929f8e-9992de28})

[comment]: # ({c523bd83-a9bd4561})
#### alert

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `alert.get`: O parâmetro `selectUsers` agora retorna dados com base nas restrições adicionadas ao método `user.get`.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `alert.get`: Usuários dos tipos *Admin* e *User* agora podem recuperar dados de alerta do tipo "message" (0) apenas sobre seu próprio usuário.

[comment]: # ({/c523bd83-a9bd4561})

[comment]: # ({84dfb90e-870e8693})
#### mediatype

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `mediatype.get`: O parâmetro `selectUsers` agora retorna dados com base nas restrições adicionadas ao método `user.get`.

[comment]: # ({/84dfb90e-870e8693})

[comment]: # ({2bf1dc49-b24983c6})
#### role

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `role.get`: O parâmetro `selectUsers` agora retorna dados com base nas restrições adicionadas ao método `user.get`.

[comment]: # ({/2bf1dc49-b24983c6})

[comment]: # ({7830cc95-bcddad7f})
#### user

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) Adicionada nova propriedade `provisioned` ao objeto User e ao objeto user Media.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) As propriedades `ts_provisioned`, `userdirectoryid` e `userdirectory_mediaid` agora são suportadas apenas para usuários do tipo *Super admin*.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `user.get`: Ao solicitar informações de mídia do usuário, permissões ou informações de função, usuários dos tipos *Admin* e *User* podem recuperar dados apenas sobre seu próprio usuário.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `user.get`: Usuários dos tipos *Admin* e *User* agora podem recuperar apenas as seguintes propriedades do [objeto User](/manual/api/reference/user/object) para seu próprio usuário: `userid`, `attempt_clock`, `attempt_failed`, `attempt_ip`, `autologin`, `autologout`, `lang`, `name`, `provisioned`, `refresh`, `roleid`, `rows_per_page`, `surname`, `theme`, `timezone`, `url`, `username`. Para usuários em seu grupo de usuários: `userid`, `name`, `surname`, `username`.

[comment]: # ({/7830cc95-bcddad7f})

[comment]: # ({e8dbde2c-43266671})
#### usergroup

[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) As propriedades `mfaid` e `userdirectoryid` agora são suportadas apenas para usuários do tipo *Super admin*.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `usergroup.get`: O parâmetro `mfaids` agora é suportado apenas para usuários do tipo *Super admin*.<br>
[ZBX-26258](https://support.zabbix.com/browse/ZBX-26258) `usergroup.get`: O parâmetro `selectUsers` agora retorna dados com base nas restrições adicionadas ao método `user.get`.

[comment]: # ({/e8dbde2c-43266671})

[comment]: # ({1dcfd8d3-016a4fce})
## 7.0.7

[comment]: # ({/1dcfd8d3-016a4fce})

[comment]: # ({2dda17f6-26fa1c5c})
#### API

[ZBX-25732](https://support.zabbix.com/browse/ZBX-25732) Adicionado suporte para o cabeçalho de requisição HTTP `Authorization` e para o método de requisição HTTP `OPTIONS` em requisições de origem cruzada ([CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)).

[comment]: # ({/2dda17f6-26fa1c5c})

[comment]: # ({04c523f5-c130beef})
## 7.0.6

[comment]: # ({/04c523f5-c130beef})

[comment]: # ({1bb8bec8-d2ab124b})
#### alert

[ZBXNEXT-9404](https://support.zabbix.com/browse/ZBXNEXT-9404) `alert.get`: usuários do tipo *Usuário* agora podem recuperar as seguintes propriedades do [objeto Media type](/manual/api/reference/mediatype/object) com o parâmetro `selectMediatypes`: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/1bb8bec8-d2ab124b})

[comment]: # ({832913c4-440fcd50})
#### mediatype

[ZBXNEXT-9404](https://support.zabbix.com/browse/ZBXNEXT-9404) `mediatype.get`: usuários do tipo *Usuário* agora podem recuperar as seguintes propriedades do [objeto Media type](/manual/api/reference/mediatype/object): `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/832913c4-440fcd50})

[comment]: # ({84acafd6-a8b05268})
#### user

[ZBXNEXT-9404](https://support.zabbix.com/browse/ZBXNEXT-9404) `user.get`: usuários do tipo *Usuário* agora podem recuperar as seguintes propriedades do [objeto Media type](/manual/api/reference/mediatype/object) com o parâmetro `selectMediatypes`: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/84acafd6-a8b05268})

[comment]: # ({3a5e28ba-d300cd1b})
## 7.0.4

[comment]: # ({/3a5e28ba-d300cd1b})

[comment]: # ({361cfef5-ae1c1898})
#### alert

[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `alert.get`: usuários do tipo *Admin* agora podem recuperar apenas as seguintes propriedades do [objeto Media type](/manual/api/reference/mediatype/object) com o parâmetro `selectMediatypes`: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/361cfef5-ae1c1898})

[comment]: # ({60ab8930-46c46a9b})
#### mediatype

[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `mediatype.get`: O parâmetro `selectMessageTemplates` agora é suportado apenas para usuários do tipo *Super admin*.<br>
[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `mediatype.get`: Usuários do tipo *Admin* agora podem recuperar apenas as seguintes propriedades do [objeto Media type](/manual/api/reference/mediatype/object): `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.<br>
[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `mediatype.get`: Ao solicitar informações relacionadas ao usuário dos tipos de mídia, usuários do tipo *Admin* agora podem recuperar apenas dados sobre seu próprio usuário.

[comment]: # ({/60ab8930-46c46a9b})

[comment]: # ({b8a4c29b-1f92132c})
#### user

[ZBX-25385](https://support.zabbix.com/browse/ZBX-25385) `user.get`: usuários do tipo *Admin* agora podem recuperar apenas as seguintes propriedades do [objeto Media type](/manual/api/reference/mediatype/object) com o parâmetro `selectMediatypes`: `mediatypeid`, `name`, `type`, `status`, `maxattempts`, `description`.

[comment]: # ({/b8a4c29b-1f92132c})

[comment]: # ({4fd078a1-ca9d7f42})
## 7.0.1

[comment]: # ({/4fd078a1-ca9d7f42})

[comment]: # ({ba9c6fbf-6d808141})
#### dashboard

[ZBXNEXT-9215](https://support.zabbix.com/browse/ZBXNEXT-9215) Adicionado novo campo de widget de dashboard `ds.0.itemids.0._reference` nos widgets [`svggraph`](/manual/api/reference/dashboard/widget_fields/graph#data-set) e [`piechart`](/manual/api/reference/dashboard/widget_fields/pie_chart#data-set).<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331) Adicionado novo campo de widget de dashboard `stroke` no widget [`piechart`](/manual/api/reference/dashboard/widget_fields/pie_chart).

[comment]: # ({/ba9c6fbf-6d808141})
