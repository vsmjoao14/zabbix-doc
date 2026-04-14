[comment]: # ({56bf7160-56bf7160})
# 4 Webhook

[comment]: # ({/56bf7160-56bf7160})

[comment]: # ({02b4d443-6584b266})
#### Visão geral

O tipo de mídia webhook é útil para fazer chamadas HTTP usando código JavaScript personalizado para integração direta com software externo, como sistemas de helpdesk, chats ou mensageiros.
Você pode optar por importar uma integração fornecida pelo Zabbix ou criar uma integração personalizada do zero.

[comment]: # ({/02b4d443-6584b266})

[comment]: # ({363b8176-27a06b1f})
#### Integrações

As seguintes integrações estão disponíveis, permitindo o uso de tipos de mídia webhook predefinidos para enviar notificações do Zabbix para:

-   [brevis.one](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/brevis.one/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Discord](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/discord/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Event-Driven Ansible](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/event_driven_ansible/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Express.ms messenger](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/express.ms/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [GitHub](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/github/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [GLPI](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/glpi/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [IBM Maximo Service Request](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/maximo_service_request/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [iLert](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/ilert/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [iTop](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/itop/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Jira](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Jira Service Management](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira_service_management/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [ManageEngine ServiceDesk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/manageengine_servicedesk/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Mantis Bug Tracker](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/mantisbt/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Mattermost](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/mattermost/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MS Teams](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/msteams/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MS Teams Workflows](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/msteams-workflow?at=refs%2Fheads%2Frelease%2F7.0)
-   [LINE](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/line/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Opsgenie](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/opsgenie/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [OTRS CE](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/otrs_ce/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PagerDuty](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/pagerduty/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Pushover](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/pushover/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Redmine](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/redmine/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Rocket.Chat](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/rocketchat/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [ServiceNow](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/servicenow/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [SIGNL4](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/signl4/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Slack](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/slack/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [SolarWinds](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/solarwinds/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [SysAid](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/sysaid/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Telegram](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/telegram/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [TOPdesk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/topdesk/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [VictorOps](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/victorops/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Zammad](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/zammad/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Zendesk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/zendesk/README.md?at=refs%2Fheads%2Frelease%2F7.0)

::: notetip
Além dos serviços listados aqui, o Zabbix pode ser integrado ao **Spiceworks** (nenhum webhook é necessário).
Para converter notificações do Zabbix em tickets do Spiceworks, crie um [tipo de mídia de e-mail](/manual/config/notifications/media/email) e insira o endereço de e-mail do helpdesk do Spiceworks (por exemplo, help\@zabbix.on.spiceworks.com) nas configurações de perfil de um usuário Zabbix designado.
:::

[comment]: # ({/363b8176-27a06b1f})

[comment]: # ({6b219e83-d84f1038})
#### Configuração

Para começar a usar uma integração de webhook:

1.  Localize o arquivo .yaml necessário no diretório `templates/media` da versão do Zabbix baixada ou faça o download a partir do [repositório git do Zabbix](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media?at=refs%2Fheads%2Frelease%2F7.0).
2.  [Importe](/manual/xml_export_import/media#importing) o arquivo para sua instalação do Zabbix.
O webhook aparecerá na lista de tipos de mídia.
3.  Configure o webhook de acordo com as instruções no arquivo *Readme.md* (você pode clicar no nome do webhook acima para acessar rapidamente o *Readme.md*).

Para criar um webhook personalizado do zero:

1.  Vá para *Alertas > Tipos de mídia*.
2.  Clique em *Criar tipo de mídia*.

A aba **Tipo de mídia** contém vários atributos específicos para este tipo de mídia:

![](../../../../../assets/en/manual/config/notifications/media/media_webhook_express.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os seguintes parâmetros são específicos para o tipo de mídia webhook:

|Parâmetro|Descrição|
|--|--------|
|*Parâmetros*|Especifique as variáveis do webhook como pares de atributo e valor.<br>Para webhooks pré-configurados, a lista de parâmetros varia dependendo do serviço. Verifique o arquivo *Readme.md* do webhook para a descrição dos parâmetros.<br>Para novos webhooks, várias variáveis comuns são incluídas por padrão (URL:<vazio>, HTTPProxy:<vazio>, To:{ALERT.SENDTO}, Subject:{ALERT.SUBJECT}, Message:{ALERT.MESSAGE}), fique à vontade para mantê-las ou removê-las.<br><br>Os parâmetros do webhook suportam [macros de usuário](/manual/appendix/macros/supported_by_location_user), todas as [macros](/manual/appendix/macros/supported_by_location) que são suportadas em notificações de problemas e, adicionalmente, as macros {ALERT.SENDTO}, {ALERT.SUBJECT} e {ALERT.MESSAGE}.<br><br>Se você especificar um proxy HTTP, o campo suporta a mesma funcionalidade que no campo de configuração do item [HTTP proxy](/manual/config/items/itemtypes/http#configuration). A string do proxy pode ser prefixada com `[scheme]://` para especificar qual tipo de proxy é usado (por exemplo, https, socks4, socks5; veja a [documentação](https://curl.haxx.se/libcurl/c/CURLOPT_PROXY.html)).|
|*Script*|Insira o código JavaScript no editor modal que abre ao clicar no campo de parâmetro ou no ícone de lápis ao lado dele. Este código executará a operação do webhook.<br>O script é um código de função que aceita pares de parâmetro - valor. Os valores devem ser convertidos em objetos JSON usando o método JSON.parse(), por exemplo: `var params = JSON.parse(value);`.<br><br>O código tem acesso a todos os parâmetros, pode executar requisições HTTP GET, POST, PUT e DELETE, suportar métodos adicionais como CONNECT, PATCH, HEAD, OPTIONS e TRACE, e tem controle sobre os cabeçalhos HTTP e o corpo da requisição.<br>O script deve conter um operador return, caso contrário não será válido. Ele pode retornar o status OK junto com uma lista opcional de tags e valores de tags (veja a opção *Processar tags*) ou uma string de erro.<br><br>Observe que o script é executado apenas após um alerta ser criado. Se o script estiver configurado para retornar e processar tags, essas tags não serão resolvidas nas macros {EVENT.TAGS} e {EVENT.RECOVERY.TAGS} na mensagem inicial do problema e nas mensagens de recuperação porque o script ainda não teve tempo de ser executado.<br>*Nota*: Usar variáveis locais (por exemplo, `var local = 1`) em vez de globais (por exemplo, `global = 1`) é recomendado para garantir que cada script opere em seus próprios dados e evitar colisões entre chamadas simultâneas (veja [problemas conhecidos](/manual/installation/known_issues#preprocessing--global-variables-are-unsafe)).<br><br>Veja também: [Diretrizes de desenvolvimento de webhook](https://www.zabbix.com/documentation/guidelines/en/webhooks), [Exemplos de scripts de webhook](/manual/config/notifications/media/webhook/webhook_examples), [Objetos JavaScript adicionais](/manual/config/items/preprocessing/javascript/javascript_objects).<br>|
|*Timeout*|Tempo limite de execução do JavaScript (1-60s, padrão 30s).<br>Sufixos de tempo são suportados, por exemplo, 30s, 1m.|
|*Processar tags*|Marque a caixa de seleção para processar os valores das propriedades JSON retornadas como tags. Essas tags são adicionadas a quaisquer tags de problema existentes.<br>Observe que ao usar [tags de webhook](https://www.zabbix.com/documentation/guidelines/en/webhooks#webhook-tags), o webhook deve retornar um objeto JSON contendo pelo menos um objeto tags vazio: `var result = {tags: {}};`<br>Exemplos de tags que podem ser retornadas: *jira-id:prod-1234*, *responsible:John Smith*, *processed:<sem valor>*|
|*Incluir entrada no menu de eventos*|Marque a caixa de seleção para incluir uma entrada no [menu de eventos](/manual/web_interface/menu/event_menu) vinculando a um ticket externo criado.<br>Uma entrada será incluída para cada webhook que estiver habilitado e tiver esta caixa marcada. Observe que se os parâmetros *Nome da entrada do menu* e *URL da entrada do menu* contiverem quaisquer macros [{EVENT.TAGS.<tag name>}](/manual/appendix/macros/supported_by_location#events), uma entrada será incluída apenas se essas macros puderem ser resolvidas (ou seja, o evento tiver essas tags definidas).<br>Se marcado, o webhook não deve ser usado para enviar notificações para diferentes usuários (considere criar um [usuário dedicado](/manual/config/notifications/media/webhook#user_media) em vez disso) e não deve ser usado em várias ações de alerta [para um único evento de problema](/manual/config/notifications/media/webhook#configuring-alert-actions).|
|*Nome da entrada do menu*|Especifique o nome da entrada do menu.<br>A macro [{EVENT.TAGS.<tag name>}](/manual/appendix/macros/supported_by_location#events) é suportada.<br>Este campo só é obrigatório se *Incluir entrada no menu de eventos* estiver marcado.|
|*URL da entrada do menu*|Especifique a URL subjacente da entrada do menu.<br>A macro [{EVENT.TAGS.<tag name>}](/manual/appendix/macros/supported_by_location#events) é suportada.<br>Este campo só é obrigatório se *Incluir entrada no menu de eventos* estiver marcado.|

Veja [parâmetros comuns de tipo de mídia](/manual/config/notifications/media#common_parameters) para detalhes sobre como configurar mensagens padrão e opções de processamento de alertas.

::: notewarning
Mesmo que um webhook não use mensagens padrão, os modelos de mensagem para os tipos de operação usados por este webhook ainda devem ser definidos.
:::

[comment]: # ({/6b219e83-d84f1038})

[comment]: # ({f9688d90-e5e73ea8})
#### Testando

Para testar um tipo de mídia webhook configurado:

1.  Localize o webhook relevante na [lista](/manual/config/notifications/media#overview) de tipos de mídia.
2.  Clique em *Testar* na última coluna da lista (uma janela de teste será aberta).
3.  Edite os valores dos parâmetros do webhook conforme necessário.
Substitua as macros por valores de exemplo; caso contrário, as macros não serão resolvidas e o teste falhará.
4.  Clique em *Testar*.

Substituir ou excluir valores na janela de teste afeta apenas o procedimento de teste, os valores reais dos atributos do webhook permanecerão inalterados.

![](../../../../../assets/en/manual/config/webhook_test1.png){width="600"}

Para visualizar as entradas de log do teste do tipo de mídia sem sair da janela de teste, clique em *Abrir log* (uma nova janela pop-up será aberta).

![](../../../../../assets/en/manual/config/mediatype_test2.png){width="600"}

[comment]: # ({/f9688d90-e5e73ea8})

[comment]: # ({817ae9ce-b2974109})
**Se o teste do webhook for bem-sucedido:**

-   A mensagem *"Teste do tipo de mídia bem-sucedido."* é exibida.
-   A resposta do servidor aparece no campo cinza *Resposta*.
-   O tipo de resposta (JSON ou String) é especificado abaixo do campo *Resposta*.

[comment]: # ({/817ae9ce-b2974109})

[comment]: # ({d11e9918-abfbc807})
**Se o teste do webhook falhar:**

-   A mensagem *"Media type test failed."* é exibida, seguida por detalhes adicionais da falha.

[comment]: # ({/d11e9918-abfbc807})

[comment]: # ({9407b5d8-6eeec89a})
#### Mídia do usuário

Depois que o tipo de mídia for configurado, vá para a seção *Usuários > Usuários* e atribua a mídia webhook a um usuário existente ou crie um novo usuário para representar o webhook.
As etapas para configurar a mídia do usuário para um usuário existente, sendo comuns para todos os tipos de mídia, estão descritas na página [Tipos de mídia](/manual/config/notifications/media#user_media).

Se um webhook usar tags para armazenar o ID do ticket\\mensagem, evite atribuir o mesmo webhook como mídia para diferentes usuários, pois isso pode causar erros no webhook (aplica-se à maioria dos webhooks que utilizam a opção *Incluir entrada de menu de evento*).
Nesse caso, a melhor prática é criar um usuário dedicado para representar o webhook:

1.  Após configurar o tipo de mídia webhook, vá para a seção *Usuários > Usuários* e crie um usuário Zabbix dedicado para representar o webhook - por exemplo, com o nome de usuário *Slack* para o webhook do Slack.
Todas as configurações, exceto a mídia, podem ser deixadas como padrão, pois esse usuário não fará login no Zabbix.
2.  No perfil do usuário, vá até a guia *Mídia* e [adicione um webhook](/manual/config/notifications/media#user_media) com as informações de contato necessárias.
Se o webhook não usar um campo *Enviar para*, insira qualquer combinação de caracteres suportados para contornar os requisitos de validação.
3.  Conceda a esse usuário pelo menos permissões de leitura [permissões](/manual/config/users_and_usergroups/permissions#permissions_to_host_groups) para todos os hosts para os quais ele deve enviar os alertas.

Ao configurar a ação de alerta, adicione esse usuário no campo *Enviar para usuários* nos Detalhes da operação - isso informará ao Zabbix para usar o webhook para notificações dessa ação.

[comment]: # ({/9407b5d8-6eeec89a})

[comment]: # ({1b5d3274-ac89791d})
#### Configurando ações de alerta

As ações determinam quais notificações devem ser enviadas via webhook.
Os passos para [configurar ações](/manual/config/notifications/action) envolvendo webhooks são os mesmos que para todos os outros tipos de mídia, com estas exceções:

-   Se um webhook usa [tags de webhook](https://www.zabbix.com/documentation/guidelines/en/webhooks#webhook-tags) para armazenar o ID do ticket\\mensagem e lidar com operações de atualização\\resolução, evite usar o mesmo webhook em várias ações de alerta para um único evento de problema.
Se {EVENT.TAGS.<tag name>} existir e for atualizada no webhook, seu valor resultante será indefinido.
Para evitar isso, use um novo nome de tag no webhook para armazenar valores atualizados.
Isso se aplica aos webhooks Jira, Jira Service Desk, Mattermost, Opsgenie, OTRS, Redmine, ServiceNow, Slack, Zammad e Zendesk fornecidos pelo Zabbix e à maioria dos webhooks que utilizam a opção *Incluir entrada de menu de evento*.
Observe, no entanto, que um único webhook pode ser usado em várias operações ou etapas de escalonamento da mesma ação, bem como em diferentes ações que não serão acionadas pelo mesmo evento de problema devido a diferentes [condições](/manual/config/notifications/action/conditions).
-   Ao usar um webhook em ações para [eventos internos](/manual/config/events/sources#internal-events), certifique-se de marcar a caixa de seleção *Mensagem personalizada* e definir uma mensagem personalizada na configuração da operação da ação.
Caso contrário, uma notificação não será enviada.

[comment]: # ({/1b5d3274-ac89791d})
