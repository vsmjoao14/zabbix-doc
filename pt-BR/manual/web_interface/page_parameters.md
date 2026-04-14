[comment]: # ({3043f46c-3043f46c})
# 6 Parâmetros da página

[comment]: # ({/3043f46c-3043f46c})

[comment]: # ({d2c901eb-79688fd8})
#### Visão geral

A maioria das páginas da interface web do Zabbix suporta vários parâmetros HTTP GET que controlam o que será exibido.
Eles podem ser passados especificando pares de parâmetro=valor após a URL, separados da URL por um ponto de interrogação (?) e entre si por e comercial (&).

[comment]: # ({/d2c901eb-79688fd8})

[comment]: # ({016de495-46634552})
#### Monitoramento > Problemas

Os seguintes parâmetros são suportados:

-   `show` - opção de filtro *Mostrar*: 1 - problemas recentes, 2 - todos, 3 - em estado de problema
-   `name` - opção de filtro *Problema*: string livre
-   `severities` - opção de filtro *Gravidade*: array de gravidades selecionadas no formato 'severities\[\*\]=\*' (substitua \* pelo nível de gravidade): 0 - não classificado, 1 - informação, 2 - aviso, 3 - média, 4 - alta, 5 - desastre
-   `inventory` - opção de filtro *Inventário do host*: array de campos de inventário: \[campo\], \[valor\]
-   `evaltype` - opção de filtro *Tags*, estratégia de filtragem de tags: 0 - E/Ou, 2 - Ou
-   `tags` - opção de filtro *Tags*: array de tags definidas: \[tag\], \[operador\], \[valor\]
-   `show_tags` - opção de filtro *Mostrar tags*: 0 - nenhuma, 1 - uma, 2 - duas, 3 - três
-   `tag_name_format` - opção de filtro *Nome da tag*: 0 - nome completo, 1 - abreviado, 2 - nenhum
-   `tag_priority` - opção de filtro *Prioridade de exibição da tag*: string separada por vírgulas da prioridade de exibição da tag
-   `show_suppressed` - opção de filtro *Mostrar problemas suprimidos*: deve ser 'show\_suppressed=1' para mostrar
-   `acknowledgement_status` - opção de filtro *Status de reconhecimento*: 0 - todos, 1 - Não reconhecidos, 2  - Reconhecidos
-   `acknowledged_by_me` - opção de propriedades de filtro - *Por mim*: 0 - Desativado, 1 - Ativado; isso é suportado apenas quando 'acknowledgement_status=2'
-   `compact_view` - opção de filtro *Visualização compacta*: deve ser 'compact\_view=1' para mostrar
-   `highlight_row` - opção de filtro *Destacar linha inteira* (usar a cor do problema como cor de fundo para cada linha de problema): deve ser '1' para destacar; para versões do Zabbix anteriores à 7.0.19, esta opção é suportada apenas quando `compact_view=1`.
-   `filter_name` - opção de propriedades de filtro *Nome*: string livre
-   `filter_show_counter` - opção de propriedades de filtro *Mostrar número de registros*: 1 - mostrar, 0 - não mostrar
-   `filter_custom_time` - opção de propriedades de filtro *Definir período de tempo personalizado*: 1 - definir, 0 - não definir
-   `sort` - coluna de ordenação: clock, host, severity, name
-   `sortorder` - ordem de classificação dos resultados: DESC - decrescente, ASC - crescente
-   `age_state` - opção de filtro *Idade menor que*: deve ser 'age\_state=1' para habilitar 'age'.
Usado apenas quando 'show' é igual a 3.
-   `age` - opção de filtro *Idade menor que*: dias
-   `groupids` - opção de filtro *Grupos de hosts*: array de IDs de grupos de hosts
-   `hostids` - opção de filtro *Hosts*: array de IDs de hosts
-   `triggerids` - opção de filtro *Triggers*: array de IDs de triggers
-   `show_timeline` - opção de filtro *Mostrar linha do tempo*: deve ser 'show\_timeline=1' para mostrar
-   `details` - opção de filtro *Mostrar detalhes*: deve ser 'details=1' para mostrar
-   `from` - início do intervalo de datas, pode ser 'relativo' (ex.: now-1m).
Usado apenas quando 'filter\_custom\_time' é igual a 1.
-   `to` - fim do intervalo de datas, pode ser 'relativo' (ex.: now-1m).
Usado apenas quando 'filter\_custom\_time' é igual a 1.

[comment]: # ({/016de495-46634552})

[comment]: # ({ddb5ec79-3af4f65f})
#### Modo quiosque

O modo quiosque nas páginas do frontend suportadas pode ser ativado usando parâmetros de URL.
Por exemplo, em painéis:

-   `/zabbix.php?action=dashboard.view&kiosk=1` - ativa o modo quiosque
-   `/zabbix.php?action=dashboard.view&kiosk=0` - ativa o modo normal

[comment]: # ({/ddb5ec79-3af4f65f})

[comment]: # ({0cb5a83c-0cb5a83c})
#### Apresentação de slides

É possível ativar uma apresentação de slides no painel:

- `/zabbix.php?action=dashboard.view&slideshow=1` - ativar apresentação de slides

[comment]: # ({/0cb5a83c-0cb5a83c})
