[comment]: # ({531c9a02-531c9a02})
# 2 Operações

[comment]: # ({/531c9a02-531c9a02})

[comment]: # ({a2c2304d-49564975})
#### Visão geral

Você pode definir as seguintes operações para todos os eventos:

-   Enviar uma mensagem
-   Executar um comando remoto

::: noteimportant
O Zabbix server não cria alertas se o acesso ao
host for explicitamente "negado" para o usuário definido como destinatário da operação da ação
ou se o usuário não tiver direitos definidos para o host.
:::

Para eventos de descoberta e autorregistro, operações adicionais estão disponíveis:

-   [Adicionar host](/manual/config/notifications/action/operation/other#adding_host)
-   Remover host
-   Habilitar host
-   Desabilitar host
-   Adicionar ao grupo de hosts
-   Remover do grupo de hosts
-   Adicionar tags ao host
-   Remover tags do host
-   Vincular template
-   Desvincular template
-   Definir modo de inventário do host

[comment]: # ({/a2c2304d-49564975})

[comment]: # ({b1337648-4b8a4b65})
#### Configurando uma operação

Para configurar uma operação, vá até a aba *Operações* na configuração da
[ação](/manual/config/notifications/action).

![](../../../../../assets/en/manual/config/notifications/action_operation2.png){width="600"}

Atributos gerais da operação:

|Parâmetro|Descrição|
|--|-----------|
|*Duração padrão do passo da operação*|Duração de um passo da operação por padrão (60 segundos a 1 semana).<br>Por exemplo, uma duração de passo de uma hora significa que, se uma operação for realizada, uma hora se passará antes do próximo passo.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 60s, 1m, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*Operações*|As operações da ação (se houver) são exibidas, com os seguintes detalhes:<br>**Passos** - passo(s) de escalonamento ao qual a operação está atribuída.<br>**Detalhes** - tipo de operação e seu destinatário/alvo.<br>A lista de operações também exibe o tipo de mídia (e-mail, SMS ou script) usado, bem como o nome e sobrenome (entre parênteses após o nome de usuário) de um destinatário da notificação.<br>**Iniciar em** - quanto tempo após um evento a operação é realizada.<br>**Duração (seg)** - a duração do passo é exibida. *Padrão* é exibido se o passo usar a duração padrão, e um tempo é exibido se uma duração personalizada for usada.<br>**Ação** - links para editar e remover uma operação são exibidos.|
|*Operações de recuperação*|As operações da ação (se houver) são exibidas, com os seguintes detalhes:<br>**Detalhes** - tipo de operação e seu destinatário/alvo.<br>A lista de operações também exibe o tipo de mídia (e-mail, SMS ou script) usado, bem como o nome e sobrenome (entre parênteses após o nome de usuário) de um destinatário da notificação.<br>**Ação** - links para editar e remover uma operação são exibidos.|
|*Operações de atualização*|As operações da ação (se houver) são exibidas, com os seguintes detalhes:<br>**Detalhes** - tipo de operação e seu destinatário/alvo.<br>A lista de operações também exibe o tipo de mídia (e-mail, SMS ou script) usado, bem como o nome e sobrenome (entre parênteses após o nome de usuário) de um destinatário da notificação.<br>**Ação** - links para editar e remover uma operação são exibidos.|
|*Pausar operações para problemas sintomáticos*|Marque esta caixa de seleção para pausar as operações (após a primeira operação) para problemas sintomáticos.<br>Observe que esta configuração afeta apenas escalonamentos de problemas; operações de recuperação e atualização não serão afetadas.<br>Esta opção está disponível apenas para *Ações de trigger*.|
|*Pausar operações para problemas suprimidos*|Marque esta caixa de seleção para atrasar o início das operações durante o período de manutenção. Quando as operações forem iniciadas, após a manutenção, todas as operações serão realizadas, incluindo aquelas para os eventos ocorridos durante a manutenção.<br>Observe que esta configuração afeta apenas escalonamentos de problemas; operações de recuperação e atualização não serão afetadas.<br>Se você desmarcar esta caixa de seleção, as operações serão executadas sem atraso, mesmo durante um período de manutenção.<br>Esta opção não está disponível para *Ações de serviço*.|
|*Notificar sobre escalonamentos cancelados*|Desmarque esta caixa de seleção para desabilitar notificações sobre escalonamentos cancelados (quando host, item, trigger ou ação for desabilitado).|

Todos os campos obrigatórios são marcados com um asterisco vermelho.

Para configurar os detalhes de uma nova operação, clique em
![](../../../../../assets/en/manual/config/add_link.png) no bloco
*Operações*. Para editar uma operação existente, clique em
![](../../../../../assets/en/manual/config/edit_link.png) ao lado da operação.
Uma janela pop-up será aberta onde você poderá editar os detalhes do passo da operação.

[comment]: # ({/b1337648-4b8a4b65})

[comment]: # ({e2342d41-4a37f720})
#### Detalhes da operação

![](../../../../../assets/en/manual/config/operation_details.png){width="600"}

|Parâmetro|<|<|Descrição|
|-|-|----------|--------------------------------------|
|*Operação*|<|<|Selecione a operação:<br>**Enviar mensagem** - enviar mensagem para o usuário.<br>**<nome do comando remoto>** - executar um comando remoto. Os comandos estão disponíveis para execução se previamente definidos em [scripts globais](/manual/web_interface/frontend_sections/alerts/scripts#configuring_a_global_script) com *Operação de ação* selecionada como seu escopo.<br>Mais operações estão disponíveis para eventos baseados em descoberta e auto-registro (veja acima).|
|*Etapas*|<|<|Selecione a(s) etapa(s) para atribuir a operação em uma programação de [escalação](escalations):<br>**De** - executar a partir desta etapa.<br>**Até** - executar até esta etapa (0=infinito, a execução não será limitada).|
|*Duração da etapa*|<|<|Duração personalizada para estas etapas (0=usar a duração padrão da etapa).<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 60s, 1m, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.<br>Várias operações podem ser atribuídas à mesma etapa. Se essas operações tiverem diferentes durações de etapa definidas, a menor será considerada e aplicada à etapa.|
|Tipo de operação: [enviar mensagem](/manual/config/notifications/action/operation/message)|<|<|<|
| |*Enviar para grupos de usuários*|<|Selecione os grupos de usuários para enviar a mensagem.<br>O grupo de usuários deve ter pelo menos permissão de "leitura" [permissões](/manual/config/users_and_usergroups/permissions) ao host para ser notificado.|
|^|*Enviar para usuários*|<|Selecione os usuários para enviar a mensagem.<br>O usuário deve ter pelo menos permissão de "leitura" [permissões](/manual/config/users_and_usergroups/permissions) ao host para ser notificado.|
|^|*Enviar para tipo de mídia*|<|Enviar mensagem para todos os tipos de mídia disponíveis (configurados e habilitados) ou apenas para um específico.<br>Desde o Zabbix 7.0.7, este parâmetro foi renomeado de *Enviar apenas para* para *Enviar para tipo de mídia*.|
|^|*Mensagem personalizada*|<|Se selecionado, a mensagem personalizada pode ser configurada.<br>Para notificações sobre eventos internos via [webhooks](/manual/config/notifications/media/webhook), a mensagem personalizada é obrigatória.|
|^| |*Assunto*|Assunto da mensagem personalizada. O assunto pode conter macros. É limitado a 255 caracteres.|
|^|^|*Mensagem*|A mensagem personalizada. A mensagem pode conter macros. É limitada a uma certa quantidade de caracteres dependendo do tipo de banco de dados (veja [Enviando mensagem](/manual/config/notifications/action/operation/message) para mais informações).|
|Tipo de operação: [comando remoto](/manual/config/notifications/action/operation/remote_command)|<|<|<|
| |*Lista de destinos*|<|Selecione os destinos para executar o comando:<br>**Host atual** - o comando é executado no host do trigger que causou o evento de problema. Esta opção não funcionará se houver vários hosts no trigger.<br>**Host** - selecione o(s) host(s) para executar o comando.<br>**Grupo de hosts** - selecione o(s) grupo(s) de hosts para executar o comando. Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados. Assim, o comando remoto também será executado em hosts de grupos aninhados.<br>Um comando em um host é executado apenas uma vez, mesmo que o host corresponda mais de uma vez (por exemplo, de vários grupos de hosts; individualmente e de um grupo de hosts).<br>A lista de destinos é irrelevante se um script personalizado for executado no Zabbix server. Selecionar mais destinos neste caso apenas resulta na execução do script no server mais vezes.<br>Observe que, para scripts globais, a seleção de destino também depende da configuração *Grupo de hosts* no [script global](/manual/web_interface/frontend_sections/alerts/scripts#configuring_a_global_script).<br>A opção *Lista de destinos* não está disponível para *Ações de serviço* porque, neste caso, comandos remotos são sempre executados no Zabbix server.|
|*Condições*|<|<|Condição para realizar a operação:<br>**Evento não reconhecido** - apenas quando o evento não for reconhecido.<br>**Evento reconhecido** - apenas quando o evento for reconhecido.<br>A opção *Condições* está disponível apenas para *Ações de trigger*.|

Quando terminar, clique em *Adicionar* para adicionar a operação à lista de *Operações*.

[comment]: # ({/e2342d41-4a37f720})
