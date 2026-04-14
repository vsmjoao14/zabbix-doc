[comment]: # ({f8ede08b-2c958cc2})
# 2 Tipos de mídia

[comment]: # ({/f8ede08b-2c958cc2})

[comment]: # ({1552af6c-80d5564e})
#### Visão geral

Na seção *Alertas → Tipos de mídia*, os usuários podem configurar e
manter informações sobre tipos de mídia.

As informações do tipo de mídia contêm instruções gerais para usar um meio
como canal de entrega para notificações. Detalhes específicos, como os
endereços de e-mail individuais para os quais enviar uma notificação, são mantidos com
usuários individuais.

Uma lista dos tipos de mídia existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/media_types.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do tipo de mídia. Clicar no nome abre o [formulário de configuração](/manual/config/notifications/media/email#configuration) do tipo de mídia.|
|*Tipo*|O tipo de mídia (e-mail, SMS, etc) é exibido.|
|*Status*|O status do tipo de mídia é exibido - *Habilitado* ou *Desabilitado*.<br>Clicando no status você pode alterá-lo.|
|*Usado em ações*|As ações onde o tipo de mídia é usado são exibidas, (desde o Zabbix 7.0.4) precedidas pelo número total dessas ações.<br>Clicar no nome da ação abre o formulário de configuração da ação. Se o usuário não tiver permissões para a ação, o nome não será clicável.|
|*Detalhes*|Informações detalhadas do tipo de mídia são exibidas.|
|*Ações*|A seguinte ação está disponível:<br>**Testar** - clique para abrir um formulário de teste onde você pode inserir parâmetros do tipo de mídia (por exemplo, um endereço de destinatário com assunto e corpo de teste) e enviar uma mensagem de teste para verificar se o tipo de mídia configurado funciona. Veja também: Teste de tipo de mídia para [E-mail](/manual/config/notifications/media/email#media_type_testing), [Webhook](/manual/config/notifications/media/webhook#media_type_testing) ou [Script](/manual/config/notifications/media/script#media_type_testing).|

Para configurar um novo tipo de mídia, clique no botão *Criar tipo de mídia*
no canto superior direito.

Para importar um tipo de mídia, clique no botão *Importar* no canto
superior direito.

[comment]: # ({/1552af6c-80d5564e})

[comment]: # ({638713d5-638713d5})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Ativar* - altere o status do tipo de mídia para *Ativado*
- *Desativar* - altere o status do tipo de mídia para *Desativado*
- *Exportar* - exporta os tipos de mídia para um arquivo YAML, XML ou JSON
- *Excluir* - exclua os tipos de mídia

Para usar essas opções, marque as caixas de seleção antes da respectiva mídia
tipos e, em seguida, clique no botão necessário.

[comment]: # ({/638713d5-638713d5})

[comment]: # ({42b20e0e-d07f9485})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os tipos de mídia de seu interesse.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de tipos de mídia.
Se você clicar nele, um filtro ficará disponível onde você pode filtrar os tipos de mídia por nome e status.
Além disso, desde o Zabbix 7.0.7, você pode usar o filtro para exibir ações na coluna *Usado em ações* com base no escopo de uso do tipo de mídia (definido pelo parâmetro *Enviar para tipo de mídia* nos [detalhes da operação](/manual/config/notifications/action/operation#operation-details) da ação).

![](../../../../../assets/en/manual/web_interface/media_types_filter1.png){width="600"}

[comment]: # ({/42b20e0e-d07f9485})
