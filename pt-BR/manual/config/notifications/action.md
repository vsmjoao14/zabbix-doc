[comment]: # ({526f6fc0-526f6fc0})
# 2 Ações

[comment]: # ({/526f6fc0-526f6fc0})

[comment]: # ({105f1e96-b19d9072})
#### Visão geral

Se você deseja que algumas operações ocorram como resultado de eventos (por exemplo, notificações enviadas), é necessário configurar ações.

As ações podem ser definidas em resposta a eventos de todos os tipos suportados:

-   Ações de trigger - para eventos quando o status do trigger muda de *OK* para *PROBLEM* e vice-versa
-   Ações de serviço - para eventos quando o status do serviço muda de *OK* para *PROBLEM* e vice-versa
-   Ações de descoberta - para eventos quando ocorre a descoberta de rede
-   Ações de autorregistro - para eventos quando novos agents ativos se autorregistram (ou quando a metadata do host muda para os já registrados)
-   Ações internas - para eventos quando os items se tornam não suportados ou triggers entram em estado desconhecido

As principais diferenças das ações de serviço são:

-   O acesso do usuário às ações de serviço depende dos direitos de acesso aos serviços concedidos pela [função](/manual/web_interface/frontend_sections/users/user_roles) do usuário
-   As ações de serviço suportam um conjunto diferente de [condições](/manual/config/notifications/action/conditions#service-actions)

[comment]: # ({/105f1e96-b19d9072})

[comment]: # ({400d080e-cf7fda79})
#### Configurando uma ação

Para configurar uma ação, faça o seguinte:

-   Vá para *Alertas* > *Ações* e selecione o tipo de ação necessário no submenu (você pode alternar para outro tipo depois, usando o menu suspenso do título).
-   Clique em *Criar ação*.
-   Nomeie a ação.
-   Escolha as [condições](/manual/config/notifications/action/conditions) sob as quais as operações serão executadas.
-   Escolha as [operações](/manual/config/notifications/action/operation) a serem realizadas.

Atributos gerais da ação:

![](../../../../assets/en/manual/config/notifications/action.png)

Todos os campos obrigatórios são marcados com um asterisco vermelho.

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome único da ação.|
|*Tipo de cálculo*|Selecione a [opção](/manual/config/notifications/action/conditions#type_of_calculation) de avaliação para as condições da ação (com mais de uma condição):<br>**E** - todas as condições devem ser atendidas.<br>**Ou** - basta que uma condição seja atendida.<br>**E/Ou** - combinação dos dois: E com tipos de condição diferentes e Ou com o mesmo tipo de condição.<br>**Expressão personalizada** - uma fórmula de cálculo definida pelo usuário para avaliar as condições da ação.|
|*Condições*|Lista de condições da ação.<br>Clique em *Adicionar* para adicionar uma nova [condição](/manual/config/notifications/action/conditions).<br>Se nenhuma condição for configurada, a ação será executada para cada evento que corresponda ao [tipo de ação](#overview) que está sendo configurado.|
|*Habilitada*|Marque a caixa de seleção para habilitar a ação. Caso contrário, ela será desabilitada.|

[comment]: # ({/400d080e-cf7fda79})
