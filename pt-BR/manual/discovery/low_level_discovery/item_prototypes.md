[comment]: # ({e425feaf-806f98ad})
# 1 Protótipos de item

Uma vez que uma [regra é criada](/manual/discovery/low_level_discovery#configuring-low-level-discovery), vá para os itens dessa regra e pressione "Criar protótipo de item" para criar um protótipo de item.

Observe como a macro {\#FSNAME} é usada onde um nome de sistema de arquivos é necessário.
O uso de uma macro de descoberta de baixo nível é obrigatório na chave do item para garantir que a descoberta seja processada corretamente.
Quando a regra de descoberta for processada, essa macro será substituída pelo sistema de arquivos descoberto.

![](../../../../assets/pt/manual/discovery/low_level_discovery/item_prototype_fs.png){width="600"}

::: noteclassic
Quando os parâmetros da [chave do item](/manual/config/items/item/key) não são usados, coloque a macro LLD dentro dos colchetes da chave do item `[...]` (por exemplo, `v_[{#MACRO}]`).
:::

[Macros](/manual/config/macros/lld_macros) de descoberta de baixo nível e [macros](/manual/appendix/macros/supported_by_location_user) de usuário são suportadas na configuração do protótipo de item e nos [parâmetros](/manual/config/items/item#item_value_preprocessing) de pré-processamento do valor do item. Observe que, quando usadas em intervalos de atualização, uma única macro deve preencher todo o campo.
Múltiplas macros em um campo ou macros misturadas com texto não são suportadas.

::: noteclassic
O escape específico para o contexto de macros de descoberta de baixo nível é realizado para uso seguro em parâmetros de pré-processamento de expressões regulares e XPath.
:::

Atributos específicos para protótipos de item:

|Parâmetro|Descrição|
|--|--------|
|*Criar habilitado*|Se marcado, o item será adicionado em estado habilitado.<br>Se desmarcado, o item será adicionado a uma entidade descoberta, mas em estado desabilitado.|
|*Descobrir*|Se marcado (padrão), o item será adicionado a uma entidade descoberta.<br>Se desmarcado, o item não será adicionado a uma entidade descoberta, a menos que essa configuração seja [substituída](/manual/discovery/low_level_discovery#override) na regra de descoberta.|

Podemos criar vários protótipos de item para cada métrica de sistema de arquivos que nos interessa:

![](../../../../assets/pt/manual/discovery/low_level_discovery/item_prototypes_fs.png)

Clique no ícone de três pontos para abrir o menu para o protótipo de item específico com estas opções:

- *Criar protótipo de trigger* - criar um protótipo de trigger com base neste protótipo de item
- *Protótipos de trigger* - clique para ver uma lista com links para protótipos de trigger já configurados deste protótipo de item
- *Criar item dependente* - criar um item dependente para este protótipo de item

A opção de *[Atualização em massa](/manual/config/items/itemupdate#using_mass_update)* está disponível se você quiser atualizar as propriedades de vários protótipos de item de uma só vez.

[comment]: # ({/e425feaf-806f98ad})
