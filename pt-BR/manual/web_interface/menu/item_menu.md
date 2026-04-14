[comment]: # ({b24e4abc-5bf78e6f})
# 3 Menu de item

[comment]: # ({/b24e4abc-5bf78e6f})

[comment]: # ({0bf77b04-5b802363})
#### Visão geral

O menu de item contém atalhos para ações ou seções do frontend que são frequentemente necessárias para um item.

O menu de item pode ser aberto clicando no nome do item ou no ícone de três pontos, dependendo da seção do frontend, por exemplo:

| | |
|-|-|
|*Monitoramento* → [*Últimos dados*](/manual/web_interface/frontend_sections/monitoring/latest_data)<br><br>![](../../../../assets/en/manual/web_interface/item_context_menu_2.png)|*Coleta de dados* → *Templates* → [*Itens*](/manual/web_interface/frontend_sections/data_collection/templates/items)<br><br>![](../../../../assets/en/manual/web_interface/item_context_menu_3.png)|

[comment]: # ({/0bf77b04-5b802363})

[comment]: # ({679042de-e8f22467})
#### Conteúdo

O menu de item possui três seções: *Visualizar*, *Configuração* e *Ações*.

A seção *Visualizar* contém as seguintes opções:

-  **Últimos dados** - abre a seção [*Últimos dados*](/manual/web_interface/frontend_sections/monitoring/latest_data) filtrada pelo host e item atuais;
-  **Gráfico** - abre um [gráfico simples](/manual/config/visualization/graphs/simple) do item atual;
-  **Valores** - abre a lista de todos os [valores](/manual/config/visualization/graphs/simple#switching-to-raw-values) recebidos para o item atual nos últimos 60 minutos;
-  **500 últimos valores** - abre a lista dos [500 últimos valores](/manual/config/visualization/graphs/simple#switching-to-raw-values) para o item atual.

A seção *Configuração* (disponível apenas para usuários do tipo *Admin* e *Super admin*) contém as seguintes opções:

-  **Item** - abre o [formulário de configuração do item](/manual/config/items/item#configuration) do item atual;
-  **Template** - abre o [formulário de configuração do template](/manual/config/templates/template#creating-a-template) ao qual o item pertence (desde o Zabbix 7.0.4; disponível apenas quando o menu de item é acessado em *Coleta de dados* → *Templates* → [*Itens*](/manual/web_interface/frontend_sections/data_collection/templates/items));
-  **Host** - abre o [formulário de configuração do host](/manual/config/hosts/host#configuring-a-host) ao qual o item pertence (desde o Zabbix 7.0.4);
-  **Triggers** - ao passar o mouse, abre uma lista de triggers do item, se houver; ao clicar em um trigger, abre seu [formulário de configuração](/manual/config/triggers/trigger#configuration);
-  **Criar trigger** - abre o [formulário de configuração do trigger](/manual/config/triggers/trigger#configuration) para criar um trigger para este item;
-  **Criar item dependente** - abre o [formulário de configuração do item](/manual/config/items/item#configuration) para criar um item dependente, com o item atual como item mestre;
-  **Criar regra de descoberta dependente** - abre o [formulário de configuração da regra de descoberta](/manual/discovery/network_discovery/rule) para criar uma regra de descoberta dependente, com o item atual como item mestre.

A seção *Ações* contém a seguinte opção:

-  **Executar agora** - [executa uma checagem](/manual/config/items/check_now) para um novo valor do item imediatamente.

[comment]: # ({/679042de-e8f22467})

[comment]: # ({beb7a7ff-0cf38e17})
#### Locais suportados

O menu de item é acessível clicando no nome de um item em várias seções do frontend, por exemplo:

-  Monitoramento → [Últimos dados](/manual/web_interface/frontend_sections/monitoring/latest_data)
-  Coleta de dados → Hosts → [Itens](/manual/web_interface/frontend_sections/data_collection/hosts/items)
-  Coleta de dados → Hosts → Regras de descoberta → [Protótipos de item](/manual/web_interface/frontend_sections/data_collection/hosts/discovery/item_prototypes)

[comment]: # ({/beb7a7ff-0cf38e17})

