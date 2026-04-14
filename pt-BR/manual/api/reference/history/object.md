[comment]: # aside: 1

[comment]: # ({4b78fc8f-57ba3541})
# Objeto de histórico

Os seguintes objetos estão diretamente relacionados à API `history`.

::: noteclassic
Os objetos de histórico diferem dependendo do tipo de informação do item.
Eles são criados pelo Zabbix server e não podem ser modificados via API.
:::

[comment]: # ({/4b78fc8f-57ba3541})

[comment]: # ({70f843e0-399f1014})
### Histórico de ponto flutuante

O objeto de histórico de ponto flutuante possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|clock|timestamp|Hora em que o valor foi recebido.|
|itemid|ID|ID do item relacionado.|
|ns|integer|Nanosegundos em que o valor foi recebido.|
|value|float|Valor recebido.|

[comment]: # ({/70f843e0-399f1014})

[comment]: # ({2c8fb2fa-3e505499})
### Histórico de inteiros

O objeto de histórico de inteiros possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|clock|timestamp|Hora em que o valor foi recebido.|
|itemid|ID|ID do item relacionado.|
|ns|integer|Nanosegundos em que o valor foi recebido.|
|value|integer|Valor recebido.|

[comment]: # ({/2c8fb2fa-3e505499})

[comment]: # ({f2135f98-11561120})
### Histórico de string

O objeto de histórico de string possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|clock|timestamp|Hora em que o valor foi recebido.|
|itemid|ID|ID do item relacionado.|
|ns|integer|Nanosegundos em que o valor foi recebido.|
|value|string|Valor recebido.|

[comment]: # ({/f2135f98-11561120})

[comment]: # ({2a8d972e-8e4826ab})
### Histórico de texto

O objeto de histórico de texto possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|id|ID|ID da entrada de histórico.|
|clock|timestamp|Hora em que o valor foi recebido.|
|itemid|ID|ID do item relacionado.|
|ns|integer|Nanosegundos em que o valor foi recebido.|
|value|text|Valor recebido.|

[comment]: # ({/2a8d972e-8e4826ab})

[comment]: # ({ffd72938-0df964c4})
### Histórico de log

O objeto de histórico de log possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|id|ID|ID da entrada do histórico.|
|clock|timestamp|Hora em que o valor foi recebido.|
|itemid|ID|ID do item relacionado.|
|logeventid|integer|ID da entrada do log de eventos do Windows.|
|ns|integer|Nanosegundos em que o valor foi recebido.|
|severity|integer|Nível da entrada do log de eventos do Windows.|
|source|string|Fonte da entrada do log de eventos do Windows.|
|timestamp|timestamp|Hora da entrada do log de eventos do Windows.|
|value|text|Valor recebido.|

[comment]: # ({/ffd72938-0df964c4})

[comment]: # ({7fb8891f-d2a097c1})
### Histórico binário

O objeto de histórico binário possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|clock|timestamp|Hora em que o valor foi recebido.|
|itemid|ID|ID do item relacionado.|
|ns|integer|Nanosegundos em que o valor foi recebido.|
|value|text|Valor recebido.|

[comment]: # ({/7fb8891f-d2a097c1})
