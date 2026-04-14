[comment]: # ({cfb0cfd3-000d2902})
# 4 Proxies

[comment]: # ({/cfb0cfd3-000d2902})

[comment]: # ({8d3d73d6-6100a7eb})
#### Visão geral

Na seção *Administração → Proxies*, proxies para [monitoramento distribuído](/manual/distributed_monitoring) podem ser
configurados no frontend do Zabbix.

[comment]: # ({/8d3d73d6-6100a7eb})

[comment]: # ({0fb3bafe-d8b90929})
#### Proxies

Uma lista dos proxies existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/proxies.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do proxy.<br>Clicar no nome do proxy abre o [formulário de configuração](/manual/distributed_monitoring/proxies#configuration) do proxy.<br>Se o proxy pertence a um grupo de proxies, o nome do grupo é exibido antes do nome do proxy como um link cinza. Clicar no nome do grupo abre o [formulário de configuração](/manual/distributed_monitoring/proxies/ha#configuring-a-proxy-group) do grupo de proxies.|
|*Modo*|Modo do proxy - *Ativo* ou *Passivo*.|
|*Criptografia*|Status da criptografia para conexões do proxy:<br>**Nenhuma** - sem criptografia;<br>**PSK** - usando chave pré-compartilhada;<br>**Cert** - usando certificado.|
|*Estado*|Estado do proxy:<br>**Desconhecido** - o proxy foi criado enquanto o Zabbix server estava desligado, ou o server ainda não atualizou o estado;<br>**Online** - o proxy se comunicou com o Zabbix server (proxy passivo respondeu à solicitação do server; proxy ativo enviou solicitação) dentro do período de failover;<br>**Offline** - o proxy não se comunicou com o Zabbix server dentro do período de failover.|
|*Versão*|Versão do proxy (número de versão com três dígitos). Se o proxy estiver desatualizado ou não for suportado, o número da versão será destacado (vermelho) e um ícone de status de informação (amarelo ou vermelho) será exibido. Passe o mouse sobre o ícone para detalhes.|
|*Última vez visto (idade)*|O horário em que o proxy foi visto pela última vez pelo server.|
|*Contagem de items*|O número de items habilitados em hosts habilitados atribuídos ao proxy.|
|*vps necessário*|Desempenho necessário do proxy (o número de valores que precisam ser coletados por segundo).|
|*Hosts*|Contagem de hosts habilitados atribuídos ao proxy e uma lista de hosts monitorados pelo proxy.<br>Clicar no nome do host abre o formulário de configuração do host.|

Para configurar um novo proxy, clique no botão *Criar proxy* no canto superior direito.

[comment]: # ({/0fb3bafe-d8b90929})

[comment]: # ({d3e4ada9-1079c528})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Atualizar configuração* - atualiza a configuração dos proxies;
-   *Habilitar hosts* - altera o status dos hosts monitorados pelo proxy para *Monitorado*;
-   *Desabilitar hosts* - altera o status dos hosts monitorados pelo proxy para *Não monitorado*;
-   *Excluir* - exclui os proxies.

Para usar essas opções, marque as caixas de seleção antes dos respectivos proxies e clique no botão desejado.

[comment]: # ({/d3e4ada9-1079c528})

[comment]: # ({57e13861-de1da12a})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os proxies nos quais está interessado. Para melhor desempenho de pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de proxies. Se você clicar nele, um filtro ficará disponível onde você pode filtrar proxies por nome, modo e versão. Observe que a opção de filtro *Desatualizado* exibe proxies desatualizados (parcialmente suportados) e não suportados.

![](../../../../../assets/en/manual/web_interface/proxies_filter1.png){width="600"}

[comment]: # ({/57e13861-de1da12a})
