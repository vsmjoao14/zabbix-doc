[comment]: # ({acf00dc8-acf00dc8})
# regexp.create

[comment]: # ({/acf00dc8-acf00dc8})

[comment]: # ({7f99f0b4-3c60fab5})
### Descrição

`object regexp.create(object/array regularExpressions)`

Este método permite criar novas expressões regulares globais.

::: noteclassic
Este método está disponível apenas para tipos de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/7f99f0b4-3c60fab5})

[comment]: # ({fe0b3b61-f518ef9f})
### Parâmetros

`(object/array)` Expressões regulares a serem criadas.

Além das [propriedades padrão](object), o método aceita
os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|expressions|array|Opções de [expressões](/manual/api/reference/regexp/object#expressions).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/fe0b3b61-f518ef9f})

[comment]: # ({f0011f1b-f0011f1b})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs das expressões regulares criadas sob a propriedade `regexpids`.

[comment]: # ({/f0011f1b-f0011f1b})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({87169e24-3d653b4d})
#### Criando uma nova expressão regular global.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "regexp.create",
    "params": {
      "name": "Storage devices for SNMP discovery",
      "test_string": "/boot",
      "expressions": [
        {
          "expression": "^(Physical memory|Virtual memory|Memory buffers|Cached memory|Swap space)$",
          "expression_type": "4",
          "case_sensitive": "1"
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
        "regexpids": [
            "16"
        ]
    },
    "id": 1
}
```

[comment]: # ({/87169e24-3d653b4d})

[comment]: # ({cf9f5f19-cf9f5f19})
### Fonte

CRegexp::create() in *ui/include/classes/api/services/CRegexp.php*.

[comment]: # ({/cf9f5f19-cf9f5f19})
