[comment]: # (tags: browser)

[comment]: # ({de081a5a-51e1ccf2})
# 19 Itens de navegador

[comment]: # ({/de081a5a-51e1ccf2})

[comment]: # ({8ca3e856-bc22da99})
#### Visão geral

Os itens do navegador permitem monitorar sites e aplicativos web complexos usando um navegador.

::: noteimportant
O suporte a itens do navegador é atualmente experimental.
:::

Os itens do navegador coletam dados executando um código JavaScript definido pelo usuário e recuperando dados via HTTP/HTTPS.
Este item pode simular ações relacionadas ao navegador, como clicar, inserir texto, navegar por páginas da web e outras interações do usuário com sites ou aplicativos web.

Além do script, uma lista opcional de parâmetros (pares de nome e valor) e tempo limite pode ser especificada.

::: noteimportant
O item implementa parcialmente o [padrão W3C WebDriver](https://www.w3.org/TR/webdriver2/) com Selenium Server ou um WebDriver simples (por exemplo, ChromeDriver) como endpoint de teste web.
Para que o item funcione, defina o endpoint no parâmetro `WebDriverURL` do arquivo de configuração do Zabbix [server](/manual/appendix/config/zabbix_server#webdriverurl)/[proxy](/manual/appendix/config/zabbix_proxy#webdriverurl) (se estiver usando o ChromeDriver, consulte [Considerações de Segurança](https://developer.chrome.com/docs/chromedriver/security-considerations)).
Para melhor desempenho, considere usar um servidor dedicado para o ambiente de teste web.
:::

As verificações de itens do navegador são executadas e processadas pelos pollers de navegador do Zabbix server ou proxy.
Se necessário, você pode ajustar o número de instâncias pré-criadas de pollers de navegador no parâmetro `StartBrowserPollers` do arquivo de configuração do Zabbix [server](/manual/appendix/config/zabbix_server#startbrowserpollers)/[proxy](/manual/appendix/config/zabbix_proxy#startbrowserpollers).

Para monitorar sites e aplicativos web complexos, o template [Website by Browser](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/website_browser?at=refs%2Fheads%2Frelease%2F7.0) está disponível como um [template pronto para uso](/manual/config/templates_out_of_the_box).

[comment]: # ({/8ca3e856-bc22da99})

[comment]: # ({ee9d4bb9-bdead003})
#### Configuração

No campo *Tipo* do [formulário de configuração do item](/manual/config/items/item), selecione Navegador e preencha os campos obrigatórios.

![](../../../../../assets/en/manual/config/items/itemtypes/browser_item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os campos que exigem informações específicas para itens do tipo Navegador são:

|Campo|Descrição|
|--|--------|
|*Chave*|Insira uma chave exclusiva que será usada para identificar o item.|
|*Parâmetros*|Especifique as variáveis a serem passadas para o script como pares de atributo e valor.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas. Para ver quais macros internas são suportadas, faça uma busca por "item do tipo Navegador" na tabela de [macros suportadas](/manual/appendix/macros/supported_by_location).|
|*Script*|Insira o código JavaScript no editor modal que é aberto ao clicar no campo de parâmetro ou no ícone de lápis ao lado dele. Este código deve fornecer a lógica para retornar o valor da métrica.<br>O código tem acesso a todos os parâmetros, todos os [objetos JavaScript adicionais](/manual/config/items/preprocessing/javascript/javascript_objects) e [objetos JavaScript de item do tipo Navegador](/manual/config/items/preprocessing/javascript/browser_item_javascript_objects) adicionados pelo Zabbix.<br>Veja também: [Guia JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide).|
|*Timeout*|Tempo limite de execução do JavaScript (1-600s; se excedido, retornará um erro).<br>Observe que, dependendo do script, pode levar mais tempo para o timeout ser acionado.<br>Para mais informações sobre o parâmetro *Timeout*, consulte [atributos gerais do item](/manual/config/items/item#configuration).|

[comment]: # ({/ee9d4bb9-bdead003})

[comment]: # ({63c4d88f-7135ca9d})
#### Exemplos

Para um exemplo de como configurar o Zabbix para monitorar sites usando o template *Website by Browser*, consulte [Monitorar sites com itens Browser](/manual/guides/monitor_browser).

[comment]: # ({/63c4d88f-7135ca9d})

[comment]: # ({0473be49-772978f0})
##### Script padrão

O seguinte script:

1. Inicializa uma sessão do navegador.
2. Navega até uma URL especificada.
3. Coleta entradas de desempenho e estatísticas da sessão e as retorna como uma string JSON.

No campo *Script*, insira:

```javascript
var browser = new Browser(Browser.chromeOptions());

try {
    browser.navigate("http://example.com");
    browser.collectPerfEntries();
}
finally {
    return JSON.stringify(browser.getResult());
}
```

[comment]: # ({/0473be49-772978f0})

[comment]: # ({5a8f26e7-3bc0d491})
##### Inicializar o navegador com capacidades personalizadas

O seguinte script:

1. Inicializa uma sessão do navegador para o navegador disponível com base no primeiro navegador correspondente na ordem especificada no script.
2. Define as capacidades do navegador, incluindo a estratégia de carregamento da página e opções específicas para cada navegador, como o modo headless para os navegadores Chrome, Firefox e Microsoft Edge.

No campo *Script*, insira:

```javascript
var browser = new Browser({
    "capabilities":{
        "firstMatch":[
            {
                "browserName":"chrome",
                "pageLoadStrategy":"normal",
                "goog:chromeOptions":{
                    "args":[
                        "--headless=new"
                    ]
                }
            },
            {
                "browserName":"firefox",
                "pageLoadStrategy":"normal",
                "moz:firefoxOptions":{
                    "args":[
                        "--headless"
                    ]
                }
            },
            {
                "browserName":"MicrosoftEdge",
                "pageLoadStrategy":"normal",
                "ms:edgeOptions":{
                    "args":[
                        "--headless=new"
                    ]
                }
            },
            {
                "browserName":"safari",
                "pageLoadStrategy":"normal"
            }
        ]
    }
});
```

[comment]: # ({/5a8f26e7-3bc0d491})

[comment]: # ({8b1a7ee4-989a5d43})
##### Inicializar navegador com GUI

Por padrão, as sessões do navegador (exceto Safari) são inicializadas no modo headless, o que significa que a interface gráfica do navegador (GUI) não é exibida.

O script a seguir inicializa uma sessão do navegador com a GUI ativada.

Observe que, se o WebDriver não conseguir localizar o binário do navegador, você pode especificar o caminho manualmente.

```javascript
var opts = Browser.chromeOptions();
opts.capabilities.alwaysMatch['goog:chromeOptions'].args = [];

// Para inicializar uma sessão do Firefox com GUI, descomente as linhas a seguir:
// var opts = Browser.firefoxOptions();
// opts.capabilities.alwaysMatch['moz:firefoxOptions'].binary = 'usr/bin/firefox';
// opts.capabilities.alwaysMatch['moz:firefoxOptions'].args = [];

// Para inicializar uma sessão do Microsoft Edge com GUI, descomente as linhas a seguir:
// var opts = Browser.edgeOptions();
// opts.capabilities.alwaysMatch['ms:edgeOptions'].binary = 'usr/bin/microsoft-edge';
// opts.capabilities.alwaysMatch['ms:edgeOptions'].args = [];

var browser = new Browser(opts);
```

::: noteclassic
Se seus testes estiverem sendo executados em um servidor remoto ou em um contêiner, você pode usar um cliente Virtual Network Computing (VNC) para se conectar ao servidor VNC da máquina.
Isso permite que você visualize e interaja com a GUI do navegador remotamente.
:::

[comment]: # ({/8b1a7ee4-989a5d43})

[comment]: # ({6dda7c18-d7d9a81b})
##### Tirar capturas de tela

O seguinte script:

1. Inicializa uma sessão do navegador.
2. Define o tamanho da janela do navegador para determinar o tamanho da captura de tela (especificado como parâmetros, veja abaixo).
3. Navega até uma URL (especificada como parâmetro, veja abaixo).
4. Coleta estatísticas da sessão, captura uma captura de tela e a adiciona às estatísticas coletadas.
5. Lida com erros capturando mensagens de erro e uma captura de tela.
6. Retorna os resultados coletados como uma string JSON.

O script também usa parâmetros do [formulário de configuração do item](#configuration):

-   webURL - http://example.com
-   width - 1920
-   height - 1080

No campo *Script*, insira:

```javascript
var browser, result;

var browser = new Browser(Browser.chromeOptions());

try {
    var params = JSON.parse(value); // Parse the JSON string containing parameters passed from Zabbix.

    browser.setScreenSize(Number(params.width), Number(params.height))

    browser.navigate(params.webURL);

    result = browser.getResult();
    result.screenshot = browser.getScreenshot();
}
catch (err) {
    if (!(err instanceof BrowserError)) {
        browser.setError(err.message);
    }
    result = browser.getResult();
    result.error.screenshot = browser.getScreenshot();
}
finally {
    return JSON.stringify(result);
}
```

[comment]: # ({/6dda7c18-d7d9a81b})

[comment]: # ({d397bb0e-1e135b62})
##### Verificar login no Zabbix

O seguinte script:

1. Inicializa uma sessão do navegador.
2. Navega para uma página (especificada como um parâmetro, veja abaixo).
3. Insere o nome de usuário e a senha (especificados como parâmetros, veja abaixo).
4. Localiza e clica no botão de login.
5. Localiza e clica no botão de logout.
6. Coleta dados de desempenho antes e depois do login, bem como após o logout.
7. Lida com erros capturando mensagens de erro e uma captura de tela.
8. Retorna os resultados coletados como uma string JSON.

O script também utiliza parâmetros do [formulário de configuração do item](#configuration):

-   webURL - http://{HOST.CONN}/index.php
-   username - {$USERNAME}
-   password - {$PASSWORD}

No campo *Script*, insira:

```javascript
var browser, result;

browser = new Browser(Browser.chromeOptions());

try {
    var params = JSON.parse(value); // Parse the JSON string containing parameters passed from Zabbix.

    browser.navigate(params.webURL);
    browser.collectPerfEntries("open page");

    var el = browser.findElement("xpath", "//input[@id='name']");
    if (el === null) {
        throw Error("cannot find name input field");
    }
    el.sendKeys(params.username);

    el = browser.findElement("xpath", "//input[@id='password']");
    if (el === null) {
        throw Error("cannot find password input field");
    }
    el.sendKeys(params.password);

    el = browser.findElement("xpath", "//button[@id='enter']");
    if (el === null) {
        throw Error("cannot find login button");
    }
    el.click();

    browser.collectPerfEntries("login");

    el = browser.findElement("link text", "Sign out");
    if (el === null) {
        throw Error("cannot find logout button");
    }
    el.click();

    browser.collectPerfEntries("logout");

    result = browser.getResult();
}
catch (err) {
    if (!(err instanceof BrowserError)) {
        browser.setError(err.message);
    }
    result = browser.getResult();
    result.error.screenshot = browser.getScreenshot();
}
finally {
    return JSON.stringify(result);
}
```

[comment]: # ({/d397bb0e-1e135b62})

[comment]: # ({1980bbb0-effb71a3})
##### Encontrar links

O seguinte script:

1. Inicializa uma sessão do navegador.
2. Define uma função para remover elementos duplicados de um array (veja o passo 5).
3. Navega até uma página (especificada como parâmetros, veja abaixo).
4. Encontra links na página.
5. Remove links duplicados para garantir que sejam únicos.
6. Extrai apenas os links que começam com "http".
7. Formata os links extraídos para uma estrutura específica.
8. Lida com erros capturando mensagens de erro e uma captura de tela.
9. Retorna os resultados coletados como uma string JSON.

O script também usa parâmetros do [formulário de configuração do item](#configuration):

-   scheme - {$WEBSITE.SCHEME}
-   domain - {$WEBSITE.DOMAIN}
-   path - {$WEBSITE.PATH}

No campo *Script*, insira:

```javascript
var browser, result;

browser = new Browser(Browser.chromeOptions());

try {
    var params = JSON.parse(value);  // Parse the JSON string containing parameters passed from Zabbix.

    function uniq(a) {
        return a.sort().filter(function (item, pos, ary) {
            return !pos || item != ary[pos - 1];
        });
    }

    browser.navigate(params.scheme + '://' + params.domain + params.path);

    var el = browser.findElements("link text", "");
    var links = [];
    for (var n = 0; n < el.length; n++) {
        links.push(el[n].getAttribute('href'));
    }

    links = uniq(links);

    result = [];
    for (i = 0; i < links.length; i++) {
        if (links[i].match(/^http.*/)) {
            var row = {};
            row["{#URL}"] = links[i];
            result.push(row);
        }
    }
}
catch (err) {
    if (!(err instanceof BrowserError)) {
        browser.setError(err.message);
    }
    result = browser.getResult();
    result.error.screenshot = browser.getScreenshot();
}
finally {
    return JSON.stringify(result);
}
```

[comment]: # ({/1980bbb0-effb71a3})
