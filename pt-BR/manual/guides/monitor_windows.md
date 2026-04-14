[comment]: # ({df8dbb26-3fc5b143})
# 2 Monitor Windows with Zabbix agent

[comment]: # ({/df8dbb26-3fc5b143})

[comment]: # ({5a0f005b-fd7b4328})
## Introdução

Esta página orienta você nas etapas necessárias para iniciar o monitoramento básico de máquinas Windows com o Zabbix.

**Para quem é este guia**

Este guia foi desenvolvido para novos usuários do Zabbix e contém o conjunto mínimo de etapas necessárias para habilitar o monitoramento básico da sua máquina Windows.
Se você procura opções de personalização avançadas ou precisa de uma configuração mais detalhada, consulte a seção [Configuração](/manual/config) do manual do Zabbix.

**Pré-requisitos**

Antes de prosseguir com este guia de instalação, você deve [baixar e instalar](https://www.zabbix.com/download) o Zabbix server e o Zabbix frontend de acordo com as instruções para o seu sistema operacional.

[comment]: # ({/5a0f005b-fd7b4328})

[comment]: # ({3e340b44-7cec4ce2})
## Instalar o agent do Zabbix

O agent do Zabbix é o processo responsável pela coleta de dados. Você precisa instalá-lo na máquina Windows que deseja monitorar. Siga as instruções de instalação do agent do Zabbix para [Windows](/installation/install_from_packages/win_msi).

![](../../../assets/en/manual/installation/install_from_packages/msi0_b.png)

[comment]: # ({/3e340b44-7cec4ce2})

[comment]: # ({541ea782-c5ab18d1})
## Configure o Zabbix para monitoramento

O agent do Zabbix pode coletar métricas nos modos ativo ou passivo (simultaneamente).

::: noteclassic
Uma verificação passiva é uma simples solicitação de dados. O server ou proxy do Zabbix solicita alguns dados (por exemplo, carga da CPU) e o agent do Zabbix envia o resultado de volta ao server. As verificações ativas exigem um processamento mais complexo. O agent deve primeiro recuperar do(s) server(s) uma lista de items para processamento independente e, em seguida, enviar os dados em lote de volta. Veja [Verificações ativas e passivas do agent](/manual/appendix/items/activepassive) para mais informações.
:::

Os templates de monitoramento fornecidos pelo Zabbix geralmente oferecem duas alternativas - um template para agent do Zabbix e um template para agent do Zabbix (ativo). Com a primeira opção, o agent coletará métricas no modo passivo. Esses templates fornecerão resultados de monitoramento idênticos, mas usando protocolos de comunicação diferentes.

A configuração adicional do Zabbix depende se você seleciona um template para verificações do agent do Zabbix [ativas](#active-checks) ou [passivas](#passive-checks).

[comment]: # ({/541ea782-c5ab18d1})

[comment]: # ({5410a86a-76c0a12c})
### Checagens passivas

[comment]: # ({/5410a86a-76c0a12c})

[comment]: # ({f91957b4-854b1e0b})

#### Zabbix frontend

1\. Log into Zabbix frontend.

2\. [Create a host](/manual/config/hosts/host) in Zabbix web interface. 

This host will represent your Windows machine. 

3\. In the *Interfaces* parameter, add *Agent* interface and specify the IP 
address or DNS name of the Windows machine where the agent is installed. 

4\. In the *Templates* parameter, type or select *Windows by Zabbix agent*. 

![](../../../assets/en/manual/guides/win_host_passive.png){width="600"}

[comment]: # ({/f91957b4-854b1e0b})

[comment]: # ({433cef4b-17dcee1f})
#### Zabbix agent

For passive checks Zabbix agent needs to know the IP address or DNS name of Zabbix server. If you 
have provided correct information during the agent installation, the configuration file is already updated. Otherwise, you 
need to manually specify it. Go to the `C:\Program files\Zabbix Agent` folder, open the file 
*zabbix_agentd.conf* and add the IP/DNS of your Zabbix server to the *Server* parameter.

Example:

    Server=192.0.2.22

[comment]: # ({/433cef4b-17dcee1f})

[comment]: # ({4353394a-287beca2})
### Checagens ativas

[comment]: # ({/4353394a-287beca2})

[comment]: # ({5fa75beb-9d58b1d3})
#### Frontend do Zabbix

1\. Faça login no frontend do Zabbix.

2\. [Crie um host](/manual/config/hosts/host) na interface web do Zabbix.

Este host representará sua máquina Windows.

3\. No parâmetro *Templates*, digite ou selecione *Windows by Zabbix agent active*.

![](../../../assets/en/manual/guides/win_host_active.png){width="600"}

[comment]: # ({/5fa75beb-9d58b1d3})

[comment]: # ({e4e86416-ec395430})
#### Zabbix agent

In the `C:\Program files\Zabbix Agent` folder open the file *zabbix_agentd.conf* and add:

- The name of the host you created in Zabbix web interface to the *Hostname* parameter.
- The IP address or DNS name of your Zabbix server machine to the *ServerActive* parameter (might be prefilled if you have provided it during Zabbix agent setup).

Example:
  
    ServerActive= 192.0.2.22
    Hostname=Windows workstation

[comment]: # ({/e4e86416-ec395430})

[comment]: # ({7ed12346-2bb9a9d4})
## Visualizar métricas coletadas

Parabéns! Neste ponto, o Zabbix já está monitorando sua máquina Windows.

Para visualizar as métricas coletadas, abra a seção de menu *Monitoramento->Hosts* 
[menu section](/manual/web_interface/frontend_sections/monitoring/hosts) e clique em 
*Últimos dados* ao lado do host.

![](../../../assets/en/manual/guides/win_latest_data.png){width="600"}

[comment]: # ({/7ed12346-2bb9a9d4})

[comment]: # ({1626a19b-eaf2b29b})
## Configurar alertas de problemas

O Zabbix pode notificá-lo sobre um problema em sua infraestrutura usando uma variedade de métodos. Este guia fornece 
etapas de configuração para o envio de alertas por e-mail.

1\. Vá para *Configurações do usuário -> Perfil*, alterne para a guia *Mídia* e [adicione seu e-mail](/manual/quickstart/login#adding-user).

![](../../../assets/en/manual/quickstart/new_media.png){width="600"}

2\. Siga o guia para [Receber notificação de problema](/manual/quickstart/notification).

Da próxima vez que o Zabbix detectar um problema, você deverá receber um alerta por e-mail.

:::notetip
No Windows, você pode usar o utilitário [CpuStres](https://docs.microsoft.com/en-us/sysinternals/downloads/cpustres) para simular 
alta carga de CPU e, como resultado, receber um alerta de problema.
:::

**Veja também:**

- [Criando um item](/manual/config/items/item) - como começar a monitorar métricas adicionais (monitoramento personalizado sem templates).
- [Itens do Zabbix agent](/manual/config/items/itemtypes/zabbix_agent), [Itens do Zabbix agent para Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys) - lista completa de métricas que você pode monitorar usando o Zabbix agent no Windows.
- [Escalonamentos de problemas](/manual/config/notifications/action/escalations) - como criar cenários de alerta em várias etapas (por exemplo, primeiro enviar mensagem para o administrador do sistema, depois, se um problema não for resolvido em 45 minutos, enviar mensagem para o gerente do data center).

[comment]: # ({/1626a19b-eaf2b29b})
