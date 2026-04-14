[comment]: # ({c294b570-824c08d8})
# 5 Manutenção

[comment]: # ({/c294b570-824c08d8})

[comment]: # ({dc1fe08c-bae92d5d})
#### Visão geral

Na seção *Coleta de dados → Manutenção*, os usuários podem configurar e manter períodos de manutenção para hosts.

Uma listagem dos períodos de manutenção existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/maintenance_periods1.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do período de manutenção. Clicar no nome do período de manutenção abre o [formulário de configuração](/manual/maintenance#configuration) do período de manutenção.|
|*Tipo*|O tipo de manutenção é exibido: *Com coleta de dados* ou *Sem coleta de dados*|
|*Ativo desde*|A data e hora em que a execução dos períodos de manutenção se torna ativa.<br>Nota: Este horário não ativa um período de manutenção; os períodos de manutenção precisam ser definidos separadamente.|
|*Ativo até*|A data e hora em que a execução dos períodos de manutenção deixa de estar ativa.|
|*Estado*|O estado do período de manutenção:<br>**Aproximando** - ficará ativo em breve<br>**Ativo** - está ativo<br>**Expirado** - não está mais ativo|
|*Descrição*|Descrição do período de manutenção é exibida.|

Para configurar um novo período de manutenção, clique no botão *Criar período de manutenção* no canto superior direito.

[comment]: # ({/dc1fe08c-bae92d5d})

[comment]: # ({1d5bf59f-1d5bf59f})
##### Opções de edição em massa

Um botão abaixo da lista oferece uma opção de edição em massa:

-   *Excluir* - exclui os períodos de manutenção

Para usar esta opção, marque as caixas de seleção antes dos respectivos
períodos de manutenção e clique em *Excluir*.

[comment]: # ({/1d5bf59f-1d5bf59f})

[comment]: # ({5378becb-5378becb})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os períodos de manutenção que lhe interessam. Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de períodos de manutenção. Se você clicar nele, um filtro ficará disponível onde você pode filtrar os períodos de manutenção por grupo de hosts, nome e estado.

![](../../../../../assets/en/manual/web_interface/maintenance_filter1.png){width="600"}

[comment]: # ({/5378becb-5378becb})

[comment]: # ({de7d29ed-76015558})
#### Cálculo de filas durante a manutenção

::: noteimportant
O proxy Zabbix não tem conhecimento dos períodos de manutenção; consulte [Cálculo de filas durante a manutenção](/manual/maintenance#calculation-of-queues-during-maintenance) para obter detalhes.
:::

[comment]: # ({/de7d29ed-76015558})
