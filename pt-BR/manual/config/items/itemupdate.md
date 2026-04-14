[comment]: # ({910256af-109e2be5})
# 7 Atualização em massa

[comment]: # ({/910256af-109e2be5})

[comment]: # ({7958bf1e-7958bf1e})
#### Visão geral

Algumas vezes você precisa alterar um atributo em um grande número de
itens de uma só vez. Ao invés de alterar item a item, você pode utilizar
o recurso de atualização em massa para fazer esta tarefa.

[comment]: # ({/7958bf1e-7958bf1e})

[comment]: # ({3aa9f1b9-69655416})
#### Usando atualização em massa

Para atualizar em massa alguns items, faça o seguinte:

-   Marque as caixas de seleção dos items a serem atualizados na lista
-   Clique em *Atualizar em massa* abaixo da lista
-   Navegue até a aba com os atributos necessários (*Item*, *Tags* ou
    *Pré-processamento*)
-   Marque as caixas de seleção dos atributos a serem atualizados
-   Insira novos valores para os atributos

![](../../../../assets/en/manual/config/items/item_mass.png)

![](../../../../assets/en/manual/config/items/item_mass_b.png)

A opção *Tags* permite:

-   *Adicionar* - adicionar as tags especificadas aos items (tags com o mesmo nome,
    mas valores diferentes não são consideradas 'duplicadas' e podem ser
    adicionadas ao mesmo item).
-   *Substituir* - remover as tags especificadas e adicionar tags com novos valores
-   *Remover* - remover as tags especificadas dos items

Macros de usuário, macros {INVENTORY.\*}, {HOST.HOST}, {HOST.NAME},
{HOST.CONN}, {HOST.DNS}, {HOST.IP}, {HOST.PORT} e {HOST.ID} são
suportadas em tags.

![](../../../../assets/en/manual/config/items/item_mass_c.png)

Marque a caixa ao lado de *Etapas de pré-processamento* para ativar a atualização em massa para etapas de pré-processamento.

A atualização em massa de *Pré-processamento* permite:

-   *Substituir* - substituir as etapas de pré-processamento existentes nos items pelas etapas de pré-processamento especificadas abaixo
-   *Remover todas* - remover todas as etapas de pré-processamento dos items

Quando terminar, clique em *Atualizar*.

[comment]: # ({/3aa9f1b9-69655416})
