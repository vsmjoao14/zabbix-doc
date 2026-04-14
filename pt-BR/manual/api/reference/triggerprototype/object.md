[comment]: # aside: 1

[comment]: # ({1be9eba8-86ab9f61})
# Objeto de protótipo de trigger

Os seguintes objetos estão diretamente relacionados à API `triggerprototype`.

[comment]: # ({/1be9eba8-86ab9f61})

[comment]: # ({c44516df-bdd02d4b})
### Protótipo de trigger

O objeto de protótipo de trigger possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|triggerid|ID|ID do protótipo de trigger.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|description|string|Nome do protótipo de trigger.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|expression|string|Expressão do trigger.<br><br>Deve conter pelo menos um protótipo de item.<br>Protótipos de item com `value_type` definido como `5` (binário) não podem ser usados em expressões de trigger.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|event\_name|string|Nome do evento gerado pelo trigger.|
|opdata|string|Dados operacionais.|
|comments|string|Comentários adicionais para o protótipo de trigger.|
|priority|integer|Severidade do protótipo de trigger.<br><br>Valores possíveis:<br>0 - *(padrão)* não classificado;<br>1 - informação;<br>2 - aviso;<br>3 - médio;<br>4 - alto;<br>5 - desastre.|
|status|integer|Se o protótipo de trigger está habilitado ou desabilitado.<br><br>Valores possíveis:<br>0 - *(padrão)* habilitado;<br>1 - desabilitado.|
|templateid|ID|ID do protótipo de trigger do template pai.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|type|integer|Se o protótipo de trigger pode gerar múltiplos eventos de problema.<br><br>Valores possíveis:<br>0 - *(padrão)* não gerar múltiplos eventos;<br>1 - gerar múltiplos eventos.|
|url|string|URL associada ao protótipo de trigger.|
|url_name|string|Rótulo para a URL associada ao protótipo de trigger.|
|recovery\_mode|integer|Modo de geração do evento OK.<br><br>Valores possíveis:<br>0 - *(padrão)* Expressão;<br>1 - Expressão de recuperação;<br>2 - Nenhum.|
|recovery\_expression|string|Expressão de recuperação do trigger.<br><br>Deve conter pelo menos um protótipo de item.<br>Protótipos de item com `value_type` definido como `5` (binário) não podem ser usados em expressões de recuperação de trigger.|
|correlation\_mode|integer|Evento OK fecha.<br><br>Valores possíveis:<br>0 - *(padrão)* Todos os problemas;<br>1 - Todos os problemas se os valores das tags coincidirem.|
|correlation\_tag|string|Tag para correspondência.|
|manual\_close|integer|Permitir fechamento manual.<br><br>Valores possíveis:<br>0 - *(padrão)* Não;<br>1 - Sim.|
|discover|integer|Status de descoberta do protótipo de trigger.<br><br>Valores possíveis:<br>0 - *(padrão)* novos triggers serão descobertos;<br>1 - novos triggers não serão descobertos e triggers existentes serão marcados como perdidos.|
|uuid|string|Identificador único universal, usado para vincular protótipos de trigger importados aos já existentes. Gerado automaticamente, se não fornecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se o protótipo de trigger pertencer a um template|

[comment]: # ({/c44516df-bdd02d4b})

[comment]: # ({f84e0497-efc78bd6})
### Tag de protótipo de trigger

O objeto de tag de protótipo de trigger possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag do protótipo de trigger.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor da tag do protótipo de trigger.|

[comment]: # ({/f84e0497-efc78bd6})
