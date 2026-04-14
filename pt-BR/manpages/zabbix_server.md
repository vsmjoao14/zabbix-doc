[comment]: # ({5109cbf5-fdbd84bb})
# zabbix\_server

Seção: Comandos de Manutenção (8)\
Atualizado: 2020-09-04\
[Índice](#index) [Retornar ao conteúdo principal](/manpages)

------------------------------------------------------------------------

[ ]{#lbAB}

[comment]: # ({/5109cbf5-fdbd84bb})

[comment]: # ({1090a00e-1090a00e})
## NOME

zabbix\_sender - servidor Zabbix.  [ ]{#lbAC}

[comment]: # ({/1090a00e-1090a00e})

[comment]: # ({efe335ab-2a5507db})
## SINOPSE

**zabbix\_server** \[**-c** *arquivo-config*\]\
**zabbix\_server** \[**-c** *arquivo-config*\] **-R** *runtime-option*\
**zabbix\_server** \[**-c** *arquivo-config*\] **-T**\
**zabbix\_server -h**\
**zabbix\_server -V** [ ]{#lbAD}

[comment]: # ({/efe335ab-2a5507db})

[comment]: # ({f39aa640-f39aa640})
## DESCRIÇÃO

**zabbix\_server** é o daemon principal do software Zabbix. [ ]{#lbAE}

[comment]: # ({/f39aa640-f39aa640})

[comment]: # ({4a33d6ce-455125db})
## OPÇÕES

**-c**, **--config** *arquivo-config*  
Use o *arquivo-config* alternativo em vez do padrão.

**-f**, **--foreground**  
Execute o servidor Zabbix em primeiro plano.

**-R**, **--runtime-control** *runtime-option*  
Execute funções administrativas de acordo com a opção de tempo de execução *runtime-option*.

[ ]{#lbAF}

[comment]: # ({/4a33d6ce-455125db})

[comment]: # ({5f25d96e-d7d7f728})
##### CONTROLE DE EXECUÇÃO  
Opções de controle de execução:
  
**config\_cache\_reload**  
Recarrega o cache de configuração. Ignorado se o cache estiver sendo carregado no momento.
O arquivo de configuração padrão (a menos que a opção **-c** seja especificada) será
usado para localizar o arquivo PID e o sinal será enviado ao processo listado no arquivo
PID.

**snmp\_cache\_reload**  
Recarrega o cache SNMP, limpa as propriedades SNMP (tempo do mecanismo, inicializações do mecanismo, ID do mecanismo, credenciais) para todos os hosts.

**housekeeper\_execute**  
Executa o housekeeper. Ignorado se o housekeeper estiver sendo executado no momento.

**trigger_housekeeper\_execute**  
Executa o housekeeper de trigger (remove problemas de triggers excluídos). Ignorado se o housekeeper de trigger para serviços estiver sendo executado no momento.
  
**diaginfo**\[=*section*\]  
Registra informações internas de diagnóstico da seção especificada. A seção
pode ser *historycache*, *preprocessing*, *alerting*, *lld*, *valuecache*, *locks* e *connector*.
Por padrão, as informações de diagnóstico de todas as seções são registradas.

**ha_status**  
Registra o status do cluster de alta disponibilidade (HA).

[comment]: # ({/5f25d96e-d7d7f728})

[comment]: # ({42778f37-800a1525})

**ha\_remove\_node**\[=*alvo*\]  
Remove o nó de alta disponibilidade (HA) especificado pelo seu nome ou ID.
Note que nós ativos ou em espera não podem ser removidos.

**ha\_set\_failover\_delay**\[=*atraso*\]  
Configura um atraso para falha de alta disponibilidade (HA).
Sufixos de tempo são suportados, p.e. 10s, 1m.

**proxy\_config\_cache\_reload**\[=*alvo*\]
Recarrega cache de configuração de proxy.

**secrets\_reload**  
Recarrega segredos do Vault.

**service\_cache\_reload**  
Recarrega o cache do gerenciador de serviço.

**prof\_enable**\[=*alvo*\]  
Habilita perfilamento.
Afeta todos os processos se um alvo não for especificado.
Perfilamento habilitado fornece detalhes de todos os rwlocks/mutexes por nome de função.

**prof\_disable**\[=*alvo*\]  
Desabilita perfilamento.
Afeta todos os processos se um alvo não for especificado.
  
**log\_level\_increase**\[=*alvo*\]  
Aumenta o nível de log, afeta todos os processos se um alvo não for especificado
  
**log\_level\_decrease**\[=*alvo*\]  
Diminui o nível de log, afeta todos os processos se um alvo não for especificado

[ ]{#lbAG}

[comment]: # ({/42778f37-800a1525})

[comment]: # ({d3af0cdb-858c64d1})
### 


Alvos de controle de nível de log

  
*process-type*  
Todos os processos do tipo especificado (alerter, alert manager, availability manager, browser poller, 
configuration syncer, configuration syncer worker, connector manager, connector worker, discovery manager, escalator, ha manager, history poller, history syncer,
housekeeper, http poller, icmp pinger, internal poller, ipmi manager, ipmi poller,
java poller, odbc poller, poller, agent poller, http agent poller, snmp poller, preprocessing manager,
proxy group manager, proxy poller, self-monitoring, service manager, snmp trapper,
task manager, timer, trapper, unreachable poller, vmware collector)

  
*process-type,N*  
Tipo e número do processo (p.e., poller,3)

  
*pid*  
Identificador do processo, até 65535. Para valores maiores especificar alvo como "process-type,N"


Perfilamento de alvos de controle

  
*process-type*  
Todos os processos do tipo especificado (alerter, alert manager, availability manager, browser poller, 
configuration syncer, configuration syncer worker, connector manager, connector worker, discovery manager, escalator, ha manager, history poller, history syncer,
housekeeper, http poller, icmp pinger, internal poller, ipmi manager, ipmi poller,
java poller, odbc poller, poller, agent poller, http agent poller, snmp poller, preprocessing manager,
proxy group manager, proxy poller, self-monitoring, service manager, snmp trapper,
task manager, timer, trapper, unreachable poller, vmware collector)

  
*process-type,N*  
Tipo e número do processo (p.e., history syncer,1)

  
*pid*  
Identificador do processo, até 65535. Para valores maiores especificar alvo como "process-type,N"

  
*scope*  
Escopo de perfilamento (rwlock, mutex, processing) pode ser usado com tipo de processo (p.e., history syncer,1,processing)


[ ]{#lbAH}

[comment]: # ({/d3af0cdb-858c64d1})

[comment]: # ({00ee0d1e-00ee0d1e})
## ARQUIVOS

*/usr/local/etc/zabbix\_server.conf*.  
Localização padrão do arquivo de configuração do Zabbix Server (se não for modificado
durante a compilação).

[ ]{#lbAI}

[comment]: # ({/00ee0d1e-00ee0d1e})

[comment]: # ({d095490c-d095490c})
## VEJA TAMBÉM

Documentação <https://www.zabbix.com/manuals>

**[zabbix\_agentd](zabbix_agentd)**(8),
**[zabbix\_get](zabbix_get)**(1), **[zabbix\_proxy](zabbix_proxy)**(8),
**[zabbix\_sender](zabbix_sender)**(1), **[zabbix\_js](zabbix_js)**(1),
**[zabbix\_agent2](zabbix_agent2)**(8) [ ]{#lbAJ}

[comment]: # ({/d095490c-d095490c})

[comment]: # ({bc3132a4-b105a0f1})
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

Esse documento foi criado em: 16:12:14 GMT, 04 de setembro de 2020

[comment]: # ({/bc3132a4-b105a0f1})
