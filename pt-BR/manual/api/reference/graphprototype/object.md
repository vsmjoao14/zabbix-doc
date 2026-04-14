[comment]: # aside: 1

[comment]: # ({e35608de-07413af4})
# Objeto de protótipo de gráfico

Os seguintes objetos estão diretamente relacionados à API `graphprototype`.

[comment]: # ({/e35608de-07413af4})

[comment]: # ({db2d995e-c613d83a})
### Protótipo de gráfico

O objeto protótipo de gráfico possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|graphid|ID|ID do protótipo de gráfico.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|height|integer|Altura do protótipo de gráfico em pixels.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|name|string|Nome do protótipo de gráfico.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|width|integer|Largura do protótipo de gráfico em pixels.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|graphtype|integer|Tipo de layout do protótipo de gráfico.<br><br>Valores possíveis:<br>0 - *(padrão)* normal;<br>1 - empilhado;<br>2 - pizza;<br>3 - pizza explodida.|
|percent\_left|float|Percentil esquerdo.<br><br>Padrão: 0.|
|percent\_right|float|Percentil direito.<br><br>Padrão: 0.|
|show\_3d|integer|Se deve exibir gráficos de pizza e pizza explodida descobertos em 3D.<br><br>Valores possíveis:<br>0 - *(padrão)* exibir em 2D;<br>1 - exibir em 3D.|
|show\_legend|integer|Se deve exibir a legenda no gráfico descoberto.<br><br>Valores possíveis:<br>0 - ocultar;<br>1 - *(padrão)* exibir.|
|show\_work\_period|integer|Se deve exibir o período de trabalho no gráfico descoberto.<br><br>Valores possíveis:<br>0 - ocultar;<br>1 - *(padrão)* exibir.|
|templateid|ID|ID do protótipo de gráfico do template pai.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|yaxismax|float|O valor máximo fixo para o eixo Y.|
|yaxismin|float|O valor mínimo fixo para o eixo Y.|
|ymax\_itemid|ID|ID do item que é usado como valor máximo para o eixo Y.<br><br>Se um usuário não tiver acesso ao item especificado, o gráfico será renderizado como se `ymax_type` estivesse definido como "calculado".|
|ymax\_type|integer|Método de cálculo do valor máximo para o eixo Y.<br><br>Valores possíveis:<br>0 - *(padrão)* calculado;<br>1 - fixo;<br>2 - item.|
|ymin\_itemid|ID|ID do item que é usado como valor mínimo para o eixo Y.<br><br>Se um usuário não tiver acesso ao item especificado, o gráfico será renderizado como se `ymin_type` estivesse definido como "calculado".|
|ymin\_type|integer|Método de cálculo do valor mínimo para o eixo Y.<br><br>Valores possíveis:<br>0 - *(padrão)* calculado;<br>1 - fixo;<br>2 - item.|
|discover|integer|Status de descoberta do protótipo de gráfico.<br><br>Valores possíveis:<br>0 - *(padrão)* novos gráficos serão descobertos;<br>1 - novos gráficos não serão descobertos e os gráficos existentes serão marcados como perdidos.|
|uuid|string|Identificador único universal, usado para vincular protótipos de gráficos importados aos já existentes. Gerado automaticamente, se não fornecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se o protótipo de gráfico pertencer a um template|

[comment]: # ({/db2d995e-c613d83a})
