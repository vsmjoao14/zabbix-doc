[comment]: # ({36f796e5-dc992d4f})
# 12 Descoberta usando consultas SQL ODBC

[comment]: # ({/36f796e5-dc992d4f})

[comment]: # ({d13fdb00-dcf4796a})
#### Visão geral

Este tipo de [descoberta](/manual/discovery/low_level_discovery) de baixo nível é feito usando consultas SQL, cujos resultados são automaticamente transformados em um objeto JSON adequado para descoberta de baixo nível.

[comment]: # ({/d13fdb00-dcf4796a})

[comment]: # ({a7a06f94-c1ef39b4})
#### Chave do item

As consultas SQL são executadas usando um tipo de item "Database monitor".
Portanto, a maioria das instruções na página de [monitoramento ODBC](/manual/config/items/itemtypes/odbc_checks) se aplica para obter uma regra de descoberta "Database monitor" funcional.

Duas chaves de item podem ser usadas em regras de descoberta "Database monitor":

-   **db.odbc.discovery**\[<descrição curta exclusiva>,<dsn>,<string de conexão>\] - este item transforma o resultado da consulta SQL em um array JSON, transformando os nomes das colunas do resultado da consulta em nomes de macros de descoberta de baixo nível emparelhados com os valores dos campos descobertos.
Essas macros podem ser usadas na criação de protótipos de item, trigger, etc.
Veja também: [Usando db.odbc.discovery](#using_dbodbcdiscovery).

-   **db.odbc.get**\[<descrição curta exclusiva>,<dsn>,<string de conexão>\] - este item transforma o resultado da consulta SQL em um array JSON, mantendo os nomes originais das colunas do resultado da consulta como um nome de campo no JSON emparelhado com os valores descobertos.
Comparado ao `db.odbc.discovery[]`, este item não cria macros de descoberta de baixo nível no JSON retornado, portanto, não há necessidade de verificar se os nomes das colunas podem ser nomes de macros válidos.
As macros de descoberta de baixo nível podem ser definidas como uma etapa adicional, se necessário, usando a funcionalidade de [macro LLD personalizada](/manual/discovery/low_level_discovery#custom_macros) com JSONPath apontando para os valores descobertos no JSON retornado.
Veja também: [Usando db.odbc.get](#using_dbodbcget).

[comment]: # ({/a7a06f94-c1ef39b4})

[comment]: # ({2898050e-0f9c9410})
#### Usando db.odbc.discovery

Como um exemplo prático para ilustrar como a consulta SQL é transformada em JSON, vamos considerar a descoberta de baixo nível de proxies Zabbix realizando uma consulta ODBC no banco de dados Zabbix.
Isso é útil para a criação automática de [itens internos](/manual/config/items/itemtypes/internal) "zabbix\[proxy,<name>,lastaccess\]" para monitorar quais proxies estão ativos.

Vamos começar com a configuração da regra de descoberta:

![lld\_rule\_odbc.png](../../../../../assets/en/manual/discovery/low_level_discovery/lld_rule_odbc.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Aqui, a seguinte consulta direta no banco de dados Zabbix é usada para selecionar todos os proxies Zabbix, juntamente com o número de hosts que eles estão monitorando.
O número de hosts pode ser usado, por exemplo, para filtrar proxies vazios:

```sqlmysql
mysql> SELECT h1.host, COUNT(h2.host) AS count FROM hosts h1 LEFT JOIN hosts h2 ON h1.hostid = h2.proxyid WHERE h1.status IN (5, 6) GROUP BY h1.host;
+---------+-------+
| host    | count |
+---------+-------+
| Japan 1 |     5 |
| Japan 2 |    12 |
| Latvia  |     3 |
+---------+-------+
3 rows in set (0.01 sec)
```

Pelo funcionamento interno do item "db.odbc.discovery\[,{$DSN}\]", o resultado desta consulta é automaticamente transformado no seguinte JSON:

```json
[
    {
        "{#HOST}": "Japan 1",
        "{#COUNT}": "5"
    },
    {
        "{#HOST}": "Japan 2",
        "{#COUNT}": "12"
    },
    {
        "{#HOST}": "Latvia",
        "{#COUNT}": "3"
    }
]
```

Pode-se ver que os nomes das colunas tornam-se nomes de macros e as linhas selecionadas tornam-se os valores dessas macros.

::: noteclassic
Se não for óbvio como um nome de coluna seria transformado em um nome de macro, sugere-se usar aliases de coluna como "COUNT(h2.host) AS count" no exemplo acima.

Caso um nome de coluna não possa ser convertido em um nome de macro válido, a regra de descoberta torna-se não suportada, com a mensagem de erro detalhando o número da coluna com problema.
Se for desejada ajuda adicional, os nomes das colunas obtidas são fornecidos com DebugLevel=4 no arquivo de log do servidor Zabbix:

    $ grep db.odbc.discovery /tmp/zabbix_server.log
     ...
     23876:20150114:153410.856 In db_odbc_discovery() query:'SELECT h1.host, COUNT(h2.host) FROM hosts h1 LEFT JOIN hosts h2 ON h1.hostid = h2.proxy_hostid WHERE h1.status IN (5, 6) GROUP BY h1.host;'
     23876:20150114:153410.860 db_odbc_discovery() column[1]:'host'
     23876:20150114:153410.860 db_odbc_discovery() column[2]:'COUNT(h2.host)'
     23876:20150114:153410.860 End of db_odbc_discovery():NOTSUPPORTED
     23876:20150114:153410.860 Item [Zabbix server:db.odbc.discovery[proxies,{$DSN}]] error: Cannot convert column #2 name to macro.

:::

Agora que entendemos como uma consulta SQL é transformada em um objeto JSON, podemos usar a macro {\#HOST} em protótipos de item:

![item\_prototype\_odbc.png](../../../../../assets/en/manual/discovery/low_level_discovery/item_prototype_odbc.png)

Uma vez que a descoberta seja realizada, um item será criado para cada proxy:

![discovered\_items\_odbc1.png](../../../../../assets/en/manual/discovery/low_level_discovery/discovered_items_odbc1.png)

[comment]: # ({/2898050e-0f9c9410})

[comment]: # ({934e14e3-43f8549f})
#### Usando db.odbc.get

Usando `db.odbc.get[,{$DSN}]` e o seguinte exemplo de SQL:

```sqlmysql
mysql> SELECT h1.host, COUNT(h2.host) AS count FROM hosts h1 LEFT JOIN hosts h2 ON h1.hostid = h2.proxyid WHERE h1.status IN (5, 6) GROUP BY h1.host;
+---------+-------+
| host    | count |
+---------+-------+
| Japan 1 |     5 |
| Japan 2 |    12 |
| Latvia  |     3 |
+---------+-------+
3 rows in set (0.01 sec)
```

este JSON será retornado:

```json
[
    {
        "host": "Japan 1",
        "count": "5"
    },
    {
        "host": "Japan 2",
        "count": "12"
    },
    {
        "host": "Latvia",
        "count": "3"
    }
]
```

Como você pode ver, não há macros de descoberta de baixo nível aí.
No entanto, macros de descoberta de baixo nível personalizadas podem ser criadas na aba [Macros de LLD](/manual/discovery/low_level_discovery#custom_macros) de uma regra de descoberta usando JSONPath, por exemplo:

```default
{#HOST} → $.host
```

Agora esta macro {\#HOST} pode ser usada em protótipos de item:

![item\_prototype\_odbc.png](../../../../../assets/pt/manual/discovery/low_level_discovery/item_prototype_odbc.png)

[comment]: # ({/934e14e3-43f8549f})
