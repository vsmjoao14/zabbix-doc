[comment]: # ({50342b23-50342b23})
# 1 Criando um item

[comment]: # ({/50342b23-50342b23})

[comment]: # ({f1e042fb-d3a04061})
#### Visão geral

Para criar um item no frontend do Zabbix, faça o seguinte:

-   Vá para: *Coleta de dados* > *Hosts*
-   Clique em *Itens* na linha do host
-   Clique em *Criar item* no canto superior direito da tela
-   Insira os parâmetros do item no formulário

Você também pode criar um item abrindo um já existente, pressionando o botão *Clonar* e salvando com um nome diferente.

[comment]: # ({/f1e042fb-d3a04061})

[comment]: # ({e183e02a-d0a0a311})
#### Configuração

A aba **Item** contém os atributos gerais do item.

![](../../../../assets/en/manual/config/items/item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome do item.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*Tipo*|Tipo do item. Veja as seções individuais de [tipos de item](/manual/config/items/itemtypes).|
|*Chave*|Chave do item (até 2048 caracteres).<br>As [chaves de item](/manual/config/items/itemtypes) suportadas podem ser encontradas nas seções de tipos de item.<br>A chave deve ser única dentro de um único host.<br>Se o tipo de chave for 'Zabbix agent', 'Zabbix agent (active)' ou 'Simple check', o valor da chave deve ser suportado pelo Zabbix agent ou Zabbix server.<br>Veja também: o [formato correto da chave](/manual/config/items/item/key).|
|*Tipo de informação*|Tipo de dado conforme armazenado no banco de dados após conversões, se houver.<br>**Numérico (sem sinal)** - inteiro sem sinal de 64 bits.<br>Observe que um valor de ponto flutuante, se recebido para um item inteiro, será truncado da parte decimal.<br>**Numérico (float)** - número de ponto flutuante de 64 bits.<br>Este tipo permitirá precisão de aproximadamente 15 dígitos e intervalo de aproximadamente -1,79E+308 a 1,79E+308 (com exceção do [PostgreSQL 11 e versões anteriores](/manual/installation/known_issues#numeric-float-data-type-range-with-postgresql-11-and-earlier)).<br>O recebimento de valores em notação científica também é suportado. Ex.: 1.23E+7, 1e308, 1.1E-4.<br>**Caractere** - dados de texto curtos.<br>**Log** - dados de texto longos com propriedades opcionais relacionadas a log (timestamp, source, severity, logeventid).<br>**Texto** - dados de texto longos. Veja também [limites de dados de texto](#text-data-limits).<br>**Binário** - número binário (suportado apenas para itens dependentes).<br>Itens que retornam valores com o tipo de dado binário não são suportados em fórmulas de item calculado ou expressões de trigger.<br>Para chaves de item que retornam dados apenas em um formato específico, o tipo de informação correspondente é selecionado automaticamente.|
|*Interface do host*|Selecione a interface do host. Este campo está disponível ao editar um item no nível do host.|
|*Unidades*|Se um símbolo de unidade for definido, o Zabbix aplica pós-processamento ao valor recebido do item e o exibe com o sufixo de unidade especificado.<br>Unidades suportadas com formatação especial (e exemplos de valor recebido → valor exibido):<br>**B** - bytes (1024 → 1 KB)<br>**Bps** - bytes por segundo (1024 → 1 KBps)<br>**s** - segundos, exibidos usando até três maiores unidades de tempo não nulas (881764 → 10d 4h 56m)<br>**uptime** - tempo decorrido em hh:mm:ss ou N dias, hh:mm:ss (881764 → 10 dias, 04:56:04)<br>**unixtime** - timestamp Unix, formatado como yyyy.mm.dd hh:mm:ss (881764 → 1970-01-11 04:56:04 AM); para formatação correta, o valor recebido do item deve ser *Numérico (sem sinal)*.<br>Para outras unidades (como Hz, W, etc.), se o valor recebido exceder 1000, ele será dividido por 1000 e exibido com um prefixo correspondente (5000 → 5 KHz, 881764 → 881.76 KW).<br>Se o símbolo da unidade for prefixado com `!`, a conversão e o prefixo da unidade são desabilitados (1024 !B → 1024 B, 61 !s → 61 s).<br>Para mais exemplos e detalhes sobre símbolos de unidade e conversão de unidade, veja [Sufixos de valor de item](/manual/appendix/suffixes#item-value-suffixes).|
|*Intervalo de atualização*|Recupera um novo valor para este item a cada N segundos. O intervalo máximo permitido é de 86400 segundos (1 dia).<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, ex.: 30s, 1m, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.<br>Uma única macro deve preencher todo o campo. Múltiplas macros em um campo ou macros misturadas com texto não são suportadas.<br>*Nota*: O intervalo de atualização só pode ser definido como '0' se existirem intervalos personalizados com valor diferente de zero. Se definido como '0', e existir um intervalo personalizado (flexível ou agendado) com valor diferente de zero, o item será consultado durante a duração do intervalo personalizado.<br>*Nota* que a primeira consulta do item após o item se tornar ativo ou após a alteração do intervalo de atualização pode ocorrer antes do valor configurado. <br> Novos itens serão verificados em até 60 segundos após sua criação, a menos que tenham Agendamento ou Intervalo de atualização flexível e o *Intervalo de atualização* esteja definido como 0.  <br>Um item passivo existente pode ser consultado imediatamente pressionando o [botão](#form_buttons) *Executar agora*.|
|*Intervalos personalizados*|Você pode criar regras personalizadas para checar o item:<br>**Flexível** - cria uma exceção ao *Intervalo de atualização* (intervalo com frequência diferente).<br>**Agendamento** - cria um agendamento de consulta personalizado.<br>Para informações detalhadas, veja [Intervalos personalizados](/manual/config/items/item/custom_intervals).<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados no campo *Intervalo*, ex.: 30s, 1m, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.<br>Uma única macro deve preencher todo o campo. Múltiplas macros em um campo ou macros misturadas com texto não são suportadas. |
|*Timeout*|Define o timeout da checagem do item (disponível para tipos de item [suportados](/manual/web_interface/frontend_sections/administration/general#timeouts)). Selecione a opção de timeout:<br>**Global** - o timeout do proxy/global é usado (exibido no campo *Timeout* desabilitado).<br>**Substituir** - um timeout personalizado é usado (definido no campo *Timeout*; intervalo permitido: 1 - 600s). [Sufixos de tempo](/manual/appendix/suffixes#time-suffixes), ex.: 30s, 1m, e [macros de usuário](/manual/config/macros/user_macros) são suportados.<br>Clicar no link *Timeouts* permite configurar timeouts do [proxy](/manual/distributed_monitoring/proxies#configuration) ou [globais](/manual/web_interface/frontend_sections/administration/general#timeouts) (se um proxy não for usado). Observe que o link *Timeouts* é visível apenas para usuários do tipo *Super admin* com permissões para as seções do frontend *Administração* > [*Geral*](/manual/web_interface/frontend_sections/administration/general) ou *Administração* > [*Proxies*](/manual/web_interface/frontend_sections/administration/proxies).|
|*Histórico*|Selecione:<br>**Não armazenar** - o histórico do item não é armazenado. Útil para itens mestre se apenas itens dependentes precisarem manter histórico.<br>Esta configuração não pode ser sobrescrita pelas [configurações](/manual/web_interface/frontend_sections/administration/housekeeping) globais do housekeeper.<br>**Armazenar até** - especifique a duração de armazenamento do histórico detalhado no banco de dados (1 hora a 25 anos). Dados mais antigos serão removidos pelo housekeeper. Armazenado em segundos.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, ex.: 2h, 1d. [Macros de usuário](/manual/config/macros/user_macros) são suportadas.<br>O valor *Armazenar até* pode ser sobrescrito globalmente em *Administração > [Housekeeping](/manual/web_interface/frontend_sections/administration/housekeeping)*.<br>Se existir uma configuração global de sobrescrita, um ícone laranja ![](../../../../assets/en/manual/config/info_orange.png){class="nozoom"} é exibido. Se você posicionar o mouse sobre ele, uma mensagem de aviso será exibida, ex.: *Sobrescrito pelas configurações globais do housekeeper (1d)*.<br>Recomenda-se manter os valores registrados pelo menor tempo possível para reduzir o tamanho do histórico de valores no banco de dados. Em vez de armazenar um longo histórico de valores, você pode armazenar dados de tendências por mais tempo.<br>Veja também [Histórico e tendências](/manual/config/items/history_and_trends).|
|*Tendências*|Selecione:<br>**Não armazenar** - tendências não são armazenadas.<br>Esta configuração não pode ser sobrescrita pelas [configurações](/manual/web_interface/frontend_sections/administration/housekeeping) globais do housekeeper.<br>**Armazenar até** - especifique a duração de armazenamento do histórico agregado (mínimo, máximo, média, contagem por hora) no banco de dados (1 dia a 25 anos). Dados mais antigos serão removidos pelo housekeeper. Armazenado em segundos.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, ex.: 24h, 1d. [Macros de usuário](/manual/config/macros/user_macros) são suportadas.<br>O valor *Armazenar até* pode ser sobrescrito globalmente em *Administração > [Housekeeping](/manual/web_interface/frontend_sections/administration/housekeeping)*.<br>Se existir uma configuração global de sobrescrita, um ícone laranja ![](../../../../assets/en/manual/config/info_orange.png) é exibido. Se você posicionar o mouse sobre ele, uma mensagem de aviso será exibida, ex.: *Sobrescrito pelas configurações globais do housekeeper (7d)*.<br>*Nota:* O armazenamento de tendências não está disponível para dados não numéricos - caractere, log e texto.<br>Veja também [Histórico e tendências](/manual/config/items/history_and_trends).|
|*Mapeamento de valor*|Aplica mapeamento de valor a este item. O [mapeamento de valor](/manual/config/items/mapping) não altera os valores recebidos, serve apenas para exibição dos dados.<br>Funciona com itens *Numérico (sem sinal)*, *Numérico (float)* e *Caractere*.<br>Por exemplo, "Estados de serviço do Windows".|
|*Formato de tempo do log*|Disponível apenas para itens do tipo **Log**. Placeholders suportados:<br> **y**: *Ano (1970-2038)*.<br> **M**: *Mês (01-12)*.<br> **d**: *Dia (01-31)*.<br> **h**: *Hora (00-23)*.<br> **m**: *Minuto (00-59)*.<br> **s**: *Segundo (00-59)*.<br>Se deixado em branco, o timestamp será definido como 0 em tempo Unix, representando 1º de janeiro de 1970.<br>Por exemplo, considere a seguinte linha do arquivo de log do Zabbix agent:<br>" 23480:20100328:154718.045 Zabbix agent started. Zabbix 1.8.2 (revision 11211)."<br>Ela começa com seis posições de caractere para o PID, seguidas por data, hora e o restante da mensagem.<br>O formato de tempo do log para esta linha seria "pppppp:yyyyMMdd:hhmmss".<br>Observe que os caracteres "p" e ":" são placeholders e podem ser quaisquer caracteres, exceto "yMdhms".|
|*Preenche campo de inventário do host*|Você pode selecionar um campo de inventário do host que o valor do item irá preencher. Isso funcionará se o preenchimento automático do [inventário](/manual/config/hosts/inventory) estiver habilitado para o host.<br>Este campo não está disponível se o *Tipo de informação* estiver definido como 'Log'.|
|*Descrição*|Digite uma descrição do item. [Macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*Habilitado*|Marque a caixa para habilitar o item para que ele seja processado.|
|*Últimos dados*|Clique no link para ver os últimos dados do item.<br>Este link só está disponível ao editar um item já existente.|

::: noteclassic
Campos específicos de tipo de item são descritos nas [páginas correspondentes](/manual/config/items/itemtypes).
:::

::: noteclassic
Ao editar um item de [template](/manual/config/templates) existente no nível do host, vários campos são somente leitura.
Você pode usar o link no cabeçalho do formulário para ir ao nível do template e editá-los lá, lembrando que as alterações no nível do template irão alterar o item para todos os hosts aos quais o template está vinculado.
:::

A aba **Tags** permite definir [tags](/manual/config/tagging) no nível do item.

![](../../../../assets/en/manual/config/items/item_b.png)

[comment]: # ({/e183e02a-d0a0a311})

[comment]: # ({74b307d4-4f9077b8})
##### Pré-processamento de valor do item

A aba **Pré-processamento** permite definir [regras de transformação](/manual/config/items/preprocessing) para os valores recebidos.

[comment]: # ({/74b307d4-4f9077b8})

[comment]: # ({09033895-006c45ea})
#### Teste de item

::: noteimportant
Para realizar o teste de item, certifique-se de que o horário do sistema no server e no proxy esteja [sincronizado](/manual/installation/requirements#time-synchronization).
No caso de o horário do server estar atrasado, o teste de item pode retornar a mensagem de erro "The task has been expired."
No entanto, definir fusos horários diferentes no server e no proxy não afetará o resultado do teste.
:::

É possível testar um item e, se configurado corretamente, obter um valor real como retorno.
O teste pode ocorrer mesmo antes de um item ser salvo.

O teste está disponível para itens de host e template, protótipos de item e regras de descoberta de baixo nível.
O teste não está disponível para itens ativos.

O teste de item está disponível para os seguintes tipos de item passivo:

-   Zabbix agent
-   SNMP agent (v1, v2, v3)
-   IPMI agent
-   Verificações SSH
-   Verificações Telnet
-   JMX agent
-   Verificações simples (exceto itens `icmpping*`, `vmware.*`)
-   Zabbix internal
-   Itens calculados
-   Verificações externas
-   Monitor de banco de dados
-   HTTP agent
-   Script
-   Navegador

Para testar um item, clique no botão *Testar* na parte inferior do formulário de configuração do item.
Observe que o botão *Testar* ficará desabilitado para itens que não podem ser testados (como verificações ativas, verificações simples excluídas).

![](../../../../assets/en/manual/config/items/item_test_button.png)

O formulário de teste de item possui campos para os parâmetros necessários do host (endereço do host, porta, testar com server/proxy (nome do proxy)) e detalhes específicos do item (como comunidade SNMPv2 ou credenciais de segurança SNMPv3).
Esses campos são sensíveis ao contexto:

-   Os valores são preenchidos automaticamente quando possível, ou seja, para itens que exigem um agent, obtendo as informações da interface de agent selecionada do host.
-   Os valores devem ser preenchidos manualmente para itens de template.
-   Os valores de macros em texto simples são resolvidos.
-   Os campos em que o valor (ou parte do valor) é uma macro secreta ou macro do Vault ficam vazios e devem ser preenchidos manualmente.
Se algum parâmetro do item contiver um valor de macro secreto, a seguinte mensagem de aviso será exibida: "Item contains user-defined macros with secret values.
Values of these macros should be entered manually."
-   Os campos são desabilitados quando não são necessários no contexto do tipo de item (por exemplo, o campo de endereço do host e o campo de proxy são desabilitados para itens calculados)

Para testar o item, clique em *Obter valor*.
Se o valor for recuperado com sucesso, ele preencherá o campo *Valor*, movendo o valor atual (se houver) para o campo *Valor anterior* e também calculando o campo *Tempo ant.*, ou seja, a diferença de tempo entre os dois valores (cliques) e tentando detectar uma sequência EOL e alternar para CRLF se detectar "\\n\\r" no valor recuperado.

Clique em *Obter valor e testar* para testar o pré-processamento.

![](../../../../assets/en/manual/config/items/item_test.png){width="600"}

Os valores recuperados de um host e os resultados dos testes são truncados para um tamanho máximo de 512KB quando enviados para o frontend.
Se um resultado for truncado, um ícone de aviso será exibido.
A descrição do aviso é exibida ao passar o mouse.
Observe que dados maiores que 512KB ainda são processados totalmente pelo Zabbix server.

Se a configuração estiver incorreta, uma mensagem de erro será exibida descrevendo a possível causa.

![](../../../../assets/en/manual/config/items/item_test_error.png)

Um valor recuperado com sucesso do host também pode ser usado para testar as [etapas de pré-processamento](/manual/config/items/preprocessing#testing).

[comment]: # ({/09033895-006c45ea})

[comment]: # ({961d04fe-4b126a62})
#### Botões do formulário

Os botões na parte inferior do formulário permitem realizar várias operações.

|   |   |
|--|--------|
|![](../../../../assets/en/manual/config/button_add.png)|Adicionar um item. Este botão está disponível apenas para novos items.|
|![](../../../../assets/en/manual/config/button_update.png)|Atualizar as propriedades de um item.|
|![](../../../../assets/en/manual/config/button_clone.png)|Criar outro item com base nas propriedades do item atual.|
|![](../../../../assets/en/manual/config/button_execute.png)|Executar uma verificação para um novo valor de item imediatamente. Suportado apenas para verificações **passivas** (veja [mais detalhes](/manual/config/items/check_now)).<br>*Observe* que ao verificar um valor imediatamente, o cache de configuração não é atualizado, portanto, o valor não refletirá alterações muito recentes na configuração do item.|
|![](../../../../assets/en/manual/config/button_test.png)|Testar se a configuração do item está correta obtendo um valor.|
|![](../../../../assets/en/manual/config/button_clear_history.png)|Excluir o histórico e as tendências do item.|
|![](../../../../assets/en/manual/config/button_delete.png)|Excluir o item.|
|![](../../../../assets/en/manual/config/button_cancel.png)|Cancelar a edição das propriedades do item.|

[comment]: # ({/961d04fe-4b126a62})

[comment]: # ({f56cc578-8cb32bf5})
#### Limites de dados de texto

Os limites de dados de texto dependem do banco de dados utilizado.
Antes de armazenar valores de texto no banco de dados, eles são truncados para corresponder ao limite do tipo de valor do banco de dados:

|Banco de dados|Tipo de informação|<|<|
|---|--|--|--|
| |**Character**|**Log**|**Text**|
|*MySQL*|255 caracteres|65536 bytes|65536 bytes|
|*PostgreSQL*|255 caracteres|65536 caracteres|65536 caracteres|
|*Oracle*|255 caracteres|65536 caracteres|65536 caracteres|
|*SQLite (apenas Zabbix proxy)*|255 caracteres|65536 caracteres|65536 caracteres|

[comment]: # ({/f56cc578-8cb32bf5})

[comment]: # ({a675249e-d4406a73})
#### Limite de script personalizado

O comprimento disponível do script personalizado depende do banco de dados utilizado:

|Banco de dados|Limite em caracteres|Limite em bytes|
|---|---|---|
|*MySQL*|65535|65535|
|*PostgreSQL*|65535|sem limite|
|*Oracle*|2048|4000|
|*SQLite (apenas Zabbix proxy)*|65535|sem limite|

[comment]: # ({/a675249e-d4406a73})

[comment]: # ({9d896e37-25c5a960})
#### Timeout do item

O timeout do item especifica por quanto tempo o Zabbix deve esperar antes de abortar a verificação como falha.

Quando o timeout é atingido, a verificação é abortada mesmo que a recuperação dos dados não tenha terminado. Se os dados forem recebidos parcialmente, o item se torna [não suportado](#unsupported-items) e uma mensagem de erro é registrada (por exemplo, se os dados forem coletados com sucesso apenas para um dos vários OIDs em uma verificação SNMP).

Para muitos tipos de item, você pode definir timeouts de item **flexíveis**:

-   por item individual
-   por tipo de item (no nível do [proxy](/manual/distributed_monitoring/proxies#adding-proxies))
-   por tipo de item (no nível [global](/manual/web_interface/frontend_sections/administration/general#timeouts))

Um timeout personalizado *por item individual* é útil se você quiser especificar um timeout maior para um item específico, mantendo os timeouts para outros itens baixos.

**Precedência do timeout**

1. O timeout de item individual substitui qualquer outro timeout.
2. Os timeouts no nível do proxy substituem os timeouts globais.

O timeout da configuração do Zabbix [server](/manual/appendix/config/zabbix_server#timeout) ou do [proxy](/manual/appendix/config/zabbix_proxy#timeout) **não** tem papel nas verificações para as quais os timeouts flexíveis estão definidos.

[comment]: # ({/9d896e37-25c5a960})

[comment]: # ({47b53925-8d1f1444})
##### Suporte a timeout flexível

Timeouts flexíveis de item são suportados para estes tipos de item:

-   [Zabbix agent](/manual/config/items/itemtypes/zabbix_agent) (tanto checagens passivas quanto ativas)
-   [SNMP agent](/manual/config/items/itemtypes/snmp) (exceto checagens SNMP legadas^**1**^)
-   [Checagem simples](/manual/config/items/itemtypes/simple_checks) (exceto itens `icmpping*` e VMware^**2**^)
-   [SSH agent](/manual/config/items/itemtypes/ssh_checks)
-   [Telnet agent](/manual/config/items/itemtypes/telnet_checks)
-   [Checagem externa](/manual/config/items/itemtypes/external)
-   [Monitor de banco de dados](/manual/config/items/itemtypes/odbc_checks)
-   [Script](/manual/config/items/itemtypes/script)
-   [HTTP agent](/manual/config/items/itemtypes/http)
-   [Browser](/manual/config/items/itemtypes/browser)

 ^**1**^ Para checagens SNMP legadas (consulta de OID única), as configurações de timeout do [server](/manual/appendix/config/zabbix_server#timeout) ou do [proxy](/manual/appendix/config/zabbix_proxy#timeout) se aplicam.<br>
 ^**2**^ Para itens `icmpping*`, o valor de timeout é especificado diretamente na chave do item. Itens de monitoramento VMware usam seu próprio parâmetro VMwareTimeout da configuração do [server](/manual/appendix/config/zabbix_server#vmwaretimeout) ou do [proxy](/manual/appendix/config/zabbix_proxy#vmwaretimeout).

[comment]: # ({/47b53925-8d1f1444})

[comment]: # ({6a5ef4b0-2cd40177})
#### Items não suportados

Itens não suportados são relatados como tendo o status *Não suportado* e ainda são verificados novamente no seu *[Intervalo de atualização](/manual/config/items/item?#configuration)* padrão.

Um item se torna não suportado se seu valor não puder ser recuperado por algum motivo (por exemplo, erro de conexão, nenhum poller configurado para processar o item).
Além disso, itens que não recebem dados históricos permanecem no status *Não suportado*.
Este é o comportamento esperado—um item muda para o status *Normal* somente quando recebe novos dados históricos válidos.

Assim como os problemas, os itens não suportados são reavaliados apenas quando novos dados são recebidos—mesmo que não haja mais dados históricos disponíveis para esse item.
Em outras palavras, itens e triggers mudam seu estado apenas ao receber novos dados.
No entanto, se uma expressão de trigger incluir uma função de [data e hora](/manual/appendix/functions/time) e/ou [nodata()](/manual/appendix/functions/history#nodata), o trigger será recalculado a cada 30 segundos (veja [tempo de cálculo dos triggers](/manual/config/triggers#calculation-time) para detalhes).

[comment]: # ({/6a5ef4b0-2cd40177})
