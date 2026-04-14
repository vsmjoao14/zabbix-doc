[comment]: # ({29f37c12-931d97d5})
# 3 Plugin Ember+

[comment]: # ({/29f37c12-931d97d5})

[comment]: # ({98bcb1f7-38b6ee97})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração do plugin Ember+ Zabbix agent 2 (ember.conf).

O plugin Ember+ é um plugin carregável e está disponível e totalmente descrito no [repositório do plugin Ember+](https://git.zabbix.com/projects/AP/repos/ember-plus/browse).

Este plugin atualmente está disponível apenas para ser compilado a partir do código-fonte (tanto para Unix quanto para Windows).

Observe que:

-   Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos.
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark).
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/98bcb1f7-38b6ee97})

[comment]: # ({500a1356-eaba6cbf})
#### Opções

|Parâmetro|Descrição|
|---------|---------|
|-V --version|Imprime a versão do plugin e informações de licença.|
|-h --help|Imprime informações de ajuda (abreviação).|

[comment]: # ({/500a1356-eaba6cbf})

[comment]: # ({7fef3b30-836e31f8})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.EmberPlus.Default.Uri|não| |tcp://localhost:9998|O URI padrão para conectar. O único esquema suportado é `tcp://`. Um esquema pode ser omitido. Credenciais embutidas serão ignoradas.|
|Plugins.EmberPlus.KeepAlive|não|60-900|300|O tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.EmberPlus.Sessions.<SessionName>.Uri|não| |tcp://localhost:9998|O URI para conectar, para a sessão nomeada. O único esquema suportado é `tcp://`. Um esquema pode ser omitido. Credenciais embutidas serão ignoradas.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.EmberPlus.System.Path|não| | |Caminho para o executável do plugin Ember+.<br>Exemplo de uso: `Plugins.EmberPlus.System.Path=/usr/sbin/zabbix-agent2-plugin/zabbix-agent2-plugin-ember`|
|Plugins.EmberPlus.Timeout|não|1-30|timeout global|A duração, em segundos, para aguardar a resposta de um servidor ao conectar pela primeira vez e em operações subsequentes na sessão.|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2: [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) / [Zabbix agent 2 (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/7fef3b30-836e31f8})
