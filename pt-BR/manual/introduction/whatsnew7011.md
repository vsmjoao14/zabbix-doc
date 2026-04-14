[comment]: # ({6378a505-52e806d3})
# 16 Novidades do Zabbix 7.0.11

[comment]: # ({/6378a505-52e806d3})

[comment]: # ({e34b4ee6-f08ccac3})
#### Resolução de DNS assíncrona

O agent poller e o SNMP poller agora podem ser configurados para usar a biblioteca *c-ares* (versão 1.16.0 ou mais recente) em vez do resolvedor de DNS *libevent*. Isso permite uma resolução de DNS potencialmente mais rápida e flexível.

Para habilitar o c-ares, o Zabbix deve ser [configurado](/manual/installation/install#configure-the-sources) com a opção `--with-ares`.

Observe que, a partir do c-ares 1.31.0, o cache de DNS é ativado por padrão.

[comment]: # ({/e34b4ee6-f08ccac3})

[comment]: # ({24d0dfdb-74778a24})
#### Integrações de Webhook atualizadas

Os seguintes webhooks prontos para uso agora suportam todos os tipos de eventos e foram aprimorados para eficiência de código, manutenção e funcionalidade, com alterações refletidas na documentação:

-   [Discord](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/discord/README.md?at=refs%2Fheads%2Frelease%2F7.0) - script atualizado para usar a API Discord v10; formato de mensagem personalizada codificado para eventos baseados em trigger removido.
-   [GitHub](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/github/README.md?at=refs%2Fheads%2Frelease%2F7.0) - parâmetro de versão da API do GitHub introduzido para usar uma versão estática em vez da mais recente; em casos de escalonamento, problemas existentes agora são atualizados em vez de novos serem criados; rótulos de problemas e prefixos ajustáveis nos parâmetros do webhook adicionados.
-   [GLPI](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/glpi/README.md?at=refs%2Fheads%2Frelease%2F7.0) - modelos de mensagens atualizados.
-   [Jira](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira/README.md?at=refs%2Fheads%2Frelease%2F7.0) - ações de trigger e serviço agora suportam o mapeamento das severidades de eventos do Zabbix para as prioridades de tickets do Jira (via parâmetros `severity_information`, `severity_high`, etc.); suporte para prioridades personalizadas do Jira adicionado a todas as ações de autorregistro, descoberta e internas (via parâmetros `jira_priority_discovery`, `jira_priority_autoregistration`, `jira_priority_internal`); campos personalizados do Jira para criação de tickets adicionados a todas as ações (anteriormente apenas trigger); mensagens de eventos de problema agora são enviadas para a descrição do ticket do Jira, e mensagens padrão de eventos OK agora são adicionadas como comentários.
-   [Jira Service Management](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira_service_management/README.md?at=refs%2Fheads%2Frelease%2F7.0) (anteriormente Jira Service Desk) - ações de trigger e serviço agora suportam o mapeamento das severidades de eventos do Zabbix para as prioridades de tickets do Jira; suporte para prioridades personalizadas do Jira adicionado a todas as ações de autorregistro, descoberta e internas; campos personalizados do Jira para criação de tickets adicionados a todas as ações (anteriormente apenas trigger); suporte adicionado para campos personalizados de data e hora, botão de opção, caixa de seleção, escolha única e múltipla; comportamento do campo personalizado de URL ajustado; suporte para rótulos de tickets adicionado e formato do nome do problema atualizado para corresponder ao tipo de mídia [Jira](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira/README.md?at=refs%2Fheads%2Frelease%2F7.0); opções de comentário privado (padrão) e público agora disponíveis para escalonamentos; em casos em que a severidade do evento é atualizada entre escalonamentos, a prioridade da tarefa não retorna mais ao original.
-   [MS Teams](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/msteams/README.md?at=refs%2Fheads%2Frelease%2F7.0) - modelos de mensagens atualizados.
-   [OTRS CE](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/otrs_ce/README.md?at=refs%2Fheads%2Frelease%2F7.0) - suporte adicionado para fechamento de incidentes de problemas resolvidos.
-   [PagerDuty](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/pagerduty/README.md?at=refs%2Fheads%2Frelease%2F7.0) - suporte adicionado para fechamento de incidentes de problemas resolvidos; token da API movido para as configurações de mídia do usuário via `{ALERT.SENDTO}`.
-   [Slack](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/slack/README.md?at=refs%2Fheads%2Frelease%2F7.0) - parâmetro obsoleto `slack_as_user` removido; modelos implementados para mensagens enviadas ao Slack.
-   [Telegram](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/telegram/README.md?at=refs%2Fheads%2Frelease%2F7.0) - suporte para mensagens de resposta adicionado.
-   [Zammad](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/zammad/README.md?at=refs%2Fheads%2Frelease%2F7.0) - grupo de usuários anteriormente codificado “Users” movido para um parâmetro do webhook; tags de eventos não são mais criadas por padrão.

[comment]: # ({/24d0dfdb-74778a24})

[comment]: # ({e2e4cc7c-daa5beb4})
#### Plugin SMART para o Zabbix agent 2 atualizado

A chave de item `smart.disk.get` no [plugin SMART do Zabbix agent 2](/manual/appendix/config/zabbix_agent2_plugins/smart_plugin) agora retorna valores brutos e normalizados para os atributos SMART.

[comment]: # ({/e2e4cc7c-daa5beb4})

[comment]: # ({4dd2e111-b11ef9aa})
#### Melhorias de desempenho

O desempenho da atualização de tendências no TimescaleDB foi aumentado usando upserts em vez de updates.

O desempenho do Zabbix server foi aprimorado implementando a sincronização paralela de tendências e evitando consultas de intervalo, resultando em tempos de desligamento mais rápidos no MySQL, PostgreSQL e TimescaleDB.

[comment]: # ({/4dd2e111-b11ef9aa})

[comment]: # ({61643bb4-56aab526})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.11).

[comment]: # ({/61643bb4-56aab526})

[comment]: # ({2300ef51-38b36528})
#### Layout aprimorado para a opção “Personalizado em caso de falha” no pré-processamento de item

As opções "Personalizado em caso de falha" da aba [pré-processamento de valor do item](/manual/config/items/preprocessing) agora são exibidas corretamente em todos os idiomas suportados. Anteriormente, o desalinhamento em algumas traduções levava a ambiguidades na configuração ao definir ações personalizadas de tratamento de erros para etapas de pré-processamento. Com esta correção, o controle é renderizado de forma consistente e, após selecionar a caixa de seleção "Personalizado em caso de falha", as opções disponíveis agora são apresentadas como uma lista suspensa em vez de botões de opção — proporcionando uma interface mais clara e compacta.

[comment]: # ({/2300ef51-38b36528})
