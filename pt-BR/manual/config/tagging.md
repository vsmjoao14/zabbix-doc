[comment]: # ({12728bfa-12728bfa})
# 6 Marcação

[comment]: # ({/12728bfa-12728bfa})

[comment]: # ({46ecb366-700f39aa})
#### Visão geral

As tags consistem em um nome de tag e um valor de tag.
Ao marcar entidades, você pode usar apenas o nome ou combiná-lo com um valor (por exemplo, `mysql`, `jira`, `target:mysql`, `service:jira`, etc.).

As tags podem ser definidas para várias entidades:

-   Templates
-   Hosts
-   Items
-   Cenários web
-   Triggers
-   Serviços
-   Items e triggers de template
-   Protótipos de host, item e trigger

::: noteclassic
Consulte as diretrizes oficiais do Zabbix para [recomendações gerais](https://www.zabbix.com/documentation/guidelines/en/thosts/configuration/templates#tag-name-and-value-format) sobre a definição de tags, juntamente com orientações específicas para
[templates](https://www.zabbix.com/documentation/guidelines/en/thosts/configuration/templates#tags), [items](https://www.zabbix.com/documentation/guidelines/en/thosts/configuration/template_items#tags),
[triggers](https://www.zabbix.com/documentation/guidelines/en/thosts/configuration/template_triggers#trigger-tags) e [regras de descoberta de baixo nível](https://www.zabbix.com/documentation/guidelines/en/thosts/configuration/discovery_rules#tags).
:::

As tags têm vários propósitos, principalmente marcar [eventos](/manual/config/events).
Quando as entidades são marcadas, qualquer novo evento relacionado a uma entidade marcada herdará suas tags. Por exemplo:

-   com templates marcados - qualquer problema de host (criado por triggers do template) herdará as tags do template;
-   com hosts marcados - qualquer problema de host herdará as tags do host;
-   com items/cenários web marcados - qualquer problema de item/cenário web herdará as tags do item/cenário web;
-   com triggers marcados - qualquer problema criado pelo trigger herdará as tags do trigger.

Um evento de problema herda todas as tags de toda a cadeia de entidades - templates, hosts, items/cenários web, triggers.
Combinações idênticas de `tag:valor` (após a resolução de macros) são mescladas em uma só, evitando assim duplicação.

Tags de evento personalizadas oferecem mais flexibilidade. Por exemplo:

-   [correlação de eventos](/manual/config/event_correlation) pode ser configurada com base em tags de eventos;
-   [condições de ação](/manual/config/notifications/action/conditions) podem ser configuradas com base em tags de eventos;
-   problemas de item podem ser agrupados com base em tags de eventos;
-   tags de problema podem ser usadas para mapear problemas para [serviços](/manual/it_services/service_tree#problem-tags).

As entidades podem ser marcadas com o mesmo nome de tag, mas com valores de tag diferentes (por exemplo, `component:memory` e `component:storage`).
Da mesma forma, uma entidade pode ter uma tag sem valor e a mesma tag com um valor (por exemplo, `database` e `database:postgresql`).
Essas tags não são consideradas duplicadas.

[comment]: # ({/46ecb366-700f39aa})

[comment]: # ({cc2dad9e-1a2fe757})
#### Casos de uso

Alguns casos de uso comuns para marcação são os seguintes:

1. Marcar eventos de trigger:
    -   Defina uma tag de trigger (por exemplo, `scope:performance`).
    -   Os problemas criados por este trigger terão a tag de trigger.

2. Marcar problemas herdados de template:
    -   Defina uma tag de template (por exemplo, `target:mysql`).
    -   Os problemas criados por triggers deste template terão a tag de template.

3. Marcar problemas de host:
    -   Defina uma tag de host (por exemplo, `service:jira`).
    -   Os problemas criados por triggers deste host terão a tag de host.

4. Filtrar itens relacionados:
    -   Defina uma tag de item (por exemplo, `component:cpu`).
    -   Em *Monitoramento* → [*Últimos dados*](/manual/web_interface/frontend_sections/monitoring/latest_data#using-filter), os itens podem ser filtrados pela tag `component:cpu`.

5. Usar informações extraídas do valor do item como valor da tag:
    -   Defina uma tag com uma macro como valor da tag (por exemplo, `tag-name:{{ITEM.VALUE<N>}.regsub()}` ).
    -   Em *Monitoramento* → [*Problemas*](/manual/web_interface/frontend_sections/monitoring/problems), os problemas terão o valor da tag resolvido para os dados extraídos do valor do item.

6. Identificar problemas em um arquivo de log e fechá-los separadamente:
    -   Defina uma tag de trigger para o trigger do [item de monitoramento de log](/manual/config/items/itemtypes/log_items) que irá extrair valores do valor do item usando uma macro (por exemplo, `service:{{ITEM.VALUE<N>}.regsub()}` ).
    -   Na [configuração do trigger](/manual/config/triggers/trigger#configuration), configure a [correlação de eventos](/manual/config/event_correlation):
        -   defina o *Modo de geração de evento PROBLEM* como "Múltiplos";
        -   defina *Evento OK fecha* como "Todos os problemas se os valores das tags corresponderem";
        -   defina a tag para correspondência.
    -   Os problemas criados pelo trigger do item de log terão a tag de trigger e serão fechados individualmente.

7. Filtrar notificações:
    -   Defina tags de trigger (por exemplo, `scope:security` para trigger1 e `scope:availability` para trigger2).
    -   Use o filtro de tags nas [condições de ação](/manual/config/notifications/action/conditions) para receber notificações apenas nos eventos que correspondam aos dados da tag.

8. Identificar problemas nas notificações:
    -   Defina tags de trigger.
    -   Use a macro [{EVENT.TAGS}](/manual/appendix/macros/supported_by_location#events) na notificação de problema.
    -   A notificação de problema conterá as tags de trigger, facilitando a identificação de qual aplicação/serviço a notificação pertence.

9. Simplificar tarefas de configuração usando tags de template:
    -   Defina uma tag de trigger de template.
    -   Os triggers criados a partir deste trigger de template terão sua tag.

10. Criar triggers com tags a partir de descoberta de baixo nível (LLD):
    -   Defina uma tag de protótipo de trigger com uma macro LLD no nome ou valor da tag (por exemplo, `scope:{#FSNAME}`).
    -   Os triggers criados a partir do protótipo de trigger terão sua tag.

11. Corresponder serviços usando tags de serviço:
    -   Defina [tags de serviço](/manual/it_services/service_tree#service-tags).
    -   Configure [ações de serviço](/manual/config/notifications/action) para serviços com tags correspondentes.
    -   Além disso, use tags de serviço para vincular um serviço a um [SLA](/manual/it_services/sla#configuration) para cálculos de SLA.

12. Vincular serviços a problemas usando tags de problema de serviço:
    -   Defina uma [tag de problema](/manual/it_services/service_tree#problem-tags) na [configuração do serviço](/manual/it_services/service_tree#service-configuration) (por exemplo, `target:mysql`).
    -   Os problemas com uma tag correspondente serão automaticamente correlacionados ao serviço, e o status do serviço mudará com base nas regras de cálculo de status do serviço configuradas.

13. Suprimir problemas quando um host estiver em modo de manutenção:
    -   Defina tags na [configuração do período de manutenção](/manual/maintenance#configuration).
    -   Os problemas com as tags definidas serão suprimidos.

14. Conceder acesso a grupos de usuários:
    -   Defina tags na [configuração do grupo de usuários](/manual/config/users_and_usergroups/usergroup#configuration).
    -   Os usuários do grupo de usuários poderão visualizar apenas problemas com as tags definidas.

[comment]: # ({/cc2dad9e-1a2fe757})

[comment]: # ({4d9e4976-4793fc2c})
#### Configuração

As tags podem ser definidas em uma guia dedicada, por exemplo, na [configuração do trigger](/manual/config/triggers/trigger#configuration):

![](../../../assets/pt/manual/config/tags_trigger.png){width="600"}

[comment]: # ({/4d9e4976-4793fc2c})

[comment]: # ({6506e720-aace9fc0})
#### Suporte a macros

[Macros internas](/manual/appendix/macros/supported_by_location) e [macros de usuário](/manual/config/macros/user_macros) em tags são resolvidas no momento do evento.
Até que o evento ocorra, essas macros serão exibidas não resolvidas no frontend do Zabbix.

[Macros de descoberta de baixo nível](/manual/config/macros/lld_macros) são resolvidas durante o processo de descoberta.

As seguintes macros podem ser usadas em nomes e valores de tags de trigger:

-   {ITEM.VALUE}, {ITEM.LASTVALUE}, {HOST.HOST}, {HOST.NAME}, {HOST.CONN}, {HOST.DNS}, {HOST.IP}, {HOST.PORT} e {HOST.ID} macros internas
-   {INVENTORY.\*} macros internas (para referenciar valores de inventário de host de um ou vários hosts em uma expressão de trigger)
-   Macros de usuário e macros de usuário com contexto (o contexto pode incluir macros de descoberta de baixo nível)
-   Macros de descoberta de baixo nível (apenas em tags de protótipo de trigger)

As seguintes macros podem ser usadas em nomes e valores de tags de template, host e item/cenário web:

-   {HOST.HOST}, {HOST.NAME}, {HOST.CONN}, {HOST.DNS}, {HOST.IP}, {HOST.PORT} e {HOST.ID} macros internas
-   {INVENTORY.\*} macros internas
-   Macros de usuário
-   Macros de descoberta de baixo nível (apenas em tags de host e protótipo de item)

As seguintes macros podem ser usadas em notificações baseadas em trigger:

-   {EVENT.TAGS} e {EVENT.RECOVERY.TAGS} macros internas (essas macros serão resolvidas para uma lista separada por vírgulas de tags de evento ou tags de evento de recuperação)
-   {EVENT.TAGSJSON} e {EVENT.RECOVERY.TAGSJSON} macros internas (essas macros serão resolvidas para um array JSON contendo [objetos](/manual/api/reference/event/object#event-tag) de tag de evento ou objetos de tag de evento de recuperação)

[comment]: # ({/6506e720-aace9fc0})

[comment]: # ({407adf6e-20ae36ff})
##### Extração de substring em tags de trigger

A extração de substring é suportada para preencher o nome da tag ou o valor da tag, usando uma [função de macro](/manual/config/macros/macro_functions).
A função aplica uma expressão regular ao valor obtido pela macro [suportada](#macro-support). Por exemplo:

    {{ITEM.VALUE}.regsub(padrão, saída)}
    {{ITEM.VALUE}.iregsub(padrão, saída)}

    {{#LLDMACRO}.regsub(padrão, saída)}
    {{#LLDMACRO}.iregsub(padrão, saída)}

Se o nome ou valor da tag exceder 255 caracteres após a resolução da macro, ele será truncado para 255 caracteres.

Veja também: Usando funções de macro em [macros de descoberta de baixo nível](/manual/config/macros/lld_macros#using_macro_functions) para marcação de eventos.

[comment]: # ({/407adf6e-20ae36ff})

[comment]: # ({4bdd15b8-048b2b9c})
#### Visualizando tags de eventos

As tags, se definidas, podem ser visualizadas com novos eventos em:

-   *Monitoramento* → [*Problemas*](/manual/web_interface/frontend_sections/monitoring/problems)
-   *Monitoramento* → *Problemas* → [*Detalhes do evento*](/manual/web_interface/frontend_sections/monitoring/problems#viewing-details)
-   *Dashboards* → [*Widget de Problemas*](/manual/web_interface/frontend_sections/dashboards/widgets/problems)

A ordem e o número de tags exibidas são determinados pelas opções de filtragem *Prioridade de exibição da tag* e *Exibir tags* em *Monitoramento* → *Problemas* ou no widget de dashboard *Problemas*.
Observe que no máximo três tags podem ser exibidas; se houver mais tags, ao passar o mouse sobre os três pontos, todas as tags serão exibidas em uma janela pop-up.

![](../../../assets/en/manual/config/triggers/event_tags_view.png){width="600"}

[comment]: # ({/4bdd15b8-048b2b9c})
