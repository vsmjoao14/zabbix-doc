[comment]: # ({94205f99-94205f99})
# 2 Items

[comment]: # ({/94205f99-94205f99})

[comment]: # ({395241bc-3f680eac})
#### Visão geral

Um item é uma métrica individual.

Os itens são usados para coletar dados.
Depois de configurar um host, você deve adicionar itens para obter dados reais.
Uma maneira de adicionar rapidamente muitos itens é anexar um dos templates predefinidos a um host.
No entanto, para otimizar o desempenho do sistema, pode ser necessário ajustar os templates para ter tantos itens e monitoramento tão frequente quanto necessário.

Para especificar que tipo de dados coletar de um host, use a [chave do item](/manual/config/items/item/key).
Por exemplo, um item com o nome de chave **system.cpu.load** coletará dados de carga do processador, enquanto um item com o nome de chave **net.if.in** coletará informações de tráfego de entrada.

Parâmetros adicionais podem ser especificados entre colchetes após o nome da chave.
Por exemplo, system.cpu.load**\[avg5\]** retornará a média de carga do processador nos últimos 5 minutos, enquanto net.if.in**\[eth0\]** mostrará o tráfego de entrada na interface "eth0".

::: noteclassic
Consulte as seções individuais de [tipos de itens](/manual/config/items/itemtypes) para todos os tipos de itens e chaves de itens suportados.
:::

Prossiga para [criar e configurar um item](/manual/config/items/item).

[comment]: # ({/395241bc-3f680eac})
