[comment]: # ({5d9b206e-5d9b206e})
# 10 Notificações em eventos

[comment]: # ({/5d9b206e-5d9b206e})

[comment]: # ({1be3daa6-1be3daa6})
#### Visão geral

Supondo que tenhamos configurado alguns items e triggers e agora estamos recebendo alguns eventos ocorrendo como resultado das triggers mudando de estado, é hora de considerar algumas ações.

Para começar, não gostaríamos de ficar olhando para a lista de triggers ou eventos o tempo todo. Seria muito melhor receber uma notificação se algo significativo (como um problema) aconteceu. Além disso, quando problemas ocorrem, gostaríamos de garantir que todas as pessoas envolvidas sejam informadas.

É por isso que o envio de notificações é uma das principais ações oferecidas pelo Zabbix. Quem e quando deve ser notificado em determinado evento pode ser definido.

Para poder enviar e receber notificações do Zabbix, você deve:

-   [definir algum meio de comunicação](/manual/config/notifications/media)
-   [configurar uma ação](/manual/config/notifications/action) que envie uma mensagem para um dos meios definidos

As ações consistem em *condições* e *operações*. Basicamente, quando as condições são atendidas, as operações são executadas. As duas principais operações são o envio de uma mensagem (notificação) e a execução de um comando remoto.

Para eventos criados por descoberta e autorregistro, algumas operações adicionais estão disponíveis. Isso inclui adicionar ou remover um host, vincular um template, etc.

[comment]: # ({/1be3daa6-1be3daa6})
