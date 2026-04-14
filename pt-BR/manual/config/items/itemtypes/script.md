[comment]: # ({1a1e2756-1a1e2756})
# 18 Itens de script

[comment]: # ({/1a1e2756-1a1e2756})

[comment]: # ({4a773286-cb89bc38})
### Visão geral

Itens de script podem ser usados para coletar dados executando um código JavaScript definido pelo usuário com a capacidade de recuperar dados via HTTP/HTTPS. Além do script, uma lista opcional de parâmetros (pares de nome e valor) e um tempo limite podem ser especificados.

Esse tipo de item pode ser útil em cenários de coleta de dados que exigem várias etapas ou lógica complexa. Como exemplo, um item de Script pode ser configurado para fazer uma chamada HTTP, processar os dados recebidos na primeira etapa de alguma forma e passar o valor transformado para a segunda chamada HTTP.

Itens de script são processados por pollers do Zabbix server ou proxy.

[comment]: # ({/4a773286-cb89bc38})

[comment]: # ({9f13bdb8-7ed55e87})
### Configuração

No campo *Tipo* do [formulário de configuração do item](/manual/config/items/item), selecione Script e preencha os campos obrigatórios.

![script\_item.png](../../../../../assets/en/manual/config/items/itemtypes/script_item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os campos que exigem informações específicas para itens do tipo Script são:

|Campo|Descrição|
|--|--------|
|*Chave*|Insira uma chave única que será usada para identificar o item.|
|*Parâmetros*|Especifique as variáveis a serem passadas para o script como pares de atributo e valor.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas. Para ver quais macros internas são suportadas, faça uma busca por "Script-type item" na tabela de [macros suportadas](/manual/appendix/macros/supported_by_location).|
|*Script*|Insira o código JavaScript no editor modal que é aberto ao clicar no campo de parâmetro ou no ícone de lápis ao lado dele. Este código deve fornecer a lógica para retornar o valor da métrica.<br>O código tem acesso a todos os parâmetros e a todos os [objetos JavaScript adicionais](/manual/config/items/preprocessing/javascript/javascript_objects) adicionados pelo Zabbix.<br>Veja também: [Guia JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide).|
|*Timeout*|Tempo limite de execução do JavaScript (1-600s; se excedido, retornará um erro).<br>Observe que, dependendo do script, pode levar mais tempo para o timeout ser acionado.<br>Para mais informações sobre o parâmetro *Timeout*, consulte [atributos gerais do item](/manual/config/items/item#configuration).|

[comment]: # ({/9f13bdb8-7ed55e87})

[comment]: # ({b41637d2-4c860844})
### Exemplos

[comment]: # ({/b41637d2-4c860844})

[comment]: # ({2f86a97a-9c6c78ee})
##### Coleta de dados simples

Colete o conteúdo de *https://www.example.com/release\_notes*:

-   Crie um item com o tipo "Script".
-   No campo *Script*, insira:

```javascript
var request = new HttpRequest();
return request.get("https://www.example.com/release_notes");
```

[comment]: # ({/2f86a97a-9c6c78ee})

[comment]: # ({ccceecb6-7115c5ef})
##### Coleta de dados com parâmetros

Colete o conteúdo de uma página específica e faça uso de parâmetros:

- Crie um item com o tipo "Script" e dois parâmetros:
    - **url : {$DOMAIN}** (a macro de usuário {$DOMAIN} deve ser definida, preferencialmente no nível do host)
    - **subpage : /release_notes**

![](../../../../../assets/en/manual/config/items/itemtypes/script_example1.png){width=600}

- No campo *Script*, insira:

```javascript
var obj = JSON.parse(value);
var url = obj.url;
var subpage = obj.subpage;
var request = new HttpRequest();
return request.get(url + subpage);
```

[comment]: # ({/ccceecb6-7115c5ef})

[comment]: # ({d5553e63-18a089f4})
##### Várias requisições HTTP

Coletar o conteúdo de *https://www.example.com* e
*https://www.example.com/release\_notes*:

-   Crie um item com o tipo "Script".
-   No campo *Script*, insira:

```javascript
var request = new HttpRequest();
return request.get("https://www.example.com") + request.get("https://www.example.com/release_notes");
```

[comment]: # ({/d5553e63-18a089f4})

[comment]: # ({0a711007-d837bcdd})
##### Registro em log

Adicione a entrada "Log test" ao log do Zabbix server e receba o valor do item "1" como retorno:

-   Crie um item com o tipo "Script".
-   No campo *Script*, insira:

```javascript
Zabbix.log(3, 'Log test');
return 1;
```

[comment]: # ({/0a711007-d837bcdd})
