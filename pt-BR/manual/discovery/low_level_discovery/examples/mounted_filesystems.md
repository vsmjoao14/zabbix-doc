[comment]: # ({5067cf1d-5067cf1d})
# 1 Descoberta de sistemas de arquivos montados

[comment]: # ({/5067cf1d-5067cf1d})

[comment]: # ({407d84de-fe14cbff})
#### Visão geral

É possível descobrir sistemas de arquivos montados e suas propriedades:

-   nome do ponto de montagem
-   tipo de sistema de arquivos
-   tamanho do sistema de arquivos
-   estatísticas de inode
-   opções de montagem

Para isso, você pode usar uma combinação de:

-   o item agent [`vfs.fs.get`](/manual/config/items/itemtypes/zabbix_agent#vfs.fs.get) como item mestre
-   regra de descoberta de baixo nível dependente e protótipos de item

[comment]: # ({/407d84de-fe14cbff})

[comment]: # ({5d32b87c-5d32b87c})
#### Comfiguração

[comment]: # ({/5d32b87c-5d32b87c})

[comment]: # ({f7a81854-194f3d7a})
##### Item mestre

Crie um item do agent Zabbix usando a seguinte chave:

    vfs.fs.get

![](../../../../../assets/en/manual/discovery/low_level_discovery/fs_get_item.png)

Defina o tipo de informação como "Texto" para possíveis grandes dados JSON.

Os dados retornados por este item conterão algo como o seguinte
para um sistema de arquivos montado:

``` {.java}
[
  {
    "fsname": "/",
    "fstype": "ext4",
    "bytes": {
      "total": 249405239296,
      "free": 24069537792,
      "used": 212595294208,
      "pfree": 10.170306,
      "pused": 89.829694
    },
    "inodes": {
      "total": 15532032,
      "free": 12656665,
      "used": 2875367,
      "pfree": 81.487503,
      "pused": 18.512497
    },
    "options": "rw,noatime,errors=remount-ro"
  }
]
```

[comment]: # ({/f7a81854-194f3d7a})

[comment]: # ({681a3674-c379fb62})
##### Regra LLD dependente

Crie uma regra de descoberta de baixo nível do tipo "item dependente":

![](../../../../../assets/en/manual/discovery/low_level_discovery/fs_get_lld.png)

Como item mestre, selecione o item `vfs.fs.get` que criamos.

Na aba "Macros LLD", defina macros personalizadas com o respectivo JSONPath:

![](../../../../../assets/en/manual/discovery/low_level_discovery/fs_get_lld_b.png)

Na aba "Filtros", você pode adicionar uma expressão regular que filtra apenas sistemas de arquivos **leitura-escrita**:

![](../../../../../assets/en/manual/discovery/low_level_discovery/fs_get_lld_c.png)

[comment]: # ({/681a3674-c379fb62})

[comment]: # ({2011da1c-2011da1c})
##### Protótipo de item dependente

Crie um protótipo de item com o tipo "Item dependente" nesta regra LLD. Como
item mestre para este protótipo selecione o item `vfs.fs.get` que criamos.

![](../../../../../assets/en/manual/discovery/low_level_discovery/fs_get_prototype.png)

Observe o uso de macros personalizadas no nome e na chave do protótipo do item:

- *Nome*: Espaço livre em disco em {\#FSNAME}, digite: {\#FSTYPE}
- *Chave*: Grátis\[{\#FSNAME}\]

Como tipo de informação, use:

- *Numérico (sem sinal)* para métricas como 'gratuito', 'total', 'usado'
- *Numeric (float)* para métricas como 'pfree', 'pused' (porcentagem)

Na guia "Pré-processamento" do protótipo do item, selecione JSONPath e use o
seguinte expressão JSONPath como parâmetro:

    $.[?(@.fsname=='{#FSNAME}')].bytes.free.first()

![](../../../../../assets/en/manual/discovery/low_level_discovery/fs_get_prototype_b.png)

Quando a descoberta for iniciada, será criado um item por cada ponto de montagem.
Este item retornará o número de bytes livres para o ponto de montagem fornecido.

[comment]: # ({/2011da1c-2011da1c})
