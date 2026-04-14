[comment]: # ({03ce9d2a-03ce9d2a})
# 11 Macros

[comment]: # ({/03ce9d2a-03ce9d2a})

[comment]: # ({7b1b8541-4c81df7a})
#### Visão geral

O Zabbix suporta vários macros internos que podem ser usados em várias situações. Esses macros são variáveis, identificadas por uma sintaxe específica:

    {MACRO} 

Os macros são resolvidos para um valor específico dependendo do contexto.

O uso eficaz de macros permite economizar tempo e tornar a configuração do Zabbix mais transparente.

Em um dos usos típicos, um macro pode ser usado em um template. Assim, um trigger em um template pode ser nomeado como "Processor load is too high on {HOST.NAME}". Quando o template é aplicado ao host, como o Zabbix server, o nome será resolvido para "Processor load is too high on Zabbix server" quando o trigger for exibido na seção Monitoramento.

Macros podem ser usados nos parâmetros da chave do item. Um macro pode ser usado apenas para uma parte do parâmetro, por exemplo, `item.key[server_{HOST.HOST}_local]`. Não é necessário colocar o parâmetro entre aspas duplas, pois o Zabbix cuidará de quaisquer símbolos especiais ambíguos, se presentes no macro resolvido.

Existem outros tipos de macros no Zabbix.

O Zabbix suporta os seguintes macros:

-   `{MACRO}` - macro interno (veja a [lista completa](/manual/appendix/macros/supported_by_location))
-   `{<macro>.<func>(<params>)}` - [funções de macro](/manual/config/macros/macro_functions)
-   `{$MACRO}` - [macro definido pelo usuário](/manual/config/macros/user_macros), opcionalmente [com contexto](/manual/config/macros/user_macros_context)
-   `{#MACRO}` - macro para [descoberta de baixo nível](/manual/config/macros/lld_macros)
-   `{?EXPRESSION}` - [macro de expressão](/manual/config/macros/expression_macros)

[comment]: # ({/7b1b8541-4c81df7a})
