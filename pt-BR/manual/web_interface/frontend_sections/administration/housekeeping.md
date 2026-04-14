[comment]: # ({4a6e2f1b-c9118127})
# 3 Housekeeping

[comment]: # ({/4a6e2f1b-c9118127})

[comment]: # ({bd2512e8-b423db63})
#### Visão geral

O housekeeper é um processo periódico, executado pelo Zabbix server.
O processo remove informações desatualizadas e informações excluídas pelo usuário.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_housekeeper1.png)

Nesta seção, as tarefas de housekeeping podem ser ativadas ou desativadas individualmente para:
eventos e alertas/serviços de TI/sessões de usuário/histórico/tendências.
As configurações de housekeeping de auditoria estão disponíveis em uma [seção de menu](/manual/web_interface/frontend_sections/administration/audit_log) separada.

Se o housekeeping estiver ativado, é possível definir por quantos dias os registros de dados serão mantidos antes de serem removidos pelo housekeeper.

Excluir um item/trigger também excluirá os problemas gerados por esse item/trigger.

Além disso, um evento só será excluído pelo housekeeper se não estiver associado a um problema de nenhuma forma.
Isso significa que, se um evento for um problema ou um evento de recuperação, ele não será excluído até que o registro do problema relacionado seja removido.
O housekeeper excluirá primeiro os problemas e depois os eventos, para evitar possíveis problemas com eventos ou registros de problemas obsoletos.

Para histórico e tendências, uma opção adicional está disponível: *Substituir período de histórico do item* e *Substituir período de tendência do item*.
Esta opção permite definir globalmente por quantos dias o histórico/tendências dos itens serão armazenados (1 hora a 25 anos; ou "0"),
substituindo os valores respectivos de *Armazenar até* definidos para itens individuais no formulário de [configuração do item](/manual/config/items/item).
Observe que o período de armazenamento não será substituído para itens que tenham a opção de configuração *Não armazenar* ativada.

É possível substituir o período de armazenamento de histórico/tendência mesmo que o housekeeping interno esteja desativado.
Assim, ao usar um housekeeper externo, o período de armazenamento do histórico pode ser definido usando o campo *Período de armazenamento de dados* do histórico.

O bloco *Compressão de histórico, tendências e log de auditoria* aparece se estiver usando o [TimescaleDB](/manual/appendix/install/timescaledb).

::: noteimportant
Se estiver usando o TimescaleDB,
para aproveitar ao máximo o particionamento automático das tabelas de histórico e tendências do TimescaleDB,
as opções *Substituir período de histórico do item* e *Substituir período de tendência do item* devem ser ativadas,
bem como a opção *Ativar housekeeping interno* para histórico e tendências.
Caso contrário, os dados mantidos nessas tabelas ainda serão armazenados em partições,
no entanto, o housekeeper não irá descartar partições desatualizadas,
e avisos sobre configuração incorreta serão exibidos.
Quando a exclusão de partições desatualizadas estiver ativada,
o Zabbix server e o frontend não rastrearão mais os itens excluídos,
e o histórico dos itens excluídos será limpo quando uma partição desatualizada for excluída.
:::

[Sufixos de tempo](/manual/appendix/suffixes) são suportados nos campos de período, por exemplo, 1d (um dia), 1w (uma semana).
O mínimo é 1 dia (1 hora para histórico), o máximo - 25 anos.

O botão *Restaurar padrões* permite reverter quaisquer alterações feitas.

[comment]: # ({/bd2512e8-b423db63})
