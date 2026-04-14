[comment]: # ({eb3eba33-e0cabf53})
# zabbix\_proxy

Seção: Comandos de Manutenção (8)\
Atualizado em: 2020-09-04\
[Índice](#index) [Retornar ao Sumário](/manpages)

------------------------------------------------------------------------

[ ]{#lbAB}

[comment]: # ({/eb3eba33-e0cabf53})

[comment]: # ({c7ba44c5-c7ba44c5})
## NOME

zabbix\_proxy - Zabbix proxy daemon [ ]{#lbAC}

[comment]: # ({/c7ba44c5-c7ba44c5})

[comment]: # ({e1c967c3-6590818d})
## SINOPSE

**zabbix\_proxy** \[**-c** *arquivo-configuracao*\]\
**zabbix\_proxy** \[**-c** *arquivo-configuracao*\] **-R** *opcao-runtime*\
**zabbix\_proxy** \[**-c** *arquivo-configuracao*\] **-T**\
**zabbix\_proxy -h**\
**zabbix\_proxy -V** [ ]{#lbAD}

[comment]: # ({/e1c967c3-6590818d})

[comment]: # ({5c6b9587-5c6b9587})
## DESCRIÇÃO

**zabbix\_proxy** é um daemon que coleta dados de monitoramento de dispositivos e os envia para o Servidor zabbix. [ ]{#lbAE}

[comment]: # ({/5c6b9587-5c6b9587})

[comment]: # ({daee5c55-daee5c55})
## OPÇÕES

**-c**, **--config** *config-file*.    
Use o *config-file* alternativo em vez do padrão.

**-f**, **--foreground**.  
Execute o Zabbix proxy em primeiro plano

**-R**, **--runtime-control** *runtime-option*.  
Execute  funções administrativas de acordo com o *runtime-option*.

[ ]{#lbAF}

[comment]: # ({/daee5c55-daee5c55})

[comment]: # ({3c923239-045894c6})
### 

  
Opções de controle em tempo de execução

  
**config\_cache\_reload**  
Recarregar o cache de configuração. Ignorado se o cache estiver sendo carregado no momento.
O proxy ativo do Zabbix se conectará ao servidor Zabbix e solicitará
os dados de configuração. O arquivo de configuração padrão (a menos que a opção **-c** seja
especificada) será usado para encontrar o arquivo PID e o sinal será enviado para o
processo listado no arquivo PID.

  
**snmp\_cache\_reload**  
Recarregar o cache SNMP.

  
**housekeeper\_execute**  
Executar o housekeeper. Ignorado se o housekeeper estiver sendo executado no momento.

  
**diaginfo**\[=*section*\]  
Registrar informações de diagnóstico interno da seção especificada. A seção
pode ser *historycache*, *preprocessing*, *locks*. Por padrão, as informações de diagnóstico
de todas as seções são registradas.

  
**log\_level\_increase**\[=*target*\]  
Aumentar o nível de log, afeta todos os processos se o destino não for especificado.

  
**log\_level\_decrease**\[=*target*\]  
Diminuir o nível de log, afeta todos os processos se o destino não for especificado.

[ ]{#lbAG}

[comment]: # ({/3c923239-045894c6})

[comment]: # ({3e8bded4-b863520e})
### 

  
Alvos de controle do nível de log

  
*process-type*  
Todos os processos do tipo especificado (availability manager, browser poller, configuration syncer, data sender, discovery manager, history syncer, housekeeper, http poller, icmp pinger, ipmi manager, ipmi poller, java poller, odbc poller, poller, agent poller, http agent poller, snmp poller, preprocessing manager, self-monitoring, snmp trapper, task manager, trapper, unreachable poller, vmware collector)

  
*process-type,N*  
Tipo de processo e número (por exemplo, poller,3)

  
*pid*  
Identificador do processo, até 65535. Para valores maiores, especifique o alvo como
"process-type,N"


Alvos de controle de profiling

  
*process-type*  
Todos os processos do tipo especificado (configuration syncer, data sender, discovery manager, history syncer, housekeeper, http poller, preprocessing manager, icmp pinger, ipmi manager, ipmi poller, java poller, poller, agent poller, http agent poller, snmp poller, self-monitoring, snmp trapper, task manager, trapper, unreachable poller, vmware collector, history poller, availability manager, odbc poller)

  
*process-type,N*  
Tipo de processo e número (por exemplo, history syncer,1)

  
*pid*  
Identificador do processo, até 65535. Para valores maiores, especifique o alvo como
"process-type,N"

  
*scope*  
O escopo de profiling (rwlock, mutex, processing) pode ser usado com o tipo de processo (por exemplo, history syncer,1,processing)


**-T**, **--test-config**  
Valida o arquivo de configuração e sai.

**-h**, **--help**  
Exibe esta ajuda e sai.

**-V**, **--version**  
Exibe informações da versão e sai.

[ ]{#lbAH}

[comment]: # ({/3e8bded4-b863520e})

[comment]: # ({583a1725-583a1725})
## ARQUIVOS

*/usr/local/etc/zabbix\_proxy.conf*
Local padrão para o arquivo de configuração do proxy Zabbix (se não modificado em tempo de compilação).

[ ]{#lbAI}

[comment]: # ({/583a1725-583a1725})

[comment]: # ({41feb9bb-41feb9bb})
## VEJA TAMBÉM

Documentação <https://www.zabbix.com/manuals>

**[zabbix\_agentd](zabbix_agentd)**(8),
**[zabbix\_get](zabbix_get)**(1),
**[zabbix\_sender](zabbix_sender)**(1),
**[zabbix\_server](zabbix_server)**(8), **[zabbix\_js](zabbix_js)**(1),
**[zabbix\_agent2](zabbix_agent2)**(8) [ ]{#lbAJ}

[comment]: # ({/41feb9bb-41feb9bb})

[comment]: # ({454812dd-9f3a9d2a})
## Índice

[NOME](#lbAB)

[SINOPSE](#lbAC)

[DESCRIÇÃO](#lbAD)

[OPÇÕES](#lbAE)

[](#lbAF)

[](#lbAG)

  

[ARQUIVOS](#lbAH)

[VEJA TAMBÉM](#lbAI)

[AUTOR](#lbAJ)

------------------------------------------------------------------------

[comment]: # ({/454812dd-9f3a9d2a})
