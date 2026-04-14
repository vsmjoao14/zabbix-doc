[comment]: # ({075e5bc4-f9e8f670})
# 3 Exemplo de configuração

[comment]: # ({/075e5bc4-f9e8f670})

[comment]: # ({d579427a-b5ff62ed})
### Visão geral

Esta seção descreve uma configuração simples para monitorar o cluster de alta disponibilidade do Zabbix como um serviço.

[comment]: # ({/d579427a-b5ff62ed})

[comment]: # ({b61625a5-f20e4c07})
### Pré-requisitos

Antes de configurar o monitoramento de serviços, você precisa ter os hosts configurados:

- *HA node 1* com pelo menos um trigger e uma tag (de preferência definida no nível do trigger) `component:ha-node-1`
- *HA node 2* com pelo menos um trigger e uma tag (de preferência definida no nível do trigger) `component:ha-node-2`

[comment]: # ({/b61625a5-f20e4c07})

[comment]: # ({83f1154e-42383a61})
### Árvore de serviços

O próximo passo é construir a árvore de serviços. Neste exemplo, a infraestrutura é muito básica e consiste em três serviços: *Zabbix cluster* (pai) e dois serviços filhos *Zabbix server node 1* e *Zabbix server node 2*.

    Zabbix cluster
    |
    |- Zabbix server node 1
    |- Zabbix server node 2

Na página Serviços, ative o modo *Editar* e pressione Criar serviço:

![](../../../assets/en/manual/config/service_mode.png){class="nozoom"}

Na janela de configuração do serviço, insira o nome *Zabbix cluster* e clique no rótulo *Configuração avançada* para exibir as opções de configuração avançada.

![](../../../assets/en/manual/config/service_cluster.png){width=600}

Configure a regra adicional:

![](../../../assets/en/manual/config/service_add_rule.png){width=600}

O Zabbix cluster terá dois serviços filhos - um para cada nó HA. Se ambos os nós HA tiverem problemas de pelo menos status *Aviso*, o status do serviço pai deve ser definido como *Desastre*. Para isso, a regra adicional deve ser configurada como:

- Definir status como: Desastre
- Condição: Se pelo menos `N` serviços filhos tiverem status `Status` ou superior
- N: 2
- Status: Aviso

Altere para a guia *Tags* e adicione a tag `application:zabbix-server`. Esta tag será usada posteriormente para ações de serviço e relatórios de SLA.

![](../../../assets/en/manual/config/service_cluster1.png)

Salve o novo serviço.

[comment]: # ({/83f1154e-42383a61})

[comment]: # ({2fa682fe-f84e7def})
Para adicionar um serviço filho, pressione o ícone de mais ao lado do serviço do cluster Zabbix (o ícone é visível apenas no modo *Editar*).

![](../../../assets/en/manual/config/service_cluster2.png){width=600}

Na janela de configuração do serviço, insira o nome *Zabbix server node 1*. Observe que o parâmetro Serviços pai já está preenchido com *Zabbix cluster*.

A disponibilidade deste serviço é afetada por problemas no host *HA node 1*, marcados com a tag de problema `component:ha-node-1`. No parâmetro Tags de problema, insira:

- Nome: component
- Operação: Igual
- Valor: ha-node-1

![](../../../assets/en/manual/config/service_cluster3.png){width=600}

Altere para a guia *Tags* e adicione uma tag de serviço: `zabbix-server:node-1`. Esta tag será usada posteriormente para ações de serviço e relatórios de SLA.

![](../../../assets/en/manual/config/service_cluster4.png)

Salve o novo serviço.

[comment]: # ({/2fa682fe-f84e7def})

[comment]: # ({3029dcd0-01208bc4})
Crie outro serviço filho do cluster Zabbix com o nome "Zabbix server node 2".

Defina as tags de problema como:

- Nome: component
- Operação: Igual
- Valor: ha-node-2

Altere para a guia *Tags* e adicione uma tag de serviço: `zabbix-server:node-2`.

Salve o novo serviço.

[comment]: # ({/3029dcd0-01208bc4})

[comment]: # ({0b0abde9-ad48636f})
### SLA

Neste exemplo, o desempenho esperado do cluster Zabbix é de 100%, excluindo o período de manutenção semestral de uma hora.

Primeiro, você precisa adicionar um novo acordo de nível de serviço (SLA).

Vá para a seção de menu *Serviços->SLA* e pressione Criar SLA. Digite o nome *Desempenho do cluster Zabbix* e defina o SLO para 100%.

O serviço Zabbix cluster possui uma tag de serviço `application:zabbix-server`. Para usar este SLA para medir o desempenho do cluster Zabbix, no parâmetro *Tags de serviço*, especifique:

- Nome: application
- Operação: Igual
- Valor: zabbix-server

![](../../../assets/en/manual/config/service_sla.png){width=600}

Em um ambiente real, você também pode atualizar o período de relatório desejado, o fuso horário e a data de início ou alterar a programação de 24/7 para personalizada. Para este exemplo, as configurações padrão são suficientes.

Altere para a guia *Períodos de inatividade excluídos* e adicione períodos de inatividade para períodos de manutenção agendada para excluir esses períodos do cálculo do SLA. Na seção Períodos de inatividade excluídos, pressione o link Adicionar, insira o nome do período de inatividade, o horário de início planejado e a duração.

![](../../../assets/en/manual/config/service_sla1.png){width=600}

Pressione Adicionar para salvar o novo SLA.

Altere para a seção de relatórios de SLA para visualizar o relatório de SLA para o cluster Zabbix.

![](../../../assets/en/manual/config/service_sla2.png){width=600}

As informações do SLA também podem ser verificadas na seção *Serviços*.

![](../../../assets/en/manual/config/service_sla3.png){width=600}

[comment]: # ({/0b0abde9-ad48636f})
