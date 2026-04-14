[comment]: # attributes: notoc

[comment]: # ({c5241274-8bf9c5fc})
# 8 Zabbix Java gateway

Se você usar os scripts `startup.sh` e `shutdown.sh` para iniciar o [Zabbix Java gateway](/manual/concepts/java), então você pode especificar os parâmetros de configuração necessários no arquivo `settings.sh`. Os scripts de inicialização e desligamento utilizam o arquivo de configurações e convertem as variáveis de shell (listadas na primeira coluna) em propriedades Java (listadas na segunda coluna).

Se você iniciar o Zabbix Java gateway manualmente executando `java` diretamente, então você deve especificar as propriedades Java correspondentes na linha de comando.

|Variável|Propriedade|Obrigatório|Intervalo|Padrão|Descrição|
|--------|--------|---------|-----|-------|-----------|
|LISTEN\_IP|zabbix.listenIP|não| |0.0.0.0|Endereço IP para escutar.|
|LISTEN\_PORT|zabbix.listenPort|não|1024-32767|10052|Porta para escutar.|
|PID\_FILE|zabbix.pidFile|não| |/tmp/zabbix\_java.pid|Nome do arquivo PID. Se omitido, o Zabbix Java Gateway é iniciado como uma aplicação de console.|
|PROPERTIES\_FILE|zabbix.propertiesFile|não| | |Nome do arquivo de propriedades. Pode ser usado para definir propriedades adicionais usando um formato de chave-valor, de forma que não fiquem visíveis na linha de comando ou para sobrescrever as existentes.<br>Por exemplo: "javax.net.ssl.trustStorePassword=<senha>"|
|START\_POLLERS|zabbix.startPollers|não|1-1000|5|Número de threads de trabalho a serem iniciadas.|
|TIMEOUT|zabbix.timeout|não|1-30|3|Tempo de espera para operações de rede (em segundos).|

::: notewarning
A porta 10052 não é [registrada na IANA](http://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.txt).
:::

[comment]: # ({/c5241274-8bf9c5fc})
