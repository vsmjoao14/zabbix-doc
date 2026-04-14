[comment]: # ({e87d2514-c7c352d1})
# 5 Mapas de rede

[comment]: # ({/e87d2514-c7c352d1})

[comment]: # ({330b8ea3-f69156a2})
#### Visão geral

A [exportação](/manual/xml_export_import) de mapas de rede contém:

-   Todas as imagens relacionadas
-   Estrutura do mapa (todas as configurações do mapa, todos os elementos contidos com suas configurações, links do mapa e indicadores de status dos links do mapa)

::: notewarning
Quaisquer grupos de hosts, hosts, triggers, outros mapas ou outros elementos que possam estar relacionados ao mapa exportado não são exportados.
Assim, se pelo menos um dos elementos aos quais o mapa se refere estiver ausente, a importação falhará.
:::

[comment]: # ({/330b8ea3-f69156a2})

[comment]: # ({c5b92c54-bc82aec8})
#### Exportando

Para exportar mapas de rede, faça o seguinte:

1. Vá para *Monitoramento* → *Mapas*.
2. Marque as caixas de seleção dos mapas de rede a serem exportados.
3. Clique em *Exportar* abaixo da lista.

![](../../../assets/en/manual/xml_export_import/export_maps.png)

Dependendo do formato selecionado, os mapas são exportados para um arquivo local com um nome padrão:

-   `zabbix_export_maps.yaml` - na exportação YAML (opção padrão para exportação);
-   `zabbix_export_maps.xml` - na exportação XML;
-   `zabbix_export_maps.json` - na exportação JSON.

[comment]: # ({/c5b92c54-bc82aec8})

[comment]: # ({937909ed-cc31311c})
#### Importando

Para importar mapas de rede, faça o seguinte:

1. Vá para *Monitoramento* → *Mapas*.
2. Clique em *Importar* no canto superior direito.
3. Selecione o arquivo de importação.
4. Marque as opções necessárias nas regras de importação.
5. Clique em *Importar* no canto inferior direito do formulário de configuração.

![](../../../assets/en/manual/xml_export_import/import_maps.png){width="600"}

Regras de importação:

|Regra|Descrição|
|-----|---------|
|*Atualizar existentes*|Os mapas existentes serão atualizados usando os dados do arquivo de importação. Caso contrário, eles não serão atualizados.|
|*Criar novos*|Novos mapas serão criados usando os dados do arquivo de importação. Caso contrário, eles não serão criados.|

Se você desmarcar ambas as opções de mapa e marcar as opções respectivas para imagens, apenas as imagens serão importadas.
A importação de imagens está disponível apenas para usuários *Super admin*.

Uma mensagem de sucesso ou falha da importação será exibida no frontend.

::: notewarning
Se substituir uma imagem existente, isso afetará todos os mapas que estiverem usando essa imagem.
:::

[comment]: # ({/937909ed-cc31311c})

[comment]: # ({cf46e23d-53418cf1})
#### Formato de exportação

Exportar para YAML:

```yaml
zabbix_export:
  version: '7.0'
  images:
    - name: Zabbix_server_3D_(128)
      imagetype: '1'
      encodedImage: iVBOR...5CYII=
  maps:
    - name: 'Local network'
      width: '680'
      height: '200'
      label_type: '0'
      label_location: '0'
      highlight: '1'
      expandproblem: '1'
      markelements: '1'
      show_unack: '0'
      severity_min: '0'
      show_suppressed: '0'
      grid_size: '50'
      grid_show: '1'
      grid_align: '1'
      label_format: '0'
      label_type_host: '2'
      label_type_hostgroup: '2'
      label_type_trigger: '2'
      label_type_map: '2'
      label_type_image: '2'
      label_string_host: ''
      label_string_hostgroup: ''
      label_string_trigger: ''
      label_string_map: ''
      label_string_image: ''
      expand_macros: '1'
      background: {  }
      iconmap: {  }
      urls: {  }
      selements:
        - elementtype: '0'
          elements:
            - host: 'Zabbix server'
          label: |
            {HOST.NAME}
            {HOST.CONN}
          label_location: '0'
          x: '111'
          'y': '61'
          elementsubtype: '0'
          areatype: '0'
          width: '200'
          height: '200'
          viewtype: '0'
          use_iconmap: '0'
          selementid: '1'
          icon_off:
            name: Zabbix_server_3D_(128)
          icon_on: {  }
          icon_disabled: {  }
          icon_maintenance: {  }
          urls: {  }
          evaltype: '0'
      shapes:
        - type: '0'
          x: '0'
          'y': '0'
          width: '680'
          height: '15'
          text: '{MAP.NAME}'
          font: '9'
          font_size: '11'
          font_color: '000000'
          text_halign: '0'
          text_valign: '0'
          border_type: '0'
          border_width: '0'
          border_color: '000000'
          background_color: ''
          zindex: '0'
      lines: {  }
      links: {  }
```

[comment]: # ({/cf46e23d-53418cf1})

[comment]: # ({2e83c283-efe541b5})
### Elementos exportados

Os elementos exportados são explicados na tabela abaixo.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|images|<| |Elemento raiz para imagens.|
|<|name|string|Nome único da imagem.|
|^|imagetype|integer|Tipo de imagem.<br>Valores possíveis:<br>1 - Imagem;<br>2 - Plano de fundo.|
|^|encodedImage|string|Imagem codificada em Base64.|
|maps|<| |Elemento raiz para [mapas](#maps).|

[comment]: # ({/2e83c283-efe541b5})

[comment]: # ({0250d445-9a766d06})
#### Mapas

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|name|<|string|Nome exclusivo do mapa.|
|width|<|integer|Largura do mapa, em pixels.|
|height|<|integer|Altura do mapa, em pixels.|
|label\_type|<|integer|Tipo de rótulo do elemento do mapa.<br>Valores possíveis:<br>0 - Rótulo;<br>1 - Endereço IP do host;<br>2 - Nome do elemento;<br>3 - Apenas status;<br>4 - Nada.|
|label\_location|<|integer|Localização do rótulo do elemento do mapa por padrão.<br>Valores possíveis:<br>0 - Inferior;<br>1 - Esquerda;<br>2 - Direita;<br>3 - Superior.|
|highlight|<|integer|Ativar realce de ícone para triggers ativas e status de host.<br>Valores possíveis:<br>0 - Não;<br>1 - Sim.|
|expandproblem|<|integer|Exibir trigger de problema para elementos com um único problema.<br>Valores possíveis:<br>0 - Não;<br>1 - Sim.|
|markelements|<|integer|Destacar elementos do mapa que mudaram recentemente seu status.<br>Valores possíveis:<br>0 - Não;<br>1 - Sim.|
|show\_unack|<|integer|Exibição de problemas.<br>Valores possíveis:<br>0 - Contagem de todos os problemas;<br>1 - Contagem de problemas não reconhecidos;<br>2 - Contagem de problemas reconhecidos e não reconhecidos separadamente.|
|severity\_min|<|integer|Severidade mínima do trigger para mostrar no mapa por padrão.<br>Valores possíveis:<br>0 - Não classificado;<br>1 - Informação;<br>2 - Aviso;<br>3 - Médio;<br>4 - Alto;<br>5 - Desastre.|
|show\_suppressed|<|integer|Exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host.<br>Valores possíveis:<br>0 - Não;<br>1 - Sim.|
|grid\_size|<|integer|Tamanho da célula de uma grade do mapa em pixels.<br>Suportado se `grid_show` estiver definido como `0`.<br>Valores possíveis: 20, 40, 50, 75 ou 100.|
|grid\_show|<|integer|Exibir uma grade na configuração do mapa.<br>Valores possíveis:<br>0 - Sim;<br>1 - Não.|
|grid\_align|<|integer|Alinhar automaticamente os ícones na configuração do mapa.<br>Valores possíveis:<br>0 - Sim;<br>1 - Não.|
|label\_format|<|integer|Usar configuração avançada de rótulo.<br>Valores possíveis:<br>0 - Não;<br>1 - Sim.|
|label\_type\_host|<|integer|Exibir rótulo como rótulo de host.<br>Suportado se `label_format` estiver definido como `1`.<br>Valores possíveis:<br>0 - Rótulo;<br>1 - Endereço IP do host;<br>2 - Nome do elemento;<br>3 - Apenas status;<br>4 - Nada;<br>5 - Rótulo personalizado.|
|label\_type\_hostgroup|<|integer|Exibir rótulo como rótulo de grupo de hosts.<br>Suportado se `label_format` estiver definido como `1`.<br>Valores possíveis:<br>0 - Rótulo;<br>2 - Nome do elemento;<br>3 - Apenas status;<br>4 - Nada;<br>5 - Rótulo personalizado.|
|label\_type\_trigger|<|integer|Exibir rótulo como rótulo de trigger.<br>Suportado se `label_format` estiver definido como `1`.<br>Valores possíveis:<br>0 - Rótulo;<br>2 - Nome do elemento;<br>3 - Apenas status;<br>4 - Nada;<br>5 - Rótulo personalizado.|
|label\_type\_map|<|integer|Exibir rótulo como rótulo de mapa.<br>Suportado se `label_format` estiver definido como `1`.<br>Valores possíveis:<br>0 - Rótulo;<br>2 - Nome do elemento;<br>3 - Apenas status;<br>4 - Nada;<br>5 - Rótulo personalizado.|
|label\_type\_image|<|integer|Exibir rótulo como rótulo de imagem.<br>Suportado se `label_format` estiver definido como `1`.<br>Valores possíveis:<br>0 - Rótulo;<br>2 - Nome do elemento;<br>4 - Nada;<br>5 - Rótulo personalizado.|
|label\_string\_host|<|string|Rótulo personalizado para elementos de host.<br>Suportado se `label_type_host` estiver definido como `5`.|
|label\_string\_hostgroup|<|string|Rótulo personalizado para elementos de grupo de hosts.<br>Suportado se `label_type_hostgroup` estiver definido como `5`.|
|label\_string\_trigger|<|string|Rótulo personalizado para elementos de trigger.<br>Suportado se `label_type_trigger` estiver definido como `5`.|
|label\_string\_map|<|string|Rótulo personalizado para elementos de mapa.<br>Suportado se `label_type_map` estiver definido como `5`.|
|label\_string\_image|<|string|Rótulo personalizado para elementos de imagem.<br>Suportado se `label_type_image` estiver definido como `5`.|
|expand\_macros|<|integer|Expandir macros em rótulos na configuração do mapa.<br>Valores possíveis:<br>0 - Não;<br>1 - Sim.|
|background|<| |Elemento raiz para imagem de fundo (se houver).<br>Suportado se `imagetype` estiver definido como `2`.|
| |name|string|Nome da imagem de fundo.|
|iconmap|<| |Elemento raiz para mapeamento de ícones (se houver).|
| |name|string|Nome do mapeamento de ícones.|
|urls|<| |Elemento raiz para URLs usadas por mapas ou cada elemento do mapa.|
|<|name|string|Nome do link.|
|^|url|string|URL do link.|
|^|elementtype|integer|Tipo de item do mapa ao qual o link pertence.<br>Valores possíveis:<br>0 - Host;<br>1 - Mapa;<br>2 - Trigger;<br>3 - Grupo de hosts;<br>4 - Imagem.|
|selements|<| |Elemento raiz para [elementos do mapa](#map-selements).|
|shapes|<| |Elemento raiz para formas do mapa.|
|<|type|integer|Tipo de forma.<br>Valores possíveis:<br>0 - Retângulo;<br>1 - Elipse.|
|^|x|integer|Coordenadas X da forma em pixels.|
|^|y|integer|Coordenadas Y da forma em pixels.|
|^|width|integer|Largura da forma.|
|^|height|integer|Altura da forma.|
|^|text|string|Texto dentro da forma.|
|^|font|integer|Estilo da fonte do texto.<br>Valores possíveis:<br>0 - Georgia, serif;<br>1 - "Palatino Linotype", "Book Antiqua", Palatino, serif;<br>2 - "Times New Roman", Times, serif;<br>3 - Arial, Helvetica, sans-serif;<br>4 - "Arial Black", Gadget, sans-serif;<br>5 - "Comic Sans MS", cursive, sans-serif;<br>6 - Impact, Charcoal, sans-serif;<br>7 - "Lucida Sans Unicode", "Lucida Grande", sans-serif;<br>8 - Tahoma, Geneva, sans-serif;<br>9 - "Trebuchet MS", Helvetica, sans-serif;<br>10 - Verdana, Geneva, sans-serif;<br>11 - "Courier New", Courier, monospace;<br>12 - "Lucida Console", Monaco, monospace.|
|^|font\_size|integer|Tamanho da fonte em pixels.|
|^|font\_color|string|Cor da fonte representada em código hexadecimal.|
|^|text\_halign|integer|Alinhamento horizontal do texto.<br>Valores possíveis:<br>0 - Centro;<br>1 - Esquerda;<br>2 - Direita.|
|^|text\_valign|integer|Alinhamento vertical do texto.<br>Valores possíveis:<br>0 - Meio;<br>1 - Superior;<br>2 - Inferior.|
|^|border\_type|integer|Tipo de borda para a forma.<br>Valores possíveis:<br>0 - Nenhum;<br>1 - Linha grossa;<br>2 - Linha pontilhada;<br>3 - Linha tracejada.|
|^|border\_width|integer|Largura da borda em pixels.|
|^|border\_color|string|Cor da borda representada em código hexadecimal.|
|^|background\_color|string|Cor de fundo (preenchimento) representada em código hexadecimal.|
|^|zindex|integer|Valor para ordenação de todas as formas e linhas (z-index).|
|lines|<| |Elemento raiz para linhas do mapa.|
|<|x1|integer|Coordenadas X do ponto 1 da linha em pixels.|
|^|y1|integer|Coordenadas Y do ponto 1 da linha em pixels.|
|^|x2|integer|Coordenadas X do ponto 2 da linha em pixels.|
|^|y2|integer|Coordenadas Y do ponto 2 da linha em pixels.|
|^|line\_type|integer|Tipo de linha.<br>Valores possíveis:<br>0 - Nenhum;<br>1 - Linha grossa;<br>2 - Linha pontilhada;<br>3 - Linha tracejada.|
|^|line\_width|integer|Largura da linha em pixels.|
|^|line\_color|string|Cor da linha representada em código hexadecimal.|
|^|zindex|integer|Valor para ordenação de todas as formas e linhas (z-index).|
|links|<| |Elemento raiz para links entre elementos do mapa.|
|<|drawtype|integer|Estilo do link.<br>Valores possíveis:<br>0 - Linha;<br>2 - Linha grossa;<br>3 - Linha pontilhada;<br>4 - Linha tracejada.|
|^|color|string|Cor do link (6 símbolos, hex).|
|^|label|string|Rótulo do link.|
|^|selementid1|id|ID de um elemento a ser conectado.|
|^|selementid2|id|ID do outro elemento a ser conectado.|
|linktriggers|<| |Elemento raiz para [indicadores de status do link](#map-link-status-indicators).|

::: noteclassic
Veja também: [Objeto mapa](/manual/api/reference/map/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/0250d445-9a766d06})

[comment]: # ({9e64af52-40b8b222})
##### Elementos do mapa

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|elementtype|<|integer|Tipo de elemento do mapa.<br>Valores possíveis:<br>0 - Host;<br>1 - Mapa;<br>2 - Trigger;<br>3 - Grupo de hosts;<br>4 - Imagem.|
|elements|<| |Elemento raiz para entidades Zabbix (host, grupo de hosts, mapa, etc.) que são representadas no mapa.<br>Todas as entidades têm seu respectivo elemento (`host`, etc.; veja, por exemplo, [Formato de exportação](#export-format)).|
|label|<|string|Rótulo do ícone.|
|label\_location|<|integer|Localização do rótulo.<br>Valores possíveis:<br>-1 - Usar padrão do mapa;<br>0 - Inferior;<br>1 - Esquerda;<br>2 - Direita;<br>3 - Superior.|
|x|<|integer|Localização no eixo X.|
|y|<|integer|Localização no eixo Y.|
|elementsubtype|<|integer|Subtipo do elemento.<br>Suportado se `elementtype` for definido como `3`.<br>Valores possíveis:<br>0 - Grupo de hosts único;<br>1 - Todos os grupos de hosts.|
|areatype|<|integer|Tamanho da área.<br>Suportado se `elementtype` for definido como `1`.<br>Valores possíveis:<br>0 - Igual ao mapa inteiro;<br>1 - Tamanho personalizado.|
|width|<|integer|Largura da área.<br>Suportado se `areatype` for definido como `1`.|
|height|<|integer|Altura da área.<br>Suportado se `areatype` for definido como `1`.|
|viewtype|<|integer|Algoritmo de posicionamento da área.<br>Suportado se `elementsubtype` for definido como `1`.<br>Valores possíveis:<br>0 - Distribuir uniformemente na área.|
|use\_iconmap|<|integer|Usar mapeamento de ícone para este elemento. Relevante apenas se o mapeamento de ícone estiver ativado no nível do mapa.<br>Valores possíveis:<br>0 - Não;<br>1 - Sim.|
|selementid|<|id|ID exclusivo do registro do elemento.|
|icon\_off|<| |Elemento raiz para a imagem a ser usada quando o elemento estiver no status 'OK'.|
| |name|string|Nome exclusivo da imagem.|
|icon\_on|<| |Elemento raiz para a imagem a ser usada quando o elemento estiver no status 'Problema'.|
| |name|string|Nome exclusivo da imagem.|
|icon\_disabled|<| |Elemento raiz para a imagem a ser usada quando o elemento estiver desativado.|
| |name|string|Nome exclusivo da imagem.|
|icon\_maintenance|<| |Elemento raiz para a imagem a ser usada quando o elemento estiver em manutenção.|
| |name|string|Nome exclusivo da imagem.|
|urls|<| |Elemento raiz para URLs usadas por mapas ou por cada elemento do mapa.|
|<|name|string|Nome do link.|
|^|url|string|URL do link.|
|evaltype|<|integer|Tipo de avaliação para tags.|
|tags|<| |Elemento raiz para tags de problema (para elementos de host e grupo de hosts).<br>Se as tags forem fornecidas, apenas problemas com essas tags serão exibidos no mapa.|
|<|tag|string|Nome da tag.|
|^|value|string|Valor da tag.|
|^|operator|integer|Operador.|

::: noteclassic
Veja também: [Objeto de elemento do mapa](/manual/api/reference/map/object#map-element) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/9e64af52-40b8b222})

[comment]: # ({0f0ec9b8-d0768fc5})
##### Indicadores de status de link de mapa

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|drawtype|<|integer|Estilo do link quando o trigger está no estado 'Problema'.<br>Valores possíveis:<br>0 - Linha;<br>2 - Linha em negrito;<br>3 - Linha pontilhada;<br>4 - Linha tracejada.|
|color|<|string|Cor do link (6 símbolos, hex) quando o trigger está no estado 'Problema'.|
|trigger|<| |Elemento raiz para o trigger usado para indicar o status do link.|
|<|description|string|Nome do trigger.|
|^|expression|string|Expressão do trigger.|
|^|recovery\_expression|string|Expressão de recuperação do trigger.|

::: noteclassic
Veja também: [Objeto de trigger de link de mapa](/manual/api/reference/map/object#map-link-trigger) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/0f0ec9b8-d0768fc5})
