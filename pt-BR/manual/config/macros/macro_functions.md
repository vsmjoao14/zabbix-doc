[comment]: # attributes: notoc

[comment]: # ({b219ec06-0458cee0})
# 1 Funções de macro

#### Visão geral

As funções de macro oferecem a capacidade de personalizar os valores das [macros](/manual/config/macros) (por exemplo, encurtar ou extrair substrings específicas), tornando-os mais fáceis de trabalhar.

A sintaxe de uma função de macro é:

```default
{macro.func(params)}
```

onde

-   **macro** - a macro a ser personalizada;
-   **func** - a função a ser aplicada (veja [funções suportadas](#supported-functions));
-   **params** - uma lista de parâmetros da função separados por vírgula, que devem ser **entre aspas duplas** se:
    -   começar com um espaço ou aspas duplas;
    -   conter parênteses de fechamento ou uma vírgula.

Por exemplo:

```default
{{TIME}.fmttime(format,time_shift)}
{{ITEM.VALUE}.regsub(pattern, output)}
{{$USERMACRO}.regsub(pattern, output)}
{{#LLDMACRO}.regsub(pattern, output)}
```

As funções de macro são suportadas para:

-   [Macros internas](/manual/appendix/macros/supported_by_location)
-   [Macros de usuário](/manual/appendix/macros/supported_by_location#other-macro-types)
-   [Macros de descoberta de baixo nível](/manual/appendix/macros/supported_by_location#other-macro-types)
-   [Macros de expressão](/manual/appendix/macros/supported_by_location#other-macro-types)

As funções de macro podem ser usadas em todos os locais que suportam as macros listadas.
Isso se aplica, a menos que seja declarado explicitamente que apenas uma macro é esperada (por exemplo, ao configurar [macros de host](/manual/config/hosts/host#configuration) ou [filtros](/manual/discovery/low_level_discovery#filter) de regras de descoberta de baixo nível).

Veja também: [problemas conhecidos](/manual/installation/known_issues#macro-functions).

É suportada apenas uma função por macro; múltiplas funções de macro em cadeia não são suportadas.

:::noteclassic
Consulte [exemplos de escape](/manual/appendix/escaping) para casos em que funções de macro são usadas dentro de outros contextos (função, chave de item, outra macro, etc).
:::

[comment]: # ({/b219ec06-0458cee0})

[comment]: # ({49d5aaf8-f23fb953})
#### Funções suportadas

As funções são listadas sem informações adicionais.
Clique na função para ver os detalhes completos.

|Função|Descrição|
|--|--------|
|[btoa](#btoa)|Codificação do valor da macro no formato Base64.|
|[fmtnum](#fmtnum)|Formatação de número para controlar o número de dígitos impressos após o ponto decimal.|
|[fmttime](#fmttime)|Formatação de tempo.|
|[htmldecode](#htmldecode)|Decodificação do valor da macro da codificação HTML.|
|[htmlencode](#htmlencode)|Codificação do valor da macro na codificação HTML.|
|[iregsub](#iregsub)|Extração de substring por correspondência de expressão regular (case-insensitive).|
|[lowercase](#lowercase)|Transformação dos caracteres do valor da macro em minúsculas.|
|[regrepl](#regrepl)|Substituição de caractere/substring no valor da macro.|
|[regsub](#regsub)|Extração de substring por correspondência de expressão regular (case-sensitive).|
|[tr](#tr)|Transliteração dos caracteres do valor da macro.|
|[uppercase](#uppercase)|Transformação dos caracteres do valor da macro em maiúsculas.|
|[urldecode](#urldecode)|Decodificação do valor da macro da codificação de URL.|
|[urlencode](#urlencode)|Codificação do valor da macro na codificação de URL.|

[comment]: # ({/49d5aaf8-f23fb953})

[comment]: # ({91058888-c1632a9e})
#### Detalhes da função

Os parâmetros opcionais da função são indicados por < >.

[comment]: # ({/91058888-c1632a9e})

[comment]: # ({d82603b4-26fb165d})
##### btoa {#btoa}

Codificando um valor de macro em codificação Base64.
A codificação Base64 é um método para representar dados binários como texto, útil para armazenar e transmitir com segurança conteúdo binário por meio de protocolos baseados em texto.

Exemplo:

```default
{{ITEM.VALUE}.btoa()} - codificará em Base64 um valor como "zabbix" em "emFiYml4"
```

Esta função é suportada desde o Zabbix 7.0.4.

[comment]: # ({/d82603b4-26fb165d})

[comment]: # ({31245134-4df3fd19})
##### fmtnum(digits) {#fmtnum}

Formatação de número para controlar o número de dígitos impressos após o ponto decimal.

Parâmetros:

-   **digits** - o número de dígitos após o ponto decimal.
Intervalo válido: 0-20.
Zeros à direita não serão produzidos.

Exemplos:

```default
{{ITEM.VALUE}.fmtnum(2)} - retornará "24.35" a partir de um valor recebido de "24.3483523"
{{ITEM.VALUE}.fmtnum(0)} - retornará "24" a partir de um valor recebido de "24.3483523"
```

[comment]: # ({/31245134-4df3fd19})

[comment]: # ({d11db4c4-3caa4dc7})
##### fmttime(format,<time\_shift>) {#fmttime}

Formatação de hora.<br>
Observe que esta função pode ser usada com macros que resultam em um valor em um dos seguintes formatos de hora:

-   `hh:mm:ss`
-   `yyyy-mm-ddThh:mm:ss[tz]` (padrão ISO8601)
-   timestamp UNIX

Parâmetros:

-   **format** - string de formato obrigatória, compatível com a formatação da função `strftime`;<br>
-   **time\_shift** (opcional) - o deslocamento de tempo aplicado ao horário antes da formatação; deve começar com `-<N><time_unit>` ou `+<N><time_unit>`, onde:<br>
    -   `N` - o número de unidades de tempo a adicionar ou subtrair;
    -   `time_unit` - h (hora), d (dia), w (semana), M (mês) ou y (ano).

Comentários:

-   O parâmetro `time_shift` suporta operações de tempo em múltiplos passos e pode incluir `/<time_unit>` para deslocar para o início da unidade de tempo
    (`/d` - meia-noite, `/w` - 1º dia da semana (segunda-feira), `/M` - 1º dia do mês, etc.).
    Exemplos: `-1w` - exatamente 7 dias atrás; `-1w/w` - segunda-feira da semana anterior; `-1w/w+1d` - terça-feira da semana anterior.
-   As operações de tempo são calculadas da esquerda para a direita sem prioridades.
Por exemplo, `-1M/d+1h/w` será interpretado como `((-1M/d)+1h)/w`.

Exemplos:

```default
{{TIME}.fmttime(%B)} - retornará "October" de um valor recebido de "1633098961"
{{TIME}.fmttime(%d %B,-1M/M)} - retornará "1 September" de um valor recebido de "1633098961"
```

[comment]: # ({/d11db4c4-3caa4dc7})

[comment]: # ({26e2caaa-6f65f316})
##### htmldecode {#htmldecode}

Decodificando um valor de macro de codificação HTML.
Esta função é suportada desde o Zabbix 7.0.4.

Os seguintes caracteres são suportados:

|Valor|Valor decodificado|
|----|------|
|`&amp;`|`&`|
|`&lt;`|`<`|
|`&gt;`|`>`|
|`&quot;`|`"`|
|`&#039;`|`'`|
|`&#39;`|`'`|

Exemplo:

```default
{{ITEM.VALUE}.htmldecode()} - irá decodificar um valor como "&lt;" em "<"
```

[comment]: # ({/26e2caaa-6f65f316})

[comment]: # ({f282eb66-c4adc457})
##### htmlencode {#htmlencode}

Codifica o valor de uma macro em codificação HTML.
Esta função é suportada a partir do Zabbix 7.0.4.

Os seguintes caracteres são suportados:

|Valor|Valor codificado|
|----|------|
|`&`|`&amp;`|
|`<`|`&lt;`|
|`>`|`&gt;`|
|`"`|`&quot;`|
|`'`|`&#39;`|

Exemplo:

```default
{{ITEM.VALUE}.htmlencode()} - irá codificar em HTML um caractere como "<" em "&lt;"
```

[comment]: # ({/f282eb66-c4adc457})

[comment]: # ({edaa6df7-e78b5abd})
##### iregsub(pattern,output) {#iregsub}

Extração de substring por correspondência de expressão regular (case-insensitive).

Parâmetros:

-   **pattern** - a expressão regular a ser correspondida;
-   **output** - as opções de saída.
Os placeholders **\\1 - \\9** são suportados para capturar grupos.
**\\0** retorna o texto correspondente.

Comentários:

-   Se não houver correspondência para a expressão regular, a função retorna uma string vazia.
-   Se o padrão da função for uma expressão regular incorreta, a macro será avaliada como 'UNKNOWN' (exceto para macros de descoberta de baixo nível, caso em que a função será ignorada e a macro permanecerá não resolvida).
-   Referências a grupos de captura inexistentes na string de substituição são substituídas por uma string vazia.

Exemplo:

```default
{{ITEM.VALUE}.iregsub("fail|error|fault|problem","ERROR")} - será resolvido para "ERROR" se as substrings "fail", "error", "fault" ou "problem" forem recebidas (case-insensitive); retornará uma string vazia se não houver correspondência
```

[comment]: # ({/edaa6df7-e78b5abd})

[comment]: # ({67e9a7db-9922adb7})
##### lowercase {#lowercase}

Transformação de todos os caracteres do valor da macro em minúsculas.
Funciona com conjuntos de caracteres de byte único (como ASCII) e não suporta UTF-8.
Esta função é suportada desde o Zabbix 7.0.4.

Exemplo:

```default
{{ITEM.VALUE}.lowercase()} - irá transformar um valor como "Zabbix SERVER" em "zabbix server" (minúsculo)
```

[comment]: # ({/67e9a7db-9922adb7})

[comment]: # ({40208dc1-031347c2})
##### regrepl(pattern,replacement,<pattern2>,<replacement2>,...) {#regrepl}

Substituição de caractere/substring no valor da macro.<br>
Observe que esta função só é suportada com a biblioteca **libpcre2**.
Se o Zabbix server/proxy foi compilado com `libpcre`, esta função retornará UNKNOWN.
Esta função é suportada a partir do Zabbix 7.0.4.

Parâmetros:

-   **pattern** - a expressão regular a ser correspondida;
-   **replacement** - a string de substituição.
Os placeholders **\\1 - \\9** são suportados em strings de substituição para capturar grupos.

Comentários:

-   Os padrões e substituições são processados sequencialmente, com cada par subsequente sendo aplicado de acordo com o resultado da substituição anterior;
-   Referências a grupos de captura inexistentes na string de substituição são substituídas por uma string vazia.

Exemplos:

```default
{{ITEM.VALUE}.regrepl("oldParam", "newParam")} - irá substituir "oldParam" por "newParam"
{{ITEM.VALUE}.regrepl("([^a-z])","\\\1")} - todos os caracteres que não são letras serão escapados com uma barra invertida
{$THRESHOLD:"{{#FSNAME}.regrepl(\"\\$\",\"\")}"} - irá remover uma barra invertida no final (por exemplo, para substituir "C:\" por "C:")
{{ITEM.VALUE}.regrepl("_v1\.0", "_v2.0", "\(final\)", "")} - irá substituir várias partes no valor do item
```

[comment]: # ({/40208dc1-031347c2})

[comment]: # ({825c2e80-a8dcf3b5})
##### regsub(pattern,output) {#regsub}

Extração de substring por correspondência de expressão regular (diferencia maiúsculas de minúsculas).

Parâmetros:

-   **pattern** - a expressão regular a ser correspondida;
-   **output** - as opções de saída.
Os placeholders **\\1 - \\9** são suportados para capturar grupos.
**\\0** retorna o texto correspondente.

Comentários:

-   Se não houver correspondência para a expressão regular, a função retorna uma string vazia.
-   Se o padrão da função for uma expressão regular incorreta, a macro será avaliada como 'UNKNOWN' (exceto para macros de descoberta de baixo nível, caso em que a função será ignorada e a macro permanecerá não resolvida).
-   Referências a grupos de captura inexistentes na string de substituição são substituídas por uma string vazia.

Exemplos:

```default
{{ITEM.VALUE}.regsub("^([0-9]+)", Problem ID: \1)} - será resolvido como "Problem ID: 123" se um valor como "123 Log line" for recebido
{{ITEM.VALUE}.regsub("fail|error|fault|problem","ERROR")} - será resolvido como "ERROR" se substrings "fail", "error", "fault" ou "problem" forem recebidas (diferencia maiúsculas de minúsculas); retornará uma string vazia se não houver correspondência
```

Veja [mais exemplos](#additional-examples).

[comment]: # ({/825c2e80-a8dcf3b5})

[comment]: # ({f0be3d81-e91a391f})
##### tr(caracteres,substituição) {#tr}

Transliteração de caracteres do valor da macro.
Esta função é suportada desde o Zabbix 7.0.4.

-   **caracteres** - o conjunto de caracteres a serem substituídos;
-   **substituição** - o conjunto de caracteres de substituição correspondentes posicionalmente.
  
Exemplos:

```default
{{ITEM.VALUE}.tr(abc, xyz)} - substituirá todas as ocorrências de "a" por "x", "b" por "y", "c" por "z"
{{ITEM.VALUE}.tr(abc, xyzq)} - substituirá todas as ocorrências de "a" por "x", "b" por "y", "c" por "z" ("q" é ignorado)
{{ITEM.VALUE}.tr(abcde, xyz)} - substituirá todas as ocorrências de "a" por "x", "b" por "y", "c" por "z", "d" por "z", "e" por "z" (ou seja, xyzzz)
{{ITEM.VALUE}.tr("\\\'", "\/\"")} - substituirá todas as ocorrências de barra invertida por barra, aspas simples por aspas duplas
{{ITEM.VALUE}.tr(A-Z,a-z)} - converterá todas as letras para minúsculas
{{ITEM.VALUE}.tr(0-9a-z,*)} - substituirá todos os números e letras minúsculas por "*"
{{ITEM.VALUE}.tr(0-9,ab)} - substituirá todas as ocorrências de 0 por "a" e substituirá todas as ocorrências de 1, 2, 3, 4, 5, 6, 7, 8 e 9 por "b"
{{ITEM.VALUE}.tr(0-9abcA-L,*)} - substituirá todos os números, caracteres "abc" e o intervalo A-L por "*"
{{ITEM.VALUE}.tr("\n","*")} - substituirá as ocorrências de fim de linha por *
{{ITEM.VALUE}.tr("e", "\n")} - substituirá todos os "e" por fim de linha
```

Para incluir caracteres literais:

```default
barra invertida - deve ser escapada como \\
aspas simples - deve ser escapada como \'
aspas duplas - deve ser escapada como \"
```

Sequências de escape suportadas com barra invertida:

```default
\\\\ => \\ - barra invertida dupla para barra invertida simples
\\a  => \a - alerta
\\b  => \b - backspace
\\f  => \f - form feed
\\n  => \n - nova linha
\\r  => \r - retorno
\\t  => \t - tabulação horizontal
\\v  => \v - tabulação vertical
```

[comment]: # ({/f0be3d81-e91a391f})

[comment]: # ({ec9dd6cc-d8a53517})
##### uppercase {#uppercase}

Transformação de todos os caracteres do valor da macro em maiúsculas.
Funciona com conjuntos de caracteres de byte único (como ASCII) e não suporta UTF-8.
Esta função é suportada desde o Zabbix 7.0.4.

Exemplo:

```default
{{ITEM.VALUE}.uppercase()} - transformará um valor como "Zabbix Server" em "ZABBIX SERVER" (maiúsculas)
```

[comment]: # ({/ec9dd6cc-d8a53517})

[comment]: # ({98faa99f-4fb82e83})
##### urldecode {#urldecode}

Decodificando um valor de macro de uma codificação de URL.
Esta função é suportada desde o Zabbix 7.0.4.

Exemplo:

```default
{{ITEM.VALUE}.urldecode()} - irá decodificar um valor como "%2F" em "/"
```

[comment]: # ({/98faa99f-4fb82e83})

[comment]: # ({8b7a9c23-8dec62fd})
##### urlencode {#urlencode}

Codifica um valor de macro em codificação de URL.
Esta função é suportada desde o Zabbix 7.0.4.

Exemplo:

```default
{{ITEM.VALUE}.urlencode()} - irá codificar um caractere como "/" em "%2F"
```

[comment]: # ({/8b7a9c23-8dec62fd})

[comment]: # ({a95b22c2-b6fdaa9a})
#### Exemplos adicionais

A tabela abaixo mostra mais exemplos de uso de funções de macro.

:::noteinfo
`{#IFALIAS}` é uma [macro LLD](/manual/config/macros/lld_macros) e só é definida em contextos de descoberta de baixo nível (regras de descoberta, protótipos e os items/triggers criados a partir deles).
Usá-la fora do LLD deixará o token não expandido.
:::

|Função de macro|Valor recebido|Saída|
|-------------|----|-------------|
|`{{ITEM.VALUE}.regsub(^[0-9]+, Problem)}`|`123Log line`|`Problem`|
|`{{ITEM.VALUE}.regsub("^([0-9]+)", "Problem")}`|`123 Log line`|`Problem`|
|`{{ITEM.VALUE}.regsub(".*", "Problem ID: \1")}`|`Log line`|`Problem ID: `|
|`{{ITEM.VALUE}.regsub("^(\w+).*?([0-9]+)", " Problem ID: \1_\2 ")}`|`MySQL crashed errno 123`|` Problem ID: MySQL_123 `|
|`{{ITEM.VALUE}.regsub("([1-9]+", "Problem ID: \1")}`|`123 Log line`|`*UNKNOWN*` (expressão regular inválida)|
|`{{#IFALIAS}.regsub("(.*)_([0-9]+)", \1)}`|`customername_1`|`customername`|
|`{{#IFALIAS}.regsub("(.*)_([0-9]+)", \2)}`|`customername_1`|`1`|
|`{{#IFALIAS}.regsub("(.*)_([0-9]+", \1)}`|`customername_1`|`{{#IFALIAS}.regsub("(.*)_([0-9]+", \1)}` (expressão regular inválida)|
|`{$MACRO:"{{#IFALIAS}.regsub(\"(.*)_([0-9]+)\", \1)}"}`|`customername_1`|`{$MACRO:"customername"}`|
|`{$MACRO:"{{#IFALIAS}.regsub(\"(.*)_([0-9]+)\", \2)}"}`|`customername_1`|`{$MACRO:"1"}`|
|`{$MACRO:"{{#IFALIAS}.regsub(\"(.*)_([0-9]+\", \1)}"}`|`customername_1`|`{$MACRO:"{{#IFALIAS}.regsub(\"(.*)_([0-9]+\", \1)}"}` (expressão regular inválida)|
|`"{$MACRO:"\{{#IFALIAS}.regsub("(.*)_([0-9]+)", \1)}\"}"`|`customername_1`|`"{$MACRO:"\customername\"}"`|
|`"{$MACRO:"\{{#IFALIAS}.regsub("(.*)_([0-9]+)", \2)}\"}"`|`customername_1`|`"{$MACRO:"\1\"}"`|
|`"{$MACRO:\"{{#IFALIAS}.regsub(\\"(.*)_([0-9]+\\", \1)}\"}"`|`customername_1`|`"{$MACRO:\"{{#IFALIAS}.regsub(\\"(.*)_([0-9]+\\", \1)}\"}"` (expressão regular inválida)|

##### Visualizando valores completos de items

Valores longos das macros {ITEM.VALUE} e {ITEM.LASTVALUE} resolvidas para items de texto/log são truncados para 20 caracteres em alguns locais do frontend.
Para ver os valores completos dessas macros, você pode usar funções de macro, por exemplo:

```default
{{ITEM.VALUE}.regsub("(.*)", \1)}
{{ITEM.LASTVALUE}.regsub("(.*)", \1)}
```

Veja também: detalhes das macros {ITEM.VALUE} e {ITEM.LASTVALUE} [macro details](/manual/appendix/macros/supported_by_location).

[comment]: # ({/a95b22c2-b6fdaa9a})


