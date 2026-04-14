[comment]: # ({aa1f9956-aa1f9956})
# 1 Condições

[comment]: # ({/aa1f9956-aa1f9956})

[comment]: # ({6ef58449-6ef58449})
#### Visão geral

É possível definir que uma ação seja executada somente se o evento corresponder a um conjunto definido de condições. As condições são definidas ao configurar a [ação](/manual/config/notifications/action#configuring_an_action).

A correspondência de condições diferencia maiúsculas de minúsculas.

[comment]: # ({/6ef58449-6ef58449})

[comment]: # ({20eba521-6e7e1ac8})
#### Ações de trigger

As seguintes condições podem ser usadas em ações baseadas em trigger:

|Tipo de condição|Operadores suportados|Descrição|
|--|--|------|
|*Grupo de hosts*|igual<br>não igual|Especifique grupos de hosts ou grupos de hosts a serem excluídos.<br>**igual** - o evento pertence a este grupo de hosts.<br>**não igual** - o evento não pertence a este grupo de hosts.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados. Para especificar apenas o grupo pai, todos os grupos aninhados devem ser definidos adicionalmente com o operador **não igual**.|
|*Template*|igual<br>não igual|Especifique templates ou templates a serem excluídos.<br>**igual** - o evento pertence a uma trigger herdada deste template.<br>**não igual** - o evento não pertence a uma trigger herdada deste template.|
|*Host*|igual<br>não igual|Especifique hosts ou hosts a serem excluídos.<br>**igual** - o evento pertence a este host.<br>**não igual** - o evento não pertence a este host.|
|*Nome da tag*|igual<br>não igual<br>contém<br>não contém|Especifique a tag do evento ou a tag do evento a ser excluída.<br>**igual** - o evento possui esta tag.<br>**não igual** - o evento não possui esta tag.<br>**contém** - o evento possui uma tag contendo esta string.<br>**não contém** - o evento não possui uma tag contendo esta string.|
|*Valor da tag*|igual<br>não igual<br>contém<br>não contém|Especifique a combinação de tag e valor do evento ou a combinação de tag e valor a ser excluída.<br>**igual** - o evento possui esta tag e valor.<br>**não igual** - o evento não possui esta tag e valor.<br>**contém** - o evento possui uma tag e valor contendo estas strings.<br>**não contém** - o evento não possui uma tag e valor contendo estas strings.|
|*Trigger*|igual<br>não igual|Especifique triggers ou triggers a serem excluídas.<br>**igual** - o evento é gerado por esta trigger.<br>**não igual** - o evento é gerado por qualquer outra trigger, exceto esta.|
|*Nome do evento*|contém<br>não contém|Especifique uma string no nome do evento gerado pela trigger ou uma string a ser excluída. Por padrão, o nome do evento corresponde ao nome da trigger, a menos que um nome de evento personalizado seja especificado na [configuração da trigger](/manual/config/triggers/trigger).<br>**contém** - o nome do evento contém esta string.<br>**não contém** - esta string é excluída do nome do evento.<br>Nota: O valor inserido será comparado ao nome do evento com todas as macros expandidas.|
|*Severidade da trigger*|igual<br>não igual<br>é maior ou igual<br>é menor ou igual|Especifique a severidade da trigger.<br>**igual** - igual à severidade da trigger.<br>**não igual** - diferente da severidade da trigger.<br>**é maior ou igual** - maior ou igual à severidade da trigger.<br>**é menor ou igual** - menor ou igual à severidade da trigger.|
|*Período de tempo*|em<br>não em|Especifique um período de tempo ou um período de tempo a ser excluído.<br>**em** - o horário do evento está dentro do período de tempo.<br>**não em** - o horário do evento não está dentro do período de tempo.<br>Veja a página de [especificação do período de tempo](/manual/appendix/time_period) para descrição do formato.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*O problema está suprimido*|não<br>sim|Especifique se o problema está suprimido (não exibido) devido à manutenção do host.<br>**não** - o problema não está suprimido.<br>**sim** - o problema está suprimido.<br>|

[comment]: # ({/20eba521-6e7e1ac8})

[comment]: # ({7b3ee1a4-79be7a27})
#### Ações de serviço

As seguintes condições podem ser usadas em ações de serviço:

|Tipo de condição|Operadores suportados|Descrição|
|--|--|------|
|*Serviço*|igual<br>não é igual|Especifique um serviço ou um serviço a ser excluído.<br>**igual** - o evento pertence a este serviço.<br>**não é igual** - o evento não pertence a este serviço.<br>Especificar um serviço pai seleciona implicitamente todos os serviços filhos. Para especificar apenas o serviço pai, todos os serviços aninhados devem ser definidos adicionalmente com o operador **não é igual**.|
|*Nome do serviço*|contém<br>não contém|Especifique uma string no nome do serviço ou uma string a ser excluída.<br>**contém** - o evento é gerado por um serviço que contém esta string no nome.<br>**não contém** - esta string não pode ser encontrada no nome do serviço.|
|*Nome da tag do serviço*|igual<br>não é igual<br>contém<br>não contém|Especifique uma tag de evento ou uma tag de evento a ser excluída. As tags de evento de serviço podem ser definidas na seção de configuração do serviço *Tags*.<br>**igual** - o evento possui esta tag.<br>**não é igual** - o evento não possui esta tag.<br>**contém** - o evento possui uma tag contendo esta string.<br>**não contém** - o evento não possui uma tag contendo esta string.|
|*Valor da tag do serviço*|igual<br>não é igual<br>contém<br>não contém|Especifique uma combinação de tag e valor de evento ou uma combinação de tag e valor a ser excluída. As tags de evento de serviço podem ser definidas na seção de configuração do serviço *Tags*.<br>**igual** - o evento possui esta tag e valor.<br>**não é igual** - o evento não possui esta tag e valor.<br>**contém** - o evento possui uma tag e valor contendo essas strings.<br>**não contém** - o evento não possui uma tag e valor contendo essas strings.|

:::noteimportant
Certifique-se de definir [modelos de mensagem](/manual/config/notifications/media#overview) para ações de serviço no menu *Alertas → Tipos de mídia*.
Caso contrário, as notificações não serão enviadas.
:::

[comment]: # ({/7b3ee1a4-79be7a27})

[comment]: # ({61a8ddaf-6df27208})
#### Ações de descoberta

As seguintes condições podem ser usadas em eventos baseados em descoberta:

|Tipo de condição|Operadores suportados|Descrição|
|--|--|------|
|*Host IP*|equals<br>does not equal|Especifique um intervalo de endereços IP ou um intervalo a ser excluído para um host descoberto.<br>**equals** - o IP do host está no intervalo.<br>**does not equal** - o IP do host não está no intervalo.<br>Pode ter os seguintes formatos:<br>IP único: 192.168.1.33<br>Intervalo de endereços IP: 192.168.1-10.1-254<br>Máscara de IP: 192.168.4.0/24<br>Lista: 192.168.1.1-254, 192.168.2.1-100, 192.168.2.200, 192.168.4.0/24<br>Espaços no formato de lista são suportados.|
|*Service type*|equals<br>does not equal|Especifique um tipo de serviço de um serviço descoberto ou um tipo de serviço a ser excluído.<br>**equals** - corresponde ao serviço descoberto.<br>**does not equal** - não corresponde ao serviço descoberto.<br>Tipos de serviço disponíveis: SSH, LDAP, SMTP, FTP, HTTP, HTTPS, POP, NNTP, IMAP, TCP, Zabbix agent, SNMPv1 agent, SNMPv2 agent, SNMPv3 agent, ICMP ping, telnet.|
|*Service port*|equals<br>does not equal|Especifique um intervalo de portas TCP de um serviço descoberto ou um intervalo a ser excluído.<br>**equals** - a porta do serviço está no intervalo.<br>**does not equal** - a porta do serviço não está no intervalo.|
|*Discovery rule*|equals<br>does not equal|Especifique uma regra de descoberta ou uma regra de descoberta a ser excluída.<br>**equals** - usando esta regra de descoberta.<br>**does not equal** - usando qualquer outra regra de descoberta, exceto esta.|
|*Discovery check*|equals<br>does not equal|Especifique uma verificação de descoberta ou uma verificação de descoberta a ser excluída.<br>**equals** - usando esta verificação de descoberta.<br>**does not equal** - usando qualquer outra verificação de descoberta, exceto esta.|
|*Discovery object*|equals|Especifique o objeto descoberto.<br>**equals** - igual ao objeto descoberto (um dispositivo ou um serviço).|
|*Discovery status*|equals|**Up** - corresponde aos eventos 'Host Up' e 'Service Up'.<br>**Down** - corresponde aos eventos 'Host Down' e 'Service Down'.<br>**Discovered** - corresponde aos eventos 'Host Discovered' e 'Service Discovered'.<br>**Lost** - corresponde aos eventos 'Host Lost' e 'Service Lost'.|
|*Uptime/Downtime*|is greater than or equals<br>is less than or equals|Tempo de atividade para eventos 'Host Up' e 'Service Up'. Tempo de inatividade para eventos 'Host Down' e 'Service Down'.<br>**is greater than or equals** - é maior ou igual a. O parâmetro é dado em segundos.<br>**is less than or equals** - é menor ou igual a. O parâmetro é dado em segundos.|
|*Received value*|equals<br>does not equal<br>is greater than or equals<br>is less than or equals<br>contains<br>does not contain|Especifique o valor recebido de uma verificação de agent (Zabbix, SNMP) em uma regra de descoberta. Comparação de string. Se várias verificações de agent Zabbix ou SNMP forem configuradas para uma regra, os valores recebidos para cada uma delas serão verificados (cada verificação gera um novo evento que é comparado com todas as condições).<br>**equals** - igual ao valor.<br>**does not equal** - diferente do valor.<br>**is greater than or equals** - maior ou igual ao valor.<br>**is less than or equals** - menor ou igual ao valor.<br>**contains** - contém a substring. O parâmetro é dado como uma string.<br>**does not contain** - não contém a substring. O parâmetro é dado como uma string.|
|*Proxy*|equals<br>does not equal|Especifique um proxy ou um proxy a ser excluído.<br>**equals** - usando este proxy.<br>**does not equal** - usando qualquer outro proxy, exceto este.|

::: noteclassic
As verificações de serviço em uma regra de descoberta, que resultam em
eventos de descoberta, não ocorrem simultaneamente. Portanto, se
**vários** valores forem configurados para as condições `Service type`, `Service port` ou
`Received value` na ação, eles serão comparados a um
evento de descoberta por vez, mas **não** a vários eventos simultaneamente.
Como resultado, ações com vários valores para os mesmos tipos de verificação podem
não ser executadas corretamente.
:::

[comment]: # ({/61a8ddaf-6df27208})

[comment]: # ({8d65819c-e9b18b74})
#### Ações de autorregistro

As seguintes condições podem ser usadas em ações baseadas no autorregistro ativo do agent:

|Tipo de condição|Operadores suportados|Descrição|
|--|--|------|
|*Host metadata*|contains<br>does not contain<br>matches<br>does not match|Especifique a metadata do host ou a metadata do host a ser excluída.<br>**contains** - a metadata do host contém a string.<br>**does not contain** - a metadata do host não contém a string.<br>A metadata do host pode ser especificada em um [arquivo de configuração do agent](/manual/appendix/config/zabbix_agentd).<br>**matches** - a metadata do host corresponde à expressão regular.<br>**does not match** - a metadata do host não corresponde à expressão regular.|
|*Host name*|contains<br>does not contain<br>matches<br>does not match|Especifique um nome de host ou um nome de host a ser excluído.<br>**contains** - o nome do host contém a string.<br>**does not contain** - o nome do host não contém a string.<br>**matches** - o nome do host corresponde à expressão regular.<br>**does not match** - o nome do host não corresponde à expressão regular.|
|*Proxy*|equals<br>does not equal|Especifique um proxy ou um proxy a ser excluído.<br>**equals** - usando este proxy.<br>**does not equal** - usando qualquer outro proxy, exceto este.|

[comment]: # ({/8d65819c-e9b18b74})

[comment]: # ({0157cf2c-133d6ae1})
#### Ações de eventos internos

As seguintes condições podem ser definidas para ações baseadas em eventos internos:

|Tipo de condição|Operadores suportados|Descrição|
|--|--|------|
|*Tipo de evento*|igual|**Item em estado "não suportado"** - corresponde a eventos em que um item passa de um estado 'normal' para 'não suportado'.<br>**Regra de descoberta de baixo nível em estado "não suportado"** - corresponde a eventos em que uma regra de descoberta de baixo nível passa de um estado 'normal' para 'não suportado'.<br>**Trigger em estado "desconhecido"** - corresponde a eventos em que um trigger passa de um estado 'normal' para 'desconhecido'.|
|*Grupo de hosts*|igual<br>não é igual|Especifique grupos de hosts ou grupos de hosts a serem excluídos.<br>**igual** - o evento pertence a este grupo de hosts.<br>**não é igual** - o evento não pertence a este grupo de hosts.|
|*Nome da tag*|igual<br>não é igual<br>contém<br>não contém|Especifique a tag do evento ou a tag do evento a ser excluída.<br>**igual** - o evento possui esta tag.<br>**não é igual** - o evento não possui esta tag.<br>**contém** - o evento possui uma tag que contém esta string.<br>**não contém** - o evento não possui uma tag que contenha esta string.|
|*Valor da tag*|igual<br>não é igual<br>contém<br>não contém|Especifique a combinação de tag e valor do evento ou a combinação de tag e valor a ser excluída.<br>**igual** - o evento possui esta tag e valor.<br>**não é igual** - o evento não possui esta tag e valor.<br>**contém** - o evento possui uma tag e valor que contenham estas strings.<br>**não contém** - o evento não possui uma tag e valor que contenham estas strings.|
|*Template*|igual<br>não é igual|Especifique templates ou templates a serem excluídos.<br>**igual** - o evento pertence a um item/trigger/regra de descoberta de baixo nível herdado deste template.<br>**não é igual** - o evento não pertence a um item/trigger/regra de descoberta de baixo nível herdado deste template.|
|*Host*|igual<br>não é igual|Especifique hosts ou hosts a serem excluídos.<br>**igual** - o evento pertence a este host.<br>**não é igual** - o evento não pertence a este host.|

[comment]: # ({/0157cf2c-133d6ae1})

[comment]: # ({482db381-8c003f8b})
#### Tipo de cálculo

As seguintes opções de cálculo de condições estão disponíveis:

-   **E** - todas as condições devem ser atendidas

Observe que o uso do cálculo "E" não é permitido entre vários triggers
quando eles são selecionados como uma condição `Trigger=`. As ações só podem ser
executadas com base no evento de um trigger.

-   **Ou** - basta que uma condição seja atendida
-   **E/Ou** - combinação dos dois: E com tipos de condição diferentes e OU com o mesmo tipo de condição, por exemplo:

*Grupo de hosts* igual a Oracle servers<br>
*Grupo de hosts* igual a MySQL servers<br>
*Nome do evento* contém 'Database is down'<br>
*Nome do evento* contém 'Database is unavailable'

é avaliado como

**(**Grupo de hosts igual a Oracle servers **ou** Grupo de hosts igual a MySQL servers**)** **e** **(**Nome do evento contém 'Database is down' **ou** Nome do evento contém 'Database is unavailable'**)**

-   **Expressão personalizada** - uma fórmula de cálculo definida pelo usuário para avaliar as condições da ação. Deve incluir todas as condições (representadas por letras maiúsculas A, B, C, ...) e pode incluir espaços, tabulações, parênteses ( ), **and** (sensível a maiúsculas e minúsculas), **or** (sensível a maiúsculas e minúsculas), **not** (sensível a maiúsculas e minúsculas).

Enquanto o exemplo anterior com `E/Ou` seria representado como (A ou B) e (C ou D), em uma expressão personalizada você pode ter várias outras formas de cálculo:

(A e B) e (C ou D)<br>
(A e B) ou (C e D)<br>
((A ou B) e C) ou D<br>
(not (A ou B) e C) ou not D<br>
etc.

[comment]: # ({/482db381-8c003f8b})

[comment]: # ({c768f73d-fca3d6de})
#### Excluindo objetos usados em ações

Ao tentar excluir objetos que são usados em uma condição/operação de ação, o usuário receberá uma mensagem de erro correspondente.

As ações não são desabilitadas se as condições ou operações da ação:

-   tiverem objetos excluídos;
-   tiverem objetos que não são mais descobertos pela descoberta de baixo nível e foram removidos (após o período de *Excluir recursos perdidos*).

As condições/operações de ação não são removidas se tiverem objetos ausentes. Em vez disso, os objetos excluídos são exibidos como *Grupo de hosts excluído*, *Host excluído*, *Trigger excluído*, etc. Um ícone de aviso com a mensagem "Esta ação possui condições ou operações que fazem referência a objeto(s) excluído(s)." é exibido na coluna "Info" da lista de ações.

Observe que **antes do Zabbix 7.0.10**, se um determinado objeto (host, template, trigger, etc.) usado em uma condição/operação de ação for excluído, a condição/operação é removida e a ação é desabilitada.

[comment]: # ({/c768f73d-fca3d6de})
