[comment]: # aside: 1

[comment]: # ({c7de0354-ac6966b9})
# Objeto template

Os seguintes objetos estão diretamente relacionados à API `template`.

[comment]: # ({/c7de0354-ac6966b9})

[comment]: # ({ea041584-ccfaad06})
### Template

O objeto template possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|templateid|ID|ID do template.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|host|string|Nome técnico do template.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|description|text|Descrição do template.|
|name|string|Nome visível do template.<br><br>Padrão: valor da propriedade `host`.|
|uuid|string|Identificador universal único, usado para vincular templates importados aos já existentes. Gerado automaticamente, se não for fornecido.|
|vendor_name|string|Nome do fornecedor do template.<br><br>Para operações de criação, tanto `vendor_name` quanto `vendor_version` devem ser definidos ou deixados em branco. Para operações de atualização, `vendor_version` pode ser deixado em branco se houver um valor no banco de dados.|
|vendor_version|string|Versão do fornecedor do template.<br><br>Para operações de criação, tanto `vendor_name` quanto `vendor_version` devem ser definidos ou deixados em branco. Para operações de atualização, `vendor_name` pode ser deixado em branco se houver um valor no banco de dados.|

[comment]: # ({/ea041584-ccfaad06})

[comment]: # ({0492b932-2248aef2})
### Tag de template

O objeto de tag de template possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag do template.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor da tag do template.|

[comment]: # ({/0492b932-2248aef2})
