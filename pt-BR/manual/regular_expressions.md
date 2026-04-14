[comment]: # ({4151d28b-4151d28b})
# 12. Expressões regulares

[comment]: # ({/4151d28b-4151d28b})

[comment]: # ({17ed5ab5-17ed5ab5})
#### Visão geral

[Expressões regulares compatíveis com Perl](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions)
(PCRE, PCRE2) são suportadas no Zabbix.

Há dois modos de usar expressões regulares no Zabbix:

-   informando manualmente uma expressão regular
-   usando uma expressão regular global criada no Zabbix

[comment]: # ({/17ed5ab5-17ed5ab5})

[comment]: # ({8e3db97d-439895e1})
#### Expressões regulares

Você pode inserir manualmente uma expressão regular nos locais suportados. Observe que a expressão não pode começar com @ porque esse símbolo é usado no Zabbix para referenciar expressões regulares globais.

::: notewarning
É possível ficar sem pilha ao usar expressões regulares. Consulte a [página do manual do pcrestack](http://pcre.org/original/doc/html/pcrestack.html) para obter mais informações.
:::

Observe que, na correspondência multilinha, os âncoras `^` e `$` correspondem ao início/fim de cada linha, respectivamente, em vez do início/fim de toda a string.

Veja também exemplos de [escape correto](/manual/appendix/escaping) em vários contextos.

[comment]: # ({/8e3db97d-439895e1})

[comment]: # ({9acee8ff-e24754dc})
#### Expressões regulares globais

Existe um editor avançado para criar e testar expressões regulares complexas no frontend do Zabbix.

Depois que uma expressão regular for criada dessa forma, ela poderá ser usada em vários locais no frontend, referindo-se ao seu nome, prefixado com @, por exemplo, *\@minhaexpressaoregular*.

Para criar uma expressão regular global:

-   Vá para: *Administração → Geral*
-   Selecione *Expressões regulares* no menu suspenso
-   Clique em *Nova expressão regular*

A aba **Expressões** permite definir o nome da expressão regular e adicionar subexpressões.

![](../../assets/en/manual/regular_expressions/global_regexp.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

|Parâmetro|<|Descrição|
|-|----------|----------------------------------------|
|*Nome*|<|Defina o nome da expressão regular. Qualquer caractere Unicode é permitido.|
|*Expressões*|<|Clique em *Adicionar* no bloco Expressões para adicionar uma nova subexpressão.|
| |*Tipo de expressão*|Selecione o tipo de expressão:<br>**String de caracteres incluída** - corresponde à substring<br>**Qualquer string de caracteres incluída** - corresponde a qualquer substring de uma lista delimitada. A lista delimitada inclui uma vírgula (,), um ponto (.) ou uma barra (/).<br>**String de caracteres não incluída** - corresponde a qualquer string, exceto a substring<br>**Resultado é VERDADEIRO** - corresponde à expressão regular<br>**Resultado é FALSO** - não corresponde à expressão regular|
|^|*Expressão*|Digite a substring/expressão regular.|
|*Delimitador*|<|Uma vírgula (,), um ponto (.) ou uma barra (/) para separar strings de texto em uma expressão regular. Este parâmetro só está ativo quando o tipo de expressão "*Qualquer string de caracteres incluída*" está selecionado.|
|*Diferenciar maiúsculas de minúsculas*|<|Uma caixa de seleção para especificar se uma expressão regular diferencia maiúsculas de minúsculas.|

Uma barra (/) na expressão é tratada literalmente, e não como um delimitador. Dessa forma, é possível salvar expressões contendo uma barra, sem erros.

::: noteimportant
Um nome de expressão regular personalizada no Zabbix pode conter vírgulas, espaços, etc. Nos casos em que isso possa levar a uma má interpretação ao referenciar (por exemplo, uma vírgula no parâmetro de uma chave de item), toda a referência pode ser colocada entre aspas, assim: *"\@Minha expressão regular personalizada para propósito1, propósito2"*.<br>
Os nomes das expressões regulares não devem ser colocados entre aspas em outros locais (por exemplo, nas propriedades da regra LLD).
:::

Na aba **Testar**, a expressão regular e suas subexpressões podem ser testadas fornecendo uma string de teste.

![](../../assets/en/manual/regular_expressions/global_regexp_b.png)

Os resultados mostram o status de cada subexpressão e o status total da expressão personalizada.

O status total da expressão personalizada é definido como *Resultado combinado*. Se várias subexpressões forem definidas, o Zabbix usa o operador lógico AND para calcular o *Resultado combinado*. Isso significa que, se pelo menos um Resultado for Falso, o *Resultado combinado* também terá o status Falso.

[comment]: # ({/9acee8ff-e24754dc})

[comment]: # ({ffa7eed6-2ea2d961})
#### Expressões regulares globais padrão

O Zabbix vem com várias expressões regulares globais em seu conjunto de dados padrão.

|Nome|Expressão|Corresponde|
|--|------|------|
|*Sistemas de arquivos para descoberta*|`^(btrfs|ext2|ext3|ext4|jfs|reiser|xfs|ffs|ufs|jfs|jfs2|vxfs|hfs|refs|apfs|ntfs|fat32|zfs)$`|"btrfs" ou "ext2" ou "ext3" ou "ext4" ou "jfs" ou "reiser" ou "xfs" ou "ffs" ou "ufs" ou "jfs" ou "jfs2" ou "vxfs" ou "hfs" ou "refs" ou "apfs" ou "ntfs" ou "fat32" ou "zfs"|
|*Interfaces de rede para descoberta*|`^Software Loopback Interface`|Strings começando com "Software Loopback Interface".|
| |`^lo$`|"lo"|
| |`^(In)?[Ll]oop[Bb]ack[0-9._]*$`|Strings que opcionalmente começam com "In", depois têm "L" ou "l", depois "oop", depois "B" ou "b", depois "ack", que podem ser seguidas opcionalmente por qualquer número de dígitos, pontos ou sublinhados.|
| |`^NULL[0-9.]*$`|Strings começando com "NULL" opcionalmente seguidas por qualquer número de dígitos ou pontos.|
| |`^[Ll]o[0-9.]*$`|Strings começando com "Lo" ou "lo" e opcionalmente seguidas por qualquer número de dígitos ou pontos.|
| |`^[Ss]ystem$`|"System" ou "system"|
| |`^Nu[0-9.]*$`|Strings começando com "Nu" opcionalmente seguidas por qualquer número de dígitos ou pontos.|
|*Dispositivos de armazenamento para descoberta SNMP*|`^(Physical memory|Virtual memory|Memory buffers|Cached memory|Swap space)$`|"Physical memory" ou "Virtual memory" ou "Memory buffers" ou "Cached memory" ou "Swap space"|
|*Nomes de serviços do Windows para descoberta*|`^(MMCSS|gupdate|SysmonLog|clr_optimization_v2.0.50727_32|clr_optimization_v4.0.30319_32)$`|"MMCSS" ou "gupdate" ou "SysmonLog" ou strings como "clr\_optimization\_v2.0.50727\_32" e "clr\_optimization\_v4.0.30319\_32" onde, em vez de pontos, você pode colocar qualquer caractere, exceto nova linha.|
|*Estados de inicialização de serviços do Windows para descoberta*|`^(automatic|automatic delayed)$`|"automatic" ou "automatic delayed"|

[comment]: # ({/ffa7eed6-2ea2d961})

[comment]: # ({4c860844-4c860844})
#### Exemplos

[comment]: # ({/4c860844-4c860844})

[comment]: # ({eb858ac0-eb858ac0})
##### Exemplo 1

Uso da seguinte expressão em descoberta de baixo-nível para descobrir
bancos de dados, exceto um banco de dados com um nome específico:

    ^TESTDATABASE$

![regexp\_expr\_2.png](../../assets/en/manual/regular_expressions/regexp_expr_2.png)

*Tipo de expressão* escolhido: "Resultado é FALSO". Não corresponde ao nome,
contendo string "*TESTDATABASE*".

[comment]: # ({/eb858ac0-eb858ac0})

[comment]: # ({be96a07d-be96a07d})
##### Exemplo com um modificador regex em linha

Uso da seguinte expressão regular incluindo um modificador em linha
(?i) para corresponder os caracteres "erro":

    (?i)erro

![regexp\_expr\_3a.png](../../assets/en/manual/regular_expressions/regexp_expr_3a.png)

*Tipo de expressão* escolhido: "Resultado é VERDADEIRO". Os caracteres "erro" são
correspondidos.

[comment]: # ({/be96a07d-be96a07d})

[comment]: # ({489130e5-489130e5})
##### Outro exemplo com um modificador regex em linha

Uso da seguinte expressão regular incluindo múltiplos modificadores em linha 
para corresponder aos caracteres após uma linha específica:

    (?<=testar (?i)tudo(?-i) apos esta linha\n)(?sx).*# nós adicionamos o modificador s para permitir . corresponder a caracteres de nova linha

![regexp\_expr\_4\_new.png](../../assets/en/manual/regular_expressions/regexp_expr_4_new.png)

*Tipo de expressão* escolhido: "Resultado é VERDADEIRO". Os caracteres após uma linha específica
são correspondidos.

::: noteimportant
 O modificador **g** não pode ser especificado em linha. A lista de
modificadores disponíveis pode ser encontrada na [página de manual pcresyntax](https://www.pcre.org/original/doc/html/pcresyntax.html#SEC16). 
Para mais informações sobre a sintaxe PCRE, por favor consulte a 
[documentação HTML PCRE](https://www.pcre.org/original/doc/html/pcrepattern.html).
:::

[comment]: # ({/489130e5-489130e5})

[comment]: # ({e5cfafa3-56f9b2c2})
#### Suporte a expressões regulares por local

|Localização|<|Expressão regular|Expressão regular global|Correspondência multilinha|Comentários|
|-|----------|---------|---------|---------|--------------------|
|**[Itens do agent](/manual/config/items/itemtypes/zabbix_agent)**|<|<|<|<|<|
|<|eventlog\[\]|Sim|Sim|Sim|Parâmetros `regexp`, `severity`, `source`, `eventid`|
|<|eventlog.count\[\]|^|^|^|Parâmetros `regexp`, `severity`, `source`, `eventid`|
|^|log\[\]|^|^|^|Parâmetro `regexp`|
|^|log.count\[\]|^|^|^|^|
|^|logrt\[\]|^|Sim/Não|^|O parâmetro `regexp` suporta ambos, o parâmetro `file_regexp` suporta apenas expressões não globais|
|^|logrt.count\[\]|^|^|^|^
|^|proc.cpu.util\[\]|^|Não|Não|Parâmetro `cmdline`|
|^|proc.get\[\]|^|^|^|^|
|^|proc.mem\[\]|^|^|^|^|
|^|proc.num\[\]|^|^|^|^|
|^|sensor\[\]|^|^|^|Parâmetros `device` e `sensor` no Linux 2.4|
|^|system.hw.macaddr\[\]|^|^|^|Parâmetro `interface`|
|^|system.sw.packages\[\]|^|^|^|Parâmetro `regexp`|
|^|system.sw.packages.get\[\]|^|^|^|Parâmetro `regexp`|
|^|vfs.dir.count\[\]|^|^|^|Parâmetros `regex_incl`, `regex_excl`, `regex_excl_dir`|
|^|vfs.dir.get\[\]|^|^|^|Parâmetros `regex_incl`, `regex_excl`, `regex_excl_dir`|
|^|vfs.dir.size\[\]|^|^|^|Parâmetros `regex_incl`, `regex_excl`, `regex_excl_dir`|
|^|vfs.file.regexp\[\]|^|^|Sim|Parâmetro `regexp`|
|^|vfs.file.regmatch\[\]|^|^|^|^|
|^|web.page.regexp\[\]|^|^|^|^|
|**[Traps SNMP](/manual/config/items/itemtypes/snmptrap)**|<|<|<|<|<|
|<|snmptrap\[\]|Sim|Sim|Não|Parâmetro `regexp`|
|**[Pré-processamento de valor de item](/manual/config/items/item#item_value_preprocessing)**|<|Sim|Não|Não|Parâmetro `pattern`|
|**[Funções para triggers/itens calculados](/manual/appendix/functions)**|<|<|<|<|<|
|<|count()|Sim|Sim|Sim|Parâmetro `pattern` se o parâmetro `operator` for *regexp* ou *iregexp*|
|<|countunique()|Sim|Sim|^|^|
|<|find()|Sim|Sim|^|^|
|^|logeventid()|Sim|Sim|Não|Parâmetro `pattern`|
|^|logsource()|^|^|^|^|
|**[Descoberta de baixo nível](/manual/discovery/low_level_discovery#discovery_rule_filter)**|<|<|<|<|<|
|<|Filtros|Sim|Sim|Não|Campo *Expressão regular*|
|^|Substituições|Sim|Não|^|Nas opções *corresponde*, *não corresponde* para condições de *Operação*|
|**[Condições de ação](/manual/config/notifications/action/conditions)**|<|Sim|Não|Não|Nas opções *corresponde*, *não corresponde* para condições de autoregistro *Nome do host* e *Metadados do host*|
|**[Scripts](/manual/web_interface/frontend_sections/alerts/scripts)**|<|Sim|Sim|Não|Campo *Regra de validação de entrada*|
|**[Monitoramento web](/manual/web_monitoring#configuring_a_web_scenario)**|<|Sim|Não|Sim|*Variáveis* com prefixo **regex:**<br>campo *String obrigatória*|
|**[Contexto de macro de usuário](/manual/config/macros/user_macros#user_macro_context)**|<|Sim|Não|Não|No contexto da macro com prefixo **regex:**|
|**[Funções de macro](/manual/config/macros/macro_functions)**|<|<|<|<|<|
|<|regsub()|Sim|Não|Não|Parâmetro `pattern`|
|^|iregsub()|^|^|^|^|
|**[Mapeamento de ícones](/manual/web_interface/frontend_sections/administration/general#icon_mapping)**|<|Sim|Sim|Não|Campo *Expressão*|
|**[Mapeamento de valores](/manual/config/items/mapping#configuration)**|<|Sim|Não|Não|Campo *Valor* se o tipo de mapeamento for `regexp`|

[comment]: # ({/e5cfafa3-56f9b2c2})
