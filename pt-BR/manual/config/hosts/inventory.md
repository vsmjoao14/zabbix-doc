[comment]: # ({7ed38ae8-061a30b2})
# 3 Inventário

[comment]: # ({/7ed38ae8-061a30b2})

[comment]: # ({4b8ec855-4b8ec855})
#### Visão geral

Você pode manter o inventário de dispositivos de rede no Zabbix.

Existe um menu especial *Inventário* no frontend do Zabbix. No entanto, você não verá nenhum dado lá inicialmente e não é lá que você insere os dados. A construção dos dados de inventário é feita manualmente ao configurar um host ou automaticamente usando algumas opções de preenchimento automático.

[comment]: # ({/4b8ec855-4b8ec855})

[comment]: # ({69c69326-69c69326})
#### Construindo inventário

[comment]: # ({/69c69326-69c69326})

[comment]: # ({a0720afc-9a68f9a7})
##### Modo manual

Ao [configurar um host](host), na aba *Inventário* você pode inserir [detalhes](/manual/api/reference/host/object#host-inventory) como tipo de dispositivo, número de série, localização, responsável, URLs, etc. - dados que irão preencher as informações de inventário.

Se uma URL for incluída nas informações de inventário do host e começar com 'http' ou 'https', ela resultará em um link clicável na seção *Inventário*.

[comment]: # ({/a0720afc-9a68f9a7})

[comment]: # ({ac0f6fb7-a9359c4e})
##### Modo automático

O inventário do host também pode ser preenchido automaticamente. Para que isso funcione,
ao configurar um host, o modo de inventário na aba *Inventário*
deve ser definido como *Automático*.

Em seguida, você pode [configurar itens do host](/manual/config/items/item) para
preencher qualquer campo do inventário do host com seu valor, indicando o
campo de destino com o respectivo atributo (chamado *O item preencherá o campo do inventário do host*) na configuração do item.

Itens que são especialmente úteis para a coleta automatizada de dados de inventário:

-   system.hw.chassis\[full|type|vendor|model|serial\] - o padrão é
    \[full\], permissões de root necessárias
-   system.hw.cpu\[all|cpunum,full|maxfreq|vendor|model|curfreq\] -
    o padrão é \[all,full\]
-   system.hw.devices\[pci|usb\] - o padrão é \[pci\]
-   system.hw.macaddr\[interface,short|full\] - o padrão é \[all,full\],
    interface é regexp
-   system.sw.arch
-   system.sw.os\[name|short|full\] - o padrão é \[name\]
-   system.sw.packages\[regexp,manager,short|full\] - o padrão é
    \[all,all,full\]

[comment]: # ({/ac0f6fb7-a9359c4e})

[comment]: # ({84351dfb-84351dfb})
##### Seleção do modo de inventário

O modo de inventário pode ser selecionado no formulário de configuração do host.

O modo de inventário padrão para novos hosts é selecionado com base na configuração
*Modo de inventário de host padrão* em *Administração* → *Geral* →
*[Outros](/manual/web_interface/frontend_sections/administration/general#other_parameters)*.

Para hosts adicionados por descoberta de rede ou ações de autorregistro, é
possível definir uma operação *Definir modo de inventário do host* selecionando
o modo manual ou automático. Esta operação substitui a configuração *Modo de inventário de host padrão*.

[comment]: # ({/84351dfb-84351dfb})

[comment]: # ({309784f4-8291099a})
#### Visão geral do inventário

Os detalhes de todos os dados de inventário existentes estão disponíveis no menu *Inventário*.

Em *Inventário → Visão geral* você pode obter uma contagem de hosts por vários campos do inventário.

Em *Inventário → Hosts* você pode ver todos os hosts que possuem informações de inventário. Clicar no nome do host revelará os detalhes do inventário em um formulário.

![](../../../../assets/en/manual/web_interface/inventory_host.png){width="600"}

A aba **Visão geral** mostra:

|Parâmetro|Descrição|
|--|--------|
|*Nome do host*|Nome do host.<br>Clicar no nome abre um menu com os scripts definidos para o host.<br>O nome do host é exibido com um ícone laranja, se o host estiver em manutenção.|
|*Nome visível*|Nome visível do host (se definido).|
|*Host (Agent, SNMP, JMX, IPMI)<br>interfaces*|Este bloco fornece detalhes das interfaces configuradas para o host.|
|*SO*|Campo de inventário do sistema operacional do host (se definido).|
|*Hardware*|Campo de inventário de hardware do host (se definido).|
|*Software*|Campo de inventário de software do host (se definido).|
|*Descrição*|Descrição do host.|
|*Monitoramento*|Links para seções de monitoramento com dados para este host: *Web*, *Últimos dados*, *Problemas*, *Gráficos*, *Dashboards*.|
|*Configuração*|Links para seções de configuração para este host: *Host*, *Itens*, *Triggers*, *Gráficos*, *Descoberta*, *Web*.<br>A quantidade de entidades configuradas é listada após cada link.|

A aba **Detalhes** mostra todos os campos de inventário que estão preenchidos (não estão vazios).

[comment]: # ({/309784f4-8291099a})

[comment]: # ({b0258eba-6a9ca6a1})
#### Macros de inventário

Existem macros de inventário de host {INVENTORY.\*} disponíveis para uso em
notificações, por exemplo:

"O servidor em {INVENTORY.LOCATION1} tem um problema, a pessoa responsável é
{INVENTORY.CONTACT1}, número de telefone {INVENTORY.POC.PRIMARY.PHONE.A1}."

Para mais detalhes, consulte a página [Macros suportadas](/manual/appendix/macros/supported_by_location).

[comment]: # ({/b0258eba-6a9ca6a1})
