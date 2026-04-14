[comment]: # ({08572766-4427b720})
# 16 Valores de retorno para system.sw.packages.get

[comment]: # ({/08572766-4427b720})

[comment]: # ({bc139e20-68fd5d61})
#### Visão geral

Esta seção fornece detalhes sobre o valor de retorno para o item do agent Zabbix [`system.sw.packages.get`](/manual/config/items/itemtypes/zabbix_agent#system.sw.packages.get).

[comment]: # ({/bc139e20-68fd5d61})

[comment]: # ({c3491025-2fa9a225})
#### Detalhes

A saída deste item é um array de objetos, cada um contendo as seguintes chaves:

-   **name** - nome do pacote
-   **manager** - gerenciador de pacotes que reportou este dado (`rpm`, `dpkg`, `pacman`, `pkgtool` ou `portage`)
-   **version** - versão do pacote
-   **size** - tamanho descompactado do pacote em bytes (se não disponível, definido como 0)
-   **arch** - arquitetura do pacote
-   **buildtime** - um objeto com 2 entradas:
    -   **timestamp** - timestamp UNIX de quando o pacote foi construído (se não disponível, definido como 0)
    -   **value** - data e hora legíveis de quando o pacote foi construído (se não disponível, definido como string vazia)
-   **installtime** - um objeto com 2 entradas:
    -   **timestamp** - timestamp UNIX de quando o pacote foi instalado (se não disponível, definido como 0)
    -   **value** - data e hora legíveis de quando o pacote foi instalado (se não disponível, definido como string vazia)

Exemplo:

```json
[
    {
        "name": "util-linux-core",
        "manager": "rpm",
        "version": "2.37.4-3.el9",
        "size": 1296335,
        "arch": "x86_64",
        "buildtime": {
            "timestamp" : 1653552239,
            "value" : "Sep 20 01:39:40 2021 UTC"
        },
        "installtime": {
            "timestamp" : 1660780885,
            "value" : "Aug 18 00:01:25 2022 UTC"
        }
    },
    {
        "name": "xfonts-base",
        "manager": "dpkg",
        "version": "1:1.0.5",
        "size": 7337984,
        "arch": "all",
        "buildtime": {
            "timestamp": 0,
            "value": ""
        },
        "installtime": {
            "timestamp": 0,
            "value": ""
        }
    }
]
```

[comment]: # ({/c3491025-2fa9a225})
