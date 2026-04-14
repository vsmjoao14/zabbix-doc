[comment]: # ({94201481-1b8c35fe})
# 1 Ações

[comment]: # ({/94201481-1b8c35fe})

[comment]: # ({ee71e33f-a3e9781e})
#### Visão geral

Na seção *Alertas → Ações*, os usuários podem configurar e
manter ações.

As ações exibidas são ações atribuídas à fonte de evento selecionada
(trigger, serviços, descoberta, autoregistro, ações internas).

Para alternar para uma fonte de evento diferente, clique em *Ações* na seção de menu *Alertas*.
Também é possível alternar entre as fontes usando o menu suspenso do título no canto superior esquerdo.

![](../../../../../assets/en/manual/web_interface/actions.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome da ação. Clicar no nome da ação abre o [formulário de configuração](/manual/config/notifications/action#configuring_an_action) da ação.|
|*Condições*|As condições da ação são exibidas.|
|*[Operações](/manual/config/notifications/action/operation#configuring_an_operation)*|As operações da ação são exibidas.<br>A lista de operações também exibe o tipo de mídia (e-mail, SMS ou script) usado para notificação, bem como o nome e sobrenome (entre parênteses após o nome de usuário) de um destinatário da notificação.<br>A operação da ação pode ser tanto uma [notificação](/manual/config/notifications/action/operation/message) quanto um [comando remoto](/manual/config/notifications/action/operation/remote_command), dependendo do tipo de operação selecionado.|
|*Status*|O status da ação é exibido - *Habilitado* ou *Desabilitado*.<br>Clicando no status você pode alterá-lo.<br>Veja a seção [Escalonamentos](/manual/config/notifications/action/escalations) para mais detalhes sobre o que acontece se uma ação for desabilitada durante um escalonamento em andamento.|
|*Info*|Se tudo estiver funcionando corretamente, nenhum ícone é exibido nesta coluna. Em caso de erros, como operações ou condições de ação ausentes após upgrade/descoberta de baixo nível, um ícone de aviso é exibido. Passe o mouse sobre o ícone para ver uma dica de ferramenta com a descrição do erro.<br>Esta coluna é exibida desde o Zabbix 7.0.10.|

Para configurar uma nova ação, clique no botão *Criar ação* no
canto superior direito.

Para usuários sem direitos de Super admin, as ações são exibidas de acordo com
as configurações de permissão. Isso significa que, em alguns casos, um usuário sem direitos de Super admin
não consegue visualizar a lista completa de ações devido a certas
restrições de permissão. Uma ação é exibida para o usuário sem
direitos de Super admin se as seguintes condições forem atendidas:

-   O usuário tem acesso de leitura e gravação a grupos de hosts, hosts, templates e
    triggers nas condições da ação
-   O usuário tem acesso de leitura e gravação a grupos de hosts, hosts e templates
    nas operações da ação, operações de recuperação e operações de atualização
-   O usuário tem acesso de leitura a grupos de usuários e usuários nas operações da ação,
    operações de recuperação e operações de atualização

[comment]: # ({/ee71e33f-a3e9781e})

[comment]: # ({c252a236-c252a236})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Ativar* - altere o status da ação para *Ativado*
- *Desativar* - altere o status da ação para *Desativado*
- *Excluir* - exclui as ações

Para usar essas opções, marque as caixas de seleção antes das respectivas ações,
em seguida, clique no botão desejado.

[comment]: # ({/c252a236-c252a236})

[comment]: # ({1e414677-1e414677})
##### Usando filtro

Você pode usar o filtro para exibir apenas as ações de seu interesse
para um melhor desempenho de pesquisa, os dados são pesquisados com macros
não resolvido.

O link *Filtro* está disponível acima da lista de ações. Se você clicar
nele, fica disponível um filtro onde você pode filtrar as ações por nome
e status.

![](../../../../../assets/en/manual/web_interface/action_filter.png){width="600"}

[comment]: # ({/1e414677-1e414677})
