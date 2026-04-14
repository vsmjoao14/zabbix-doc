[comment]: # ({486cd6dc-fb8f0d5a})
# 1 Alta disponibilidade

[comment]: # ({/486cd6dc-fb8f0d5a})

[comment]: # ({45336edb-ea8bc3db})
### Visão geral

Alta disponibilidade (HA) é normalmente exigida em infraestruturas críticas
que não podem se dar ao luxo de ter praticamente nenhum tempo de inatividade. Portanto, para qualquer serviço que
possa falhar, deve haver uma opção de failover disponível para assumir o controle
caso o serviço atual falhe.

O Zabbix oferece uma solução de alta disponibilidade **nativa** que é fácil de
configurar e não requer nenhum conhecimento prévio de HA. A HA nativa do Zabbix
pode ser útil como uma camada extra de proteção contra falhas de software/hardware
do Zabbix server ou para ter menos tempo de inatividade devido à manutenção.

No modo de alta disponibilidade do Zabbix, vários Zabbix servers são executados como
nós em um cluster. Enquanto um Zabbix server no cluster está ativo,
os outros estão em espera, prontos para assumir se necessário.

![](../../../../assets/en/manual/config/zabbix_ha.png)

A mudança para o Zabbix HA não é comprometedora. Você pode voltar para a operação
autônoma a qualquer momento.

Veja também: [Detalhes da implementação](#implementation-details)

[comment]: # ({/45336edb-ea8bc3db})

[comment]: # ({c6caa06e-567d3671})
### Habilitando alta disponibilidade

[comment]: # ({/c6caa06e-567d3671})

[comment]: # ({60d3fc57-23e81771})
##### Iniciando o Zabbix server como nó de cluster

Dois parâmetros são necessários na [configuração](/manual/appendix/config/zabbix_server) do server 
para iniciar um Zabbix server como nó de cluster:

-    O parâmetro **HANodeName** deve ser especificado para cada Zabbix server 
que será um nó de cluster HA.

Este é um identificador de nó exclusivo (por exemplo, `zabbix-node-01`) pelo qual o server será referenciado nas configurações do agent 
e do proxy. Se você não especificar o HANodeName, o server será 
iniciado no modo standalone.

-    O parâmetro **NodeAddress** deve ser especificado para cada nó.

O parâmetro NodeAddress (endereço:porta) será usado pelo frontend do Zabbix para se conectar 
ao nó ativo do server. O NodeAddress deve corresponder ao IP ou nome FQDN do respectivo Zabbix server.

Reinicie todos os Zabbix servers após fazer alterações nos arquivos de configuração. Eles serão 
agora iniciados como nós de cluster. O novo status dos servers pode ser visto em 
*Relatórios* → *[Informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix##high-availability-nodes)* 
e também executando:

```
zabbix_server -R ha_status
```

Este comando em tempo de execução registrará o status atual do cluster HA no log do Zabbix server (e no stdout):

![](../../../../assets/en/manual/config/runtime_ha_status.png){width="600"}

[comment]: # ({/60d3fc57-23e81771})

[comment]: # ({847772ad-3e9035e5})
##### Preparando o frontend

Certifique-se de que o endereço:porta do Zabbix server **não esteja definido** na configuração do frontend (encontrada em `conf/zabbix.conf.php` no diretório de arquivos do frontend).

![](../../../../assets/en/manual/config/frontend_conf_server_port.png){width="600"}

O frontend do Zabbix irá detectar automaticamente o nó ativo lendo as configurações da tabela de nós no banco de dados do Zabbix. O endereço do nó ativo será usado como o endereço do Zabbix server.

[comment]: # ({/847772ad-3e9035e5})

[comment]: # ({2f714fac-d47b6ef3})
##### Configuração do proxy

Os nós do cluster HA (servidores) devem ser listados na configuração do 
proxy Zabbix passivo ou ativo.

Para um proxy passivo, os nomes dos nós devem ser listados no parâmetro 
Server [parameter](/manual/appendix/config/zabbix_proxy) do proxy, 
separados por uma **vírgula**.

```
Server=zabbix-node-01,zabbix-node-02
```

Para um proxy ativo, os nomes dos nós devem ser listados no parâmetro 
Server [parameter](/manual/appendix/config/zabbix_proxy) do proxy, 
separados por um **ponto e vírgula**.
```
Server=zabbix-node-01;zabbix-node-02
```

[comment]: # ({/2f714fac-d47b6ef3})

[comment]: # ({38a0f5af-f2fc0e77})
##### Configuração do agent

Os nós do cluster HA (servers) devem ser listados na configuração do 
Zabbix agent ou Zabbix agent 2.

![](../../../../assets/en/manual/config/zabbix_ha_agent.png)

Para habilitar checagens passivas, os nomes dos nós devem ser listados no parâmetro Server
[parameter](/manual/appendix/config/zabbix_agentd), separados por **vírgula**.

```
Server=zabbix-node-01,zabbix-node-02
```

Para habilitar checagens ativas, os nomes dos nós devem ser listados no parâmetro ServerActive
[parameter](/manual/appendix/config/zabbix_agentd). Observe que para 
checagens ativas os nós devem ser separados por ponto e vírgula de quaisquer outros 
servers, enquanto os próprios nós devem ser separados por **ponto e vírgula**, por exemplo:

```
ServerActive=zabbix-node-01;zabbix-node-02
```

[comment]: # ({/38a0f5af-f2fc0e77})

[comment]: # ({7b57e8f3-311341fc})
### Failover para o nó de standby

O Zabbix fará o failover para outro nó automaticamente se o nó ativo parar. 
Deve haver pelo menos um nó em status de standby para que o failover aconteça.

Quão rápido será o failover? Todos os nós atualizam seu último tempo de acesso (e status, se 
for alterado) a cada 5 segundos. Então:

-   Se o nó ativo for desligado e conseguir reportar seu status 
como "parado", outro nó assumirá em **5 segundos**.

-   Se o nó ativo for desligado/tornar-se indisponível sem conseguir atualizar 
seu status, os nós de standby esperarão pelo **failover delay** + 5 segundos para assumir

O failover delay é configurável, com o intervalo suportado entre 10 segundos e 15 
minutos (um minuto por padrão). Para alterar o failover delay, você pode executar:

```
zabbix_server -R ha_set_failover_delay=5m
```

[comment]: # ({/7b57e8f3-311341fc})

[comment]: # ({32627f3e-593144b8})
### Gerenciando o cluster HA

O status atual do cluster HA pode ser gerenciado usando as opções dedicadas de
[controle em tempo de execução](/manual/concepts/server#runtime_control):

-   `ha_status` - registra o status do cluster HA no log do Zabbix server (e no stdout)
-   `ha_remove_node=target` - remove um nó HA identificado por seu
    \<target\> - nome ou ID do nó (o nome/ID pode ser
    obtido a partir da saída da execução do ha\_status), por exemplo:

```
zabbix_server -R ha_remove_node=zabbix-node-02
```

Observe que nós ativos/standby não podem ser removidos.

-   `ha_set_failover_delay=delay` - define o atraso de failover do HA (entre 10 segundos e 15 minutos; sufixos de tempo são suportados, por exemplo, 10s, 1m)

O status do nó pode ser monitorado:

-   em *Relatórios* → *[Informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix#high-availability-nodes)*
-   no widget *Informações do sistema* do dashboard
-   usando a opção de controle em tempo de execução `ha_status` do server (veja acima).

O item interno `zabbix[cluster,discovery,nodes]` pode ser usado para descoberta de nós, pois retorna um JSON com as informações do nó de alta disponibilidade.

[comment]: # ({/32627f3e-593144b8})

[comment]: # ({fcf2cf5e-82cd7e56})
### Desabilitando o cluster HA

Para desabilitar um cluster de alta disponibilidade:

-   faça cópias de backup dos arquivos de configuração
-   pare os nodes em standby
-   remova o parâmetro HANodeName do servidor primário ativo
-   reinicie o servidor primário (ele será iniciado no modo standalone)

[comment]: # ({/fcf2cf5e-82cd7e56})

[comment]: # ({a10496ea-7d944a36})
### Atualizando o cluster HA

Para realizar uma atualização de versão principal para os nós HA:

-   pare todos os nós;
-   crie um backup completo do banco de dados;
-   se o banco de dados usar replicação, certifique-se de que todos os nós estejam sincronizados e sem problemas. Não atualize se a replicação estiver quebrada.
-   selecione um único nó que executará a atualização do banco de dados, altere sua configuração para o modo standalone comentando HANodeName e [atualize](/manual/installation/upgrade) ele;
-   certifique-se de que a atualização do banco de dados foi totalmente concluída (*Informações do sistema* deve exibir que o Zabbix server está em execução);
-   reinicie o nó em modo HA;
-   atualize e inicie o restante dos nós (não é necessário alterá-los para o modo standalone, pois o banco de dados já está atualizado neste ponto).

Em uma atualização de versão secundária, basta atualizar o primeiro nó, certificar-se de que ele foi atualizado e está em execução e, em seguida, iniciar a atualização no próximo nó.

[comment]: # ({/a10496ea-7d944a36})

[comment]: # ({15bf4a9f-f4d3143a})
### Detalhes da implementação

O cluster de alta disponibilidade (HA) é uma solução opcional e é suportado para o Zabbix server. A solução nativa de HA foi projetada para ser simples de usar, funcionará entre sites e não possui requisitos específicos para os bancos de dados que o Zabbix reconhece. Os usuários são livres para usar a solução nativa de HA do Zabbix ou uma solução de HA de terceiros, dependendo do que melhor se adapta aos requisitos de alta disponibilidade em seu ambiente.

A solução consiste em várias instâncias ou nós do zabbix\_server. Cada nó:

-   é configurado separadamente
-   usa o mesmo banco de dados
-   pode ter vários modos: ativo, standby, indisponível, parado

Apenas um nó pode estar ativo (em funcionamento) por vez. Um nó standby executa apenas um processo - o gerenciador de HA. Um nó standby não faz coleta de dados, processamento ou outras atividades regulares do server; eles não escutam em portas; possuem conexões mínimas com o banco de dados.

Tanto os nós ativos quanto os standby atualizam seu último tempo de acesso a cada 5 segundos. Cada nó standby monitora o último tempo de acesso do nó ativo. Se o último tempo de acesso do nó ativo ultrapassar o número de segundos definido em 'failover delay', o nó standby se torna o nó ativo e atribui o status 'indisponível' ao nó ativo anterior.

O nó ativo monitora sua própria conectividade com o banco de dados - se ela for perdida por mais de `failover delay-5` segundos, ele deve parar todo o processamento e mudar para o modo standby. O nó ativo também monitora o status dos nós standby - se o último tempo de acesso de um nó standby ultrapassar o número de segundos definido em 'failover delay', o nó standby recebe o status 'indisponível'.

Os nós foram projetados para serem compatíveis entre versões menores do Zabbix.

[comment]: # ({/15bf4a9f-f4d3143a})
