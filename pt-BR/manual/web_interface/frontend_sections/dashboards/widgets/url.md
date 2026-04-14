[comment]: # ({935965bf-8f310831})
# 29 URL

[comment]: # ({/935965bf-8f310831})

[comment]: # ({de63a307-de63a307})
#### Visão geral

Este widget exibe o conteúdo recuperado da URL especificada.

[comment]: # ({/de63a307-de63a307})

[comment]: # ({4a57b058-b6837968})
#### Configuração

Para configurar, selecione *URL* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/url.png)

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*URL*|Digite a URL a ser exibida (até 2048 caracteres).<br>URLs externas devem começar com `http://` ou `https://`.<br>URLs internas suportam caminhos relativos (por exemplo, `zabbix.php?action=report.status`).<br>Macros {HOST.\*} são suportadas.|
|*Substituir host*|Selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|

::: noteimportant
Os navegadores podem não carregar uma página HTTP configurada no widget se o frontend do Zabbix for acessado via HTTPS.
:::

[comment]: # ({/4a57b058-b6837968})
