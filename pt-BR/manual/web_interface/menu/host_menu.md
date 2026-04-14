[comment]: # ({64b1906d-5bf78e6f})
# 2 Menu de contexto de host

[comment]: # ({/64b1906d-5bf78e6f})

[comment]: # ({af319ab4-5b802363})
#### Visão geral

O menu do host contém atalhos para ações ou seções do frontend que são frequentemente necessárias para um host.

O menu do host pode ser aberto clicando no nome do host.

![](../../../../assets/en/manual/web_interface/host_context_menu.png)

[comment]: # ({/af319ab4-5b802363})

[comment]: # ({151c299c-60febe87})
#### Conteúdo

O menu de contexto do host possui quatro seções: *Visualizar*, *Configuração*, *Links* e *Scripts*.
Para as entidades que não estão configuradas, os links são desabilitados e exibidos na cor cinza.
As seções *Scripts* e *Links* são exibidas se suas entidades estiverem configuradas.

A seção *Visualizar* contém links para:

-  **Dashboards** - abre widgets e gráficos.
-  **Problemas** - abre a seção *Problemas* com a lista de problemas não resolvidos do trigger subjacente.
-  **Últimos dados** - abre a seção *Últimos dados* com a lista de todos os últimos dados do host atual.
-  **Gráficos** - abre gráficos simples do host atual.
-  **Web** - abre o link para os cenários web configurados.
-  **Inventário** - abre o link para o inventário do host atual.

A seção *Configuração* contém links para:

-  **Host** - formulário de configuração do host atual.
-  **Itens** - a lista de items do host atual.
-  **Triggers** - a lista de triggers do host atual.
-  **Gráficos** - gráficos simples do host atual.
-  **Descoberta** - a lista de regras de descoberta de baixo nível do host atual.
-  **Web** - a lista de cenários web do host atual.

::: notetip
Observe que a seção de configuração está disponível apenas para usuários Admin e Super admin.
:::

A seção *Links* contém links para:

-  acessar uma [URL do trigger](/manual/config/triggers/trigger#configuration) configurada.
-  acessar links personalizados configurados em [Scripts globais](/manual/web_interface/frontend_sections/alerts/scripts)
  (com escopo *Ação manual do host* e tipo 'URL').

A seção *Scripts* permite executar [scripts globais](/manual/web_interface/frontend_sections/alerts/scripts)
configurados para o host atual. Esses scripts precisam ter seu escopo definido como *Ação manual do host* para estarem disponíveis
no menu do host.

[comment]: # ({/151c299c-60febe87})

[comment]: # ({2903e7e8-3ad956d9})
#### Locais suportados

O menu de host é acessível clicando no nome do host em várias seções do frontend, por exemplo:

- Dashboards [widgets](/manual/web_interface/frontend_sections/dashboards/widgets), como Visão geral dos dados, Visão geral dos triggers, Problemas, etc.
- Monitoramento → [Problemas](/manual/web_interface/frontend_sections/monitoring/problems)
- Monitoramento → [Problemas](/manual/web_interface/frontend_sections/monitoring/problems) → Detalhes do evento
- Monitoramento → [Hosts](/manual/web_interface/frontend_sections/monitoring/hosts)
- Monitoramento → Hosts → [Web Monitoring](/manual/web_interface/frontend_sections/monitoring/hosts/web)
- Monitoramento → [Últimos dados](/manual/web_interface/frontend_sections/monitoring/latest_data)
- Monitoramento → [Mapas](/manual/web_interface/frontend_sections/monitoring/maps)
- Inventário → [Hosts](/manual/web_interface/frontend_sections/inventory/hosts)
- Relatórios → [Top 100 triggers](/manual/web_interface/frontend_sections/reports/triggers_top)

[comment]: # ({/2903e7e8-3ad956d9})
