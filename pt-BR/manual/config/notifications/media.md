[comment]: # ({e88c898d-e88c898d})
# 1 Tipos de mídia

[comment]: # ({/e88c898d-e88c898d})

[comment]: # ({dbad0c34-3c7a0fa2})
#### Visão geral

Os tipos de mídia são os canais de entrega usados para enviar notificações e alertas do Zabbix.

Os tipos de mídia suportam os seguintes métodos de entrega:

-   [E-mail](/manual/config/notifications/media/email)
-   [SMS](/manual/config/notifications/media/sms)
-   [Script personalizado](/manual/config/notifications/media/script)
-   [Webhook](/manual/config/notifications/media/webhook)

Os tipos de mídia são mantidos em *Alertas* > *Tipos de mídia*. Alguns tipos de mídia vêm pré-definidos no conjunto de dados padrão.
Você só precisa ajustar seus parâmetros para que funcionem.

![](../../../../assets/en/manual/config/notifications/media_type_list.png){width="600"}

Para ver como os tipos de mídia se encaixam no processo de alerta, vejamos os três requisitos para entregar notificações do Zabbix aos usuários finais:

1. Uma [operação](/manual/config/notifications/action/operation#configuring-an-operation) de ação deve ser definida para enviar notificações
2. Um [tipo de mídia](#configuration) funcional deve ser definido (como *E-mail* que envia alertas usando SMTP)
3. Os detalhes de entrega no nível do usuário (como endereços de e-mail, números de telefone, etc.) devem ser definidos em [mídia do usuário](#user-media)

[comment]: # ({/dbad0c34-3c7a0fa2})

[comment]: # ({6d474343-aab3354b})
###### Teste do tipo de mídia

Para testar se um tipo de mídia configurado funciona, clique em *Testar* na lista de tipos de mídia.

A solicitação de teste será enviada ao Zabbix server. O Zabbix server tentará enviar um alerta usando o tipo de mídia especificado e retornará o resultado para o frontend. O frontend aguardará o server retornar os resultados. O teste do tipo de mídia tem um tempo limite padrão de 65 segundos (configurável em *Administração* > *Geral* > *[Timeouts](/manual/web_interface/frontend_sections/administration/general#timeouts)*).

Veja também detalhes de teste para:

- [E-mail](/manual/config/notifications/media/email#testing)
- [Webhook](/manual/config/notifications/media/webhook#testing)
- [Script](/manual/config/notifications/media/script#testing)

[comment]: # ({/6d474343-aab3354b})

[comment]: # ({8ccd9290-dfae5c19})
#### Configuração

Para criar um tipo de mídia no frontend do Zabbix:

-   Vá para: *Alertas* > *Tipos de mídia*
-   Clique em *Criar tipo de mídia*
-   Insira os parâmetros do tipo de mídia no formulário

Alguns parâmetros são **comuns** para todos os métodos de entrega.

![](../../../../assets/en/manual/config/notifications/media_types_common.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome do tipo de mídia.|
|*Tipo*|Selecione o método de entrega para o tipo de mídia.|
|*Descrição*|Insira uma descrição para o tipo de mídia.|
|*Ativado*|Marque a caixa de seleção para ativar o tipo de mídia.|

Para parâmetros específicos do método, consulte as páginas de [e-mail](/manual/config/notifications/media/email#configuration), [SMS](/manual/config/notifications/media/sms#configuration), [alertscript personalizado](/manual/config/notifications/media/script#configuration) ou [webhook](/manual/config/notifications/media/webhook#configuration).

[comment]: # ({/8ccd9290-dfae5c19})

[comment]: # ({9ea08532-55a28037})
###### Modelos de mensagem

A aba **Modelos de mensagem** contém mensagens padrão por tipo de evento (problema, recuperação de problema, descoberta, etc).

![](../../../../assets/en/manual/config/notifications/media_type_messages.png){width="600"}

Clique em **Adicionar** para definir uma mensagem padrão (ou **Editar** para atualizar uma mensagem existente):

![](../../../../assets/en/manual/config/notifications/media/media_types2.png){width="600"}

|Parâmetro|Descrição|
|--|-----------|
|*Tipo de mensagem*|Tipo de evento para o qual a mensagem padrão deve ser usada.<br>Apenas uma mensagem padrão pode ser definida para cada tipo de evento.<br>|
|*Assunto*|Assunto da mensagem padrão. O assunto pode conter macros. É limitado a 255 caracteres.<br>O assunto não está disponível para o tipo de mídia SMS.|
|*Mensagem*|A mensagem padrão. É limitada a uma certa quantidade de caracteres dependendo do tipo de banco de dados (veja [Enviando mensagens](/manual/config/notifications/action/operation/message/) para mais informações).<br>A mensagem pode conter [macros](/manual/appendix/macros/supported_by_location) suportadas.<br>Em mensagens de problema e atualização de problema, macros de expressão são suportadas (por exemplo, `{?avg(/host/key,1h)}`).|

Observe que as mensagens padrão são substituídas por mensagens personalizadas, se definidas nas [operações de ação](/manual/config/notifications/action/operation#operation_details).

::: notewarning
Definir modelos de mensagem é obrigatório para todos os métodos de entrega, 
incluindo webhooks ou scripts de alerta personalizados que não usam mensagens padrão para notificações. 
Por exemplo, a ação "Enviar mensagem para o webhook Pushover" falhará ao enviar notificações de problema, 
se a mensagem de problema para o webhook Pushover não estiver definida. 
:::

[comment]: # ({/9ea08532-55a28037})

[comment]: # ({22fbec32-161fb66e})
###### Opções

A aba **Opções** contém as configurações de processamento de alertas.
O mesmo conjunto de opções é configurável para cada tipo de mídia.

Todos os tipos de mídia são processados em paralelo.
Enquanto o número máximo de sessões simultâneas é configurável por tipo de mídia,
o número total de processos de alerta no server só pode ser limitado pelo parâmetro StartAlerters [parâmetro](/manual/appendix/config/zabbix_server).
Alertas gerados por um trigger são processados sequencialmente.
Portanto, várias notificações podem ser processadas simultaneamente apenas se forem geradas por vários triggers.

![](../../../../assets/en/manual/config/notifications/media/media_type_options.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Sessões simultâneas*|Selecione o número de sessões de alerta paralelas para o tipo de mídia:<br>**Uma** - uma sessão<br>**Ilimitado** - número ilimitado de sessões<br>**Personalizado** - selecione um número personalizado de sessões<br>Valores ilimitados/altos significam mais sessões paralelas e maior capacidade para envio de notificações. Valores ilimitados/altos devem ser usados em ambientes grandes onde muitas notificações podem precisar ser enviadas simultaneamente.<br>Se mais notificações precisarem ser enviadas do que o número de sessões simultâneas, as notificações restantes serão enfileiradas; elas não serão perdidas.|
|*Tentativas*|Número de tentativas para tentar enviar uma notificação. Até 100 tentativas podem ser especificadas; o valor padrão é '3'. Se '1' for especificado, o Zabbix enviará a notificação apenas uma vez e não tentará novamente se o envio falhar.|
|*Intervalo de tentativas*|Frequência de tentativas de reenvio de uma notificação caso o envio falhe, em segundos (0-3600). Se '0' for especificado, o Zabbix tentará novamente imediatamente.<br>Sufixos de tempo são suportados, por exemplo, 5s, 3m, 1h.|

[comment]: # ({/22fbec32-161fb66e})

[comment]: # ({db1efc6e-cb94600e})
#### Mídia do usuário

Enquanto os tipos de mídia definem **como** uma notificação será enviada, as mídias do usuário definem **para onde** a notificação deve ser enviada.

A mídia do usuário (por exemplo, endereço de e-mail, ID do usuário do webhook, etc.) deve ser definida no perfil do usuário, independentemente do método de entrega. Uma ação que envia mensagens para o usuário *Admin* usando o webhook *X* falhará na entrega se os detalhes de entrega do webhook *X* não estiverem definidos no perfil do usuário Admin.

Para definir a mídia do usuário:

-   Vá em *Usuários* > *Usuários* e abra o formulário de propriedades do usuário (ou vá em *Configurações do usuário* > *Notificações* do seu próprio perfil de usuário)
-   Clique em *Adicionar* na aba Mídia

![](../../../../assets/en/manual/config/notifications/media/user_media2.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Tipo*|A lista suspensa contém os nomes dos tipos de mídia habilitados.<br>Observe que, ao editar uma mídia de um tipo de mídia desabilitado, o tipo será exibido em vermelho.|
|*Enviar para*|Insira as informações de contato para onde as mensagens devem ser enviadas.<br>Para o tipo de mídia e-mail, vários endereços podem ser adicionados clicando no botão ![](../../../../assets/en/manual/config/add_link.png) abaixo do campo de endereço. Neste caso, as notificações serão enviadas para todos os endereços listados. Para exemplos de endereços, consulte a descrição do parâmetro *E-mail* para o tipo de mídia [e-mail](/manual/config/notifications/media/email#configuration).|
|*Quando ativo*|Você pode limitar o horário em que as mensagens são enviadas, por exemplo, definir apenas os dias úteis (1-5,09:00-18:00). Observe que esse limite é baseado no [fuso horário](/manual/web_interface/time_zone) do usuário. Se o fuso horário do usuário for alterado e for diferente do fuso horário do sistema, esse limite pode precisar ser ajustado para não perder mensagens importantes.<br>Consulte a página [Especificação do período de tempo](/manual/appendix/time_period) para descrição do formato.<br>Macros de usuário são suportadas.|
|*Usar se gravidade*|Marque as caixas de seleção das gravidades de trigger para as quais você deseja receber notificações.<br>*Nota* que a gravidade padrão ('Não classificado') **deve ser** marcada se você quiser receber notificações para [eventos](/manual/config/events) que não sejam de trigger.<br>Após salvar, as gravidades de trigger selecionadas serão exibidas nas cores correspondentes de gravidade, enquanto as não selecionadas ficarão esmaecidas.|
|*Status*|Status da mídia do usuário.<br>**Habilitado** - está em uso.<br>**Desabilitado** - não está sendo usado.|

[comment]: # ({/db1efc6e-cb94600e})

[comment]: # ({7ba43dfc-54669df1})
#### Tipos de mídia automatizados do Gmail/Office365

Usuários do Gmail ou Office365 podem se beneficiar de uma configuração mais fácil do tipo de mídia.
O campo *Provedor de e-mail* na configuração do tipo de mídia de e-mail permite selecionar
opções pré-configuradas para Gmail e Office 365.

Ao selecionar as opções relacionadas ao Gmail/Office365, é necessário apenas fornecer o endereço de e-mail/senha do remetente para criar um tipo de mídia funcional.

![](../../../../assets/en/manual/config/notifications/media_type_gmail.png){width="600"}

Assim que o endereço de e-mail/senha for fornecido, o Zabbix será capaz de preencher automaticamente todas as configurações necessárias para os tipos de mídia do Gmail/Office365 com os valores reais/recomendados, ou seja, *Servidor SMTP*, *Porta do servidor SMTP*, *SMTP helo* e *Segurança da conexão*. Devido a essa automação, esses campos nem são exibidos, no entanto, é possível ver os detalhes do servidor SMTP e do e-mail na lista de tipos de mídia (veja a coluna *Detalhes*).

Observe também que:

-   A senha não é necessária para as opções de relay.
-   Para o relay do Office365, o nome de domínio do endereço de e-mail fornecido será usado para preencher dinamicamente o servidor SMTP (ou seja, substituir "example.com" em `example-com.mail.protection.outlook.com` pelo valor real).

[comment]: # ({/7ba43dfc-54669df1})
