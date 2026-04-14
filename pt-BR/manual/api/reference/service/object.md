[comment]: # aside: 1

[comment]: # ({9e9adb41-b1a89f1b})
# Objeto service

Os seguintes objetos estão diretamente relacionados à API `service`.

[comment]: # ({/9e9adb41-b1a89f1b})

[comment]: # ({92b0166a-5d7a3d70})
### Serviço

O objeto serviço possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|serviceid|ID|ID do serviço.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|algorithm|integer|Regra de cálculo de status. Aplicável apenas se existirem serviços filhos.<br><br>Valores possíveis:<br>0 - definir status como OK;<br>1 - mais crítico se todos os filhos tiverem problemas;<br>2 - mais crítico dos serviços filhos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|name|string|Nome do serviço.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|sortorder|integer|Posição do serviço usada para ordenação.<br><br>Valores possíveis: 0-999.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|weight|integer|Peso do serviço.<br><br>Valores possíveis: 0-1000000.<br><br>Padrão: 0.|
|propagation\_rule|integer|Regra de propagação de status.<br><br>Valores possíveis:<br>0 - *(padrão)* propagar o status do serviço como está - sem alterações;<br>1 - aumentar o status propagado por um determinado `propagation_value` (de 1 a 5 severidades);<br>2 - diminuir o status propagado por um determinado `propagation_value` (de 1 a 5 severidades);<br>3 - ignorar este serviço - o status não é propagado para o serviço pai;<br>4 - definir status fixo do serviço usando um determinado `propagation_value`.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `propagation_value` estiver definido|
|propagation\_value|integer|Valor de propagação de status.<br><br>Valores possíveis se `propagation_rule` estiver definido como "0" ou "3":<br>0 - Não classificado.<br><br>Valores possíveis se `propagation_rule` estiver definido como "1" ou "2":<br>1 - Informação;<br>2 - Aviso;<br>3 - Médio;<br>4 - Alto;<br>5 - Desastre.<br><br>Valores possíveis se `propagation_rule` estiver definido como "4":<br>-1 - OK;<br>0 - Não classificado;<br>1 - Informação;<br>2 - Aviso;<br>3 - Médio;<br>4 - Alto;<br>5 - Desastre.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `propagation_rule` estiver definido|
|status|integer|Se o serviço está em estado OK ou de problema.<br><br>Se o serviço estiver em estado de problema, `status` é igual a:<br>- a severidade do problema mais crítico;<br>- o status mais alto de um serviço filho em estado de problema.<br><br>Se o serviço estiver em estado OK, `status` é igual a: -1.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|description|string|Descrição do serviço.|
|uuid|string|Identificador único universal, usado para vincular serviços importados aos já existentes. Gerado automaticamente, se não fornecido.|
|created_at|integer|Timestamp Unix quando o serviço foi criado.|
|readonly|integer|Acesso ao serviço.<br><br>Valores possíveis:<br>0 - Leitura e escrita;<br>1 - Somente leitura.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/92b0166a-5d7a3d70})

[comment]: # ({dd16f497-c2041847})
### Regra de status

O objeto de regra de status possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|type|integer|Condição para definir o status (Novo status).<br><br>Valores possíveis:<br>0 - se pelo menos (N) serviços filhos tiverem status (Status) ou superior;<br>1 - se pelo menos (N%) dos serviços filhos tiverem status (Status) ou superior;<br>2 - se menos de (N) serviços filhos tiverem status (Status) ou inferior;<br>3 - se menos de (N%) dos serviços filhos tiverem status (Status) ou inferior;<br>4 - se o peso dos serviços filhos com status (Status) ou superior for pelo menos (W);<br>5 - se o peso dos serviços filhos com status (Status) ou superior for pelo menos (N%);<br>6 - se o peso dos serviços filhos com status (Status) ou inferior for menor que (W);<br>7 - se o peso dos serviços filhos com status (Status) ou inferior for menor que (N%).<br><br>Onde:<br>- N (W) é `limit_value`;<br>- (Status) é `limit_status`;<br>- (Novo status) é `new_status`.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|limit\_value|integer|Valor limite.<br><br>Valores possíveis:<br>- para N e W: 1-100000;<br>- para N%: 1-100.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|limit\_status|integer|Status limite.<br><br>Valores possíveis:<br>-1 - OK;<br>0 - Não classificado;<br>1 - Informação;<br>2 - Aviso;<br>3 - Médio;<br>4 - Alto;<br>5 - Desastre.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|new\_status|integer|Novo valor de status.<br><br>Valores possíveis:<br>0 - Não classificado;<br>1 - Informação;<br>2 - Aviso;<br>3 - Médio;<br>4 - Alto;<br>5 - Desastre.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/dd16f497-c2041847})

[comment]: # ({72128b59-c301cfb2})
### Tag de serviço

O objeto de tag de serviço possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag de serviço.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor da tag de serviço.|

[comment]: # ({/72128b59-c301cfb2})

[comment]: # ({56809270-e6daa7b4})
### Alarme de serviço

::: noteclassic
Alarmes de serviço não podem ser criados, atualizados ou excluídos diretamente via API do Zabbix.
:::

Os objetos de alarme de serviço representam uma mudança de estado do serviço. Eles possuem as seguintes propriedades.

|Propriedade |[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|clock|timestamp|Momento em que a mudança de estado do serviço ocorreu.|
|value|integer|Status do serviço.<br><br>Consulte a [propriedade `status` do serviço](object#service) para uma lista de valores possíveis.|

[comment]: # ({/56809270-e6daa7b4})

[comment]: # ({10d32ffb-6b88d3dc})
### Tag de problema

As tags de problema permitem vincular serviços a eventos de problema. O objeto de tag de problema possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag de problema.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|operator|integer|[Operador](/manual/it_services/service_tree#service-configuration) da condição de mapeamento.<br><br>Valores possíveis:<br>0 - *(padrão)* Igual;<br>2 - Contém.|
|value|string|Valor da tag de problema.|

[comment]: # ({/10d32ffb-6b88d3dc})
