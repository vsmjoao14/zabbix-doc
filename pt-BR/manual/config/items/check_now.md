[comment]: # ({615b98ab-17ac0201})
# 11 Executar agora

[comment]: # ({/615b98ab-17ac0201})

[comment]: # ({6ac5daaf-e417ef3e})
#### Visão geral

A opção *Executar agora* permite executar verificações passivas imediatamente.

A coleta de valores de item no Zabbix segue os intervalos de atualização configurados.
Alguns itens (por exemplo, regras de descoberta de baixo nível) têm intervalos longos e pode ser necessário buscar um novo valor imediatamente — por exemplo, para detectar alterações em recursos descobertos.

A opção *Executar agora* é suportada para os seguintes tipos de item:

-   Zabbix agent (passivo)
-   Verificação simples
-   SNMP agent (v1/v2/v3)
-   Zabbix interno
-   Verificação externa
-   Monitor de banco de dados
-   HTTP agent
-   IPMI agent
-   SSH agent
-   TELNET agent
-   JMX agent
-   Calculado
-   Item dependente
-   Script
-   Navegador

Se o item for do tipo "Item dependente", seu item mestre também deve ser de um dos tipos acima.

[comment]: # ({/6ac5daaf-e417ef3e})

[comment]: # ({94eeda4e-d51c596d})
#### Configuração

Você pode executar verificações passivas a partir de:

-   *Monitoramento* > [*Últimos dados*](/manual/web_interface/frontend_sections/monitoring/latest_data)
-   *Coleta de dados* > *Hosts* > [*Itens*](/manual/web_interface/frontend_sections/data_collection/hosts/items) ou [*Descoberta*](/manual/web_interface/frontend_sections/data_collection/hosts/discovery)
-   O [menu de item](/manual/web_interface/menu/item_menu)
-   Ao editar items ou regras de descoberta de baixo nível (em seus formulários de configuração)

::: noteimportant
A verificação deve existir no cache de configuração para ser executada; veja também [CacheUpdateFrequency](/manual/appendix/config/zabbix_server#cacheupdatefrequency).
O cache **não é atualizado** antes da execução da verificação, portanto, alterações recentes na configuração do item ou da regra de descoberta de baixo nível não serão consideradas.
Para testar items ou regras LLD que estão sendo criadas ou recém-criadas, você pode usar a opção [Testar](/manual/config/items/item#testing).
:::

Por exemplo, para executar uma verificação passiva em *Monitoramento* > [*Últimos dados*](/manual/web_interface/frontend_sections/monitoring/latest_data):

1. Selecione os items; você pode executar a verificação para vários items de uma vez.
2. Clique em *Executar agora*.

![](../../../../assets/en/manual/config/items/execute_now_latest_data.png)

::: noteclassic
Em *Últimos dados*, os usuários podem *Executar agora* items em hosts para os quais possuem permissão de *leitura-escrita* [permissão](/manual/config/users_and_usergroups/usergroup#configuration), ou permissão de *leitura* e a ação *Permitir "Executar agora" em hosts somente leitura* [ação](/manual/web_interface/frontend_sections/users/user_roles#default-permissions) habilitada para sua função.
:::

[comment]: # ({/94eeda4e-d51c596d})
