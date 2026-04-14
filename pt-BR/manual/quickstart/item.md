[comment]: # ({8cf8bd5f-8cf8bd5f})
# 3 Novo item

[comment]: # ({/8cf8bd5f-8cf8bd5f})

[comment]: # ({73502ab6-73502ab6})
#### Visão geral

Nesta seção, você aprenderá como configurar um item.

Itens são a base da coleta de dados no Zabbix. Sem os itens, não há
dados - porque apenas um item define uma métrica ou que tipo de dado
coletar de um host.

[comment]: # ({/73502ab6-73502ab6})

[comment]: # ({58ff4798-8cca3d66})
#### Adicionando um item

Todos os itens são agrupados em torno de hosts.
Por isso, para configurar um item de exemplo, vá para *Coleta de dados → Hosts* e encontre o "Novo host" que você criou.

Clique no link *Itens* na linha do "Novo host" e, em seguida, clique em
*Criar item*.
Isso apresentará um formulário de configuração de item.

![](../../../assets/en/manual/quickstart/new_item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Para nosso item de exemplo, as informações essenciais a serem inseridas são:

***Nome***

-   Digite *Carga da CPU* como valor. Este será o nome do item exibido
    em listas e outros locais.

***Chave***

-   Digite manualmente *system.cpu.load* como valor. Este é o nome técnico
    de um item que identifica o tipo de informação que será
    coletada. Esta chave em particular é apenas uma das [chaves
    predefinidas](/manual/config/items/itemtypes/zabbix_agent) que vêm com
    o agent Zabbix.

***Tipo de informação***

-   Este atributo define o formato dos dados esperados. Para a
    chave *system.cpu.load*, este campo será definido automaticamente como
    *Numérico (float)*.

::: noteclassic
Você também pode querer reduzir o número de dias que o [histórico do
item](/manual/config/items/history_and_trends) será mantido, para 7 ou
14. Esta é uma boa prática para aliviar o banco de dados de manter muitos
valores históricos.
:::

[Outras opções](/manual/config/items/item#configuration) serão adequadas
com seus valores padrão por enquanto.

Quando terminar, clique em *Adicionar*. O novo item deve aparecer na lista de itens e você verá uma mensagem de sucesso.

![](../../../assets/en/manual/quickstart/item_created.png)

[comment]: # ({/58ff4798-8cca3d66})

[comment]: # ({f87a709b-c33e07f1})
#### Visualizando dados

Com um item definido, você pode estar curioso para saber se ele está realmente coletando dados. Para isso, vá em *Monitoramento → Últimos dados*, selecione 'Novo host' no filtro e clique em *Aplicar*.

![](../../../assets/en/manual/quickstart/latest_data.png){width="600"}

Dito isso, pode levar até 60 segundos para que os primeiros dados cheguem. Esse é, por padrão, o intervalo em que o server lê as alterações de configuração e coleta novos itens para executar.

Se você não vir nenhum valor na coluna 'Alteração', talvez apenas um valor tenha sido recebido até agora. Aguarde 30 segundos para que outro valor chegue.

Se você não vir informações sobre o item como na captura de tela, certifique-se de que:

-   você preencheu os campos 'Chave' e 'Tipo de informação' do item exatamente como na captura de tela;
-   tanto o agent quanto o server estão em execução;
-   o status do host está como 'Monitorado' e seu ícone de disponibilidade está verde;
-   o host selecionado no filtro de host está correto;
-   o item está habilitado.

[comment]: # ({/f87a709b-c33e07f1})

[comment]: # ({7e0cbbcd-7e0cbbcd})
##### Gráficos

Com o item funcionando por um tempo, deve ser tempo de visualizar alguma
coisa visual. [Gráficos simples](/manual/config/visualization/graphs/simple) estão
disponíveis para qualquer item numérico monitorado sem qualquer configuração
adicional. Estes gráficos são gerados em tempo de execução.

Para visualizar o gráfico, vá até *Monitoramento → Últimos dados* e clique no link
'Gráfico' próximo ao item.

![](../../../assets/en/manual/quickstart/simple_graph.png){width="600"}

[comment]: # ({/7e0cbbcd-7e0cbbcd})
