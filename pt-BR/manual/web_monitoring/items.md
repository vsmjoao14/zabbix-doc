[comment]: # ({a3537eda-a3537eda})
# 1 Itens de monitoramento web

[comment]: # ({/a3537eda-a3537eda})

[comment]: # ({7f39438f-7f39438f})
#### Visão geral

Alguns novos itens são automaticamente adicionados ao monitoramento quando 
cenários web são criados.

Todos os itens herdam etiquetas do cenário web.

[comment]: # ({/7f39438f-7f39438f})

[comment]: # ({0eb34887-6bf9e7b2})
#### Itens de cenário

Assim que um cenário é criado, o Zabbix adiciona automaticamente os seguintes itens para monitoramento.

|Item|Descrição|
|----|-----------|
|*Velocidade de download do cenário <Scenario>*|Este item coletará informações sobre a velocidade de download (bytes por segundo) de todo o cenário, ou seja, a média de todos os passos.<br>Chave do item: web.test.in\[Scenario,,bps\]<br>Tipo: *Numérico(flutuante)*|
|*Passo com falha do cenário <Scenario>*|Este item exibirá o número do passo que falhou no cenário. Se todos os passos forem executados com sucesso, 0 será retornado.<br>Chave do item: web.test.fail\[Scenario\]<br>Tipo: *Numérico(não assinado)*|
|*Última mensagem de erro do cenário <Scenario>*|Este item retorna o texto da última mensagem de erro do cenário. Um novo valor é armazenado apenas se o cenário tiver um passo com falha. Se todos os passos estiverem ok, nenhum novo valor será coletado.<br>Chave do item: web.test.error\[Scenario\]<br>Tipo: *Caracter*|

O nome real do cenário será usado em vez de "Scenario".

::: noteclassic
Se o nome do cenário contiver [macros de usuário](/manual/config/macros/user_macros), essas macros permanecerão não resolvidas nos nomes dos itens de monitoramento web.
<br><br>
Se o nome do cenário começar com aspas duplas ou contiver uma vírgula ou colchete, ele será devidamente citado nas chaves dos itens.
Nos outros casos, nenhuma citação adicional será realizada.
:::

::: noteclassic
Os itens de monitoramento web são adicionados com 30 dias de histórico e 90 dias de retenção de tendências.
:::

Esses itens podem ser usados para criar triggers e definir condições de notificação.

[comment]: # ({/0eb34887-6bf9e7b2})

[comment]: # ({38a780ad-38a780ad})
##### Exemplo 1

Para criar um gatilho "Cenário web falhou", você pode definir uma expressão de 
gatilho:

    last(/host/web.test.fail[Cenário])<>0

Certifique-se de substituir 'Cenário' com o nome real de seu cenário.

[comment]: # ({/38a780ad-38a780ad})

[comment]: # ({1f198e97-1f198e97})
##### Exemplo 2

Para criar um gatilho "Cenário web falhou" com uma descrição de problema útil 
no nome do gatilho, você pode definir um gatilho com nome:

    Cenário web "Cenário" falhou: {ITEM.VALUE}

e expressão de gatilho:

    length(last(/host/web.test.error[Cenário]))>0 and last(/host/web.test.fail[Cenário])>0

Certifique-se de substituir 'Cenário' com o nome real de seu cenário.

[comment]: # ({/1f198e97-1f198e97})

[comment]: # ({abd173df-abd173df})
##### Exemplo 3

Para criar um gatilho "Aplicação web está lenta", você pode definir uma expressão de 
gatilho:

    last(/host/web.test.in[Cenário,,bps])<10000

Certifique-se de substituir 'Cenário' com o nome real de seu cenário.

[comment]: # ({/abd173df-abd173df})

[comment]: # ({fc2e76a2-fc2e76a2})
#### Itens de etapa de cenário

Assim que uma etapa é criada, o Zabbix automaticamente adiciona os seguintes 
itens para monitoramento.

|Item|Descrição|
|----|-----------|
|*Velocidade de download para a etapa <Etapa> do cenário <Cenário>*|Este item coletará informações sobre a velocidade de download (bytes por segundo) da etapa.<br>Chave de item: web.test.in\[Cenário,Step,bps\]<br>Tipo: *Numérico(float)*|
|*Tempo de resposta para a etapa <Etapa> do cenário <Cenário>*|Este item coletará informações sobre o tempo de resposta da etapa em segundos. O tempo de resposta é contado do início da requisição até todas as informações terem sido transferidas.<br>Chave de item: web.test.time\[Cenário,Step,resp\]<br>Tipo: *Numérico(float)*|
|*Código de resposta para a etapa <Etapa> do cenário <Cenário>*|Este item coletará códigos de resposta da etapa.<br>Chave de item: web.test.rspcode\[Cenário,Step\]<br>Tipo: *Numérico(unsigned)*|

O cenário atual e nomes de etapa serão usados em vez de "Cenário" e 
"Etapa" respectivamente.

::: noteclassic
Os itens de monitoramento web são adicionados com um período de retenção de 
30 dias para histórico e 90 dias para tendência.
:::

::: noteclassic
Se o nome do cenário iniciar com uma aspa dupla ou contém vírgula ou 
colchete, ele será apropriadamente quotado na chaves de item. Em outros 
casos ele não será quotado.
:::

Estes itens podem ser usados para criar gatilhos e definir condições de 
notificação. Por exemplo, para criar um gatilho "Autenticação Zabbix GUI 
está muito lenta", você pode definir uma expressão de gatilho:

    last(/zabbix/web.test.time[ZABBIX GUI,Login,resp])>3

[comment]: # ({/fc2e76a2-fc2e76a2})
