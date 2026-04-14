[comment]: # ({6df12417-07287643})
# 13 Disponibilidade do host

[comment]: # ({/6df12417-07287643})

[comment]: # ({376b1eee-b6291bce})
#### Visão geral

No widget de disponibilidade de host, estatísticas de alto nível sobre a disponibilidade dos hosts
são exibidas em colunas/linhas coloridas, dependendo do layout escolhido.

Exibição horizontal (colunas):

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/availability_h.png)

Exibição vertical (linhas):

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/availability_v.png)

A disponibilidade do host em cada coluna/linha é contada da seguinte forma:

-   *Disponível* - hosts com todas as interfaces disponíveis
-   *Não disponível* - hosts com todas as interfaces indisponíveis
-   *Misto* - hosts com pelo menos uma interface indisponível e pelo menos uma disponível
ou desconhecida; as demais podem ter qualquer valor, inclusive "desconhecido"
-   *Desconhecido* - hosts com pelo menos uma interface desconhecida (nenhuma
    indisponível)
-   *Total* - total de todos os hosts

::: noteclassic
Para o Zabbix agent (cheques ativos), a célula *Misto* estará sempre vazia, pois esse tipo de item não pode ter múltiplas interfaces.
:::

[comment]: # ({/376b1eee-b6291bce})

[comment]: # ({be88a16e-521f8782})
#### Configuração

Para configurar, selecione *Disponibilidade do host* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_availability.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione grupos de hosts.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um grupo, será exibida uma lista suspensa com os grupos correspondentes.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tipo de interface*|Selecione para quais interfaces de host você deseja ver os dados de disponibilidade.<br>A disponibilidade de todas as interfaces é exibida por padrão se nada for selecionado.|
|*Layout*|Selecione exibição horizontal (colunas) ou exibição vertical (linhas).|
|*Incluir hosts em manutenção*|Inclua hosts que estão em manutenção nas estatísticas.<br>Este parâmetro é rotulado como *Exibir dados em manutenção* ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Exibir apenas totais*|Se marcado, o total de hosts, sem detalhamento por interfaces, é exibido. Esta opção é desabilitada se apenas uma interface for selecionada.|

[comment]: # ({/be88a16e-521f8782})
