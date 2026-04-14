[comment]: # ({e52bee27-66bd8c75})
# 2 Log de auditoria

[comment]: # ({/e52bee27-66bd8c75})

[comment]: # ({7341498e-b503e694})
#### Visão geral

Esta seção permite configurar as configurações do log de auditoria.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/audit_log.png)

Os seguintes parâmetros estão disponíveis:

|Parâmetro|Descrição|
|--|--------|
|*Habilitar log de auditoria*|Habilita (padrão) ou desabilita o log de auditoria.|
|*Registrar ações do sistema*|Habilita (padrão) ou desabilita o log de auditoria de atividades de descoberta de baixo nível, descoberta de rede e autorregistro realizadas pelo server (usuário do sistema).|
|*Habilitar limpeza interna*|Habilita (padrão) ou desabilita a limpeza interna para registros de log de auditoria.|
|*Período de armazenamento de dados*|Quantidade de dias que os registros de log de auditoria devem ser mantidos antes de serem removidos pelo housekeeper.<br>Obrigatório se a limpeza estiver habilitada.<br>Padrão: 31 dias.|

Os parâmetros de compactação do log de auditoria estão disponíveis na seção *Administração > Limpeza*, dentro do bloco *Compactação de histórico, tendências e log de auditoria*, que se torna visível quando o [TimescaleDB](/manual/appendix/install/timescaledb) é usado.

[comment]: # ({/7341498e-b503e694})
