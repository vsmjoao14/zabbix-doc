[comment]: # ({cafabed0-2c290a27})
#zabbix\_agentd

Seção: Comandos de Manutenção (8)\
Atualizado: 29-01-2019\
[Índice](#index) [Retornar ao conteúdo principal](/documentation/5.0/manpages)

-------------------------------------------------- -----------------------

[ ]{#lbAB}

[comment]: # ({/cafabed0-2c290a27})

[comment]: # ({75de926e-75de926e})
## NOME

zabbix\_agentd - Zabbix agent daemon [ ]{#lbAC}

[comment]: # ({/75de926e-75de926e})

[comment]: # ({fc6f9e0c-b8c27067})
## SINOPSE

**zabbix\_agentd** \[**-c** *arquivo-configuração*\]\
**zabbix\_agentd** \[**-c** *arquivo-configuração*\] **-p**\
**zabbix\_agentd** \[**-c** *arquivo-configuração*\] **-t** *chave-item*\
**zabbix\_agentd** \[**-c** *arquivo-configuração*\] **-R** *runtime-option*\
**zabbix\_agentd -h**\
**zabbix\_agentd -V** [ ]{#lbAD}

[comment]: # ({/fc6f9e0c-b8c27067})

[comment]: # ({ecdda52c-ecdda52c})
## DESCRIÇÃO

**zabbix\_agentd** é um daemon para monitoramento de vários parâmetros de um servidor.
[ ]{#lbAE}

[comment]: # ({/ecdda52c-ecdda52c})

[comment]: # ({63567f56-63567f56})
## OPÇÕES

**-c**, **--config** *arquivo-configuração*  
Usar um *arquivo-configuração* alternativo em vez do padrão.

**-f**, **--foreground**  
Execute o agente Zabbix em primeiro plano.

**-R**, **--runtime-control** *runtime-option*  
Desempenhar funções administrativas de acordo com *runtime-option*.

[ ]{#lbAF}

[comment]: # ({/63567f56-63567f56})

[comment]: # ({320124de-5333e0f4})

### 

  
#### Opções de controle de Runtime

  
**userparameter\_reload**
Recarrega os parâmetros de usuário a partir do arquivo de configuração

  
**log\_level\_increase**\[=*target*\]  
Aumenta o nível de detalhamento do log, afetando todos os processos se o alvo não for especificado

  
**log\_level\_decrease**\[=*target*\]  
Diminui o nível de detalhamento do log, afetando todos os processos se o alvo não for especificado

[ ]{#lbAG}

[comment]: # ({/320124de-5333e0f4})

[comment]: # ({cb3eb911-199def5e})
###

 Alvos de controle de nível de log

*process-type*
Todos os processos do tipo especificado (Checagens ativas, coletor, ouvinte) 

*process-type,N*
Tipo de processo e número (p.e., ouvinte,3) 

*pid*
Identificador do processo, até 65535. Para valores maiores especifique o alvo como "process-type,N" 

```{=html}
<!-- -->
```
**-p**,**--print**  
Mostra os itens conhecidos e sai. Para cada item, os padrões genéricos são usados, ou padrões específicos para teste são fornecidos. Esses padrões são listados entre colchetes como parâmetros chave de item. Os valores retornados entre colchetes e prefixados com o tipo do valor retornado, separados pelo caractere pipe (|) . Para parâmetros do usuário o tipo é sempre **t**, pois o agente não pode determinar todos os valores de retorno possíveis. Não é garantido que os itens, exibidos como funcionando, funcionem a partir do servidor Zabbix ou do zabbix\_get ao consultar um agente daemon em execução, pois as permissões ou o ambiente podem ser diferentes. Os tipos de valores retornados são: 

d   
Número com uma parte decimal. 

m
Não suportado. isso pode ser causado pela consulta de um item que funciona apenas no modo ativo, como um item de monitoramento de log ou um item que requer vários valores coletados. Problemas de permissão ou parâmetros de usuário incorretos também podem resultar no estado não suportado. 

s
Texto. Comprimento máximo não limitado. 

t
Texto. Igual a **s**. 

u
Inteiro não assinado. 

**-t**, **--test** *item-key*  
Testa um único item e sai. Consulte **--print** para descrição de saída. 

**-T**, **--test-config**
Valida arquivo de configuração e sai.

**-h**, **--help** 
Mostra esta ajuda e sai. 

**-V**, **--version**
Mostra as informações da versão e sai. 

[ ]{#lbAH}

[comment]: # ({/cb3eb911-199def5e})

[comment]: # ({fcfd4796-fcfd4796})
## ARQUIVOS

*/usr/local/etc/zabbix\_agentd.conf*  
Localização padrão do arquivo de configuração do Zabbix Agent (se não for modificado
durante a compilação).

[ ]{#lbAI}

[comment]: # ({/fcfd4796-fcfd4796})

[comment]: # ({539868a7-539868a7})
## VEJA TAMBÉM

Documentação <https://www.zabbix.com/manuals>

**[zabbix\_agent2](zabbix_agent2)**(8),
**[zabbix\_get](zabbix_get)**(1), **[zabbix\_js](zabbix_js)**(1),
**[zabbix\_proxy](zabbix_proxy)**(8),
**[zabbix\_sender](zabbix_sender)**(1),
**[zabbix\_server](zabbix_server)**(8) [ ]{#lbAJ}

[comment]: # ({/539868a7-539868a7})

[comment]: # ({b1144691-6ea4e50b})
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

[comment]: # ({/b1144691-6ea4e50b})
