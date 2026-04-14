[comment]: # aside: 1

[comment]: # ({47804e83-524e7e9d})
# Objeto de grupo de hosts

Os seguintes objetos estão diretamente relacionados à API `hostgroup`.

[comment]: # ({/47804e83-524e7e9d})

[comment]: # ({c3efa470-52ddc167})
### Grupo de hosts

O objeto grupo de hosts possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupid|ID|ID do grupo de hosts.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do grupo de hosts.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|flags|integer|Origem do grupo de hosts.<br><br>Valores possíveis:<br>0 - um grupo de hosts comum;<br>4 - um grupo de hosts descoberto.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|uuid|string|Identificador universal único, usado para vincular grupos de hosts importados aos já existentes. Gerado automaticamente, se não fornecido.|

[comment]: # ({/c3efa470-52ddc167})
