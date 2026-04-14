[comment]: # ({566c4be6-566c4be6})
# 14. Configuração exportação/importação

[comment]: # ({/566c4be6-566c4be6})

[comment]: # ({2675e76b-265e7dfe})
#### Visão geral

A funcionalidade de exportação/importação do Zabbix possibilita a troca de várias entidades de configuração entre um sistema Zabbix e outro.

Casos de uso típicos para essa funcionalidade:

- compartilhar templates ou mapas de rede - os usuários do Zabbix podem compartilhar seus parâmetros de configuração
- fazer upload de um template para o [Zabbix Community templates](https://github.com/zabbix/community-templates). Assim, outros podem baixar o template e importar o arquivo para o Zabbix.
- integrar com ferramentas de terceiros - os formatos universais YAML, XML e JSON tornam possível a integração e a importação/exportação de dados com ferramentas e aplicativos de terceiros

[comment]: # ({/2675e76b-265e7dfe})

[comment]: # ({fa663f5b-19950447})
##### O que pode ser exportado/importado

Os objetos que podem ser exportados/importados são:

-   [Grupos de hosts](/manual/xml_export_import/hostgroups) (*apenas via Zabbix API*)
-   [Grupos de templates](/manual/xml_export_import/templategroups) (*apenas via Zabbix API*) 
-   [Templates](/manual/xml_export_import/templates)
-   [Hosts](/manual/xml_export_import/hosts)
-   [Mapas de rede](/manual/xml_export_import/maps)
-   [Tipos de mídia](/manual/xml_export_import/media)
-   Imagens

[comment]: # ({/fa663f5b-19950447})

[comment]: # ({44b0f5b3-44b0f5b3})
##### Formato de exportação

Os dados podem ser exportados usando o frontend da web Zabbix ou [Zabbix
API](/manual/api/referência/configuração). Os formatos de exportação suportados são
YAML, XML e JSON.

[comment]: # ({/44b0f5b3-44b0f5b3})

[comment]: # ({f18c7067-b87bd84d})
#### Detalhes sobre a exportação

-   Todos os elementos suportados são exportados em um único arquivo.
-   Entidades de host e template (itens, triggers, gráficos, regras de descoberta) que são herdadas de templates vinculados não são exportadas. Quaisquer alterações feitas nessas entidades no nível do host (como alteração do intervalo do item, modificação da expressão regular ou adição de protótipos à regra de descoberta de baixo nível) serão perdidas ao exportar; ao importar, todas as entidades dos templates vinculados são recriadas conforme no template original vinculado.
-   Entidades criadas por descoberta de baixo nível e quaisquer entidades dependentes delas não são exportadas. Por exemplo, um trigger criado para um item gerado por uma regra LLD não será exportado.
-   Quando o host/template exportado contém entidades que suportam timeouts, os valores de timeout serão exportados se essas entidades tiverem seus próprios timeouts configurados.

[comment]: # ({/f18c7067-b87bd84d})

[comment]: # ({2a31a9dd-6ea18fa7})
#### Detalhes sobre a importação

-   A importação é interrompida no primeiro erro.
-   Ao atualizar imagens existentes durante a importação de imagens, o campo "imagetype" é ignorado, ou seja, não é possível alterar o tipo de imagem via importação.
-   Ao importar hosts/templates usando a opção "Excluir ausentes", macros de host/template que não estiverem presentes no arquivo de importação serão excluídas do host/template após a importação.
-   Tags vazias para items, triggers, gráficos, discoveryRules, itemPrototypes, triggerPrototypes, graphPrototypes são irrelevantes, ou seja, é o mesmo que se estivessem ausentes.
-   Se as entidades do host/template importado tiverem seus próprios timeouts configurados, eles serão aplicados; caso contrário, os timeouts do proxy/global serão aplicados.
-   A importação suporta YAML, XML e JSON, o arquivo de importação deve ter uma extensão de arquivo correta: .yaml e .yml para YAML, .xml para XML e .json para JSON. Veja [informações de compatibilidade](/manual/appendix/compatibility) sobre as versões de XML suportadas.
-   A importação suporta arquivos de configuração apenas na codificação UTF-8 (com ou sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark)); outras codificações (UTF16LE, UTF16BE, UTF32LE, UTF32BE, etc.) resultarão em erro de conversão de importação.

[comment]: # ({/2a31a9dd-6ea18fa7})

[comment]: # ({defc3552-790544d4})
#### Formato base YAML

O formato de exportação YAML contém os seguintes nós:

-   Nó raiz para exportação YAML do Zabbix
-   Versão da exportação

```yaml
zabbix_export:
  version: '7.0'
```

Outros nós dependem dos objetos exportados.

[comment]: # ({/defc3552-790544d4})

[comment]: # ({5f0dd80e-8c839240})
#### Formato XML

O formato de exportação XML contém as seguintes tags:

-   Cabeçalho padrão para documentos XML
-   Tag raiz para exportação XML do Zabbix
-   Versão da exportação

```xml
<?xml version="1.0" encoding="UTF-8"?>
<zabbix_export>
    <version>7.0</version>
</zabbix_export>
```

Outras tags dependem dos objetos exportados.

[comment]: # ({/5f0dd80e-8c839240})

[comment]: # ({1152373b-239421b8})
#### Formato JSON

O formato de exportação JSON contém os seguintes objetos:

-   Objeto raiz para exportação JSON do Zabbix
-   Versão da exportação

```json
{
    "zabbix_export": {
        "version": "7.0"
    }
}
```

Outros objetos dependem dos objetos exportados.

[comment]: # ({/1152373b-239421b8})
