[comment]: # ({e0d353ca-ce30c55d})
# 4 Protótipos de host

[comment]: # ({/e0d353ca-ce30c55d})

[comment]: # ({10ba8cd7-f9e8f670})
Protótipos de host são modelos para criar hosts por meio de regras de [descoberta de baixo nível](/manual/discovery/low_level_discovery).
Antes de serem descobertos como hosts, esses protótipos não podem ter items e triggers, exceto aqueles vinculados a partir de templates.

[comment]: # ({/10ba8cd7-f9e8f670})

[comment]: # ({a330e28e-b2664a94})
#### Configuração

Protótipos de host são configurados em [regras de descoberta de baixo nível](/manual/discovery/low_level_discovery#discovery_rule).

Para criar um protótipo de host:

1\. Vá para [*Coleta de dados* → *Hosts*](/manual/web_interface/frontend_sections/data_collection/hosts).

2\. Clique em *Descoberta* para o host desejado para navegar até a lista de regras de descoberta de baixo nível configuradas para esse host.

3\. Clique em *Protótipos de host* para a regra de descoberta desejada.

4\. Clique no botão *Criar protótipo de host* no canto superior direito.

![](../../../../assets/en/manual/discovery/low_level_discovery/host_prototype.png){width=600}

Protótipos de host possuem os mesmos parâmetros que [hosts](/manual/config/hosts/host) regulares; no entanto, os seguintes parâmetros suportam configurações diferentes ou adicionais:

|Parâmetro|Descrição|
|--|--------|
|*Nome do host*|Este parâmetro deve conter pelo menos uma [macro de descoberta de baixo nível](/manual/config/macros/lld_macros) para garantir nomes de host exclusivos para os hosts criados.|
|*Nome visível*|[Macros de descoberta de baixo nível](/manual/config/macros/lld_macros) são suportadas.|
|*Protótipos de grupo*|Permite especificar protótipos de grupo de host usando [macros de descoberta de baixo nível](/manual/config/macros/lld_macros).<br>Com base nos protótipos de grupo especificados, [grupos de host](/manual/web_interface/frontend_sections/data_collection/hostgroups) serão descobertos, criados e vinculados aos hosts criados; grupos descobertos que já tenham sido criados por outras regras de descoberta de baixo nível também serão vinculados aos hosts criados. No entanto, grupos de host descobertos que correspondam a grupos de host criados [manualmente](/manual/config/hosts/host_groups) não serão vinculados aos hosts criados.|
|*Interfaces*|Defina se os hosts descobertos herdam o IP do host ao qual a regra de descoberta pertence (padrão) ou obtêm [interfaces personalizadas](#host-interfaces).<br>[Macros de descoberta de baixo nível](/manual/config/macros/lld_macros) e [macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*Criar habilitado*|Defina o status dos hosts descobertos; se desmarcado, os hosts serão criados como desabilitados.|
|*Descobrir*|Defina se os hosts serão criados a partir do protótipo de host; se desmarcado, os hosts não serão criados a partir do protótipo de host (a menos que esta configuração seja [substituída](/manual/discovery/low_level_discovery#override) na regra de descoberta de baixo nível).|

::: noteclassic
[Macros de descoberta de baixo nível](/manual/config/macros/lld_macros) também são suportadas para valores de tags e valores de macros de usuário de protótipo de host.<br>
*Mapas de valor* não são suportados para protótipos de host.
:::

Para um exemplo de como configurar um protótipo de host, consulte [*Monitoramento de máquina virtual*](/manual/vm_monitoring#configuration-examples).

[comment]: # ({/a330e28e-b2664a94})

[comment]: # ({3c73b104-9b6a7dc5})
##### Interfaces do host

Para adicionar interfaces personalizadas, altere o seletor *Interfaces* de "Herdar" para "Personalizado".
Clique em ![add\_link.png](../../../../assets/en/manual/config/add_link.png) e selecione o tipo de interface - Zabbix agent, SNMP, JMX, IPMI.

::: noteclassic
Se *Personalizado* for selecionado, mas nenhuma interface tiver sido definida, os hosts serão criados sem interfaces.<br>
Se *Herdar* for selecionado e o protótipo de host pertencer a um template, todos os hosts descobertos herdarão a interface do host ao qual o template está vinculado.
:::

Se várias interfaces personalizadas forem especificadas, a interface primária pode ser definida na coluna *Padrão*.

Para um exemplo de como configurar uma interface de host personalizada, consulte [*Exemplo de configuração de monitoramento VMware*](/manual/vm_monitoring/example#advanced-host-interface-configuration).

::: notewarning
Um host só será criado se uma interface de host contiver dados corretos.
:::

[comment]: # ({/3c73b104-9b6a7dc5})

[comment]: # ({b38fbda1-cbeb5931})
##### Hosts descobertos

Na lista de hosts, os hosts descobertos são prefixados com o nome da regra de descoberta que os criou.

Os hosts descobertos herdam a maioria dos parâmetros dos protótipos de host como *somente leitura*.
Apenas os seguintes parâmetros de host descobertos podem ser configurados:

-   *Templates* - vincular novos templates ou desvincular aqueles adicionados manualmente. Os templates herdados de um protótipo de host não podem ser desvinculados.
-   *Descrição* - adicionar ou editar a descrição do host.
-   *Status* - habilitar ou desabilitar o host.
-   *Tags* - adicionar novas tags ou remover aquelas adicionadas manualmente. As tags herdadas de um protótipo de host não podem ser removidas. Observe que as tags não podem ser duplicadas (tags com o mesmo nome e valor). Se uma nova tag for adicionada ao protótipo de host e corresponder a uma tag adicionada manualmente em um host descoberto, a tag adicionada manualmente será substituída pela tag herdada durante a descoberta.
-   *Macros* - adicionar novas macros de host ou remover aquelas adicionadas manualmente, bem como as herdadas de um protótipo de host; alterar valores e [tipos](/manual/config/macros/user_macros#configuration) de macros.

::: noteclassic
Os hosts descobertos também herdam [macros de usuário](/manual/config/macros/user_macros) do host onde a regra de descoberta está configurada.
Essas macros herdadas podem ser removidas, e seus valores e tipos podem ser alterados.
:::

Os hosts descobertos podem ser excluídos manualmente. Observe, no entanto, que eles serão descobertos novamente se a descoberta estiver habilitada para eles.

Hosts que não são mais descobertos podem ser:

-   desabilitados automaticamente (com base no valor *Desabilitar recursos perdidos* da regra de descoberta)
-   excluídos automaticamente (com base no valor *Excluir recursos perdidos* da regra de descoberta).

::: noteclassic
O Zabbix não suporta protótipos de host aninhados, ou seja, protótipos de host em hosts descobertos por regras de descoberta de baixo nível.
:::

[comment]: # ({/b38fbda1-cbeb5931})
