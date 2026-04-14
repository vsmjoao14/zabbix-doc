[comment]: # aside: 1

[comment]: # ({92410f69-b72559a5})
# Objeto de mapa de ícones

Os seguintes objetos estão diretamente relacionados à API `iconmap`.

[comment]: # ({/92410f69-b72559a5})

[comment]: # ({69aec8f8-74882a27})
### Mapa de ícones

O objeto mapa de ícones possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|iconmapid|ID|ID do mapa de ícones.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|default\_iconid|ID|ID do ícone padrão.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|name|string|Nome do mapa de ícones.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|

[comment]: # ({/69aec8f8-74882a27})

[comment]: # ({f4e18683-e88b40af})
### Mapeamento de ícones

O objeto de mapeamento de ícones define um ícone específico a ser usado para hosts
com um determinado valor de campo de inventário. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|iconid|ID|ID do ícone usado pelo mapeamento de ícones.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|expression|string|Expressão para comparar com o campo de inventário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|inventory\_link|integer|ID do campo de inventário do host.<br><br>Consulte o [objeto de inventário do host](/manual/api/reference/host/object#host-inventory) para obter uma lista de campos de inventário suportados.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|sortorder|integer|Posição do mapeamento de ícones no mapa de ícones.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/f4e18683-e88b40af})
