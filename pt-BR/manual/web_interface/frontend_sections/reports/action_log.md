[comment]: # ({7d551978-7d551978})
### 6 Log de ações

[comment]: # ({/7d551978-7d551978})

[comment]: # ({d91d0806-8be899f9})
#### Visão geral

Na seção *Relatórios → Log de ações*, os usuários podem visualizar detalhes das operações (notificações, comandos remotos) executadas dentro de uma ação.

![](../../../../../assets/en/manual/web_interface/action_log2.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Hora*|Carimbo de data/hora da operação.|
|*Ação*|Nome da ação que causou as operações.|
|*Tipo de mídia*|Tipo de mídia (por exemplo, Email, Jira, etc.) usado para enviar uma notificação.<br>Para operações que executaram comandos remotos, esta coluna ficará vazia.|
|*Destinatário*|Informações sobre o destinatário da notificação - nome de usuário, nome e sobrenome (entre parênteses) e informações adicionais dependendo do tipo de mídia (e-mail, nome de usuário, etc.).<br>Para operações que executaram comandos remotos, esta coluna ficará vazia.|
|*Mensagem*|O conteúdo da mensagem, comando remoto ou nome do script global.<br>Um comando remoto é separado do host de destino com dois pontos: `<host>:<comando>`. Por exemplo, se o comando remoto foi executado no Zabbix server, então a informação terá o seguinte formato: `Zabbix server:<comando>`.|
|*Status*|Status da operação:<br>*Em andamento* - operação de envio de notificação está em andamento (o número restante de vezes que o server tentará enviar a notificação também é exibido)<br>*Enviado* - notificação foi enviada<br>*Executado* - comando remoto foi executado<br>*Falhou* - operação não foi concluída|
|*Info*|Informações de erro (se houver) relacionadas à execução da operação.|

[comment]: # ({/d91d0806-8be899f9})

[comment]: # ({42aad5c7-d84e7bb0})
#### Botões

O botão no canto superior direito da página oferece a seguinte opção:

|   |   |
|--|--------|
|![](../../../../../assets/en/manual/web_interface/button_csv.png)|Exporta os registros do log de ações da página atual para um arquivo CSV. Se um filtro for aplicado, apenas os registros filtrados serão exportados.<br>No arquivo CSV exportado, as colunas "Destinatário" e "Mensagem" são divididas em várias colunas - "Nome de usuário Zabbix do destinatário", "Nome do destinatário", "Sobrenome do destinatário", "Destinatário" e "Assunto", "Mensagem", "Comando".|

[comment]: # ({/42aad5c7-d84e7bb0})

[comment]: # ({43fe4556-accea306})
#### Usando o filtro

O filtro está localizado abaixo da barra *Log de ações*.
Ele pode ser aberto e recolhido clicando na guia *Filtro* no canto superior direito da página.

![](../../../../../assets/en/manual/web_interface/action_log_filter.png){width="600"}

Você pode usar o filtro para restringir os registros por destinatários de notificações, ações, tipos de mídia, status
ou pelo conteúdo da mensagem/comando remoto (*String de pesquisa*).
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

[comment]: # ({/43fe4556-accea306})

[comment]: # ({cb44f7b2-3eac5e48})
#### Seletor de período de tempo

O [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) permite selecionar períodos frequentemente necessários com um clique do mouse.
O seletor de *Período de tempo* pode ser expandido e recolhido clicando na guia *Período de tempo* ao lado do filtro.

[comment]: # ({/cb44f7b2-3eac5e48})
