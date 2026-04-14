[comment]: # ({ffe55246-ffe55246})
# regexp.update

[comment]: # ({/ffe55246-ffe55246})

[comment]: # ({80dc8e27-596faacb})
### Descrição

`object regexp.update(object/array regularExpressions)`

Este método permite atualizar expressões regulares globais existentes.

::: noteclassic
Este método está disponível apenas para tipos de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/80dc8e27-596faacb})

[comment]: # ({b3008d04-f26d83f8})
### Parâmetros

`(object/array)` Propriedades da expressão regular a serem atualizadas.

A propriedade `regexpid` deve ser definida para cada objeto, todas as outras
propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas
as outras permanecerão inalteradas.

Além das [propriedades padrão](object#expressions),
o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|expressions|array|Opções de [expressões](/manual/api/reference/regexp/object#expressions).|

[comment]: # ({/b3008d04-f26d83f8})

[comment]: # ({7a7252f7-7a7252f7})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs das expressões regulares atualizadas na propriedade `regexpids`

[comment]: # ({/7a7252f7-7a7252f7})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4dcfac64-aef504e5})
#### Atualizando a expressão regular global para descoberta de sistemas de arquivos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "regexp.update",
    "params": {
      "regexpid": "1",
      "name": "File systems for discovery",
      "test_string": "",
      "expressions": [
        {
          "expression": "^(btrfs|ext2|ext3|ext4|reiser|xfs|ffs|ufs|jfs|jfs2|vxfs|hfs|apfs|refs|zfs)$",
          "expression_type": "3",
          "exp_delimiter": ",",
          "case_sensitive": "0"
        },
        {
          "expression": "^(ntfs|fat32|fat16)$",
          "expression_type": "3",
          "exp_delimiter": ",",
          "case_sensitive": "0"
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
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4dcfac64-aef504e5})

[comment]: # ({90c4873e-90c4873e})
### Fonte

CRegexp::update() in *ui/include/classes/api/services/CRegexp.php*.

[comment]: # ({/90c4873e-90c4873e})
