[comment]: # ({3aa2cead-3aa2cead})
# 12 Monitoramento remoto das estatísticas do Zabbix

[comment]: # ({/3aa2cead-3aa2cead})

[comment]: # ({a3738f47-22debe41})
#### Visão geral

É possível tornar algumas métricas internas do Zabbix server e proxy acessíveis remotamente por outra instância do Zabbix ou por uma ferramenta de terceiros. Isso pode ser útil para que equipes de suporte/provedores de serviço possam monitorar remotamente os servidores/proxies Zabbix de seus clientes ou, em organizações onde o Zabbix não é a principal ferramenta de monitoramento, para que as métricas internas do Zabbix possam ser monitoradas por um sistema de terceiros em uma configuração de monitoramento centralizado.

As estatísticas internas do Zabbix são expostas para um conjunto configurável de endereços listados no novo parâmetro 'StatsAllowedIP' do [server](/manual/appendix/config/zabbix_server)/[proxy](/manual/appendix/config/zabbix_proxy). As solicitações serão aceitas apenas desses endereços.

[comment]: # ({/a3738f47-22debe41})

[comment]: # ({a506f2e2-a506f2e2})
#### Itens

Para configurar a consulta de estatísticas internas em outra instância do Zabbix, você
pode usar dois itens:

- `zabbix[stats,<ip>,<port>]` item interno - para controle remoto direto
    consultas do servidor/proxy Zabbix. <ip> e <port> são usados
    para identificar a instância de destino.
- `zabbix.stats[<ip>,<port>]` item de agente - para remoto baseado em agente
    consultas do servidor/proxy Zabbix. <ip> e <port> são usados
    para identificar a instância de destino.

Veja também: [Itens internos](/manual/config/items/itemtypes/internal),
[itens do agente Zabbix](/manual/config/items/itemtypes/zabbix_agent)

O diagrama a seguir ilustra o uso de qualquer item dependendo
o contexto.

![](../../../../assets/en/manual/appendix/items/ext_stats.png)

- ![](../../../../assets/en/manual/appendix/items/green.png) - Servidor
    → instância externa do Zabbix (`zabbix[stats,<ip>,<port>]`)
- ![](../../../../assets/en/manual/appendix/items/pink.png) - Servidor →
    proxy → instância externa do Zabbix (`zabbix[stats,<ip>,<port>]`)
- ![](../../../../assets/en/manual/appendix/items/blue.png) - Servidor →
    agente → instância externa do Zabbix (`zabbix.stats[<ip>,<port>]`)
- ![](../../../../assets/en/manual/appendix/items/red.png) - Servidor →
    proxy → agente → instância externa do Zabbix
    (`zabbix.stats[<ip>,<port>]`)

Para certificar-se de que a instância de destino permite consultá-la pelo
instância, liste o endereço da instância externa no
Parâmetro 'StatsAllowedIP' na instância de destino.

[comment]: # ({/a506f2e2-a506f2e2})

[comment]: # ({da673258-ae65d17e})
#### Métricas expostas

Os itens de estatísticas coletam as estatísticas em lote e retornam um JSON, que
é a base para que itens dependentes obtenham seus dados. As seguintes
[métricas internas](/manual/config/items/itemtypes/internal) são retornadas
por qualquer um dos dois itens:

-   `zabbix[boottime]`
-   `zabbix[hosts]`
-   `zabbix[items]`
-   `zabbix[items_unsupported]`
-   `zabbix[preprocessing]` (apenas no server)
-   `zabbix[preprocessing_queue]` (apenas no server)
-   `zabbix[process,<type>,<mode>,<state>]` (apenas estatísticas baseadas em tipo de processo)
-   `zabbix[rcache,<cache>,<mode>]`
-   `zabbix[requiredperformance]`
-   `zabbix[triggers]` (apenas no server)
-   `zabbix[uptime]`
-   `zabbix[vcache,buffer,<mode>]` (apenas no server)
-   `zabbix[vcache,cache,<parameter>]`
-   `zabbix[version]`
-   `zabbix[vmware,buffer,<mode>]`
-   `zabbix[wcache,<cache>,<mode>]` (tipo de cache 'trends' apenas no server)

[comment]: # ({/da673258-ae65d17e})

[comment]: # ({ecffb955-33cbf401})
#### Templates

Templates estão disponíveis para o monitoramento remoto de métricas internas do Zabbix server ou proxy a partir de uma instância externa:

-   Saúde remota do Zabbix server
-   Saúde remota do Zabbix proxy

Observe que, para usar um template para monitoramento remoto de várias instâncias externas, é necessário um host separado para cada monitoramento de instância externa.

[comment]: # ({/ecffb955-33cbf401})

[comment]: # ({3ebb8fde-89428848})
#### Processo trapper

O recebimento de solicitações de métricas internas de uma instância Zabbix externa é
tratado pelo processo trapper, que valida a solicitação, coleta as
métricas, cria o buffer de dados JSON e envia o JSON preparado de volta,
por exemplo, do server:

``` {.java}
{
  "response": "success",
  "data": {
    "boottime": N,
    "uptime": N,
    "hosts": N,
    "items": N,
    "items_unsupported": N,
    "preprocessing": {
        "queued": {
          "count": N,
          "size": N
        },
        "direct": {
          "count": N,
          "size": N
        },
        "queue": N
    },
    "preprocessing_queue": N,
    "process": {
      "alert manager": {
        "busy": {
          "avg": N,
          "max": N,
          "min": N
        },
        "idle": {
          "avg": N,
          "max": N,
          "min": N
        },
        "count": N
      },
...
    },
    "queue": N,
    "rcache": {
      "total": N,
      "free": N,
      "pfree": N,
      "used": N,
      "pused": N
    },
    "requiredperformance": N,
    "triggers": N,
    "uptime": N,
    "vcache": {
      "buffer": {
        "total": N,
        "free": N,
        "pfree": N,
        "used": N,
        "pused": N
      },
      "cache": {
        "requests": N,
        "hits": N,
        "misses": N,
        "mode": N
      }
    },
    "vmware": {
      "total": N,
      "free": N,
      "pfree": N,
      "used": N,
      "pused": N
    },
    "version": "N",
    "wcache": {
      "values": {
        "all": N,
        "float": N,
        "uint": N,
        "str": N,
        "log": N,
        "text": N,
        "not supported": N
      },
      "history": {
        "pfree": N,
        "free": N,
        "total": N,
        "used": N,
        "pused": N
      },
      "index": {
        "pfree": N,
        "free": N,
        "total": N,
        "used": N,
        "pused": N
      },
      "trend": {
        "pfree": N,
        "free": N,
        "total": N,
        "used": N,
        "pused": N
      }
    }
  }
}
```

[comment]: # ({/3ebb8fde-89428848})

[comment]: # ({c668697f-c668697f})
#### Itens da fila interna

Há também outros dois itens que permitem especificamente a consulta remota
estatísticas da fila interna em outra instância do Zabbix:

- `zabbix[stats,<ip>,<port>,queue,<from>,<to>]` item interno - para
    consultas de filas internas diretas para servidor/proxy Zabbix remoto
- `zabbix.stats[<ip>,<port>,queue,<from>,<to>]` item do agente - para
    consultas de filas internas baseadas em agente para servidor/proxy Zabbix remoto

Veja também: [Itens internos](/manual/config/items/itemtypes/internal),
[itens do agente Zabbix](/manual/config/items/itemtypes/zabbix_agent)

[comment]: # ({/c668697f-c668697f})
