[comment]: # ({c1e59960-db070ecb})
# 1 Monitorar Linux com o agent do Zabbix

[comment]: # ({/c1e59960-db070ecb})

[comment]: # ({d1decc72-92985fd3})
## Introdução

Esta página orienta você nas etapas necessárias para iniciar o monitoramento básico de máquinas Linux com o Zabbix.
As etapas descritas neste tutorial podem ser aplicadas a qualquer sistema operacional baseado em Linux.

[comment]: # ({/d1decc72-92985fd3})

[comment]: # ({4fcfb03d-50d3f021})
**Para quem é este guia**

Este guia foi desenvolvido para novos usuários do Zabbix e contém o conjunto mínimo de etapas necessárias para habilitar o monitoramento básico da sua máquina Linux. Se você procura opções de personalização avançadas ou precisa de uma configuração mais detalhada, consulte a seção [Configuração](/manual/config) do manual do Zabbix.

[comment]: # ({/4fcfb03d-50d3f021})

[comment]: # ({4f3b23f0-4c9eae4f})
**Pré-requisitos**

Antes de prosseguir com este guia, você precisa [baixar e instalar](https://www.zabbix.com/download) o Zabbix server e o Zabbix frontend de acordo com as instruções para o seu sistema operacional.

[comment]: # ({/4f3b23f0-4c9eae4f})

[comment]: # ({b7e398a6-7e39c6ae})
## Instalar o agent Zabbix

O agent Zabbix é o processo responsável pela coleta de dados.

Verifique a versão do seu server Zabbix:

    zabbix_server -V

Instale o agent Zabbix da mesma versão (recomendado) na máquina Linux que você deseja monitorar.
Com base em suas necessidades de monitoramento, pode ser a mesma máquina onde o server Zabbix está instalado ou uma máquina completamente diferente.

Escolha o método de instalação mais adequado:

- Execute como um contêiner Docker - veja a lista de imagens disponíveis no
[repositório Docker do Zabbix](https://hub.docker.com/r/zabbix/zabbix-agent/).

- Instale a partir dos [pacotes](https://www.zabbix.com/download) do Zabbix (disponível para Alma Linux, CentOS, Debian,
Oracle Linux, Raspberry Pi OS, RHEL, Rocky Linux, SUSE Linux Enterprise Server, Ubuntu).

- Compile [a partir do código-fonte](/manual/installation/install).

[comment]: # ({/b7e398a6-7e39c6ae})

[comment]: # ({60dcfcb5-7c299256})
## Configure o Zabbix para monitoramento

O agent do Zabbix pode coletar métricas nos modos ativo ou passivo (simultaneamente).

::: noteclassic
Uma verificação passiva é uma simples solicitação de dados. O server ou proxy do Zabbix solicita alguns dados (por exemplo, carga da CPU) e o agent do Zabbix envia o resultado de volta ao server. As verificações ativas exigem um processamento mais complexo. O agent deve primeiro recuperar do(s) server(s) uma lista de items para processamento independente e, em seguida, enviar os dados em lote de volta.
Veja [Verificações ativas e passivas do agent](/manual/appendix/items/activepassive) para mais informações.
:::

Os templates de monitoramento fornecidos pelo Zabbix geralmente oferecem duas alternativas - um template para agent do Zabbix e um template para agent do Zabbix (ativo). Com a primeira opção, o agent coletará métricas no modo passivo.
Esses templates fornecerão resultados de monitoramento idênticos, mas usando protocolos de comunicação diferentes.

A configuração adicional do Zabbix depende se você seleciona um template para verificações do agent do Zabbix [ativas](#active-checks) ou [passivas](#passive-checks).

[comment]: # ({/60dcfcb5-7c299256})

[comment]: # ({5410a86a-05a855b6})
### Checagens passivas

[comment]: # ({/5410a86a-05a855b6})

[comment]: # ({3dfd4eb0-8c4b8b4b})
#### Zabbix agent

1\. Abra o arquivo de configuração do Agent na máquina onde o Agent está instalado.

    sudo vi /etc/zabbix/zabbix_agentd.conf

2\. Adicione o endereço IP ou o nome DNS do seu Zabbix server ao parâmetro Server.

    Server=192.0.2.22

3\. Reinicie o Zabbix agent.

    systemctl restart zabbix-agent

[comment]: # ({/3dfd4eb0-8c4b8b4b})

[comment]: # ({83e6bf81-eeb16169})
#### Frontend do Zabbix

1\. Faça login no frontend do Zabbix.

2\. [Crie um host](/manual/config/hosts/host) na interface web do Zabbix.

-   No campo *Nome do host*, insira um nome de host (por exemplo, "Servidor Linux").
-   No campo *Templates*, digite ou selecione o template "Linux by Zabbix agent" que será [vinculado](/manual/config/templates/linking) ao host.
-   No campo *Grupos de hosts*, digite ou selecione um grupo de hosts (por exemplo, "Servidores Linux").
-   No parâmetro *Interfaces*, adicione a interface *Agent* e especifique o endereço IP ou nome DNS da máquina Linux onde o agent está instalado.

![](../../../assets/en/manual/guides/linux_host_passive.png){width="600"}

3\. Clique em *Adicionar* para adicionar o host. Este host representará a máquina Linux monitorada.

[comment]: # ({/83e6bf81-eeb16169})

[comment]: # ({4353394a-bccd276a})
### Checagens ativas

[comment]: # ({/4353394a-bccd276a})

[comment]: # ({e11c6455-2174196f})
#### Zabbix agent

1\. Abra o arquivo de configuração do Agent na máquina onde o Agent está instalado.

    sudo vi /etc/zabbix/zabbix_agentd.conf

2\. Adicione o endereço IP ou nome DNS (e porta opcional) do seu Zabbix server ao parâmetro ServerActive. Por exemplo:

    ServerActive=192.0.2.0:10051

O Zabbix agent usará este endereço para se conectar à porta trapper do Zabbix server (padrão: 10051) e solicitar os dados de configuração para verificações ativas.

3\. Defina o parâmetro Hostname, que deve corresponder ao nome do host que será definido no [Zabbix frontend](#zabbix-frontend). No nosso exemplo, é:

    Hostname=Linux server

O valor de Hostname deve corresponder porque, para verificações ativas, o Zabbix agent o utiliza para recuperar a configuração correta do host do server. Especificamente, o Agent inicia uma conexão com o Server e se identifica usando o valor de Hostname. O Server então fornece a configuração de monitoramento para esse host. Se esses valores forem diferentes, o Agent não receberá a configuração apropriada, resultando em métricas ausentes ou problemas de monitoramento.

4\. Reinicie o Zabbix agent.

    systemctl restart zabbix-agent

[comment]: # ({/e11c6455-2174196f})

[comment]: # ({f1e8e914-0ad06d68})
#### Frontend do Zabbix

1\. Faça login no frontend do Zabbix.

2\. [Crie um host](/manual/config/hosts/host) na interface web do Zabbix.

-   No campo *Nome do host*, insira um nome de host (por exemplo, "Linux server") que corresponda ao valor do parâmetro *Hostname* definido anteriormente no arquivo de configuração do Agent.
-   No campo *Templates*, digite ou selecione o template "Linux by Zabbix agent active" que será [vinculado](/manual/config/templates/linking) ao host.
-   No campo *Grupos de hosts*, digite ou selecione um grupo de hosts (por exemplo, "Linux servers").
-   Deixe *Interfaces* indefinido; uma interface não é necessária para checagens ativas porque o Agent inicia a conexão com o server em vez de aguardar uma conexão do server.

![](../../../assets/en/manual/guides/linux_host_active.png){width="600"}

3\. Clique em *Adicionar* para adicionar o host. Este host representará a máquina Linux monitorada.

[comment]: # ({/f1e8e914-0ad06d68})

[comment]: # ({fb812775-3f93d055})
## Visualizar métricas coletadas

Parabéns! Neste ponto, o Zabbix já está monitorando sua máquina Linux.

Para visualizar as métricas coletadas, abra a seção de menu *Monitoramento->Hosts* 
[menu section](/manual/web_interface/frontend_sections/monitoring/hosts) e clique em *Últimos dados* ao lado do host.

![](../../../assets/en/manual/guides/linux_latest_data.png){width="600"}

Esta ação abrirá uma lista de todas as métricas mais recentes coletadas do host do servidor Linux.

![](../../../assets/en/manual/guides/linux_latest_data1.png){width="600"}

[comment]: # ({/fb812775-3f93d055})

[comment]: # ({86f39343-642d128d})
## Configurar alertas de problemas

O Zabbix pode notificá-lo sobre um problema em sua infraestrutura usando uma variedade de métodos.
Este guia fornece etapas de configuração para o envio de alertas por e-mail.

1\. Vá para *Configurações do usuário -> Perfil*, mude para a aba *Mídia* e
[adicione seu e-mail](/manual/quickstart/login#adding-user).

![](../../../assets/en/manual/quickstart/new_media.png){width="600"}

2\. Siga o guia para [Receber notificação de problema](/manual/quickstart/notification).

Da próxima vez que o Zabbix detectar um problema, você deverá receber um alerta por e-mail.

[comment]: # ({/86f39343-642d128d})

[comment]: # ({f9994e8b-655dbd9e})
## Teste sua configuração

No Linux, você pode simular uma alta carga de CPU e, como resultado, receber um alerta de problema executando:

    cat /dev/urandom | md5sum

Pode ser necessário executar vários processos [md5sum](https://en.wikipedia.org/wiki/Md5sum) para que a carga da CPU ultrapasse o limite.

Quando o Zabbix detectar o problema, ele aparecerá na seção Monitoramento->Problemas.

![](../../../assets/en/manual/guides/linux_problem.png){width="600"}

Se os alertas estiverem [configurados](#set-up-problem-alerts), você também receberá a notificação do problema.

[comment]: # ({/f9994e8b-655dbd9e})

[comment]: # ({6050eff3-f1a71ba4})
**Veja também:**

- [Criando um item](/manual/config/items/item) - 
como começar a monitorar métricas adicionais (monitoramento personalizado sem templates).
- [Itens do Zabbix agent](/manual/config/items/itemtypes/zabbix_agent), 
[Itens do Zabbix agent para Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys) - 
lista completa de métricas que você pode monitorar usando o Zabbix agent no Windows.
- [Escalonamentos de problemas](/manual/config/notifications/action/escalations) - como criar cenários de alerta em várias etapas 
(por exemplo, primeiro enviar mensagem para o administrador do sistema, depois, se o problema não for resolvido em 45 minutos, 
enviar mensagem para o gerente do data center).
- [Instalação a partir de pacotes](/manual/installation/install_from_packages) - como instalar os componentes do Zabbix usando pacotes oficiais RPM e DEB para várias distribuições Linux, garantindo acesso aos recursos mais recentes e correções de bugs.

[comment]: # ({/6050eff3-f1a71ba4})
