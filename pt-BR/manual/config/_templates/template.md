[comment]: # ({3222767b-3222767b})
# 1 Configurando um modelo

[comment]: # ({/3222767b-3222767b})

[comment]: # ({630aea00-630aea00})
#### Visão geral

A configuração de um modelo requer que você primeiro crie um modelo
definindo seus parâmetros gerais e então você adiciona entidades (itens,
gatilhos, gráficos, etc.)

[comment]: # ({/630aea00-630aea00})

[comment]: # ({2ad87477-de7b2ff6})
#### Criando um template

Para criar um template, faça o seguinte:

1. Vá para *Coleta de dados* → *Templates*.
2. Clique em *Criar template*.
3. Edite os atributos do template.

A aba **Template** contém os atributos gerais do template.

![](../../../../assets/en/manual/config/template_a.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Atributos do template:

|Parâmetro|Descrição|
|--|--------|
|*Nome do template*|Nome único do template.<br>Alfanuméricos, espaços, pontos, traços e sublinhados são permitidos.<br>Espaços à esquerda e à direita não são permitidos.|
|*Nome visível*|Se você definir este nome, ele será o visível em listas, mapas, etc.|
|*Templates*|Vincule um ou mais templates a este template. Todas as entidades (items, triggers, etc.) serão herdadas dos templates vinculados.<br>Para vincular um novo template, digite seu nome no campo *Templates* — isso exibirá uma lista suspensa de templates correspondentes. Alternativamente, clique em *Selecionar* para abrir o pop-up *Templates*, que inicialmente não mostra nenhum template. Para preencher a lista, digite o nome de um grupo de templates no campo *Grupo de templates* (e selecione um da lista sugerida) ou pressione o botão *Selecionar* ao lado do campo *Grupo de templates* para abrir um pop-up de *Grupos de templates*. Depois de escolher um grupo de templates, o pop-up *Templates* é atualizado para mostrar os templates pertencentes a esse grupo. Os templates selecionados serão vinculados quando a configuração for salva ou atualizada.<br>Para desvincular um template, use uma das duas opções no bloco *Templates*:<br>*Desvincular* - desvincula o template, mas preserva suas entidades (items, triggers, etc.);<br>*Desvincular e limpar* - desvincula o template e remove todas as suas entidades (items, triggers, etc.).|
|*Grupos de templates*|[Grupos de templates](/manual/config/templates/template_groups) aos quais o template pertence.|
|*Descrição*|Descrição do template.|
|*Fornecedor e versão*|Fornecedor e versão do template; exibido apenas ao atualizar templates existentes ([templates prontos para uso](/manual/config/templates_out_of_the_box) fornecidos pelo Zabbix, [templates importados](/manual/xml_export_import/templates#importing) ou templates modificados através da [API de Template](/manual/api/reference/template)) se a configuração do template contiver essas informações.<br>Não pode ser modificado no frontend do Zabbix.<br>Para templates prontos para uso, a versão é exibida da seguinte forma: versão principal do Zabbix, delimitador ("-"), número de revisão (aumentado a cada nova versão do template e reiniciado a cada versão principal do Zabbix). Por exemplo, 6.4-0, 6.4-5, 7.0-0, 7.0-3.|

A aba **Tags** permite definir [tags](/manual/config/tagging) em nível de template. Todos os problemas dos hosts vinculados a este template serão marcados com os valores inseridos aqui.

![](../../../../assets/en/manual/config/template_c.png){width="600"}

Macros de usuário, macros {INVENTORY.\*}, {HOST.HOST}, {HOST.NAME}, {HOST.CONN}, {HOST.DNS}, {HOST.IP}, {HOST.PORT} e {HOST.ID} são suportadas em tags.

A aba **Macros** permite definir [macros de usuário](/manual/config/macros/user_macros) em nível de template como pares nome-valor. Observe que os valores das macros podem ser mantidos como texto simples, texto secreto ou segredo do Vault. Também é possível adicionar uma descrição.

![](../../../../assets/en/manual/config/template_d1.png){width="600"}

Se você selecionar a opção *Macros herdadas e do template*, também poderá visualizar macros de templates vinculados e macros globais que o template herdará, bem como os valores que as macros serão resolvidas.

![](../../../../assets/en/manual/config/template_d2.png){width="600"}

Para maior comodidade, são fornecidos links para os respectivos templates, bem como um link para a configuração de macro global.
Também é possível editar uma macro de template vinculada ou macro global no nível do template, criando efetivamente uma cópia da macro no template.

A aba **Mapeamento de valores** permite configurar uma representação amigável dos dados do item em [mapeamentos de valores](/manual/config/items/mapping).

Botões:

|   |   |
|--|--------|
|![](../../../../assets/en/manual/config/button_add.png)|Adiciona o template. O template adicionado deve aparecer na lista.|
|![](../../../../assets/en/manual/config/button_update.png)|Atualiza as propriedades de um template existente.|
|![](../../../../assets/en/manual/config/button_clone.png)|Cria outro template com base nas propriedades do template atual. Isso **inclui** as entidades (items, triggers, etc.) herdadas de templates vinculados e diretamente anexadas ao template atual, mas **exclui** o fornecedor e a versão do template atual para que o template clonado seja distinguível do original.|
|![](../../../../assets/en/manual/config/button_delete.png)|Exclui o template; as entidades do template (items, triggers, etc.) permanecem com os hosts vinculados.|
|![](../../../../assets/en/manual/config/button_clear.png)|Exclui o template e todas as suas entidades dos hosts vinculados.|
|![](../../../../assets/en/manual/config/button_cancel.png)|Cancela a edição das propriedades do template.|

[comment]: # ({/2ad87477-de7b2ff6})

[comment]: # ({7c5cb9f2-0d973911})
#### Adicionando items, triggers, gráficos

::: noteimportant
Os items devem ser adicionados primeiro a um template.
Triggers e gráficos não podem ser adicionados sem o respectivo
item.
:::

Existem duas maneiras de adicionar items ao template:

1. Para criar novos items, siga as orientações em [Criando um item](/manual/config/items/item).

2. Para adicionar items existentes ao template:
-   Vá para *Coleta de dados > Hosts* (ou *Templates*).
-   Clique em *Items* na linha do host/template desejado.
-   Marque as caixas de seleção dos items que deseja adicionar ao template.
-   Clique em *Copiar* abaixo da lista de items.
-   Selecione o template (ou grupo de templates) para o qual os items devem ser copiados e clique em *Copiar*.<br>
Todos os items selecionados devem ser copiados para o template.

A adição de triggers e gráficos é feita de forma semelhante (a partir da lista
de triggers e gráficos, respectivamente), lembrando novamente que eles
só podem ser adicionados se os items necessários forem adicionados primeiro.

[comment]: # ({/7c5cb9f2-0d973911})

[comment]: # ({4caa2ec1-b78a3626})
#### Adicionando dashboards

Para adicionar dashboards a um template em *Coleta de dados* → *Templates*, faça o seguinte:

1. Clique em *Dashboards* na linha do template.
2. Configure um dashboard seguindo as diretrizes de [configuração de dashboards](/manual/web_interface/frontend_sections/dashboards).

::: noteimportant
Ao configurar widgets em um dashboard de template (em vez de um dashboard global), os parâmetros relacionados ao host não estão disponíveis e alguns parâmetros possuem um rótulo diferente.
Isso ocorre porque os dashboards de template exibem dados apenas do host ao qual o template está vinculado.
Por exemplo, os parâmetros *Grupos de hosts*, *Excluir grupos de hosts* e *Hosts* no widget [*Problemas*](/manual/web_interface/frontend_sections/dashboards/widgets/problems) não estão disponíveis,
o parâmetro *Grupos de hosts* no widget [*Disponibilidade do host*](/manual/web_interface/frontend_sections/dashboards/widgets/host_availability) não está disponível, e o parâmetro *Exibir hosts em manutenção* é renomeado para *Exibir dados em manutenção*, etc.
Para mais informações sobre a disponibilidade de parâmetros em widgets de dashboard de template, consulte os parâmetros específicos de cada [widget de dashboard](/manual/web_interface/frontend_sections/dashboards/widgets).
:::

::: notetip
Para detalhes sobre como acessar dashboards de host que são criados a partir de dashboards de template,
consulte a seção [dashboards de host](/manual/web_interface/frontend_sections/monitoring/hosts/dashboards#access).
:::

[comment]: # ({/4caa2ec1-b78a3626})

[comment]: # ({513e93e5-513e93e5})
#### Configurando regras de descoberta de baixo nível

Consulte a [descoberta de baixo nível](/manual/discovery/low_level_discovery)
seção do manual.

[comment]: # ({/513e93e5-513e93e5})

[comment]: # ({bc7c835f-e3935a9d})
#### Adicionando cenários web

Para adicionar cenários web a um template em *Coleta de dados* → *Templates*, faça o seguinte:

1. Clique em *Web* na linha do template.
2. Configure um cenário web seguindo o método usual de [configuração de cenários web](/manual/web_monitoring#configuring_a_web_scenario).

[comment]: # ({/bc7c835f-e3935a9d})


