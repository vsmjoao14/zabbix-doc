[comment]: # ({48389315-heading})
# 6 Monitorar o tráfego de rede com o Zabbix

[comment]: # ({/48389315-heading})

[comment]: # ({65284d7b-intro})
### Introdução

Esta página orienta você nas etapas necessárias para iniciar o monitoramento básico do tráfego de rede com o Zabbix.

[comment]: # ({/65284d7b-intro})

[comment]: # ({2e768c47-purpose})
**Para quem é este guia**

Este guia foi desenvolvido para novos usuários do Zabbix e contém o conjunto mínimo de etapas necessárias para ativar o monitoramento básico do tráfego de rede.
Se você procura opções de personalização avançadas ou precisa de uma configuração mais detalhada,
consulte a seção [Configuração](/manual/config) do manual do Zabbix.

[comment]: # ({/2e768c47-purpose})

[comment]: # ({59f10947-require})
**Pré-requisitos**

Antes de prosseguir com este guia, você precisa [baixar e instalar](https://www.zabbix.com/download) o Zabbix 
server, o Zabbix frontend e o Zabbix agent de acordo com as instruções para o seu sistema operacional.
Observe que você deve instalar o Zabbix agent na máquina que requer o monitoramento de tráfego.
Esta pode ser a mesma máquina onde o Zabbix server está instalado ou uma máquina diferente.

Este guia fornecerá as instruções para configurar o monitoramento do tráfego de rede da interface *eth0*
em uma máquina separada chamada *Remote host*.

[comment]: # ({/59f10947-require})

[comment]: # ({f8ece309-configure})
### Configurar o Zabbix para monitoramento

O agent do Zabbix pode coletar métricas nos modos ativo ou passivo (simultaneamente).
Veja [Verificações ativas e passivas do agent](/manual/appendix/items/activepassive) para mais informações.
Neste guia, o monitoramento por meio de verificações passivas será descrito.

[comment]: # ({/f8ece309-configure})

[comment]: # ({3ffcf901-agent})
##### Configurando o agent Zabbix

1\. Abra o arquivo de configuração do agent na máquina onde o agent está instalado (por padrão, o caminho é */usr/local/etc/zabbix_agentd.conf*):
 
    sudo vi /usr/local/etc/zabbix_agentd.conf

2\. Adicione o endereço IP ou o nome DNS do seu server Zabbix ao parâmetro *Server*. Por exemplo:

    Server=192.0.2.22

3\. Reinicie o agent Zabbix:

    systemctl restart zabbix-agent

[comment]: # ({/3ffcf901-agent})

[comment]: # ({24c96093-frontend})
##### Frontend do Zabbix

1\. Faça login no frontend do Zabbix.

2\. [Crie um host](/manual/config/hosts/host) na interface web do Zabbix, especificando o endereço IP ou o nome DNS
da máquina na qual o agent está instalado.

![](../../../assets/en/manual/guides/traffic_host.png){width="600"}

[comment]: # ({/24c96093-frontend})

[comment]: # ({9831660c-item})
### Criar items

Siga as instruções em [criando um item](/manual/config/items/item) para adicionar os items para monitoramento de tráfego, a saber:

-   [Tráfego de entrada](/manual/config/items/itemtypes/zabbix_agent#net.if.in)
-   [Tráfego de saída](/manual/config/items/itemtypes/zabbix_agent#net.if.out)
-   [Tráfego total](/manual/config/items/itemtypes/zabbix_agent#net.if.total)

Uma configuração simples para o item de monitoramento de tráfego de entrada seria a seguinte:

![](../../../assets/en/manual/guides/traffic_item.png){width="600"}

Para tornar os dados coletados adequados para uso prático, você pode definir algumas etapas de [pré-processamento](/manual/config/items/preprocessing)
ao criar os items. No caso apresentado, pode ser a multiplicação por 8 (para converter bytes em bits)
e apresentação como alteração por segundo.

![](../../../assets/en/manual/guides/traffic_item_prepr.png){width="600"}

[comment]: # ({/9831660c-item})

[comment]: # ({1ea8f44e-data})
### Visualizar dados coletados

Parabéns! Neste ponto, o Zabbix já está monitorando o tráfego da sua rede.

Para visualizar as métricas coletadas, abra a seção de menu [*Monitoramento → Hosts*](/manual/web_interface/frontend_sections/monitoring/hosts)
e clique em *Últimos dados* na linha do host.

![](../../../assets/en/manual/guides/traffic_latest.png){width="600"}

Você verá os dados de tráfego.

![](../../../assets/en/manual/guides/traffic_graph.png){width="600"}

[comment]: # ({/1ea8f44e-data})

[comment]: # ({69a95af7-graph})
### Visualizar gráficos

Os dados coletados podem ser exibidos como [gráficos](/manual/web_interface/frontend_sections/monitoring/hosts/graphs).
Para visualizá-los, na seção *Últimos dados*, clique em *Gráfico* na linha do item
ou selecione os itens necessários e clique em *Exibir gráfico* abaixo.

![](../../../assets/en/manual/guides/traffic_graph2.png){width="600"}

[comment]: # ({/69a95af7-graph})

[comment]: # ({8fa0173e-trigger})
### Configurar triggers

Você pode definir [triggers](/manual/config/triggers) para detectar tráfego de rede anormal. Veja as instruções sobre
[como configurar um trigger](/manual/config/triggers/trigger) e adicione o trigger sinalizando que
o tráfego total está muito alto, por exemplo:

![](../../../assets/en/manual/guides/traffic_trigger.png){width="600"}

Agora faça o tráfego exceder o limite que você definiu na expressão do trigger
e navegue até *Monitoramento → Problemas* para verificar se o problema está listado lá.

![](../../../assets/en/manual/guides/traffic_problem.png){width="600"}

[comment]: # ({/8fa0173e-trigger})

[comment]: # ({8a627649-problem})
### Configurar alertas de problema

Existem várias maneiras de receber notificações sobre o problema.
O e-mail é a mais popular, siga as instruções para configurar uma
[notificação de problema](/manual/quickstart/notification) por e-mail.
Você também pode escolher outros [tipos de mídia](/manual/config/notifications/media) para serem usados
na entrega da notificação.

[comment]: # ({/8a627649-problem})

[comment]: # ({1f0933d7-further})
**Veja também:**

- [Escalonamentos de problemas](/manual/config/notifications/action/escalations) - como criar cenários de alerta em várias etapas
(por exemplo, primeiro enviar mensagem ao administrador do sistema, depois, se o problema não for resolvido em 45 minutos,
enviar mensagem ao gerente do data center).
- [Reconhecimento de problemas](/manual/acknowledgment) - como indicar que o problema é conhecido,
fazer comentários sobre sua resolução, suprimir ou fechar o problema.
- [Monitorar Linux com Zabbix agent](/manual/guides/monitor_linux) - como iniciar o monitoramento básico
dos itens mais importantes vinculando um template pré-configurado.

[comment]: # ({/1f0933d7-further})
