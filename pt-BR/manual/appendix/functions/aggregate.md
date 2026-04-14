[comment]: # attributes: notoc

[comment]: # ({ac717204-ee60e21e})
# 1 Funções agregadas

Exceto quando indicado de outra forma, todas as funções listadas aqui são suportadas em:

-   [Expressões de trigger](/manual/config/triggers/expression)
-   [Itens calculados](/manual/config/items/itemtypes/calculated)
-   [Macros de expressão](/manual/config/macros/expression_macros)

As funções agregadas podem trabalhar com:

-   histórico de items, por exemplo, `min(/host/key,1h)`
-   [funções foreach](/manual/appendix/functions/aggregate/foreach) como
    o único parâmetro, por exemplo, `min(last_foreach(/*/key))` (apenas em itens calculados; não pode ser usado em triggers)

As funções são listadas sem informações adicionais. Clique na função para ver os detalhes completos.

|Função|Descrição|
|--|--------|
|[avg](#avg)|O valor médio de um item dentro do período de avaliação definido.|
|[bucket_percentile](#bucket-percentile)|Calcula o percentil a partir dos buckets de um histograma.|
|[count](#count)|A contagem de valores em um array retornado por uma função foreach.|
|[histogram_quantile](#histogram-quantile)|Calcula o φ-quantil a partir dos buckets de um histograma.|
|[item_count](#item-count)|A contagem de itens existentes na configuração que correspondem aos critérios de filtro.|
|[kurtosis](#kurtosis)|A "caudacidade" da distribuição de probabilidade nos valores coletados dentro do período de avaliação definido.|
|[mad](#mad)|O desvio absoluto da mediana nos valores coletados dentro do período de avaliação definido.|
|[max](#max)|O maior valor de um item dentro do período de avaliação definido.|
|[min](#min)|O menor valor de um item dentro do período de avaliação definido.|
|[skewness](#skewness)|A assimetria da distribuição de probabilidade nos valores coletados dentro do período de avaliação definido.|
|[stddevpop](#stddevpop)|O desvio padrão da população nos valores coletados dentro do período de avaliação definido.|
|[stddevsamp](#stddevsamp)|O desvio padrão da amostra nos valores coletados dentro do período de avaliação definido.|
|[sum](#sum)|A soma dos valores coletados dentro do período de avaliação definido.|
|[sumofsquares](#sumofsquares)|A soma dos quadrados nos valores coletados dentro do período de avaliação definido.|
|[varpop](#varpop)|A variância da população dos valores coletados dentro do período de avaliação definido.|
|[varsamp](#varsamp)|A variância da amostra dos valores coletados dentro do período de avaliação definido.|

[comment]: # ({/ac717204-ee60e21e})

[comment]: # ({2acead3e-4d343eb8})
#### Parâmetros comuns

-   `/host/key` é um parâmetro obrigatório comum para as funções que referenciam o histórico do item do host
-   `(sec|#num)<:deslocamento de tempo>` é um parâmetro comum para as funções que referenciam o histórico do item do host, onde:
    -   **sec** - [período de avaliação](/manual/config/triggers#evaluation-period) máximo em segundos (sufixos de [tempo](/manual/appendix/suffixes) podem ser usados), ou
    -   **\#num** - [intervalo de avaliação](/manual/config/triggers#evaluation-period) máximo nos últimos valores coletados (se precedido por um sinal de hash)
    -   **deslocamento de tempo** (opcional) permite mover o ponto de avaliação para trás no tempo. Veja [mais detalhes](/manual/config/triggers/expression#time-shift) sobre como especificar o deslocamento de tempo.

[comment]: # ({/2acead3e-4d343eb8})

[comment]: # ({c645f0e4-fe53c04c})
### Detalhes da função

Algumas observações gerais sobre os parâmetros da função:

-   Os parâmetros da função são separados por vírgula
-   Parâmetros opcionais da função (ou partes do parâmetro) são indicados por
    `<` `>`
-   Parâmetros específicos da função são descritos com cada função
-   Os parâmetros `/host/key` e `(sec|#num)<:time shift>` nunca devem ser
    colocados entre aspas

[comment]: # ({/c645f0e4-fe53c04c})

[comment]: # ({4d97f370-f5993b4c})
##### avg(/host/key,(sec|#num)<:time shift>) {#avg}

O valor médio de um item dentro do período de avaliação definido.<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Funções foreach](/manual/appendix/functions/aggregate/foreach) suportadas: *avg_foreach*, *count_foreach*, *exists_foreach*, *last_foreach*, *max_foreach*, *min_foreach*, *sum_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

O deslocamento de tempo é útil quando há necessidade de comparar o valor médio atual com o valor médio de algum tempo atrás.

Exemplos:

    avg(/host/key,1h) #o valor médio da última hora até agora
    avg(/host/key,1h:now-1d) #o valor médio de uma hora de 25 horas atrás até 24 horas atrás a partir de agora
    avg(/host/key,#5) #o valor médio dos cinco valores mais recentes
    avg(/host/key,#5:now-1d) #o valor médio dos cinco valores mais recentes, excluindo os valores recebidos nas últimas 24 horas

[comment]: # ({/4d97f370-f5993b4c})

[comment]: # ({e5f45676-af24d13f})
##### bucket_percentile(filtro de item,período de tempo,porcentagem) {#bucket-percentile}

Calcula o percentil a partir dos buckets de um histograma.<br>

Parâmetros:

-   **filtro de item** - veja [filtro de item](/manual/appendix/functions/aggregate/foreach#item-filter-syntax);<br>
-   **período de tempo** - veja [período de tempo](/manual/appendix/functions/aggregate/foreach#time-period);<br>
-   **porcentagem** - porcentagem (0-100).

Comentários:

-   Suportado apenas em items calculados;
-   Esta função é um alias para `histogram_quantile(porcentagem/100, bucket_rate_foreach(filtro de item, período de tempo, 1))`.

[comment]: # ({/e5f45676-af24d13f})

[comment]: # ({bd45a998-3c498650})
##### count(func_foreach(item filter,<período de tempo>),<operador>,<padrão>) {#count}

A contagem de valores em um array retornado por uma função foreach.<br>
[Funções foreach](/manual/appendix/functions/aggregate/foreach) suportadas: *avg_foreach*, *count_foreach*, *exists_foreach*, *last_foreach*, *max_foreach*, *min_foreach*, *sum_foreach*.

Parâmetros:

-   **func_foreach** - função foreach para a qual o número de valores retornados deve ser contado. Veja [funções foreach](/manual/appendix/functions/aggregate/foreach) para detalhes. Observe que count_foreach e bucket_rate_foreach suportam [parâmetros adicionais](/manual/appendix/functions/aggregate/foreach#additional-parameters).
-   **item filter** - veja [filtro de item](/manual/appendix/functions/aggregate/foreach#item-filter-syntax);<br>
-   **período de tempo** - veja [período de tempo](/manual/appendix/functions/aggregate/foreach#time-period);<br>
-   **operador** (deve estar entre aspas duplas). `operadores` suportados:<br>*eq* - igual<br>*ne* - diferente<br>*gt* - maior<br>*ge* - maior ou igual<br>*lt* - menor<br>*le* - menor ou igual<br>*like* - corresponde se contiver o padrão (case-sensitive)<br>*bitand* - AND bit a bit<br>*regexp* - correspondência case-sensitive da expressão regular fornecida em `padrão`<br>*iregexp* - correspondência case-insensitive da expressão regular fornecida em `padrão`<br>
-   **padrão** - o padrão necessário (argumentos de string devem estar entre aspas duplas); suportado se *operador* for especificado no terceiro parâmetro.

Comentários:

-   Usar **count()** com uma função foreach relacionada ao histórico (max_foreach, avg_foreach, etc.) pode ter implicações de desempenho, enquanto usar **exists_foreach()**, que funciona apenas com dados de configuração, não terá esse efeito.
-   Os parâmetros opcionais *operador* ou *padrão* não podem ser deixados vazios após uma vírgula, apenas totalmente omitidos.
-   Com *bitand* como terceiro parâmetro, o quarto parâmetro `padrão` pode ser especificado como dois números, separados por '/': **numero_para_comparar/mascara**. count() calcula o "AND bit a bit" do valor e da *máscara* e compara o resultado com *numero_para_comparar*. Se o resultado do "AND bit a bit" for igual a *numero_para_comparar*, o valor é contado.<br>Se *numero_para_comparar* e *máscara* forem iguais, apenas a *máscara* precisa ser especificada (sem '/').
-   Com *regexp* ou *iregexp* como terceiro parâmetro, o quarto parâmetro `padrão` pode ser uma expressão regular comum ou [global](/manual/regular_expressions#global-regular-expressions) (começando com '@'). No caso de expressões regulares globais, a sensibilidade a maiúsculas e minúsculas é herdada das configurações da expressão regular global. Para fins de correspondência regexp, valores float sempre serão representados com 4 dígitos decimais após o '.'. Observe também que, para números grandes, a diferença na representação decimal (armazenada no banco de dados) e binária (usada pelo Zabbix server) pode afetar o 4º dígito decimal.

Exemplos:

    count(max_foreach(/*/net.if.in[*],1h)) #o número de items net.if.in que receberam dados na última hora até agora
    count(last_foreach(/*/vfs.fs.size[*,pused]),"gt",95) #o número de sistemas de arquivos com mais de 95% do espaço em disco usado

[comment]: # ({/bd45a998-3c498650})

[comment]: # ({194b52ff-f3ad7158})
##### histogram_quantile(quantile,bucket1,value1,bucket2,value2,...) {#histogram-quantile}

Calcula o φ-quantil a partir dos buckets de um histograma.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *bucket_rate_foreach*.

Parâmetros:

-   **quantile** - 0 ≤ φ ≤ 1;<br>
-   **bucketN, valueN** - pares de parâmetros inseridos manualmente (>=2) ou a resposta de [bucket_rate_foreach](/manual/appendix/functions/aggregate/foreach).

Comentários:

-   Suportado apenas em items calculados;
-   Corresponde funcionalmente ao '[histogram\_quantile](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram-quantile)' do PromQL;
-   Retorna -1 se os valores do último bucket 'Infinity' (*"+inf"*) forem iguais a 0.

Exemplos:

    histogram_quantile(0.75,1.0,last(/host/rate_bucket[1.0]),"+Inf",last(/host/rate_bucket[Inf]))
    histogram_quantile(0.5,bucket_rate_foreach(//item_key,30s))

[comment]: # ({/194b52ff-f3ad7158})

[comment]: # ({4a2129fd-c8e3133a})
##### item_count(item filter) {#item-count}

A contagem de items existentes na configuração que correspondem aos critérios do filtro.<br>
Tipo de valor suportado: *Integer*.

Parâmetro:

-   **item filter** - critérios para seleção de item, permite referência por grupo de hosts, host, chave do item e tags. Caracteres curinga são suportados. Veja [item filter](/manual/appendix/functions/aggregate/foreach#item-filter-syntax) para mais detalhes.<br>

Comentários:

-   Suportado apenas em items calculados;
-   Funciona como um alias para a função *count(exists_foreach(item_filter))*.

Exemplos:

    item_count(/*/agent.ping?[group="Host group 1"]) #o número de hosts com o item *agent.ping* no "Host group 1"

[comment]: # ({/4a2129fd-c8e3133a})

[comment]: # ({cfd357a7-88a54099})
##### kurtosis(/host/key,(sec|#num)<:time shift>) {#kurtosis}

A "cauda" da distribuição de probabilidade nos valores coletados dentro do período de avaliação definido. Veja também: [Kurtosis](https://en.wikipedia.org/wiki/Kurtosis).<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    kurtosis(/host/key,1h) #kurtosis para a última hora até agora

[comment]: # ({/cfd357a7-88a54099})

[comment]: # ({b4f667f5-bfb43a27})
##### mad(/host/key,(sec|#num)<:time shift>) {#mad}

O desvio absoluto da mediana nos valores coletados dentro do período de avaliação definido. Veja também: [Desvio absoluto da mediana](https://en.wikipedia.org/wiki/Median_absolute_deviation).<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    mad(/host/key,1h) #desvio absoluto da mediana para a última hora até agora

[comment]: # ({/b4f667f5-bfb43a27})

[comment]: # ({c98c27ea-5882010b})
##### max(/host/key,(sec|#num)<:time shift>) {#max}

O maior valor de um item dentro do período de avaliação definido.<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Funções foreach](/manual/appendix/functions/aggregate/foreach) suportadas: *avg_foreach*, *count_foreach*, *exists_foreach*, *last_foreach*, *max_foreach*, *min_foreach*, *sum_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    max(/host/key,1h) - min(/host/key,1h) #calcula a diferença entre os valores máximo e mínimo dentro da última hora até agora (o delta dos valores)

[comment]: # ({/c98c27ea-5882010b})

[comment]: # ({b40486f7-ffd1e499})
##### min(/host/key,(sec|#num)<:time shift>) {#min}

O menor valor de um item dentro do período de avaliação definido.<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Funções foreach](/manual/appendix/functions/aggregate/foreach) suportadas: *avg_foreach*, *count_foreach*, *exists_foreach*, *last_foreach*, *max_foreach*, *min_foreach*, *sum_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    max(/host/key,1h) - min(/host/key,1h) #calcula a diferença entre os valores máximo e mínimo dentro da última hora até agora (o delta dos valores)

[comment]: # ({/b40486f7-ffd1e499})

[comment]: # ({f51bbef9-6b6fb273})
##### skewness(/host/key,(sec|#num)<:time shift>) {#skewness}

A assimetria da distribuição de probabilidade nos valores coletados dentro do período de avaliação definido. Veja também: [Assimetria](https://en.wikipedia.org/wiki/Skewness).<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    skewness(/host/key,1h) #a assimetria para a última hora até agora

[comment]: # ({/f51bbef9-6b6fb273})

[comment]: # ({d1055a49-11c2ea25})
##### stddevpop(/host/key,(sec|#num)<:time shift>) {#stddevpop}

O desvio padrão da população nos valores coletados dentro do período de avaliação definido. Veja também: [Desvio padrão](https://en.wikipedia.org/wiki/Standard_deviation).<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    stddevpop(/host/key,1h) #o desvio padrão da população para a última hora até agora

[comment]: # ({/d1055a49-11c2ea25})

[comment]: # ({e14fed81-1db77c44})
##### stddevsamp(/host/key,(sec|#num)<:time shift>) {#stddevsamp}

O desvio padrão amostral nos valores coletados dentro do período de avaliação definido. Veja também: [Desvio padrão](https://en.wikipedia.org/wiki/Standard_deviation).<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Pelo menos dois valores de dados são necessários para que esta função funcione.

Exemplo:

    stddevsamp(/host/key,1h) #o desvio padrão amostral para a última hora até agora

[comment]: # ({/e14fed81-1db77c44})

[comment]: # ({5324ae63-0ecf79eb})
##### sum(/host/key,(sec|#num)<:time shift>) {#sum}

A soma dos valores coletados dentro do período de avaliação definido.<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Funções foreach](/manual/appendix/functions/aggregate/foreach) suportadas: *avg_foreach*, *count_foreach*, *exists_foreach*, *last_foreach*, *max_foreach*, *min_foreach*, *sum_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    sum(/host/key,1h) #a soma dos valores da última hora até agora

[comment]: # ({/5324ae63-0ecf79eb})

[comment]: # ({ccf32a69-6f6556f2})
##### sumofsquares(/host/key,(sec|#num)<:time shift>) {#sumofsquares}

A soma dos quadrados dos valores coletados dentro do período de avaliação definido.<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    sumofsquares(/host/key,1h) #a soma dos quadrados da última hora até agora

[comment]: # ({/ccf32a69-6f6556f2})

[comment]: # ({64b54da2-d299bd33})
##### varpop(/host/key,(sec|#num)<:time shift>) {#varpop}

A variância populacional dos valores coletados dentro do período de avaliação definido. Veja também: [Variance](https://en.wikipedia.org/wiki/Variance).<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Exemplo:

    varpop(/host/key,1h) #a variância populacional para a última hora até agora

[comment]: # ({/64b54da2-d299bd33})

[comment]: # ({d5214b81-b1bc041c})
##### varsamp(/host/key,(sec|#num)<:time shift>) {#varsamp}

A variância amostral dos valores coletados dentro do período de avaliação definido. Veja também: [Variance](https://en.wikipedia.org/wiki/Variance).<br>
Tipos de valores suportados: *Float*, *Integer*.<br>
[Função foreach](/manual/appendix/functions/aggregate/foreach) suportada: *last_foreach*.

Parâmetros: veja [parâmetros comuns](#common-parameters).

Pelo menos dois valores de dados são necessários para que esta função funcione.

Exemplo:

    varsamp(/host/key,1h) #a variância amostral para a última hora até agora

[comment]: # ({/d5214b81-b1bc041c})

[comment]: # ({ba59dd3a-541616fc})
Veja [todas as funções suportadas](/manual/appendix/functions).

[comment]: # ({/ba59dd3a-541616fc})

