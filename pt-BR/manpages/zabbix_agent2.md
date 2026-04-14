[comment]: # ({d8f864a5-9beb7cfa})
# zabbix\_agent2

Sessão: Comandos de Manutenção (8)\
Atualizado: 2019-01-29\
[Índice](#index) [Retornar ao Conteúdo Principal](/manpages)

------------------------------------------------------------------------

[ ]{#lbAB}

[comment]: # ({/d8f864a5-9beb7cfa})

[comment]: # ({942e0d82-942e0d82})
## NOME

agente\_zabbix2 - Agente Zabbix 2\
\
[ ]{#lbAC}

[comment]: # ({/942e0d82-942e0d82})

[comment]: # ({a5c488a5-5535a811})
## SINOPSE

**zabbix\_agent2** \[**-c** *arquivo-configuração*\]\
**zabbix\_agent2** \[**-c** *arquivo-configuração*\] **-p**\
**zabbix\_agent2** \[**-c** *arquivo-configuração*\] **-t** *chave-item*\
**zabbix\_agent2** \[**-c** *arquivo-configuração*\] **-R** *runtime-option*\
**zabbix\_agent2 -h**\
**zabbix\_agent2 -V**\
\
[ ]{#lbAD}

[comment]: # ({/a5c488a5-5535a811})

[comment]: # ({5b789849-5b789849})
## DESCRIÇÃO

**agente\_zabbix2** é uma aplicação para monitoramento de parâmetros de
vários serviços.\
\
[ ]{#lbAE}

[comment]: # ({/5b789849-5b789849})

[comment]: # ({7197fda6-7197fda6})
## OPÇÕES

**-c**, **--config** *arquivo-configuração* · 
Use um *arquivo-configuração* alternativo em vez do padrão.

**-R**, **--runtime-control** *runtime-option* · 
Executa funções administrativas de acordo com a opção *runtime-option*

[comment]: # ({/7197fda6-7197fda6})

[comment]: # ({c754f1e2-c754f1e2})
### 

 · 

[comment]: # ({/c754f1e2-c754f1e2})

[comment]: # ({720ff77c-c730d427})
#### Opções de controle de tempo de execução (runtime):

  
**userparameter reload**  
Recarrega parâmetros de usuário a partir do arquivo de configuração

  
**loglevel increase**  
Aumenta o nível de log

  
**loglevel decrease**  
Diminui o nível de log

  
**help**  
Listar as opções de controle de tempo de execução disponíveis

  
**metrics** 
Listar as métricas disponíveis

  
**version**  
Exibir a versão


**-p**, **--print**  
Imprime os itens conhecidos e sai. Para cada item, são usados padrões genéricos ou são fornecidos padrões específicos para teste. Esses padrões são listados entre colchetes como parâmetros chave do item. Os valores retornados são colocados entre colchetes e prefixados com o tipo do valor retornado, separados por um caractere de pipe. Para os parâmetros do usuário, o tipo é sempre **t**, pois o agente não pode determinar todos os valores de retorno possíveis. Não é garantido que os itens, exibidos como funcionando, funcionem a partir do servidor Zabbix ou do zabbix\_get ao consultar um agente daemon em execução, pois as permissões ou o ambiente podem ser diferentes. Os tipos de valores retornados são:

  
d  
Número com uma parte decimal.

  
m  
Não suportado. Isso pode ser causado pela consulta de um item que só funciona
no modo ativo, como um item de monitoramento de log ou um item que requer
vários valores coletados. Problemas de permissão ou parâmetros do usuário
incorretos também podem resultar no estado não suportado.

  
s  
Texto. Comprimento máximo não limitado.

  
t  
Texto. O mesmo que **s**.

  
u  
Número inteiro sem sinal.

\

**-t**, **--test** *item-key*  
Testa um único item e sai. Consulte **--print** para obter a descrição da saída.

**-v**, **--verbose**
Habilita saída verbosa no teste de item ou imprime itens conhecidos.

**-T**, **--test-config**
Valida arquivo de configuração e sai.

**-h**, **--help**  
Exibe essa ajuda e sai.

**-V**, **--versão**  
Exibe informações de versão e sai.

[ ]{#lbAG}

[comment]: # ({/720ff77c-c730d427})

[comment]: # ({37997f11-37997f11})
## ARQUIVOS

*/usr/local/etc/zabbix\_agent2.conf*
Local padrão do arquivo de configuração do Zabbix agent 2 (caso não seja alterado
durante a compilação dos fontes).

[ ]{#lbAH}

[comment]: # ({/37997f11-37997f11})

[comment]: # ({ad1bba15-ad1bba15})
## VEJA TAMBÉM

Documentação <https://www.zabbix.com/manuals>

**[zabbix\_agentd](zabbix_agentd)**(8),
**[zabbix\_get](zabbix_get)**(8), **[zabbix\_js](zabbix_js)**(8),
**[zabbix\_proxy](zabbix_proxy)**(8),
**[zabbix\_sender](zabbix_sender)**(8),
**[zabbix\_server](zabbix_server)**(8) [ ]{#lbAI}

[comment]: # ({/ad1bba15-ad1bba15})

[comment]: # ({fdcb7ffe-8d9d9852})
## Índice

[NOME](#lbAB)

[SINOPSE](#lbAC)

[DESCRIÇÃO](#lbAD)

[OPÇÕES](#lbAE)

[](#lbAF)

  

[ARQUIVOS](#lbAG)

[VEJA TAMBÉM](#lbAH)

[AUTOR](#lbAI)

[comment]: # ({/fdcb7ffe-8d9d9852})
