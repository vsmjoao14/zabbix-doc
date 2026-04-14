[comment]: # ({fe1b9b49-06931244})
# 5 Novidades do Zabbix 7.0.0

Veja as [alterações incompatíveis](/manual/installation/upgrade_notes_700#breaking_changes) para esta versão.

[comment]: # ({/fe1b9b49-06931244})

[comment]: # ({1369ca37-e6d7d286})
#### Licença AGPL-3.0

O software Zabbix agora é escrito e distribuído sob a licença AGPL-3.0 (anteriormente licença GPL v2.0).

[comment]: # ({/1369ca37-e6d7d286})

[comment]: # ({b5a47df9-841b1f6a})
#### Verificação de atualização de software

Uma verificação de atualização de software agora é adicionada por padrão a instalações novas e existentes - o frontend do Zabbix se comunicará com o endpoint público do Zabbix para verificar atualizações.

As notícias sobre atualizações de software Zabbix disponíveis são exibidas em *Relatórios* -> *[Informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix)* e (opcionalmente) no [widget](/manual/web_interface/frontend_sections/dashboards/widgets/system) *Informações do sistema* do dashboard.

![](../../../assets/en/manual/introduction/software_updates_available.png)

Você pode desabilitar a verificação de atualização de software definindo AllowSoftwareUpdateCheck=0 na [configuração](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) do server.

[comment]: # ({/b5a47df9-841b1f6a})

[comment]: # ({5bf0a6c4-97d0a305})
#### Pollers assíncronos

Novos processos de poller foram adicionados, capazes de executar várias verificações ao mesmo tempo:

-   `agent poller`
-   `http agent poller`
-   `snmp poller` (para itens `walk[OID]` e `get[OID]`)

Esses pollers são assíncronos - eles são capazes de iniciar novas verificações sem a necessidade de esperar por uma resposta, com concorrência configurável de até 1000 verificações simultâneas.

Os pollers assíncronos foram desenvolvidos porque, em comparação, os processos de poller síncronos podem executar apenas uma verificação ao mesmo tempo e a maior parte do tempo é gasta esperando pela resposta.
Assim, a eficiência pode ser aumentada iniciando novas verificações paralelas enquanto se aguarda a resposta da rede, e os novos pollers fazem isso.

Você pode iniciar pollers assíncronos de agent modificando o valor de [StartAgentPollers](/manual/appendix/config/zabbix_server#startagentpollers) - um novo parâmetro do server/proxy.
Os pollers de HTTP agent podem ser iniciados modificando [StartHTTPAgentPollers](/manual/appendix/config/zabbix_server#starthttpagentpollers) respectivamente.
Os pollers de SNMP podem ser iniciados modificando [StartSNMPPollers](/manual/appendix/config/zabbix_server#startsnmppollers) respectivamente.

A concorrência máxima para pollers assíncronos (agent, HTTP agent e SNMP) é definida por [MaxConcurrentChecksPerPoller](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller).

Observe que após a atualização todas as verificações de agent, HTTP agent e SNMP `walk[OID]` serão movidas para pollers assíncronos.

Como parte do desenvolvimento, o recurso de conexões persistentes do cURL foi adicionado às verificações de HTTP agent.

[comment]: # ({/5bf0a6c4-97d0a305})

[comment]: # ({10e0e7e7-4b158be3})
#### Monitoramento de navegador

Um novo tipo de item - [Item de navegador](/manual/config/items/itemtypes/browser) - foi adicionado ao Zabbix, permitindo o monitoramento de sites e aplicações web complexas usando um navegador.
Os itens de navegador permitem a execução de código JavaScript definido pelo usuário para simular ações relacionadas ao navegador, como clicar, inserir texto, navegar por páginas da web, etc.

Este item coleta dados via HTTP/HTTPS e implementa parcialmente o padrão W3C WebDriver com Selenium Server ou um WebDriver simples (por exemplo, ChromeDriver) como endpoint de teste.

Observe que o suporte a itens de navegador é atualmente experimental.

Além disso, este recurso adiciona o template *Website by Browser* e novos elementos para exportação/importação de configuração, arquivos de configuração do Zabbix server/proxy, timeouts e a ferramenta de linha de comando `zabbix_js`.
Para mais informações, consulte [Notas de atualização para 7.0.0](/manual/installation/upgrade_notes_700#browser-items).

[comment]: # ({/10e0e7e7-4b158be3})

[comment]: # ({ca2ee204-b2e36c4c})
#### Balanceamento de carga e alta disponibilidade do proxy

O balanceamento de carga do proxy é implementado pela introdução de grupos de proxy no Zabbix. Os grupos de proxy fornecem distribuição automática de hosts entre proxies, reequilíbrio de carga do proxy e alta disponibilidade - quando um proxy fica offline, seus hosts são imediatamente distribuídos entre outros proxies no grupo.

Para mais informações, consulte [balanceamento de carga e alta disponibilidade do proxy](/manual/distributed_monitoring/proxies/ha).

[comment]: # ({/ca2ee204-b2e36c4c})

[comment]: # ({471e453a-9b936dd4})
#### Buffer de memória do proxy

Um buffer de memória foi desenvolvido para o Zabbix proxy. O buffer de memória permite armazenar novos dados (valores de item, descoberta de rede, autorregistro de host)
no buffer e enviá-los para o Zabbix server sem acessar o banco de dados.

Em instalações anteriores ao Zabbix 7.0, os dados coletados eram armazenados no banco de dados antes de serem enviados para o Zabbix server. Para essas instalações,
esse continua sendo o comportamento padrão após a atualização.

Para desempenho otimizado, recomenda-se configurar o uso do buffer de memória no proxy. Isso é possível modificando o
valor de [ProxyBufferMode](/manual/appendix/config/zabbix_proxy#proxybuffermode) de "disk" (padrão fixo para instalações existentes)
para "hybrid" (recomendado) ou "memory". Também é necessário definir o tamanho do buffer de memória (parâmetro [ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize)).

No modo híbrido, o buffer é protegido contra perda de dados, liberando dados não enviados para o banco de dados se o proxy for interrompido,
o buffer estiver cheio ou os dados forem muito antigos. Quando todos os valores forem liberados para o banco de dados, o proxy volta a usar o buffer de memória.

No modo de memória, o buffer de memória será usado, no entanto, não há proteção contra perda de dados. Se o proxy for interrompido ou
a memória ficar sobrecarregada, os dados não enviados serão descartados.

O modo híbrido (ProxyBufferMode=hybrid) é aplicado a todas as novas instalações desde o Zabbix 7.0.

Parâmetros adicionais, como [ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize) e [ProxyMemoryBufferAge](/manual/appendix/config/zabbix_proxy#proxymemorybufferage)
definem o tamanho do buffer de memória e a idade máxima dos dados no buffer, respectivamente.

Novos itens internos [foram adicionados](#internal_items) para monitorar o buffer de memória do proxy.

[comment]: # ({/471e453a-9b936dd4})

[comment]: # ({c0926048-27638cdc})
#### Provisionamento de usuário JIT

Anteriormente, os usuários provisionados estavam limitados apenas às mídias criadas durante o provisionamento, sem a flexibilidade de editar propriedades como horários de trabalho ou severidades.

Agora, mais flexibilidade está disponível para usuários provisionados no Zabbix:

-    as [mídias de usuário](/manual/web_interface/user_profile#user-profile) provisionadas podem ser desabilitadas/habilitadas;
-    os [campos de mídia](/manual/config/notifications/media#user-media) do usuário provisionado, como *Quando ativo*, *Usar se severidade* e *Habilitado*, podem ser editados manualmente;
-    mídias de usuário adicionais podem ser adicionadas (por exemplo, endereços de e-mail adicionais) para usuários provisionados manualmente;
-    mídias de usuário adicionadas manualmente podem ser excluídas (as mídias de usuário provisionadas não podem).

Além disso, ao configurar o mapeamento de mídia de usuário para provisionamento, campos como *Quando ativo*, *Usar se severidade* e *Habilitado* agora estão disponíveis. Observe que as alterações no formulário de mapeamento de tipo de mídia de usuário terão efeito apenas para novas mídias criadas durante o provisionamento.

[comment]: # ({/c0926048-27638cdc})

[comment]: # ({dbef167c-a57b5855})
#### Timeouts configuráveis por item

A configuração de timeout por item agora está disponível para mais tipos de item (veja os [tipos de item suportados](/manual/web_interface/frontend_sections/administration/general#timeouts)).
Além de definir os valores de timeout no nível do item, é possível definir timeouts [globais](/manual/web_interface/frontend_sections/administration/general#timeouts) e de [proxy](/manual/distributed_monitoring/proxies#adding-proxies) para vários tipos de item.

Os timeouts configurados no nível do item têm a maior prioridade.
Por padrão, os timeouts globais são aplicados a todos os itens; no entanto, se os timeouts de proxy forem definidos, eles substituirão os globais.

[comment]: # ({/dbef167c-a57b5855})

[comment]: # ({1e9b6509-94d096cc})
#### Oracle DB obsoleto

O suporte ao Oracle como banco de dados backend foi descontinuado 
e espera-se que seja completamente removido em versões futuras.

[comment]: # ({/1e9b6509-94d096cc})

[comment]: # ({7bee2255-9440e6b7})
#### Protocolo JSON para verificações passivas do agent

Um protocolo baseado em JSON para [verificações passivas do agent](/manual/appendix/items/activepassive#passive-checks) foi implementado.

Para compatibilidade com agents mais antigos, foi adicionado um failover para o antigo protocolo em texto simples. Se o agent retornar "ZBX_NOTSUPPORTED", o Zabbix irá armazenar em cache a interface como protocolo antigo e tentará novamente a verificação enviando apenas a chave do item em texto simples.

O [Zabbix get](/manual/concepts/get) agora pode ser executado com uma nova opção `-P --protocol <valor>`, onde "valor" pode ser:

-   auto - conecta usando o protocolo JSON, faz fallback e tenta novamente com o protocolo em texto simples (padrão);
-   json - conecta usando a chave do protocolo JSON;
-   plaintext - conecta usando o protocolo em texto simples, onde apenas a chave do item é enviada.

Se uma chave de item não for suportada, o Zabbix get retornará o código de saída `1`.

[comment]: # ({/7bee2255-9440e6b7})

[comment]: # ({27136e42-af4e27b1})
#### Protocolos unificados do agent/agent2

Os protocolos do agent Zabbix e do agent 2 foram unificados ao alternar o agent Zabbix para o protocolo do agent 2. A diferença entre as solicitações/respostas do agent Zabbix e do agent 2 é expressa pelo valor da tag "variant" ("1" - agent Zabbix, "2" - agent 2).

Veja também: [Verificações passivas e ativas do agent](/manual/appendix/items/activepassive).

[comment]: # ({/27136e42-af4e27b1})

[comment]: # ({ba0aa7e1-63df8d4e})
#### Suporte a intervalos flexíveis/agendados em checagens ativas

Intervalos flexíveis/agendados agora são suportados em checagens ativas tanto pelo Zabbix agent quanto pelo Zabbix agent 2 (anteriormente apenas pelo Zabbix agent 2).

[comment]: # ({/ba0aa7e1-63df8d4e})

[comment]: # ({a5194562-d7df9729})
#### Desativação automática de recursos perdidos

Recursos que não são mais descobertos pela descoberta de baixo nível agora podem ser desativados automaticamente. Eles podem ser desativados imediatamente, após um período de tempo especificado ou nunca (veja o novo parâmetro *Desativar recursos perdidos* na [configuração](/manual/discovery/low_level_discovery#discovery-rule) da regra de descoberta).

Recursos perdidos (hosts, items, triggers) são marcados por um ícone na coluna de informações. O texto da dica de ferramenta fornece detalhes sobre seu status.

No mesmo desenvolvimento, o parâmetro *Manter período de recursos perdidos* foi renomeado para *Excluir recursos perdidos*, com opções para excluir imediatamente, após um período de tempo especificado ou nunca.

![](../../../assets/en/manual/introduction/disable_lost_resources.png)

[comment]: # ({/a5194562-d7df9729})

[comment]: # ({2b37122d-eadcd154})
#### Enviando dados para o Zabbix server via Zabbix API

Anteriormente, o envio de dados específicos para o Zabbix server era possível usando a ferramenta [Zabbix sender](/manual/concepts/sender) ou implementando um [protocolo de comunicação](/manual/appendix/protocols/zabbix_sender) personalizado baseado em JSON, semelhante ao utilizado no Zabbix sender.

Agora também é possível enviar dados para o Zabbix server via protocolo HTTP usando o método da API [`history.push`](/manual/api/reference/history/push).
Observe que o recebimento dos dados enviados requer um [item trapper](/manual/config/items/itemtypes/trapper) configurado ou um [item HTTP agent](/manual/config/items/itemtypes/http) (com trapping habilitado).

Além disso, as operações [corretas](/manual/config/items/itemtypes/trapper#sending-data) de `history.push` são registradas em *Relatórios* → [*Log de auditoria*](/manual/web_interface/frontend_sections/reports/audit_log), que possui opções adicionais de filtragem (uma nova ação *Push* e recurso *History*),
e o método da API `history.push` também está disponível na *Lista de Permitir/Negar* de métodos da API ao [configurar uma função de usuário](/manual/web_interface/frontend_sections/users/user_roles#configuration).

[comment]: # ({/2b37122d-eadcd154})

[comment]: # ({a47f1530-121b0be1})
## Scripts

[comment]: # ({/a47f1530-121b0be1})

[comment]: # ({c9ce1ec2-5f91b819})
#### Execução de scripts em agents ativos

Agora é possível executar [scripts](/manual/web_interface/frontend_sections/alerts/scripts) em agents operando no modo ativo.
Uma vez que a execução do script é acionada por uma [operação](/manual/config/notifications/action/operation) de ação ou execução manual de script, o comando é incluído na configuração de checagem ativa e executado assim que o agent ativo o recebe.

Scripts manuais são enviados para o agent ativo juntamente com o timeout do server/proxy para execução do script. Por favor, aumente o timeout padrão do [server](/manual/appendix/config/zabbix_server#timeout)/[proxy](/manual/appendix/config/zabbix_proxy#timeout) para execução de scripts.
O timeout deve ser maior do que a frequência de atualização da checagem ativa, caso contrário, o timeout será excedido antes que o agent ativo receba o script e seja capaz de retornar o resultado.

Observe que agents ativos mais antigos ignoram quaisquer comandos remotos incluídos na configuração de checagens ativas.
Para mais informações, consulte [*Checagens passivas e ativas de agent*](/manual/appendix/items/activepassive#active-checks).

[comment]: # ({/c9ce1ec2-5f91b819})

[comment]: # ({c1af4b5b-2dc5d628})
#### Entrada manual do usuário para scripts

A entrada manual do usuário para scripts no frontend permite fornecer um parâmetro personalizado a cada execução do script. Isso elimina a necessidade de criar vários scripts de usuário semelhantes com apenas uma diferença de parâmetro.

Por exemplo, você pode querer fornecer um inteiro diferente ou um endereço de URL diferente para o script durante a execução.

Para habilitar a entrada manual do usuário:

-   use a macro {MANUALINPUT} no script (comandos, script, parâmetro do script) onde necessário; ou no campo URL de scripts de URL;
-   na [configuração avançada do script](/manual/web_interface/frontend_sections/alerts/scripts#advanced-configuration), habilite a entrada manual do usuário e configure as opções de entrada:

![](../../../assets/en/manual/web_interface/script_advanced.png){width="600"}

Com a entrada do usuário habilitada, antes da execução do script, um popup de *Entrada manual* aparecerá para o usuário solicitando o fornecimento de um valor personalizado. O valor fornecido substituirá {MANUALINPUT} no script.

Dependendo da configuração, o usuário será solicitado a inserir um valor de string ou selecionar o valor em uma lista suspensa de opções predefinidas.

![](../../../assets/en/manual/web_interface/manual_input_field.png)

[comment]: # ({/c1af4b5b-2dc5d628})

[comment]: # ({48afa8b9-c841a89c})
## Desempenho

[comment]: # ({/48afa8b9-c841a89c})

[comment]: # ({110d4cbb-b2c6c0d0})
#### Reação mais rápida à atualização do período de manutenção do host

Anteriormente, as manutenções eram recalculadas apenas a cada minuto, causando uma possível latência de até 60 segundos para iniciar ou parar um período de manutenção.

Agora, as manutenções ainda são recalculadas a cada minuto ou assim que o cache de configuração é recarregado, caso haja alterações no período de manutenção.

A cada segundo, o processo de temporizador verifica se alguma manutenção deve ser iniciada/parada com base em alterações nos [períodos de manutenção](/manual/maintenance#maintenance-periods) após a atualização da configuração. Assim, a velocidade de início/parada dos períodos de manutenção depende do [intervalo de atualização](/manual/appendix/config/zabbix_server#cacheupdatefrequency) da configuração (10 segundos por padrão). Observe que as alterações no período de manutenção não incluem as configurações *Ativo de/Ativo até*. Além disso, se um host/grupo de hosts for adicionado a um período de manutenção ativo existente, as alterações só serão ativadas pelo processo de temporizador no início do próximo minuto.

[comment]: # ({/110d4cbb-b2c6c0d0})

[comment]: # ({3213a310-c89a59ae})
#### Verificações de permissão mais rápidas

As verificações de permissão ficaram muito mais rápidas com a introdução de várias tabelas intermediárias para verificar as permissões de usuários não privilegiados.

Essas tabelas mantêm hashes (SHA-256) de conjuntos de grupos de usuários e conjuntos de grupos de hosts para cada usuário/host, respectivamente. Além disso, há uma tabela de permissões que armazena apenas as combinações acessíveis de usuários e hosts, especificadas pelos IDs de hash.

Essa melhoria torna o carregamento de páginas do frontend com muitas permissões (ou seja, hosts, problemas) muito mais rápido. Observe que os hashes e permissões não são calculados para usuários Super-admin.

[comment]: # ({/3213a310-c89a59ae})

[comment]: # ({997b9b9f-5baeed35})
#### Execução mais rápida de ações de trigger

A execução de operações de [ação de trigger](/manual/config/notifications/action), operação de recuperação e operação de atualização no Zabbix server agora ocorre imediatamente (menos de 100 milissegundos) após uma alteração no status do trigger, enquanto anteriormente os usuários podiam experimentar até 4 segundos de latência.

A redução da latência é possível graças à implementação de mecanismos de comunicação entre processos (IPC) entre vários [processos](/manual/concepts/server#server-process-types-and-threads) (escalator e seu módulo escalation-dispatch, escalator e alerter, preprocessing manager e history syncer).

[comment]: # ({/997b9b9f-5baeed35})

[comment]: # ({847bba2a-46e18075})
## Widgets

Vários novos widgets foram adicionados na nova versão, enquanto a funcionalidade disponível em outros foi aprimorada. Além disso, os widgets do dashboard agora podem se conectar e se comunicar entre si, tornando os widgets e dashboards mais dinâmicos.

[comment]: # ({/847bba2a-46e18075})

[comment]: # ({7e519554-5a376217})
#### Medidor

Um widget *Medidor* foi adicionado aos [widgets do dashboard](/manual/web_interface/frontend_sections/dashboards/widgets), permitindo exibir o valor de um único item como um medidor.
Para mais informações, consulte [*Medidor*](/manual/web_interface/frontend_sections/dashboards/widgets/gauge).

![](../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge.png){width="600"}

[comment]: # ({/7e519554-5a376217})

[comment]: # ({837bc7c7-0b13d791})
#### Gráfico de pizza

Um widget de *Gráfico de pizza* foi adicionado aos [widgets do dashboard](/manual/web_interface/frontend_sections/dashboards/widgets), permitindo exibir valores de itens selecionados como:

-   gráfico de **pizza**;
-   gráfico de **rosca**.

|  |  |
|-|-|
|![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_chart_7_0.png){width="300"}<br>Gráfico de pizza.|![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/doughnut_chart_7_0.png){width="300"}<br>Gráfico de rosca.|

Para mais informações, consulte [*Gráfico de pizza*](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart).

Como parte deste desenvolvimento, uma caixa de seleção *Exibir função de agregação* foi adicionada à configuração do widget [gráfico](/manual/web_interface/frontend_sections/dashboards/widgets/graph#legend) (na aba *Legenda*).

[comment]: # ({/837bc7c7-0b13d791})

[comment]: # ({04e76d46-df4c1615})
#### Honeycomb

Um widget *Honeycomb* foi adicionado aos [widgets do dashboard](/manual/web_interface/frontend_sections/dashboards/widgets), que oferece uma visão geral dinâmica e vibrante da infraestrutura e dos recursos de rede monitorados, onde grupos de hosts, como máquinas virtuais e dispositivos de rede, juntamente com seus respectivos items, são representados visualmente como células hexagonais interativas.
Para mais informações, consulte [*Honeycomb*](/manual/web_interface/frontend_sections/dashboards/widgets/honeycomb).

![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb.png){width="450"}

[comment]: # ({/04e76d46-df4c1615})

[comment]: # ({6ccba16e-widget})
#### Principais triggers

Um widget *Principais triggers* foi adicionado aos [widgets do dashboard](/manual/web_interface/frontend_sections/dashboards/widgets),
que permite visualizar os triggers com o maior número de problemas.

![](../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers.png){width="600"}

Para mais informações, consulte: [*Principais triggers*](/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers).

[comment]: # ({/6ccba16e-widget})

[comment]: # ({272441a3-fca1b0b2})
#### Histórico de item e Texto simples

O novo *Histórico de item* [widget de dashboard](/manual/web_interface/frontend_sections/dashboards/widgets) substituiu o widget *Texto simples*, oferecendo várias melhorias.

Ao contrário do widget *Texto simples*, que exibia apenas o dado mais recente do item em texto simples, o widget *Histórico de item* suporta várias opções de exibição para múltiplos tipos de item (numérico, caractere, log, texto e binário).
Por exemplo, ele pode mostrar barras de progresso ou indicadores, imagens para tipos de dados binários (útil para [itens de navegador](/manual/config/items/itemtypes/browser)), e destacar valores de texto (útil para [monitoramento de arquivos de log](/manual/config/items/itemtypes/log_items)).

Para mais informações, consulte [*Histórico de item*](/manual/web_interface/frontend_sections/dashboards/widgets/item_history).
Para detalhes sobre a substituição do widget *Texto simples*, consulte [Notas de atualização para 7.0.0](/manual/installation/upgrade_notes_700#item-history-and-plain-text-widgets).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history.png){width="600"}

[comment]: # ({/272441a3-fca1b0b2})

[comment]: # ({6aae1374-33acf9d3})
#### Navegador de host e Navegador de item

Os widgets *Navegador de host* e *Navegador de item* foram adicionados aos [widgets do dashboard](/manual/web_interface/frontend_sections/dashboards/widgets).
Esses widgets exibem hosts ou items, respectivamente, com base em várias opções de filtragem e agrupamento, e permitem controlar as informações exibidas em outros widgets com base no host ou item selecionado.
Para mais informações, consulte [*Navegador de host*](/manual/web_interface/frontend_sections/dashboards/widgets/host_navigator) e [*Navegador de item*](/manual/web_interface/frontend_sections/dashboards/widgets/item_navigator).

![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_item_navigator_control.png){width="600"}

[comment]: # ({/6aae1374-33acf9d3})

[comment]: # ({7a80039d-ccee141a})
#### Estrutura de comunicação para widgets

Os widgets do dashboard agora podem se conectar e se comunicar entre si, tornando os widgets e dashboards mais dinâmicos.
Vários widgets possuem parâmetros que permitem compartilhar dados de configuração entre widgets compatíveis ou com o dashboard.

Este recurso introduz as seguintes alterações:

-   Os parâmetros *Grupos de hosts*, *Hosts* e *Item* permitem selecionar as respectivas entidades ou uma fonte de dados que as forneça.
-   O parâmetro *Habilitar seleção de host* foi substituído pelo parâmetro *Substituir host*, que permite selecionar uma fonte de dados que forneça hosts.
-   O parâmetro *Período de tempo* foi adicionado a vários widgets, permitindo selecionar uma fonte de dados que forneça um período de tempo.
-   O parâmetro *Mapa* no widget *Mapa* permite selecionar um mapa ou outro widget como fonte de dados para mapas.
-   O parâmetro *Gráfico* no widget *Gráfico (clássico)* permite selecionar um gráfico ou outro widget como fonte de dados para gráficos.

Dependendo do widget e de seus parâmetros, a fonte de dados pode ser um widget compatível do mesmo dashboard ou o próprio dashboard.
Para mais informações, consulte [Widgets do dashboard](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters).

Para alterações nos templates padrão fornecidos com o Zabbix, consulte [Alterações nos templates](/manual/installation/template_changes#changes-in-7.0.0).

[comment]: # ({/7a80039d-ccee141a})

[comment]: # ({e9c0b836-6303a631})
#### Períodos de tempo para agregação em widgets de valor de item/top hosts

Os períodos de tempo agora podem ser configurados nos widgets de [Valor do item](/manual/web_interface/frontend_sections/dashboards/widgets/item_value) e [Top hosts](/manual/web_interface/frontend_sections/dashboards/widgets/top_hosts).

Agora também é possível exibir um valor agregado no widget de valor do item para o período escolhido. O valor agregado pode ser exibido como:

- mínimo
- máximo
- média
- contagem
- soma
- primeiro
- último

Esses recursos adicionais são úteis para criar widgets de comparação de dados. Por exemplo, em um widget você pode exibir o valor mais recente, enquanto em outro o valor médio para um período mais longo. Ou vários widgets podem ser usados para comparação lado a lado de valores agregados de vários períodos no passado.

[comment]: # ({/e9c0b836-6303a631})

[comment]: # ({86ad1ca9-4f802bf8})
#### Disponibilidade expandida de widgets em dashboards de template

Anteriormente, em um [dashboard de template](/manual/config/templates/template#adding-dashboards), era possível criar apenas os seguintes widgets: 
*Clock*, *Graph (classic)*, *Graph prototype*, *Item value*, *Plain text*, *URL*.

Agora, os dashboards de template suportam a criação de todos os widgets.

[comment]: # ({/86ad1ca9-4f802bf8})

[comment]: # ({25c03974-9ad9011e})
#### Ordenação estendida no widget Top hosts

Agora, além de ordenar por *Item value*, também é possível definir a coluna *Host name* ou *Text* como a coluna de ordenação
no widget *Top hosts*.

[comment]: # ({/25c03974-9ad9011e})

[comment]: # ({c2367ee2-b9bcbba7})
#### Funcionalidade aumentada do widget de Disponibilidade do host

O widget de [Disponibilidade do host](/manual/web_interface/frontend_sections/dashboards/widgets/host_availability) agora permite
exibir os hosts com a interface *Zabbix agent (active checks)*. Mais um status de disponibilidade foi adicionado, ou seja,
*Misto*, que corresponde à situação em que pelo menos uma interface está indisponível e pelo menos uma está disponível
ou desconhecida. Além disso, foi introduzida a possibilidade de ver apenas o total de hosts,
sem detalhamento por interfaces.

[comment]: # ({/c2367ee2-b9bcbba7})

[comment]: # ({0fbebb89-72cabdf8})
#### Tamanho da legenda variável no widget de Gráfico

O widget *Gráfico* agora suporta a configuração de um número variável de [linhas de legenda](/manual/web_interface/frontend_sections/dashboards/widgets/graph#legend) determinado pelo número de items configurados.

[comment]: # ({/0fbebb89-72cabdf8})

[comment]: # ({b2ee3103-cb26bb9f})
## Funções

[comment]: # ({/b2ee3103-cb26bb9f})

[comment]: # ({892a9bb3-7ee034b2})
#### Novas funções

Novas funções foram adicionadas para uso em expressões de trigger e itens calculados:

-   **[jsonpath()](/manual/appendix/functions/string#jsonpath)** - retorna o resultado do JSONPath;
-   **[xmlxpath()](/manual/appendix/functions/string#xmlxpath)** - retorna o resultado do XML XPath.

Veja também: [Funções de string](/manual/appendix/functions/string)

[comment]: # ({/892a9bb3-7ee034b2})

[comment]: # ({130f3289-45142bff})
#### Funções atualizadas

Várias funções foram atualizadas:

-   Funções agregadas agora também suportam tipos não numéricos para cálculo. Isso pode ser útil, por exemplo, com as funções [count](/manual/appendix/functions/aggregate#count) e [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters).
-   As funções agregadas [count](/manual/appendix/functions/aggregate#count) e [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters) suportam os parâmetros opcionais *operator* e *pattern*, que podem ser usados para ajustar a filtragem dos items e contar apenas valores que correspondam a determinados critérios.
-   Todas as [funções foreach](/manual/appendix/functions/aggregate/foreach) não incluem mais items não suportados na contagem.
-   A função **[last_foreach](/manual/appendix/functions/aggregate/foreach#time-period)**, anteriormente configurada para ignorar o argumento de período de tempo, agora o aceita como parâmetro opcional.
-   O intervalo suportado para valores retornados pelas [funções de previsão](/manual/appendix/functions/prediction) foi expandido para corresponder ao intervalo do tipo de dado double.
    Agora a função *timeleft()* pode aceitar valores de até 1.7976931348623158E+308 e a função *forecast()* pode aceitar valores de -1.7976931348623158E+308 até 1.7976931348623158E+308.

[comment]: # ({/130f3289-45142bff})

[comment]: # ({df7a2c84-0ae19561})
## Items

[comment]: # ({/df7a2c84-0ae19561})

[comment]: # ({ba7b0a44-4ce86d88})
#### Período padrão consistente de armazenamento do histórico

O período padrão para manter o histórico do item foi padronizado para 31 dias no frontend e no banco de dados. Essa alteração afeta os formulários de configuração de item, item de template e protótipo de item, bem como a substituição do período de armazenamento do histórico na descoberta de baixo nível.

[comment]: # ({/ba7b0a44-4ce86d88})

[comment]: # ({a6913e68-c10959d6})
#### Valores de ponto flutuante truncados para itens inteiros

Agora, se um valor de ponto flutuante for recebido para um item inteiro sem sinal,
o valor será truncado da parte decimal e salvo como um inteiro.
Anteriormente, um valor de ponto flutuante tornaria um item inteiro não suportado.

[comment]: # ({/a6913e68-c10959d6})

[comment]: # ({91b3a434-56f030bc})
#### Contagem de linhas no log de eventos do Windows

Um novo item [`eventlog.count`](/manual/config/items/itemtypes/zabbix_agent/win_keys#eventlog.count) foi adicionado ao agent/agent 2 do Zabbix no Windows.
Este item retorna um valor inteiro com a contagem de linhas no log de eventos do Windows com base nos parâmetros especificados.

[comment]: # ({/91b3a434-56f030bc})

[comment]: # ({1bbecc02-e6fef5c1})
#### Requisições SNMP assíncronas de OID único

Um novo item SNMP [`get[OID]`](/manual/config/items/itemtypes/snmp#step-3) foi adicionado, permitindo consultar o valor de um único OID de forma assíncrona.

[comment]: # ({/1bbecc02-e6fef5c1})

[comment]: # ({156e38b9-1aa37368})
#### Itens internos

As verificações internas agora são tratadas por um novo processo `internal poller` do Zabbix [server](/manual/concepts/server#server-process-types-and-threads)/[proxy](/manual/concepts/proxy#proxy-process-types-and-threads).

Itens internos foram adicionados para monitorar o [buffer de memória do proxy](#proxy_memory_buffer):

-   [`zabbix[proxy_buffer,buffer,<mode>]`](/manual/config/items/itemtypes/internal#proxy.buffer.mode) - retorna as estatísticas de uso do buffer de memória do proxy;
-   [`zabbix[proxy_buffer,state,changes]`](/manual/config/items/itemtypes/internal#proxy.state.changes) - retorna o número de mudanças de estado entre os modos de buffer de disco/memória desde o início;
-   [`zabbix[proxy_buffer,state,current]`](/manual/config/items/itemtypes/internal#proxy.state.current) - retorna o estado de trabalho atual onde os novos dados estão sendo armazenados.

Os seguintes itens internos também foram adicionados:

-   [`zabbix[discovery_queue]`](/manual/config/items/itemtypes/internal#discovery.queue) - permite monitorar o número de verificações de descoberta na fila;
-   [`zabbix[vps,written]`](/manual/config/items/itemtypes/internal#vps) - permite monitorar o número total de valores de histórico gravados no banco de dados.

[comment]: # ({/156e38b9-1aa37368})

[comment]: # ({91d36fbd-ecf6fe2d})
#### Novos e atualizados itens do agent

Novos itens foram adicionados ao agent/agent 2 do Zabbix:

-   O item [`net.dns.perf`](/manual/config/items/itemtypes/zabbix_agent#net.dns.perf) retorna o número de segundos gastos aguardando uma resposta de um serviço, cronometrando a execução do item [`net.dns`](/manual/config/items/itemtypes/zabbix_agent#net.dns).
-   O item [`net.dns.get`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#net.dns.get) do agent 2 do Zabbix retorna informações detalhadas do registro DNS.

Os seguintes itens do agent/agent 2 do Zabbix foram atualizados:

-   Os itens [`net.dns`](/manual/config/items/itemtypes/zabbix_agent#net.dns) e [`net.dns.record`](/manual/config/items/itemtypes/zabbix_agent#net.dns.record) agora aceitam o nome DNS nos formatos invertido e não invertido ao realizar pesquisas reversas de DNS;
-   Os itens [`proc.get`](/manual/config/items/itemtypes/zabbix_agent#proc.get) nos modos "process" e "summary" agora também retornam a memória PSS (proportional set size) no Linux;
-   Os itens [`system.sw.packages`](/manual/config/items/itemtypes/zabbix_agent#system.sw.packages) e [`system.sw.packages.get`](/manual/config/items/itemtypes/zabbix_agent#system.sw.packages.get) agora são suportados no Gentoo Linux;
-   O item [`system.hostname`](/manual/config/items/itemtypes/zabbix_agent#system.hostname) agora pode retornar um Fully Qualified Domain Name, se a nova opção *fqdn* for especificada no parâmetro **type**;
-   Os itens [`wmi.get`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi.get) e [`wmi.getall`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi.getall) usados com o agent 2 do Zabbix agora retornam JSON com valores booleanos representados como strings (por exemplo, `"RealTimeProtectionEnabled": "True"` em vez de `"RealTimeProtectionEnabled": true` retornado anteriormente) para corresponder ao formato de saída desses itens no agent do Zabbix;
-   O item [`oracle.ts.discovery`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.ts.discovery) do agent 2 do Zabbix agora retorna uma nova macro LLD {#CON_NAME} com o nome do container;
-   O item [`oracle.ts.stats`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.ts.stats) do agent 2 do Zabbix possui um novo parâmetro **conname** para especificar o nome do container de destino.
    O formato JSON dos dados retornados foi atualizado.
    Quando nenhum **tablespace**, **type** ou **conname** for especificado nos parâmetros da chave, os dados retornados incluirão um nível JSON adicional com o nome do container, permitindo a diferenciação entre containers.

[comment]: # ({/91d36fbd-ecf6fe2d})

[comment]: # ({1b77f433-4bf25641})
#### Verificações simples

O item [`vmware.eventlog`](/manual/vm_monitoring/vmware_keys#vmware.eventlog) agora suporta filtragem opcional por severidade no terceiro parâmetro.

O item [`vmware.vm.discovery`](/manual/vm_monitoring/vmware_keys#vmware.vm.discovery) agora também [retorna](/manual/vm_monitoring/discovery_fields) dados sobre as interfaces de rede da máquina virtual.
Esses dados podem ser usados para configurar [interfaces de host](/manual/discovery/low_level_discovery/host_prototypes#host-interfaces) personalizadas.

O item [`vmware.vm.net.if.discovery`](/manual/vm_monitoring/vmware_keys#vmware.vm.net.if.discovery) agora também [retorna](/manual/vm_monitoring/discovery_fields) um array de endereços de interfaces de rede.

Um novo parâmetro **options** foi adicionado aos seguintes itens:

-   [`icmpping`](/manual/config/items/itemtypes/simple_checks#icmpping)
-   [`icmppingloss`](/manual/config/items/itemtypes/simple_checks#icmppingloss)
-   [`icmppingsec`](/manual/config/items/itemtypes/simple_checks#icmppingsec)

Este parâmetro pode ser usado para especificar se as respostas redirecionadas devem ser tratadas como host de destino ativo ou host de destino inativo.
Veja [verificações simples](/manual/config/items/itemtypes/simple_checks#supported-simple-checks) para mais detalhes.

[comment]: # ({/1b77f433-4bf25641})

[comment]: # ({daa0458e-2769f4cc})
#### Registro de IDs de Engine SNMPv3 duplicados

Os IDs de Engine no SNMPv3 são usados como identificadores exclusivos do dispositivo. Às vezes, os IDs de Engine são os mesmos em vários dispositivos devido a uma configuração incorreta ou configurações de fábrica. Como os padrões SNMP exigem que os IDs de Engine sejam exclusivos, os items que compartilham o mesmo ID de Engine tornam-se não suportados no Zabbix, levando a problemas de disponibilidade com esses dispositivos.

Para ajudar a solucionar esses problemas, as informações sobre dispositivos SNMPv3 que compartilham o mesmo ID de Engine agora serão registradas periodicamente pelo Zabbix server. Observe que a detecção de IDs de Engine duplicados funciona em cada SNMP poller separadamente.

[comment]: # ({/daa0458e-2769f4cc})

[comment]: # ({408b257b-347ec551})
#### Link de documentação para cada item padrão

Cada item padrão agora possui um link direto do frontend para sua página de documentação.

![](../../../assets/en/manual/introduction/item_helper.png){width="600"}

Os links são colocados sob o ícone de ponto de interrogação, ao abrir a janela de ajuda do item a partir do formulário de configuração do item (clique em *Selecionar* ao lado do campo de chave do item).

[comment]: # ({/408b257b-347ec551})

[comment]: # ({d9b71431-e3bb46e9})
## Pré-processamento

[comment]: # ({/d9b71431-e3bb46e9})

[comment]: # ({54ff58de-2b1a8446})
#### Manipulação avançada de causa raiz para estado de item não suportado

O tratamento de erros em caso de falha ao recuperar o valor de um item (e, portanto, ele se tornar não suportado) anteriormente não permitia distinguir o motivo ou o estágio de execução em que o processo falhou. Todos os erros tinham que ser tratados usando uma única opção de tratamento de erro - descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.

Agora é possível comparar a mensagem de erro com uma expressão regular. Se o erro corresponder (ou não corresponder), é possível especificar como o caso de erro deve ser processado. Por exemplo, uma mensagem de erro específica pode ser "mapeada" para um caso mais geral para ser correspondida e tratada por uma etapa de pré-processamento adicional, ou algum problema intermitente (por exemplo, conectividade de rede) pode ser tratado de forma diferente de uma falha definitiva ao adquirir o valor do item.

Agora é possível adicionar várias etapas de pré-processamento *Verificar valor não suportado*. Observe que só pode haver uma etapa de correspondência "qualquer erro" no final do pipeline, verificando o estado não suportado do item. Se presente, ela é ativada se nenhuma das verificações específicas corresponder (ou não corresponder) ao padrão correspondente, ou se uma mensagem de erro (modificada) foi mantida - ou seja, nenhuma substituição de "Descartar valor" ou "Definir valor como" entrou em vigor.

![](../../../assets/en/manual/config/items/check_unsupported_format_error.png){width="600"}

Veja também: [Verificar valor não suportado](/manual/config/items/preprocessing#checkunsupported)

[comment]: # ({/54ff58de-2b1a8446})

[comment]: # ({4924cd55-d3a336af})
#### Melhor usabilidade para atualização em massa de etapas de pré-processamento

O design anterior do formulário de atualização em massa de item não era suficientemente claro se a atualização da etapa de pré-processamento 
adicionaria ou substituiria as etapas de pré-processamento. No novo design, os botões de opção *Substituir* e *Remover tudo* 
foram adicionados, tornando claro para os usuários o que esperar como resultado da [atualização em massa](/manual/config/items/itemupdate) das etapas de pré-processamento:

![](../../../assets/en/manual/introduction/item_mass_c_new.png)

[comment]: # ({/4924cd55-d3a336af})

[comment]: # ({d487e933-634a565b})
## Macros

[comment]: # ({/d487e933-634a565b})

[comment]: # ({7bcc33ad-91076bb8})
#### Macros de usuário suportadas em nomes de item e protótipo de item

Macros de usuário agora são suportadas em nomes de item e nomes de protótipo de item.

Observe que o suporte a macros de usuário foi removido dos nomes de item/protótipo de item no Zabbix 6.0.
Agora ele foi restaurado. Também é possível pesquisar pelo nome do item
com as macros resolvidas, o que anteriormente não era suportado.

O nome do item com macros resolvidas é armazenado em uma tabela separada no banco de dados (`item_rtname`), que é uma extensão da tabela de itens. Para cada registro na tabela de itens, um registro correspondente em `item_rtname` é criado (exceto para protótipos de item, itens de regras de descoberta e itens de template). O nome com macros resolvidas é limitado a 2048 caracteres.

O nome do item com macros resolvidas é exibido em todos os locais do frontend, exceto na seção *Coleta de dados*.

Um novo processo do server chamado `configuration syncer worker` foi adicionado, responsável por resolver e sincronizar os valores das macros de usuário nos nomes dos itens.

[comment]: # ({/7bcc33ad-91076bb8})

[comment]: # ({b9607a2b-02f08307})
#### Suporte estendido para funções de macro

[Funções de macro](/manual/config/macros/macro_functions) agora são suportadas com todos os tipos de macros:

-   [Macros internas](/manual/appendix/macros/supported_by_location)
-   [Macros de usuário](/manual/config/macros/user_macros)
-   [Macros de descoberta de baixo nível](/manual/config/macros/lld_macros)
-   [Macros de expressão](/manual/config/macros/expression_macros)

Funções de macro podem ser usadas em todos os locais que suportam as macros listadas.
Isso se aplica, a menos que seja explicitamente declarado que apenas uma macro é esperada
(por exemplo, ao configurar [macros de host](/manual/config/hosts/host#configuration) ou [filtros](/manual/discovery/low_level_discovery#filter) de regras de descoberta de baixo nível).

[comment]: # ({/b9607a2b-02f08307})

[comment]: # ({7753e43a-0e93afc9})
## Relatórios agendados

A funcionalidade de [relatórios agendados](/manual/config/reports) não é mais experimental.

[comment]: # ({/7753e43a-0e93afc9})

[comment]: # ({c6ce31c2-88627722})
#### Relatórios de várias páginas

Para dashboards com várias páginas, os relatórios agora são retornados com todas as páginas do dashboard, sendo que cada página do PDF corresponde a uma página do dashboard. Anteriormente, essa funcionalidade era limitada a retornar apenas a primeira página do dashboard.

[comment]: # ({/c6ce31c2-88627722})

[comment]: # ({33f7c3df-61d63d70})
## Notificações

[comment]: # ({/33f7c3df-61d63d70})

[comment]: # ({d5447a56-96f53cd0})
#### Suporte ao processamento de tags para eventos internos

O processamento de tags retornadas pelo script webhook agora também é suportado para [eventos internos](/manual/config/events/sources#internal-events).

Além disso, os macros {EVENT.TAGS.\<tag name\>}, {EVENT.TAGS}, {EVENT.TAGSJSON}, {EVENT.RECOVERY.TAGS}, {EVENT.RECOVERY.TAGSJSON} agora são suportados para notificações de eventos internos.

Essas alterações permitem o uso de webhooks para atualizar ou fechar um chamado externo/suporte por meio de uma notificação de recuperação de evento interno.

[comment]: # ({/d5447a56-96f53cd0})

[comment]: # ({58cdb1db-5ee26510})
## Bancos de dados

[comment]: # ({/58cdb1db-5ee26510})

[comment]: # ({4b0423db-a76b0180})
#### Auditlog convertido em hypertable no TimescaleDB

A tabela `auditlog` foi convertida em hypertable no TimescaleDB em novas instalações para se beneficiar do particionamento automático por tempo (7 dias por padrão) e melhor desempenho.

Para atualizar instalações existentes com sucesso, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

Veja também: [Versões do TimescaleDB suportadas](/manual/installation/requirements#third-party-external-surrounding-software)

[comment]: # ({/4b0423db-a76b0180})

[comment]: # ({8caa2c93-1510251f})
#### Tabela de banco de dados separada para proxies

Os registros de proxy foram movidos da tabela `hosts` e agora são armazenados na nova tabela `proxy`.

Além disso, os dados operacionais dos proxies (como último acesso, versão, compatibilidade) foram movidos da tabela `host_rtdata` e agora são armazenados na nova tabela `proxy_rtdata`.

[comment]: # ({/8caa2c93-1510251f})

[comment]: # ({b689cc51-5d44a665})
## Processos

[comment]: # ({/b689cc51-5d44a665})

[comment]: # ({826bb381-e712c0b3})
#### Multithreading

Várias alterações foram feitas como parte da transição para uma arquitetura multithreaded:

-   Um novo parâmetro de configuração foi adicionado: `--with-stacksize`. Este parâmetro permite substituir o tamanho padrão da pilha de threads usado pelo sistema (em kilobytes).
-   A resolução de macros de usuário foi movida do gerenciador de pré-processamento para os workers de pré-processamento.

[comment]: # ({/826bb381-e712c0b3})

[comment]: # ({5c791ae3-c315158e})
#### Reforço do ambiente do servidor

Agora é possível restringir algumas funções do Zabbix para reforçar a segurança do ambiente do servidor:

-    a execução de scripts globais no Zabbix server pode ser desabilitada configurando EnableGlobalScripts=0 na configuração do server. Para novas instalações, a execução de scripts globais no Zabbix server é desabilitada por padrão.
-    a autenticação HTTP do usuário pode ser desabilitada configurando `$ALLOW_HTTP_AUTH=false` no arquivo de configuração do frontend (zabbix.conf.php).
-    o modem GSM para notificações SMS agora pode ser especificado no novo parâmetro [SMSDevices](/manual/appendix/config/zabbix_server#smsdevices), limitando a possibilidade de configurar incorretamente o caminho do modem GSM a partir do frontend.

[comment]: # ({/5c791ae3-c315158e})

[comment]: # ({d855bd8c-e162a59a})
#### Validação do arquivo de configuração

A possibilidade de validação do arquivo de configuração foi adicionada aos comandos de manutenção do Zabbix [server](/manpages/zabbix_server), [proxy](/manpages/zabbix_proxy), [agent](/manpages/zabbix_agentd), [agent 2](/manpages/zabbix_agent2) e [web service](/manpages/zabbix_web_service).
A validação pode ser feita usando a opção *-T --test-config*.
Em caso de validação bem-sucedida, o código de saída será "0"; caso contrário, o componente sairá com um código de saída diferente de zero e uma mensagem de erro correspondente. Avisos (por exemplo, no caso de um parâmetro obsoleto) não afetarão o código de saída bem-sucedido.

[comment]: # ({/d855bd8c-e162a59a})

[comment]: # ({0f273a52-4f103de8})
#### Detectando recursos da biblioteca cURL em tempo de execução

Anteriormente, os recursos da biblioteca cURL eram detectados no momento da compilação do Zabbix server, proxy ou agent. Se os recursos do cURL fossem atualizados, para utilizá-los, o respectivo componente do Zabbix precisava ser recompilado.

Agora, apenas uma reinicialização é necessária para que os recursos atualizados da biblioteca cURL fiquem disponíveis no Zabbix. A recompilação não é mais necessária. Isso é válido para o Zabbix server, proxy ou agent.

Veja também as [notas de atualização](/manual/installation/upgrade_notes_700).

[comment]: # ({/0f273a52-4f103de8})

[comment]: # ({7c98fa8e-f8efdf69})
#### Configuração do Agent 2

**Tamanho do buffer**

O valor padrão do parâmetro de configuração [BufferSize](/manual/appendix/config/zabbix_agent2) para o agent 2 do Zabbix foi aumentado de 100 para 1000.

**Valores vazios permitidos**

Agora são permitidos valores vazios em parâmetros de configuração relacionados a plugins no agent 2 do Zabbix.

[comment]: # ({/7c98fa8e-f8efdf69})

[comment]: # ({f79a9256-8ddbbbf0})
#### Definindo o tipo de inicialização do serviço do agent do Windows

A opção para definir o tipo de inicialização do serviço do [agent](/manual/concepts/agent#options)/[agent 2](/manual/concepts/agent2#options) do Zabbix no Windows (`-S --startup-type`) foi adicionada.
Esta opção permite configurar o serviço do agent/agent 2 para iniciar automaticamente na inicialização do Windows (`automatic`), após os serviços iniciados automaticamente terem concluído a inicialização (`delayed`), quando iniciado manualmente por um usuário ou aplicativo (`manual`) ou para desabilitar o serviço completamente (`disabled`).

Ao realizar a [instalação do agent do Windows a partir do MSI](/manual/installation/install_from_packages/win_msi), o tipo de inicialização padrão no Windows Server 2008/Vista e versões posteriores agora é `delayed` se não for especificado de outra forma no parâmetro de linha de comando `STARTUPTYPE` [parâmetro de linha de comando](/manual/installation/install_from_packages/win_msi#installation-from-command-line).
Isso melhora a confiabilidade e o desempenho do serviço do agent/agent 2 do Zabbix no Windows, especialmente durante reinicializações do sistema.

[comment]: # ({/f79a9256-8ddbbbf0})

[comment]: # ({28541b2b-numeric})
#### Suporte ao antigo tipo numérico removido

O antigo estilo de valores de ponto flutuante, anteriormente obsoleto, não é mais suportado, pois valores numéricos de faixa estendida são usados.

[comment]: # ({/28541b2b-numeric})

[comment]: # ({e277ac3f-75ed5382})
#### Parâmetro de prefixo do Vault adicionado aos arquivos de configuração

Os arquivos de configuração *zabbix_server.conf* e *zabbix_proxy.conf* foram complementados com um novo parâmetro opcional `Vault Prefix`; *zabbix.conf.php* foi complementado com o parâmetro opcional `$DB['VAULT_PREFIX']`, e *setup.php* foi atualizado de acordo.

Os caminhos do vault para [CyberArk](/manual/config/secrets/cyberark) e [HashiCorp](/manual/config/secrets/hashicorp) não são mais codificados, permitindo implantações do vault com caminhos não padrão.

[comment]: # ({/e277ac3f-75ed5382})

[comment]: # ({6c09dfee-3a6f2dd4})
## Descoberta

[comment]: # ({/6c09dfee-3a6f2dd4})

[comment]: # ({8fba0ae8-dc0a44cf})
#### Concorrência na descoberta de rede

Anteriormente, cada regra de descoberta de rede era processada por um processo discoverer. Assim, todas as verificações de serviço dentro da regra só podiam ser realizadas sequencialmente.

Na nova versão, o processo de descoberta de rede foi reformulado para permitir a concorrência entre as verificações de serviço.
Um novo processo discovery manager foi adicionado juntamente com um número configurável de discovery workers (ou threads).

O discovery manager processa as regras de descoberta e cria um discovery job para cada regra com tarefas (verificações de serviço).
As verificações de serviço são coletadas e realizadas pelos discovery workers. Apenas aquelas verificações que possuem o mesmo IP e porta são agendadas sequencialmente, pois alguns dispositivos podem não permitir conexões simultâneas na mesma porta.

Um novo item interno `zabbix[discovery_queue]` permite monitorar o número de verificações de descoberta na fila.

O parâmetro [StartDiscoverers](/manual/appendix/config/zabbix_server#startdiscoverers) agora determina o número total de discovery workers disponíveis para descoberta. O número padrão de StartDiscoverers foi aumentado de 1 para 5, e o intervalo de 0-250 para 0-1000.
Os processos `discoverer` das versões anteriores do Zabbix foram removidos.

Adicionalmente:

-   Todas as verificações de serviço agora são realizadas [assíncronamente](#asynchronous-pollers), exceto as verificações LDAP;
-   O número de verificações assíncronas simultâneas por cada tipo de verificação de serviço (ou o número de workers disponíveis para todas as verificações de serviço síncronas) agora é configurável no [frontend](/manual/discovery/network_discovery/rule) (veja *Máximo de verificações simultâneas por tipo*). Este parâmetro é opcional.
-   A verificação de serviço HTTP anteriormente era igual à verificação TCP. Agora, a verificação HTTP/HTTPs é feita via libcurl. Se o Zabbix server/proxy for compilado sem libcurl, as verificações HTTP funcionarão como anteriormente (ou seja, como verificações TCP), mas as verificações HTTPS não funcionarão.
-   Erros no processo de descoberta de rede agora serão exibidos no frontend (em *Coleta de dados* -> *Descoberta*), por exemplo:
    -   erros de fping;
    -   OID SNMP incorreto;
    -   macro incorreta para timeout do item;
    -   erros de intervalo de endereço.

[comment]: # ({/8fba0ae8-dc0a44cf})

[comment]: # ({5df4b9fc-98dbfc99})
#### Adicionando tags de host durante descoberta/autoregistro

Operações adicionais agora estão disponíveis para eventos de descoberta e autoregistro:

-   Adicionar tags de host
-   Remover tags de host

[comment]: # ({/5df4b9fc-98dbfc99})

[comment]: # ({36d4ec0c-26e0b412})
#### Compartilhamento de grupos de hosts descobertos

As regras de descoberta de baixo nível agora podem vincular grupos de hosts já descobertos e existentes aos hosts criados pelas mesmas regras de descoberta de baixo nível.
Isso afeta os grupos de hosts descobertos e criados anteriormente por outras regras de descoberta de baixo nível com base nos [protótipos de grupo](/manual/discovery/low_level_discovery/host_prototypes#configuration) especificados.

[comment]: # ({/36d4ec0c-26e0b412})

[comment]: # ({81cf668d-3a73d90e})
## Conectores

A funcionalidade de [data streaming](/manual/config/export/streaming) não é mais experimental.

[comment]: # ({/81cf668d-3a73d90e})

[comment]: # ({d3a590e8-f06da8ef})
#### Transmitir dados seletivos e configurar intervalos de tentativa

Ao transmitir valores de item do Zabbix para sistemas externos, agora você pode configurar quais valores de item o conector deve transmitir com base em seu tipo de informação (numérico (sem sinal), numérico (float), caractere, etc.).

Além disso, para evitar tentativas malsucedidas de transmitir valores de item ou eventos (por exemplo, se o endpoint HTTP estiver ocupado ou com limite de taxa), agora você também pode configurar o intervalo de tentativa - quanto tempo o conector deve esperar após uma tentativa malsucedida de transmitir dados.

Os códigos de resposta HTTP 201, 202, 203 e 204 agora também são aceitos pelos conectores como sucesso (anteriormente apenas 200).

[comment]: # ({/d3a590e8-f06da8ef})

[comment]: # ({9a0d249c-4ada1586})
#### Transmitir dados para o Apache Kafka

Uma nova ferramenta para [transmitir](/manual/config/export/streaming) dados para sistemas externos - o [conector Kafka para o Zabbix server](https://git.zabbix.com/projects/ZT/repos/kafka-connector/browse) - já está disponível.
O conector Kafka é um servidor leve escrito em Go, projetado para encaminhar valores de item e eventos de um Zabbix server para um broker Kafka.

[comment]: # ({/9a0d249c-4ada1586})

[comment]: # ({ebd4d44b-73abcb06})
## Templates

Para novos templates e alterações em templates existentes, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.0).

[comment]: # ({/ebd4d44b-73abcb06})

[comment]: # ({dcd54eb1-35832a7c})
## Frontend

[comment]: # ({/dcd54eb1-35832a7c})

[comment]: # ({367b3466-f646d297})
#### Autenticação multifator

A [autenticação multifator](/manual/web_interface/frontend_sections/users/authentication/mfa) (MFA) com senha única baseada em tempo (TOTP) ou método de autenticação Duo Universal Prompt agora pode ser usada para fazer login no Zabbix, fornecendo uma camada adicional de segurança além do nome de usuário e senha.

[comment]: # ({/367b3466-f646d297})

[comment]: # ({da78c95b-3222f414})
#### Formato de hora dos EUA

As exibições de hora e data no frontend agora estão em conformidade com o padrão de exibição de hora/data dos EUA
quando o idioma padrão (en_US) do frontend é usado.

|Antes|Agora|
|-----|-----|
|![](../../../assets/en/manual/introduction/time_before.png)|![](../../../assets/en/manual/introduction/us_time_now.png)|

[comment]: # ({/da78c95b-3222f414})

[comment]: # ({4b95118e-7389886f})
#### Clonagem simplificada

Anteriormente, era possível *Clonar* e *Clonar completamente* [hosts](/manual/config/hosts/host#overview), [templates](/manual/config/templates/template#creating-a-template) 
e [mapas](/manual/config/visualization/maps/map#creating-a-map).

Agora, a opção *Clonar* foi removida e a opção *Clonar completamente* foi renomeada para *Clonar*, mantendo toda a funcionalidade anterior de *Clonar completamente*.

[comment]: # ({/4b95118e-7389886f})

[comment]: # ({b23d45bf-e4dba1ee})
#### Ícones substituídos por fontes

Todos os ícones no frontend foram trocados de imagens para fontes.

[comment]: # ({/b23d45bf-e4dba1ee})

[comment]: # ({9e673c0b-8a0c4fd0})
#### Formulários modais

Vários formulários do frontend agora são abertos em janelas modais (pop-up):

- Configuração de [regra de descoberta de rede](/manual/discovery/network_discovery/rule#rule-attributes);
- Configuração de [script global](/manual/web_interface/frontend_sections/alerts/scripts#configuring-a-global-script);
- Configuração de [correlação de eventos](/manual/config/event_correlation/global#configuration);
- Configuração de [módulo](/manual/web_interface/frontend_sections/administration/general#modules);
- Configuração de [tipo de mídia](/manual/config/notifications/media);
- Configuração de [template](/manual/config/templates/template);
- Configuração de [trigger](/manual/config/triggers/trigger) e [protótipo de trigger](/manual/discovery/low_level_discovery/trigger_prototypes);
- Configuração de [item](/manual/config/items/item#configuration) e [protótipo de item](/manual/discovery/low_level_discovery/item_prototypes).

[comment]: # ({/9e673c0b-8a0c4fd0})

[comment]: # ({ec557ecb-8442e72a})
#### Configuração avançada recolhível

As caixas de seleção *Configuração avançada*, responsáveis por exibir opções de configuração avançadas, foram substituídas por blocos recolhíveis
(consulte, por exemplo, [Configuração do conector](/manual/config/export/streaming#configuration), [Configuração do serviço](/manual/it_services/service_tree#service-configuration), [Configuração do widget *Clock*](/manual/web_interface/frontend_sections/dashboards/widgets/clock#configuration), etc.).
Isso melhora a experiência do usuário, pois recolher esses blocos e salvar a configuração não redefinirá mais as opções avançadas configuradas para seus valores padrão.

[comment]: # ({/ec557ecb-8442e72a})

[comment]: # ({eff1d36a-triggers100})
#### Seção de menu aprimorada para triggers principais

A seção de menu para visualizar os principais triggers agora se chama
[*Top 100 triggers*](/manual/web_interface/frontend_sections/reports/triggers_top).
A possibilidade de filtrar triggers por nome do problema e tags foi adicionada.
Além disso, o número de problemas detectados em vez do número de alterações de status agora é exibido para cada trigger.

[comment]: # ({/eff1d36a-triggers100})

[comment]: # ({a79d4c37-1bc98669})
#### Limite de caracteres aumentado para campos de configuração

**Campos de URL**

O limite de caracteres para todos os campos de URL agora é de 2048 caracteres.
Isso agora inclui: *URL do tile* para configurações relacionadas a [mapas geográficos](/manual/web_interface/frontend_sections/administration/general#geographical-maps),
*URL do frontend* para configuração de [parâmetros diversos do frontend](/manual/web_interface/frontend_sections/administration/general#other-parameters),
*URLs* para [mapas de rede](/manual/config/visualization/maps/map#creating-a-map) e [elementos de mapas de rede](/manual/config/visualization/maps/map#adding-elements),
*URL A-C* para campos de [inventário de host](/manual/api/reference/host/object#host-inventory),
e *URL* para o [widget de dashboard de URL](/manual/web_interface/frontend_sections/dashboards/widgets/url#url).

**Campos de autenticação**

O limite de caracteres para os campos de autenticação *Usuário/Nome de usuário* e *Senha* agora é de 255 caracteres.
Isso se aplica à configuração de autenticação HTTP para itens do tipo [HTTP agent](/manual/config/items/itemtypes/http#configuration), [cenários web](/manual/web_monitoring#configuring-authentication) e [conectores](/manual/config/export/streaming#configuration),
bem como à configuração de autenticação para [verificações simples](/manual/config/items/itemtypes/simple_checks/#overview),
[monitoramento ODBC](/manual/config/items/itemtypes/odbc_checks#item-configuration-in-zabbix-frontend),
[verificações SSH](/manual/config/items/itemtypes/ssh_checks#item-configuration),
[verificações Telnet](/manual/config/items/itemtypes/telnet_checks),
e [monitoramento JMX](/manual/config/items/itemtypes/jmx_monitoring#adding-jmx-agent-item).

[comment]: # ({/a79d4c37-1bc98669})

[comment]: # ({39ee6462-a1c35da8})
#### Truncamento de resultados de teste de item e pré-processamento

Ao [testar items](/manual/config/items/item#testing) ou [testar etapas de pré-processamento](/manual/config/items/preprocessing/testing), os valores recuperados de um host e os resultados dos testes agora são truncados para um tamanho máximo de 512KB quando enviados para o frontend.
Observe que dados maiores que 512KB ainda são processados integralmente pelo Zabbix server.

[comment]: # ({/39ee6462-a1c35da8})

[comment]: # ({e37fa4fa-1abb55d0})
#### Abas dos painéis de host

Todos os [painéis de host](/manual/web_interface/frontend_sections/monitoring/hosts/dashboards) configurados para o host selecionado agora são exibidos como abas sob o cabeçalho da página de painéis de host, substituindo o menu suspenso anterior no canto superior direito.
Isso permite uma transição fácil entre vários painéis de host e melhora a navegação pelos dados de monitoramento.

[comment]: # ({/e37fa4fa-1abb55d0})

[comment]: # ({2a8835f4-142709be})
#### Log de auditoria

Em *Administração* → [*Log de auditoria*](/manual/web_interface/frontend_sections/administration/audit_log), agora você pode ativar/desativar o registro de auditoria das atividades de descoberta de baixo nível, descoberta de rede e autorregistro realizadas pelo server (usuário do sistema).

O período padrão de armazenamento dos registros de log de auditoria antes de serem excluídos pelo housekeeper foi alterado de 365 dias para 31 dias.

[comment]: # ({/2a8835f4-142709be})

[comment]: # ({f4aa0673-8a727d0d})
#### Filtro de dados mais recentes

Em *Monitoramento* → [*Dados mais recentes*](/manual/web_interface/frontend_sections/monitoring/latest_data), o subfiltro e os dados não são mais exibidos por padrão se o filtro não estiver definido.

Se estiver atualizando de versões anteriores do Zabbix, consulte também: [Notas de atualização para 7.0.0](/manual/installation/upgrade_notes_700#latest-data-filter).

[comment]: # ({/f4aa0673-8a727d0d})

[comment]: # ({38033b0f-1af58644})
#### Versão mínima do PHP necessária

A versão mínima do PHP necessária foi aumentada de 7.4.0 para 8.0.0.

[comment]: # ({/38033b0f-1af58644})

[comment]: # ({67bc28d5-0d3d3e8e})
#### Elementos renomeados

-   Alguns parâmetros de [widget de dashboard](/manual/web_interface/frontend_sections/dashboards/widgets) com o rótulo *Tags* foram renomeados para maior clareza:
*Tags do item* (para o widget *Visão geral dos dados*), *Tags do cenário* (para o widget *Monitoramento web*);
*Tags do problema* (para os widgets *Gráfico*, *Hosts com problemas*, *Problemas*, *Problemas por severidade* e *Visão geral dos triggers*);
-   O link de ação para edição do conteúdo do mapa, disponível na lista de mapas na seção *Monitoramento* → [*Mapas*](/manual/web_interface/frontend_sections/monitoring/maps), foi renomeado de *Construtor* para *Editar*;
-   Os campos para definir os períodos de armazenamento de histórico e tendências nos formulários de configuração de [item](/manual/config/items/item#configuration) e [protótipo de item](/manual/discovery/low_level_discovery/item_prototypes) foram renomeados;
-   No formulário de [configuração](/manual/web_interface/frontend_sections/dashboards/widgets/top_hosts#configuration) do widget *Hosts principais*, os campos *Coluna de ordenação* e *Contagem de hosts* foram renomeados para *Ordenar por* e *Limite de hosts* para descrever melhor suas funções.
-   Na configuração do widget *Gráfico*, o campo da [legenda](/manual/web_interface/frontend_sections/dashboards/widgets/graph#legend) *Exibir min/máx/média* foi renomeado para *Exibir min/média/máx*, e os campos do [conjunto de dados](/manual/web_interface/frontend_sections/dashboards/widgets/graph#data-set) *padrão do host* e *padrão do item* foram renomeados para *padrões do host* e *padrões do item*.
-   Nas configurações do [Perfil do usuário](/manual/web_interface/user_profile#user-profile), a aba *Mensagens* foi renomeada para *Notificações do frontend*, na qual a opção *Mensagens do frontend* também foi renomeada para *Notificações do frontend*.

[comment]: # ({/67bc28d5-0d3d3e8e})

[comment]: # ({ab826ed0-f355ddd7})
#### Diversos

-   Os ícones do menu principal foram atualizados;
-   As mensagens que indicam a ausência de dados ou filtros não definidos (em widgets ou filtros pop-up sem dados para exibir) foram atualizadas.
    Além disso, o rodapé "Exibindo 0 de 0 encontrados" foi removido nos casos em que não há dados para exibir ou quando o filtro (ou o uso da [pesquisa global](/manual/web_interface/global_search#search-results)) não retorna resultados.
-   Os **números de versão** do frontend e do server do Zabbix agora podem ser visualizados na [página de informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix);
-   Todas as ações em que o tipo de mídia é usado agora são exibidas na lista de [tipos de mídia](/manual/web_interface/frontend_sections/alerts/mediatypes) (coluna *Usado em ações*). Anteriormente, as ações em que a opção *Enviar apenas para* [opção](/manual/config/notifications/action/operation#operation-details) na configuração da operação de ação era "Todos" não eram incluídas na coluna *Usado em ações* do tipo de mídia;
-   Uma nova opção de filtro foi adicionada à seção [Últimos dados](/manual/web_interface/frontend_sections/monitoring/latest_data): agora é possível filtrar os items pelo seu estado (suportado/não suportado);
-   Uma nova opção de filtro *Status de reconhecimento* foi adicionada à seção [Problemas](/manual/web_interface/frontend_sections/monitoring/problems): agora é possível filtrar os problemas pelo seu estado (não reconhecido/reconhecido/reconhecido por mim);
-   O botão padrão de fechar janela foi adicionado às janelas pop-up destinadas à configuração e atualização em massa dos elementos e formas do mapa;
-   A configuração das permissões do [grupo de usuários](/manual/config/users_and_usergroups/usergroup) e das tags para filtrar os problemas visualizáveis foi aprimorada.
    Agora é possível selecionar vários grupos de host/template de uma só vez para atribuir as mesmas permissões a eles.
-   [Adiar](/manual/web_interface/user_profile/global_notifications#global-messages-displayed) notificações globais em um navegador agora irá adiá-las em todos os navegadores/dispositivos onde o usuário estiver logado.
-   O parâmetro *Substituir host* no widget [*Valor do item*](/manual/web_interface/frontend_sections/dashboards/widgets/item_value#configuration) foi movido antes da seção *Configuração avançada* para melhor usabilidade.

[comment]: # ({/ab826ed0-f355ddd7})

[comment]: # ({ddb0683d-fce9e0aa})
## Plugins

[comment]: # ({/ddb0683d-fce9e0aa})

[comment]: # ({5dcd021a-dcdddb11})
#### Ember+

Um novo plugin para monitoramento direto de Ember+ pelo Zabbix agent 2 foi adicionado.

Para mais informações, consulte:

-   [Leia-me do plugin Ember+](https://git.zabbix.com/projects/AP/repos/ember-plus/browse)
-   [Itens do agent 2](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#ember.get)
-   [Parâmetros do plugin Ember+](/manual/appendix/config/zabbix_agent2_plugins/ember_plus_plugin)
-   [Instalação do agent 2](/manual/concepts/agent2#installation)

[comment]: # ({/5dcd021a-dcdddb11})

[comment]: # ({4701c597-group})
## Instalação

[comment]: # ({/4701c597-group})

[comment]: # ({924abd92-note})
#### Pacotes de instalação separados para derivados do RHEL

[Pacotes de instalação](/manual/installation/install_from_packages/rhel) dedicados estão disponíveis
para as versões 8 e 9 do AlmaLinux, CentOS Stream, Oracle Linux e Rocky Linux. Anteriormente,
pacotes de instalação únicos eram fornecidos para o RHEL e distribuições baseadas no RHEL.
Agora, pacotes separados são usados para o RHEL e cada um de seus derivados mencionados acima
para evitar possíveis problemas de incompatibilidade binária.

[comment]: # ({/924abd92-note})

[comment]: # ({4d03d915-5ce89804})
#### Suporte para ARM64/AArch64

Os pacotes de instalação ARM64/AArch64 agora estão disponíveis para Debian, RHEL 8, 9 e seus derivados, bem como SLES/OpenSUSE Leap 15.

[comment]: # ({/4d03d915-5ce89804})



