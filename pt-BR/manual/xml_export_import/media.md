[comment]: # ({141d16ad-923acd1d})
# 5 Tipos de mídia

[comment]: # ({/141d16ad-923acd1d})

[comment]: # ({c9522a12-e0b517c9})
#### Visão geral

Os tipos de mídia são [exportados](/manual/xml_export_import) com todos os objetos relacionados e relações de objetos.

[comment]: # ({/c9522a12-e0b517c9})

[comment]: # ({9c206628-7e0a36b8})
#### Exportando

Para exportar tipos de mídia, faça o seguinte:

1. Vá para *Alertas* → *Tipos de mídia*.
2. Marque as caixas de seleção dos tipos de mídia a serem exportados.
3. Clique em *Exportar* abaixo da lista.

![](../../../assets/en/manual/xml_export_import/export_mediatypes.png)

Dependendo do formato selecionado, os tipos de mídia são exportados para um arquivo local com um nome padrão:

-   `zabbix_export_mediatypes.yaml` - na exportação YAML (opção padrão para exportação);
-   `zabbix_export_mediatypes.xml` - na exportação XML;
-   `zabbix_export_mediatypes.json` - na exportação JSON.

[comment]: # ({/9c206628-7e0a36b8})

[comment]: # ({f5b743bd-7f828bf2})
#### Importando

Para importar tipos de mídia, faça o seguinte:

1. Vá para *Alertas* → *Tipos de mídia*.
2. Clique em *Importar* no canto superior direito.
3. Selecione o arquivo de importação.
4. Marque as opções necessárias nas regras de importação.
5. Clique em *Importar* no canto inferior direito do formulário de configuração.

![](../../../assets/en/manual/xml_export_import/import_media.png){width="600"}

Regras de importação:

|Regra|Descrição|
|-----|---------|
|*Atualizar existentes*|Os elementos existentes serão atualizados usando os dados do arquivo de importação. Caso contrário, eles não serão atualizados.|
|*Criar novos*|Novos elementos serão criados usando os dados do arquivo de importação. Caso contrário, eles não serão criados.|

Uma mensagem de sucesso ou falha da importação será exibida no frontend.

[comment]: # ({/f5b743bd-7f828bf2})

[comment]: # ({b37f7e71-480f411a})
#### Formato de exportação

Exportar para YAML:

```yaml
zabbix_export:
  version: '7.0'
  media_types:
    - name: Pushover
      type: WEBHOOK
      parameters:
        - name: endpoint
          value: 'https://api.pushover.net/1/messages.json'
        - name: eventid
          value: '{EVENT.ID}'
        - name: event_nseverity
          value: '{EVENT.NSEVERITY}'
        - name: event_source
          value: '{EVENT.SOURCE}'
        - name: event_value
          value: '{EVENT.VALUE}'
        - name: expire
          value: '1200'
        - name: message
          value: '{ALERT.MESSAGE}'
        - name: priority_average
          value: '0'
        - name: priority_default
          value: '0'
        - name: priority_disaster
          value: '0'
        - name: priority_high
          value: '0'
        - name: priority_information
          value: '0'
        - name: priority_not_classified
          value: '0'
        - name: priority_warning
          value: '0'
        - name: retry
          value: '60'
        - name: title
          value: '{ALERT.SUBJECT}'
        - name: token
          value: '<PUSHOVER TOKEN HERE>'
        - name: triggerid
          value: '{TRIGGER.ID}'
        - name: url
          value: '{$ZABBIX.URL}'
        - name: url_title
          value: Zabbix
        - name: user
          value: '{ALERT.SENDTO}'
      status: DISABLED
      max_sessions: '0'
      script: |
        try {
            var params = JSON.parse(value),
                request = new HttpRequest(),
                data,
                response,
                severities = [
                    {name: 'not_classified', color: '#97AAB3'},
                    {name: 'information', color: '#7499FF'},
                    {name: 'warning', color: '#FFC859'},
                    {name: 'average', color: '#FFA059'},
                    {name: 'high', color: '#E97659'},
                    {name: 'disaster', color: '#E45959'},
                    {name: 'resolved', color: '#009900'},
                    {name: 'default', color: '#000000'}
                ],
                priority;
        
            if (typeof params.HTTPProxy === 'string' && params.HTTPProxy.trim() !== '') {
                request.setProxy(params.HTTPProxy);
            }
    
            if ([0, 1, 2, 3].indexOf(parseInt(params.event_source)) === -1) {
                throw 'Incorrect "event_source" parameter given: "' + params.event_source + '".\nMust be 0-3.';
            }
       
            if (params.event_value !== '0' && params.event_value !== '1'
                && (params.event_source === '0' || params.event_source === '3')) {
                throw 'Incorrect "event_value" parameter given: ' + params.event_value + '\nMust be 0 or 1.';
            }
      
            if ([0, 1, 2, 3, 4, 5].indexOf(parseInt(params.event_nseverity)) === -1) {
                params.event_nseverity = '7';
            }
      
            if (params.event_value === '0') {
                params.event_nseverity = '6';
            }
     
            priority = params['priority_' + severities[params.event_nseverity].name] || params.priority_default;
      
            if (isNaN(priority) || priority < -2 || priority > 2) {
                throw '"priority" should be -2..2';
            }
      
            if (params.event_source === '0' && isNaN(params.triggerid)) {
                throw 'field "triggerid" is not a number';
            }
      
            if (isNaN(params.eventid)) {
                throw 'field "eventid" is not a number';
            }
      
            if (typeof params.message !== 'string' || params.message.trim() === '') {
                throw 'field "message" cannot be empty';
            }
        
            data = {
                token: params.token,
                user: params.user,
                title: params.title,
                message: params.message,
                url: (params.event_source === '0') 
                    ? params.url + '/tr_events.php?triggerid=' + params.triggerid + '&eventid=' + params.eventid
                    : params.url,
                url_title: params.url_title,
                priority: priority
            };
        
            if (priority == 2) {
                if (isNaN(params.retry) || params.retry < 30) {
                    throw 'field "retry" should be a number with value of at least 30 if "priority" is set to 2';
                }
       
                if (isNaN(params.expire) || params.expire > 10800) {
                    throw 'field "expire" should be a number with value of at most 10800 if "priority" is set to 2';
                }
        
                data.retry = params.retry;
                data.expire = params.expire;
            }
       
            data = JSON.stringify(data);
            Zabbix.log(4, '[ Pushover Webhook ] Sending request: ' + params.endpoint + '\n' + data);
    
            request.addHeader('Content-Type: application/json');
            response = request.post(params.endpoint, data);
       
            Zabbix.log(4, '[ Pushover Webhook ] Received response with status code ' + request.getStatus() + '\n' + response);
       
            if (response !== null) {
                try {
                    response = JSON.parse(response);
                }
                catch (error) {
                    Zabbix.log(4, '[ Pushover Webhook ] Failed to parse response received from Pushover');
                    response = null;
                }
            }
       
            if (request.getStatus() != 200 || response === null || typeof response !== 'object' || response.status !== 1) {
                if (response !== null && typeof response === 'object' && typeof response.errors === 'object'
                        && typeof response.errors[0] === 'string') {
                    throw response.errors[0];
                }
                else {
                    throw 'Unknown error. Check debug log for more information.';
                }
            }
        
            return 'OK';
        }
        catch (error) {
            Zabbix.log(4, '[ Pushover Webhook ] Pushover notification failed: ' + error);
            throw 'Pushover notification failed: ' + error;
        }
      description: |
        Consulte o guia de configuração aqui: https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/pushover
        
        Defina o parâmetro token com a chave do seu aplicativo Pushover.
        Ao atribuir o meio Pushover ao usuário do Zabbix - adicione a chave do usuário no campo enviar para.
      message_templates:
        - event_source: TRIGGERS
          operation_mode: PROBLEM
          subject: 'Problema: {EVENT.NAME}'
          message: |
            Problema iniciado às {EVENT.TIME} em {EVENT.DATE}
            Nome do problema: {EVENT.NAME}
            Host: {HOST.NAME}
            Severidade: {EVENT.SEVERITY}
            Dados operacionais: {EVENT.OPDATA}
            ID do problema original: {EVENT.ID}
            {TRIGGER.URL}
        - event_source: TRIGGERS
          operation_mode: RECOVERY
          subject: 'Resolvido em {EVENT.DURATION}: {EVENT.NAME}'
          message: |
            O problema foi resolvido às {EVENT.RECOVERY.TIME} em {EVENT.RECOVERY.DATE}
            Nome do problema: {EVENT.NAME}
            Duração do problema: {EVENT.DURATION}
            Host: {HOST.NAME}
            Severidade: {EVENT.SEVERITY}
            ID do problema original: {EVENT.ID}
            {TRIGGER.URL}
        - event_source: TRIGGERS
          operation_mode: UPDATE
          subject: 'Problema atualizado em {EVENT.AGE}: {EVENT.NAME}'
          message: |
            {USER.FULLNAME} {EVENT.UPDATE.ACTION} problema em {EVENT.UPDATE.DATE} {EVENT.UPDATE.TIME}.
            {EVENT.UPDATE.MESSAGE}
          
            O status atual do problema é {EVENT.STATUS}, idade é {EVENT.AGE}, reconhecido: {EVENT.ACK.STATUS}.
        - event_source: DISCOVERY
          operation_mode: PROBLEM
          subject: 'Descoberta: {DISCOVERY.DEVICE.STATUS} {DISCOVERY.DEVICE.IPADDRESS}'
          message: |
            Regra de descoberta: {DISCOVERY.RULE.NAME}
           
            IP do dispositivo: {DISCOVERY.DEVICE.IPADDRESS}
            DNS do dispositivo: {DISCOVERY.DEVICE.DNS}
            Status do dispositivo: {DISCOVERY.DEVICE.STATUS}
            Uptime do dispositivo: {DISCOVERY.DEVICE.UPTIME}
            
            Nome do serviço do dispositivo: {DISCOVERY.SERVICE.NAME}
            Porta do serviço do dispositivo: {DISCOVERY.SERVICE.PORT}
            Status do serviço do dispositivo: {DISCOVERY.SERVICE.STATUS}
            Uptime do serviço do dispositivo: {DISCOVERY.SERVICE.UPTIME}
        - event_source: AUTOREGISTRATION
          operation_mode: PROBLEM
          subject: 'Autoregistro: {HOST.HOST}'
          message: |
            Nome do host: {HOST.HOST}
            IP do host: {HOST.IP}
            Porta do agent: {HOST.PORT}
```

[comment]: # ({/b37f7e71-480f411a})

[comment]: # ({5f52b0c3-f0190043})
#### Elementos exportados

Os elementos exportados são explicados na tabela abaixo.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|name|<|string|(obrigatório) Nome do tipo de mídia.|
|type|<|string|(obrigatório) Transporte usado pelo tipo de mídia.<br>Valores possíveis:^[1](#footnotes)^ EMAIL (0), SMS (1), SCRIPT (2), WEBHOOK (4).|
|status|<|string|Se o tipo de mídia está habilitado.<br>Valores possíveis:^[1](#footnotes)^ ENABLED (0, padrão), DISABLED (1)|
|max\_sessions|<|integer|O número máximo de alertas que podem ser processados em paralelo.<br>Valores possíveis para SMS:^[1](#footnotes)^ 1 (padrão).<br>Valores possíveis para outros tipos de mídia:^[1](#footnotes)^ 0-100 (onde 0 - ilimitado).|
|attempts|<|integer|O número máximo de tentativas para enviar um alerta.<br>Valores possíveis:^[1](#footnotes)^ 1-10 (padrão: 3).|
|attempt\_interval|<|string|O intervalo (usando segundos ou [sufixo de tempo](/manual/appendix/suffixes#time-suffixes)) entre as tentativas de repetição.<br>Valores possíveis:^[1](#footnotes)^ 0-60s (padrão: 10s).|
|description|<|string|Descrição do tipo de mídia.|
|message\_templates|<| |Elemento raiz para modelos de mensagem do tipo de mídia.|
|<|event\_source|string|(obrigatório) Fonte do evento.<br>Valores possíveis:^[1](#footnotes)^ TRIGGERS (0), DISCOVERY (1), AUTOREGISTRATION (2), INTERNAL (3), SERVICE (4).|
|^|operation\_mode|string|Modo de operação.<br>Valores possíveis:^[1](#footnotes)^ PROBLEM (0), RECOVERY (1), UPDATE (2).|
|^|subject|string|Assunto da mensagem.|
|^|message|string|Corpo da mensagem.|

::: noteclassic
Veja também: [Objeto media type](/manual/api/reference/mediatype/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/5f52b0c3-f0190043})

[comment]: # ({7272ec20-f8c574e0})
**Email**

Os seguintes elementos adicionais são exportados apenas para o tipo de mídia *Email*.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|provider|<|string|Provedor de email.|
|smtp\_server|<|string|Servidor SMTP.|
|smtp\_port|<|integer|Porta do servidor SMTP para conectar.<br>Padrão: 25.|
|smtp\_helo|<|string|SMTP helo.|
|smtp\_email|<|string|Endereço de email a partir do qual as notificações serão enviadas.|
|smtp\_security|<|string|Nível de segurança da conexão SMTP a ser usado.<br>Valores possíveis:^[1](#footnotes)^ NONE (0, padrão), STARTTLS (1), SSL\_OR\_TLS (2).|
|smtp\_verify\_host|<|string|Verificação de host SSL para SMTP.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|smtp\_verify\_peer|<|string|Verificação de peer SSL para SMTP.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|smtp\_authentication|<|string|Método de autenticação SMTP a ser usado.<br>Valores possíveis:^[1](#footnotes)^ NONE (0, padrão), PASSWORD (1).|
|username|<|string|Nome de usuário.|
|password|<|string|Senha de autenticação.|
|message\_format|<|string|Formato da mensagem.<br>Valores possíveis:^[1](#footnotes)^ TEXT (0), HTML (1, padrão).|

::: noteclassic
Veja também: [Objeto Media type](/manual/api/reference/mediatype/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/7272ec20-f8c574e0})

[comment]: # ({0c1541c3-bb543a21})
**SMS**

Os seguintes elementos adicionais são exportados apenas para o tipo de mídia *SMS*.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|gsm\_modem|<|string|(obrigatório) Nome do dispositivo serial do modem GSM.|

::: noteclassic
Veja também: [Objeto de tipo de mídia](/manual/api/reference/mediatype/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/0c1541c3-bb543a21})

[comment]: # ({a2dd5866-fdd6388b})
**Script**

Os seguintes elementos adicionais são exportados apenas para o tipo de mídia *Script*.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|script name|<|string|(obrigatório) Nome do script.|
|parameters|<| |Elemento raiz para parâmetros do script.|
|<|sortorder|string|(obrigatório) Ordem dos parâmetros do script passados para o script como argumentos de linha de comando.|
|^|value|string|Valor do parâmetro do script.|

::: noteclassic
Veja também: [Objeto media type](/manual/api/reference/mediatype/object) (consulte a propriedade relevante com o mesmo nome).
:::

[comment]: # ({/a2dd5866-fdd6388b})

[comment]: # ({28dc7d8d-7429c5ea})
**Webhook**

Os seguintes elementos adicionais são exportados apenas para o tipo de mídia *Webhook*.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|script|<|string|Script.|
|timeout|<|string|Intervalo de tempo limite para requisição HTTP do script Javascript.<br>Valores possíveis:^[1](#footnotes)^ 1-60s (padrão: 30s).|
|process\_tags|<|string|Se as tags retornadas devem ser processadas.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|show\_event\_menu|<|string|Indica a presença de uma entrada no menu de eventos se a macro {EVENT.TAGS.\*} foi resolvida com sucesso nos campos `event_menu_url` e `event_menu_name`.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|event\_menu\_url|<|string|URL da entrada do menu de eventos. Suporta a macro {EVENT.TAGS.\*}.|
|event\_menu\_name|<|string|Nome da entrada do menu de eventos. Suporta a macro {EVENT.TAGS.\*}.|
|parameters|<| |Elemento raiz para parâmetros do tipo de mídia webhook.|
|<|name|string|(obrigatório) Nome do parâmetro do webhook.|
|^|value|string|Valor do parâmetro do webhook.|

::: noteclassic
Veja também: [Objeto media type](/manual/api/reference/mediatype/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/28dc7d8d-7429c5ea})

[comment]: # ({74389cfd-c1b1c6ab})
#### Notas de rodapé

^1^ Os valores inteiros da API entre colchetes, por exemplo, ENABLED (0), são mencionados apenas para referência.
Para obter mais informações, consulte a página do objeto da API vinculada na entrada da tabela ou no final de cada seção.

[comment]: # ({/74389cfd-c1b1c6ab})
