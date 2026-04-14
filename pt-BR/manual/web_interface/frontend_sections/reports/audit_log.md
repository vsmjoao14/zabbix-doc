[comment]: # ({1849a860-66bd8c75})
# 5 Log de auditoria

[comment]: # ({/1849a860-66bd8c75})

[comment]: # ({28ebe5a6-b503e694})
#### Visão geral

Na seção *Relatórios* → *Log de auditoria*, é possível visualizar os registros de atividade do usuário e do sistema.

::: noteclassic
Para que os registros de auditoria sejam coletados e exibidos, a caixa de seleção *Habilitar registro de auditoria* deve estar marcada na seção *Administração* → [*Log de auditoria*](/manual/web_interface/frontend_sections/administration/audit_log).
Sem essa configuração habilitada, o histórico de atividades não será registrado no banco de dados e não será exibido no log de auditoria.
:::

![](../../../../../assets/en/manual/web_interface/audit_log.png){width="600"}

O log de auditoria exibe os seguintes dados:

|Coluna|Descrição|
|--|--------|
|*Hora*|Data e hora do registro de auditoria.|
|*Usuário*|Usuário que realizou a atividade.|
|*IP*|IP de onde a atividade foi iniciada.<br>Ao clicar no hiperlink, os registros do log de auditoria serão filtrados por esse IP (suportado desde o Zabbix 7.0.4).|
|*Recurso*|Tipo do recurso afetado (*Token de API*, *Ação*, *Autenticação*, *Autoregistro*, etc.).|
|*ID*|ID do recurso afetado.<br>Ao clicar no hiperlink, os registros do log de auditoria serão filtrados por esse ID de recurso.|
|*Ação*|Tipo da atividade (*Adicionar*, [*Atualização de configuração*](/manual/web_interface/frontend_sections/administration/proxies#mass-editing-options), *Excluir*, *Executar*, *Falha de login*, *Limpar histórico*, *Login*, *Logout*, [*Push*](/manual/api/reference/history/push), *Atualizar*).|
|*ID do conjunto de registros*|ID compartilhado para todos os registros do log de auditoria criados como resultado da mesma operação.<br>Por exemplo, ao vincular um template a um host, um registro de auditoria separado é criado para cada entidade herdada do template (item, trigger, etc.) - todos esses registros terão o mesmo *ID do conjunto de registros*.<br>Ao clicar no hiperlink, os registros do log de auditoria serão filtrados por esse *ID do conjunto de registros*.|
|*Detalhes*|Descrição do recurso e informações detalhadas sobre a atividade realizada.<br>Se um registro contiver mais de duas linhas, um link adicional *Detalhes* será exibido. Clique neste link para visualizar a lista completa de alterações.|

::: noteclassic
Quando um [item trapper](/manual/config/items/itemtypes/trapper) ou um [item HTTP agent](/manual/config/items/itemtypes/http) (com trapping habilitado) recebe algum dado,
uma entrada no log de auditoria será adicionada apenas se os dados forem enviados usando o método de API [`history.push`](/manual/api/reference/history/push), e não pela ferramenta [Zabbix sender](/manual/concepts/sender).
:::

[comment]: # ({/28ebe5a6-b503e694})

[comment]: # ({3f36ba26-d73129d8})
#### Usando o filtro

O filtro está localizado abaixo da barra *Log de auditoria*.
Ele pode ser aberto e recolhido clicando na guia *Filtro* no canto superior direito.

![](../../../../../assets/en/manual/web_interface/audit_log_filter.png){width="600"}

Você pode usar o filtro para restringir os registros por usuário, recurso afetado, ID do recurso, operação realizada (*ID do conjunto de registros*) e IP (desde o Zabbix 7.0.4).
Dependendo do recurso, uma ou mais ações específicas podem ser selecionadas no filtro.

Para melhor desempenho de pesquisa, todos os dados são pesquisados com macros não resolvidas.

[comment]: # ({/3f36ba26-d73129d8})

[comment]: # ({64b64e1b-23b43559})
#### Seletor de período de tempo

O [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) permite selecionar períodos frequentemente necessários com um clique do mouse.
O seletor de *Período de tempo* pode ser expandido e recolhido clicando na guia *Período de tempo* no canto superior direito.

[comment]: # ({/64b64e1b-23b43559})
