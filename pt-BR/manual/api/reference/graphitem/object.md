[comment]: # aside: 1

[comment]: # ({79b584ee-168caa7a})
# Objeto de item de gráfico

Os seguintes objetos estão diretamente relacionados à API `graphitem`.

[comment]: # ({/79b584ee-168caa7a})

[comment]: # ({1071228f-f6083c57})
### Item de gráfico

::: noteclassic
Os itens de gráfico só podem ser modificados via a API `graph`.
:::

O objeto de item de gráfico possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|gitemid|ID|ID do item de gráfico.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|color|string|Cor de desenho do item de gráfico como um código de cor hexadecimal.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|itemid|ID|ID do item.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|calc\_fnc|integer|Valor do item que será exibido.<br><br>Valores possíveis:<br>1 - valor mínimo;<br>2 - *(padrão)* valor médio;<br>4 - valor máximo;<br>7 - todos os valores;<br>9 - último valor, usado apenas por gráficos de pizza e gráficos explodidos.|
|drawtype|integer|Estilo de desenho do item de gráfico.<br><br>Valores possíveis:<br>0 - *(padrão)* linha;<br>1 - região preenchida;<br>2 - linha em negrito;<br>3 - ponto;<br>4 - linha tracejada;<br>5 - linha em gradiente.|
|graphid|ID|ID do gráfico ao qual o item de gráfico pertence.|
|sortorder|integer|Posição do item no gráfico.<br><br>Padrão: começa com "0" e aumenta em um a cada entrada.|
|type|integer|Tipo de item de gráfico.<br><br>Valores possíveis:<br>0 - *(padrão)* simples;<br>2 - soma do gráfico, usado apenas por gráficos de pizza e gráficos explodidos.|
|yaxisside|integer|Lado do gráfico onde a escala Y do item de gráfico será desenhada.<br><br>Valores possíveis:<br>0 - *(padrão)* lado esquerdo;<br>1 - lado direito.|

[comment]: # ({/1071228f-f6083c57})
