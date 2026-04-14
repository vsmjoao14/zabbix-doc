[comment]: # ({4c8ef099-4c8ef099})
# 5 Recebendo notificação de problema

[comment]: # ({/4c8ef099-4c8ef099})

[comment]: # ({095ff9d4-055c3bc8})
#### Visão geral

Nesta seção, você aprenderá como configurar alertas na forma de notificações no Zabbix.

Com os items coletando dados e triggers projetados para "disparar" em situações problemáticas, também seria útil ter algum mecanismo de alerta que nos notificasse sobre eventos importantes, mesmo quando não estivermos olhando diretamente para o frontend do Zabbix.

É isso que as notificações fazem.
Como o e-mail é o método de entrega mais popular para notificações de problemas, aprenderemos como configurar uma notificação por e-mail.

[comment]: # ({/095ff9d4-055c3bc8})

[comment]: # ({962f352f-237d8e2e})
#### Configurações de e-mail

Inicialmente, existem vários métodos de [entrega de notificações](/manual/config/notifications/media) predefinidos no Zabbix.
[Email](/manual/config/notifications/media/email) é um deles.

Para configurar as definições de e-mail, vá para *Alertas > Tipos de mídia* e clique em *Email* na lista de tipos de mídia predefinidos.

![](../../../assets/en/manual/quickstart/media_types.png)

Isso nos apresentará o formulário de configuração das definições de e-mail.

![](../../../assets/en/manual/quickstart/media_type_email.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Na aba *Tipo de mídia*, defina os valores de *Servidor SMTP*, *SMTP helo* e *E-mail* de acordo com o seu ambiente.

::: noteclassic
O valor no campo *E-mail* será usado como o endereço 'De' para as notificações enviadas pelo Zabbix.
:::

Em seguida, é necessário definir o conteúdo da mensagem de problema.
O conteúdo é definido por meio de um modelo de mensagem, configurado na aba *Modelos de mensagem*.

Clique em *Adicionar* para criar um modelo de mensagem e selecione *Problema* como o tipo de mensagem.

![](../../../assets/en/manual/quickstart/media_type_email2.png)

Clique em *Adicionar* quando estiver pronto e salve o formulário.

Agora você configurou *Email* como um tipo de mídia funcional.
O tipo de mídia também deve ser vinculado aos usuários, definindo endereços de entrega específicos (como fizemos ao [configurar um novo usuário](login#adding_user)), caso contrário, ele não será utilizado.

[comment]: # ({/962f352f-237d8e2e})

[comment]: # ({84806374-c1762601})
#### Nova ação

Entregar notificações é uma das coisas que as [ações](/manual/config/notifications/action) fazem no Zabbix.
Portanto, para configurar uma notificação, vá para *Alertas > Ações > Ações de trigger* e clique em
*Criar ação*.

![](../../../assets/en/manual/quickstart/new_action.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Neste formulário, insira um nome para a ação.

No caso mais simples, se não adicionarmos nenhuma [condição](/manual/config/notifications/action/conditions) mais específica, a ação será executada em qualquer alteração de trigger de 'Ok' para 'Problema'.

Ainda devemos definir o que a ação deve fazer - e isso é feito na guia *Operações*.
Clique em *Adicionar* no bloco *Operações*, o que abrirá um novo formulário de operação.

![](../../../assets/en/manual/quickstart/new_operation.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Aqui, clique em *Selecionar* no bloco *Enviar para usuários* e selecione o usuário ('user') que definimos.
Selecione "Email" como valor de *Enviar para tipo de mídia* (antes do Zabbix 7.0.7, *Enviar apenas para*).
Quando terminar, clique em *Adicionar* e a operação será adicionada:

![](../../../assets/en/manual/quickstart/operation_list.png){width="600"}

Isso é tudo para uma configuração simples de ação, então clique em *Adicionar* no formulário de ação.

[comment]: # ({/84806374-c1762601})

[comment]: # ({59a59a99-61999602})
#### Recebendo notificação

Agora, com a entrega de notificações configurada, seria interessante realmente receber uma.
Para ajudar com isso, podemos aumentar propositalmente a carga em nosso host - para que nosso [trigger](trigger#adding_trigger) "dispare" e recebamos uma notificação de problema.

Abra o console em seu host e execute:

    cat /dev/urandom | md5sum

Você pode executar um ou vários [desses processos](http://en.wikipedia.org/wiki/Md5sum).

Agora vá para *Monitoramento > Últimos dados* e veja como os valores de 'Carga da CPU' aumentaram. Lembre-se, para que nosso trigger "dispare", o valor de 'Carga da CPU' deve ultrapassar '2' por 3 minutos consecutivos.
Assim que isso acontecer:

-   em *Monitoramento > Problemas* você deve ver o trigger com o status 'Problema' piscando;
-   você deve receber uma notificação de problema em seu e-mail.

::: noteimportant
Se as notificações não funcionarem:

-   verifique novamente se tanto as configurações de e-mail quanto a ação foram configuradas corretamente
-   certifique-se de que o usuário criado tenha pelo menos permissões de leitura no host que gerou o evento, conforme observado na etapa *[Adicionando usuário](login#adding_user)*. O usuário, sendo parte do grupo de usuários 'Zabbix administrators', deve ter pelo menos acesso de leitura ao grupo de hosts 'Linux servers' ao qual nosso host pertence.
-   Além disso, você pode verificar o log de ações acessando *Relatórios > Log de ações*.
:::

[comment]: # ({/59a59a99-61999602})
