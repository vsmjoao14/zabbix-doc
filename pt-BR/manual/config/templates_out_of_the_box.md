[comment]: # ({f733158d-f733158d})
# 9 Modelos prontos para uso

[comment]: # ({/f733158d-f733158d})

[comment]: # ({e25b160f-0cc95643})
#### Visão geral

O Zabbix fornece um conjunto crescente de [templates](/manual/config/templates) pré-configurados para simplificar e agilizar a configuração dos alvos de monitoramento.

Todos os templates prontos para uso estão disponíveis em *Coleta de dados* → [*Templates*](/manual/web_interface/frontend_sections/data_collection/templates).

Ao atualizar o Zabbix, os templates existentes não são atualizados automaticamente para evitar a sobrescrição de modificações personalizadas.
Para atualizar os templates existentes ou adicionar novos, consulte [Atualização de template](#template-upgrade).

Use a barra lateral para acessar informações sobre tipos específicos de templates e requisitos de operação.

Veja também:

-   [Vinculando um template](/manual/config/templates/linking#linking_a_template)
-   [Problemas conhecidos para templates](/manual/installation/known_issues#templates)

[comment]: # ({/e25b160f-0cc95643})

[comment]: # ({1231eb3b-b2639351})
#### Atualização de template

Para atualizar templates existentes ou adicionar novos após uma atualização do Zabbix:

1. Acesse o [repositório Git do Zabbix](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates?at=refs%2Fheads%2Frelease%2F7.0).
2. No seletor de branch (sob o rótulo *Source*), escolha o branch que corresponde à sua versão do Zabbix (por exemplo, *release/7.0* para o Zabbix 7.0).
3. Abra o template que deseja adicionar ou atualizar (por exemplo, [MySQL by Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent?at=refs%2Fheads%2Frelease%2F7.0)).
4. Copie o conteúdo do arquivo do template (por exemplo, `template_db_mysql_agent.yaml`) e salve em um arquivo local.
5. No frontend do Zabbix, acesse *Coleta de dados* > *Templates* e [importe](/manual/xml_export_import/templates#importing) o arquivo local.

[comment]: # ({/1231eb3b-b2639351})
