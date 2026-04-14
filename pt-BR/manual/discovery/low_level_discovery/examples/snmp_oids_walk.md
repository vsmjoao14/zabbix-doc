[comment]: # ({03437da9-5508ac64})
# 4 Descoberta de OIDs SNMP

[comment]: # ({/03437da9-5508ac64})

[comment]: # ({b8212a1d-3680a9fa})
#### Visão geral

Nesta seção, realizaremos uma [descoberta de baixo nível](/manual/discovery/low_level_discovery) em um dispositivo SNMP.

Esse método de descoberta de OIDs SNMP é suportado desde o Zabbix server/proxy 6.4.

[comment]: # ({/b8212a1d-3680a9fa})

[comment]: # ({3e67054c-bff9418f})
#### Configuração de exemplo

1\. Crie um item de agente SNMP com uma chave como:

```bash
walk[.1.3.6.1.4.1.9999.1.1.1.1]
```

![](../../../../../assets/en/manual/discovery/low_level_discovery/snmp_walk_item.png)

Este item executa uma única varredura de tabela SNMP e retorna todas as entradas da tabela em uma única solicitação, em um formato que corresponde à saída do utilitário `snmpwalk` com as opções de formatação `-Oe -Ot -On`.

Ele retornará o seguinte valor de texto multilinha:

```ini
.1.3.6.1.4.1.9999.1.1.1.1.1.1 = STRING: "Temperature Sensor"
.1.3.6.1.4.1.9999.1.1.1.1.2.1 = STRING: "temp"
.1.3.6.1.4.1.9999.1.1.1.1.3.1 = 100
.1.3.6.1.4.1.9999.1.1.1.1.1.2 = STRING: "Humidity Sensor"
.1.3.6.1.4.1.9999.1.1.1.1.2.2 = STRING: "humidity"
.1.3.6.1.4.1.9999.1.1.1.1.3.2 = 200
```

2\. Crie uma regra de descoberta:

-   No campo *Nome*, insira um nome descritivo para a regra de descoberta (por exemplo, "Descobrir sensores").
-   No campo *Tipo*, selecione "Item dependente".
-   No campo *Chave*, insira uma chave descritiva (por exemplo, "net.if.discovery").
-   No campo *Item mestre*, selecione "SNMP walk item".

![](../../../../../assets/en/manual/discovery/low_level_discovery/snmp_discovery_dep_item.png)

3\. Na guia *Pré-processamento*, adicione uma etapa de pré-processamento com o nome "SNMP walk to JSON" no menu suspenso *Nome* com 3 parâmetros:

- *Nome do campo*: "{#SENSORNAME}"; *Prefixo OID*: ".1.3.6.1.4.1.9999.1.1.1.1.1": *Formato*: "Inalterado".
- *Nome do campo*: "{#SENSORTYPE}"; *Prefixo OID*: ".1.3.6.1.4.1.9999.1.1.1.1.2": *Formato*: "Inalterado".
- *Nome do campo*: "{#SENSORVALUE}"; *Prefixo OID*: ".1.3.6.1.4.1.9999.1.1.1.1.3": *Formato*: "Inalterado".

Após o pré-processamento, a regra de descoberta retorna um array JSON de conjuntos de macros.

Por exemplo:

```json
[
    {
        "{#SNMPINDEX}": "1",
        "{#SENSORNAME}": "Temperature Sensor",
        "{#SENSORTYPE}": "temp",
        "{#SENSORVALUE}": "100"
    },
    {
        "{#SNMPINDEX}": "2",
        "{#SENSORNAME}": "Humidity Sensor",
        "{#SENSORTYPE}": "humidity",
        "{#SENSORVALUE}": "200"
    }
]
```

Cada objeto representa um sensor descoberto e fornece macros como `{#SNMPINDEX}`, `{#SENSORNAME}`, `{#SENSORTYPE}` e `{#SENSORVALUE}`.

Eles são agrupados pelo índice SNMP, que é o sufixo numérico no final de cada OID (por exemplo, .1, .2) — esse índice identifica exclusivamente cada linha na tabela SNMP e é extraído automaticamente como `{#SNMPINDEX}`.

4\. Na regra de descoberta, crie um ou mais protótipos de item (com a regra de descoberta como item mestre).

Por exemplo, item dependente do valor do sensor:

-   No campo *Nome*, insira "Sensor {#SNMPINDEX}: {#SENSORNAME}".
-   No campo *Tipo*, selecione "Item dependente".
-   No campo *Chave*, insira "sensor.value[{#SNMPINDEX}]".
-   No campo *Item mestre*, selecione "SNMP walk item".

![](../../../../../assets/en/manual/discovery/low_level_discovery/snmp_item_prototype.png)

Na guia *Pré-processamento*, adicione uma etapa de pré-processamento com o nome "SNMP walk value" com o OID ".1.3.6.1.4.1.9999.1.1.1.1.3.{#SNMPINDEX}" no campo *Parâmetro*.
*Formato*: "Inalterado".

Os seguintes itens serão descobertos:

|Nome|Chave|OID de onde o valor é extraído|Valor do item|
|----|---|---------------------------------|------------|
|Sensor 1: Temperature Sensor|sensor.value[1]|.1.3.6.1.4.1.9999.1.1.1.1.3.1|100|
|Sensor 2: Humidity Sensor|sensor.value[2]|.1.3.6.1.4.1.9999.1.1.1.1.3.2|200|

Quando a regra de descoberta é executada, itens como `sensor.value[1]`, `sensor.value[2]` são criados.

Cada item dependente extrai seu valor do resultado do SNMP walk do item mestre usando pré-processamento, sem executar solicitações SNMP separadas.

5\. Referencie protótipos de itens dependentes em protótipos de trigger usando as mesmas macros da regra de descoberta.
Exemplo:

```default
{Template_Sensor:sensor.value[{#SNMPINDEX}].last()} > 75
```

Isso produz um trigger para cada sensor descoberto (por exemplo, sensor.value[1], sensor.value[2]) e dispara se o valor mais recente (temperatura ou umidade) exceder 75.

6\. Inclua itens dependentes para cada entidade descoberta.
Exemplo de chave de item de gráfico:

```default
sensor.value[{#SNMPINDEX}]
```

Um gráfico é criado por `{#SNMPINDEX}`, plotando temperatura e umidade ao longo do tempo.

Esta configuração executa apenas uma única solicitação SNMP walk por ciclo de coleta, independentemente do número de itens descobertos.
Todos os itens dependentes extraem seus valores do resultado do SNMP walk mestre usando pré-processamento, reduzindo significativamente o tráfego e a carga SNMP.

[comment]: # ({/3e67054c-bff9418f})

[comment]: # ({1f7ddedc-indexes})
#### Índices dinâmicos com walk[]

Os índices dinâmicos (por exemplo, índices de interface) podem mudar quando o hardware é reconfigurado.
Para acomodar esse comportamento, uma regra de descoberta mestre SNMP walk é criada com uma chave como:

```bash
walk[1.3.6.1.2.1.2.2.1.10]
```

Após o pré-processamento SNMP walk para JSON, o resultado pode se parecer com:

```json
[
    {
        "{#SNMPINDEX}": "2",
        "{#VALUE}": "123456"
    },
    {
        "{#SNMPINDEX}": "3",
        "{#VALUE}": "654321"
    }
]
```

Um protótipo de item dependente usa a macro `{#SNMPINDEX}` para construir a chave:

```default
net.if.in[{#SNMPINDEX}]
```

O pré-processamento para esse protótipo inclui o nome "SNMP walk value" com o OID "1.3.6.1.2.1.2.2.1.10.{#SNMPINDEX}" no campo *Parameter*.
*Format*: "Unchanged".

Em tempo de execução, itens reais como `net.if.in[2]` e `net.if.in[3]` são criados.
Se um determinado índice de interface mudar (por exemplo, se o índice `2` for substituído por `5` na tabela SNMP), então na próxima execução da regra de descoberta:

-   O antigo item dependente net.if.in[2] é marcado como "perdido" ou removido, e nenhum novo dado é coletado para esse item.
-   Um novo item dependente net.if.in[5] é criado, começando com um histórico vazio.
-   Os dados históricos de net.if.in[2] não são movidos automaticamente para net.if.in[5].

Exemplo de protótipo de trigger:

```default
{Template_Interface:net.if.in[{#SNMPINDEX}].last()} > 1000000000
```

Exemplo de protótipo de gráfico inclui itens:

```default
net.if.in[{#SNMPINDEX}]
net.if.out[{#SNMPINDEX}]
```

Essa configuração garante o monitoramento confiável de tabelas com índices dinâmicos, minimizando o tráfego SNMP—apenas um único SNMP walk por ciclo de coleta é necessário, com protótipos de itens dependentes extraindo os valores necessários.

[comment]: # ({/1f7ddedc-indexes})

[comment]: # ({1815f72a-2be94533})
#### Entidades descobertas

Quando o server é executado, ele criará itens dependentes reais, triggers e gráficos com base nos valores que a regra de descoberta SNMP retorna.

[comment]: # ({/1815f72a-2be94533})
