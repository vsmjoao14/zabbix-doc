[comment]: # ({6c9a08a6-4f969495})
# 21 Extensões

[comment]: # ({/6c9a08a6-4f969495})

[comment]: # ({99ac2a08-574b73cc})
#### Visão geral

Embora o Zabbix ofereça uma grande variedade de recursos, sempre há espaço para funcionalidades adicionais.
As extensões são uma maneira conveniente de modificar e aprimorar os recursos de monitoramento do Zabbix
sem alterar seu código-fonte.

Você pode ampliar a funcionalidade do Zabbix usando as opções de extensão incorporadas
(itens trapper, parâmetros de usuário, etc.) ou usando ou criando extensões personalizadas (módulos carregáveis, plugins, etc.).

Esta seção fornece uma visão geral com referências a todas as opções de extensão do Zabbix.

[comment]: # ({/99ac2a08-574b73cc})

[comment]: # ({506e8c98-7b2875dd})
#### Coleta de dados com comandos personalizados

[comment]: # ({/506e8c98-7b2875dd})

[comment]: # ({d1691dc9-2d4c92f9})
##### Itens trapper

[Itens trapper](/manual/config/items/itemtypes/trapper) são itens que aceitam dados recebidos em vez de consultá-los.
Itens trapper são úteis para enviar dados específicos para o server ou proxy Zabbix, por exemplo, dados periódicos de disponibilidade e desempenho no caso de scripts de usuário de longa execução.
O envio de dados para o server ou proxy Zabbix é possível usando o utilitário [Zabbix sender](/manual/concepts/sender) ou o [protocolo](/manual/appendix/protocols/zabbix_sender) do Zabbix sender.
O envio de dados para o server Zabbix também é possível usando o método de API [`history.push`](/manual/api/reference/history/push).

[comment]: # ({/d1691dc9-2d4c92f9})

[comment]: # ({e7b67f3a-327d4393})
##### Verificações externas

Uma [verificação externa](/manual/config/items/itemtypes/external) é um item para execução de verificações
executando um executável, por exemplo, um [shell script](/manual/appendix/command_execution) ou um binário.

As verificações externas são executadas pelo servidor Zabbix ou pelo proxy (quando o host é monitorado pelo proxy),
e não requerem um agente em execução no host que está sendo monitorado.

[comment]: # ({/e7b67f3a-327d4393})

[comment]: # ({e86032a0-ce750625})
##### Parâmetros do usuário

Um [parâmetro de usuário](/manual/config/items/userparameters) é um comando definido pelo usuário (associado a uma chave definida pelo usuário)
que, quando executado, pode recuperar os dados necessários do host em que o Zabbix Agent está sendo executado.
Os parâmetros do usuário são úteis para configurar itens do agente ou do agente 2 que não estão predefinidos no Zabbix.

[comment]: # ({/e86032a0-ce750625})

[comment]: # ({7929dcdd-014456ed})
##### Itens do agent Zabbix `system.run[]`

O [item do agent](/manual/config/items/itemtypes/zabbix_agent#system.run) Zabbix `system.run[]`
é um item para um comando definido pelo usuário (associado a uma chave predefinida `system.run[]`,
por exemplo, `system.run[myscript.sh]`) que pode ser executado no host onde o agent Zabbix está em execução.

Nota: os itens `system.run[]` estão desabilitados por padrão e, se usados,
devem ser habilitados ([permitidos](/manual/config/items/restrict_checks)) e definidos
no arquivo de configuração do agent Zabbix ou agent 2 (parâmetro de configuração `AllowKey`).

[comment]: # ({/7929dcdd-014456ed})

[comment]: # ({2550c7b3-8ef20381})
::: notaimportante
Comandos definidos pelo usuário em itens como verificações externas, parâmetros do usuário e itens do Zabbix Agent `system.run[]`
são executados pelo usuário do sistema operacional utilizado para executar os componentes do Zabbix.
Para executar esses comandos, esse usuário deve ter as permissões necessárias.
:::

[comment]: # ({/2550c7b3-8ef20381})

[comment]: # ({f4f740a1-9530d8d5})
##### Items de agente HTTP

O item [agente HTTP](/manual/config/items/itemtypes/http) é um item para executar solicitações de dados via HTTP/HTTPS.
Os itens de agente HTTP são úteis para enviar solicitações para endpoints HTTP para recuperar dados de serviços como *Elasticsearch* e *OpenWeatherMap*, para verificar o status da API do Zabbix ou o status do servidor web Apache ou Nginx, etc.
Os itens de agente HTTP (com trapping habilitado) também podem funcionar como [itens trapper](#trapper-items).

[comment]: # ({/f4f740a1-9530d8d5})

[comment]: # ({a5135d6d-f6b462b1})
##### Itens de script

Um [item de script](/manual/config/items/itemtypes/script)
é um item para execução de código JavaScript definido pelo usuário que recupera dados por HTTP/HTTPS.
Os itens de script são úteis quando a funcionalidade fornecida pelos itens do agente HTTP não é suficiente.
Por exemplo, em cenários de coleta de dados exigentes que requerem várias etapas ou lógica complexa,
um item de script pode ser configurado para fazer uma chamada HTTP e, em seguida, processar os dados recebidos,
e, em seguida, passar o valor transformado para uma segunda chamada HTTP.

[comment]: # ({/a5135d6d-f6b462b1})

[comment]: # ({60de34fb-fc37db31})
::: dica de nota
Os itens de agente HTTP e os itens de script são suportados pelo Zabbix Server e pelo proxy,
e não requerem um agente em execução no host que está sendo monitorado.
:::

[comment]: # ({/60de34fb-fc37db31})

[comment]: # ({8a85d13d-37a255c2})
#### Extensões avançadas

[comment]: # ({/8a85d13d-37a255c2})

[comment]: # ({037daafe-45ac5b61})
##### Módulos carregáveis

[Os módulos carregáveis](/manual/extensions/loadablemodules), escritos em C, são uma opção versátil
versátil e voltada para o desempenho para estender a funcionalidade dos componentes do Zabbix (servidor, proxy, agente)
em plataformas UNIX. Um módulo carregável é basicamente uma biblioteca compartilhada usada pelo daemon do Zabbix e carregada na inicialização.
A biblioteca deve conter determinadas funções,
para que um processo do Zabbix possa detectar que o arquivo é, de fato, um módulo que pode ser carregado e com o qual pode trabalhar.

Os módulos carregáveis têm vários benefícios, inclusive a capacidade de adicionar novas métricas ou implementar qualquer outra lógica
(por exemplo, Zabbix [history data export](/manual/extensions/loadablemodules#providing-history-export-callbacks)),
ótimo desempenho e a opção de desenvolver, usar e compartilhar a funcionalidade que eles fornecem.
Isso contribui para uma manutenção sem problemas
e ajuda a fornecer novas funcionalidades de forma mais fácil e independente da base de código principal do Zabbix.

Os módulos carregáveis são especialmente úteis em uma configuração de monitoramento complexa.
Ao monitorar sistemas incorporados, ter um grande número de parâmetros monitorados
ou scripts pesados com lógica complexa ou longo tempo de inicialização,
extensões como parâmetros de usuário, itens do agente Zabbix `system.run[]` e verificações externas
terão um impacto no desempenho.
Os módulos carregáveis oferecem uma maneira de estender a funcionalidade do Zabbix sem sacrificar o desempenho.

[comment]: # ({/037daafe-45ac5b61})

[comment]: # ({b9bdffdf-c3a7defc})
##### Plugins

Plugins estendem as capacidades de monitoramento do Zabbix agent 2.
Escritos na linguagem de programação Go, eles fornecem uma alternativa aos módulos carregáveis (escritos em C).

Um plugin é um pacote Go que define a estrutura e implementa uma ou várias interfaces de plugin (*Exporter*, *Collector*, *Configurator*, *Runner*, *Watcher*).
Dois tipos de plugins do Zabbix agent 2 são suportados:

-   [Plugins embutidos](https://www.zabbix.com/documentation/guidelines/en/plugins/built_in_plugins) (suportados desde o Zabbix 4.4.0)
-   [Plugins carregáveis](https://www.zabbix.com/documentation/guidelines/en/plugins/loadable_plugins) (suportados desde o Zabbix 6.0.0)

Veja a lista de [plugins](/manual/extensions/plugins#builtin-plugins) fornecidos pelo Zabbix.

Para instruções e tutoriais sobre como criar seus próprios plugins, consulte o [Centro de desenvolvedores](/devel/plugins).

[comment]: # ({/b9bdffdf-c3a7defc})

[comment]: # ({1ab5311c-d554dcca})
#### Personalização de alertas

[comment]: # ({/1ab5311c-d554dcca})

[comment]: # ({0fa1d1af-4957b4ed})
##### Webhooks

Um [webhook](/manual/config/notifications/media/webhook)
é um [tipo de mídia](/manual/config/notifications/media) do Zabbix
que fornece uma opção para estender os recursos de alerta do Zabbix
para softwares externos, como sistemas de helpdesk, chats ou messengers.
Da mesma forma que os itens de script, os webhooks são úteis para fazer chamadas HTTP usando código JavaScript personalizado,
por exemplo, para enviar notificações para diferentes plataformas, como Microsoft Teams, Discord e Jira.
Também é possível retornar alguns dados (por exemplo, sobre tíquetes de helpdesk criados) que são exibidos no Zabbix.

Os webhooks existentes estão disponíveis
no [repositório Git] do Zabbix (https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media).
Para o desenvolvimento de webhooks personalizados,
consulte [Diretrizes de desenvolvimento de webhooks](https://www.zabbix.com/documentation/guidelines/en/webhooks).

[comment]: # ({/0fa1d1af-4957b4ed})

[comment]: # ({fde4aa0a-1ff47b17})
##### Scripts de alerta

Um [script de alerta](/manual/config/notifications/media/script)
é um [tipo de mídia](/manual/config/notifications/media) do Zabbix
que fornece uma opção para criar uma maneira alternativa (script) de lidar com os alertas do Zabbix.
Os scripts de alerta são úteis se você não estiver satisfeito com os tipos de mídia existentes para o envio de alertas no Zabbix.

[comment]: # ({/fde4aa0a-1ff47b17})

[comment]: # ({8d0a3d44-6a53c965})
#### Personalização de front-end

[comment]: # ({/8d0a3d44-6a53c965})

[comment]: # ({fd4967cb-e59962d6})
##### Temas personalizados

É possível alterar a aparência visual do frontend do Zabbix usando temas personalizados. Veja as
[instruções](/manual/web_interface/theming) para criar e aplicar seus próprios temas.

[comment]: # ({/fd4967cb-e59962d6})

[comment]: # ({850d0b20-a1752bc3})
##### Módulos de front-end

[Os módulos front-end](/manual/extensions/frontendmodules) oferecem uma opção para ampliar a funcionalidade do front-end do Zabbix
adicionando módulos de terceiros ou desenvolvendo seus próprios módulos.
Com os módulos de front-end, você pode adicionar novos itens de menu, suas respectivas visualizações, ações, etc.

[comment]: # ({/850d0b20-a1752bc3})

[comment]: # ({a2988159-485cf185})
#### Scripts globais

Um [script global](/manual/web_interface/frontend_sections/alerts/scripts)
é um conjunto de comandos definido pelo usuário que pode ser executado em um alvo de monitoramento (pelo interpretador shell (/bin/sh)),
dependendo do escopo configurado e das permissões do usuário.
Os scripts globais podem ser configurados para as seguintes ações:

-   Ação [operação](/manual/config/notifications/action/operation)
-   [Ação manual de host](/manual/web_interface/menu/host_menu#overview)
-   [Ação manual de evento](/manual/web_interface/menu/event_menu#content)

Os scripts globais são úteis em muitos casos.
Por exemplo, se configurado para operações de ação ou ações manuais do host, você pode usar scripts globais
para executar automática ou manualmente [comandos remotos] (/manual/config/notifications/action/operation/remote_command)
como reiniciar um aplicativo (servidor da Web, middleware, CRM etc.)
ou liberar espaço em disco (remover arquivos antigos, limpar `/tmp`, etc.).
Ou, outro exemplo, se configurado para ações de eventos manuais,
você pode usar scripts globais para gerenciar tíquetes de problemas em sistemas externos.

Os scripts globais podem ser executados pelo Zabbix Server, proxy ou agente.

[comment]: # ({/a2988159-485cf185})

[comment]: # ({29547248-44d06965})
::: notaimportante
Os comandos definidos pelo usuário são executados a partir do usuário do sistema operacional utilizado para executar os componentes do Zabbix.
Para executar esses comandos, esse usuário deve ter as permissões necessárias.
:::

[comment]: # ({/29547248-44d06965})

[comment]: # ({fb93634c-ee438455})
#### API do Zabbix

a [API do Zabbix](/manual/api) é uma API baseada em HTTP que faz parte do front-end do Zabbix.
Com a API do Zabbix, você pode realizar qualquer uma das seguintes operações:

-   Recuperar e modificar programaticamente a configuração do Zabbix.
-   Importar e exportar a configuração do Zabbix.
-   Acessar dados históricos e de tendências do Zabbix.
-   Configurar aplicativos para trabalhar com o Zabbix.
-   Integrar o Zabbix com software de terceiros.
-   Automatizar tarefas de rotina.

A API do Zabbix consiste em uma multiplicidade de métodos que são nominalmente agrupados em APIs separadas.
Cada método executa uma tarefa específica.
Para conhecer os métodos disponíveis, bem como uma visão geral das funções fornecidas pela API do Zabbix,
consulte API do Zabbix [Referência do método](/manual/api/reference).

[comment]: # ({/fb93634c-ee438455})
