[comment]: # ({0a1af107-0a1af107})
## drule.update

[comment]: # ({/0a1af107-0a1af107})

[comment]: # ({c28bd5aa-ac17a9e2})
### Descrição

`object drule.update(object/array discoveryRules)`

Este método permite atualizar regras de descoberta existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/c28bd5aa-ac17a9e2})

[comment]: # ({f7644da1-0dd5b0c8})
### Parâmetros

`(object/array)` Propriedades da regra de descoberta a serem atualizadas.

A propriedade `druleid` deve ser definida para cada regra de descoberta, todas
as outras propriedades são opcionais. Somente as propriedades passadas serão
atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão da regra de descoberta](object#discovery-rule), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dchecks|array|[Verificações de descoberta](/manual/api/reference/dcheck/object) para substituir as verificações existentes.|

[comment]: # ({/f7644da1-0dd5b0c8})

[comment]: # ({495f933e-495f933e})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs da descoberta atualizada
regras sob a propriedade `druleids`.

[comment]: # ({/495f933e-495f933e})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({c912da13-11119b8e})
#### Alterar o intervalo de IP de uma regra de descoberta

Altere o intervalo de IP de uma regra de descoberta para "192.168.2.1-255".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "drule.update",
    "params": {
        "druleid": "6",
        "iprange": "192.168.2.1-255"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "druleids": [
            "6"
        ]
    },
    "id": 1
}
```

[comment]: # ({/c912da13-11119b8e})

[comment]: # ({396b4d4f-54664cce})
### Veja também

-   [Discovery
    check](/manual/api/reference/dcheck/object#discovery-check)

[comment]: # ({/396b4d4f-54664cce})

[comment]: # ({d9252108-d9252108})
### Fonte

CDRule::update() em *ui/include/classes/api/services/CDRule.php*.

[comment]: # ({/d9252108-d9252108})
