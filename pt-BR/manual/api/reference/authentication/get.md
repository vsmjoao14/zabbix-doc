[comment]: # ({558a988d-558a988d})
#autenticação.get

[comment]: # ({/558a988d-558a988d})

[comment]: # ({eaed48ba-f493fd10})
### Descrição

`object authentication.get(object parameters)`

O método permite recuperar o objeto de autenticação de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/eaed48ba-f493fd10})

[comment]: # ({3a8de98a-24b20f8d})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta apenas um parâmetro.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|output|query|Este parâmetro é descrito no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|

[comment]: # ({/3a8de98a-24b20f8d})

[comment]: # ({6394c247-6394c247})
### Valores de retorno

`(object)` Retorna o objeto de autenticação.

[comment]: # ({/6394c247-6394c247})

[comment]: # ({25dfe2fa-cad6afa3})
### Exemplos

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "authentication.get",
    "params": {
        "output": "extend"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "authentication_type": "0",
        "http_auth_enabled": "0",
        "http_login_form": "0",
        "http_strip_domains": "",
        "http_case_sensitive": "1",
        "ldap_auth_enabled": "0",
        "ldap_case_sensitive": "1",
        "ldap_userdirectoryid": "0",
        "saml_auth_enabled": "0",
        "saml_case_sensitive": "0",
        "passwd_min_length": "8",
        "passwd_check_rules": "15",
        "jit_provision_interval": "1h",
        "saml_jit_status": "0",
        "ldap_jit_status": "0",
        "disabled_usrgrpid": "9",
        "mfa_status": "0",
        "mfaid": "0"
    },
    "id": 1
}
```

[comment]: # ({/25dfe2fa-cad6afa3})

[comment]: # ({5f5520aa-b8be0c1f})
### Fonte

CAuthentication::get() em *ui/include/classes/api/services/CAuthentication.php*.

[comment]: # ({/5f5520aa-b8be0c1f})
