[comment]: # ({caf7babb-9778afa5})
# 5 Plugin Modbus

[comment]: # ({/caf7babb-9778afa5})

[comment]: # ({f2cac608-f2cac608})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração
do Modbus para o Zabbix Agent 2 (modbus.conf). Note que:

-   Os valores padrão refletem os padrões do processo, não os valores
    nos arquivos de configuração transportados;
-   O Zabbix suporta apenas arquivos de configuração codificados em UTF-8
    sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários começando com "\#" são suportados apenas no início da linha.

[comment]: # ({/f2cac608-f2cac608})

[comment]: # ({9a82ba83-c69b0a6d})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Modbus.Sessions.<SessionName>.Endpoint|não| | |Endpoint é uma string de conexão composta por um esquema de protocolo, um endereço de host e uma porta ou nome de porta serial e atributos.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.Modbus.Sessions.<SessionName>.SlaveID|não| | |Slave ID de uma sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.<br>Exemplo: `Plugins.Modbus.Sessions.MB1.SlaveID=20`<br>*Nota* que este parâmetro de sessão nomeada é verificado apenas se o valor fornecido no parâmetro slave ID da [chave de item](/manual/config/items/itemtypes/zabbix_agent#modbus) estiver vazio.|
|Plugins.Modbus.Sessions.<SessionName>.Timeout|não| | |Timeout de uma sessão nomeada em segundos.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.<br>Exemplo: `Plugins.Modbus.Sessions.MB1.Timeout=2`|

Se você precisar definir o tempo limite de execução da requisição (quanto tempo esperar para que uma requisição seja concluída antes de encerrá-la),
use o formulário de [configuração do item](/manual/config/items/item#configuration).

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2:
    [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) /
    [Zabbix agent 2
    (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/9a82ba83-c69b0a6d})
