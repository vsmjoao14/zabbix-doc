[comment]: # ({02a3a9ac-02a3a9ac})
# 15 Items dependentes

[comment]: # ({/02a3a9ac-02a3a9ac})

[comment]: # ({8893505b-4eb72974})
#### Visão geral

Existem situações em que um item coleta várias métricas ao mesmo tempo ou até faz mais sentido coletar métricas relacionadas simultaneamente, por exemplo:

-   Utilização da CPU de núcleos individuais
-   Tráfego de rede de entrada/saída/total

Para permitir a coleta em massa de métricas e o uso simultâneo em vários itens relacionados, o Zabbix suporta itens dependentes. Itens dependentes dependem do item mestre que coleta seus dados simultaneamente, em uma única consulta. Um novo valor para o item mestre preenche automaticamente os valores dos itens dependentes. Itens dependentes não podem ter um intervalo de atualização diferente do item mestre.

As opções de pré-processamento do Zabbix podem ser usadas para extrair a parte necessária para o item dependente a partir dos dados do item mestre.

O pré-processamento é gerenciado por um processo `preprocessing manager`, juntamente com threads de trabalho que executam as etapas de pré-processamento. Todos os valores com pré-processamento (antes do Zabbix 7.0.17, todos os valores), recebidos de diferentes coletores de dados, passam pelo preprocessing manager antes de serem adicionados ao cache de histórico. A comunicação IPC baseada em socket é usada entre os coletores de dados (pollers, trappers, etc) e o processo de pré-processamento.

O Zabbix server ou o Zabbix proxy (se o host for monitorado por proxy) executam as etapas de pré-processamento e processam os itens dependentes.

Itens de qualquer tipo, até mesmo itens dependentes, podem ser definidos como itens mestres. Níveis adicionais de itens dependentes podem ser usados para extrair partes menores do valor de um item dependente existente.

[comment]: # ({/8893505b-4eb72974})

[comment]: # ({3e1d96f5-3e1d96f5})
##### Limitações

-   Apenas dependências do mesmo host (template) são permitidas
-   Um protótipo de item pode depender de outro protótipo de item ou de um item regular do mesmo host
-   A contagem máxima de itens dependentes para um item mestre é limitada a 29999 (independentemente do número de níveis de dependência)
-   Máximo de 3 níveis de dependência permitidos
-   O item dependente em um host com item mestre de um template não será exportado para XML

[comment]: # ({/3e1d96f5-3e1d96f5})

[comment]: # ({57c4a4d3-3f705816})
#### Configuração de item

Um item dependente depende de seu item mestre para obter dados. É por isso que o **item mestre** deve ser configurado (ou existir) primeiro:

-   Vá para: *Coleta de dados* → *Hosts*
-   Clique em *Itens* na linha do host
-   Clique em *Criar item*
-   Insira os parâmetros do item no formulário

![](../../../../../assets/pt/manual/config/items/itemtypes/master_item.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Clique em *Adicionar* para salvar o item mestre.

Em seguida, você pode configurar um **item dependente**.

![](../../../../../assets/pt/manual/config/items/itemtypes/dependent_item.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os campos que exigem informações específicas para itens dependentes são:

|   |   |
|--|--------|
|*Tipo*|Selecione **Item dependente** aqui.|
|*Chave*|Insira uma chave que será usada para reconhecer o item.|
|*Item mestre*|Selecione o item mestre. O valor do item mestre será usado para preencher o valor do item dependente.|
|*Tipo de informação*|Selecione o tipo de informação que corresponderá ao formato dos dados que serão armazenados.|

Você pode usar o [pré-processamento do valor do item](/manual/config/items/item#item_value_preprocessing) para extrair a parte necessária do valor do item mestre.

![](../../../../../assets/pt/manual/config/items/itemtypes/dependent_item_preprocessing.png){width="600"}

Sem pré-processamento, o valor do item dependente será exatamente o mesmo que o valor do item mestre.

Clique em *Adicionar* para salvar o item dependente.

Um atalho para criar um item dependente mais rapidamente pode ser acessado clicando no botão ![](../../../../../assets/pt/manual/config/items/itemtypes/dependent_item_button.png) na lista de itens e selecionando *Criar item dependente*.

![](../../../../../assets/pt/manual/config/items/itemtypes/dependent_item_menu.png){width="350"}

[comment]: # ({/57c4a4d3-3f705816})

[comment]: # ({8323a97a-8323a97a})
##### Exibição

Na lista de items, os items dependentes são exibidos com o nome do item mestre como prefixo.

![](../../../../../assets/en/manual/config/items/itemtypes/dependent_items.png){width="600"}

Se um item mestre for excluído, todos os seus items dependentes também serão excluídos.

[comment]: # ({/8323a97a-8323a97a})
