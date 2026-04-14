[comment]: # ({8b893994-ae6d2ebd})
# 4 Hosts

[comment]: # ({/8b893994-ae6d2ebd})

[comment]: # ({95ab6c29-a0b0a26b})
#### Visão geral

Na seção *Coleta de dados → Hosts*, os usuários podem configurar e manter hosts.

Uma lista dos hosts existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/frontend_sections/configuration/hosts.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do host.<br>Clicar no nome do host abre o [formulário de configuração](/manual/config/hosts/host#configuration) do host.<br>Um ícone de chave inglesa laranja ![](../../../../../assets/en/manual/web_interface/frontend_sections/configuration/maintenance_wrench_icon.png) após o nome do host indica que este host está em manutenção. Os detalhes da manutenção são exibidos quando o ponteiro do mouse é posicionado sobre o ícone.|
|*Entidades (Itens, Triggers, Gráficos, Descoberta, Web)*|Clicar no nome da entidade exibirá os items, triggers, etc., do host.<br>O número das respectivas entidades é exibido em cinza.|
|*Interface*|A interface principal do host é exibida.|
|*Proxy*|Os proxies atribuídos são exibidos nesta coluna:<br><Nome do proxy> - o host é monitorado por um proxy independente (mesmo que o proxy faça parte de um grupo de proxies);<br><Nome do grupo de proxies: nome do proxy> - o host é monitorado por um grupo de proxies, e o Zabbix server atribuiu um proxy para monitorar o host;<br><Nome do grupo de proxies> - o host é monitorado por um grupo de proxies sem nenhum proxy, ou se o Zabbix server não atribuiu um proxy para monitorar o host;<br>Nada - o host não é monitorado por proxy nem por grupo de proxies.<br>Esta coluna só é exibida se a opção de filtro *Monitorado por* estiver definida como 'Qualquer', 'Proxy' ou 'Grupo de proxies'.|
|*Templates*|Os templates vinculados ao host são exibidos.<br>Se outros templates estiverem contidos no template vinculado, eles serão exibidos entre parênteses, separados por vírgula.<br>Clicar no nome de um template abrirá seu formulário de configuração.|
|*Status*|O status do host é exibido - *Habilitado* ou *Desabilitado*.<br>Clicando no status você pode alterá-lo manualmente.<br>Hosts descobertos que foram perdidos são marcados com um ícone de informação. O texto da dica fornece detalhes sobre seu status.|
|*Disponibilidade*|A disponibilidade do host por interface configurada é exibida.<br><br>Os ícones de disponibilidade representam o status atual da interface do host no Zabbix server. Portanto, se você desabilitar um host no frontend, sua disponibilidade será atualizada após o Zabbix server sincronizar as alterações de configuração. Da mesma forma, se você habilitar um host, sua disponibilidade será atualizada após o Zabbix server sincronizar as alterações de configuração e consultar o host.<br><br>Os ícones de disponibilidade representam apenas os tipos de interface (Agent, SNMP, IPMI, JMX) que estão configurados.<br>Ao passar o mouse sobre o ícone, é exibido um pop-up com uma lista de todas as interfaces do mesmo tipo com detalhes, status e erros. Para a interface Agent, o pop-up exibe interfaces (passivas) e verificações ativas. Se um host tiver apenas verificações ativas, o ícone da interface Agent será exibido mesmo que o host não tenha uma interface Agent configurada.<br>A coluna fica vazia para hosts sem interfaces.<br><br>O status de uma única interface de host é determinado pela conexão entre um item habilitado usando a interface e o host. O status pode ser:<br>**Disponível** - a conexão com o host foi bem-sucedida;<br>**Não disponível** - a conexão com o host não foi bem-sucedida (timeout, problemas de firewall, etc.);<br>**Desconhecido** - a conexão com o host não foi tentada ou o resultado é desconhecido.<br>Para detalhes adicionais sobre como o Zabbix server determina o status da interface, consulte [Status de interface desconhecido](#unknown-interface-status) e [Configurações de interface de host inalcançável/indisponível](/manual/appendix/items/unreachability).<br><br>O status de todas as interfaces de host de um único tipo (Agent, SNMP, IPMI, JMX) é determinado por aquelas interfaces que são usadas por pelo menos um item habilitado. O status é indicado pela cor do ícone:<br>**Verde** - todas as interfaces estão disponíveis;<br>**Amarelo** - pelo menos uma interface não está disponível e pelo menos uma está disponível ou desconhecida;<br>**Vermelho** - todas as interfaces não estão disponíveis;<br>**Cinza** - pelo menos uma interface está desconhecida, mas nenhuma está indisponível.<br>Antes do Zabbix 7.0.10, esse status é determinado por todas as interfaces do mesmo tipo, independentemente de algum item usá-las.<br><br>**Disponibilidade de verificação ativa.** Se pelo menos uma verificação ativa estiver habilitada no host, as verificações ativas também afetam a disponibilidade total da interface Agent conforme descrito acima. Para determinar a disponibilidade da verificação ativa, mensagens de heartbeat são enviadas na thread de verificação ativa do agent. A frequência das mensagens de heartbeat é controlada pelo parâmetro `HeartbeatFrequency` na configuração do Zabbix [agent](/manual/appendix/config/zabbix_agentd) ou [agent 2](/manual/appendix/config/zabbix_agent2) (padrão 60 segundos, intervalo 0-3600). As verificações ativas são consideradas indisponíveis quando o heartbeat da verificação ativa é mais antigo que 2 x HeartbeatFrequency segundos.<br>**Nota:** Zabbix agents mais antigos que a versão 6.2.x não enviam heartbeats de verificação ativa, portanto, a disponibilidade de seus hosts permanece desconhecida.|
|*Criptografia do agent*|O status da criptografia para conexões com o host é exibido:<br>**Nenhuma** - sem criptografia;<br>**PSK** - usando chave pré-compartilhada;<br>**Cert** - usando certificado.|
|*Info*|Informações de erro (se houver) relacionadas ao host são exibidas.|
|*Tags*|[Tags](/manual/config/tagging) do host com macros não resolvidas.|

Para configurar um novo host, clique no botão *Criar host* no canto superior direito. Para importar um host de um arquivo YAML, XML ou JSON, clique no botão *Importar* no canto superior direito.

[comment]: # ({/95ab6c29-a0b0a26b})

[comment]: # ({ad432734-979498d5})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Habilitar* - altera o status do host para *Monitorado*;
-   *Desabilitar* - altera o status do host para *Não monitorado*;
-   *Exportar* - exporta os hosts para um arquivo YAML, XML ou JSON;
-   *Atualização em massa* - [atualiza várias propriedades](/manual/config/hosts/hostupdate) para vários hosts de uma só vez;
-   *Excluir* - exclui os hosts.

Para usar essas opções, marque as caixas de seleção antes dos respectivos hosts e clique no botão desejado.

[comment]: # ({/ad432734-979498d5})

[comment]: # ({773b4ac0-caf065ae})
#### Usando o filtro

Você pode usar o filtro para exibir apenas os hosts do seu interesse.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O ícone *Filtro* está disponível no canto superior direito.
Clicando nele, será aberto um filtro onde você pode especificar os critérios de filtragem desejados.

![](../../../../../assets/en/manual/web_interface/host_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de hosts*|Filtra por um ou mais grupos de hosts.<br>Ao especificar um grupo de hosts pai, todos os grupos de hosts aninhados são implicitamente selecionados.|
|*Templates*|Filtra por templates vinculados.|
|*Nome*|Filtra pelo nome visível do host.|
|*DNS*|Filtra pelo nome DNS.|
|*IP*|Filtra pelo endereço IP.|
|*Porta*|Filtra pelo número da porta.|
|*Status*|Filtra pelo status do host.|
|*Monitorado por*|Filtra hosts que são monitorados pelo Zabbix server, proxy ou grupo de proxies.|
|*Proxies*|Filtra hosts que são monitorados pelos proxies especificados aqui. Este campo só está disponível se "Proxy" for selecionado no campo *Monitorado por*.|
|*Grupos de proxies*|Filtra hosts que são monitorados pelos grupos de proxies especificados aqui. Este campo só está disponível se "Grupo de proxies" for selecionado no campo *Monitorado por*.|
|*Tags*|Filtra pelo nome e valor da tag do host.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.|

[comment]: # ({/773b4ac0-caf065ae})

[comment]: # ({175885ca-4dfcee51})
#### Status de interface desconhecido

O Zabbix server exibe o status "Desconhecido" para uma interface de host (Agent, SNMP, IPMI, JMX) nos seguintes casos:

-   O host está desabilitado.
-   O host está configurado para ser monitorado por um proxy, por um proxy diferente ou pelo server se anteriormente era monitorado por um proxy.
-   O host é monitorado por um proxy que parece estar offline (nenhuma atualização recebida do proxy durante o intervalo máximo de heartbeat - 1 hora).
-   Todos os items do host com esse tipo de interface estão desabilitados.
-   Nenhum poller para esse tipo de interface foi configurado (por exemplo, o parâmetro de configuração do server [`StartAgentPollers`](/manual/appendix/config/zabbix_server#startagentpollers) ou [`StartSNMPPollers`](/manual/appendix/config/zabbix_server#startsnmppollers) está definido como `0`).

A disponibilidade da interface é definida como "Desconhecido" após a sincronização do cache de configuração do Zabbix server.

A disponibilidade da interface (Disponível/Não disponível) em hosts monitorados por proxies é restaurada após a sincronização do cache de configuração do proxy.

[comment]: # ({/175885ca-4dfcee51})
