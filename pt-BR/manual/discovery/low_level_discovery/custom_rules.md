[comment]: # ({a9abad39-e12f7cb4})
# 7 Regras LLD personalizadas

[comment]: # ({/a9abad39-e12f7cb4})

[comment]: # ({dee5ac37-c6cb7a14})
### Visão geral

Também é possível criar uma regra de LLD completamente personalizada, descobrindo
qualquer tipo de entidade - por exemplo, bancos de dados em um servidor de banco de dados.

Para isso, um item personalizado deve ser criado que retorne uma string JSON, especificando
os objetos encontrados e, opcionalmente, algumas propriedades deles. A quantidade de
macros por entidade não é limitada - enquanto as regras de descoberta internas
retornam uma ou duas macros (por exemplo, duas para descoberta de sistema de arquivos),
é possível retornar mais.

[comment]: # ({/dee5ac37-c6cb7a14})

[comment]: # ({ddf73092-124235ad})
### Exemplo

O formato de string JSON necessário é melhor ilustrado com um exemplo. Suponha que estamos executando um agent Zabbix 1.8 antigo (um que não suporta "vfs.fs.discovery"), mas ainda precisamos descobrir sistemas de arquivos. Aqui está um script Perl simples para Linux que descobre sistemas de arquivos montados e gera a saída em JSON, incluindo o nome e o tipo do sistema de arquivos. Uma maneira de usá-lo seria como um UserParameter com a chave "vfs.fs.discovery\_perl":

``` {.perl}
#!/usr/bin/perl

$first = 1;

print "[\n";

for (`cat /proc/mounts`)
{
    ($fsname, $fstype) = m/\S+ (\S+) (\S+)/;

    print "\t,\n" if not $first;
    $first = 0;

    print "\t{\n";
    print "\t\t\"{#FSNAME}\":\"$fsname\",\n";
    print "\t\t\"{#FSTYPE}\":\"$fstype\"\n";
    print "\t}\n";
}

print "]\n";
```

::: noteimportant
Os símbolos permitidos para nomes de macros LLD são **0-9** , **A-Z** , **\_** , **.** 
Letras minúsculas não são suportadas nos nomes.
:::

Um exemplo de sua saída (reformatado para maior clareza) é mostrado abaixo. O JSON para verificações de descoberta personalizadas deve seguir o mesmo formato.

``` {.javascript}
[
    { "{#FSNAME}":"/",                           "{#FSTYPE}":"rootfs"   },
    { "{#FSNAME}":"/sys",                        "{#FSTYPE}":"sysfs"    },
    { "{#FSNAME}":"/proc",                       "{#FSTYPE}":"proc"     },
    { "{#FSNAME}":"/dev",                        "{#FSTYPE}":"devtmpfs" },
    { "{#FSNAME}":"/dev/pts",                    "{#FSTYPE}":"devpts"   },
    { "{#FSNAME}":"/lib/init/rw",                "{#FSTYPE}":"tmpfs"    },
    { "{#FSNAME}":"/dev/shm",                    "{#FSTYPE}":"tmpfs"    },
    { "{#FSNAME}":"/home",                       "{#FSTYPE}":"ext3"     },
    { "{#FSNAME}":"/tmp",                        "{#FSTYPE}":"ext3"     },
    { "{#FSNAME}":"/usr",                        "{#FSTYPE}":"ext3"     },
    { "{#FSNAME}":"/var",                        "{#FSTYPE}":"ext3"     },
    { "{#FSNAME}":"/sys/fs/fuse/connections",    "{#FSTYPE}":"fusectl"  }
]
```

No exemplo anterior, é necessário que as chaves correspondam aos nomes das macros LLD usadas nos protótipos, a alternativa é extrair os valores das macros LLD usando JSONPath `{#FSNAME}` → `$.fsname` e `{#FSTYPE}` → `$.fstype`, tornando assim possível tal script:

``` {.perl}
#!/usr/bin/perl
 
$first = 1;
 
print "[\n";
 
for (`cat /proc/mounts`)
{
    ($fsname, $fstype) = m/\S+ (\S+) (\S+)/;
 
    print "\t,\n" if not $first;
    $first = 0;
 
    print "\t{\n";
    print "\t\t\"fsname\":\"$fsname\",\n";
    print "\t\t\"fstype\":\"$fstype\"\n";
    print "\t}\n";
}
 
print "]\n";
```

Um exemplo de sua saída (reformatado para maior clareza) é mostrado abaixo. O JSON para verificações de descoberta personalizadas deve seguir o mesmo formato.

``` {.javascript}
[
    { "fsname":"/",                           "fstype":"rootfs"   },
    { "fsname":"/sys",                        "fstype":"sysfs"    },
    { "fsname":"/proc",                       "fstype":"proc"     },
    { "fsname":"/dev",                        "fstype":"devtmpfs" },
    { "fsname":"/dev/pts",                    "fstype":"devpts"   },
    { "fsname":"/lib/init/rw",                "fstype":"tmpfs"    },
    { "fsname":"/dev/shm",                    "fstype":"tmpfs"    },
    { "fsname":"/home",                       "fstype":"ext3"     },
    { "fsname":"/tmp",                        "fstype":"ext3"     },
    { "fsname":"/usr",                        "fstype":"ext3"     },
    { "fsname":"/var",                        "fstype":"ext3"     },
    { "fsname":"/sys/fs/fuse/connections",    "fstype":"fusectl"  }
]
```

Então, no campo "Filtro" da regra de descoberta, poderíamos especificar "{\#FSTYPE}" como uma macro e "rootfs|ext3" como uma expressão regular.

::: noteclassic
Você não precisa usar nomes de macro FSNAME/FSTYPE com regras LLD personalizadas, você é livre para usar os nomes que quiser. Caso o JSONPath seja usado, a linha LLD será um elemento de array que pode ser um objeto, mas também pode ser outro array ou um valor.
:::

Observe que, se estiver usando um parâmetro de usuário, o valor de retorno é limitado a 16 MB. Para mais detalhes, consulte [limites de dados para valores de retorno do LLD](/manual/discovery/low_level_discovery/notes#data-limits-for-return-values).

[comment]: # ({/ddf73092-124235ad})
