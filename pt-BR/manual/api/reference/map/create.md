[comment]: # ({0067e4a0-0067e4a0})
# map.create

[comment]: # ({/0067e4a0-0067e4a0})

[comment]: # ({0fca4fb7-279559e4})
### Descrição

`object map.create(object/array maps)`

Este método permite criar novos mapas.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/0fca4fb7-279559e4})

[comment]: # ({33cc3b82-73d879ea})
### Parâmetros

`(object/array)` Mapas a serem criados.

Além das [propriedades padrão do mapa](object#map), o método
aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|links|array|[Links do mapa](/manual/api/reference/map/object#map-link) a serem criados no mapa.|
|selements|array|[Elementos do mapa](/manual/api/reference/map/object#map-element) a serem criados no mapa.|
|urls|array|[URLs do mapa](/manual/api/reference/map/object#map-url) a serem criadas no mapa.|
|users|array|[Compartilhamentos de usuário do mapa](/manual/api/reference/map/object#map-user) a serem criados no mapa.|
|userGroups|array|[Compartilhamentos de grupo de usuários do mapa](/manual/api/reference/map/object#map-user-group) a serem criados no mapa.|
|shapes|array|[Formas do mapa](/manual/api/reference/map/object#map-shapes) a serem criadas no mapa.|
|lines|array|[Linhas do mapa](/manual/api/reference/map/object#map-lines) a serem criadas no mapa.|

::: notetip
Para criar links de mapa, você precisará definir um `selementid` de elemento de mapa
para um valor arbitrário e, em seguida, usar esse valor para referenciar
esse elemento nas propriedades `selementid1` ou `selementid2` dos links.
Quando o elemento for criado, esse valor será substituído pelo
ID correto gerado pelo Zabbix. [Veja o
exemplo.](create#create-a-host-map)
:::

[comment]: # ({/33cc3b82-73d879ea})

[comment]: # ({2e617567-2e617567})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos mapas criados na propriedade `sysmapids`. A ordem dos IDs retornados corresponde à ordem dos mapas passados.

[comment]: # ({/2e617567-2e617567})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({0b0f72b1-584ef8f6})
#### Criar um mapa vazio

Crie um mapa sem elementos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "map.create",
    "params": {
        "name": "Map",
        "width": 600,
        "height": 600
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "sysmapids": [
            "8"
        ]
    },
    "id": 1
}
```

[comment]: # ({/0b0f72b1-584ef8f6})

[comment]: # ({80c143be-e32540ab})
#### Criar um mapa de host

Crie um mapa com dois elementos de host e um link entre eles. Observe o uso de valores temporários "selementid1" e "selementid2" no objeto de link do mapa para se referir aos elementos do mapa.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "map.create",
    "params": {
        "name": "Host map",
        "width": 600,
        "height": 600,
        "selements": [
            {
                "selementid": "1",
                "elements": [
                    {"hostid": "1033"}
                ],
                "elementtype": 0,
                "iconid_off": "2"
            },

            {
                "selementid": "2",
                "elements": [
                    {"hostid": "1037"}
                ],
                "elementtype": 0,
                "iconid_off": "2"
            }
        ],
        "links": [
            {
                "selementid1": "1",
                "selementid2": "2"
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "sysmapids": [
            "9"
        ]
    },
    "id": 1
}
```

[comment]: # ({/80c143be-e32540ab})

[comment]: # ({3ba12e07-9a8ffa0d})
#### Criar um mapa de triggers

Crie um mapa com um elemento de trigger, que contém dois triggers.

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "map.create",
    "params": {
        "name": "Trigger map",
        "width": 600,
        "height": 600,
        "selements": [
            {
                "elements": [
                    {"triggerid": "12345"},
                    {"triggerid": "67890"}
                ],
                "elementtype": 2,
                "iconid_off": "2"
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "sysmapids": [
            "10"
        ]
    },
    "id": 1
}
```

[comment]: # ({/3ba12e07-9a8ffa0d})

[comment]: # ({02133606-d8024143})
#### Compartilhamento de mapa

Crie um mapa com dois tipos de compartilhamento (usuário e grupo de usuários).

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "map.create",
    "params": {
        "name": "Map sharing",
        "width": 600,
        "height": 600,
        "users": [
            {
                "userid": "4",
                "permission": "3"
            }
        ],
        "userGroups": [
            {
                "usrgrpid": "7",
                "permission": "2"
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "sysmapids": [
            "9"
        ]
    },
    "id": 1
}
```

[comment]: # ({/02133606-d8024143})

[comment]: # ({5865612b-2fa44a8b})
#### Formas do mapa

Crie um mapa com o título do nome do mapa.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "map.create",
    "params": {
        "name": "Host map",
        "width": 600,
        "height": 600,
        "shapes": [
            {
                "type": 0,
                "x": 0,
                "y": 0,
                "width": 600,
                "height": 11,
                "text": "{MAP.NAME}"
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "sysmapids": [
            "10"
        ]
    },
    "id": 1
}
```

[comment]: # ({/5865612b-2fa44a8b})

[comment]: # ({0fa9ab90-5aa58242})
#### Linhas do mapa

Crie uma linha de mapa.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "map.create",
    "params": {
        "name": "Map API lines",
        "width": 500,
        "height": 500,
        "lines": [
            {
                "x1": 30,
                "y1": 10,
                "x2": 100,
                "y2": 50,
                "line_type": 1,
                "line_width": 10,
                "line_color": "009900"
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "sysmapids": [
            "11"
        ]
    },
    "id": 1
}
```

[comment]: # ({/0fa9ab90-5aa58242})

[comment]: # ({225974d1-436079d5})
### Veja também

-   [Elemento de mapa](object#map-element)
-   [Link de mapa](object#map-link)
-   [URL de mapa](object#map-url)
-   [Usuário de mapa](object#map-user)
-   [Grupo de usuários de mapa](object#map-user-group)
-   [Forma de mapa](object#map-shapes)
-   [Linha de mapa](object#map-lines)

[comment]: # ({/225974d1-436079d5})

[comment]: # ({a9533b09-a9533b09})
### Fonte

CMap::create() in *ui/include/classes/api/services/CMap.php*.

[comment]: # ({/a9533b09-a9533b09})
