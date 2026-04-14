[comment]: # attributes: notoc

[comment]: # ({21daac02-ca911365})
# 2 Funções Bitwise

Todas as funções listadas aqui são suportadas em:

-   [Expressões de trigger](/manual/config/triggers/expression)
-   [Itens calculados](/manual/config/items/itemtypes/calculated)
-   [Macros de expressão](/manual/config/macros/expression_macros)

As funções são listadas sem informações adicionais. Clique na função para ver os detalhes completos.

|Função|Descrição|
|--|--------|
|[bitand](#bitand)|O valor do "E bit a bit" de um valor de item e máscara.|
|[bitlshift](#bitlshift)|O deslocamento bit a bit para a esquerda de um valor de item.|
|[bitnot](#bitnot)|O valor do "NÃO bit a bit" de um valor de item.|
|[bitor](#bitor)|O valor do "OU bit a bit" de um valor de item e máscara.|
|[bitrshift](#bitrshift)|O deslocamento bit a bit para a direita de um valor de item.|
|[bitxor](#bitxor)|O valor do "OU exclusivo bit a bit" de um valor de item e máscara.|

[comment]: # ({/21daac02-ca911365})

[comment]: # ({e635e2a6-6803853f})
### Detalhes da função

Algumas observações gerais sobre os parâmetros da função:

-   Os parâmetros da função são separados por vírgula
-   Expressões são aceitas como parâmetros
-   Parâmetros opcionais da função (ou partes do parâmetro) são indicados por
    `<` `>`

[comment]: # ({/e635e2a6-6803853f})

[comment]: # ({79f53232-7ffd1e30})
##### bitand(value,mask) {#bitand}

O valor de "E bit a bit" de um valor de item e máscara.<br>
Tipos de valores suportados: *Integer*.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **mask** (obrigatório) - um inteiro sem sinal de 64 bits (0 - 18446744073709551615).

Embora a comparação seja feita de forma bit a bit, todos os valores devem ser fornecidos e retornados em decimal. Por exemplo, verificar o 3º bit é feito comparando com 4, não 100.

Exemplos:

    bitand(last(/host/key),12)=8 or bitand(last(/host/key),12)=4 #3º ou 4º bit definido, mas não ambos ao mesmo tempo
    bitand(last(/host/key),20)=16 #3º bit não definido e 5º bit definido

[comment]: # ({/79f53232-7ffd1e30})

[comment]: # ({dbf180d5-31f09935})
##### bitlshift(value,bits to shift) {#bitlshift}

O deslocamento de bits para a esquerda de um valor de item.<br>
Tipos de valores suportados: *Integer*.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **bits to shift** (obrigatório) - o número de bits a serem deslocados.

Embora a comparação seja feita de forma bit a bit, todos os valores devem ser fornecidos e retornados em decimal. Por exemplo, a verificação do 3º bit é feita comparando com 4, não com 100.

[comment]: # ({/dbf180d5-31f09935})

[comment]: # ({6e54f229-d3633e68})
##### bitnot(value) {#bitnot}

O valor de "bitwise NOT" de um valor de item.<br>
Tipos de valores suportados: *Integer*.

Parâmetro:

-   **value** - o valor a ser verificado.

Embora a comparação seja feita de forma bit a bit, todos os valores devem ser fornecidos e retornados em decimal. Por exemplo, a verificação do 3º bit é feita comparando com 4, não com 100.

[comment]: # ({/6e54f229-d3633e68})

[comment]: # ({cd28d91c-781b9d08})
##### bitor(value,mask) {#bitor}

O valor de "OU bit a bit" de um valor de item e máscara.<br>
Tipos de valores suportados: *Integer*.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **mask** (obrigatório) - um inteiro sem sinal de 64 bits (0 - 18446744073709551615).

Embora a comparação seja feita de forma bit a bit, todos os valores devem ser fornecidos e retornados em decimal. Por exemplo, a verificação do 3º bit é feita comparando com 4, não com 100.

[comment]: # ({/cd28d91c-781b9d08})

[comment]: # ({6dede4f6-ade72509})
##### bitrshift(value,bits to shift) {#bitrshift}

O deslocamento de bits para a direita de um valor de item.<br>
Tipos de valores suportados: *Integer*.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **bits to shift** (obrigatório) - o número de bits a serem deslocados.

Embora a comparação seja feita de forma bit a bit, todos os valores devem ser fornecidos e retornados em decimal. Por exemplo, a verificação do 3º bit é feita comparando com 4, não com 100.

[comment]: # ({/6dede4f6-ade72509})

[comment]: # ({2384b1d9-51a714f0})
##### bitxor(value,mask) {#bitxor}

O valor de "OU exclusivo bit a bit" de um valor de item e máscara.<br>
Tipos de valores suportados: *Integer*.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **mask** (obrigatório) - um inteiro sem sinal de 64 bits (0 - 18446744073709551615).

Embora a comparação seja feita de forma bit a bit, todos os valores devem ser fornecidos e retornados em decimal. Por exemplo, a verificação do 3º bit é feita comparando com 4, não com 100.

[comment]: # ({/2384b1d9-51a714f0})

[comment]: # ({ba59dd3a-e800d07b})
Veja [todas as funções suportadas](/manual/appendix/functions).

[comment]: # ({/ba59dd3a-e800d07b})
