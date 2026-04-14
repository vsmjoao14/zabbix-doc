[comment]: # ({f9458f4e-f9458f4e})
# 4 Proxy

[comment]: # ({/f9458f4e-f9458f4e})

[comment]: # ({598d8afb-05d8de8a})
#### Visão geral

O proxy Zabbix é um processo que pode coletar dados de monitoramento de um ou mais dispositivos monitorados e enviar as informações para o servidor Zabbix, funcionando essencialmente em nome do servidor.
Todos os dados coletados são armazenados localmente em buffer e, em seguida, transferidos para o servidor Zabbix ao qual o proxy pertence.

Implantar um proxy é opcional, mas pode ser muito benéfico para distribuir a carga de um único servidor Zabbix.
Se apenas proxies coletarem dados, o processamento no servidor se torna menos exigente em CPU e I/O de disco.

Um proxy Zabbix é a solução ideal para monitoramento centralizado de locais remotos, filiais e redes sem administradores locais.

O proxy Zabbix requer um banco de dados separado.

::: noteimportant
Observe que os bancos de dados suportados com o proxy Zabbix são SQLite, MySQL e PostgreSQL.
Usar Oracle é por sua conta e risco e pode conter algumas limitações, como, por exemplo, nos [valores de retorno](/manual/discovery/low_level_discovery#overview) das regras de descoberta de baixo nível.
:::

Veja também: [Usando proxies em um ambiente distribuído](/manual/distributed_monitoring/proxies)

[comment]: # ({/598d8afb-05d8de8a})

[comment]: # ({709824a5-709824a5})
#### Executando o proxy

[comment]: # ({/709824a5-709824a5})

[comment]: # ({70fd3646-a0a6c8d1})
##### Se instalado como pacote

O proxy Zabbix é executado como um processo daemon.
O proxy pode ser iniciado executando:

```bash
systemctl start zabbix-proxy
```

Isso funcionará na maioria dos sistemas GNU/Linux.
Em outros sistemas, pode ser necessário executar:

```bash
/etc/init.d/zabbix-proxy start
```

Da mesma forma, para parar/reiniciar/verificar o status do proxy Zabbix, use os seguintes comandos:

```bash
systemctl stop zabbix-proxy
systemctl restart zabbix-proxy
systemctl status zabbix-proxy
```

[comment]: # ({/70fd3646-a0a6c8d1})

[comment]: # ({f3b8b349-0b35181b})
##### Iniciar manualmente

Se o acima não funcionar, você terá que iniciá-lo manualmente.
Encontre o caminho para o binário zabbix\_proxy e execute:

```bash
zabbix_proxy
```

Você pode usar os seguintes parâmetros de linha de comando com o Zabbix proxy:

```bash
-c --config <file>              caminho para o arquivo de configuração
-f --foreground                 executa o Zabbix proxy em primeiro plano
-R --runtime-control <option>   executa funções administrativas
-T --test-config                valida o arquivo de configuração e sai
-h --help                       exibe esta ajuda
-V --version                    exibe o número da versão
```

Exemplos de execução do Zabbix proxy com parâmetros de linha de comando:

```bash
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf
zabbix_proxy --help
zabbix_proxy -V
```

[comment]: # ({/f3b8b349-0b35181b})

[comment]: # ({82409749-ee4dd6f0})
##### Controle em tempo de execução

Opções de controle em tempo de execução:

|Opção|Descrição|Destino|
|--|------|------|
|config\_cache\_reload|Recarrega o cache de configuração. Ignorado se o cache estiver sendo carregado no momento.<br>O proxy Zabbix ativo se conectará ao servidor Zabbix e solicitará os dados de configuração.<br>O proxy Zabbix passivo solicitará os dados de configuração ao servidor Zabbix na próxima vez que o servidor se conectar ao proxy.| |
|diaginfo\[=<**section**>\]|Coleta informações de diagnóstico no arquivo de log do proxy.|**historycache** - estatísticas do cache de histórico<br>**preprocessing** - estatísticas do gerenciador de pré-processamento<br>**locks** - lista de mutexes (fica vazia em sistemas *BSD*)|
|snmp\_cache\_reload|Recarrega o cache SNMP — limpa as propriedades do mecanismo SNMP (engine time, engine boots, engine id, credenciais) para todos os hosts. Use para forçar uma limpeza global do cache ao solucionar problemas SNMP.| |
|housekeeper\_execute|Inicia o procedimento de limpeza. Ignorado se o procedimento de limpeza estiver em andamento.| |
|log\_level\_increase\[=<**target**>\]|Aumenta o nível de log, afeta todos os processos se o destino não for especificado.<br>Não suportado em sistemas *BSD*.|**tipo de processo** - Todos os processos do tipo especificado (por exemplo, poller)<br>Veja todos os [tipos de processos do proxy](#proxy_process_types_and_threads).<br>**tipo de processo,N** - Tipo de processo e número (por exemplo, poller,3)<br>**pid** - Identificador do processo (1 a 65535). Para valores maiores, especifique o destino como 'tipo de processo,N'.|
|log\_level\_decrease\[=<**target**>\]|Diminui o nível de log, afeta todos os processos se o destino não for especificado.<br>Não suportado em sistemas *BSD*.|^|
|prof\_enable\[=<**target**>\]|Habilita o profiling.<br>Afeta todos os processos se o destino não for especificado.<br>O profiling habilitado fornece detalhes de todos os rwlocks/mutexes por nome de função.|**tipo de processo** - Todos os processos do tipo especificado (por exemplo, history syncer)<br>Veja todos os [tipos de processos do proxy](#proxy_process_types_and_threads).<br>**tipo de processo,N** - Tipo de processo e número (por exemplo, history syncer,1)<br>**pid** - Identificador do processo (1 a 65535). Para valores maiores, especifique o destino como 'tipo de processo,N'.<br>**escopo** - `rwlock`, `mutex`, `processing` podem ser usados com o tipo de processo e número (por exemplo, history syncer,1,processing) ou todos os processos do tipo (por exemplo, history syncer,rwlock)|
|prof\_disable\[=<**target**>\]|Desabilita o profiling.<br>Afeta todos os processos se o destino não for especificado.|**tipo de processo** - Todos os processos do tipo especificado (por exemplo, history syncer)<br>Veja todos os [tipos de processos do proxy](#proxy_process_types_and_threads).<br>**tipo de processo,N** - Tipo de processo e número (por exemplo, history syncer,1)<br>**pid** - Identificador do processo (1 a 65535). Para valores maiores, especifique o destino como 'tipo de processo,N'.|

Exemplo de uso do controle em tempo de execução para recarregar o cache de configuração do proxy:

```bash
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R config_cache_reload
```

Exemplos de uso do controle em tempo de execução para coletar informações de diagnóstico:

```bash
# Coletar todas as informações de diagnóstico disponíveis no arquivo de log do proxy:
zabbix_proxy -R diaginfo

# Coletar estatísticas do cache de histórico no arquivo de log do proxy:
zabbix_proxy -R diaginfo=historycache
```

Exemplo de uso do controle em tempo de execução para recarregar o cache SNMP:

```bash
zabbix_proxy -R snmp_cache_reload
```

::: noteimportant
Quando uma interface SNMPv3 é atualizada pela interface web do Zabbix, o Zabbix recarregará automaticamente as novas credenciais SNMPv3 para essa interface na maioria dos casos; use `-R snmp_cache_reload` apenas se a coleta ainda falhar após a alteração das credenciais (por exemplo, devido a inconsistências de engineBoots/engineID ou dispositivos que não seguem RFC), ou quando for necessário forçar uma limpeza global do cache SNMP para solução de problemas.
:::

Exemplo de uso do controle em tempo de execução para acionar a execução do housekeeper:

```bash
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R housekeeper_execute
```

Exemplos de uso do controle em tempo de execução para alterar o nível de log:

```bash
# Aumentar o nível de log de todos os processos:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_increase

# Aumentar o nível de log do segundo processo poller:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_increase=poller,2

# Aumentar o nível de log do processo com PID 1234:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_increase=1234

# Diminuir o nível de log de todos os processos http poller:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_decrease="http poller"
```

[comment]: # ({/82409749-ee4dd6f0})

[comment]: # ({c9ac12ed-a9af55d3})
##### Processo do usuário

O proxy Zabbix foi projetado para ser executado como um usuário não-root.
Ele será executado como qualquer usuário não-root que for iniciado.
Portanto, você pode executar o proxy como qualquer usuário não-root sem problemas.

Se você tentar executá-lo como 'root', ele mudará para o usuário 'zabbix', que deve estar presente no seu sistema.
Você só pode executar o proxy como 'root' se modificar o parâmetro 'AllowRoot' no arquivo de configuração do proxy adequadamente.

[comment]: # ({/c9ac12ed-a9af55d3})

[comment]: # ({99f1196b-441f5ec7})
##### Arquivo de configuração

Veja as opções do [arquivo de configuração](/manual/appendix/config/zabbix_proxy) para detalhes sobre como configurar o zabbix\_proxy.

[comment]: # ({/99f1196b-441f5ec7})

[comment]: # ({7fdd05e8-2cd46511})
#### Tipos de processos e threads do proxy

-   `agent poller` - processo de poller assíncrono para verificações passivas com uma thread de trabalho
-   `availability manager` - processo para atualizações de disponibilidade do host
-   `browser poller` - poller para verificações de item de navegador
-   `configuration syncer` - processo para gerenciar o cache em memória dos dados de configuração
-   `data sender` - remetente de dados do proxy
-   `discovery manager` - processo gerenciador para descoberta de dispositivos
-   `discovery worker` - processo para lidar com tarefas de descoberta do discovery manager
-   `history syncer` - gravador de histórico no banco de dados
-   `housekeeper` - processo para remover histórico de item desatualizado
-   `http agent poller` - processo de poller assíncrono para verificações HTTP com uma thread de trabalho
-   `http poller` - poller de monitoramento web
-   `icmp pinger` - poller para verificações icmpping
-   `internal poller` - poller para verificações internas
-   `ipmi manager` - gerenciador de poller IPMI
-   `ipmi poller` - poller para verificações IPMI
-   `java poller` - poller para verificações Java
-   `odbc poller` - poller para verificações ODBC
-   `poller` - poller normal para verificações passivas
-   `preprocessing manager` - gerenciador de tarefas de pré-processamento com threads de trabalho de pré-processamento
-   `preprocessing worker` - thread para pré-processamento de dados
-   `self-monitoring` - processo para coletar estatísticas internas do servidor
-   `snmp poller` - processo de poller assíncrono para verificações SNMP com uma thread de trabalho (apenas itens `walk[OID]` e `get[OID]`)
-   `snmp trapper` - trapper para traps SNMP
-   `task manager` - processo para execução remota de tarefas solicitadas por outros componentes (por exemplo, fechar problema, reconhecer problema, verificar valor de item agora, funcionalidade de comando remoto)
-   `trapper` - trapper para verificações ativas, traps, comunicação de proxy
-   `unreachable poller` - poller para dispositivos inalcançáveis
-   `vmware collector` - coletor de dados VMware responsável pela coleta de dados dos serviços VMware

O arquivo de log do proxy pode ser usado para observar esses tipos de processos.

Desde o Zabbix 7.0.22, o arquivo de log do proxy é criado com permissões de leitura e gravação apenas para o proprietário do arquivo. Além disso, o arquivo é legível pelo grupo do proprietário. Todas as outras permissões são negadas.

Vários tipos de processos do proxy Zabbix podem ser monitorados usando o [item](/manual/config/items/itemtypes/internal) interno **zabbix\[process,<type>,<mode>,<state>\]**.

[comment]: # ({/7fdd05e8-2cd46511})

[comment]: # ({c34b44f3-087c822f})
#### Plataformas suportadas

O proxy Zabbix é executado na mesma lista de [plataformas suportadas](/manual/concepts/server#supported_platforms) que o server Zabbix.

[comment]: # ({/c34b44f3-087c822f})

[comment]: # ({ab12b8a0-d86eb1a8})
#### Buffer de memória

O buffer de memória permite armazenar novos dados (valores de item, descoberta de rede, autorregistro de host) no buffer e enviá-los para o Zabbix server sem acessar o banco de dados.
O buffer de memória foi introduzido para o proxy a partir do Zabbix 7.0.

Em instalações anteriores ao Zabbix 7.0, os dados coletados eram armazenados no banco de dados antes de serem enviados para o Zabbix server.
Para essas instalações, esse continua sendo o comportamento padrão após a atualização para o Zabbix 7.0.

Para desempenho otimizado, recomenda-se configurar o uso do buffer de memória no proxy.
Isso é possível modificando o valor do [ProxyBufferMode](/manual/appendix/config/zabbix_proxy#proxybuffermode) de "disk" (padrão fixo para instalações existentes) para "hybrid" (recomendado) ou "memory".
Também é necessário definir o tamanho do buffer de memória (parâmetro [ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize)).

No modo híbrido, o buffer é protegido contra perda de dados, gravando os dados não enviados no banco de dados se o proxy for parado, o buffer estiver cheio ou os dados estiverem muito antigos.
Quando todos os valores forem gravados no banco de dados, o proxy volta a usar o buffer de memória.

No modo de memória, o buffer de memória será usado, porém, não há proteção contra perda de dados.
Se o proxy for parado ou a memória ficar cheia, os dados não enviados serão descartados.

O modo híbrido (ProxyBufferMode=hybrid) é aplicado a todas as novas instalações a partir do Zabbix 7.0.

Parâmetros adicionais, como [ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize) e [ProxyMemoryBufferAge](/manual/appendix/config/zabbix_proxy#proxymemorybufferage), definem, respectivamente, o tamanho do buffer de memória e a idade máxima dos dados no buffer.

*Nota* que, em caso de configuração conflitante, o proxy exibirá um erro e não iniciará, por exemplo, se:
  
-   ProxyBufferMode estiver definido como "hybrid" ou "memory" e ProxyMemoryBufferSize for "0";
-   ProxyBufferMode estiver definido como "hybrid" ou "memory" e ProxyLocalBuffer não for "0".

[comment]: # ({/ab12b8a0-d86eb1a8})

[comment]: # ({b4e0a962-c703b792})
#### Localidade

Observe que o proxy requer uma localidade UTF-8 para que alguns itens textuais possam ser interpretados corretamente.
A maioria dos sistemas modernos semelhantes ao Unix possuem uma localidade UTF-8 como padrão, no entanto, existem alguns sistemas onde isso pode precisar ser definido especificamente.

[comment]: # ({/b4e0a962-c703b792})

[comment]: # ({de7d29ed-6420ecbe})
#### Cálculo de filas durante a manutenção

::: noteimportant
O proxy Zabbix não tem conhecimento dos períodos de manutenção; consulte [Cálculo de filas durante a manutenção](/manual/maintenance#calculation-of-queues-during-maintenance) para obter detalhes.
:::

[comment]: # ({/de7d29ed-6420ecbe})
