[comment]: # attributes: notoc

[comment]: # ({666e2f6b-ef4bef6c})
# 6 Funções matemáticas

Todas as funções listadas aqui são suportadas em:

-   [Expressões de trigger](/manual/config/triggers/expression)
-   [Itens calculados](/manual/config/items/itemtypes/calculated)
-   [Macros de expressão](/manual/config/macros/expression_macros)

Funções matemáticas são suportadas com tipos de valores float e integer,
a menos que indicado de outra forma.

As funções são listadas sem informações adicionais. Clique na função para ver os detalhes completos.

|Função|Descrição|
|--|--------|
|[abs](#abs)|O valor absoluto de um valor.|
|[acos](#acos)|O arco cosseno de um valor como um ângulo, expresso em radianos.|
|[asin](#asin)|O arco seno de um valor como um ângulo, expresso em radianos.|
|[atan](#atan)|O arco tangente de um valor como um ângulo, expresso em radianos.|
|[atan2](#atan2)|O arco tangente das coordenadas ordenada (valor) e abscissa especificadas como um ângulo, expresso em radianos.|
|[avg](#avg)|O valor médio dos valores de item referenciados.|
|[cbrt](#cbrt)|A raiz cúbica de um valor.|
|[ceil](#ceil)|Arredonda o valor para cima para o inteiro mais próximo maior ou igual.|
|[cos](#cos)|O cosseno de um valor, onde o valor é um ângulo expresso em radianos.|
|[cosh](#cosh)|O cosseno hiperbólico de um valor.|
|[cot](#cot)|A cotangente de um valor, onde o valor é um ângulo expresso em radianos.|
|[degrees](#degrees)|Converte um valor de radianos para graus.|
|[e](#e)|O número de Euler (2.718281828459045).|
|[exp](#exp)|O número de Euler elevado à potência de um valor.|
|[expm1](#expm1)|O número de Euler elevado à potência de um valor menos 1.|
|[floor](#floor)|Arredonda o valor para baixo para o inteiro mais próximo menor ou igual.|
|[log](#log)|O logaritmo natural.|
|[log10](#log10)|O logaritmo decimal.|
|[max](#max)|O maior valor dos valores de item referenciados.|
|[min](#min)|O menor valor dos valores de item referenciados.|
|[mod](#mod)|O resto da divisão.|
|[pi](#pi)|A constante Pi (3.14159265358979).|
|[power](#power)|A potência de um valor.|
|[radians](#radians)|Converte um valor de graus para radianos.|
|[rand](#rand)|Retorna um valor inteiro aleatório.|
|[round](#round)|Arredonda o valor para casas decimais.|
|[signum](#signum)|Retorna '-1' se um valor for negativo, '0' se um valor for zero, '1' se um valor for positivo.|
|[sin](#sin)|O seno de um valor, onde o valor é um ângulo expresso em radianos.|
|[sinh](#sinh)|O seno hiperbólico de um valor, onde o valor é um ângulo expresso em radianos.|
|[sqrt](#sqrt)|A raiz quadrada de um valor.|
|[sum](#sum)|A soma dos valores de item referenciados.| 
|[tan](#tan)|A tangente de um valor.|
|[truncate](#truncate)|Trunca o valor para casas decimais.|

[comment]: # ({/666e2f6b-ef4bef6c})

[comment]: # ({e635e2a6-f932d69d})
### Detalhes da função

Algumas observações gerais sobre os parâmetros da função:

-   Os parâmetros da função são separados por vírgula
-   Expressões são aceitas como parâmetros
-   Parâmetros opcionais da função (ou partes do parâmetro) são indicados por
    `<` `>`

[comment]: # ({/e635e2a6-f932d69d})

[comment]: # ({39973c9a-89cbc486})
##### abs(value) {#abs}

O valor absoluto (a partir de 0) de um valor.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o valor absoluto de '3' ou '-3' será '3'.

Exemplo:

    abs(last(/host/key))>10

[comment]: # ({/39973c9a-89cbc486})

[comment]: # ({754d73c7-f40a2e61})
##### acos(value) {#acos}

O arco-cosseno de um valor como um ângulo, expresso em radianos.

Parâmetro:

-   **value** - o valor a ser verificado

O valor deve estar entre -1 e 1. Por exemplo, o arco-cosseno de um valor '0.5' será '2.0943951'.

Exemplo:

    acos(last(/host/key))

[comment]: # ({/754d73c7-f40a2e61})

[comment]: # ({f32d79d9-b44dbca5})
##### asin(value) {#asin}

O arco seno de um valor como um ângulo, expresso em radianos.

Parâmetro:

-   **value** - o valor a ser verificado

O valor deve estar entre -1 e 1. Por exemplo, o arco seno de um valor '0.5' será '-0.523598776'.

Exemplo:

    asin(last(/host/key))

[comment]: # ({/f32d79d9-b44dbca5})

[comment]: # ({debc5495-08e0843c})
##### atan(value) {#atan}

O arco-tangente de um valor como um ângulo, expresso em radianos.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o arco-tangente de um valor '1' será '0.785398163'.

Exemplo:

    atan(last(/host/key))

[comment]: # ({/debc5495-08e0843c})

[comment]: # ({1c279561-6df7b343})
##### atan2(value,abscissa) {#atan2}

O arco-tangente das coordenadas de ordenada (valor) e abscissa especificadas como um ângulo, expresso em radianos.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **abscissa** - o valor da abscissa.

Por exemplo, o arco-tangente das coordenadas de ordenada e abscissa de um valor '1' será '2.21429744'.

Exemplo:

    atan2(last(/host/key),2)

[comment]: # ({/1c279561-6df7b343})

[comment]: # ({94ba0bc0-6d42ceda})
##### avg(<value1>,<value2>,...) {#avg}

O valor médio dos valores dos items referenciados.

Parâmetro:

-   **valueX** - o valor retornado por outra função que está trabalhando com o histórico do item.

Exemplo:

    avg(avg(/host/key,1h),avg(/host2/key2,1h))

[comment]: # ({/94ba0bc0-6d42ceda})

[comment]: # ({ef0cb9ef-65742fe9})
##### cbrt(value) {#cbrt}

A raiz cúbica de um valor.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, a raiz cúbica de '64' será '4', de '63' será '3.97905721'.

Exemplo:

    cbrt(last(/host/key))

[comment]: # ({/ef0cb9ef-65742fe9})

[comment]: # ({696b523c-4290a457})
##### ceil(value) {#ceil}

Arredonda o valor para o inteiro mais próximo, maior ou igual.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, '2.4' será arredondado para '3'. Veja também [floor()](#floor).

Exemplo:

    ceil(last(/host/key))

[comment]: # ({/696b523c-4290a457})

[comment]: # ({dee428c3-b07f5dfa})
##### cos(value) {#cos}

O cosseno de um valor, onde o valor é um ângulo expresso em radianos.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o cosseno de um valor '1' será '0.54030230586'.

Exemplo:

    cos(last(/host/key))

[comment]: # ({/dee428c3-b07f5dfa})

[comment]: # ({a9e4704e-4df693f6})
##### cosh(value) {#cosh}

O cosseno hiperbólico de um valor.
Retorna o valor como um número real, não como notação científica.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o cosseno hiperbólico de um valor '1' será '1.54308063482'.

Exemplo:

    cosh(last(/host/key))

[comment]: # ({/a9e4704e-4df693f6})

[comment]: # ({b169abdb-7b0480bb})
##### cot(value) {#cot}

O cotangente de um valor, onde o valor é um ângulo expresso em radianos.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o cotangente de um valor '1' será '0.54030230586'.

Exemplo:

    cot(last(/host/key))

[comment]: # ({/b169abdb-7b0480bb})

[comment]: # ({49d843a0-552d8ac9})
##### degrees(value) {#degrees}

Converte um valor de radianos para graus.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, um valor '1' convertido para graus será '57.2957795'.

Exemplo:

    degrees(last(/host/key))

[comment]: # ({/49d843a0-552d8ac9})

[comment]: # ({7078d3f3-790837bf})
##### e {#e}

O número de Euler (2.718281828459045).

Exemplo:

    e()

[comment]: # ({/7078d3f3-790837bf})

[comment]: # ({329513b5-5f0104cf})
##### exp(value) {#exp}

O número de Euler elevado a uma potência de um valor.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o número de Euler elevado à potência de um valor '2' será '7.38905609893065'.

Exemplo:

    exp(last(/host/key))

[comment]: # ({/329513b5-5f0104cf})

[comment]: # ({ae4a884c-fa7bce72})
##### expm1(value) {#expm1}

O número de Euler elevado a um valor menos 1.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o número de Euler elevado ao valor '2' menos 1 será '6.38905609893065'.

Exemplo:

    expm1(last(/host/key))

[comment]: # ({/ae4a884c-fa7bce72})

[comment]: # ({d6651028-367cea41})
##### floor(value) {#floor}

Arredonda o valor para baixo para o inteiro menor ou igual mais próximo.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, '2.6' será arredondado para baixo para '2'. Veja também [ceil()](#ceil).

Exemplo:

    floor(last(/host/key))

[comment]: # ({/d6651028-367cea41})

[comment]: # ({fb4ffc82-02960b00})
##### log(value) {#log}

O logaritmo natural.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o logaritmo natural de um valor '2' será '0.69314718055994529'.

Exemplo:

    log(last(/host/key))

[comment]: # ({/fb4ffc82-02960b00})

[comment]: # ({e44235f6-9eb02241})
##### log10(value) {#log10}

O logaritmo decimal.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o logaritmo decimal de um valor '5' será '0.69897000433'.

Exemplo:

    log10(last(/host/key))

[comment]: # ({/e44235f6-9eb02241})

[comment]: # ({3b20d32e-9b8efc17})
##### max(<value1>,<value2>,...) {#max}

O maior valor dos valores de item referenciados.

Parâmetro:

-   **valueX** - o valor retornado por outra função que está trabalhando com o histórico do item.

Exemplo:

    max(avg(/host/key,1h),avg(/host2/key2,1h))

[comment]: # ({/3b20d32e-9b8efc17})

[comment]: # ({f8d47c9b-5e82e822})
##### min(<valor1>,<valor2>,...) {#min}

O menor valor dos valores de item referenciados.

Parâmetro:

-   **valorX** - o valor retornado por outra função que está trabalhando com o histórico do item.

Exemplo:

    min(avg(/host/key,1h),avg(/host2/key2,1h))

[comment]: # ({/f8d47c9b-5e82e822})

[comment]: # ({0c1c211e-120dd48b})
##### mod(value,denominator) {#mod}

O resto da divisão.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **denominator** - o denominador da divisão.

Por exemplo, o resto da divisão de um valor '5' com o denominador da divisão '2' será '1'.

Exemplo:

    mod(last(/host/key),2)

[comment]: # ({/0c1c211e-120dd48b})

[comment]: # ({5fae5f18-d8cd6290})
##### pi {#pi}

A constante Pi (3.14159265358979).

Exemplo:

    pi()

[comment]: # ({/5fae5f18-d8cd6290})

[comment]: # ({e5f39714-617a0fc5})
##### power(value,power value) {#power}

A potência de um valor.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **power value** - a potência N a ser usada.

Por exemplo, a 3ª potência de um valor '2' será '8'.

Exemplo:

    power(last(/host/key),3)

[comment]: # ({/e5f39714-617a0fc5})

[comment]: # ({2e3144c2-c94a9d57})
##### radians(value) {#radians}

Converte um valor de graus para radianos.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, um valor '1' convertido para radianos será '0.0174532925'.

Exemplo:

    radians(last(/host/key))

[comment]: # ({/2e3144c2-c94a9d57})

[comment]: # ({91941daf-16f1713f})
##### rand {#rand}

Retorna um valor inteiro aleatório. Um número pseudo-aleatório gerado usando o tempo como semente (suficiente para fins matemáticos, mas não para criptografia).

Exemplo:

    rand()

[comment]: # ({/91941daf-16f1713f})

[comment]: # ({d95689d5-e19fd7cb})
##### round(value,decimal places) {#round}

Arredonda o valor para casas decimais.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **decimal places** - especifica as casas decimais para arredondamento (0 também é possível).

Por exemplo, um valor '2.5482' arredondado para 2 casas decimais será '2.55'.

Exemplo:

    round(last(/host/key),2)

[comment]: # ({/d95689d5-e19fd7cb})

[comment]: # ({12a89282-9668b2dc})
##### signum(value) {#signum}

Retorna '-1' se o valor for negativo, '0' se o valor for zero, '1' se o valor for positivo.

Parâmetro:

-   **value** - o valor a ser verificado.

Exemplo:

    signum(last(/host/key))

[comment]: # ({/12a89282-9668b2dc})

[comment]: # ({8b506ba0-1c54e7c1})
##### sin(value) {#sin}

O seno de um valor, onde o valor é um ângulo expresso em radianos.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o seno de um valor '1' será '0.8414709848'.

Exemplo:

    sin(last(/host/key))

[comment]: # ({/8b506ba0-1c54e7c1})

[comment]: # ({8e4e9ad3-f2223e46})
##### sinh(value) {#sinh}

O seno hiperbólico de um valor.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, o seno hiperbólico de um valor '1' será '1.17520119364'.

Exemplo:

    sinh(last(/host/key))

[comment]: # ({/8e4e9ad3-f2223e46})

[comment]: # ({b3339bb1-a732b60e})
##### sqrt(value) {#sqrt}

A raiz quadrada de um valor.<br>
Esta função irá falhar com um valor negativo.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, a raiz quadrada de um valor '3.5' será '1.87082869339'.

Exemplo:

    sqrt(last(/host/key))

[comment]: # ({/b3339bb1-a732b60e})

[comment]: # ({f850beb9-0bbc007d})
##### sum(<value1>,<value2>,...) {#sum}

A soma dos valores dos items referenciados.

Parâmetro:

-   **valueX** - o valor retornado por outra função que está trabalhando com o histórico do item.

Exemplo:

    sum(avg(/host/key,1h),avg(/host2/key2,1h))

[comment]: # ({/f850beb9-0bbc007d})

[comment]: # ({f06f407d-49e10a41})
##### tan(value) {#tan}

A tangente de um valor.

Parâmetro:

-   **value** - o valor a ser verificado

Por exemplo, a tangente de um valor '1' será '1.55740772465'.

Exemplo:

    tan(last(/host/key))

[comment]: # ({/f06f407d-49e10a41})

[comment]: # ({4a3d082a-53de5a0f})
##### truncate(value,decimal places) {#truncate}

Trunca o valor para casas decimais.

Parâmetros:

-   **value** - o valor a ser verificado;
-   **decimal places** - especifica as casas decimais para truncar (0 também é possível).

Por exemplo, um valor '2.5482' truncado para 2 casas decimais será '2.54'.

Exemplo:

    truncate(last(/host/key),2)

[comment]: # ({/4a3d082a-53de5a0f})

[comment]: # ({544a48ff-92620b8c})
Veja [todas as funções suportadas](/manual/appendix/functions).

[comment]: # ({/544a48ff-92620b8c})
