[comment]: # aside: 1

[comment]: # ({7f905125-2fbbc9a6})
# Objeto media type

Os seguintes objetos estão diretamente relacionados à API `mediatype`.

[comment]: # ({/7f905125-2fbbc9a6})

[comment]: # ({9ec51e42-4630c87a})
### Tipo de mídia

O objeto tipo de mídia possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|mediatypeid|ID|ID do tipo de mídia.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do tipo de mídia.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|type|integer|Transporte utilizado pelo tipo de mídia.<br><br>Valores possíveis:<br>0 - E-mail;<br>1 - Script;<br>2 - SMS;<br>4 - Webhook.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|exec\_path|string|Nome do arquivo de script (por exemplo, notification.sh) que está localizado no diretório especificado no parâmetro de configuração do server [AlertScriptsPath](/manual/appendix/config/zabbix_server#alertscriptspath).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "Script"|
|gsm\_modem|string|Nome do dispositivo serial do modem GSM.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "SMS"|
|passwd|string|Senha de autenticação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `smtp_authentication` estiver definido como "Senha normal"|
|provider|integer|Provedor de e-mail.<br><br>Valores possíveis:<br>0 - *(padrão)* SMTP genérico;<br>1 - Gmail;<br>2 - Gmail relay;<br>3 - Office365;<br>4 - Office365 relay.|
|smtp\_email|string|Endereço de e-mail a partir do qual as notificações serão enviadas.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "E-mail"|
|smtp\_helo|string|SMTP HELO.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "E-mail"|
|smtp\_server|string|Servidor SMTP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "E-mail"|
|smtp\_port|integer|Porta do servidor SMTP para conectar.<br><br>Padrão: 25.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "E-mail"|
|smtp\_security|integer|Nível de segurança da conexão SMTP a ser usado.<br><br>Valores possíveis:<br>0 - *(padrão)* Nenhum;<br>1 - STARTTLS;<br>2 - SSL/TLS.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "E-mail"|
|smtp\_verify\_host|integer|Verificar host SSL para SMTP.<br><br>Valores possíveis:<br>0 - *(padrão)* Não;<br>1 - Sim.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `smtp_security` estiver definido como "STARTTLS" ou "SSL/TLS"|
|smtp\_verify\_peer|integer|Verificar peer SSL para SMTP.<br><br>Valores possíveis:<br>0 - *(padrão)* Não;<br>1 - Sim.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `smtp_security` estiver definido como "STARTTLS" ou "SSL/TLS"|
|smtp\_authentication|integer|Método de autenticação SMTP a ser usado.<br><br>Valores possíveis:<br>0 - *(padrão)* Nenhum;<br>1 - Senha normal.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "E-mail"|
|status|integer|Se o tipo de mídia está habilitado.<br><br>Valores possíveis:<br>0 - *(padrão)* Habilitado;<br>1 - Desabilitado.|
|username|string|Nome de usuário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `smtp_authentication` estiver definido como "Senha normal"|
|maxsessions|integer|O número máximo de alertas que podem ser processados em paralelo.<br><br>Valores possíveis se `type` estiver definido como "SMS": 1.<br><br>Valores possíveis se `type` estiver definido como "E-mail", "Script" ou "Webhook": 0-100.<br><br>Padrão: 1.|
|maxattempts|integer|O número máximo de tentativas para enviar um alerta.<br><br>Valores possíveis: 1-100.<br><br>Padrão: 3.|
|attempt\_interval|string|O intervalo entre as tentativas de repetição.<br>Aceita segundos e unidade de tempo com sufixo.<br><br>Valores possíveis: 0-1h.<br><br>Padrão: 10s.|
|content\_type<br>(obsoleto)|integer|Este parâmetro está obsoleto, por favor use `message_format` em seu lugar.<br>Formato da mensagem.<br><br>Valores possíveis:<br>0 - Texto simples;<br>1 - *(padrão)* HTML.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "E-mail"|
|message\_format|integer|Formato da mensagem.<br><br>Valores possíveis:<br>0 - Texto simples;<br>1 - *(padrão)* HTML.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "E-mail"|
|script|text|Corpo do script do webhook (JavaScript).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "Webhook"|
|timeout|string|Timeout do script do webhook.<br>Aceita segundos e unidade de tempo com sufixo.<br><br>Valores possíveis: 1-60s.<br><br>Padrão: 30s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "Webhook"|
|process\_tags|integer|Processar valores de propriedades JSON na resposta do script do webhook como tags. Essas tags são adicionadas a quaisquer tags de problema existentes.<br><br>Valores possíveis:<br>0 - *(padrão)* Ignorar resposta do script do webhook;<br>1 - Processar resposta do script do webhook como tags.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "Webhook"|
|show\_event\_menu|integer|Incluir uma entrada no [menu de evento](/manual/web_interface/menu/event_menu) que vincula a uma URL personalizada. Também adiciona a propriedade `urls` à saída de [problem.get](/manual/api/reference/problem/get) e [event.get](/manual/api/reference/event/get).<br><br>Valores possíveis:<br>0 - *(padrão)* Não incluir entrada de menu de evento ou propriedade `urls`;<br>1 - Incluir entrada de menu de evento e propriedade `urls`.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "Webhook"|
|event\_menu\_url|string|URL usada na entrada do [menu de evento](/manual/web_interface/menu/event_menu) e na propriedade `urls` retornada por [problem.get](/manual/api/reference/problem/get) e [event.get](/manual/api/reference/event/get).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `show_event_menu` estiver definido como "Incluir entrada de menu de evento e propriedade `urls`"|
|event\_menu\_name|string|Nome usado para a entrada do [menu de evento](/manual/web_interface/menu/event_menu) e na propriedade `urls` retornada por [problem.get](/manual/api/reference/problem/get) e [event.get](/manual/api/reference/event/get).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `show_event_menu` estiver definido como "Incluir entrada de menu de evento e propriedade `urls`"|
|parameters|array|Parâmetros de [webhook](#webhook-parameters) ou [script](#script-parameters).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "Webhook" ou "Script"|
|description|text|Descrição do tipo de mídia.|

[comment]: # ({/9ec51e42-4630c87a})

[comment]: # ({5c4793a6-46e1e59a})
#### Parâmetros do webhook

Os parâmetros do webhook possuem as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|name|string|Nome do parâmetro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor do parâmetro, suporta macros.<br>As macros suportadas estão descritas na página [Macros suportadas](/manual/appendix/macros/supported_by_location).|

[comment]: # ({/5c4793a6-46e1e59a})

[comment]: # ({4cfef326-parameters})
#### Parâmetros do script

Os parâmetros do script possuem as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|sortorder|integer|A ordem em que os valores dos parâmetros serão passados para o script como argumentos de linha de comando, começando com 0 como o primeiro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor do parâmetro, suporta macros.<br>As macros suportadas estão descritas na página [Macros suportadas](/manual/appendix/macros/supported_by_location).|

[comment]: # ({/4cfef326-parameters})

[comment]: # ({d7fc3785-9c81491f})
### Modelo de mensagem

O objeto de modelo de mensagem define um modelo que será usado como uma mensagem padrão para operações de ação para enviar uma notificação. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|eventsource|integer|Fonte do evento.<br><br>Valores possíveis:<br>0 - Triggers;<br>1 - Descoberta;<br>2 - Autoregistro;<br>3 - Interno;<br>4 - Serviços.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|recovery|integer|Modo de operação.<br><br>Valores possíveis:<br>0 - Operações;<br>1 - Operações de recuperação;<br>2 - Operações de atualização.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|subject|string|Assunto da mensagem.|
|message|string|Texto da mensagem.|

[comment]: # ({/d7fc3785-9c81491f})
