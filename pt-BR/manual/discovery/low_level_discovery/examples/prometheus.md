[comment]: # ({a920e242-f06f3ae9})
# 13 Descoberta usando dados do Prometheus

[comment]: # ({/a920e242-f06f3ae9})

[comment]: # ({4d2224d9-4d2224d9})
#### Visão geral

Os dados fornecidos no formato de linha do Prometheus podem ser usados para
descoberta.

Consulte [verificações do Prometheus](/manual/config/items/itemtypes/prometheus) para
detalha como a consulta de dados do Prometheus é implementada no Zabbix.

[comment]: # ({/4d2224d9-4d2224d9})

[comment]: # ({266cbb44-266cbb44})
#### Configuração

A regra de descoberta de baixo nível deve ser criada como um [dependente
item](/manual/config/items/itemtypes/dependent_items) para o mestre HTTP
item que coleta dados do Prometheus.

[comment]: # ({/266cbb44-266cbb44})

[comment]: # ({5a48de63-5a48de63})
##### Prometheus para JSON

Na regra de descoberta, vá para a guia Pré-processamento e selecione o
Opção de pré-processamento *Prometheus to JSON*. Os dados no formato JSON são
necessário para descoberta e a opção de pré-processamento *Prometheus to JSON*
retornará exatamente isso, com os seguintes atributos:

- nome da métrica
- valor métrico
- ajuda (se presente)
- tipo (se houver)
- etiquetas (se houver)
- linha crua

Por exemplo, consultando `wmi_logical_disk_free_bytes`:

![](../../../../../assets/en/manual/discovery/low_level_discovery/lld_rule_prom_json.png)

dessas linhas do Prometheus:

    # HELP wmi_logical_disk_free_bytes Espaço livre em bytes (LogicalDisk.PercentFreeSpace)
    # TYPE medidor wmi_logical_disk_free_bytes
    wmi_logical_disk_free_bytes{volume="C:"} 3.5180249088e+11
    wmi_logical_disk_free_bytes{volume="D:"} 2.627731456e+09
    wmi_logical_disk_free_bytes{volume="HarddiskVolume4"} 4.59276288e+08

retornará:

``` {.java}
[
    {
        "name": "wmi_logical_disk_free_bytes",
        "help": "Espaço livre em bytes (LogicalDisk.PercentFreeSpace)",
        "tipo": "medidor",
        "etiquetas": {
            "volume": "C:"
         },
        "valor": "3.5180249088e+11",
        "line_raw": "wmi_logical_disk_free_bytes{volume=\"C:\"} 3.5180249088e+11"
    },
    {
        "name": "wmi_logical_disk_free_bytes",
        "help": "Espaço livre em bytes (LogicalDisk.PercentFreeSpace)",
        "tipo": "medidor",
        "etiquetas": {
            "volume": "D:"
         },
        "valor": "2.627731456e+09",
        "line_raw": "wmi_logical_disk_free_bytes{volume=\"D:\"} 2.627731456e+09"
    },
    {
        "name": "wmi_logical_disk_free_bytes",
        "help": "Espaço livre em bytes (LogicalDisk.PercentFreeSpace)",
        "tipo": "medidor",
        "etiquetas": {
            "volume": "HarddiskVolume4"
         },
        "valor": "4.59276288e+08",
        "line_raw": "wmi_logical_disk_free_bytes{volume=\"HarddiskVolume4\"} 4.59276288e+08"
    }
]
```

[comment]: # ({/5a48de63-5a48de63})

[comment]: # ({38a03356-38a03356})
##### Mapeamento de macros LLD

Em seguida, você deve ir para a guia de macros LLD e fazer o seguinte
mapeamentos:

    {#VOLUME}=$.labels['volume']
    {#METRIC}=$['name']
    {#HELP}=$['help']

[comment]: # ({/38a03356-38a03356})

[comment]: # ({e2acb3cc-b367cc91})
##### Protótipo de item

Você pode querer criar um protótipo de item como este:

![](../../../../../assets/en/manual/discovery/low_level_discovery/lld_item_prototype_prom.png){width="600"}

com opções de pré-processamento:

![](../../../../../assets/en/manual/discovery/low_level_discovery/lld_item_prototype_prom_b.png)

[comment]: # ({/e2acb3cc-b367cc91})
