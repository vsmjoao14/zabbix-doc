[comment]: # ({288eabdf-96fe60c3})
# 7 Monitorar o tráfego de rede usando verificações ativas

[comment]: # ({/288eabdf-96fe60c3})

[comment]: # ({26424c2e-35265167})
### Introdução

Esta página orienta você nas etapas necessárias para iniciar o monitoramento básico do tráfego de rede com o Zabbix usando verificações ativas.

[comment]: # ({/26424c2e-35265167})

[comment]: # ({f35d8cd1-3ebaa062})
**Para quem é este guia**

Este guia foi desenvolvido para novos usuários do Zabbix e contém o conjunto mínimo de etapas necessárias para habilitar o monitoramento básico do tráfego de rede usando verificações ativas. Se você procura opções de personalização avançadas ou precisa de uma configuração mais avançada, consulte a seção [Configuração](/manual/config) do manual do Zabbix.

[comment]: # ({/f35d8cd1-3ebaa062})

[comment]: # ({59f10947-ebe043bf})
**Pré-requisitos**

Antes de prosseguir com este guia, você precisa [baixar e instalar](https://www.zabbix.com/download) o Zabbix server, o Zabbix frontend e o Zabbix agent de acordo com as instruções para o seu sistema operacional.
Observe que você deve instalar o Zabbix agent na máquina que requer o monitoramento de tráfego.
Esta pode ser a mesma máquina onde o Zabbix server está instalado ou uma máquina diferente.

Este guia fornecerá as instruções para configurar o monitoramento do tráfego de rede da interface *eth0*
em uma máquina separada chamada *Remote host*.

[comment]: # ({/59f10947-ebe043bf})

[comment]: # ({1cf12437-6f3b8d1c})
### Configurar o Zabbix para monitoramento

O agent do Zabbix pode coletar métricas nos modos ativo ou passivo (simultaneamente).
Veja [Verificações ativas e passivas do agent](/manual/appendix/items/activepassive) para mais informações.
Neste guia, o monitoramento por meio de **verificações ativas** será descrito.

[comment]: # ({/1cf12437-6f3b8d1c})

[comment]: # ({a86260da-386adbf2})
##### Configurando o agent Zabbix

1\. Abra o arquivo de configuração do agent na máquina onde o agent está instalado.

Se você estiver usando o agent Zabbix:

    sudo vi /etc/zabbix/zabbix_agentd.conf

Se você estiver usando o agent Zabbix 2:

    sudo vi /etc/zabbix/zabbix_agent2.conf

2\. Adicione o endereço IP ou nome DNS (e porta opcional) do seu server Zabbix ao parâmetro ServerActive. Por exemplo:

    ServerActive=192.0.2.0:10051

O agent Zabbix usará este endereço para se conectar à porta trapper do server Zabbix (padrão: 10051) e solicitar os dados de configuração para verificações ativas.

3\. Defina o parâmetro Hostname, que deve corresponder ao nome do host que será definido no [frontend Zabbix](#zabbix-frontend). No nosso exemplo, é:

    Hostname=Remote host

O valor de Hostname deve corresponder porque, para verificações ativas, o agent Zabbix o utiliza para recuperar a configuração correta do host a partir do server. Especificamente, o Agent inicia uma conexão com o Server e se identifica usando o valor de Hostname. O Server então fornece a configuração de monitoramento para esse host. Se esses valores forem diferentes, o Agent não receberá a configuração apropriada, resultando em métricas ausentes ou problemas de monitoramento.

4\. Reinicie o agent Zabbix.

Se você estiver usando o agent Zabbix:

    systemctl restart zabbix-agent

Se você estiver usando o agent Zabbix 2:

    systemctl restart zabbix-agent2

[comment]: # ({/a86260da-386adbf2})

[comment]: # ({e282b3dc-4d2521af})
##### Frontend do Zabbix

1\. Faça login no frontend do Zabbix.

2\. [Crie um host](/manual/config/hosts/host) na interface web do Zabbix.

-   No campo *Nome do host*, insira um nome de host (por exemplo, "Host remoto") que corresponda ao valor do parâmetro *Hostname* definido anteriormente no arquivo de configuração do agent.
-   No campo *Grupos de hosts*, digite ou selecione um grupo de hosts (por exemplo, "Zabbix servers").
-   Deixe *Interfaces* indefinido; uma interface não é necessária para checagens ativas porque o agent inicia a conexão com o server em vez de aguardar uma conexão do server.

![](../../../assets/en/manual/guides/traffic_host.png){width="600"}

3\. Clique em *Adicionar* para adicionar o host. Este host representará a máquina Linux monitorada.

[comment]: # ({/e282b3dc-4d2521af})

[comment]: # ({526693c8-85ad74ee})
### Criar items

Siga as instruções em [criando um item](/manual/config/items/item) para adicionar os items para monitoramento de tráfego, a saber:

-   [Tráfego de entrada](/manual/config/items/itemtypes/zabbix_agent#net.if.in)
-   [Tráfego de saída](/manual/config/items/itemtypes/zabbix_agent#net.if.out)
-   [Tráfego total](/manual/config/items/itemtypes/zabbix_agent#net.if.total)

Uma configuração simples para o item de monitoramento de tráfego de entrada com uma checagem ativa ficaria assim:

![](../../../assets/en/manual/guides/traffic_item_active.png){width="600"}

Para tornar os dados coletados adequados para uso prático, você pode definir algumas etapas de [pré-processamento](/manual/config/items/preprocessing)
ao criar os items. No caso dado, essas etapas podem ser multiplicação por 8 (para converter bytes em bits)
e apresentação como alteração por segundo.

![](../../../assets/en/manual/guides/traffic_item_prepr.png){width="600"}

[comment]: # ({/526693c8-85ad74ee})

[comment]: # ({b241b246-bff59082})
### Visualizar dados coletados

Parabéns! Neste ponto, o Zabbix já está monitorando o tráfego da sua rede.

Para visualizar as métricas coletadas, abra a seção de menu [*Monitoramento → Hosts*](/manual/web_interface/frontend_sections/monitoring/hosts)
e clique em *Últimos dados* na linha do host.

![](../../../assets/en/manual/guides/traffic_latest.png){width="600"}

Você verá os dados de tráfego.

![](../../../assets/en/manual/guides/traffic_graph_active.png){width="600"}

[comment]: # ({/b241b246-bff59082})

[comment]: # ({fb5788a0-b956ccaa})
**Veja também:**

- [Visualizar gráficos](/manual/guides/monitor_traffic#view-graphs) - como exibir os dados coletados em gráficos.
- [Configurar triggers](/manual/guides/monitor_traffic#configure-triggers) - como configurar triggers para detectar tráfego de rede anormal.
- [Configurar alertas de problemas](/manual/guides/monitor_traffic#set-up-problem-alerts) - como configurar notificações sobre situações de problema.
- [Escalonamento de problemas](/manual/config/notifications/action/escalations) - como criar cenários de alerta em várias etapas
(por exemplo, primeiro enviar mensagem ao administrador do sistema, depois, se o problema não for resolvido em 45 minutos,
enviar mensagem ao gerente do data center).
- [Reconhecimento de problemas](/manual/acknowledgment) - como indicar que o problema é conhecido,
fazer comentários sobre sua resolução, suprimir ou fechar o problema.
- [Monitorar Linux com o agent Zabbix](/manual/guides/monitor_linux) - como iniciar o monitoramento básico
dos itens mais importantes vinculando um template pré-configurado.
- [Instalação a partir de pacotes](/manual/installation/install_from_packages) - como instalar componentes do Zabbix usando pacotes oficiais RPM e DEB para várias distribuições Linux, garantindo acesso aos recursos mais recentes e correções de bugs.

[comment]: # ({/fb5788a0-b956ccaa})
