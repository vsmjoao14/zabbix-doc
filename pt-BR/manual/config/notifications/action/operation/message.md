[comment]: # ({66eca2c9-66eca2c9})
# 1 Enviando mensagem

[comment]: # ({/66eca2c9-66eca2c9})

[comment]: # ({a1d73332-a1d73332})
#### Visão geral

Enviar uma mensagem é uma das melhores maneiras de notificar as pessoas sobre um
problema. Por isso é uma das principais ações oferecidas pelo Zabbix.

[comment]: # ({/a1d73332-a1d73332})

[comment]: # ({5349a97a-2540ef35})
#### Configuração

Para poder enviar e receber notificações do Zabbix, você deve:

-   [definir a mídia](/manual/config/notifications/media) para a qual enviar uma mensagem

Se a operação ocorrer fora do período de tempo [Quando ativo](/manual/config/notifications/media#user-media) definido para a mídia selecionada na configuração do usuário, a mensagem não será enviada.

A gravidade padrão do trigger ('Não classificado') **deve ser** marcada na [configuração](/manual/config/notifications/media/email#user_media) da mídia do usuário se você deseja receber notificações para eventos que não sejam de trigger, como descoberta, autoregistro ativo do agent ou eventos internos.

-   [configurar uma operação de ação](/manual/config/notifications/action/operation) que envie uma mensagem para uma das mídias definidas

::: noteimportant
O Zabbix envia notificações apenas para os usuários que tenham pelo menos permissão de 'leitura' para o host que gerou o evento. Pelo menos um host de uma expressão de trigger deve ser acessível.
:::

Você pode configurar cenários personalizados para envio de mensagens usando [escalonamentos](/manual/config/notifications/action/escalations).

Para receber e ler e-mails do Zabbix com sucesso, os servidores/clients de e-mail devem suportar o formato padrão 'SMTP/MIME email', pois o Zabbix envia dados em UTF-8 (se o assunto contiver apenas caracteres ASCII, ele não será codificado em UTF-8). O assunto e o corpo da mensagem são codificados em base64 para seguir o padrão do formato 'SMTP/MIME email'.

O limite de mensagem após a expansão de todas as macros é o mesmo que o limite de mensagem para [Comandos remotos](/manual/config/notifications/action/operation/remote_command).

[comment]: # ({/5349a97a-2540ef35})

[comment]: # ({7af54ced-c0442483})
#### Acompanhamento de mensagens

Você pode visualizar o status das mensagens enviadas em *Monitoramento → Problemas*.

Na coluna *Ações* você pode ver informações resumidas sobre as ações
realizadas. Números verdes representam mensagens enviadas, números vermelhos - mensagens com falha. *Em andamento* indica que uma ação foi iniciada. *Falha*
informa que nenhuma ação foi executada com sucesso.

Se você clicar no horário do evento para visualizar os detalhes do evento, poderá
ver detalhes das mensagens enviadas (ou não enviadas) devido ao evento no
bloco *Ações*.

Em *Relatórios → Log de ações* você verá detalhes de todas as ações realizadas para
aqueles eventos que possuem uma ação configurada.

[comment]: # ({/7af54ced-c0442483})
