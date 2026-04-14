[comment]: # aside: 2

[comment]: # ({b902a9ce-1878ebdb})
# Configuração do nó

[comment]: # ({/b902a9ce-1878ebdb})

[comment]: # ({daa9ea47-9c880c53})
## Visão geral

Um **nó de nuvem** é o equivalente a uma instância do Zabbix, baseada na nuvem. Ele inclui o Zabbix server, o banco de dados e o web frontend. Um nó de nuvem tem recursos de computação dedicados (CPU, memória) e armazenamento em disco.

Os usuários podem criar um ou mais nós de nuvem. Os nós de nuvem podem ser agrupados em **organizações** (estruturais, regionais etc.), criando uma configuração de monitoramento distribuído.

Os nós de nuvem e as organizações são criados usando a interface do usuário do [Zabbix Cloud](https://cloud.zabbix.com). Para acessar a página de configuração do nó, clique no nó em *Todas as organizações*, no seu [menu da organização](/cloud/quickstart) ou usando o link *Página de configuração do nó* exibido após um nó ser [iniciado](/cloud/quickstart#creating-a-node).

Na visualização de configuração do nó, cada aba permite gerenciar um aspecto específico do seu nó:

-   [Visão geral](#overview-tab) - visualizar detalhes do nó, abrir seu frontend e gerenciar usuários do nó.
-   [Filtros de acesso](#access-filters-tab) - controlar o acesso por endereço IP ou sub-rede.
-   [Criptografia](#encryption-tab) - configurar TLS enviando certificados, chaves e CRLs opcionais.
-   [Backups](#backups-tab) - criar, restaurar e excluir snapshots do nó; visualizar o próximo backup agendado.
-   [Histórico](#history-tab) - definir períodos de retenção para logs de auditoria, histórico e tendências, com unidades predefinidas e um limite de atualização de 3x por dia.
-   [Manutenção](#maintenance-tab) - definir janelas de manutenção semanais por fuso horário, dia e hora.
-   [Upgrade](#upgrade-tab) - dimensionar recursos de computação/armazenamento ou gerenciar o status da sua avaliação/pagamento.

![](../../assets/en/cloud/quickstart/node_configuration.png){width="600"}

:::noteclassic
Algumas abas podem não estar disponíveis dependendo do [tipo de usuário](/cloud/adding_users#adding-users-to-organizations) que visualiza a página e do status do nó (avaliação/não avaliação).
:::

[comment]: # ({/daa9ea47-9c880c53})

[comment]: # ({9b1f3339-e3504c09})
## Aba Visão Geral

A aba *Visão Geral* fornece informações detalhadas sobre o nó.

![](../../assets/en/cloud/quickstart/overview_tab.png){width="600"}

Dividido em três seções:

*Informações de conexão*:

- URL clicável do frontend com opção de copiar para a área de transferência
- Configurações de senha
- Método de criptografia atual

*Configuração e uso*:

- Camada de computação, armazenamento máximo, região
- Versão dos componentes do Zabbix
- Utilização do disco

*Informações do nó*/*Informações de pagamento*:

- Data de expiração (para nós de teste e pré-pagos)
- Um botão específico de contexto é exibido dependendo do tipo de nó após a conclusão da inicialização:
- *Atualizar para pago* - disponível para nós em teste gratuito
- *Cancelar assinatura* - disponível para nós pagos com uma assinatura ativa
- *Renovar assinatura paga* - exibido se uma assinatura foi cancelada
- Nenhum botão de ação é exibido para nós pré-pagos, que têm validade longa e não podem ser cancelados

[comment]: # ({/9b1f3339-e3504c09})

[comment]: # ({a5f066b7-e85f7347})
## Aba Filtros de acesso

A aba *Filtros de acesso* permite restringir o acesso ao seu nó Zabbix por endereço IP ou sub-rede.

![](../../assets/en/cloud/quickstart/access_filters_tab.png){width="600"}

Para configurar um filtro de acesso, preencha os seguintes campos:

- *Tipo* - use o menu suspenso para escolher qual componente Zabbix limitar: somente frontend/API, somente servidor ou ambos.
- *Endereço IP ou CIDR* - insira o endereço IP ou CIDR manualmente ou preencha o campo automaticamente selecionando a opção relevante.
- *Endereço IP ou descrição do CIDR opcional* - adicione uma descrição opcional para cada IP ou sub-rede.

Após preencher os campos, clique em *Adicionar filtro*.
Os filtros adicionados aparecem na tabela abaixo, mostrando status, tipo, endereço IP ou sub-rede e descrição.

::: notewarning
Durante a inicialização do nó, um filtro de acesso é criado automaticamente para o endereço IP que você utilizou.
Se você se conectar posteriormente de um IP ou rede diferente, deverá adicionar esse endereço aqui ou será bloqueado.
:::

Você pode:

- ![](../../assets/en/cloud/quickstart/edit_button.png){width="30"} - editar um filtro.
- ![](../../assets/en/cloud/quickstart/delete_button.png){width="30"} - excluir um ou mais filtros usando as caixas de seleção.

[comment]: # ({/a5f066b7-e85f7347})

[comment]: # ({66b8bbbc-eae3ae93})
## Aba Criptografia

A aba *Criptografia* permite configurar a criptografia TLS [/manual/encryption] entre os componentes do Zabbix, enviando os arquivos de certificado necessários.

Para habilitar a comunicação segura usando certificados, selecione *CERTIFICADO* e envie os seguintes arquivos do seu computador:

- *Certificados da CA raiz* - usados para verificar a autenticidade dos certificados pares.
Clique em *Escolher arquivo* e selecione o arquivo que contém os certificados da CA raiz confiáveis (normalmente um arquivo `.crt` ou `.pem`, codificado em PEM).
- *Cadeia de certificados* - representa a cadeia de confiança do seu próprio certificado.
Clique em *Escolher arquivo* e selecione o arquivo codificado em PEM (por exemplo, `.crt` ou `.pem`) que inclui seu certificado e quaisquer certificados de CA intermediários.
- *Chave privada* - a chave privada correspondente ao seu certificado.
Clique em *Escolher arquivo* e selecione o arquivo `.key` codificado em PEM.
- *Certificados revogados* (opcional) - se você mantém uma Lista de Revogação de Certificados (CRL), clique em *Escolher arquivo* e selecione o arquivo CRL para especificar os certificados que não são mais confiáveis.

Após selecionar os arquivos, clique em *Salvar*. Os arquivos serão carregados, validados e aplicados para configurar a criptografia TLS entre os componentes do Zabbix.

![](../../assets/en/cloud/quickstart/encryption_tab.png){width="600"}

[comment]: # ({/66b8bbbc-eae3ae93})

[comment]: # ({a7781351-4f6d9ece})
## Aba Backups

A aba *Backups* permite visualizar, criar, restaurar e excluir backups do seu nó Zabbix.

Você pode restaurar sua instância a partir de qualquer backup salvo ou criar um novo backup manual a qualquer momento.
A aba também mostra a data do próximo backup agendado.

![](../../assets/en/cloud/quickstart/backup_tab.png){width="600"}

Para criar um backup:

1. Clique no botão *Criar backup*.
2. Insira uma descrição opcional na janela pop-up.
3. Clique em *Criar* para confirmar.

::: notewarning
Backups adicionais são cobrados mensalmente com base no uso do armazenamento.
:::

[comment]: # ({/a7781351-4f6d9ece})

[comment]: # ({0d51cace-d9b4da6b})
## Aba Histórico

A aba *Histórico* permite configurar por quanto tempo diferentes tipos de dados históricos são armazenados.

![](../../assets/en/cloud/quickstart/history_tab.png){width="600"}

Você pode definir o período de armazenamento para cada tipo de dado (por exemplo, numérico, texto, logs) e escolher a unidade (dias, meses, anos).
As alterações podem ser feitas até três vezes a cada 24 horas.

Após atualizar os valores, clique em *Salvar* para aplicar as alterações.

::: notewarning
Períodos de retenção mais longos podem aumentar o uso do disco e afetar o desempenho.
Recomenda-se configurar os períodos de retenção com base nas suas necessidades reais de dados e análise.<br>
O Zabbix Cloud usa particionamento de banco de dados para gerenciar o armazenamento de dados em vez da manutenção tradicional do Zabbix. Isso permite um desempenho mais rápido e um tratamento de retenção mais previsível.
:::

[comment]: # ({/0d51cace-d9b4da6b})

[comment]: # ({eb1e8fe5-2f348fea})
## Aba Manutenção

A aba *Manutenção* permite definir janelas de manutenção aceitáveis quando atualizações ou ajustes podem ser realizados no seu nó.

![](../../assets/en/cloud/quickstart/maintenance_tab.png){width="600"}

Você deve:

- Selecionar seu fuso horário no menu suspenso.
- Escolher pelo menos uma janela de dia e uma de hora para manutenção.

Clique em *Salvar* para aplicar as alterações.

Se nenhuma janela de dia ou hora for selecionada, um erro será exibido.

![](../../assets/en/cloud/quickstart/maintenance_error.png){width="600"}

[comment]: # ({/eb1e8fe5-2f348fea})

[comment]: # ({3db5c243-dfa6cd89})
## Aba de Atualização

A aba *Atualização* permite dimensionar os recursos do seu nó ou gerenciar sua assinatura.

![](../../assets/en/cloud/quickstart/upgrade_tab.png){width="600"}

Você pode aumentar a camada de computação ou o tamanho do disco — observe que o tamanho do disco só pode ser aumentado uma vez a cada 24 horas e não pode ser reduzido pela interface (entre em contato com o suporte do Zabbix para solicitações de redução).
Nós de teste gratuito podem ser convertidos em assinaturas pagas.

Para aumentar o tamanho do disco computacional:

1. Clique no menu suspenso *Calculação*.

![](../../assets/en/cloud/quickstart/upgrade_compute.png){width="600"}

2. Selecione o tamanho do disco de configuração desejado.

3. Clique no botão *Atualização*.

Para aumentar o tamanho do disco:

1. Clique no botão de opção *Aumentar tamanho do armazenamento*.

2. Ajuste o controle deslizante *Tamanho do disco* para o valor desejado.

![](../../assets/en/cloud/quickstart/increase_storage.png){width="600"}

3. Clique no botão *Atualizar*.

:::noteclassic
O preço mensal total atualizado é exibido na tabela *Preços* antes da confirmação das alterações.
:::

[comment]: # ({/3db5c243-dfa6cd89})
