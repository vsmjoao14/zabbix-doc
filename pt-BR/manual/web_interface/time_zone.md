[comment]: # ({7eb2710c-7eb2710c})
# 11 Fuso horário

[comment]: # ({/7eb2710c-7eb2710c})

[comment]: # ({b73e8f1e-e102f05a})
#### Visão geral

O fuso horário do frontend pode ser definido globalmente no frontend e ajustado para usuários individuais.

![](../../../assets/en/manual/web_interface/time_zone_global.png)

Se *System* for selecionado, o fuso horário do servidor web será usado para o frontend (incluindo o valor de 'date.timezone' do php.ini, se definido), enquanto o Zabbix server usará o fuso horário da máquina em que está sendo executado.

::: noteclassic
O Zabbix server só usará o fuso horário global/usuário especificado ao expandir macros em notificações (por exemplo, {EVENT.TIME} pode expandir para um fuso horário diferente por usuário) e para o limite de tempo quando as notificações são enviadas (veja a configuração "Quando ativo" na [configuração de mídia](/manual/config/notifications/media#user_media) do usuário).
:::

A escolha do fuso horário não afeta o formato de data/hora do frontend. Em vez disso, você pode ajustar o idioma da interface (durante a instalação ou em [configurações do usuário](/manual/web_interface/user_profile#user-profile)) - selecionar *English (en_US)* também habilitará o formato de data/hora dos EUA no frontend.

[comment]: # ({/b73e8f1e-e102f05a})

[comment]: # ({146108ba-297606c9})
#### Configuração

O fuso horário global:

-   pode ser definido manualmente ao [instalar](/manual/installation/frontend)
    o frontend
-   pode ser modificado em *Administração* → *Geral* →
    *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*

Fuso horário no nível do usuário:

-   pode ser definido ao
    [configurar/atualizar](/manual/config/users_and_usergroups/user#general_attributes)
    um usuário
-   pode ser definido por cada usuário em seu [perfil de
    usuário](/manual/web_interface/user_profile#user-profile)

**Veja também:** Alinhando fusos horários ao usar [intervalos de agendamento](/manual/config/items/item/custom_intervals#aligning-time-zones-for-proxies-and-agent).

[comment]: # ({/146108ba-297606c9})
