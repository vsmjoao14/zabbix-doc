[comment]: # ({aed74d95-aed74d95})
# 2 Plugin Docker

[comment]: # ({/aed74d95-aed74d95})

[comment]: # ({d38e50a7-d38e50a7})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração
do Docker para o Zabbix Agent 2 (docker.conf). Note que:

-   Os valores padrão refletem os padrões do processo, não os valores
    nos arquivos de configuração transportados;
-   O Zabbix suporta apenas arquivos de configuração codificados em UTF-8
    sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários começando com "\#" são suportados apenas no início da linha.

[comment]: # ({/d38e50a7-d38e50a7})

[comment]: # ({9a495eb5-de9824e9})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Docker.Endpoint|não| |unix:///var/run/docker.sock|Localização do unix-socket do daemon Docker.<br>Deve conter um esquema (apenas `unix://` é suportado).|
|Plugins.Docker.Timeout|não|1-30|timeout global|Timeout de execução da requisição (a duração, em segundos, para aguardar a conclusão de uma requisição antes de encerrá-la).|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2:
    [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) /
    [Zabbix agent 2
    (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/9a495eb5-de9824e9})
