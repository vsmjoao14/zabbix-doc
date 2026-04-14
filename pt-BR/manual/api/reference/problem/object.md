[comment]: # aside: 1

[comment]: # ({e36f2d98-001bbea1})
# Objeto problem

Os seguintes objetos estão diretamente relacionados à API `problem`.

[comment]: # ({/e36f2d98-001bbea1})

[comment]: # ({925427c4-1ce0b7ed})
### Problema

::: noteclassic
Problemas são criados pelo Zabbix server e não podem ser
modificados via API.
:::

O objeto problema possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|eventid|ID|ID do evento do problema.|
|source|integer|Tipo do evento do problema.<br><br>Valores possíveis:<br>0 - evento criado por um trigger;<br>3 - evento interno;<br>4 - evento criado na atualização do status do serviço.|
|object|integer|Tipo de objeto relacionado ao evento do problema.<br><br>Valores possíveis se `source` for definido como "evento criado por um trigger":<br>0 - trigger.<br><br>Valores possíveis se `source` for definido como "evento interno":<br>0 - trigger;<br>4 - item;<br>5 - regra LLD.<br><br>Valores possíveis se `source` for definido como "evento criado na atualização do status do serviço":<br>6 - serviço.|
|objectid|ID|ID do objeto relacionado.|
|clock|timestamp|Hora em que o evento do problema foi criado.|
|ns|integer|Nanosegundos em que o evento do problema foi criado.|
|r\_eventid|ID|ID do evento de recuperação.|
|r\_clock|timestamp|Hora em que o evento de recuperação foi criado.|
|r\_ns|integer|Nanosegundos em que o evento de recuperação foi criado.|
|cause_eventid|ID|ID do evento de causa.|
|correlationid|ID|ID da regra de correlação se este evento foi recuperado por uma regra de correlação global.|
|userid|ID|ID do usuário que fechou o problema (se o problema foi fechado manualmente).|
|name|string|Nome do problema resolvido.|
|acknowledged|integer|Estado de reconhecimento do problema.<br><br>Valores possíveis:<br>0 - não reconhecido;<br>1 - reconhecido.|
|severity|integer|Gravidade atual do problema.<br><br>Valores possíveis:<br>0 - não classificado;<br>1 - informação;<br>2 - aviso;<br>3 - médio;<br>4 - alto;<br>5 - desastre.|
|suppressed|integer|Se o problema está suprimido.<br><br>Valores possíveis:<br>0 - problema está em estado normal;<br>1 - problema está suprimido.|
|opdata|string|Dados operacionais com macros expandidas.|
|urls|array|[URLs de tipos de mídia](/manual/api/reference/problem/object#media-type-url) ativas.|

[comment]: # ({/925427c4-1ce0b7ed})

[comment]: # ({40155cba-52ff7df7})
#### URL do tipo de mídia

O objeto URL do tipo de mídia possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|name|string|Nome da URL definida pelo tipo de mídia.|
|url|string|Valor da URL definida pelo tipo de mídia.|

Os resultados conterão entradas apenas para tipos de mídia ativos com entrada de menu de evento habilitada.
A macro usada nas propriedades será expandida, mas se uma das propriedades contiver uma macro não expandida, ambas as propriedades serão excluídas dos resultados.
Para macros suportadas, consulte [*Macros suportadas*](/manual/appendix/macros/supported_by_location).

[comment]: # ({/40155cba-52ff7df7})

[comment]: # ({f10c48bf-acd9b507})
### Tag de problema

O objeto de tag de problema possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag de problema.|
|value|string|Valor da tag de problema.|

[comment]: # ({/f10c48bf-acd9b507})
