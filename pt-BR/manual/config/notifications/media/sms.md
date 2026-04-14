[comment]: # ({adbf1c90-adbf1c90})
# 2 SMS

[comment]: # ({/adbf1c90-adbf1c90})

[comment]: # ({657f31be-657f31be})
#### Visão geral

O Zabbix suporta o envio de mensagens SMS usando um modem GSM serial conectado à porta serial do servidor Zabbix.

Certifique-se de que:

-   A velocidade do dispositivo serial (normalmente /dev/ttyS0 no Linux) corresponde à do modem GSM. O Zabbix não define a velocidade do link serial. Ele usa as configurações padrão.
-   O usuário 'zabbix' tem acesso de leitura/gravação ao dispositivo serial. Execute o comando ls –l /dev/ttyS0 para ver as permissões atuais do dispositivo serial.
-   O modem GSM tem o PIN inserido e o preserva após o reset de energia. Alternativamente, você pode desabilitar o PIN no cartão SIM. O PIN pode ser inserido emitindo o comando AT+CPIN="NNNN" (NNNN é o seu número PIN, as aspas devem estar presentes) em um software de terminal, como o minicom do Unix ou o HyperTerminal do Windows.

O Zabbix foi testado com estes modems GSM:

-   Siemens MC35
-   Teltonika ModemCOM/G10

Para configurar o SMS como canal de entrega de mensagens, você também precisa configurar o SMS como tipo de mídia e inserir os respectivos números de telefone para os usuários.

[comment]: # ({/657f31be-657f31be})

[comment]: # ({7cfd01a9-e7ed9491})
#### Configuração

Para configurar SMS como o tipo de mídia:

-   Vá para *Alertas → Tipos de mídia*
-   Clique em *Criar tipo de mídia* (ou clique em *SMS* na lista de tipos de mídia pré-definidos).

Os seguintes parâmetros são específicos para o tipo de mídia SMS:

|Parâmetro|Descrição|
|--|--------|
|*GSM modem*|Defina o nome do dispositivo serial do modem GSM.<br>O caminho inserido aqui será validado em relação ao parâmetro do servidor [SMSDevices](/manual/appendix/config/zabbix_server#smsdevices) (se especificado).|

Veja [parâmetros comuns do tipo de mídia](/manual/config/notifications/media#common_parameters) para detalhes sobre como configurar mensagens padrão e opções de processamento de alertas. Observe que o processamento paralelo do envio de notificações SMS não é possível.

[comment]: # ({/7cfd01a9-e7ed9491})

[comment]: # ({07c6ccf5-84a44424})
#### Mídia do usuário

Depois que o tipo de mídia SMS estiver configurado, vá para a seção *Usuários → Usuários* e edite o perfil do usuário para atribuir a mídia SMS ao usuário. As etapas para configurar a mídia do usuário, comuns a todos os tipos de mídia, estão descritas na página [Tipos de mídia](/manual/config/notifications/media#user_media).

[comment]: # ({/07c6ccf5-84a44424})
