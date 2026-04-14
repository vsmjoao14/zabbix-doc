[comment]: # ({b0d207c5-b0d207c5})
# referência do método

Esta seção fornece uma visão geral das funções fornecidas pelo
API Zabbix e irá ajudá-lo a encontrar o caminho para as classes disponíveis
e métodos.

[comment]: # ({/b0d207c5-b0d207c5})

[comment]: # ({84120a97-53edf72e})
## Monitoramento

A API do Zabbix permite acessar o histórico e outros dados coletados durante o monitoramento.

[comment]: # ({/84120a97-53edf72e})

[comment]: # ({1a3dcbcf-1a3dcbcf})
#### Dashboards

Gerencie dashboards e crie relatórios agendados com base neles.

[API de dashboard](/manual/api/reference/dashboard) | [API de dashboard de template](/manual/api/reference/templatedashboard) | [API de relatório](/manual/api/reference/report)

[comment]: # ({/1a3dcbcf-1a3dcbcf})

[comment]: # ({ead86ed5-ead86ed5})
#### Cluster de alta disponibilidade

Recupere uma lista de nós do servidor e seus status.

[API de cluster de alta disponibilidade](/manual/api/reference/hanode)

[comment]: # ({/ead86ed5-ead86ed5})

[comment]: # ({46aecf9d-46aecf9d})
#### História

Recupere valores históricos coletados pelos processos de monitoramento do Zabbix para
apresentação ou processamento posterior.

[API de histórico](/manual/api/reference/history)

[comment]: # ({/46aecf9d-46aecf9d})

[comment]: # ({ce08707b-ce08707b})
#### Trends

Recupere valores de trends calculados pelo servidor Zabbix para apresentação ou
processamento adicional.

[API de tendências](/manual/api/reference/trend)

[comment]: # ({/ce08707b-ce08707b})

[comment]: # ({4e280d13-4e280d13})
#### Eventos

Recupere eventos gerados por triggers, descoberta de rede e outros
Sistemas Zabbix para gerenciamento de situação mais flexível ou de terceiros
integração de ferramentas.

[API de eventos](/manual/api/reference/event)

[comment]: # ({/4e280d13-4e280d13})

[comment]: # ({087f1047-087f1047})
#### Problemas

Recupere problemas de acordo com os parâmetros fornecidos.

[API de problema](/manual/api/reference/problem)

[comment]: # ({/087f1047-087f1047})

[comment]: # ({29b6c9a4-29b6c9a4})
#### Mapas

Configure mapas para criar representações dinâmicas detalhadas de sua infraestrutura de TI.

[Mapa API](/manual/api/reference/map)

[comment]: # ({/29b6c9a4-29b6c9a4})

[comment]: # ({ea863fe1-ea863fe1})
#### Tarefas

Interaja com o gerenciador de tarefas do servidor Zabbix, criando tarefas e recuperando
resposta.

[API de tarefas](/manual/api/reference/task)

[comment]: # ({/ea863fe1-ea863fe1})

[comment]: # ({2fae33fd-services})
## Serviços

A API do Zabbix permite acessar os dados coletados durante o monitoramento de serviços.

[comment]: # ({/2fae33fd-services})

[comment]: # ({2b35beaa-2b35beaa})
#### Acordo de Nível de Serviço

Definir objetivos de nível de serviço (SLO), recuperar indicadores de nível de serviço (SLI) detalhados
informações sobre o desempenho do serviço.

[API SLA](/manual/api/reference/sla)

[comment]: # ({/2b35beaa-2b35beaa})

[comment]: # ({891cbcad-891cbcad})
#### Serviços

Gerencie serviços para monitoramento de nível de serviço e recupere informações de SLA detalhadas sobre qualquer serviço.

[Serviço API](/manual/api/reference/service)

[comment]: # ({/891cbcad-891cbcad})

[comment]: # ({3ca050b4-467838af})
## Coleta de dados

A API do Zabbix permite que você gerencie a configuração do seu sistema de monitoramento.

[comment]: # ({/3ca050b4-467838af})

[comment]: # ({4fe0de77-4fe0de77})
#### Hosts e grupos de hosts

Gerencie grupos de hosts, hosts e tudo relacionado a eles, incluindo interfaces de host, macros de host e períodos de manutenção.

[API de Host](/manual/api/reference/host) | [API de Grupo de Host](/manual/api/reference/hostgroup) | [API de Interface de Host](/manual/api/reference/hostinterface) | [API de Macro de Usuário](/manual/api/reference/usermacro) | [API de Mapa de Valores](/manual/api/reference/valuemap) | [API de Manutenção](/manual/api/reference/maintenance)

[comment]: # ({/4fe0de77-4fe0de77})

[comment]: # ({29ae0d97-29ae0d97})
#### Itens

Defina os itens a serem monitorados.

[API do item](/manual/api/reference/item)

[comment]: # ({/29ae0d97-29ae0d97})

[comment]: # ({de0198b3-de0198b3})
#### Gatilhos

Configure gatilhos para notificá-lo sobre problemas em seu sistema. Gerencie as dependências de gatilho.

[API Trigger](/manual/api/reference/trigger)

[comment]: # ({/de0198b3-de0198b3})

[comment]: # ({f61b98cf-f61b98cf})
#### Gráficos

Edite gráficos ou itens de gráfico separados para melhor apresentação dos dados coletados.

[API de gráfico](/manual/api/reference/graph) | [Item do gráfico API](/manual/api/reference/graphitem)

[comment]: # ({/f61b98cf-f61b98cf})

[comment]: # ({e61f3b03-7a170077})
#### Templates e grupos de templates

Gerencie templates e vincule-os a hosts ou outros templates.

[API de Template](/manual/api/reference/template) | [API de Grupo de Template](/manual/api/reference/templategroup) | [API de Mapa de Valores](/manual/api/reference/valuemap)

[comment]: # ({/e61f3b03-7a170077})

[comment]: # ({61993c62-61993c62})
#### Descoberta de baixo nível (Low-level discovery)

Configure regras de descoberta de baixo nível, bem como item, gatilho e protótipos de gráfico para monitorar entidades dinâmicas.

[regra LLD API](/manual/api/reference/discoveryrule) | [Protótipo de item
API](/manual/api/reference/itemprototype) | [Protótipo de gatilho
API](/manual/api/reference/triggerprototype) | [Protótipo de gráfico
API](/manual/api/reference/graphprototype) | [Protótipo do host
API](/manual/api/reference/hostprototype)

[comment]: # ({/61993c62-61993c62})

[comment]: # ({63c25731-63c25731})
#### Correlação de eventos

Crie regras de correlação de eventos personalizados.

[Correlação API](/manual/api/reference/correlation)

[comment]: # ({/63c25731-63c25731})

[comment]: # ({91788676-91788676})
#### Descoberta de rede

Gerencie regras de descoberta em nível de rede para localizar e monitorar automaticamente novos hosts. Obtenha acesso total a informações sobre serviços descobertos e hosts.

[Regra de descoberta API](/manual/api/reference/drule) | [Verificação de descoberta
API](/manual/api/reference/dcheck) | [Host descoberto
API](/manual/api/reference/dhost) | [Serviço descoberto
API](/manual/api/reference/dservice)

[comment]: # ({/91788676-91788676})

[comment]: # ({56f63ece-56f63ece})
#### Exportar e importar

Exporte e importe dados de configuração do Zabbix para backups de configuração, migração ou atualizações de configuração em grande escala.

[configuração API](/manual/api/reference/configuration)

[comment]: # ({/56f63ece-56f63ece})

[comment]: # ({e083e0e0-e083e0e0})
#### Monitoramento da Web

Configure cenários da web para monitorar seus aplicativos e serviços da web.

[Cenário da Web API](/manual/api/reference/httptest)

[comment]: # ({/e083e0e0-e083e0e0})

[comment]: # ({21240961-alerts})
## Alertas

A API do Zabbix permite que você gerencie as ações e alertas do seu sistema de monitoramento.

[comment]: # ({/21240961-alerts})

[comment]: # ({3ea1b33b-3ea1b33b})
#### Ações e alertas

Definir ações e operações para notificar os usuários sobre determinados eventos ou executar comandos remotos automaticamente. Tenha acesso a informações sobre alertas gerados e seus receptores.

[Ação API](/manual/api/reference/action) | [Alerta API](/manual/api/reference/alert)

[comment]: # ({/3ea1b33b-3ea1b33b})

[comment]: # ({db21e75f-media})
#### Tipos de mídia

Configure tipos de mídia e várias maneiras pelas quais os usuários receberão alertas.

[API de tipo de mídia](/manual/api/reference/mediatype)

[comment]: # ({/db21e75f-media})

[comment]: # ({4e5421dd-4e5421dd})
#### Scripts

Configure e execute scripts para ajudá-lo em suas tarefas diárias.

[API de Script](/manual/api/reference/script)

[comment]: # ({/4e5421dd-4e5421dd})

[comment]: # ({9b5ff098-users})
## Usuários

A API do Zabbix permite gerenciar os usuários do seu sistema de monitoramento.

[comment]: # ({/9b5ff098-users})

[comment]: # ({efe6ebed-c2d096e3})
#### Usuários e grupos de usuários

Adicione usuários que terão acesso ao Zabbix, atribua-os a grupos de usuários
e conceda permissões. Crie funções para gerenciamento granular dos direitos
dos usuários.

[API de usuário](/manual/api/reference/user) | [API de grupo de
usuários](/manual/api/reference/usergroup) | [API de diretório de
usuários](/manual/api/reference/userdirectory) | [API de função de
usuário](/manual/api/reference/role)

[comment]: # ({/efe6ebed-c2d096e3})

[comment]: # ({4050de56-4050de56})
#### Tokens de API

Gerencie tokens de autorização.

[Token API](/manual/api/reference/token)

[comment]: # ({/4050de56-4050de56})

[comment]: # ({a1c36c8e-a1c36c8e})
#### Autenticação

Altere as opções de configuração de autenticação.

[API de autenticação](/manual/api/reference/authentication)

[comment]: # ({/a1c36c8e-a1c36c8e})

[comment]: # ({1df017e9-ad3cb7b9})
## Administração

Com a API do Zabbix, você pode alterar as configurações de administração do seu sistema de monitoramento.

[comment]: # ({/1df017e9-ad3cb7b9})

[comment]: # ({6897171d-925840a1})
#### Geral

Altere certas opções globais de configuração.

[API de Autoregistro](/manual/api/reference/autoregistration)
 | [API de Mapa de Ícones](/manual/api/reference/iconmap)
 | [API de Imagem](/manual/api/reference/image)
 | [API de Configurações](/manual/api/reference/settings)
 | [API de Expressão Regular](/manual/api/reference/regexp)
 | [API de Módulo](/manual/api/reference/module)
 | [API de Conector](/manual/api/reference/connector)

[comment]: # ({/6897171d-925840a1})

[comment]: # ({7f66a89c-audit})
#### Log de auditoria

Acompanhe as alterações de configuração feitas por cada usuário.

[API de log de auditoria](/manual/api/reference/auditlog)

[comment]: # ({/7f66a89c-audit})

[comment]: # ({92411ee5-housekeeping})
#### Housekeeping

Configure o housekeeping.

[Housekeeping API](/manual/api/reference/housekeeping)

[comment]: # ({/92411ee5-housekeeping})

[comment]: # ({ca8a8603-feb914d9})
#### Proxies e grupos de proxies

Gerencie os proxies usados em sua configuração de monitoramento distribuído.

[API de proxy](/manual/api/reference/proxy) | [API de grupo de proxy](/manual/api/reference/proxygroup)

[comment]: # ({/ca8a8603-feb914d9})

[comment]: # ({c91a6fe3-macros})
#### Macros

Gerenciar macros.

[API de macro de usuário](/manual/api/reference/usermacro)

[comment]: # ({/c91a6fe3-macros})

[comment]: # ({3b3700b0-3b3700b0})
### Informações da API

Recupere a versão da API do Zabbix para que seu aplicativo possa
usar recursos específicos da versão.

[API info API](/manual/api/reference/apiinfo)

[comment]: # ({/3b3700b0-3b3700b0})
