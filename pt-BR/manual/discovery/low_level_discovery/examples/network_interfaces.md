[comment]: # ({1cd8c123-1cd8c123})
# 2 Descoberta de interfaces de rede

De maneira semelhante ao [arquivo
sistemas](/manual/discovery/low_level_discovery#configuring_low-level_discovery)
são descobertos, é possível também descobrir interfaces de rede.

[comment]: # ({/1cd8c123-1cd8c123})

[comment]: # ({4a22b37d-da8cf30d})
#### Chave do item

A chave do item a ser usada na [regra de descoberta](/manual/discovery/low_level_discovery#discovery_rule) é

    net.if.discovery

[comment]: # ({/4a22b37d-da8cf30d})

[comment]: # ({d68acdf2-d68acdf2})
#### Macros compatíveis

Você pode usar a macro {\#IFNAME} na regra de descoberta
[filtro](/manual/discovery/low_level_discovery#filter) e protótipos de
itens, gatilhos e gráficos.

Exemplos de protótipos de itens que você pode querer criar com base em
"net.if.discovery":

- "net.if.in\[{\#IFNAME},bytes\]",
- "net.if.out\[{\#IFNAME},bytes\]".

Observe que no Windows {\#IFGUID} também é retornado.

[comment]: # ({/d68acdf2-d68acdf2})
