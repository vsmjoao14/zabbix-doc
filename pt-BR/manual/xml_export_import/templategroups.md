[comment]: # ({e8967dc7-52e806d3})
# 1 Grupos de templates

#### Visão geral

No frontend, os grupos de templates podem ser [exportados](/manual/xml_export_import) apenas com a exportação do template.
Quando um template é exportado, todos os grupos aos quais ele pertence são exportados automaticamente junto com ele.

A API permite exportar grupos de templates independentemente dos templates.

[comment]: # ({/e8967dc7-52e806d3})

[comment]: # ({66f967d6-c9081ccb})
#### Formato de exportação

```yaml
  template_groups:
    - uuid: 36bff6c29af64692839d077febfc7079
      name: 'Network devices'
```

[comment]: # ({/66f967d6-c9081ccb})

[comment]: # ({41e232a7-9deb92e2})
#### Elementos exportados

|Elemento|Tipo|Descrição|
|------|---|---------|
|uuid|string|Identificador exclusivo para este grupo de templates.|
|name|string|Nome do grupo.|

[comment]: # ({/41e232a7-9deb92e2})
