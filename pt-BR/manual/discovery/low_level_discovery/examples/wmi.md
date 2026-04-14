[comment]: # ({f219345d-c7fb170a})
# 11 Descoberta usando consultas WMI

[comment]: # ({/f219345d-c7fb170a})

[comment]: # ({0480597d-0480597d})
#### Visão geral

[WMI](https://en.wikipedia.org/wiki/Windows_Management_Instrumentation)
é uma interface poderosa no Windows que pode ser usada para recuperar
várias informações sobre componentes do Windows, serviços, estado e
software instalado.

Ele pode ser usado para descoberta de disco físico e seus dados de desempenho
coleção, descoberta de interface de rede, descoberta de convidado Hyper-V,
monitorando os serviços do Windows e muitas outras coisas no sistema operacional Windows.

Este tipo de baixo nível
[discovery](/manual/discovery/low_level_discovery) é feito usando WQL
consultas cujos resultados são transformados automaticamente em um objeto JSON
adequado para descoberta de baixo nível.

[comment]: # ({/0480597d-0480597d})

[comment]: # ({4ccad3a6-6f6dd25b})
#### Chave do item

O item a ser usado na [regra de descoberta](/manual/discovery/low_level_discovery#discovery_rule) é

    wmi.getall[<namespace>,<query>]

Este [item](/manual/config/items/itemtypes/zabbix_agent/win_keys)
transforma o resultado da consulta em um array JSON. Por exemplo:

    select * from Win32_DiskDrive where Name like '%PHYSICALDRIVE%'

pode retornar algo assim:

```json
[
    {
        "DeviceID" : "\\.\PHYSICALDRIVE0",
        "BytesPerSector" : 512,
        "Capabilities" : [
            3,
            4
        ],
        "CapabilityDescriptions" : [
            "Random Access",
            "Supports Writing"
        ],
        "Caption" : "VBOX HARDDISK ATA Device",
        "ConfigManagerErrorCode" : 0,
        "ConfigManagerUserConfig" : "False",
        "CreationClassName" : "Win32_DiskDrive",
        "Description" : "Disk drive",
        "FirmwareRevision" : "1.0",
        "Index" : 0,
        "InterfaceType" : "IDE"
    },
    {
        "DeviceID" : "\\.\PHYSICALDRIVE1",
        "BytesPerSector" : 512,
        "Capabilities" : [
            3,
            4
        ],
        "CapabilityDescriptions" : [
            "Random Access",
            "Supports Writing"
        ],
        "Caption" : "VBOX HARDDISK ATA Device",
        "ConfigManagerErrorCode" : 0,
        "ConfigManagerUserConfig" : "False",
        "CreationClassName" : "Win32_DiskDrive",
        "Description" : "Disk drive",
        "FirmwareRevision" : "1.0",
        "Index" : 1,
        "InterfaceType" : "IDE"
    }
]
```

[comment]: # ({/4ccad3a6-6f6dd25b})

[comment]: # ({ff2d13fa-ff2d13fa})
#### Macros de descoberta de baixo nível

Mesmo que nenhuma macro de descoberta de baixo nível seja criada no retorno
JSON, essas macros podem ser definidas pelo usuário como uma etapa adicional,
usando o [LDL personalizado
macro](/manual/discovery/low_level_discovery#custom_macros)
funcionalidade com JSONPath apontando para os valores descobertos no
retornou JSON.

As macros podem ser usadas para criar protótipos de itens, gatilhos, etc.

[comment]: # ({/ff2d13fa-ff2d13fa})
