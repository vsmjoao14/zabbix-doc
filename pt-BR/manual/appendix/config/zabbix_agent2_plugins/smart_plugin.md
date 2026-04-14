[comment]: # ({95145985-88a3dfb2})
# 13 Plugin SMART

[comment]: # ({/95145985-88a3dfb2})

[comment]: # ({65376478-dc0ed23f})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração do plugin SMART do Zabbix agent 2 (smart.conf).

Observe que:

-   Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos;
-   O caminho para o executável `smartctl` deve ser definido adicionando seu diretório à variável de ambiente `PATH` do sistema ou configurando `Plugins.Smart.Path`; isso se aplica tanto ao Linux quanto ao Windows;
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/65376478-dc0ed23f})

[comment]: # ({bb98df6a-4577d3c5})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Smart.Path|não| |smartctl|Caminho para o executável smartctl.|
|Plugins.Smart.Timeout|não|1-30|timeout global|Timeout de execução da requisição (a duração, em segundos, para aguardar a conclusão de uma requisição antes de encerrá-la).|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2:
    [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) /
    [Zabbix agent 2
    (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/bb98df6a-4577d3c5})
