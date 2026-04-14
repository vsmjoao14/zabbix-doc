[comment]: # aside:1

[comment]: # attributes: notoc

[comment]: # ({fcf4f388-0ea8ed60})

# manifest.json

Qualquer módulo precisa do arquivo manifest.json.
O arquivo deve estar localizado no diretório principal do módulo (por exemplo, *zabbix/ui/modules/module_name/manifest.json*).

No mínimo, o manifest.json deve especificar estes campos:

```json
{
    "manifest_version": 2.0,
    "id": "my_ip_address",
    "name": "Meu endereço IP",
    "namespace": "MyIPAddress",
    "version": "1.0"
}
```

Parâmetros suportados em **manifest.json** (pressione o nome do parâmetro para obter uma descrição detalhada):

|Parâmetro |Descrição |Requerido |
|--|--------|--|
|[manifest_version](#manifest-version)|Versão do manifesto do módulo.| Sim |
|[id](#id) |ID exclusivo do módulo. |^|
|[name](#name) |Nome do módulo que será exibido na seção Administração. |^|
|[namespace](#namespace) |Espaço de nomes PHP para classes de módulo. |^|
|[version](#version) |Versão do módulo. |^|
|[type](#type) |Tipo do módulo. Para widget deve ser definido como *widget* | Sim para widgets, caso contrário, não |^|
|[widget](#widget) |Configuração do widget. Usado somente para widgets. |^|
|[actions](#actions) | Ações a serem registradas no módulo. |^|
|[assets](#assets) | Estilos CSS e arquivos JavaScript a serem incluídos. | Não |
|[author](#author) |Autor do módulo. |^|
|[config](#config) |Valores padrão para opções personalizadas do módulo. |^|
|[description](#description) |Descrição do módulo. |^|
|[url](#url) |Um link para a descrição do módulo. |^|

[comment]: # ({/fcf4f388-0ea8ed60})

[comment]: # ({e6ddbfde-7863337e})

### manifest_version {#manifest-version}

Versão do manifesto do módulo. Atualmente, a versão compatível é **2.0**.

*Tipo*: Double

*Exemplo*: 

```json
"manifest_version": 2.0
```

[comment]: # ({/e6ddbfde-7863337e})

[comment]: # ({4a354b32-40db7411})

### id

ID do módulo. Deve ser exclusivo. Para evitar futuros conflitos de nomes, recomenda-se usar o prefixo para os módulos (nome do autor ou da empresa, ou qualquer outro).
Por exemplo, se um módulo for um exemplo de aula e o nome do módulo for "My module", o ID será "example_my_module".

*Type*: String

*Exemplo*:

```json
"id": "example_my_module"
```

[comment]: # ({/4a354b32-40db7411})

[comment]: # ({6b60a366-1d94ce43})

### nome

Nome do módulo que será exibido na seção Administração.

*Type*: String

*Exemplo*: 

```json
"name": "My module"
```

[comment]: # ({/6b60a366-1d94ce43})

[comment]: # ({346a79b5-b1e94eb0})

### Espaço de nomes

Espaço de nome PHP para classes de módulo.

*Type*: String

*Exemplo*: 

```json
"namespace": "ClockWidget"
```

[comment]: # ({/346a79b5-b1e94eb0})

[comment]: # ({2801cc8a-6669130f})

### versão

Versão do módulo. A versão será exibida na seção Administração.

*Tipo*: String

*Exemplo*: 

```json
"version": "1.0"
```

[comment]: # ({/2801cc8a-6669130f})

[comment]: # ({3d827d1e-2f2ecfb4})

### tipo

Tipo do módulo. Obrigatório para widgets e deve ser igual a "widget".

*Type*: String

*Padrão*: "module"

*Exemplo*:

```json
"type": "widget"
```

[comment]: # ({/3d827d1e-2f2ecfb4})

[comment]: # ({9f849f5d-85cbb8b0})

### ações

Ações a serem registradas no módulo.
É necessário definir a chave de objeto *class* para cada ação; outras chaves de ação são opcionais.

*Type*: Object

Chaves de objeto compatíveis se *[type](#type)* for *module*:

-**write.your.action.name** (object) - nome da ação, deve ser escrito em letras minúsculas [a-z], separando as palavras com pontos.
    Suporta as chaves:
    - **class** (string; obrigatório) - nome da classe da ação.
    - **layout** (string) - layout da ação. Valores suportados: *layout.json*, *layout.htmlpage* (padrão), *null*.
    - **view** (string) - visualização da ação.

*Exemplo*:

```json
"actions": {
    "module.example.list": {
        "class": "ExampleList",
        "view": "example.list",
        "layout": "layout.htmlpage"
        }
    }
```

Chaves de objeto compatíveis se *[type](#type)* for *widget*:

-   **widget.{id}.view** (objeto) - nome do arquivo e da classe para a exibição do widget. Substitua **{id}** pelo valor [id](#id) do widget (por exemplo, *widget.example_clock.view*).
    Suporta as chaves:
    - **class** (string; obrigatório) - nome da classe de ação para o modo de exibição do widget para estender a classe padrão CControllerDashboardWidgetView.
      O arquivo de origem da classe deve estar localizado no diretório *actions*.
    - **view** (string) - visualização do widget. Deve estar localizada no diretório *views*.
      Se o arquivo de visualização for *widget.view.php*, o que é esperado por padrão, esse parâmetro poderá ser omitido.
      Se estiver usando um nome diferente, especifique-o aqui.
-   **widget.{id}.edit** (objeto) - nome do arquivo da visualização de configuração do widget. Substitua **{id}** pelo valor [id](#id) do widget (por exemplo, *widget.example_clock.edit*).
    Suporta as chaves:
    - **class** (string; obrigatório) - nome da classe de ação para o modo de exibição de configuração do widget. O arquivo de origem da classe deve estar localizado no diretório *actions*.
    - **view** (string) - visualização de configuração do widget. Deve estar localizada no diretório *views*.
      Se o arquivo de visualização for *widget.edit.php*, o que é esperado por padrão, esse parâmetro poderá ser omitido.
      Se estiver usando um nome diferente, especifique-o aqui.

*Exemplo: 

```json
"actions": {
    "widget.tophosts.view": {
        "class": "WidgetView"
    },
    "widget.tophosts.column.edit": {
        "class": "ColumnEdit",
        "view": "column.edit",
        "layout": "layout.json"
    }
}
```

[comment]: # ({/9f849f5d-85cbb8b0})

[comment]: # ({29793a59-a0998fce})

### ativos

Estilos CSS e arquivos JavaScript a serem incluídos.

*Type*: Object

*Supported object keys:*

- **css** (array) - Arquivos CSS a serem incluídos. Os arquivos devem estar localizados em *assets/css*.
- **js** (array) - Arquivos JavaScript a serem incluídos. Os arquivos devem estar localizados em *assets/js*.

*Exemplo*: 

```json
"assets": {
    "css": ["widget.css"],
    "js": ["class.widget.js"]
}
```

[comment]: # ({/29793a59-a0998fce})

[comment]: # ({199df252-0a7c568c})

### autor

Autor do módulo. O autor será exibido na seção Administração.

*Type*: String

*Exemplo*: 

```json
"autor": "John Smith"
```

[comment]: # ({/199df252-0a7c568c})

[comment]: # ({e21b146a-1})

### config

Valores padrão para as opções do módulo. O objeto pode conter quaisquer chaves personalizadas.
Se especificado, esses valores serão gravados no banco de dados durante o registro do módulo.
Novas variáveis adicionadas posteriormente serão gravadas na primeira chamada.
Depois disso, os valores das variáveis só poderão ser alterados diretamente no banco de dados.

*Type* Object

*Exemplo*:

```json
"config": {
    "username" (nome de usuário): "Admin",
    "password" (senha): "",
    "auth_url": "https://example.com/auth"
}
```

[comment]: # ({/e21b146a-1})

[comment]: # ({7be8b4c3-6a167d9e})

### descrição

Descrição do módulo.

*Type*: String

*Exemplo*: 

```json
"description": "This is a clock widget."
```

[comment]: # ({/7be8b4c3-6a167d9e})

[comment]: # ({23438afa-cb9c7cd8})

### Widget

Configuração do widget. Usado se *[tipo](#type)* estiver definido como *widget*.

*Tipo*: Object

*Chaves de objeto suportadas:*

-**name** (string) - usado na lista de widgets e como cabeçalho padrão. Se estiver vazio, será usado o parâmetro "name" do módulo.

- **size** (object) - dimensões do widget. Chaves compatíveis:
    - *width* (integer) - largura padrão do widget.
    - *height* (integer) - altura padrão do widget.

- **form_class** (string) - classe com os campos de formulário do widget. Deve estar localizada no diretório *includes*.
    Se a classe for *WidgetForm.php*, o que é esperado por padrão, esse parâmetro poderá ser omitido.
    Se estiver usando um nome diferente, especifique-o aqui.

- **js_class** (string) - nome de uma classe JavaScript para o modo de exibição do widget para estender a classe padrão CWidget.
    A classe será carregada com o dashboard.
    O arquivo de origem da classe deve estar localizado no diretório assets/js. Veja também: [assets](#assets).

- **use_time_selector** (boolean) - determina se o widget requer o seletor de periodo de tempo do dashboard.
    Valores suportados: *true*, *false* (padrão).

- **refresh_rate** (integer) - taxa de atualização do widget em segundos (padrão: 60).

*Exemplo*: 

```json
"widget": {
"name": "",
"size": {
"width": 12,
"height": 5
},
"form_class": "WidgetForm",
"js_class": "CWidget",
"use_time_selector": false,
"refresh_rate": 60
}
```

[comment]: # ({/23438afa-cb9c7cd8})

[comment]: # ({1530a296-ee0f6140})

### url

Um link para a descrição do módulo. Para widgets, esse link será aberto quando o ícone de ajuda for clicado ![](../../../../assets/en/manual/web_interface/help_link.png){class="nozoom"}
na janelas [*Adicionar widget*](/manual/web_interface/frontend_sections/dashboards#adding-widgets) ou
[*Editar widget*](/manual/web_interface/frontend_sections/dashboards#widgets).
Se a **url** não for especificada, ícone de ajuda irá  abrir a página geral de [widgets de Dashboard](/manual/web_interface/frontend_sections/dashboards/widgets).

*Tipo*: String

*Exemplo*: 

```json
"url": "http://example.com"
```

[comment]: # ({/1530a296-ee0f6140})
