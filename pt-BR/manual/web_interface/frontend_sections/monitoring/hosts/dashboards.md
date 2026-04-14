[comment]: # ({e4af05b0-3120273f})
# 2 Dashboards de host

[comment]: # ({/e4af05b0-3120273f})

[comment]: # ({936eb854-6ace3ad8})
#### Visão geral

Os dashboards de host são semelhantes aos [dashboards globais](/manual/web_interface/frontend_sections/dashboards);
no entanto, os dashboards de host não possuem um [proprietário](/manual/web_interface/frontend_sections/dashboards#creating-a-dashboard) e exibem dados apenas para o host selecionado.

![](../../../../../../assets/en/manual/config/visualization/host_dashboards.png){width="600"}

Ao visualizar dashboards de host, você pode alternar entre os dashboards configurados clicando em:

- nas abas do dashboard;
- nos botões de seta ![](../../../../../../assets/en/manual/config/visualization/arrow_left.png) ![](../../../../../../assets/en/manual/config/visualization/arrow_right.png) abaixo do cabeçalho;
- no botão de seta ![](../../../../../../assets/en/manual/config/visualization/arrow_down.png) abaixo do cabeçalho, que exibirá a lista completa de dashboards de host disponíveis.

Para alternar para a seção *Monitoramento → Hosts*, clique no link de navegação *Todos os hosts* sob o cabeçalho no canto superior esquerdo.

[comment]: # ({/936eb854-6ace3ad8})

[comment]: # ({9b18cda1-80602f76})
#### Configuração

Os dashboards de host são configurados no nível de [template](/manual/config/templates/template#adding-dashboards).
Uma vez que um template é vinculado a um host, os dashboards de host são gerados para esse host.
Observe que os dashboards de host *não podem* ser configurados na seção [*Dashboards*](/manual/web_interface/frontend_sections/dashboards), que é reservada para dashboards globais.

Os widgets dos dashboards de host também só podem ser configurados no nível de [template](/manual/config/templates/template#adding-dashboards), exceto para alteração do [intervalo de atualização](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters).
Além disso, os widgets dos dashboards de host só podem ser copiados para outros dashboards de host dentro do mesmo template.
Observe que widgets de dashboards globais *não podem* ser copiados para dashboards de host.

::: noteclassic
Os dashboards de host eram telas de host antes do Zabbix 5.2.
Ao importar um template antigo que contenha telas, a importação da tela será ignorada.
:::

[comment]: # ({/9b18cda1-80602f76})

[comment]: # ({2c070e45-42cd2a89})
#### Acesso

Os dashboards de host podem ser acessados:

- após pesquisar por um nome de host na [pesquisa global](/manual/web_interface/global_search) (clique no link *Dashboards* fornecido nos resultados da pesquisa);
- após clicar em um nome de host em *Inventário → [Hosts](/manual/web_interface/frontend_sections/inventory/hosts)* (clique no link *Dashboards* fornecido na visão geral do host);
- no [menu do host](/manual/web_interface/menu/host_menu) clicando em *Dashboards*.

![](../../../../../../assets/en/manual/config/visualization/host_menu_dashboards.png)

Observe que os dashboards de host *não podem* ser acessados diretamente na seção *[Dashboards](/manual/web_interface/frontend_sections/dashboards)*, que é reservada para dashboards globais.

[comment]: # ({/2c070e45-42cd2a89})
