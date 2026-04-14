[comment]: # ({10ba847f-10ba847f})
# 3 Operações de recuperação

[comment]: # ({/10ba847f-10ba847f})

[comment]: # ({5e9fcb63-e5432fa9})
### Visão geral

As operações de recuperação permitem que você seja notificado quando os problemas forem resolvidos.

Tanto mensagens quanto comandos remotos são suportados em operações de recuperação.
Embora várias operações possam ser adicionadas, a escalonamento não é suportada - todas as operações são atribuídas a uma única etapa e, portanto, serão executadas simultaneamente.

[comment]: # ({/5e9fcb63-e5432fa9})

[comment]: # ({1ba86115-960d3247})
### Casos de uso

Alguns casos de uso para operações de recuperação são os seguintes:

1.  Notificar na recuperação todos os usuários que foram notificados sobre o problema:
    -  Selecione *Notificar todos os envolvidos* como tipo de operação.

2.  Ter várias operações na recuperação: enviar uma notificação e executar um comando remoto:
    -  Adicione tipos de operação para enviar uma mensagem e executar um comando.

3.  Abrir um ticket em um sistema externo de helpdesk/ticket e fechá-lo quando o problema for resolvido:
    -  Crie um script externo que se comunique com o sistema de helpdesk.
    -  Crie uma ação com uma operação que execute esse script e, assim, abra um ticket.
    -  Tenha uma operação de recuperação que execute esse script com outros parâmetros e feche o ticket.
    -  Use a macro {EVENT.ID} para referenciar o problema original.

[comment]: # ({/1ba86115-960d3247})

[comment]: # ({50ead32a-82501aec})
### Configurando uma operação de recuperação

Para configurar uma operação de recuperação, siga estas etapas:

1.  Vá para a guia *Operações* no formulário de [configuração de ação](/manual/config/notifications/action#configuring-an-action).

2.  Para configurar uma nova operação de recuperação, clique em *Adicionar* na seção *Operações de recuperação*.
Para editar uma operação existente, clique em *Editar* ao lado da operação.

3.  Configure os [detalhes da operação](/manual/config/notifications/action/recovery_operations#recovery-operation-details).

![](../../../../../assets/pt/manual/config/notifications/action_operation.png){width="600"}

[comment]: # ({/50ead32a-82501aec})

[comment]: # ({9fa7d0b3-f2127d8b})
#### Detalhes da operação de recuperação

![](../../../../../assets/en/manual/config/recovery_operation_details.png){width="600"}

Três tipos de operação estão disponíveis para eventos de recuperação:

-   **Enviar mensagem** - envia mensagem de recuperação para o usuário especificado;
-   **Notificar todos os envolvidos** - envia mensagem de recuperação para todos os usuários que foram notificados no evento de problema;
-   **\<nome do comando remoto\>** - executa um comando remoto. Os comandos estão disponíveis para execução se previamente definidos em [scripts globais](/manual/web_interface/frontend_sections/alerts/scripts#configuring_a_global_script) com *Operação de ação* selecionada como seu escopo.

Os parâmetros para cada tipo de operação são descritos abaixo. Todos os campos obrigatórios estão marcados com um asterisco vermelho.
Quando terminar, clique em *Adicionar* para adicionar a operação à lista de *Operações de recuperação*.

::: noteclassic
Observe que, se o mesmo destinatário for definido em vários tipos de operação sem *Mensagem personalizada* especificada,
notificações duplicadas não são enviadas.
:::

[comment]: # ({/9fa7d0b3-f2127d8b})

[comment]: # ({76b958da-7dbd8d4d})
#### Tipo de operação: [enviar mensagem](/manual/config/notifications/action/operation/message)

|Parâmetro|<|Descrição|
|-|--|---------------------------|
|*Enviar para grupos de usuários*|<|Selecione os grupos de usuários para os quais enviar a mensagem de recuperação.<br>O grupo de usuários deve ter pelo menos permissão de "leitura" [permissões](/manual/config/users_and_usergroups/permissions) para o host para ser notificado.|
|*Enviar para usuários*|<|Selecione os usuários para os quais enviar a mensagem de recuperação.<br>O usuário deve ter pelo menos permissão de "leitura" [permissões](/manual/config/users_and_usergroups/permissions) para o host para ser notificado.|
|*Enviar para tipo de mídia*|<|Enviar mensagem de recuperação padrão para todos os tipos de mídia disponíveis (configurados e habilitados) ou apenas para um específico.<br>Desde o Zabbix 7.0.7, este parâmetro foi renomeado de *Enviar apenas para* para *Enviar para tipo de mídia*.|
|*Mensagem personalizada*|<|Se selecionado, uma mensagem personalizada pode ser definida.|
| |*Assunto*|Assunto da mensagem personalizada. O assunto pode conter macros.|
|^|*Mensagem*|A mensagem personalizada. A mensagem pode conter macros.|

[comment]: # ({/76b958da-7dbd8d4d})

[comment]: # ({df960477-37fc532b})
#### Tipo de operação: [comando remoto](/manual/config/notifications/action/operation/remote_command)

|Parâmetro|Descrição|
|--|--------|
|*Lista de destinos*|Selecione os destinos para executar o comando:<br>**Host atual** - o comando é executado no host do trigger que causou o evento de problema. Esta opção não funcionará se houver vários hosts no trigger.<br>**Host** - selecione o(s) host(s) para executar o comando.<br>**Grupo de hosts** - selecione o(s) grupo(s) de hosts para executar o comando. Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados. Assim, o comando remoto também será executado em hosts de grupos aninhados.<br>Um comando em um host é executado apenas uma vez, mesmo que o host corresponda mais de uma vez (por exemplo, de vários grupos de hosts; individualmente e de um grupo de hosts).<br>A lista de destinos é irrelevante se o comando for executado no Zabbix server. Selecionar mais destinos neste caso apenas resulta na execução do comando no server mais vezes.<br>Observe que, para scripts globais, a seleção de destino também depende da configuração *Grupo de hosts* na [configuração](/manual/web_interface/frontend_sections/alerts/scripts#configuring_a_global_script) do script global.|

[comment]: # ({/df960477-37fc532b})

[comment]: # ({21d4c855-945f9a49})
#### Tipo de operação: notificar todos os envolvidos

|Parâmetro|<|Descrição|
|-|--|-----------------|
|*Mensagem personalizada*|<|Se selecionado, uma mensagem personalizada pode ser definida.|
| |*Assunto*|Assunto da mensagem personalizada. O assunto pode conter macros.|
|^|*Mensagem*|A mensagem personalizada. A mensagem pode conter macros.|

[comment]: # ({/21d4c855-945f9a49})
