[comment]: # ({bbb0e074-bbb0e074})
# 5 Escalações

[comment]: # ({/bbb0e074-bbb0e074})

[comment]: # ({3bb564c1-3bb564c1})
#### Visão geral

Com os escalonamentos, você pode criar cenários personalizados para envio
notificações ou execução de comandos remotos.

Em termos práticos significa que:

- Os usuários podem ser informados sobre novos problemas imediatamente
- As notificações podem ser repetidas até que o problema seja resolvido
- O envio de uma notificação pode ser atrasado
- As notificações podem ser escaladas para outro grupo de usuários "superior"
- Comandos remotos podem ser executados imediatamente ou quando um problema não é
    resolvido por um longo período

As ações são escalonadas com base na **etapa de escalonamento**. Cada passo tem um
duração no tempo.

Você pode definir a duração padrão e uma duração personalizada de um
passo individual. A duração mínima de uma etapa de escalonamento é de 60
segundos.

Você pode iniciar ações, como enviar notificações ou executar
comandos, a partir de qualquer etapa. O primeiro passo é para ações imediatas. Se você quiser
para atrasar uma ação, você pode atribuí-la a uma etapa posterior. Para cada passo,
várias ações podem ser definidas.

O número de etapas de escalonamento não é limitado.

Os escalonamentos são definidos ao [configurar um
operação](operação#configuração_an_operação). As escalações são
suportado apenas para operações problemáticas, não para recuperação.

[comment]: # ({/3bb564c1-3bb564c1})

[comment]: # ({362c7cc2-362c7cc2})
##### Aspectos diversos do comportamento de escalação

Vamos considerar o que acontece em diferentes circunstâncias se uma ação
contém várias etapas de escalonamento.

|Situação|Comportamento|
|---------|--------|
|*O host em questão entra em manutenção após o envio da notificação inicial do problema*|Dependendo da configuração *Pausar operações para problemas suprimidos* na ação [configuração](/manual/config/notifications/action/operation#configuring_an_operation), todos as etapas de escalonamento restantes são executadas com um atraso causado pelo período de manutenção ou sem atraso. Um período de manutenção não cancela as operações.|
|*O período de tempo definido na condição de ação **Período de tempo** termina após o envio da notificação inicial*|Todas as etapas de escalonamento restantes são executadas. A condição *Período de tempo* não pode interromper as operações; tem efeito em relação a quando as ações são iniciadas/não iniciadas, não as operações.|
|*Um problema começa durante a manutenção e continua (não é resolvido) após o término da manutenção*|Dependendo da configuração *Pausar operações para problemas suprimidos* na ação [configuração](/manual/config/notifications/action/operation#configuring_an_operation), todas as etapas de escalonamento são executadas a partir do momento em que a manutenção termina ou imediatamente.|
|*Um problema começa durante uma manutenção sem dados e continua (não é resolvido) após o término da manutenção*|Ele deve aguardar o disparo do gatilho, antes que todas as etapas de escalonamento sejam executadas.|
|*Diferentes escalações seguem em sucessão e sobreposição*|A execução de cada nova escalação substitui a escalação anterior, mas para pelo menos uma etapa de escalação que é sempre executada na escalação anterior. Esse comportamento é relevante em ações em eventos que são criados com TODA avaliação de problema do gatilho.|
|*Durante um escalonamento em andamento (como uma mensagem sendo enviada), com base em qualquer tipo de evento:<br>- a ação é desativada<br>Com base no evento acionador:<br>- o acionador é desabilitado<br>- o host ou item está desabilitado<br>Com base no evento interno sobre gatilhos:<br>- o gatilho está desabilitado<br>Com base no evento interno sobre itens/regras de descoberta de baixo nível:<br>- o item está desabilitado<br> >- o host está desabilitado*|A mensagem em andamento é enviada e mais uma mensagem no escalonamento é enviada. A mensagem de acompanhamento terá o texto de cancelamento no início do corpo da mensagem (*NOTA: Escalação cancelada*) nomeando o motivo (por exemplo, *NOTA: Escalação cancelada: ação '<Nome da ação>' desabilitada*). Desta forma o destinatário é informado que o escalonamento foi cancelado e não serão executadas mais etapas. Esta mensagem é enviada para todos que receberam as notificações anteriormente. O motivo do cancelamento também é registrado no arquivo de log do servidor (começando em [Debug Level](/manual/appendix/config/zabbix_server) 3=Aviso).<br><br>Observe que a mensagem *Escalação cancelada* também é enviado se as operações forem concluídas, mas as operações de recuperação estiverem configuradas e ainda não forem executadas.|
|*Durante uma escalação em andamento (como uma mensagem sendo enviada), a ação é excluída*|Não são enviadas mais mensagens. As informações são registradas no arquivo de log do servidor (começando em [Debug Level](/manual/appendix/config/zabbix_server) 3=Aviso), por exemplo: `escalação cancelada: ação id:334 excluído`|

[comment]: # ({/362c7cc2-362c7cc2})

[comment]: # ({187988b1-187988b1})
#### Exemplos de escalonamento

[comment]: # ({/187988b1-187988b1})

[comment]: # ({4d3a4940-0e2a0e62})
##### Exemplo 1

Enviando uma notificação repetida a cada 30 minutos (5 vezes no total)
para um grupo "Administradores MySQL". Para configurar:

-   Na aba *Operações*, defina a *Duração padrão do passo da operação* como "30m" (30 minutos).
-   Defina os *Passos* da escalonamento de "1" a "5".
-   Selecione o grupo "Administradores MySQL" como destinatário da mensagem.

![](../../../../../assets/en/manual/config/escalations_a.png){width="600"}

As notificações serão enviadas às 0:00, 0:30, 1:00, 1:30, 2:00 horas após
o início do problema (a menos, é claro, que o problema seja resolvido antes).

Se o problema for resolvido e uma mensagem de recuperação estiver configurada, ela será
enviada para aqueles que receberam pelo menos uma mensagem de problema dentro deste
cenário de escalonamento.

::: noteclassic
Se o trigger que gerou um escalonamento ativo for
desabilitado, o Zabbix envia uma mensagem informativa sobre isso para todos que
já receberam notificações.
:::

[comment]: # ({/4d3a4940-0e2a0e62})

[comment]: # ({514a38fa-9f5d0fb5})
##### Exemplo 2

Enviando uma notificação atrasada sobre um problema de longa duração. Para configurar:

-   Na guia *Operações*, defina a *Duração padrão da etapa de operação* como "10h" (10 horas).
-   Defina as *Etapas* da escalonamento de "2" a "2".

![](../../../../../assets/en/manual/config/escalations_b.png){width="600"}

Uma notificação só será enviada na Etapa 2 do cenário de escalonamento, ou 10 horas após o início do problema.

Você pode personalizar o texto da mensagem para algo como "O problema tem mais de 10 horas".

[comment]: # ({/514a38fa-9f5d0fb5})

[comment]: # ({d6340061-2f4800fa})
##### Exemplo 3

Escalando o problema para o Chefe.

No primeiro exemplo acima, configuramos o envio periódico de mensagens
para os administradores do MySQL. Neste caso, os administradores receberão quatro
mensagens antes que o problema seja escalado para o Gerente de Banco de Dados.
Observe que o gerente receberá uma mensagem apenas se o problema ainda não tiver sido
reconhecido, presumivelmente ninguém está trabalhando nele.

![](../../../../../assets/en/manual/config/escalations_c.png){width="600"}

Detalhes da Operação 2:

![](../../../../../assets/en/manual/config/escalations_cc.png){width="600"}

Observe o uso da macro {ESC.HISTORY} na mensagem personalizada. A macro
conterá informações sobre todas as etapas executadas anteriormente nesta
escalação, como notificações enviadas e comandos executados.

[comment]: # ({/d6340061-2f4800fa})

[comment]: # ({aba91a40-aba91a40})
##### Exemplo 4

Um cenário mais complexo. Após várias mensagens para administradores do MySQL
e escalação para o gerente, o Zabbix tentará reiniciar o MySQL
base de dados. Isso acontecerá se o problema persistir por 2:30 horas e
não foi reconhecido.

Se o problema persistir, após mais 30 minutos o Zabbix enviará um
mensagem para todos os usuários convidados.

Se isso não ajudar, depois de mais uma hora o Zabbix irá reiniciar o servidor com
o banco de dados MySQL (segundo comando remoto) usando comandos IPMI.

![](../../../../../assets/en/manual/config/escalations_d.png){width="600"}

[comment]: # ({/aba91a40-aba91a40})

[comment]: # ({939c3ed9-919f413f})
##### Exemplo 5

Uma escalada com várias operações que possuem intervalos de etapas sobrepostos e intervalos personalizados. A duração padrão da etapa da operação é de 30 minutos.

![](../../../../../assets/en/manual/config/escalations_e.png){width="600"}

As notificações serão enviadas da seguinte forma:

-   Para os administradores do MySQL às 0:00, 0:30, 1:00 e 1:30 após o início do problema.
-   Para o gerente do banco de dados às 2:00 e 2:10 (a duração da etapa personalizada mais curta de 10 minutos definida na operação subsequente substitui a duração da etapa mais longa de 1 hora configurada aqui, conforme descrito em [Detalhes da operação](/manual/config/notifications/action/operation#operation-details) para *Duração da etapa* quando as etapas se sobrepõem).
-   Para os administradores do Zabbix às 2:00, 2:10 e 2:20 após o início do problema (a duração da etapa personalizada de 10 minutos é aplicada).
-   Para usuários convidados às 4:00 após o início do problema (a duração padrão da etapa de 30 minutos entra em vigor entre as etapas 8 e 11).

[comment]: # ({/939c3ed9-919f413f})
