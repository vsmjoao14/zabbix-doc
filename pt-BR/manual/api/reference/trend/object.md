[comment]: # aside: 1

[comment]: # ({42464420-915ea6d8})
# Objeto de tendência

Os seguintes objetos estão diretamente relacionados à API `trend`.

::: noteclassic
Os objetos de tendência diferem dependendo do tipo de informação do item. Eles são criados pelo Zabbix server e não podem ser modificados via API.
:::

[comment]: # ({/42464420-915ea6d8})

[comment]: # ({4ac9a891-bf6c9e59})
### Tendência de ponto flutuante

O objeto de tendência de ponto flutuante possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|clock|timestamp|Timestamp de uma hora para a qual o valor foi calculado. Por exemplo, o timestamp "04:00:00" significa valores calculados para o período "04:00:00-04:59:59".|
|itemid|ID|ID do item relacionado.|
|num|integer|Número de valores que estavam disponíveis para a hora.|
|value\_min|float|Valor mínimo por hora.|
|value\_avg|float|Valor médio por hora.|
|value\_max|float|Valor máximo por hora.|

[comment]: # ({/4ac9a891-bf6c9e59})

[comment]: # ({a1abe4b6-fa526f68})
### Tendência de inteiro

O objeto de tendência de inteiro possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|clock|timestamp|Timestamp de uma hora para a qual o valor foi calculado. Por exemplo, o timestamp "04:00:00" significa valores calculados para o período "04:00:00-04:59:59".|
|itemid|ID|ID do item relacionado.|
|num|integer|Número de valores que estavam disponíveis para a hora.|
|value\_min|integer|Valor mínimo por hora.|
|value\_avg|integer|Valor médio por hora.|
|value\_max|integer|Valor máximo por hora.|

[comment]: # ({/a1abe4b6-fa526f68})
