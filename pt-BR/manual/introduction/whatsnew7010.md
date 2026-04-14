[comment]: # ({31822348-497c3c0f})
# 15 Novidades no Zabbix 7.0.10

Veja as [mudanças incompatíveis](/manual/installation/upgrade_notes_7010#breaking_changes) para esta versão.

[comment]: # ({/31822348-497c3c0f})

[comment]: # ({bc7b3e24-ea823e9d})
#### Suporte ao PHP

A versão máxima suportada para o PHP agora é a 8.4.

[comment]: # ({/bc7b3e24-ea823e9d})

[comment]: # ({14ad1f32-0f30a79c})
#### Suporte ao TimescaleDB 2.18

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o TimescaleDB agora é 2.18.X.

[comment]: # ({/14ad1f32-0f30a79c})

[comment]: # ({611352ab-9d1fc101})
#### Cálculo do status de disponibilidade do host

O status de [disponibilidade](/manual/web_interface/frontend_sections/data_collection/hosts) de todas as interfaces de host de um único tipo (Agent, SNMP, IPMI, JMX) agora é determinado apenas por aquelas interfaces que são usadas por pelo menos um item habilitado.
Não é mais determinado por todas as interfaces do mesmo tipo, independentemente de qualquer item usá-las.

[comment]: # ({/611352ab-9d1fc101})

[comment]: # ({ca1237a8-badc718d})
#### Coluna de informações na lista de ações

Uma coluna *Info* foi adicionada à [lista de ações](/manual/web_interface/frontend_sections/alerts/actions). Se tudo estiver funcionando corretamente, nada é exibido nesta coluna. Em caso de erros, como operações de ação ausentes ou condições após upgrade/descoberta de baixo nível, um ícone de aviso é exibido. Você pode passar o mouse sobre o ícone para ver uma dica de ferramenta com a descrição do erro.

Além disso, as ações não estão mais sendo desabilitadas:

-    se um usuário excluir objetos usados em condições ou operações de ação;
-    se objetos usados em condições ou operações de ação não forem mais descobertos pela descoberta de baixo nível e tiverem sido removidos (após o período *Excluir recursos perdidos*).

Agora, ao tentar excluir objetos que são usados em condições ou operações de ação, o usuário receberá uma mensagem de erro correspondente. Anteriormente, os objetos eram simplesmente excluídos sem qualquer aviso e a ação era desabilitada, o que não era totalmente transparente.

[comment]: # ({/ca1237a8-badc718d})

[comment]: # ({6275a3b4-77b8faf5})
#### Parâmetro de usuário adicionado ao plugin Redis do Zabbix agent 2

No arquivo de configuração do [plugin Redis do Zabbix agent 2](/manual/appendix/config/zabbix_agent2_plugins/redis_plugin), o parâmetro `User` agora permite especificar um nome de usuário para autenticação com servidores Redis que usam Listas de Controle de Acesso (ACLs), o que fornece uma alternativa ao uso de uma senha global de administrador.

[comment]: # ({/6275a3b4-77b8faf5})

[comment]: # ({cfdd81d0-c9188a48})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.10).

[comment]: # ({/cfdd81d0-c9188a48})
