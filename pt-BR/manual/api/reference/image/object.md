[comment]: # aside: 1

[comment]: # ({b01f8696-e9ddc4ef})
# Objeto image

Os seguintes objetos estão diretamente relacionados à API `image`.

[comment]: # ({/b01f8696-e9ddc4ef})

[comment]: # ({40111e0a-eee50efa})
### Imagem

O objeto imagem possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|imageid|ID|ID da imagem.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome da imagem.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|imagetype|integer|Tipo de imagem.<br><br>Valores possíveis:<br>1 - *(padrão)* ícone;<br>2 - imagem de fundo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*<br>- *obrigatório* para operações de criação|
|image|string|Imagem codificada em Base64.<br>O tamanho máximo da imagem codificada é de 1 MB. O tamanho máximo pode ser ajustado alterando o valor da constante `ZBX_MAX_IMAGE_SIZE`.<br>Formatos de imagem suportados: PNG, JPEG, GIF e WebP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|

[comment]: # ({/40111e0a-eee50efa})
