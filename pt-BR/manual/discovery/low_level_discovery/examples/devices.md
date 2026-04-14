[comment]: # ({2ebf7276-e49a61f3})
# 14 Descoberta de dispositivos de bloco

De forma semelhante à descoberta de [sistemas de arquivos](/manual/discovery/low_level_discovery#configuring_low-level_discovery), também é possível descobrir dispositivos de bloco e seu tipo.

[comment]: # ({/2ebf7276-e49a61f3})

[comment]: # ({916d979f-77e56d52})
#### Chave do item

A chave do item a ser usada na [regra de descoberta](/manual/discovery/low_level_discovery#discovery_rule) é

    vfs.dev.discovery

Este item é suportado apenas em plataformas Linux.

Você pode criar regras de descoberta usando este item de descoberta e:

-   filtro: **{\#DEVNAME} corresponde a `sd[\D]$`** - para descobrir dispositivos chamados "sd0", "sd1", "sd2", ...
-   filtro: **{\#DEVTYPE} corresponde a `disk` E {\#DEVNAME} não corresponde a `^loop.*`** - para descobrir dispositivos do tipo disco cujo nome não começa com "loop"

[comment]: # ({/916d979f-77e56d52})

[comment]: # ({320f7862-320f7862})
#### Macros compatíveis

Esta chave de descoberta retorna duas macros - {\#DEVNAME} e {\#DEVTYPE}
identificando o nome e o tipo do dispositivo de bloco respectivamente, por exemplo:

``` {.java}
[
   {
      "{#DEVNAME}":"loop1",
      "{#DEVTYPE}":"disco"
   },
   {
      "{#DEVNAME}":"dm-0",
      "{#DEVTYPE}":"disco"
   },
   {
      "{#DEVNAME}":"sda",
      "{#DEVTYPE}":"disco"
   },
   {
      "{#DEVNAME}":"sda1",
      "{#DEVTYPE}":"partição"
   }
]
```

A descoberta de dispositivo de bloco permite usar `vfs.dev.read[]` e
itens `vfs.dev.write[]` para criar protótipos de itens usando o {\#DEVNAME}
macro, por exemplo:

- "vfs.dev.read\[{\#DEVNAME},sps\]"
- "vfs.dev.write\[{\#DEVNAME},sps\]"

{\#DEVTYPE} destina-se à filtragem de dispositivos.

[comment]: # ({/320f7862-320f7862})
