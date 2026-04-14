[comment]: # ({b8c65ad1-b8c65ad1})
# 7 Items calculados

[comment]: # ({/b8c65ad1-b8c65ad1})

[comment]: # ({62bc54c2-43ebe58c})
#### Visão geral

Um item calculado permite criar um cálculo com base nos valores de alguns itens existentes. Por exemplo, você pode querer calcular a média horária de algum valor de item ou calcular o valor total para um grupo de itens. É para isso que serve um item calculado.

Os cálculos podem usar tanto:

- valores únicos de itens individuais
- um filtro complexo para selecionar vários itens para agregação (consulte [cálculos agregados](/manual/config/items/itemtypes/calculated/aggregate) para obter detalhes)

Itens calculados são uma forma de criar fontes de dados virtuais. Todos os cálculos são feitos apenas pelo Zabbix server. Os valores são periodicamente calculados com base na expressão aritmética utilizada.

Os dados resultantes são armazenados no banco de dados do Zabbix como para qualquer outro item; tanto os valores de histórico quanto de tendência são armazenados e gráficos podem ser gerados.

::: noteclassic
Se o resultado do cálculo for um valor float, ele será convertido para inteiro se o tipo de informação do item calculado for *Numérico (sem sinal)*.

Além disso, se não houver dados recentes no cache e não houver período de consulta definido na função, o Zabbix, por padrão, irá buscar no passado até uma semana para consultar o banco de dados por valores históricos.
:::

Itens calculados compartilham sua sintaxe com [expressões](/manual/config/triggers/expression) de trigger. A comparação com strings é permitida em itens calculados. Itens calculados podem ser referenciados por macros ou outras entidades, assim como qualquer outro tipo de item.

Para usar itens calculados, escolha o tipo de item **Calculado**.

[comment]: # ({/62bc54c2-43ebe58c})

[comment]: # ({59116c72-ddc35784})
#### Campos configuráveis

A **key** é um identificador único do item (por host). Você pode criar qualquer nome de key usando os símbolos suportados.

A definição do cálculo deve ser inserida no campo **Fórmula**. Não há conexão entre a fórmula e a key. Os parâmetros da key não são usados de nenhuma forma na fórmula.

A sintaxe de uma fórmula simples é:

    function(/host/key,<parâmetro1>,<parâmetro2>,...)

onde:

|   |   |
|--|--------|
|*function*|Uma das [funções suportadas](/manual/appendix/functions): last, min, max, avg, count, etc|
|*host*|Host do item que é usado para o cálculo.<br>O host atual pode ser omitido (ou seja, como em `function(//key,parameter,...)`).|
|*key*|Key do item que é usado para o cálculo.<br>Itens que retornam valores com o [tipo de dado](/manual/config/items/item#configuration) binário não são suportados.|
|*parameter(s)*|Parâmetros da função, se necessário.<br>[Sufixos de tempo](/manual/appendix/suffixes#time-suffixes) e [sufixos de tamanho de memória](/manual/appendix/suffixes#memory-size-suffixes) são suportados.|

::: noteimportant
[Macros de usuário](/manual/config/macros/user_macros)
na fórmula serão expandidas se usadas para referenciar um parâmetro de função, parâmetro de filtro de item ou uma constante. Macros de usuário NÃO serão expandidas se referenciando uma função, nome de host, key de item, parâmetro de key de item ou operador.
:::

Uma fórmula mais complexa pode usar uma combinação de funções, operadores e parênteses. Você pode usar todas as funções e [operadores](/manual/config/triggers/expression#operators) suportados em expressões de trigger. A lógica e a precedência dos operadores são exatamente as mesmas.

Ao contrário das expressões de trigger, o Zabbix processa itens calculados de acordo com o intervalo de atualização do item, e não ao receber um novo valor.

Todos os itens que são referenciados por funções de histórico na fórmula do item calculado devem existir e estar coletando dados. Além disso, se você alterar a key do item de um item referenciado, deverá atualizar manualmente todas as fórmulas que usam essa key.

Um item calculado pode se tornar não suportado em vários casos:

-   item(s) referenciado(s)
    -   não é encontrado
    -   está desabilitado
    -   pertence a um host desabilitado
    -   não é suportado (exceto com a função nodata() e
        [operadores](/manual/config/triggers/expression#operators) com
        valores desconhecidos)
-   sem dados para calcular uma função
-   divisão por zero
-   sintaxe incorreta usada

[comment]: # ({/59116c72-ddc35784})

[comment]: # ({82c22f4f-82c22f4f})
#### Exemplos de uso

[comment]: # ({/82c22f4f-82c22f4f})

[comment]: # ({426ab71a-426ab71a})
##### Exemplo 1

Calculando a porcentagem de espaço livre em disco em '/'.

Uso da função **last**:

    100*last(//vfs.fs.size[/,free])/last(//vfs.fs.size[/,total])

O Zabbix pegará os valores mais recentes para os espaços livres e totais em disco e calculará a porcentagem de acordo com a fórmula fornecida.

[comment]: # ({/426ab71a-426ab71a})

[comment]: # ({77bcdfd9-77bcdfd9})
##### Exemplo 2

Calculando uma média de 10 minutos do número de valores processados pelo
Zabbix.

Uso da função **avg**:

    avg(/Zabbix Server/zabbix[wcache,values],10m)

Observe que o uso extensivo de items calculados com longos períodos de tempo pode
afetar o desempenho do Zabbix server.

[comment]: # ({/77bcdfd9-77bcdfd9})

[comment]: # ({5d068733-5d068733})
##### Exemplo 3

Calculando a largura de banda total em eth0.

Soma de duas funções:

    last(//net.if.in[eth0,bytes])+last(//net.if.out[eth0,bytes])

[comment]: # ({/5d068733-5d068733})

[comment]: # ({f8b53af1-f8b53af1})
##### Exemplo 4

Calculando a porcentagem do tráfego de entrada.

Expressão mais complexa:

    100*last(//net.if.in[eth0,bytes])/(last(//net.if.in[eth0,bytes])+last(//net.if.out[eth0,bytes]))

Veja também: [Exemplos de cálculos agregados](/manual/config/items/itemtypes/calculated/aggregate#usage_examples)

[comment]: # ({/f8b53af1-f8b53af1})
