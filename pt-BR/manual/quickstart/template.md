[comment]: # ({ffc9e78e-ffc9e78e})
# 6 Novo modelo (template)

[comment]: # ({/ffc9e78e-ffc9e78e})

[comment]: # ({3bb3ba5d-3bb3ba5d})
#### Visão geral

Nesta seção você aprenderá como configurar um modelo.

Previamente nós aprendemos como configurar um item, um gatilho e como
receber uma notificação de problema para o host.

Enquanto todas estas etapas oferecem uma boa flexibilidade por si mesmas,
pode parecer como um monte de etapas a serem tomadas se necessário para, 
digamos, mil hosts. Alguma automação seria uma mão na roda.

Aqui é onde os modelos vêm nos socorrer. Modelos permitem agrupar itens,
gatilhos e outras entidades úteis de forma que possam ser reutilizados
continuamente pela aplicação aos hosts em uma única etapa.

Quando um modelo é associado a um host, o host herda todas as entidades do
modelo. Então, basicamente um monte de verificações podem ser aplicadas
muito rapidamente.

[comment]: # ({/3bb3ba5d-3bb3ba5d})

[comment]: # ({0777c338-f182767e})
#### Adicionando template

Para começar a trabalhar com templates, primeiro devemos criar um.
Para isso, em *Coleta de dados* → *Templates*, clique em *Criar template*.
Isso apresentará um formulário de configuração de template.

![](../../../assets/en/manual/quickstart/new_template.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os parâmetros obrigatórios a serem preenchidos são:

***Nome do template***

-   Insira um nome para o template. São permitidos caracteres alfanuméricos, espaços e sublinhados.

***Grupos de template***

-   Selecione um ou mais grupos clicando no botão *Selecionar*. O template deve pertencer a um grupo.

::: noteclassic
As permissões de acesso aos grupos de template são atribuídas na configuração do [grupo de usuários](/manual/quickstart/login#adding-permissions) na aba **Permissões de template**, da mesma forma que as permissões de host. Todas as permissões de acesso são atribuídas a grupos, não a templates individuais, por isso é obrigatório incluir o template em pelo menos um grupo.
:::


Quando terminar, clique em *Adicionar*. Seu novo template deve estar visível na lista de templates.
Você também pode usar o [filtro](/manual/web_interface/frontend_sections/data_collection/templates#using-filter) para encontrar seu template.

![](../../../assets/en/manual/quickstart/template_list.png){width="600"}

Como você pode ver, o template está lá, mas não contém nada - nenhum item, trigger ou outra entidade.

[comment]: # ({/0777c338-f182767e})

[comment]: # ({4768f9e1-ad341c27})
#### Adicionando item ao template

Para adicionar um item ao template, vá para a lista de itens do 'Novo host'. Em
*Coleta de dados → Hosts* clique em *Itens* ao lado de 'Novo host'.

Então:

-   Marque a caixa de seleção do item 'CPU Load' na lista.
-   Clique em *Copiar* abaixo da lista.
-   Selecione o template para o qual deseja copiar o item.

![](../../../assets/en/manual/quickstart/copy_to_template.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

-   Clique em *Copiar*.

Se você for agora em *Coleta de dados* → *Templates*, o 'Novo template' deve ter
um novo item nele.

Vamos parar em apenas um item por enquanto, mas da mesma forma você pode adicionar quaisquer
outros itens, triggers ou outras entidades ao template até que seja um
conjunto razoavelmente completo de entidades para o propósito desejado (monitoramento de SO,
monitoramento de uma única aplicação).

[comment]: # ({/4768f9e1-ad341c27})

[comment]: # ({2a4eb109-230cf552})
#### Vinculando template ao host

Com um template pronto, basta adicioná-lo a um host. Para isso, vá em
*Coleta de dados → Hosts*, clique em 'Novo host' para abrir o formulário de propriedades e localize o campo **Templates**.

Comece a digitar *Novo template* no campo *Templates*. O nome do template que criamos deve aparecer na lista suspensa. Role para baixo para selecionar. Veja que ele aparece no campo *Templates*.

![](../../../assets/en/manual/quickstart/link_template.png)

Clique em *Atualizar* no formulário para salvar as alterações. O template agora está
adicionado ao host, com todas as entidades que ele possui.

Dessa forma, ele pode ser aplicado a qualquer outro host também. Quaisquer alterações nos items, triggers e outras entidades no nível do template serão propagadas para os hosts aos quais o template está vinculado.

[comment]: # ({/2a4eb109-230cf552})

[comment]: # ({c7f1a5c4-c7f1a5c4})
##### Associando modelos pré-definidos aos hosts

Como você deve ter notado, o Zabbix vem com um conjunto de modelo pré-definidos
para vários SOs, dispositivos e aplicações. Para começar com o monitoramento de
forma muito rápida, você pode associar o modelo apropriado a um host, mas cuide
que estes modelos precisam estar bem ajustados para o seu ambiente. Algumas
verificações podem não ser necessárias, e intervalos de sondagem (polling) podem
ser frequentes demais.

Mais informações sobre [modelos](/manual/config/templates) estão disponíveis.

[comment]: # ({/c7f1a5c4-c7f1a5c4})
