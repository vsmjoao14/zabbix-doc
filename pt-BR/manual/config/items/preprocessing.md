[comment]: # ({cd1d3c06-cd1d3c06})
# 2 Pré-processamento de valor de item

[comment]: # ({/cd1d3c06-cd1d3c06})

[comment]: # ({bbea0d45-cb2c0d06})
#### Visão geral

O pré-processamento permite aplicar transformações aos valores dos items recebidos antes de salvá-los no banco de dados.
Essas transformações/etapas de pré-processamento são realizadas pelo Zabbix server ou proxy (se os items forem monitorados por proxy).

Esse recurso suporta uma variedade de casos de uso, como:

-   converter bytes em bits (por exemplo, multiplicando valores de tráfego de rede por "8");
-   calcular estatísticas por segundo para valores que aumentam incrementalmente;
-   aplicar expressões regulares para extrair ou modificar valores;
-   executar scripts personalizados nos valores;
-   descartar valores inalterados para otimizar o armazenamento no banco de dados.

Uma ou mais etapas de pré-processamento podem ser configuradas para um item.
Essas etapas são executadas na ordem em que são configuradas.

::: noteimportant
Se uma etapa de pré-processamento falhar, um item se tornará [não suportado](/manual/config/items/item#unsupported_items).
Isso pode ser evitado pelo tratamento de erro *Personalizado em caso de falha* (disponível para a maioria das transformações), permitindo descartar valores ou definir valores personalizados.
<br><br>
Para items de log, os metadados do log (sem valor) sempre redefinirão o estado de item não suportado, tornando-o suportado novamente.
Isso acontece mesmo que o erro inicial tenha ocorrido após o recebimento de um valor de log do agent.
:::

Todos os valores passados para o pré-processamento são inicialmente tratados como strings.
A conversão para o tipo de valor desejado (conforme definido na configuração do item) é realizada ao final do pipeline de pré-processamento.
No entanto, etapas específicas de pré-processamento podem acionar conversões anteriores, se necessário.
Para informações técnicas detalhadas, consulte [Detalhes do pré-processamento](/manual/config/items/preprocessing/preprocessing_details).

Para garantir que sua configuração de pré-processamento funcione conforme o esperado, você pode [testá-la](/manual/config/items/preprocessing/testing).

Veja também: [Exemplos de pré-processamento](/manual/config/items/preprocessing/examples)

[comment]: # ({/bbea0d45-cb2c0d06})

[comment]: # ({a7d4a45d-033c164f})
#### Configuração

As etapas de pré-processamento são definidas na guia **Pré-processamento** do formulário de [configuração do item](/manual/config/items/item#configuration).

![](../../../../assets/pt/manual/config/items/item_c.png){width="500"}

Clique em *Adicionar* para selecionar uma transformação suportada.

O campo *Tipo de informação* é exibido na parte inferior da guia quando pelo menos uma etapa de pré-processamento é definida.
Se necessário, é possível alterar o tipo de informação sem sair da guia *Pré-processamento*.
Veja [Criando um item](/manual/config/items/item) para a descrição detalhada do parâmetro.

[comment]: # ({/a7d4a45d-033c164f})

[comment]: # ({1848db64-ba0e1f76})
#### Transformações suportadas

Todas as transformações suportadas estão listadas abaixo.
Clique no nome da transformação para ver detalhes completos sobre ela.

|Nome|Descrição|Tipo|
|--|-------|-|
|[Expressão regular](#regexp)|Corresponde o valor à expressão regular e substitui pela saída desejada.|Texto|
|[Substituir](#replace)|Encontra a string de pesquisa e a substitui por outra (ou nada).|^|
|[Remover espaços](#trim)|Remove os caracteres especificados do início e do final do valor.|^|
|[Remover espaços à direita](#rtrim)|Remove os caracteres especificados do final do valor.|^|
|[Remover espaços à esquerda](#ltrim)|Remove os caracteres especificados do início do valor.|^|
|[XML XPath](#xpath)|Extrai valor ou fragmento de dados XML usando a funcionalidade XPath.|Dados estruturados|
|[JSON Path](#jsonpath)|Extrai valor ou fragmento de dados JSON usando a [funcionalidade JSONPath](/manual/config/items/preprocessing/jsonpath_functionality).|^|
|[CSV para JSON](#csvtojson)|Converte dados de arquivo CSV para o formato JSON.|^|
|[XML para JSON](#xmltojson)|Converte dados em formato XML para JSON.|^|
|[Valor SNMP walk](#snmpwalk)|Extrai valor pelo OID/nome MIB especificado e aplica opções de formatação.|SNMP|
|[SNMP walk para JSON](#snmptojson)|Converte valores SNMP para JSON.|^|
|[Valor SNMP get](#snmpget)|Aplica opções de formatação ao valor SNMP get.|^|
|[Multiplicador personalizado](#multiplier)|Multiplica o valor pelo valor inteiro ou de ponto flutuante especificado.|Aritmética|
|[Mudança simples](#simplechange)|Calcula a diferença entre o valor atual e o anterior.|Mudança|
|[Mudança por segundo](#changepersec)|Calcula a velocidade da mudança de valor (diferença entre o valor atual e o anterior) por segundo.|^|
|[Booleano para decimal](#boolean)|Converte o valor do formato booleano para decimal.|Sistemas numéricos|
|[Octal para decimal](#octal)|Converte o valor do formato octal para decimal.|^|
|[Hexadecimal para decimal](#hexadecimal)|Converte o valor do formato hexadecimal para decimal.|^|
|[JavaScript](#javascript)|Insira o código JavaScript.|Scripts personalizados|
|[No intervalo](#inrange)|Define um intervalo no qual o valor deve estar.|Validação|
|[Corresponde à expressão regular](#matchesregexp)|Especifica uma expressão regular à qual o valor deve corresponder.|^|
|[Não corresponde à expressão regular](#doesnotmatchregexp)|Especifica uma expressão regular à qual o valor não deve corresponder.|^|
|[Verificar erro em JSON](#errorinjson)|Verifica uma mensagem de erro em nível de aplicação localizada no JSONPath.|^|
|[Verificar erro em XML](#errorinxml)|Verifica uma mensagem de erro em nível de aplicação localizada no XPath.|^|
|[Verificar erro usando expressão regular](#errorbyregexp)|Verifica uma mensagem de erro em nível de aplicação usando uma expressão regular.|^|
|[Verificar valor não suportado](#checkunsupported)|Verifica se nenhum valor de item pôde ser recuperado.|^|
|[Descartar inalterado](#discardunchanged)|Descarta um valor se ele não foi alterado.|Limitação|
|[Descartar inalterado com heartbeat](#discardwithheartbeat)|Descarta um valor se ele não foi alterado dentro do período de tempo definido.|^|
|[Padrão Prometheus](#prometheus)|Usa a seguinte consulta para extrair os dados necessários das métricas do Prometheus.|Prometheus|
|[Prometheus para JSON](#promtojson)|Converte as métricas Prometheus necessárias para JSON.|^|

Observe que, para as etapas de pré-processamento *Mudança* e *Limitação*, o Zabbix precisa lembrar o último valor para calcular/comparar o novo valor conforme necessário.
Esses valores anteriores são tratados pelo gerenciador de pré-processamento.
Se o Zabbix server ou proxy for reiniciado ou houver qualquer alteração feita nas etapas de pré-processamento, o último valor do item correspondente será redefinido, resultando em:

-   para as etapas *Mudança simples*, *Mudança por segundo* - o próximo valor será ignorado porque não há valor anterior para calcular a mudança;
-   para as etapas *Descartar inalterado*, *Descartar inalterado com heartbeat* - o próximo valor nunca será descartado, mesmo que devesse ter sido devido às regras de descarte.

[comment]: # ({/1848db64-ba0e1f76})

[comment]: # ({619c0f9b-78f38a0c})
##### Expressão regular {#regexp}

Corresponde o valor à expressão regular e substitui pela saída necessária.

Parâmetros:

-   **pattern** - a expressão regular;<br>
-   **output** - o modelo de formatação de saída.
Uma sequência de escape \\N (onde N=1…9) é substituída pelo N-ésimo grupo capturado.
Uma sequência de escape \\0 é substituída pelo texto correspondente.

Comentários:

-   Uma falha ao corresponder o valor de entrada tornará o item não suportado;<br>
-   A expressão regular suporta a extração de no máximo 10 grupos capturados com a sequência \\N;<br>
-   Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não se tornará não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.<br>
-   Consulte a seção [expressões regulares](/manual/regular_expressions#example) para alguns exemplos existentes.

[comment]: # ({/619c0f9b-78f38a0c})

[comment]: # ({a6afae23-c741e38c})
##### Replace {#replace}

Encontre a string de pesquisa e substitua-a por outra (ou nada).

Parâmetros:

-   **string de pesquisa** - a string a ser encontrada e substituída, diferencia maiúsculas de minúsculas (obrigatório);<br>
-   **substituição** - a string para substituir a string de pesquisa.
A string de substituição também pode estar vazia, permitindo efetivamente excluir a string de pesquisa quando encontrada.

Comentários:

-   Todas as ocorrências da string de pesquisa serão substituídas;
-   É possível usar sequências de escape para pesquisar ou substituir quebras de linha, retorno de carro, tabulações e espaços "\\n \\r \\t \\s"; a barra invertida pode ser escapada como "\\\\" e as sequências de escape podem ser escapadas como "\\\\n";
-   O escape de quebras de linha, retorno de carro e tabulações é feito automaticamente durante a descoberta de baixo nível.

[comment]: # ({/a6afae23-c741e38c})

[comment]: # ({7245fbd9-6808176e})
##### Trim {#trim}

Remove os caracteres especificados do início e do final do valor.

[comment]: # ({/7245fbd9-6808176e})

[comment]: # ({412a1239-0e07eeb3})
##### Remover à direita {#rtrim}

Remove os caracteres especificados do final do valor.

[comment]: # ({/412a1239-0e07eeb3})

[comment]: # ({44aeff62-94619b15})
##### Left trim {#ltrim}

Remove os caracteres especificados do início do valor.

[comment]: # ({/44aeff62-94619b15})

[comment]: # ({4e480f13-245a3642})
##### XML XPath {#xpath}

Extrai um valor ou fragmento de dados XML usando a funcionalidade XPath.

Comentários:

-   Para que esta opção funcione, o Zabbix server (ou Zabbix proxy) deve ser compilado com suporte a libxml;<br>
-   Namespaces não são suportados;<br>
-   Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

Exemplos:

```default
number(/document/item/value) #irá extrair '10' de <document><item><value>10</value></item></document>
number(/document/item/@attribute) #irá extrair '10' de <document><item attribute="10"></item></document>
/document/item #irá extrair '<item><value>10</value></item>' de <document><item><value>10</value></item></document>
```

[comment]: # ({/4e480f13-245a3642})

[comment]: # ({98d88188-449125f6})
##### JSON Path {#jsonpath}

Extrai um valor ou fragmento de dados JSON usando a [funcionalidade JSONPath](/manual/config/items/preprocessing/jsonpath_functionality).

Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/98d88188-449125f6})

[comment]: # ({89af4909-a02e724a})
##### CSV para JSON {#csvtojson}

Converte dados de arquivo CSV para o formato JSON.

Para mais informações, consulte: [Pré-processamento CSV para JSON](/manual/config/items/preprocessing/csv_to_json#csv_header_processing).

[comment]: # ({/89af4909-a02e724a})

[comment]: # ({d4ce6ec6-4ef90b58})
##### XML para JSON {#xmltojson}

Converte dados no formato XML para JSON.

Para mais informações, consulte: [Regras de serialização](/manual/config/items/preprocessing/javascript/javascript_objects#serialization_rules).

Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/d4ce6ec6-4ef90b58})

[comment]: # ({d17ad5a8-33a9e7d3})
##### Valor SNMP walk {#snmpwalk}

Extrai o valor pelo OID/nome MIB especificado e aplica opções de formatação:<br>

-   **Inalterado** - retorna hex-string como string hexadecimal sem escape (*note* que dicas de exibição ainda são aplicadas);<br>
-   **UTF-8 de hex-STRING** - converte hex-string para string UTF-8;<br>
-   **MAC de hex-STRING** - valida hex-string como endereço MAC e retorna uma string de endereço MAC adequada (onde `' '` são substituídos por `':'`);<br>
-   **Inteiro de BITS** - converte os primeiros 8 bytes de uma string de bits expressa como uma sequência de caracteres hexadecimais (por exemplo, "1A 2B 3C 4D") em um inteiro sem sinal de 64 bits.
Em strings de bits mais longas que 8 bytes, os bytes subsequentes serão ignorados.

Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha em uma etapa de pré-processamento, o item não se tornará não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/d17ad5a8-33a9e7d3})

[comment]: # ({84d4ee4a-7abd39a8})
##### SNMP walk para JSON {#snmptojson}

Converte valores SNMP para JSON.

Especifique um nome de campo no JSON e o caminho OID SNMP correspondente.
Os valores dos campos serão preenchidos pelos valores no caminho OID SNMP especificado.

Comentários:

-   Opções de formatação de valor semelhantes às da etapa *Valor SNMP walk* estão disponíveis;<br>
-   Você pode usar esta etapa de pré-processamento para [descoberta de OID SNMP](/manual/discovery/low_level_discovery/examples/snmp_oids_walk);<br>
-   Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/84d4ee4a-7abd39a8})

[comment]: # ({e7b0039f-27c4c678})
##### Valor SNMP get {#snmpget}

Aplique opções de formatação ao valor SNMP get:<br>

-   **UTF-8 de Hex-STRING** - converte hex-string para string UTF-8;<br>
-   **MAC de Hex-STRING** - valida hex-string como endereço MAC e retorna uma string de endereço MAC adequada (onde `' '` são substituídos por `':'`);<br>
-   **Inteiro de BITS** - converte os primeiros 8 bytes de uma string de bits expressa como uma sequência de caracteres hexadecimais (por exemplo, "1A 2B 3C 4D") em um inteiro sem sinal de 64 bits.
Em strings de bits mais longas que 8 bytes, os bytes subsequentes serão ignorados.

Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha em uma etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/e7b0039f-27c4c678})

[comment]: # ({c7849362-6b373886})
##### Multiplicador personalizado {#multiplier}

Multiplica o valor pelo valor inteiro ou de ponto flutuante especificado.

Comentários:

-   Use esta opção para converter valores recebidos em KB, MBps, etc., em B, Bps.
Caso contrário, o Zabbix não poderá definir corretamente os [prefixos](/manual/appendix/suffixes) (K, M, G, etc.).<br>
-   Observe que, se o tipo de informação do item for *Numérico (sem sinal)*, os valores recebidos com uma parte fracionária serão truncados (ou seja, '0.9' se tornará '0') antes que o multiplicador personalizado seja aplicado;<br>
-   Se você usar um multiplicador personalizado ou armazenar o valor como *Alteração por segundo* para itens com o tipo de informação definido como *Numérico (sem sinal)* e o valor calculado resultante for realmente um número float, o valor calculado ainda será aceito como correto, truncando a parte decimal e armazenando o valor como um inteiro;<br>
-   Suportado: notação científica, por exemplo, `1e+70`; macros de usuário e macros LLD; strings que incluem macros, por exemplo, `{#MACRO}e+10`, `{$MACRO1}e+{$MACRO2}`.
As macros devem ser resolvidas para um número inteiro ou de ponto flutuante.
-   Se você marcar a caixa de seleção *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha em uma etapa de pré-processamento, o item não se tornará não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/c7849362-6b373886})

[comment]: # ({a862f0f1-2ccfaffa})
##### Mudança simples {#simplechange}

Calcula a diferença entre o valor atual e o valor anterior.

Comentários:

-   Esta etapa pode ser útil para medir um valor que está constantemente crescendo;<br>
-   Avaliado como **value**-**prev\_value**, onde *value* - o valor atual; *prev\_value* - o valor recebido anteriormente;<br>
-   Apenas uma operação de mudança por item ("Mudança simples" ou "Mudança por segundo") é permitida;
-   Se o valor atual for menor que o valor anterior, o Zabbix descarta essa diferença (não armazena nada) e aguarda outro valor;<br>
-   Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha em uma etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/a862f0f1-2ccfaffa})

[comment]: # ({68953a56-5c01053e})
##### Mudança por segundo {#changepersec}

Calcula a velocidade da mudança de valor (diferença entre o valor atual e o anterior) por segundo.

Comentários:

-   Esta etapa é útil para calcular a velocidade por segundo de um valor que está constantemente crescendo;<br>
-   Como esse cálculo pode produzir números de ponto flutuante, recomenda-se definir o 'Tipo de informação' como *Numérico (float)*, mesmo que os valores brutos recebidos sejam inteiros.
Isso é especialmente relevante para números pequenos, onde a parte decimal é importante.
Se os valores de ponto flutuante forem grandes e puderem exceder o comprimento do campo 'float', caso em que todo o valor pode ser perdido, na verdade é sugerido usar *Numérico (sem sinal)* e, assim, cortar apenas a parte decimal.<br>
-   Avaliado como (**valor**-**valor\_anterior**)/(**tempo**-**tempo\_anterior**), onde *valor* - o valor atual; *valor\_anterior* - o valor recebido anteriormente; *tempo* - o timestamp atual; *tempo\_anterior* - o timestamp do valor anterior;<br>
-   Apenas uma operação de mudança por item ("Mudança simples" ou "Mudança por segundo") é permitida;
-   Se o valor atual for menor que o valor anterior, o Zabbix descarta essa diferença (não armazena nada) e aguarda outro valor.
Isso ajuda a funcionar corretamente com, por exemplo, um estouro de contadores SNMP de 32 bits.<br>
-   Se você marcar a caixa *Personalizado em falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/68953a56-5c01053e})

[comment]: # ({dde45666-e6ba88b1})
##### Boolean para decimal {#boolean}

Converte o valor do formato booleano para decimal.

Comentários:

-   A representação textual é traduzida para 0 ou 1.
Assim, 'TRUE' é armazenado como 1 e 'FALSE' é armazenado como 0.
Todos os valores são comparados de forma case-insensitive.
Atualmente, os valores reconhecidos são, para *TRUE* - true, t, yes, y, on, up, running, enabled, available, ok, master; para *FALSE* - false, f, no, n, off, down, unused, disabled, unavailable, err, slave.
Além disso, qualquer valor numérico diferente de zero é considerado como TRUE e zero é considerado como FALSE.<br>
-   Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha em uma etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/dde45666-e6ba88b1})

[comment]: # ({37db8f76-0bc2b9d3})
##### Octal para decimal {#octal}

Converte o valor do formato octal para decimal.

Se você marcar a caixa de seleção *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/37db8f76-0bc2b9d3})

[comment]: # ({bee91655-3884a26a})
##### Hexadecimal para decimal {#hexadecimal}

Converte o valor do formato hexadecimal para decimal.

Se você marcar a caixa de seleção *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/bee91655-3884a26a})

[comment]: # ({2933bc04-163f38eb})
##### JavaScript {#javascript}

Digite o código JavaScript no editor modal que é aberto ao clicar no campo de parâmetro ou no ícone de lápis ao lado dele.

:::noteimportant
Não use atribuições não declaradas no JavaScript de pré-processamento.
Use `var` para declarar variáveis locais.
:::

Comentários:

-   O comprimento do JavaScript disponível depende do [banco de dados usado](/manual/config/items/item#custom-script-limit);<br>
-   Para mais informações, consulte: [Pré-processamento Javascript](/manual/config/items/preprocessing/javascript).

[comment]: # ({/2933bc04-163f38eb})

[comment]: # ({274c1828-217f6ffe})
##### No intervalo {#inrange}

Defina um intervalo em que um valor deve estar, especificando valores mínimos/máximos (inclusive).

Comentários:

-   Valores numéricos são aceitos (incluindo qualquer número de dígitos, parte decimal opcional e parte exponencial opcional, valores negativos);<br>
-   O valor mínimo deve ser menor que o máximo;<br>
-   Pelo menos um valor deve existir;<br>
-   Macros de usuário e macros de descoberta de baixo nível podem ser usadas;<br>
-   Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/274c1828-217f6ffe})

[comment]: # ({865ed7bd-94b608fd})
##### Corresponde à expressão regular {#matchesregexp}

Especifique uma expressão regular que um valor deve corresponder.

Se você marcar a caixa de seleção *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/865ed7bd-94b608fd})

[comment]: # ({0d09fb64-0e13b3da})
##### Não corresponde à expressão regular {#doesnotmatchregexp}

Especifique uma expressão regular que um valor não deve corresponder.

Se você marcar a caixa de seleção *Personalizado em falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/0d09fb64-0e13b3da})

[comment]: # ({e8971647-16cc3eb4})
##### Verificar erro no JSON {#errorinjson}

Verifica por uma mensagem de erro em nível de aplicação localizada no JSONPath.
Interrompe o processamento se for bem-sucedido e a mensagem não estiver vazia; caso contrário, continua o processamento com o valor que estava antes desta etapa de pré-processamento.

Comentários:

-   Esses erros de serviço externo são relatados ao usuário como estão, sem adicionar informações da etapa de pré-processamento;<br>
-   Nenhum erro será relatado em caso de falha ao analisar um JSON inválido;<br>
-   Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/e8971647-16cc3eb4})

[comment]: # ({0ea5cd2b-cd62453f})
##### Verificar erro no XML {#errorinxml}

Verifica por uma mensagem de erro em nível de aplicação localizada no XPath.
Interrompe o processamento se for bem-sucedido e a mensagem não estiver vazia; caso contrário, continua o processamento com o valor que estava antes desta etapa de pré-processamento.

Comentários:

-   Esses erros de serviço externo são relatados ao usuário como estão, sem adicionar informações da etapa de pré-processamento;<br>
-   Nenhum erro será relatado em caso de falha ao analisar um XML inválido;<br>
-   Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/0ea5cd2b-cd62453f})

[comment]: # ({6024a92e-db234ea5})
##### Verificar erro usando uma expressão regular {#errorbyregexp}

Verifique uma mensagem de erro em nível de aplicação usando uma expressão regular.
Pare o processamento se for bem-sucedido e a mensagem não estiver vazia; caso contrário, continue o processamento com o valor que estava antes desta etapa de pré-processamento.

Parâmetros:

-   **pattern** - a expressão regular;<br>
-   **output** - o modelo de formatação de saída.
Uma sequência de escape \\N (onde N=1…9) é substituída pelo N-ésimo grupo correspondente.
Uma sequência de escape \\0 é substituída pelo texto correspondente.

Comentários:

-   Esses erros de serviço externo são relatados ao usuário como estão, sem adicionar informações da etapa de pré-processamento;<br>
-   Se você marcar a caixa *Personalizado em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não ficará como não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.

[comment]: # ({/6024a92e-db234ea5})

[comment]: # ({3d2734e8-341c66ad})
##### Verificar valor não suportado {#checkunsupported}

Verifica se nenhum valor de item pôde ser recuperado.
Especifique como a falha deve ser processada, com base na inspeção da mensagem de erro retornada.

Parâmetros:

-   **scope** - selecione o escopo de processamento de erro:<br>*qualquer erro* - qualquer erro;<br>*erro corresponde* - apenas o erro que corresponde à expressão regular especificada em *pattern*;<br>*erro não corresponde* - apenas o erro que não corresponde à expressão regular especificada em *pattern*<br>
-   **pattern** - a expressão regular para comparar com o erro.
Se *qualquer erro* for selecionado no parâmetro scope, este campo não será exibido.
Se exibido, este campo é obrigatório.<br>

Comentários:

-   Normalmente, a ausência/falha ao recuperar um valor faria com que o item se tornasse não suportado.
Esta etapa de pré-processamento permite modificar esse comportamento.
Se você marcar a caixa *Personalizado em caso de falha* (sempre marcada e desabilitada para esta etapa de pré-processamento), é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.
Em caso de falha na etapa de pré-processamento, o item não se tornará não suportado se a opção de descartar o valor ou definir um valor especificado for selecionada.
-   Esta etapa de pré-processamento apenas verifica se nenhum valor de item pôde ser recuperado.
Ela não verifica, por exemplo, se o tipo do valor recuperado (por exemplo, string) corresponde ao tipo de informação do item (por exemplo, numérico); para detalhes, consulte [Exemplos de pré-processamento](/manual/config/items/preprocessing/examples#checking-for-not-supported-value).
Se houver incompatibilidade de tipo, o item ainda poderá se tornar não suportado após a execução de todas as etapas de pré-processamento.
Para verificar incompatibilidade de tipo, você pode usar, por exemplo, a etapa de pré-processamento *Multiplicador personalizado*; consulte [Exemplos de pré-processamento](/manual/config/items/preprocessing/examples#checking-retrieved-value-type).
-   A captura de grupos de expressão regular é suportada nos campos *Definir valor como* ou *Definir erro como*.
Use \\N (onde N=1…9) para recuperar o N-ésimo grupo correspondente; use \\0 para recuperar o texto correspondente;
-   Essas etapas são sempre executadas como as primeiras etapas de pré-processamento e são colocadas acima de todas as outras após salvar as alterações no item;
-   Várias etapas *Verificar valor não suportado* são suportadas, na ordem especificada.
Uma etapa para *qualquer erro* será automaticamente colocada como a última etapa neste grupo.

[comment]: # ({/3d2734e8-341c66ad})

[comment]: # ({0b405498-d47b91be})
##### Descartar inalterado {#discardunchanged}

Descarta um valor se ele não foi alterado.

Comentários:

-   Se um valor for descartado, ele não será salvo no banco de dados e o Zabbix server não terá conhecimento de que esse valor foi recebido.
Nenhuma expressão de trigger será avaliada, como resultado, nenhum problema para triggers relacionadas será criado/resolvido.
Funções funcionarão apenas com base nos dados que estão realmente salvos no banco de dados.
Como as tendências são construídas com base nos dados do banco de dados, se não houver valor salvo para uma hora, também não haverá dados de tendências para essa hora.<br>
-   Apenas uma opção de limitação pode ser especificada por item.

[comment]: # ({/0b405498-d47b91be})

[comment]: # ({10a1cfc0-8c5e07e4})
##### Descartar inalterado com heartbeat {#discardwithheartbeat}

Descarta um valor se ele não tiver sido alterado dentro do período de tempo definido (em segundos).

Comentários:

-   Valores inteiros positivos são suportados para especificar os segundos (mínimo - 1 segundo);<br>
-   Sufixos de tempo podem ser usados (por exemplo, 30s, 1m, 2h, 1d);<br>
-   Macros de usuário e macros de descoberta de baixo nível podem ser usadas;<br>
-   Se um valor for descartado, ele não será salvo no banco de dados e o Zabbix server não terá conhecimento de que esse valor foi recebido.
Nenhuma expressão de trigger será avaliada, como resultado, nenhum problema para triggers relacionadas será criado/resolvido.
Funções funcionarão apenas com base nos dados que estão realmente salvos no banco de dados.
Como as tendências são construídas com base nos dados do banco de dados, se não houver valor salvo para uma hora, também não haverá dados de tendências para essa hora.<br>
-   Apenas uma opção de limitação pode ser especificada por item.

[comment]: # ({/10a1cfc0-8c5e07e4})

[comment]: # ({95134839-22c3f12f})
##### Padrão Prometheus {#prometheus}

Use a seguinte consulta para extrair os dados necessários das métricas do Prometheus.

Consulte [Verificações do Prometheus](/manual/config/items/itemtypes/prometheus) para mais detalhes.

[comment]: # ({/95134839-22c3f12f})

[comment]: # ({d3d91c01-473a4a28})
##### Prometheus para JSON {#promtojson}

Converta as métricas Prometheus necessárias para JSON.

Consulte [Verificações Prometheus](/manual/config/items/itemtypes/prometheus) para mais detalhes.

[comment]: # ({/d3d91c01-473a4a28})

[comment]: # ({aa14ab5c-480b3bc3})
#### Suporte a macros

[Macros de usuário](/manual/config/macros/user_macros) e macros de usuário com
contexto são suportadas em: 

-   parâmetros de etapas de pré-processamento, incluindo código JavaScript;
-   parâmetros de tratamento de erro personalizado (campos *Definir valor como* e *Definir erro como*).

::: noteclassic
O contexto da macro é ignorado quando uma macro é substituída por seu valor.
O valor da macro é inserido no código como está, não é possível adicionar escape adicional antes de colocar o valor no código JavaScript.
Esteja ciente de que isso pode causar erros de JavaScript em alguns casos.
:::

[comment]: # ({/aa14ab5c-480b3bc3})

[comment]: # ({f9ce438a-3360fec9})
#### Testando

Veja [testando o pré-processamento](/manual/config/items/preprocessing/testing).

[comment]: # ({/f9ce438a-3360fec9})



