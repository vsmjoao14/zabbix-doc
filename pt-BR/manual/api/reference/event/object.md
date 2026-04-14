[comment]: # aside: 1

[comment]: # ({c28d9843-bef38847})
# Objeto event

Os seguintes objetos estão diretamente relacionados à API `event`.

[comment]: # ({/c28d9843-bef38847})

[comment]: # ({8fec61d9-355941f0})
### Evento

::: noteclassic
Os eventos são criados pelo Zabbix server e não podem ser
modificados via API.
:::

O objeto evento possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|eventid|ID|ID do evento.|
|source|integer|Tipo do evento.<br><br>Valores possíveis:<br>0 - evento criado por um trigger;<br>1 - evento criado por uma regra de descoberta;<br>2 - evento criado por autoregistro de agent ativo;<br>3 - evento interno;<br>4 - evento criado na atualização do status do serviço.|
|object|integer|Tipo de objeto relacionado ao evento.<br><br>Valores possíveis se `source` estiver definido como "evento criado por um trigger":<br>0 - trigger.<br><br>Valores possíveis se `source` estiver definido como "evento criado por uma regra de descoberta":<br>1 - host descoberto;<br>2 - serviço descoberto.<br><br>Valores possíveis se `source` estiver definido como "evento criado por autoregistro de agent ativo":<br>3 - host autoregistrado.<br><br>Valores possíveis se `source` estiver definido como "evento interno":<br>0 - trigger;<br>4 - item;<br>5 - regra LLD.<br><br>Valores possíveis se `source` estiver definido como "evento criado na atualização do status do serviço":<br>6 - serviço.|
|objectid|ID|ID do objeto relacionado.|
|acknowledged|integer|Se o evento foi reconhecido.|
|clock|timestamp|Hora em que o evento foi criado.|
|ns|integer|Nanosegundos em que o evento foi criado.|
|name|string|Nome do evento resolvido.|
|value|integer|Estado do objeto relacionado.<br><br>Valores possíveis se `source` estiver definido como "evento criado por um trigger" ou "evento criado na atualização do status do serviço":<br>0 - OK;<br>1 - problema.<br><br>Valores possíveis se `source` estiver definido como "evento criado por uma regra de descoberta":<br>0 - host ou serviço ativo;<br>1 - host ou serviço inativo;<br>2 - host ou serviço descoberto;<br>3 - host ou serviço perdido.<br><br>Valores possíveis se `source` estiver definido como "evento interno":<br>0 - estado "normal";<br>1 - estado "desconhecido" ou "não suportado".<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `source` estiver definido como "evento criado por um trigger", "evento criado por uma regra de descoberta", "evento interno" ou "evento criado na atualização do status do serviço"|
|severity|integer|Gravidade atual do evento.<br><br>Valores possíveis:<br>0 - não classificado;<br>1 - informação;<br>2 - aviso;<br>3 - média;<br>4 - alta;<br>5 - desastre.|
|r\_eventid|ID|ID do evento de recuperação.|
|c\_eventid|ID|ID do evento que foi usado para sobrescrever (fechar) o evento atual sob a regra de correlação global. Veja `correlationid` para identificar a regra de correlação exata.<br>Este parâmetro só é definido quando o evento é fechado por regra de correlação global.|
|cause_eventid|ID|ID do evento de causa.|
|correlationid|ID|ID da regra de correlação que gerou o fechamento do problema.<br>Este parâmetro só é definido quando o evento é fechado por regra de correlação global.|
|userid|ID|ID do usuário que fechou o evento (se o evento foi fechado manualmente).|
|suppressed|integer|Se o evento está suprimido.<br><br>Valores possíveis:<br>0 - evento está em estado normal;<br>1 - evento está suprimido.|
|opdata|string|Dados operacionais com macros expandidas.|
|urls|array|[URLs de tipo de mídia](/manual/api/reference/problem/object#media-type-url) ativas.|

[comment]: # ({/8fec61d9-355941f0})

[comment]: # ({c550c09f-b89991b4})
### Tag de evento

O objeto de tag de evento possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag de evento.|
|value|string|Valor da tag de evento.|

[comment]: # ({/c550c09f-b89991b4})

[comment]: # ({e47be315-52ff7df7})
### URL do tipo de mídia

O objeto de URL do tipo de mídia possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|name|string|Nome da URL definida pelo tipo de mídia.|
|url|string|Valor da URL definida pelo tipo de mídia.|

Os resultados conterão entradas apenas para tipos de mídia ativos com entrada de menu de evento habilitada.
Macros usadas nas propriedades serão expandidas, mas se uma das propriedades contiver uma macro não expandida, ambas as propriedades serão excluídas dos resultados.
Para macros suportadas, consulte [*Macros suportadas*](/manual/appendix/macros/supported_by_location).

[comment]: # ({/e47be315-52ff7df7})
