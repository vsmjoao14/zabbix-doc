[comment]: # ({2224a200-e8992262})
# 8 Mapeamento de valores

[comment]: # ({/2224a200-e8992262})

[comment]: # ({cb8222c8-2d2da55e})
#### Visão geral

O mapeamento de valores permite configurar uma representação mais amigável dos valores recebidos, usando mapeamentos entre valores numéricos/strings e representações em string.

Por exemplo, quando o valor de um item é "0" ou "1", os mapeamentos de valores podem ser usados para representar esses valores de uma forma mais amigável:

-   0 → Não disponível
-   1 → Disponível

Mapeamentos de valores para tipos de backup de dados podem ser configurados da seguinte forma:

-   F → Completo
-   D → Diferencial
-   I → Incremental

Intervalos de valores para tensão podem ser configurados da seguinte forma:

-   \<=209 → Baixa
-   210-230 → OK
-   \>=231 → Alta

O mapeamento de valores é usado no frontend do Zabbix e nas notificações enviadas pelos tipos de mídia.

::: noteimportant
A substituição do valor recebido pela representação configurada é realizada tanto no frontend do Zabbix quanto no server;
no entanto, o server realiza a substituição apenas nos seguintes casos:<br><br>

- ao preencher o [inventário do host](/manual/config/hosts/inventory#inventory-overview);
- ao expandir as [macros suportadas](/manual/appendix/macros/supported_by_location) {ITEM.VALUE}, {ITEM.LASTVALUE}, {EVENT.OPDATA} e {EVENT.CAUSE.OPDATA}.
:::

Os mapeamentos de valores são configurados em templates ou hosts.
Uma vez configurados, eles ficam disponíveis para todos os items dentro do respectivo template ou host.
Ao [configurar items](/manual/config/items/item#configuration), especifique o nome de um mapeamento de valor previamente configurado no parâmetro *Mapeamento de valor*.

::: noteclassic
Não há herança de mapa de valores - hosts e templates não herdam mapeamentos de valores de templates vinculados.
Os items de template em um host continuarão a usar os mapeamentos de valores configurados no template.
:::

::: noteclassic
Os mapeamentos de valores podem ser usados com items que possuem os tipos de informação *Numérico (sem sinal)*, *Numérico (float)* e *Caracter*.
:::

Os mapeamentos de valores são exportados/importados com o respectivo template ou host.
Eles também podem ser atualizados em massa usando os formulários de atualização em massa de [host](/manual/config/hosts/hostupdate) e [template](/manual/config/templates/mass).

[comment]: # ({/cb8222c8-2d2da55e})

[comment]: # ({158cd610-18d7ef55})
#### Configuração

Para configurar um mapeamento de valores, siga estas etapas:

1\. Abra o formulário de configuração do host ou template.

2\. Na aba *Mapeamento de valores*, clique em *Adicionar* para adicionar um novo mapeamento de valores ou clique no nome de um mapeamento existente para editá-lo.

![](../../../../assets/en/manual/config/items/value_mapping.png)

Parâmetros de um mapeamento de valores:

|Parâmetro|<|Descrição|
|-|----------|----------------------------------------|
|*Nome*|<|Nome exclusivo para o conjunto de mapeamentos de valores.|
|*Mapeamentos*|<|Regras individuais para mapear valores numéricos/string para representações em string.<br><br>O mapeamento é aplicado na ordem das regras, que podem ser reordenadas arrastando.|
| |*Tipo*|Tipo de mapeamento:<br>**equals** - valores iguais serão mapeados;<br>**is greater than or equals** - valores iguais ou maiores serão mapeados;<br>**is less than or equals** - valores iguais ou menores serão mapeados;<br>**in range** - valores dentro do intervalo serão mapeados; o intervalo é expresso como <número1>-<número2> ou <número>; múltiplos intervalos são suportados (por exemplo, 1-10,101-110,201);<br>**regexp** - valores correspondentes à [expressão regular](/manual/regular_expressions) serão mapeados (expressões regulares globais não são suportadas);<br>**default** - todos os valores restantes serão mapeados, exceto aqueles com mapeamentos específicos.<br><br>Para mapeamento de intervalos, apenas tipos de valores numéricos (*is greater than or equals*, *is less than or equals*, *in range*) são suportados.|
|^|*Valor*|Valor de entrada (pode conter um intervalo ou expressão regular, dependendo do tipo de mapeamento).|
|^|*Mapeado para*|Representação em string (até 64 caracteres) para o valor de entrada.|

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Ao visualizar o mapeamento de valores na lista, apenas os três primeiros mapeamentos são visíveis, com três pontos indicando que existem mais mapeamentos.

![](../../../../assets/en/manual/config/items/value_map_list.png)

[comment]: # ({/158cd610-18d7ef55})

[comment]: # ({74c7cb6d-6241051d})
#### Exemplo de mapeamento de valor

Um dos itens de agent predefinidos, *Zabbix agent ping*, usa um mapeamento de valor em nível de template "Zabbix agent ping status" para exibir seus valores.

![](../../../../assets/en/manual/config/items/value_mapping2.png)

No [formulário de configuração](/manual/config/items/item#configuration) do item, você pode encontrar uma referência a esse mapeamento de valor no campo *Mapeamento de valor*:

![](../../../../assets/en/manual/config/items/item_value_mapping.png)

Esse mapeamento é usado na seção *Monitoramento* → *Últimos dados* para exibir "Up" (com o valor bruto entre parênteses).

![](../../../../assets/en/manual/config/items/value_display.png){width="600"}

::: noteclassic
Na seção *Últimos dados*, os valores exibidos são reduzidos para 20 símbolos.
Se o mapeamento de valor for usado, essa redução não é aplicada ao valor mapeado, mas apenas ao valor bruto (exibido entre parênteses).
:::

Sem um mapeamento de valor predefinido, você veria apenas "1", o que pode ser difícil de entender.

![](../../../../assets/en/manual/config/items/value_display2.png){width="600"}

[comment]: # ({/74c7cb6d-6241051d})
