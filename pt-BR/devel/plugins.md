[comment]: # aside: 3

[comment]: # ({417cb4cd-df3774f3})
# Plugins

[comment]: # ({/417cb4cd-df3774f3})

[comment]: # ({d07697c5-d4691cc1})
### Visão geral

Plugins customizados carregáveis estendem a funcionalidade do agent Zabbix 2. Eles são compilados separadamente, mas usam um pacote compartilhado com o agent Zabbix 2.

Cada plugin é um pacote *Go* que define a estrutura e implementa uma ou várias interfaces de plugin
(*Exporter*, *Configurator*, *Runner*).

Ir para:

- [Escreva seu primeiro plugin](/devel/plugins/how_to)
- [Interfaces de plugin](/devel/plugins/interfaces)

Veja também:

- [Exemplo de plugin para o agent Zabbix 2](https://git.zabbix.com/projects/AP/repos/example/browse)

### Diagrama de conexão

O agent Zabbix 2 conecta-se bidirecionalmente aos plugins usando sockets UNIX no Linux e Named Pipes no Windows.

O diagrama de conexão abaixo ilustra o processo de comunicação entre o agent Zabbix 2 e um plugin carregável e o processo de coleta de métricas.

![](../../assets/en/devel/plugin/connection_diagram.png)

[comment]: # ({/d07697c5-d4691cc1})

