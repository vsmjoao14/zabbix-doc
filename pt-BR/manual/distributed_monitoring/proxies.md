[comment]: # ({0a2d9a93-0a2d9a93})
# 1 Proxies

[comment]: # ({/0a2d9a93-0a2d9a93})

[comment]: # ({a1963e1d-5a59cd81})
### Visão geral

Um proxy Zabbix pode coletar dados de desempenho e disponibilidade em nome do Zabbix server. Dessa forma, um proxy pode assumir parte da carga de coleta de dados e aliviar o Zabbix server.

Além disso, usar um proxy é a maneira mais fácil de implementar o monitoramento centralizado e distribuído, quando todos os agents e proxies reportam para um único Zabbix server e todos os dados são coletados centralmente.

Um proxy Zabbix pode ser usado para:

-   Monitorar locais remotos
-   Monitorar locais com comunicações não confiáveis
-   Aliviar o Zabbix server ao monitorar milhares de dispositivos
-   Simplificar a manutenção do monitoramento distribuído

![](../../../assets/en/manual/proxies/proxy.png){width="600"}

O proxy requer apenas uma conexão TCP com o Zabbix server. Dessa forma, é mais fácil contornar um firewall, pois você só precisa configurar uma regra de firewall.

::: noteimportant
O proxy Zabbix deve usar um banco de dados separado.
Apontá-lo para o banco de dados do Zabbix server irá quebrar a configuração.
:::

Todos os dados coletados pelo proxy são armazenados localmente antes de serem transmitidos para o server. Dessa forma, nenhum dado é perdido devido a problemas temporários de comunicação com o server. Os parâmetros *ProxyLocalBuffer* e *ProxyOfflineBuffer* no [arquivo de configuração do proxy](/manual/appendix/config/zabbix_proxy) controlam por quanto tempo os dados são mantidos localmente.

::: noteimportant
Pode acontecer de um proxy, que recebe as últimas alterações de configuração diretamente do banco de dados do Zabbix server, ter uma configuração mais atualizada do que o Zabbix server, cuja configuração pode não ser atualizada tão rapidamente devido ao valor de [CacheUpdateFrequency](/manual/appendix/config/zabbix_server). Como resultado, o proxy pode começar a coletar dados e enviá-los para o Zabbix server, que ignora esses dados.
:::

O proxy Zabbix é um coletor de dados. Ele não calcula triggers, processa eventos ou envia alertas. Para uma visão geral da funcionalidade do proxy, consulte a tabela a seguir:

|Função|<|Suportado pelo proxy|
|--------|-|------------------|
|Items|<|<|
|<|*Zabbix agent checks*|**Sim**|
|^|*Zabbix agent checks (active)*|**Sim** ^1^|
|^|*Simple checks*|**Sim**|
|^|*Trapper items*|**Sim**|
|^|*SNMP checks*|**Sim**|
|^|*SNMP traps*|**Sim**|
|^|*IPMI checks*|**Sim**|
|^|*JMX checks*|**Sim**|
|^|*Log file monitoring*|**Sim**|
|^|*Internal checks*|**Sim**|
|^|*SSH checks*|**Sim**|
|^|*Telnet checks*|**Sim**|
|^|*External checks*|**Sim**|
|^|*Dependent items*|**Sim**|
|^|*Script items*|**Sim**|
|^|*Browser items*|**Sim**|
|Monitoramento web embutido|<|**Sim**|
|Pré-processamento de valor de item|<|**Sim**|
|Descoberta de rede|<|**Sim**|
|Autoregistro de agent ativo|<|**Sim**|
|Descoberta de baixo nível|<|**Sim** ^2^|
|Comandos remotos|<|**Sim**|
|Cálculo de triggers|<|*Não*|
|Processamento de eventos|<|*Não*|
|Correlação de eventos|<|*Não*|
|Envio de alertas|<|*Não*|

::: noteclassic
\[1\] Para garantir que um agent solicite ao proxy (e não ao server) as verificações ativas, o proxy deve estar listado no parâmetro **ServerActive** no arquivo de configuração do agent.<br>
\[2\] Para LLD, o proxy Zabbix apenas coleta e pré-processa os dados e, em seguida, os envia para o Zabbix server para processamento adicional.
:::

[comment]: # ({/a1963e1d-5a59cd81})

[comment]: # ({bde28545-737fe0c2})
##### Proteção contra sobrecarga

Se o Zabbix server ficar fora do ar por algum tempo e os proxies coletarem muitos dados, 
e então o server for iniciado, ele pode ficar sobrecarregado (o uso do cache de histórico permanece em 95-100% por algum tempo). 
Essa sobrecarga pode resultar em uma queda de desempenho, onde as verificações são processadas mais lentamente 
do que deveriam. A proteção contra esse cenário foi implementada para evitar problemas que surgem 
devido à sobrecarga do cache de histórico.

Quando o cache de histórico do Zabbix server está cheio, o acesso de gravação ao cache de histórico é 
reduzido, paralisando os processos de coleta de dados do server. O caso mais comum de sobrecarga do cache de histórico 
é após o tempo de inatividade do server, quando os proxies estão enviando os dados coletados. Para evitar 
isso, foi adicionada a limitação de proxy (atualmente não pode ser desabilitada).

O Zabbix server deixará de aceitar dados dos proxies quando o uso do cache de histórico atingir 80%. 
Em vez disso, esses proxies serão colocados em uma lista de limitação. Isso continuará até que o uso do cache 
caia para 60%. Agora o server começará a aceitar dados dos proxies um por um, definidos pela 
lista de limitação. Isso significa que o primeiro proxy que tentou enviar dados durante o período de limitação 
será atendido primeiro e, até que termine, o server não aceitará dados de outros proxies.

Esse modo de limitação continuará até que o uso do cache atinja 80% novamente, caia para 20% 
ou a lista de limitação fique vazia. No primeiro caso, o server deixará de aceitar dados do proxy novamente. 
Nos outros dois casos, o server voltará a funcionar normalmente, aceitando dados de todos os proxies.

As informações acima podem ser ilustradas na tabela a seguir:

|Uso do cache de gravação <br>do histórico|Modo do Zabbix server|Ação do Zabbix server|
|--|--|------|
|Atinge 80% |Aguardando|Para de aceitar dados do proxy, mas mantém uma *lista de limitação* (lista priorizada de proxies a serem contatados posteriormente).|
|Cai para 60% |Limitado|Começa a processar a lista de limitação, mas ainda não aceita dados do proxy.|
|Cai para 20% |Normal|Descarta a lista de limitação e começa a aceitar dados do proxy normalmente.|

Você pode usar o item interno [zabbix[wcache,history,pused]](/manual/config/items/itemtypes/internal#wcache) para correlacionar esse comportamento do Zabbix server com uma métrica.

[comment]: # ({/bde28545-737fe0c2})

[comment]: # ({0f7bc9e3-e3203196})
### Configuração

Depois de [instalar](/manual/installation/install) e
[configurar](/manual/appendix/config/zabbix_proxy) um proxy, é hora
de configurá-lo no frontend do Zabbix.

[comment]: # ({/0f7bc9e3-e3203196})

[comment]: # ({35be483a-a5555aaf})
##### Adicionando proxies

Para configurar um proxy no frontend do Zabbix:

-   Vá para: *Administração → Proxies*
-   Clique em *Criar proxy*

![](../../../assets/en/manual/distributed_monitoring/proxy.png){width="600"}

|Parâmetro|<|Descrição|
|-|----------|----------------------------------------|
|*Nome do proxy*|<|Digite o nome do proxy. Deve ser o mesmo nome do parâmetro *Hostname* no arquivo de configuração do proxy.|
|*Grupo de proxy*|<|Selecione um grupo de proxy para [balanceamento de carga/alta disponibilidade](/manual/distributed_monitoring/proxies/ha) do proxy.|
|*Endereço para agents ativos*|<|Digite o endereço ao qual os agents ativos monitorados ou senders devem se conectar. Suportado **apenas** para agents Zabbix 7.0 ou posterior.<br>Este endereço é usado para conectar tanto proxies ativos quanto passivos. Este campo só está disponível se um grupo de proxy for selecionado no campo *Grupo de proxy*.|
| |*Endereço*|Endereço IP/nome DNS para conectar.|
|^|*Porta*|Número da porta TCP (10051 por padrão) para conectar. Macros de usuário são suportadas.|
|*Modo do proxy*|<|Selecione o modo do proxy.<br>**Ativo** - o proxy irá se conectar ao Zabbix server e solicitar dados de configuração<br>**Passivo** - o Zabbix server se conecta ao proxy<br>*Nota* que, sem comunicações criptografadas, os dados de configuração do proxy (sensíveis) podem ficar disponíveis para partes que tenham acesso à porta trapper do Zabbix server ao usar um proxy ativo. Isso é possível porque qualquer um pode se passar por um proxy ativo e solicitar dados de configuração se a autenticação não ocorrer ou se os endereços do proxy não forem limitados no campo *Endereço do proxy*.|
|*Endereço do proxy*|<|Se especificado, as solicitações do proxy ativo só serão aceitas desta lista de endereços IP separados por vírgula, opcionalmente em notação CIDR, ou nomes DNS do proxy Zabbix ativo.<br>Este campo só está disponível se um proxy ativo for selecionado no campo *Modo do proxy*. Macros não são suportadas.|
|*Interface*|<|Digite os detalhes da interface para um proxy passivo.<br>Este campo só está disponível se um proxy passivo for selecionado no campo Modo do proxy.|
| |*Endereço*|Endereço IP/nome DNS do proxy passivo.|
|^|*Porta*|Número da porta TCP do proxy passivo (10051 por padrão). Macros de usuário são suportadas.|
|*Descrição*|<|Digite a descrição do proxy.|

A aba **Criptografia** permite exigir conexões criptografadas com
o proxy.

|Parâmetro|Descrição|
|--|--------|
|*Conexões para o proxy*|Como o server se conecta ao proxy passivo: sem criptografia (padrão), usando PSK (chave pré-compartilhada) ou certificado.|
|*Conexões do proxy*|Selecione que tipo de conexões são permitidas do proxy ativo. Vários tipos de conexão podem ser selecionados ao mesmo tempo (útil para testes e troca para outro tipo de conexão). O padrão é "Sem criptografia".|
|*Emissor*|Emissor permitido do certificado. O certificado é primeiro validado com a CA (autoridade certificadora). Se for válido, assinado pela CA, então o campo *Emissor* pode ser usado para restringir ainda mais a CA permitida. Este campo é opcional, destinado ao uso se sua instalação do Zabbix usar certificados de várias CAs.|
|*Sujeito*|Sujeito permitido do certificado. O certificado é primeiro validado com a CA. Se for válido, assinado pela CA, então o campo *Sujeito* pode ser usado para permitir apenas um valor da string *Sujeito*. Se este campo estiver vazio, qualquer certificado válido assinado pela CA configurada é aceito.|
|*Identidade PSK*|String de identidade da chave pré-compartilhada.<br>Não coloque informações sensíveis na identidade PSK, ela é transmitida sem criptografia pela rede para informar ao receptor qual PSK usar.|
|*PSK*|Chave pré-compartilhada (hex-string). Comprimento máximo: 512 dígitos hexadecimais (PSK de 256 bytes) se o Zabbix usar a biblioteca GnuTLS ou OpenSSL, 64 dígitos hexadecimais (PSK de 32 bytes) se o Zabbix usar a biblioteca mbed TLS (PolarSSL). Exemplo: 1f87b595725ac58dd977beef14b97461a7c1045b9a1c963065002c5473194952|

A aba **Timeouts** permite substituir os timeouts [globais](/manual/web_interface/frontend_sections/administration/general#timeouts) para tipos de item que suportam isso.

![](../../../assets/en/manual/distributed_monitoring/proxy_timeout.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Timeouts para tipos de item*|Selecione a opção de timeout:<br>**Global** - o timeout global é usado (exibido no campo *Timeout* esmaecido para cada tipo de item);<br>**Substituir** - o timeout personalizado é usado (definido no campo *Timeout* para cada tipo de item). Faixa permitida: 1 - 600s (padrão: herdado dos timeouts [globais](/manual/web_interface/frontend_sections/administration/general#timeouts)). [Sufixos de tempo](/manual/appendix/suffixes#time-suffixes), por exemplo, 30s, 1m, e [macros de usuário](/manual/config/macros/user_macros) são suportados.<br><br>Clicar no link *Timeouts globais* permite configurar os timeouts [globais](/manual/web_interface/frontend_sections/administration/general#timeouts). Observe que o link *Timeouts globais* é visível apenas para usuários do tipo *Super admin* com permissões para a seção de frontend *Administração* → [*Geral*](/manual/web_interface/frontend_sections/administration/general).<br><br>Tipos de item suportados:<br>- [Zabbix agent](/manual/config/items/itemtypes/zabbix_agent) (verificações passivas e ativas)<br>- [Verificação simples](/manual/config/items/itemtypes/simple_checks) (exceto itens `icmpping*`, `vmware.*`)<br>- [SNMP agent](/manual/config/items/itemtypes/snmp) (apenas para itens SNMP `walk[OID]` e `get[OID]`)<br>- [Verificação externa](/manual/config/items/itemtypes/external)<br>- [Monitor de banco de dados](/manual/config/items/itemtypes/odbc_checks)<br>- [HTTP agent](/manual/config/items/itemtypes/http)<br>- [SSH agent](/manual/config/items/itemtypes/ssh_checks)<br>- [TELNET agent](/manual/config/items/itemtypes/telnet_checks)<br>- [Script](/manual/config/items/itemtypes/script)<br>- [Browser](/manual/config/items/itemtypes/browser)<br><br>Observe que os timeouts definidos em **Substituir** prevalecerão sobre os globais, mas serão substituídos por timeouts individuais de item se estes forem definidos na [configuração do item](/manual/config/items/item#configuration).|

::: noteclassic
Se a versão principal do proxy não corresponder à versão principal do server,
![](../../../assets/en/manual/distributed_monitoring/info_yellow.png){class="nozoom"} o ícone será exibido
ao lado de *Timeouts para tipos de item*, com a mensagem ao passar o mouse
"Timeouts desabilitados porque as versões do proxy e do server não correspondem".
Nesses casos, o proxy usará o parâmetro [`Timeout`](/manual/appendix/config/zabbix_proxy#timeout) do arquivo de configuração do proxy.
:::

O formulário de edição de um proxy existente possui os seguintes botões adicionais:

-    *Atualizar configuração* - atualiza a configuração do proxy
-    *Clonar* - cria um novo proxy com base nas propriedades do proxy existente
-    *Excluir* - exclui o proxy

[comment]: # ({/35be483a-a5555aaf})

[comment]: # ({5fe15bb4-96c17aaf})
##### Configuração do host

Você pode especificar que um host individual deve ser monitorado por um proxy ou grupo de proxies 
no formulário de [configuração do host](/manual/config/hosts/host), usando o
campo *Monitorado por*.

![](../../../assets/en/manual/proxies/proxy_set.png){width="600"}

A [atualização em massa](/manual/config/hosts/hostupdate) de hosts é outra maneira de
especificar que hosts devem ser monitorados por um proxy ou grupo de proxies.

[comment]: # ({/5fe15bb4-96c17aaf})
