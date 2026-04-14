[comment]: # ({78a7e357-4d5c1b80})
# 7 Símbolos de unidade

[comment]: # ({/78a7e357-4d5c1b80})

[comment]: # ({6f861f27-393f9290})
#### Visão geral

Trabalhar com valores grandes como 86400, 104857600 ou 1000000 pode ser desafiador e levar a erros.
Para simplificar a configuração e melhorar a legibilidade, o Zabbix suporta símbolos de unidade (sufixos) que funcionam como multiplicadores de valor.

Expressões de trigger sem sufixos:

```bash
last(/host/system.uptime)<86400
avg(/host/system.cpu.load,600s)<10
last(/host/vm.memory.size[available])<20971520
```

Expressões de trigger com sufixos:

```bash
last(/host/system.uptime)<1d
avg(/host/system.cpu.load,10m)<10
last(/host/vm.memory.size[available])<20M
```

Os sufixos também podem simplificar a configuração de outras entidades, como items, widgets, etc., e ajudar a exibir os valores dos items em um formato legível por humanos.

::: noteclassic
Para saber se um campo de configuração de entidade suporta sufixos, sempre consulte a página relevante para a entidade que está sendo configurada.
:::

[comment]: # ({/6f861f27-393f9290})

[comment]: # ({9aaa17e2-163b4f50})
#### Sufixos de tempo

O frontend do Zabbix suporta os seguintes sufixos de tempo na configuração de entidades:

-   **s** - segundos *(quando usado, funciona da mesma forma que o valor bruto)*
-   **m** - minutos
-   **h** - horas
-   **d** - dias
-   **w** - semanas
-   **M** - meses *([funções de tendências](/manual/appendix/functions/trends) apenas)*
-   **y** - anos *([funções de tendências](/manual/appendix/functions/trends) apenas)*

Os sufixos de tempo são suportados apenas com números inteiros.
Por exemplo, 1h é suportado, mas 1,5h ou 1.5h não é suportado; use 90m em vez disso.

[comment]: # ({/9aaa17e2-163b4f50})

[comment]: # ({1c3656fc-11368220})
#### Sufixos de tamanho de memória

O Zabbix suporta os seguintes sufixos de tamanho de memória:

-   **K** - kilobytes
-   **M** - megabytes
-   **G** - gigabytes
-   **T** - terabytes

[comment]: # ({/1c3656fc-11368220})

[comment]: # ({f0bf2002-c9f73444})
#### Sufixos de valor do item

Sufixos também podem ser usados para exibir valores numéricos de item em um formato legível por humanos.

Para habilitar isso, use um dos seguintes sufixos no campo *Unidades* ao [configurar um item](/manual/config/items/item#configuration):

-   **B** - bytes
-   **Bps** - bytes por segundo
-   **s** - segundos, exibidos usando até três maiores unidades de tempo diferentes de zero
-   **uptime** - tempo decorrido em hh:mm:ss ou N dias, hh:mm:ss
-   **unixtime** - timestamp Unix, formatado como yyyy.mm.dd hh:mm:ss

As seguintes regras adicionais se aplicam a como esses sufixos são interpretados e exibidos:

-   Para B e Bps, o Zabbix usa conversão em base 2 (1K = 1024B), seguindo o padrão [JEDEC](https://en.wikipedia.org/wiki/JEDEC_memory_standards).
-   Para outras unidades (como Hz, W, etc.), o Zabbix usa conversão em base 10 (1K = 1000).
-   Para s (segundos):
    -   O formato inclui yyy mmm ddd hhh mmm sss ms; apenas até três maiores unidades de tempo diferentes de zero são exibidas (por exemplo, 1M 10d 4h).
    -   Se uma unidade for zero e estiver entre duas unidades diferentes de zero, ela é omitida (por exemplo, 10d 56m em vez de 10d 0h 56m).

Quando *Unidades* são usadas, os seguintes sufixos multiplicadores são aplicados automaticamente aos valores dos itens:

-   **K**, **M**, **G**, **T** - quilo, mega, giga, tera
-   **P**, **E**, **Z**, **Y** - peta, exa, zetta, yotta *(estes são aplicados apenas no frontend)*

Para evitar a conversão de unidades, use o prefixo `!` (por exemplo, !B ou !s).

Os exemplos a seguir mostram como os valores dos itens recebidos são convertidos com base nas unidades especificadas:

```bash
1 B → 1 B
1024 B → 1 KB
1536 B → 1.5 KB
881764 B → 881.76 KB
881764 !B → 881764 B

0.0000155 s → 0.016ms
3470400 s → 1M 10d 4h
2606400 s → 1M 4h
2592000 s → 1M
2592001 s → 1M
2592001 !s → 2592001 s

17764 uptime → 04:56:04
86400 uptime → 1 day, 00:00:00
881764 uptime → 10 days, 04:56:04
32417764 uptime → 375 days, 04:56:04
32417764 !uptime → 32417764 uptime

881764 unixtime → 1970-01-11 04:56:04 AM

17764 Hz → 17.76 KHz
86400 Hz → 86.4 KHz
881764 Hz → 881.76 KHz
32417764 Hz → 32.42 MHz

0 ! → 0
0 !! → 0 !
```

::: noteclassic
Antes do Zabbix 4.0, havia uma lista de unidades bloqueadas codificada, composta por `ms`, `rpm`, `RPM`, `%`.
Esta lista foi descontinuada, portanto, a maneira correta de evitar a conversão dessas unidades é `!ms`, `!rpm`, `!RPM`, `!%`.
:::

[comment]: # ({/f0bf2002-c9f73444})

