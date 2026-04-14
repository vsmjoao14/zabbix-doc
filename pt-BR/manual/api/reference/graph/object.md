[comment]: # aside: 1

[comment]: # ({044b4a70-c0099aca})
# Objeto gráfico

Os seguintes objetos estão diretamente relacionados à API `graph`.

[comment]: # ({/044b4a70-c0099aca})

[comment]: # ({6018c584-9849a58f})
### Gráfico

O objeto gráfico possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|graphid|ID|ID do gráfico.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|height|integer|Altura do gráfico em pixels.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|name|string|Nome do gráfico.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|width|integer|Largura do gráfico em pixels.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|flags|integer|Origem do gráfico.<br><br>Valores possíveis:<br>0 - *(padrão)* um gráfico simples;<br>4 - um gráfico descoberto.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|graphtype|integer|Tipo de layout do gráfico.<br><br>Valores possíveis:<br>0 - *(padrão)* normal;<br>1 - empilhado;<br>2 - pizza;<br>3 - pizza explodida.|
|percent\_left|float|Percentil esquerdo.<br><br>Padrão: 0.|
|percent\_right|float|Percentil direito.<br><br>Padrão: 0.|
|show\_3d|integer|Se deve mostrar gráficos de pizza e pizza explodida em 3D.<br><br>Valores possíveis:<br>0 - *(padrão)* mostrar em 2D;<br>1 - mostrar em 3D.|
|show\_legend|integer|Se deve mostrar a legenda no gráfico.<br><br>Valores possíveis:<br>0 - ocultar;<br>1 - *(padrão)* mostrar.|
|show\_work\_period|integer|Se deve mostrar o período de trabalho no gráfico.<br><br>Valores possíveis:<br>0 - ocultar;<br>1 - *(padrão)* mostrar.|
|show\_triggers|integer|Se deve mostrar a linha do trigger no gráfico.<br><br>Valores possíveis:<br>0 - ocultar;<br>1 - *(padrão)* mostrar.|
|templateid|ID|ID do gráfico do template pai.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|yaxismax|float|O valor máximo fixo para o eixo Y.<br><br>Padrão: 100.|
|yaxismin|float|O valor mínimo fixo para o eixo Y.<br><br>Padrão: 0.|
|ymax\_itemid|ID|ID do item que é usado como valor máximo para o eixo Y.<br><br>Se um usuário não tiver acesso ao item especificado, o gráfico será renderizado como se `ymax_type` estivesse definido como "calculado".|
|ymax\_type|integer|Método de cálculo do valor máximo para o eixo Y.<br><br>Valores possíveis:<br>0 - *(padrão)* calculado;<br>1 - fixo;<br>2 - item.|
|ymin\_itemid|ID|ID do item que é usado como valor mínimo para o eixo Y.<br><br>Se um usuário não tiver acesso ao item especificado, o gráfico será renderizado como se `ymin_type` estivesse definido como "calculado".|
|ymin\_type|integer|Método de cálculo do valor mínimo para o eixo Y.<br><br>Valores possíveis:<br>0 - *(padrão)* calculado;<br>1 - fixo;<br>2 - item.|
|uuid|string|Identificador único universal, usado para vincular gráficos importados a já existentes. Gerado automaticamente, se não for fornecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se o gráfico pertencer a um template|

[comment]: # ({/6018c584-9849a58f})
