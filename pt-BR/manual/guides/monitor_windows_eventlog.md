[comment]: # ({f5f86322-e03ef403})
# 11 Monitorar o log de eventos do Windows usando verificações ativas

[comment]: # ({/f5f86322-e03ef403})

[comment]: # ({8db5cba7-9c880c53})
#### Introdução

Este guia explica como monitorar logs de eventos do Windows com o Zabbix usando verificações ativas. Com as chaves de item específicas do Windows do Zabbix, você pode coletar e analisar eventos críticos (como tentativas de login falhas, erros do sistema, etc.) em tempo real.

**Para quem é este guia**

Este guia é destinado a novos usuários do Zabbix e administradores de rede que desejam monitorar logs de eventos do Windows. Para opções avançadas de configuração, consulte a documentação de [chaves de item específicas do Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys#windows-specific-items).

**Pré-requisitos**

Antes de prosseguir com este guia, você precisa [baixar e instalar](https://www.zabbix.com/download) o Zabbix server e o Zabbix frontend de acordo com as instruções para o seu sistema operacional. Você também precisa do Zabbix agent [baixado e instalado](https://www.zabbix.com/download_agents) na máquina Windows que deseja monitorar.

[comment]: # ({/8db5cba7-9c880c53})

[comment]: # ({369d3299-320398a9})
#### Configure o agent Zabbix para monitoramento do log de eventos do Windows

1\. Abra o arquivo `zabbix_agentd.conf` (caminho padrão `C:\Program Files\Zabbix Agent\zabbix_agentd.conf`) no seu host Windows e certifique-se de que o parâmetro [ServerActive](/manual/appendix/config/zabbix_agentd_win#serveractive) está definido para o endereço IP do seu server Zabbix, e que o parâmetro [Hostname](/manual/appendix/config/zabbix_agentd_win#hostname) corresponde ao nome do host que será definido no [frontend Zabbix](#configure-zabbix-frontend). Isso permite que o agent solicite verificações ativas para seu host e a partir do server Zabbix especificado. Por exemplo:
   
```ini
ServerActive=192.0.2.0
Hostname=MyWindowsHost
```

2\. Reinicie o serviço do agent Zabbix para aplicar as alterações:

```bash
net stop "Zabbix Agent" && net start "Zabbix Agent"
```

3\. Verifique se o host Windows está em execução:

-   Certifique-se de que o serviço do agent Zabbix está em execução no host Windows.
-   Verifique se o host Windows pode se conectar ao server Zabbix na porta 10051. Para testar a conectividade a partir do host Windows, abra o PowerShell e execute o seguinte comando:

```powershell
Test-NetConnection -ComputerName <Zabbix-server-IP> -Port 10051
```

[comment]: # ({/369d3299-320398a9})

[comment]: # ({f513db56-25228513})
#### Configure o frontend do Zabbix

1\. Navegue até *Coleta de dados > Hosts* e [crie um host](/manual/config/hosts/host):

-   No campo *Nome do host*, insira um nome de host (por exemplo, "MeuHostWindows").
-   No campo *Grupos de hosts*, digite ou selecione um grupo de hosts (por exemplo, "Monitoramento de log de eventos").
-   Pressione *Adicionar* para salvar o host configurado.

::: noteclassic
No campo *Templates* você pode adicionar o template "Windows by Zabbix agent active" para ajudar na solução de problemas, observando se outros itens ativos no mesmo host estão sendo atualizados.
:::

![](../../../assets/en/manual/guides/eventlog_host.png){width="600"}

2\. Crie um novo item com os seguintes parâmetros:

-  No campo *Nome*, insira um nome descritivo para o item (por exemplo, "Log de segurança: eventos de falha de logon").
-  No menu suspenso *Tipo*, selecione "Zabbix agent (active)" (obrigatório para monitoramento de log de eventos).
-  No campo *Chave*, utilize a chave de item [eventlog](/manual/config/items/itemtypes/zabbix_agent/win_keys#eventlog). Por exemplo, para monitorar tentativas de logon com falha (ID do evento: 4625) no log de Segurança e ignorar entradas mais antigas que a última verificação do item (usando o parâmetro `skip`), insira a seguinte chave de item: `eventlog[Security,,,,4625,,skip]`
-  No menu suspenso *Tipo de informação*, selecione "Log".

![](../../../assets/en/manual/guides/eventlog_item.png){width="600"}

3\. Clique em *Adicionar* para salvar o item.

[comment]: # ({/f513db56-25228513})

[comment]: # ({dd0a5b78-a35d4c3a})
#### Teste e visualize as métricas coletadas

Parabéns! O Zabbix agora está configurado para coletar os logs de eventos do Windows.
Para verificar se os logs de eventos estão sendo coletados, você pode testar o item "Security log: failed logon events" saindo da sua conta do Windows e tentando fazer login usando credenciais incorretas.

Em seguida, visualize os logs coletados no frontend do Zabbix:

1\. Navegue até *Monitoramento > Últimos dados* no frontend do Zabbix.

![](../../../assets/en/manual/guides/eventlog_latestdata.png){width="600"}

2\. Filtre pelo seu host "MyWindowsHost" no campo *Nome*.

3\. Clique em *Histórico* para visualizar os valores de log registrados.

![](../../../assets/en/manual/guides/eventlog_history.png){width="600"}

4\. Se os valores de log estiverem ausentes, prossiga para a seção [Solução de problemas](#troubleshooting) deste guia.

[comment]: # ({/dd0a5b78-a35d4c3a})

[comment]: # ({1a15be37-c98bb7b1})
#### Configurar alertas de problema

Este guia fornece etapas básicas de configuração para o envio de alertas por e-mail.

1\. Navegue até Coleta de dados > Hosts para [definir um trigger](/manual/quickstart/trigger#adding-trigger) que será acionado quando o item de log de eventos registrar o padrão desejado. Por exemplo, para capturar tentativas de login com falha no log de Segurança, use a função [find()](/manual/appendix/functions/history#find):

   find(/MyWindowsHost/eventlog[Security,,,,4625,,skip],10m,"like","Logon failed")

2\. Navegue até [*Configurações do usuário > Perfil*](/manual/web_interface/user_profile), alterne para a guia *Mídia* e [adicione seu e-mail](/manual/quickstart/login#adding-user).

![](../../../assets/en/manual/quickstart/new_media.png){width="600"}

3\. Siga o guia para [Receber uma notificação de problema](/manual/quickstart/notification).

Da próxima vez que o Zabbix detectar um problema, você deverá receber um alerta por e-mail.

[comment]: # ({/1a15be37-c98bb7b1})

[comment]: # ({e3501cd1-d7537870})
#### Solução de problemas

Se você encontrar problemas ao coletar ou visualizar logs de eventos do Windows, use as dicas abaixo para identificar e resolver problemas comuns:

1\. No Zabbix server (Linux), liste suas regras do iptables com o seguinte comando:

```bash
sudo iptables -L -n
```

e verifique se há uma regra ACCEPT para a porta TCP 10051.

2\. Certifique-se de que sua chave `eventlog[...]` usa exatamente o nome do log (diferencia maiúsculas de minúsculas), ID do evento, modo (por exemplo, skip) e outros parâmetros exatamente como mostrado nas [chaves de item específicas do Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys#windows-specific-items).

[comment]: # ({/e3501cd1-d7537870})

[comment]: # ({653b68d6-aeb05d60})
**Veja também:**

- [Criando um item](/manual/config/items/item) - saiba como adicionar métricas adicionais.
- [Agent Zabbix no Microsoft Windows](/manual/appendix/install/windows_agent) - instruções detalhadas de instalação.
- [Monitorando Windows com agent Zabbix](/manual/guides/monitor_windows) - um guia abrangente sobre como configurar o monitoramento básico para máquinas Windows usando o agent Zabbix.
- [Chaves de item específicas do Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys) - informações detalhadas sobre as chaves de item específicas do Windows suportadas pelos agents Zabbix, incluindo aquelas para monitoramento de logs de eventos.
- [Monitoramento de arquivos de log](/manual/config/items/itemtypes/log_items) - instruções sobre como configurar o Zabbix para monitoramento centralizado e análise de arquivos de log, aplicável aos logs de eventos do Windows.

[comment]: # ({/653b68d6-aeb05d60})
