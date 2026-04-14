[comment]: # ({7cef99ec-92f30379})
# 20 API

[comment]: # ({/7cef99ec-92f30379})

[comment]: # ({d9e959c3-13405b49})
### Visão geral

A API do Zabbix permite recuperar e modificar programaticamente a configuração do Zabbix e fornece acesso aos dados históricos.
Ela é amplamente utilizada para:

-   criar novos aplicativos para trabalhar com o Zabbix;
-   integrar o Zabbix a um software de terceiros;
-   automatizar tarefas rotineiras.

A API do Zabbix é baseada em HTTP e é fornecida como parte do frontend web.
Ela utiliza o protocolo JSON-RPC 2.0, o que significa duas coisas:

-   a API consiste em um conjunto de métodos separados;
-   as solicitações e respostas entre os clientes e a API são codificadas usando o formato JSON.

Para mais informações sobre o protocolo e JSON, consulte a [especificação JSON-RPC 2.0](http://www.jsonrpc.org/specification) e a [página inicial do formato JSON](http://json.org/).

Para mais informações sobre como integrar a funcionalidade do Zabbix em seus aplicativos Python, consulte [Biblioteca Python para Zabbix](/devel/python).

::: noteclassic
O acesso do usuário no Zabbix, incluindo configuração e dados históricos, depende do [tipo de usuário](/manual/config/users_and_usergroups/permissions#user-types), da [função de usuário](/manual/config/users_and_usergroups/permissions#user-roles) atribuída e dos [grupos de usuários](/manual/config/users_and_usergroups/usergroup).
:::

[comment]: # ({/d9e959c3-13405b49})

[comment]: # ({76e2a1dd-9cb56d09})
### Estrutura

A API consiste em vários métodos que são agrupados nominalmente em APIs separadas. Cada um dos métodos executa uma tarefa específica. Por exemplo, o método `host.create` pertence à API *host* e é usado para criar novos hosts. Historicamente, as APIs às vezes são chamadas de "classes".

::: notetip
A maioria das APIs contém pelo menos quatro métodos: `get`, `create`, `update` e `delete` para recuperar, criar, atualizar e excluir dados, respectivamente, mas algumas APIs podem fornecer um conjunto totalmente diferente de métodos.
:::

[comment]: # ({/76e2a1dd-9cb56d09})

[comment]: # ({196d6178-9cb2f5ca})
### Realizando solicitações

Depois de configurar o frontend, você pode usar solicitações HTTP remotas para
chamar a API. Para isso, é necessário enviar solicitações HTTP POST para o
arquivo `api_jsonrpc.php` localizado no diretório do frontend. Por exemplo,
se o seu frontend do Zabbix estiver instalado em `https://example.com/zabbix`,
uma solicitação HTTP para chamar o método `apiinfo.version` pode ser assim:

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"apiinfo.version","params":{},"id":1}'
```

O cabeçalho da solicitação deve ser definido como `Content-Type` com um dos seguintes
valores: `application/json-rpc`, `application/json` ou
`application/jsonrequest`.

O objeto de solicitação deve conter as seguintes propriedades:

-   `jsonrpc` - a versão do protocolo JSON-RPC usada pela API (a API do Zabbix implementa a versão 2.0 do JSON-RPC);
-   `method` - o método da API que está sendo chamado;
-   `params` - os parâmetros que serão passados para o método da API;
-   `id` - um identificador arbitrário da solicitação (se omitido, a API trata a solicitação como uma [notificação](https://www.jsonrpc.org/specification#notification)).

Se a solicitação estiver correta, a resposta retornada pela API deve ser semelhante a esta:

```json
{
    "jsonrpc": "2.0",
    "result": "7.0.0",
    "id": 1
}
```

O objeto de resposta, por sua vez, contém as seguintes propriedades:

-   `jsonrpc` - a versão do protocolo JSON-RPC;
-   `result` - os dados retornados pelo método;
-   `id` - um identificador da solicitação correspondente.

[comment]: # ({/196d6178-9cb2f5ca})

[comment]: # ({c36376e5-ec5a9f60})
### Exemplo de fluxo de trabalho

A seção a seguir irá guiá-lo por alguns exemplos de uso em maior
detalhe.

[comment]: # ({/c36376e5-ec5a9f60})

[comment]: # ({17ec6118-ef3f5841})
#### Autenticação

Para acessar qualquer dado no Zabbix, você precisa:

-   usar um [token de API](/manual/web_interface/frontend_sections/users/api_tokens) existente (criado no frontend do Zabbix ou usando a [API de Token](/manual/api/reference/token));
-   usar um token de autenticação obtido com o método [user.login](/manual/api/reference/user/login).

Por exemplo, se você quiser obter um novo token de autenticação fazendo login como o usuário padrão *Admin*, a solicitação JSON seria assim:

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"user.login","params":{"username":"Admin","password":"zabbix"},"id":1}'
```

Se você forneceu as credenciais corretamente, a resposta retornada pela API deve conter o token de autenticação do usuário:

```json
{
    "jsonrpc": "2.0",
    "result": "0424bd59b807674191e7d77572075f33",
    "id": 1
}
```

[comment]: # ({/17ec6118-ef3f5841})

[comment]: # ({d920bab8-37011a71})
#### Métodos de autorização

[comment]: # ({/d920bab8-37011a71})

[comment]: # ({a0fb6261-130188f5})
##### Por cabeçalho de autorização

Todas as solicitações da API exigem autenticação ou um token de API.
Você pode fornecer as credenciais usando o cabeçalho Authorization na solicitação:

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer 0424bd59b807674191e7d77572075f33'
```

::: noteimportant
Se você estiver enfrentando problemas de autenticação, consulte [Encaminhamento do cabeçalho de autorização](/manual/installation/known_issues#authorization-header-forwarding).
:::

Desde o Zabbix 7.0.7, o cabeçalho Authorization é suportado em solicitações de origem cruzada ([CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)).
Desde o Zabbix 7.0.11, a API do Zabbix aceita cabeçalhos de forma case-insensitive (por exemplo, `authorization`, `Authorization` e `AUTHORIZATION` são tratados da mesma forma).

[comment]: # ({/a0fb6261-130188f5})

[comment]: # ({27ce2d34-38cc7fd6})
##### Pela propriedade `auth`

Uma solicitação de API pode ser autorizada pela propriedade `auth`.

::: noteimportant
Observe que a propriedade `auth` está obsoleta. Ela será removida em versões futuras.
:::

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"host.get","params":{"output":["hostid"]},"auth":"0424bd59b807674191e7d77572075f33","id":1}'
```

[comment]: # ({/27ce2d34-38cc7fd6})

[comment]: # ({8a583b03-8950965e})
##### Por cookie do Zabbix

Um cookie *"zbx_session"* é usado para autorizar uma solicitação de API da interface do Zabbix realizada usando JavaScript (de um módulo ou
de um widget personalizado).

[comment]: # ({/8a583b03-8950965e})

[comment]: # ({7f924528-f572ecc2})
#### Recuperando hosts

Agora você tem um token de autenticação de usuário válido (representado como uma variável nos exemplos a seguir) que pode ser usado para acessar os dados no Zabbix. Por exemplo, você pode usar o método [host.get](/manual/api/reference/host/get) para recuperar os IDs, nomes de host e interfaces de todos os [hosts](/manual/api/reference/host/object) configurados:

Requisição:

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer ${AUTHORIZATION_TOKEN}' \
  --header 'Content-Type: application/json-rpc' \
  --data @data.json
```

::: notetip
`data.json` é um arquivo que contém uma consulta JSON. Em vez de um arquivo, você pode passar a consulta no argumento `--data`.
:::

data.json

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": [
            "hostid",
            "host"
        ],
        "selectInterfaces": [
            "interfaceid",
            "ip"
        ]
    },
    "id": 2
}
```

O objeto de resposta conterá os dados solicitados sobre os hosts:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "hostid": "10084",
            "host": "Zabbix server",
            "interfaces": [
                {
                    "interfaceid": "1",
                    "ip": "127.0.0.1"
                }
            ]
        }
    ],
    "id": 2
}
```

::: notetip
Por questões de desempenho, é sempre recomendável listar as propriedades do objeto que você deseja recuperar. Assim, você evitará recuperar tudo.
:::

[comment]: # ({/7f924528-f572ecc2})

[comment]: # ({c9fda4ae-ee2c324f})
#### Criando um novo item

Agora, crie um novo [item](/manual/api/reference/item/object) no host "Zabbix
server" usando os dados obtidos na solicitação `host.get`
anterior. Isso pode ser feito usando o método
[item.create](/manual/api/reference/item/create):

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer ${AUTHORIZATION_TOKEN}' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"item.create","params":{"name":"Free disk space on /home/joe/","key_":"vfs.fs.size[/home/joe/,free]","hostid":"10084","type":0,"value_type":3,"interfaceid":"1","delay":30},"id":3}'
```

Uma resposta bem-sucedida conterá o ID do item recém-criado,
que pode ser usado para referenciar o item nas solicitações seguintes:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "24759"
        ]
    },
    "id": 3
}
```

::: notetip
O método `item.create`, assim como outros *métodos de criação*,
também pode aceitar arrays de objetos e criar múltiplos itens com uma única chamada à API.
:::

[comment]: # ({/c9fda4ae-ee2c324f})

[comment]: # ({49a2cbe1-5ed44978})
#### Criando múltiplos triggers

Assim, se os *métodos de criação* aceitarem arrays, você pode adicionar múltiplos
[triggers](/manual/api/reference/trigger/object), por exemplo, este:


```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer ${AUTHORIZATION_TOKEN}' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"trigger.create","params":[{"description":"Processor load is too high on {HOST.NAME}","expression":"last(/Linux server/system.cpu.load[percpu,avg1])>5",},{"description":"Too many processes on {HOST.NAME}","expression":"avg(/Linux server/proc.num[],5m)>300",}],"id":4}'
```

A resposta bem-sucedida conterá os IDs dos triggers recém-criados:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "triggerids": [
            "17369",
            "17370"
        ]
    },
    "id": 4
}
```

[comment]: # ({/49a2cbe1-5ed44978})

[comment]: # ({07f914b6-aa174634})
#### Atualizando um item

Habilite um item definindo seu status como "0":

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer ${AUTHORIZATION_TOKEN}' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"item.update","params":{"itemid":"10092","status":0},"id":5}'
```

A resposta bem-sucedida conterá o ID do item atualizado:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "10092"
        ]
    },
    "id": 5
}
```

::: notetip
O método `item.update`, assim como outros *métodos de atualização*,
também pode aceitar arrays de objetos e atualizar vários itens com uma única chamada de API.
:::

[comment]: # ({/07f914b6-aa174634})

[comment]: # ({bfbd84bd-e217b4a2})
#### Atualizando múltiplos triggers

Habilite múltiplos triggers definindo seu status como "0":

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer ${AUTHORIZATION_TOKEN}' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"trigger.update","params":[{"triggerid":"13938","status":0},{"triggerid":"13939","status":0}],"id":6}'
```

A resposta bem-sucedida conterá os IDs dos triggers atualizados:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "triggerids": [
            "13938",
            "13939"
        ]
    },
    "id": 6
}
```

::: notetip
Este é o método preferido de atualização. Alguns métodos da API, como o `host.massupdate`, permitem escrever um código mais simples.
No entanto, não é recomendado usar esses métodos, pois eles serão removidos em versões futuras.
:::

[comment]: # ({/bfbd84bd-e217b4a2})

[comment]: # ({a9952ff9-7665e280})
#### Tratamento de erros

Até o momento, tudo o que você tentou funcionou bem. Mas o que aconteceria se você tentasse fazer uma chamada incorreta para a API? Tente
criar outro host chamando
[host.create](/manual/api/reference/host/create), mas omitindo o
parâmetro obrigatório `groups`:

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer ${AUTHORIZATION_TOKEN}' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"host.create","params":{"host":"Linux server","interfaces":[{"type":1,"main":1,"useip":1,"ip":"192.168.3.1","dns":"","port":"10050"}]},"id":7}'
```

A resposta então conterá uma mensagem de erro:

```json
{
    "jsonrpc": "2.0",
    "error": {
        "code": -32602,
        "message": "Invalid params.",
        "data": "No groups for host \"Linux server\"."
    },
    "id": 7
}
```

Se um erro ocorreu, em vez da propriedade `result`, o objeto de resposta
conterá a propriedade `error` com os seguintes dados:

-   `code` - um código de erro;
-   `message` - um resumo curto do erro;
-   `data` - uma mensagem de erro mais detalhada.

Erros podem ocorrer em vários casos, como uso de valores de entrada incorretos,
expiração de sessão ou tentativa de acessar objetos inexistentes. Sua
aplicação deve ser capaz de lidar adequadamente com esses tipos de erros.

[comment]: # ({/a9952ff9-7665e280})

[comment]: # ({0de672ce-c1074d48})
### Versões da API

Para simplificar o versionamento da API, desde o Zabbix 2.0.4, a versão da API corresponde à versão do próprio Zabbix. Você pode usar o método [apiinfo.version](/manual/api/reference/apiinfo/version) para descobrir a versão da API com a qual está trabalhando. Isso pode ser útil para ajustar seu aplicativo para usar recursos específicos de cada versão.

O Zabbix garante a compatibilidade de recursos dentro de uma versão principal. Ao fazer alterações incompatíveis entre versões principais, o Zabbix geralmente deixa os recursos antigos como obsoletos na próxima versão e só os remove na versão seguinte. Ocasionalmente, o Zabbix pode remover recursos entre versões principais sem fornecer nenhuma compatibilidade retroativa. É importante que você nunca dependa de recursos obsoletos e migre para alternativas mais recentes o mais rápido possível.

::: notetip
Você pode acompanhar todas as alterações feitas na API no [API changelog](/manual/api/changes).
:::

[comment]: # ({/0de672ce-c1074d48})

[comment]: # ({77690bd2-dfd7315f})
### Leitura adicional

Agora, você tem conhecimento suficiente para começar a trabalhar com a API do Zabbix, no entanto, não pare por aqui. Para uma leitura adicional, recomenda-se dar uma olhada na [lista de APIs disponíveis](/manual/api/reference).

[comment]: # ({/77690bd2-dfd7315f})
