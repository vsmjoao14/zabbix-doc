[comment]: # ({fea50b39-b9198e3b})
# 6 Macros de expressão

[comment]: # ({/fea50b39-b9198e3b})

[comment]: # ({18702d06-e27300f7})
#### Visão geral

As macros de expressão permitem que você realize cálculos em campos.

Seu valor é calculado primeiro resolvendo quaisquer macros internas e, em seguida, avaliando a expressão resultante.

Sintaxe:

```html
{?EXPRESSION}
```

`EXPRESSION` usa a mesma sintaxe e suporta as mesmas [funções](/manual/appendix/functions) que as [expressões de trigger](/manual/config/triggers/expression).

Exemplo:

```html
{?trendavg(/host/item1,1M:now/M)/trendavg(/host/item1,1M:now/M-1y)*100}
```

Para locais que suportam macros de expressão, procure por "{?EXPRESSION}" na tabela de [macros suportadas](/manual/appendix/macros/supported_by_location).

Notas sobre o uso:

-   Use as macros [{HOST.HOST<1-9>}](/manual/appendix/macros/supported_by_location#hosthost) e [{ITEM.KEY<1-9>}](/manual/appendix/macros/supported_by_location#itemkey) para referenciar hosts e items—por exemplo, `{?max(/{HOST.HOST}/{ITEM.KEY},3h)}`
-   Em templates, use as macros [{HOST.HOST<1-9>}](/manual/appendix/macros/supported_by_location#hosthost) ou omita o host completamente para o primeiro host—por exemplo, `{?avg(//item1,1h)}`—em vez dos nomes dos templates, pois os nomes dos templates não são substituídos pelos nomes dos hosts durante o [vinculamento de templates](/manual/config/templates/linking).

Veja também [Exemplos de expressão de trigger](/manual/config/triggers/expression#example_18) para um exemplo de uso de uma macro de expressão em um nome de evento.

[comment]: # ({/18702d06-e27300f7})
