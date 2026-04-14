[comment]: # aside: 4

[comment]: # ({4586a3ab-1878ebdb})
# Principais diferenças do Zabbix Cloud

[comment]: # ({/4586a3ab-1878ebdb})

[comment]: # ({3863d4e9-78206528})
## Introdução

[Zabbix Cloud](https://zabbix.com/cloud) é uma plataforma baseada em nuvem que permite aos seus usuários executar instâncias autônomas do Zabbix na nuvem (nós em nuvem).

Em comparação com uma implantação regular do Zabbix no local:

-   Não é necessária instalação nem manutenção.
-   Os nós em nuvem são totalmente gerenciados pela Zabbix.
-   Os nós em nuvem podem ser iniciados em poucos minutos.

Este serviço é oferecido no modelo pay-as-you-go (há um **teste gratuito** disponível).

[comment]: # ({/3863d4e9-78206528})

[comment]: # ({d1532222-9c880c53})
#### Tabela de comparação

Embora a maior parte da funcionalidade seja semelhante entre instalações Zabbix on-premise e nós em nuvem, também existem diferenças.
Abaixo está uma tabela de comparação resumida.
As seções seguintes descrevem itens selecionados em detalhes.

|Recurso / Aspecto|Zabbix Cloud|Zabbix on‑premises|
|--|----|----|
|*Ciclo de lançamento*|Acompanha os [lançamentos](https://www.zabbix.com/life_cycle_and_release_policy) LTS|Você escolhe sua versão do Zabbix (estável, beta, builds customizados)|
|*Facilidade de uso*|Plataforma pronta para uso, totalmente gerenciada pela Zabbix|Requer [instalação](/manual/installation), configuração e manutenção|
|*Correção de vulnerabilidades*|Correção automática do SO/Zabbix|Correção manual pelo usuário|
|*Certificado HTTPS*|Certificado válido pronto para uso (sem Let's Encrypt)|Autoassinado por padrão (Let's Encrypt ou outra CA pode ser configurada)|
|*Desempenho do BD*<br>(INSERT/UPDATE/SELECT)|Particionamento automático para velocidade máxima; sem DELETEs de longa duração|Particionamento e limpeza manuais (transações DELETE longas são possíveis)|
|*Ajuste de desempenho*|Pré-ajustado pela equipe Zabbix Cloud (sem changelogs)|Total visibilidade e controle sobre parâmetros de ajuste|
|*Controle de firewall*|Gerenciado pela equipe Zabbix Cloud; portas GUI/trapper não expostas publicamente|Controle total das regras de firewall e exposição de portas|
|*Isolamento e proteção do BD*|Altamente isolado, sem acesso direto ao BD/SSH|Depende da sua rede e [segurança](/manual/best_practices/security) do host|
|*Alta disponibilidade (HA)*|Executado em uma plataforma de nuvem altamente disponível,<br>proxies Zabbix podem ser usados para maior resiliência na coleta de dados|HA gerenciada pelo usuário|
|*[Traps SNMP](#snmp-traps)*|Apenas via proxy dedicado (sem receptor de trap HA/balanceado)|Direto ou via proxy, HA/balanceamento possível|
|*[Polling SNMP](#snmp-polling)*|Difícil sem proxies (cada dispositivo precisa de NAT/porta customizada)|[Polling SNMP](/manual/config/items/itemtypes/snmp) nativo; proxy opcional|
|*[Configurações de retenção](#retention-settings)*|[Histórico/Tendências/Auditoria](/cloud/node_configuration#history-tab) apenas via UI (sem API ou arquivo de configuração)|Configurável no [arquivo de configuração do server](/manual/appendix/config/zabbix_server) ou via [API](/manual/api/reference#monitoring)|
|*[Scripts customizados](#custom-scripts)*|[`AlertScriptsPath`](/manual/appendix/config/zabbix_server#alertscriptspath), [`ExternalScripts`](/manual/appendix/config/zabbix_server#externalscripts), módulos frontend e da comunidade não suportados|Totalmente suportado (caminho de [scripts](/manual/config/notifications/media/script), [módulos](/manual/extensions/frontendmodules), integrações)|
|*[Monitoramento ODBC](#odbc-monitoring)*|Apenas PostgreSQL (driver `{postgresql}`); plugin MariaDB presente como placeholder|ODBC para PostgreSQL, MySQL, Oracle, etc. - totalmente configurável|
|*Limitação de chamadas ODBC*|Não é possível ([`StartODBCPollers=1`]((/manual/appendix/config/zabbix_server#startodbcpollers)) apenas; queries pesadas bloqueiam outros trabalhos)|Totalmente ajustável quantidade de pollers e agendamento|
|*[Upload de certificado SAML](#saml-certificate-upload)*|Não suportado|Suportado via UI ou API|
|*[Relatórios agendados](#scheduled-reports)*|Deve [criar](/manual/config/notifications/media#configuring-media-type) seu próprio Email (script não suportado)|Suporta script e Email prontos para uso|
|*[Interface do host para checagens ativas](#active-checks-interface)*|Endereço IP emitido pela plataforma (criado automaticamente)|Interfaces gerenciadas por você; IPs sob seu controle|

[comment]: # ({/d1532222-9c880c53})

[comment]: # ({d0e4c321-differences})
#### Diferenças de recursos

[comment]: # ({/d0e4c321-differences})

[comment]: # ({7fbeee69-traps})
##### Traps SNMP

[Traps SNMP](/manual/config/items/itemtypes/snmptrap) são suportadas apenas por meio de um proxy Zabbix dedicado.
Se o monitoramento de traps SNMP for necessário, o balanceamento de carga automatizado ou alta disponibilidade para o proxy não poderá ser usado porque as traps SNMP devem ser enviadas para um único endereço IP.

[comment]: # ({/7fbeee69-traps})

[comment]: # ({582d9d24-polling})
##### SNMP polling  
Sem proxies, o SNMP polling requer que cada dispositivo seja exposto via NAT e portas personalizadas.

[comment]: # ({/582d9d24-polling})

[comment]: # ({33c2f559-settings})
##### Configurações de retenção

Os períodos de retenção de [histórico, tendências e log de auditoria](/cloud/node_configuration#history-tab) só podem ser configurados pela interface web na nuvem.
Essas configurações não podem ser feitas através do `zabbix_server.conf` ou da API.

Substituições manuais de histórico por item não são suportadas (o particionamento é controlado globalmente).
As URLs dos nós em nuvem não aceitam os mesmos parâmetros de consulta que as instalações locais.

[comment]: # ({/33c2f559-settings})

[comment]: # ({b7ea17c1-scripts})
##### Scripts personalizados

Os seguintes tipos de scripts personalizados não são suportados pelo Zabbix Cloud:

-   Scripts de alerta (`AlertScriptsPath`)
-   Scripts externos (`ExternalScripts`)
-   Scripts de frontend no Zabbix Server

Módulos de frontend desenvolvidos pela comunidade não podem ser instalados.

[comment]: # ({/b7ea17c1-scripts})

[comment]: # ({1b9f04a1-monitoring})
##### Monitoramento ODBC

O Zabbix Cloud suporta o [monitoramento ODBC](/manual/config/items/itemtypes/odbc_checks) apenas para PostgreSQL.
Use o [template ODBC](/manual/config/templates_out_of_the_box/odbc_checks) oficial do Zabbix e defina a string de conexão no template usando:

```yaml
Driver={postgresql}
```

Um plugin MariaDB também está instalado, mas atualmente não está funcional.
Se for utilizado, defina:

```yaml
Driver={mysql}
```

::: noteimportant
Não há configuração funcional conhecida para Oracle MySQL 8.0 no Zabbix Cloud.
Embora consultas simples (como `SELECT 1`) possam ser bem-sucedidas, consultas mais complexas retornam `SQL_ERROR`.<br><br>
Não é possível limitar as chamadas ODBC (`StartODBCPollers=1` apenas).
Relatórios síncronos pesados podem impactar o desempenho, e apenas um único `SELECT` pode ser executado por vez.
:::

[comment]: # ({/1b9f04a1-monitoring})

[comment]: # ({ad8acde6-access})
##### Acesso à infraestrutura

O Zabbix Cloud não fornece acesso SSH aos nós subjacentes, nem permite conexões diretas ao banco de dados (por exemplo, à porta 3306).
Todas as atividades de configuração, monitoramento e solução de problemas devem ser realizadas por meio da interface da nuvem ou da API, garantindo que as camadas do sistema operacional e do banco de dados permaneçam isoladas e seguras.

[comment]: # ({/ad8acde6-access})

[comment]: # ({60d79322-checks})
##### Interface de verificação ativa

[Verificações ativas](/manual/appendix/items/activepassive#active-checks) na nuvem criam automaticamente uma interface de host com um IP não relacionado à sua rede local.
Por padrão, esse IP pode ser externo.
Para manter a consistência, você pode excluir ou ajustar manualmente a interface do host após a criação.

[comment]: # ({/60d79322-checks})

[comment]: # ({5e82700f-upload})
##### Upload de certificado SAML

A [autenticação SAML](/manual/web_interface/frontend_sections/users/authentication/saml) não é suportada porque poucos provedores aceitam mensagens SAML não criptografadas ou não assinadas.

[comment]: # ({/5e82700f-upload})

[comment]: # ({1cd577ac-reports})
##### Relatórios agendados

O tipo de mídia padrão *Cloud Email* usa um transporte de script e não pode ser usado para [relatórios agendados](/manual/web_interface/frontend_sections/reports/scheduled).
Para enviar relatórios por e-mail:

1. Crie um novo tipo de mídia Email.
2. Atribua o e-mail à sua conta em *Configurações do usuário > Mídia*.
3. Selecione esse tipo de mídia ao configurar relatórios agendados.

[comment]: # ({/1cd577ac-reports})
