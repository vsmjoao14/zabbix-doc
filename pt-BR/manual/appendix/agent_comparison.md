[comment]: # ({044cc9f7-28165f87})
# 15 Comparação entre agent e agent 2

Esta seção descreve as diferenças entre o agent Zabbix e o agent 2 Zabbix.

|Parâmetro|agent Zabbix|agent 2 Zabbix|
|--|------|------|
|Linguagem de programação|C|Go com algumas partes em C|
|Daemonização|sim|apenas por systemd (sim no Windows)|
|Extensões suportadas|[Módulos carregáveis](/manual/extensions/loadablemodules) personalizados em C.|[Plugins](/manual/extensions/plugins) personalizados em Go.|
|*Requisitos*|<|<|
|Plataformas suportadas|Linux, IBM AIX, FreeBSD, NetBSD, OpenBSD, HP-UX, Mac OS X, Solaris: 9, 10, 11, Windows: todas as versões desktop e server desde XP|Linux, Windows: todas as versões desktop e server, nas quais uma [versão Go suportada](/manual/installation/requirements#agent-2) pode ser instalada.|
|Bibliotecas de criptografia suportadas|GnuTLS 3.1.18 e mais recentes<br>OpenSSL 1.0.1, 1.0.2, 1.1.0, 1.1.1, 3.0.x<br>LibreSSL - testado com as versões 2.7.4, 2.8.2 (certas limitações se aplicam, veja a página [Criptografia](/manual/encryption#compiling_zabbix_with_encryption_support) para detalhes).|Linux: OpenSSL 1.0.1 e posteriores.<br>MS Windows: OpenSSL 1.1.1 ou posterior.<br>A biblioteca OpenSSL deve ter suporte a PSK habilitado. LibreSSL não é suportado.|
|*Monitoramento de processos*|<|<|
|Processos|Um processo de checagem ativa separado para cada registro de server/proxy.|Processo único com threads criadas automaticamente.<br>O número máximo de threads é determinado pela variável de ambiente GOMAXPROCS.|
|Métricas|**UNIX**: veja uma lista de [items](/manual/config/items/itemtypes/zabbix_agent) suportados.<br><br>**Windows**: veja uma lista de [items](/manual/config/items/itemtypes/zabbix_agent/win_keys) adicionais específicos do Windows.|**UNIX**: Todas as métricas suportadas pelo agent Zabbix.<br>Adicionalmente, o agent 2 fornece solução de monitoramento nativa do Zabbix para: Docker, Memcached, MySQL, PostgreSQL, Redis, systemd e outros alvos de monitoramento - veja uma lista completa de [items](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2) específicos do agent 2.<br><br>**Windows**: Todas as métricas suportadas pelo agent Zabbix, e também checagens net.tcp.service\* de HTTPS, LDAP.<br>Adicionalmente, o agent 2 fornece solução de monitoramento nativa do Zabbix para: PostgreSQL, Redis.|
|Concorrência|Checagens ativas para um único server são executadas sequencialmente.|Checagens de diferentes plugins ou múltiplas checagens dentro de um plugin podem ser executadas concorrentemente.|
|Traps de terceiros|não|sim|
|*Recursos adicionais*|<|<|
|Armazenamento persistente|não|sim|
|Arquivos persistentes para métricas log\*\[\]|sim (apenas em Unix)|não|
|Upload de dados de log|Pode ser realizado durante a coleta de logs para liberar o buffer.|A coleta de logs é interrompida quando o buffer está cheio, portanto o parâmetro [BufferSize](/manual/appendix/config/zabbix_agent2) deve ser pelo menos MaxLinesPerSecond x 2.|
|Altera o usuário em tempo de execução|sim (apenas em sistemas tipo Unix)|não (controlado pelo systemd)|
|Ciphersuites configuráveis pelo usuário|sim|não|

**Veja também:**

-   *Descrição dos processos do Zabbix*: [agent Zabbix](/manual/concepts/agent), [agent 2 Zabbix](/manual/concepts/agent2)
-   *Parâmetros de configuração*: agent Zabbix [UNIX](/manual/appendix/config/zabbix_agentd) / [Windows](/manual/appendix/config/zabbix_agentd_win), agent 2 Zabbix [UNIX](/manual/appendix/config/zabbix_agent2) / [Windows](/manual/appendix/config/zabbix_agent2_win)

[comment]: # ({/044cc9f7-28165f87})
