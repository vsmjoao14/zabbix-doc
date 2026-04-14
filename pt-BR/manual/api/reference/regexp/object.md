[comment]: # aside: 1

[comment]: # ({d4b8a983-da0b13a3})
# Objeto de expressão regular

Os seguintes objetos estão diretamente relacionados à API `regexp`.

[comment]: # ({/d4b8a983-da0b13a3})

[comment]: # ({31916b65-37784778})
### Expressão regular

O objeto de expressão regular global possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|regexpid|ID|ID da expressão regular.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome da expressão regular.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|test\_string|string|String de teste.|

[comment]: # ({/31916b65-37784778})

[comment]: # ({5e91d589-ecdb1dfd})
### Expressões

O objeto de expressões possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|expression|string|Expressão regular.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|expression\_type|integer|Tipo de expressão regular.<br><br>Valores possíveis:<br>0 - String de caracteres incluída;<br>1 - Qualquer string de caracteres incluída;<br>2 - String de caracteres não incluída;<br>3 - Resultado é VERDADEIRO;<br>4 - Resultado é FALSO.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|exp\_delimiter|string|Delimitador de expressão.<br><br>Valor padrão: `","`.<br><br>Valores possíveis: `","` ou `"."`, ou `"/"`.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `expression_type` estiver definido como "Qualquer string de caracteres incluída"|
|case\_sensitive|integer|Sensibilidade a maiúsculas/minúsculas.<br><br>Valor padrão: `0`.<br><br>Valores possíveis:<br>0 - Não diferencia maiúsculas de minúsculas;<br>1 - Diferencia maiúsculas de minúsculas.|

[comment]: # ({/5e91d589-ecdb1dfd})
