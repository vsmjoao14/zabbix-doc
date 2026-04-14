[comment]: # ({bac2b34f-8a71c363})
# 2 Grupos de hosts

#### Visão geral

No frontend, os grupos de hosts podem ser [exportados](/manual/xml_export_import) apenas com a exportação do host.
Quando um host é exportado, todos os grupos aos quais ele pertence são exportados automaticamente junto com ele.

A API permite exportar grupos de hosts independentemente dos hosts.

[comment]: # ({/bac2b34f-8a71c363})

[comment]: # ({3c101f4f-72d8feac})
#### Formato de exportação

```yaml
   host_groups:
    - uuid: 6f6799aa69e844b4b3918f779f2abf08
      name: 'Zabbix servers'
```

[comment]: # ({/3c101f4f-72d8feac})

[comment]: # ({f7d859b6-8b16d3d3})
#### Elementos exportados

|Elemento|Tipo|Descrição|
|------|---|---------|
|uuid|string|Identificador exclusivo para este grupo de hosts. |
|name|string|Nome do grupo.|

[comment]: # ({/f7d859b6-8b16d3d3})
