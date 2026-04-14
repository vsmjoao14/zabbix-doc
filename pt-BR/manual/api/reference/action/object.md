[comment]: # aside: 1

[comment]: # ({5fa5406d-502c65c3})
# > Objeto ação

Os objetos a seguir estão diretamente relacionados à API `ação`.

[comment]: # ({/5fa5406d-502c65c3})

[comment]: # ({cc3f51c7-73117797})
### Ação

O objeto action possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|actionid|ID|ID da ação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|esc\_period|string|Duração padrão do passo da operação. Deve ser de pelo menos 60 segundos. Aceita segundos, unidade de tempo com sufixo ou uma macro de usuário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `eventsource` estiver definido como "evento criado por um trigger", "evento interno" ou "evento criado na atualização do status do serviço"|
|eventsource|integer|Tipo de eventos que a ação irá manipular.<br><br>Consulte a [propriedade `source` do evento](/manual/api/reference/event/object#event) para uma lista de tipos de eventos suportados.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*<br>- *obrigatório* para operações de criação|
|name|string|Nome da ação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|status|integer|Se a ação está habilitada ou desabilitada.<br><br>Valores possíveis:<br>0 - *(padrão)* habilitada;<br>1 - desabilitada.|
|pause\_symptoms|integer|Se deve pausar a escalonamento se o evento for um evento de sintoma.<br><br>Valores possíveis:<br>0 - Não pausar escalonamento para problemas de sintoma;<br>1 - *(padrão)* Pausar escalonamento para problemas de sintoma.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `eventsource` estiver definido como "evento criado por um trigger"|
|pause\_suppressed|integer|Se deve pausar o escalonamento durante períodos de manutenção ou não.<br><br>Valores possíveis:<br>0 - Não pausar escalonamento;<br>1 - *(padrão)* Pausar escalonamento.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `eventsource` estiver definido como "evento criado por um trigger"|
|notify\_if\_canceled|integer|Se deve notificar quando o escalonamento for cancelado.<br><br>Valores possíveis:<br>0 - Não notificar quando o escalonamento for cancelado;<br>1 - *(padrão)* Notificar quando o escalonamento for cancelado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `eventsource` estiver definido como "evento criado por um trigger"|

[comment]: # ({/cc3f51c7-73117797})

[comment]: # ({59c01820-8757165b})
### Operação de ação

O objeto de operação de ação define uma operação que será executada
quando uma ação for executada. Possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|operationtype|integer|Tipo de operação.<br><br>Valores possíveis:<br>0 - enviar mensagem;<br>1 - script global;<br>2 - adicionar host;<br>3 - remover host;<br>4 - adicionar ao grupo de hosts;<br>5 - remover do grupo de hosts;<br>6 - vincular template;<br>7 - desvincular template;<br>8 - habilitar host;<br>9 - desabilitar host;<br>10 - definir modo de inventário do host;<br>13 - adicionar tags de host;<br>14 - remover tags de host.<br><br>Valores possíveis se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger" ou "evento criado na atualização do status do serviço":<br>0 - "enviar mensagem";<br>1 - "script global".<br><br>Valores possíveis se `eventsource` do [objeto Action](#action) estiver definido como "evento interno":<br>0 - "enviar mensagem".<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|esc\_period|string|Duração de um passo de escalonamento em segundos. Deve ser maior que 60 segundos. Aceita segundos, unidade de tempo com sufixo ou uma macro de usuário. Se definido como 0 ou 0s, o período de escalonamento padrão da ação será usado.<br><br>Padrão: 0s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", "evento interno" ou "evento criado na atualização do status do serviço"|
|esc\_step\_from|integer|Passo para iniciar o escalonamento.<br><br>Padrão: 1.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", "evento interno" ou "evento criado na atualização do status do serviço"|
|esc\_step\_to|integer|Passo para finalizar o escalonamento.<br><br>Padrão: 1.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", "evento interno" ou "evento criado na atualização do status do serviço"|
|evaltype|integer|Método de [avaliação de condição](/manual/config/notifications/action/conditions#type-of-calculation) da operação.<br><br>Valores possíveis:<br>0 - *(padrão)* E/Ou;<br>1 - E;<br>2 - Ou.|
|opcommand|object|Script global a ser executado.<br><br>O script global deve ter a propriedade `scriptid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "script global"|
|opcommand\_grp|array|Grupos de hosts para executar scripts globais.<br><br>Os grupos de hosts devem ter a propriedade `groupid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "script global" e `opcommand_hst` não estiver definido|
|opcommand\_hst|array|Host para executar scripts globais.<br><br>Os hosts devem ter a propriedade `hostid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "script global" e `opcommand_grp` não estiver definido|
|opconditions|array|Condições de operação usadas para ações de trigger.<br><br>O objeto de condição de operação é [descrito em detalhes abaixo](/manual/api/reference/action/object#action-operation-condition).|
|opgroup|array|Grupos de hosts para adicionar hosts.<br><br>Os grupos de hosts devem ter a propriedade `groupid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "adicionar ao grupo de hosts" ou "remover do grupo de hosts"|
|opmessage|object|Objeto contendo os dados sobre a mensagem enviada pela operação.<br><br>O objeto de mensagem de operação é [descrito em detalhes abaixo](/manual/api/reference/action/object#action-operation-message).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem"|
|opmessage\_grp|array|Grupos de usuários para enviar mensagens.<br><br>Os grupos de usuários devem ter a propriedade `usrgrpid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem" e `opmessage_usr` não estiver definido|
|opmessage\_usr|array|Usuários para enviar mensagens.<br><br>Os usuários devem ter a propriedade `userid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem" e `opmessage_grp` não estiver definido|
|optemplate|array|Templates para vincular aos hosts.<br><br>Os templates devem ter a propriedade `templateid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "vincular template" ou "desvincular template"|
|opinventory|object|Modo de inventário para definir no host.<br><br>O inventário deve ter a propriedade `inventory_mode` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "definir modo de inventário do host"|
|optag|array|Tags de host para adicionar ou remover.<br><br>As tags devem ter a propriedade `tag` definida.<br>A propriedade `value` é opcional. <br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `operationtype` estiver definido como "adicionar tags de host" ou "remover tags de host".|

[comment]: # ({/59c01820-8757165b})

[comment]: # ({2b6e61d1-4aeccf9f})
#### Mensagem de operação de ação

O objeto de mensagem de operação contém dados sobre a mensagem que será enviada pela operação. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|default\_msg|integer|Se deve usar o texto e o assunto padrão da mensagem de ação.<br><br>Valores possíveis:<br>0 - usar os dados da operação;<br>1 - *(padrão)* usar os dados do tipo de mídia.|
|mediatypeid|ID|ID do tipo de mídia que será usado para enviar a mensagem.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `operationtype` do [Objeto de operação de ação](#action-operation), [Objeto de operação de recuperação de ação](#action-recovery-operation) ou [Objeto de operação de atualização de ação](#action-update-operation) estiver definido como "enviar mensagem", ou se `operationtype` do [Objeto de operação de atualização de ação](#action-update-operation) estiver definido como "notificar todos os envolvidos"|
|message|string|Texto da mensagem da operação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `default_msg` estiver definido como "usar os dados da operação"|
|subject|string|Assunto da mensagem da operação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `default_msg` estiver definido como "usar os dados da operação"|

[comment]: # ({/2b6e61d1-4aeccf9f})

[comment]: # ({87768497-6762fd66})
#### Condição de operação de ação

O objeto de condição de operação de ação define uma condição que deve ser atendida para executar a operação atual. Possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|conditiontype|integer|Tipo de condição.<br><br>Valores possíveis:<br>14 - evento reconhecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor para comparar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|operator|integer|Operador da condição.<br><br>Valores possíveis:<br>0 - *(padrão)* =|

Os seguintes operadores e valores são suportados para cada tipo de condição de operação.

|Condição|Nome da condição|Operadores suportados|Valor esperado|
|---------|--------------|-------------------|--------------|
|14|Evento reconhecido|=|Se o evento foi reconhecido.<br><br>Valores possíveis:<br>0 - não reconhecido;<br>1 - reconhecido.|

[comment]: # ({/87768497-6762fd66})

[comment]: # ({fe3a08b5-d1e6762b})
### Operação de recuperação de ação

O objeto de operação de recuperação de ação define uma operação que será executada quando um problema for resolvido.
As operações de recuperação são possíveis **apenas** para ações de trigger, internas e de serviço.
Possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|operationtype|integer|Tipo de operação.<br><br>Valores possíveis se o `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger" ou "evento criado na atualização do status do serviço":<br>0 - enviar mensagem;<br>1 - script global;<br>11 - notificar todos os envolvidos.<br><br>Valores possíveis se o `eventsource` do [objeto Action](#action) estiver definido como "evento interno":<br>0 - enviar mensagem;<br>11 - notificar todos os envolvidos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|opcommand|object|Script global a ser executado.<br><br>O script global deve ter a propriedade `scriptid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "script global"|
|opcommand\_grp|array|Grupos de hosts para executar scripts globais.<br><br>Os grupos de hosts devem ter a propriedade `groupid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se o `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", e `operationtype` estiver definido como "script global", e `opcommand_hst` não estiver definido|
|opcommand\_hst|array|Host para executar scripts globais.<br><br>Os hosts devem ter a propriedade `hostid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se o `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", e `operationtype` estiver definido como "script global", e `opcommand_grp` não estiver definido|
|opmessage|object|Objeto contendo os dados sobre a mensagem enviada pela operação de recuperação.<br><br>O objeto de mensagem de operação é [descrito em detalhes acima](/manual/api/reference/action/object#action-operation-message).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem"|
|opmessage\_grp|array|Grupos de usuários para enviar mensagens.<br><br>Os grupos de usuários devem ter a propriedade `usrgrpid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem" e `opmessage_usr` não estiver definido|
|opmessage\_usr|array|Usuários para enviar mensagens.<br><br>Os usuários devem ter a propriedade `userid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem" e `opmessage_grp` não estiver definido|

[comment]: # ({/fe3a08b5-d1e6762b})

[comment]: # ({37748b62-f41f59ea})
### Operação de atualização de ação

O objeto de operação de atualização de ação define uma operação que será executada quando um problema for atualizado
(comentado, reconhecido, severidade alterada ou fechado manualmente).
As operações de atualização são possíveis **apenas** para ações de trigger e serviço.
Possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|operationtype|integer|Tipo de operação.<br><br>Valores possíveis:<br>0 - enviar mensagem;<br>1 - script global;<br>12 - notificar todos os envolvidos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|opcommand|object|Script global a ser executado.<br><br>O script global deve ter a propriedade `scriptid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "script global"|
|opcommand\_grp|array|Grupos de hosts para executar scripts globais.<br><br>Os grupos de hosts devem ter a propriedade `groupid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", e `operationtype` estiver definido como "script global", e `opcommand_hst` não estiver definido|
|opcommand\_hst|array|Host para executar scripts globais.<br><br>Os hosts devem ter a propriedade `hostid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", e `operationtype` estiver definido como "script global", e `opcommand_grp` não estiver definido|
|opmessage|object|Objeto contendo os dados sobre a mensagem enviada pela operação de atualização.<br><br>O objeto de mensagem de operação é [descrito em detalhes acima](/manual/api/reference/action/object#action-operation-message).|
|opmessage\_grp|array|Grupos de usuários para enviar mensagens.<br><br>Os grupos de usuários devem ter a propriedade `usrgrpid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem" e `opmessage_usr` não estiver definido|
|opmessage\_usr|array|Usuários para enviar mensagens.<br><br>Os usuários devem ter a propriedade `userid` definida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operationtype` estiver definido como "enviar mensagem" e `opmessage_grp` não estiver definido|

[comment]: # ({/37748b62-f41f59ea})

[comment]: # ({aeaafcdb-0d8b3bb1})
### Filtro de ação

O objeto de filtro de ação define um conjunto de condições que devem ser atendidas para executar as operações de ação configuradas. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|conditions|array|Conjunto de [condições de filtro](#action-filter-condition) a serem usadas para filtrar os resultados. As condições serão classificadas na ordem de sua colocação na fórmula.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|evaltype|integer|[Método de avaliação](/manual/config/notifications/action/conditions#type-of-calculation) da condição do filtro.<br><br>Valores possíveis:<br>0 - E/OU;<br>1 - E;<br>2 - OU;<br>3 - Expressão personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|eval\_formula|string|Expressão gerada que será usada para avaliar as condições do filtro. A expressão contém IDs que fazem referência a condições de filtro específicas por seu `formulaid`. O valor de `eval_formula` é igual ao valor de `formula` para filtros com uma expressão personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|formula|string|Expressão definida pelo usuário a ser usada para avaliar as condições de filtros com uma expressão personalizada. A expressão deve conter IDs que fazem referência a condições de filtro específicas por seu `formulaid`. Os IDs usados na expressão devem corresponder exatamente aos definidos nas condições do filtro: nenhuma condição pode permanecer não utilizada ou omitida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `evaltype` estiver definido como "expressão personalizada"|

[comment]: # ({/aeaafcdb-0d8b3bb1})

[comment]: # ({2cc23997-dd860074})
#### Condição do filtro de ação

O objeto de condição do filtro de ação define uma condição específica que
deve ser verificada antes de executar as operações da ação.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|conditiontype|integer|Tipo de condição.<br><br>Valores possíveis se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger":<br>0 - grupo de hosts;<br>1 - host;<br>2 - trigger;<br>3 - nome do evento;<br>4 - severidade do trigger;<br>6 - período de tempo;<br>13 - template de host;<br>16 - problema está suprimido;<br>25 - tag do evento;<br>26 - valor da tag do evento.<br><br>Valores possíveis se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por uma regra de descoberta":<br>7 - IP do host;<br>8 - tipo de serviço descoberto;<br>9 - porta do serviço descoberto;<br>10 - status da descoberta;<br>11 - duração do tempo de atividade ou inatividade;<br>12 - valor recebido;<br>18 - regra de descoberta;<br>19 - verificação de descoberta;<br>20 - proxy;<br>21 - objeto de descoberta.<br><br>Valores possíveis se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por autoregistro de agent ativo":<br>20 - proxy;<br>22 - nome do host;<br>24 - metadados do host.<br><br>Valores possíveis se `eventsource` do [objeto Action](#action) estiver definido como "evento interno":<br>0 - grupo de hosts;<br>1 - host;<br>13 - template de host;<br>23 - tipo de evento;<br>25 - tag do evento;<br>26 - valor da tag do evento.<br><br>Valores possíveis se `eventsource` do [objeto Action](#action) estiver definido como "evento criado na atualização do status do serviço":<br>25 - tag do evento;<br>26 - valor da tag do evento;<br>27 - serviço;<br>28 - nome do serviço.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor para comparar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value2|string|Valor secundário para comparar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `eventsource` do [objeto Action](#action) estiver definido como "evento criado por um trigger", `conditiontype` estiver definido como qualquer valor possível para ações de trigger, e o tipo de condição (veja abaixo) for "26"<br>- *obrigatório* se `eventsource` do [objeto Action](#action) estiver definido como "evento interno", `conditiontype` estiver definido como qualquer valor possível para ações internas, e o tipo de condição (veja abaixo) for "26"<br>- *obrigatório* se `eventsource` do [objeto Action](#action) estiver definido como "evento criado na atualização do status do serviço", `conditiontype` estiver definido como qualquer valor possível para ações de serviço, e o tipo de condição (veja abaixo) for "26"|
|formulaid|string|ID único arbitrário que é usado para referenciar a condição a partir de uma expressão personalizada. Só pode conter letras maiúsculas. O ID deve ser definido pelo usuário ao modificar as condições do filtro, mas será gerado novamente ao solicitá-las posteriormente.|
|operator|integer|[Operador](/manual/config/notifications/action/conditions) da condição.<br><br>Valores possíveis:<br>0 - *(padrão)* igual;<br>1 - diferente;<br>2 - contém;<br>3 - não contém;<br>4 - em;<br>5 - maior ou igual;<br>6 - menor ou igual;<br>7 - não está em;<br>8 - corresponde;<br>9 - não corresponde;<br>10 - Sim;<br>11 - Não.|

::: notetip
Para entender melhor como usar filtros com vários
tipos de expressões, veja exemplos nas páginas dos métodos
[action.get](get#retrieve-discovery-actions) e
[action.create](create#using-a-custom-expression-filter).
:::

Os seguintes operadores e valores são suportados para cada tipo de condição.

|Condição|Nome da condição|Operadores suportados|Valor esperado|
|-|--|--|------|
|0|Grupo de hosts|igual,<br> diferente|ID do grupo de hosts.|
|1|Host|igual,<br> diferente|ID do host.|
|2|Trigger|igual,<br> diferente|ID do trigger.|
|3|Nome do evento|contém,<br> não contém|Nome do evento.|
|4|Severidade do trigger|igual,<br> diferente,<br> maior ou igual,<br> menor ou igual|Severidade do trigger. Consulte a [propriedade `severity` do trigger](/manual/api/reference/trigger/object#trigger) para uma lista de severidades de trigger suportadas.|
|5|Valor do trigger|igual|Valor do trigger. Consulte a [propriedade `value` do trigger](/manual/api/reference/trigger/object#trigger) para uma lista de valores de trigger suportados.|
|6|Período de tempo|em, não está em|Momento em que o evento foi disparado como um [período de tempo](/manual/appendix/time_period).|
|7|IP do host|igual,<br> diferente|Um ou vários intervalos de IP para verificar, separados por vírgulas. Consulte a seção [configuração de descoberta de rede](/manual/discovery/network_discovery/rule) para mais informações sobre os formatos suportados de intervalos de IP.|
|8|Tipo de serviço descoberto|igual,<br> diferente|Tipo de serviço descoberto. O tipo de serviço corresponde ao tipo da verificação de descoberta usada para detectar o serviço. Consulte a [propriedade `type` da verificação de descoberta](/manual/api/reference/dcheck/object#discovery-check) para uma lista de tipos suportados.|
|9|Porta do serviço descoberto|igual,<br> diferente|Uma ou várias faixas de portas, separadas por vírgulas.|
|10|Status da descoberta|igual|Status de um objeto descoberto.<br><br>Valores possíveis:<br>0 - host ou serviço ativo;<br>1 - host ou serviço inativo;<br>2 - host ou serviço descoberto;<br>3 - host ou serviço perdido.|
|11|Duração do tempo de atividade ou inatividade|maior ou igual,<br> menor ou igual|Tempo indicando há quanto tempo o objeto descoberto está no status atual em segundos.|
|12|Valores recebidos|igual,<br> diferente,<br> maior ou igual,<br> menor ou igual,<br> contém,<br> não contém|Valor retornado ao executar uma verificação de descoberta de agent Zabbix, SNMPv1, SNMPv2 ou SNMPv3.|
|13|Template de host|igual,<br> diferente|ID do template vinculado.|
|16|Problema está suprimido|Sim, Não|Nenhum valor necessário: usar o operador "Sim" significa que o problema deve ser suprimido, "Não" - não suprimido.|
|18|Regra de descoberta|igual,<br> diferente|ID da regra de descoberta.|
|19|Verificação de descoberta|igual,<br> diferente|ID da verificação de descoberta.|
|20|Proxy|igual,<br> diferente|ID do proxy.|
|21|Objeto de descoberta|igual|Tipo de objeto que disparou o evento de descoberta.<br><br>Valores possíveis:<br>1 - host descoberto;<br>2 - serviço descoberto.|
|22|Nome do host|contém,<br> não contém,<br> corresponde,<br> não corresponde|Nome do host.<br>O uso de uma expressão regular é suportado para os operadores *corresponde* e *não corresponde* em condições de autoregistro.|
|23|Tipo de evento|igual|Evento interno específico.<br><br>Valores possíveis:<br>0 - item em estado "não suportado";<br>1 - item em estado "normal";<br>2 - regra LLD em estado "não suportado";<br>3 - regra LLD em estado "normal";<br>4 - trigger em estado "desconhecido";<br>5 - trigger em estado "normal".|
|24|Metadados do host|contém,<br> não contém,<br> corresponde,<br> não corresponde|Metadados do host autoregistrado.<br>O uso de uma expressão regular é suportado para os operadores *corresponde* e *não corresponde*.|
|25|Tag|igual,<br> diferente,<br> contém,<br> não contém|Tag do evento.|
|26|Valor da tag|igual,<br> diferente,<br> contém,<br> não contém|Valor da tag do evento.|
|27|Serviço|igual,<br> diferente|ID do serviço.|
|28|Nome do serviço|igual,<br> diferente|Nome do serviço.|

[comment]: # ({/2cc23997-dd860074})
