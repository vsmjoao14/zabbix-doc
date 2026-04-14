[comment]: # ({ec342157-ec342157})
# 3 Operações adicionais

[comment]: # ({/ec342157-ec342157})

[comment]: # ({748f7486-748f7486})
#### Visão geral

Nesta seção você pode encontrar alguns detalhes de [adicionais
operações](/manual/config/notifications/action/operation) para
eventos de descoberta/autoregistro.

[comment]: # ({/748f7486-748f7486})

[comment]: # ({d3939df1-903c037b})
##### Adicionando host

Hosts são adicionados durante o processo de descoberta, assim que um host é descoberto, em vez de no final do processo de descoberta.

::: notetip
Como a descoberta de rede pode levar algum tempo devido a muitos hosts/serviços indisponíveis, é aconselhável ter paciência e usar intervalos de IP razoáveis.
:::

Ao adicionar um host, seu nome é decidido pela função padrão **gethostbyname**. Se o host puder ser resolvido, o nome resolvido será usado. Caso contrário, o endereço IP será usado. Além disso, se o endereço IPv6 precisar ser usado como nome do host, todos os ":" (dois-pontos) serão substituídos por "\_" (sublinhados), pois dois-pontos não são permitidos em nomes de host.

::: noteimportant
Se estiver realizando a descoberta por um proxy, atualmente a pesquisa do nome do host ainda ocorre no Zabbix server.
:::

::: noteimportant
Se já existir um host na configuração do Zabbix com o mesmo nome de um recém-descoberto, o Zabbix adicionará **\_N** ao nome do host, onde **N** é um número crescente, começando por 2.
:::

[comment]: # ({/d3939df1-903c037b})
