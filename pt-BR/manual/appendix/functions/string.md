[comment]: # attributes: notoc

[comment]: # ({12ccadca-b12f316b})
# 9 Funções de string

Todas as funções listadas aqui são suportadas em:

-   [Expressões de trigger](/manual/config/triggers/expression)
-   [Itens calculados](/manual/config/items/itemtypes/calculated)
-   [Macros de expressão](/manual/config/macros/expression_macros)

As funções são listadas sem informações adicionais. Clique na função para ver os detalhes completos.

|Função|Descrição|
|--|--------|
|[ascii](#ascii)|O código ASCII do caractere mais à esquerda do valor.|
|[bitlength](#bitlength)|O comprimento do valor em bits.|
|[bytelength](#bytelength)|O comprimento do valor em bytes.|
|[char](#char)|Retorna o caractere interpretando o valor como código ASCII.|
|[concat](#concat)|A string resultante da concatenação dos valores dos itens referenciados ou valores constantes.|
|[insert](#insert)|Insere caracteres ou espaços especificados na string de caracteres começando na posição especificada na string.|
|[jsonpath](#jsonpath)|Retorna o resultado do JSONPath.|
|[left](#left)|Retorna os caracteres mais à esquerda do valor.|
|[length](#length)|O comprimento do valor em caracteres.|
|[ltrim](#ltrim)|Remove caracteres especificados do início da string.|
|[mid](#mid)|Retorna uma substring de N caracteres começando na posição de caractere especificada por 'start'.|
|[repeat](#repeat)|Repete uma string.|
|[replace](#replace)|Encontra o padrão no valor e substitui pela substituição.|
|[right](#right)|Retorna os caracteres mais à direita do valor.|
|[rtrim](#rtrim)|Remove caracteres especificados do final da string.|
|[trim](#trim)|Remove caracteres especificados do início e do final da string.|
|[xmlxpath](#xmlxpath)|Retorna o resultado do XML XPath.|

[comment]: # ({/12ccadca-b12f316b})

[comment]: # ({3df12990-e91f4bca})
### Detalhes da função

Algumas observações gerais sobre os parâmetros da função:

-   Os parâmetros da função são separados por vírgula
-   Expressões são aceitas como parâmetros
-   Parâmetros de string devem estar entre aspas duplas; caso contrário, podem ser interpretados incorretamente
-   Parâmetros de função opcionais (ou partes de parâmetros) são indicados por `<` `>`

[comment]: # ({/3df12990-e91f4bca})

[comment]: # ({6ce6045e-6bdf63a4})
##### ascii(value) {#ascii}

O código ASCII do caractere mais à esquerda do valor.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, um valor como 'Abc' retornará '65' (código ASCII para 'A').

Exemplo:

    ascii(last(/host/key))

[comment]: # ({/6ce6045e-6bdf63a4})

[comment]: # ({1ab24b6c-30f96a52})
##### bitlength(value) {#bitlength}

O comprimento do valor em bits.<br>
Tipos de valores suportados: *String*, *Text*, *Log*, *Integer*.

Parâmetro:

-   **value** - o valor a ser verificado

Exemplo:

    bitlength(last(/host/key))

[comment]: # ({/1ab24b6c-30f96a52})

[comment]: # ({8c21016a-d58806ed})
##### bytelength(value) {#bytelength}

O comprimento do valor em bytes.<br>
Tipos de valor suportados: *String*, *Text*, *Log*, *Integer*.

Parâmetro:

-   **value** - o valor a ser verificado

Exemplo:

    bytelength(last(/host/key))

[comment]: # ({/8c21016a-d58806ed})

[comment]: # ({62456378-e35a326a})
##### char(value) {#char}

Retorna o caractere interpretando o valor como código ASCII.<br>
Tipos de valor suportados: *Integer*.

Parâmetro:

-   **value** - o valor a ser verificado

O valor deve estar no intervalo de 0-255. Por exemplo, um valor como '65' (interpretado como código ASCII) retornará 'A'.

Exemplo:

    char(last(/host/key))

[comment]: # ({/62456378-e35a326a})

[comment]: # ({e3481e84-5e2f76e5})
##### concat(<valor1>,<valor2>,...) {#concat}

A string resultante da concatenação dos valores dos items referenciados ou valores constantes.<br>
Tipos de valores suportados: *String*, *Text*, *Log*, *Float*, *Integer*.

Parâmetro:

-   **valorX** - o valor retornado por uma das funções de histórico ou um valor constante (string, inteiro ou número de ponto flutuante). Deve conter pelo menos dois parâmetros.

Por exemplo, um valor como 'Zab' concatenado com 'bix' (a string constante) retornará 'Zabbix'.

Exemplos:

    concat(last(/host/key),"bix")
    concat("1 min: ",last(/host/system.cpu.load[all,avg1]),", 15 min: ",last(/host/system.cpu.load[all,avg15]))

[comment]: # ({/e3481e84-5e2f76e5})

[comment]: # ({ebd6582c-06698de3})
##### insert(value,start,length,replacement) {#insert}

Insere caracteres ou espaços especificados na string de caracteres começando na posição especificada na string.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **start** - posição inicial;<br>
-   **length** - posições a serem substituídas;<br>
-   **replacement** - string de substituição.

Por exemplo, um valor como 'Zabbbix' será substituído por 'Zabbix' se 'bb' (posição inicial 3, posições a serem substituídas 2) for substituído por 'b'.

Exemplo:

    insert(last(/host/key),3,2,"b")

[comment]: # ({/ebd6582c-06698de3})

[comment]: # ({52f92ac2-2791e6b1})
##### jsonpath(value,path,<default>) {#jsonpath}

Retorna o resultado do JSONPath.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **path** - o caminho (deve estar entre aspas);<br>
-   **default** - o valor opcional de fallback se a consulta JSONPath não retornar dados. Note que em outros erros será retornada falha (por exemplo, "unsupported construct").

Exemplo:

    jsonpath(last(/host/proc.get[zabbix_agentd,,,summary]),"$..size")

[comment]: # ({/52f92ac2-2791e6b1})

[comment]: # ({3802644b-16f928ed})
##### left(value,count) {#left}

Retorna os caracteres mais à esquerda do valor.<br>
Tipos de valores suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **count** - o número de caracteres a serem retornados.

Por exemplo, você pode retornar 'Zab' de 'Zabbix' especificando 3 caracteres mais à esquerda para retornar. Veja também [right()](#right).

Exemplo:

    left(last(/host/key),3) #retorna três caracteres mais à esquerda

[comment]: # ({/3802644b-16f928ed})

[comment]: # ({b64efd51-b8f86065})
##### length(value) {#length}

O comprimento do valor em caracteres.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetro:

-   **value** - o valor a ser verificado.

Exemplos:

    length(last(/host/key)) #o comprimento do valor mais recente
    length(last(/host/key,#3)) #o comprimento do terceiro valor mais recente
    length(last(/host/key,#1:now-1d)) #o comprimento do valor mais recente há um dia atrás

[comment]: # ({/b64efd51-b8f86065})

[comment]: # ({561f79d7-01a5023c})
##### ltrim(value,<chars>) {#ltrim}

Remove os caracteres especificados do início da string.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **chars** (opcional) - especifica os caracteres a serem removidos.

Espaços em branco são removidos do início por padrão (se nenhum caractere opcional for especificado). Veja também: [rtrim()](#rtrim), [trim()](#trim).

Exemplos:

    ltrim(last(/host/key)) #remove espaços em branco do início da string
    ltrim(last(/host/key),"Z") #remove qualquer 'Z' do início da string
    ltrim(last(/host/key)," Z") #remove qualquer espaço e 'Z' do início da string

[comment]: # ({/561f79d7-01a5023c})

[comment]: # ({a67fc1e0-de3605ed})
##### mid(value,start,length) {#mid}

Retorna uma substring de N caracteres começando na posição de caractere especificada por 'start'.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **start** - posição inicial da substring;<br>
-   **length** - posições a serem retornadas na substring.

Por exemplo, é possível retornar 'abbi' de um valor como 'Zabbix' se a posição inicial for 2 e as posições a serem retornadas forem 4.

Exemplo:

    mid(last(/host/key),2,4)="abbi"

[comment]: # ({/a67fc1e0-de3605ed})

[comment]: # ({f8b077e7-9e3e42f7})
##### repeat(value,count) {#repeat}

Repete uma string.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **count** - o número de vezes a repetir.

Exemplo:

    repeat(last(/host/key),2) #repete o valor duas vezes

[comment]: # ({/f8b077e7-9e3e42f7})

[comment]: # ({54a6774a-6aa607aa})
##### replace(value,pattern,replacement) {#replace}

Procura o padrão no valor e substitui pelo valor de substituição. Todas as ocorrências do padrão serão substituídas.<br>
Tipos de valores suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **pattern** - o padrão a ser encontrado;<br>
-   **replacement** - a string para substituir o padrão.

Exemplo:

    replace(last(/host/key),"ibb","abb") #substitui todos os 'ibb' por 'abb'

[comment]: # ({/54a6774a-6aa607aa})

[comment]: # ({30c04fe6-ccefcd9e})
##### right(value,count) {#right}

Retorna os caracteres mais à direita do valor.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **count** - o número de caracteres a serem retornados.

Por exemplo, você pode retornar 'bix' de 'Zabbix' especificando 3 caracteres mais à direita para retornar. Veja também [left()](#left).

Exemplo:

    right(last(/host/key),3) #retorna três caracteres mais à direita

[comment]: # ({/30c04fe6-ccefcd9e})

[comment]: # ({d1d00105-6e9972ef})
##### rtrim(value,<chars>) {#rtrim}

Remove os caracteres especificados do final da string.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **chars** (opcional) - especifica os caracteres a serem removidos.

Espaços em branco são removidos à direita por padrão (se nenhum caractere opcional for especificado). Veja também: [ltrim()](#ltrim), [trim()](#trim).

Exemplos:

    rtrim(last(/host/key)) #remove espaços em branco do final da string
    rtrim(last(/host/key),"x") #remove qualquer 'x' do final da string
    rtrim(last(/host/key),"x ") #remove qualquer 'x' e espaço do final da string

[comment]: # ({/d1d00105-6e9972ef})

[comment]: # ({a119fc60-97fb4186})
##### trim(value,<chars>) {#trim}

Remove os caracteres especificados do início e do final da string.<br>
Tipos de valor suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **chars** (opcional) - especifica os caracteres a serem removidos.

Espaços em branco são removidos de ambos os lados por padrão (se nenhum caractere opcional for especificado). Veja também: [ltrim()](#ltrim), [rtrim()](#rtrim).

Exemplos:

    trim(last(/host/key)) #remove espaços em branco do início e do final da string
    trim(last(/host/key),"_") #remove '_' do início e do final da string

[comment]: # ({/a119fc60-97fb4186})

[comment]: # ({ab4c5ed4-b7fde6b3})
##### xmlxpath(value,path,<default>) {#xmlxpath}

Retorna o resultado do XML XPath.<br>
Tipos de valores suportados: *String*, *Text*, *Log*.

Parâmetros:

-   **value** - o valor a ser verificado;<br>
-   **path** - o caminho (deve estar entre aspas);<br>
-   **default** - o valor opcional de fallback se a consulta XML XPath retornar um conjunto de nós vazio. Não será retornado se o resultado vazio não for um conjunto de nós (ou seja, string vazia). Em outros erros, será retornada uma falha (por exemplo, "invalid expression").

Exemplo:

    xmlxpath(last(/host/xml_result),"/response/error/status")

[comment]: # ({/ab4c5ed4-b7fde6b3})

[comment]: # ({ba59dd3a-b8eeecec})
Veja [todas as funções suportadas](/manual/appendix/functions).

[comment]: # ({/ba59dd3a-b8eeecec})
