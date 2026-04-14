[comment]: # ({03db8ab8-50528bfc})
# zabbix\_js

Seção: Comandos do Usuário (1)\
Atualizado em: 2022-01-06\
[Índice](#index) [Retornar ao conteúdo principal](/manpages)

------------------------------------------------------------------------

[ ]{#lbAB}

[comment]: # ({/03db8ab8-50528bfc})

[comment]: # ({42249a0d-42249a0d})
## NOME

zabbix\_js - Utilitário Zabbix JS [ ]{#lbAC}

[comment]: # ({/42249a0d-42249a0d})

[comment]: # ({8c5d99cc-8c5d99cc})
## SINOPSE

**zabbix\_js -s** *arquivo-script* **-p** *param-entrada* \[**-l**
*log-level*\] \[**-t** *timeout*\]\
**zabbix\_js -s** *arquivo-script* **-i** *arquivo-entrada* \[**-l**
*log-level*\] \[**-t** *timeout*\]\
**zabbix\_js -h**\
**zabbix\_js -V** [ ]{#lbAD}

[comment]: # ({/8c5d99cc-8c5d99cc})

[comment]: # ({05c31d89-b7046c11})
## DESCRIÇÃO

**zabbix\_js** é um utilitário de linha de comando que pode ser usado para teste de scripts incorporados. [ ]{#lbAE}

[comment]: # ({/05c31d89-b7046c11})

[comment]: # ({217be897-02064894})
## OPÇÕES

**-s**, **--script** *script-file*  
Especifica o nome do arquivo do script a ser executado.
Se '-' for especificado como nome do arquivo, o script será lido da entrada padrão (stdin).

**-p**, **--param** *input-param*  
Especifica o parâmetro de entrada.

**-i**, **--input** *input-file*  
Especifica o nome do arquivo do parâmetro de entrada.
Se '-' for especificado como nome do arquivo, a entrada será lida da entrada padrão (stdin).

**-w**, **--webdriver** *url*  
Especifica a URL do webdriver.

**-l**, **--loglevel** *log-level*  
Especifica o nível de log.

**-t**, **--timeout** *timeout*  
Especifica o tempo limite em segundos.
Intervalo válido: 1\-600 segundos (padrão: 10)

**-h**, **--help**  
Exibe esta ajuda e sai.

**-V**, **--version**  
Exibe informações da versão e sai.

[ ]{#lbAF}

[comment]: # ({/217be897-02064894})

[comment]: # ({74bea5ed-74bea5ed})
## EXEMPLOS

**zabbix\_js -s arquivo-script.js -p exeamplo** [ ]{#lbAG}

[comment]: # ({/74bea5ed-74bea5ed})

[comment]: # ({f909573a-f909573a})
## VEJA TAMBÉM

Documentação <https://www.zabbix.com/manuals>

**[zabbix\_agent2](zabbix_agent2)**(8),
**[zabbix\_agentd](zabbix_agentd)**(8),
**[zabbix\_get](zabbix_get)**(1), **[zabbix\_proxy](zabbix_proxy)**(8),
**[zabbix\_sender](zabbix_sender)**(1),
**[zabbix\_server](zabbix_server)**(8)

------------------------------------------------------------------------

[ ]{#index}

[comment]: # ({/f909573a-f909573a})

[comment]: # ({b43e383d-af76d2f6})
## Índice

[NOME](#lbAB)  

[SINOPSE](#lbAC)  

[DESCRIÇÃO](#lbAD)  

[OPÇÕES](#lbAE)  

[EXEMPLOS](#lbAF)  

[VEJA TAMBÉM](#lbAG)  

------------------------------------------------------------------------

[comment]: # ({/b43e383d-af76d2f6})
