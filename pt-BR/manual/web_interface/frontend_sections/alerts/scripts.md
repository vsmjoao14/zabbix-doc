[comment]: # ({e4e11bc3-542796d3})
# 3 Scripts

[comment]: # ({/e4e11bc3-542796d3})

[comment]: # ({d3ba9214-58923c7d})
#### Visão geral

Na seção *Alertas > Scripts*, scripts globais definidos pelo usuário podem ser configurados e mantidos.

Os scripts globais, dependendo do escopo configurado e também das permissões do usuário, estão disponíveis para execução:

-   a partir do [menu do host](/manual/web_interface/menu/host_menu) em vários locais do frontend (*Dashboard*, *Problemas*, *Últimos dados*, *Mapas*, etc.)
-   a partir do [menu de eventos](/manual/web_interface/menu/event_menu)
-   podem ser executados como uma operação de ação

Os scripts são executados no Zabbix agent, Zabbix server (proxy) ou apenas no Zabbix server.
Veja também [Execução de comandos](/manual/appendix/command_execution).

Tanto no Zabbix agent quanto no Zabbix proxy, os scripts remotos estão desabilitados por padrão.
Eles podem ser habilitados por:

-   Para comandos remotos executados no Zabbix agent:
    - adicionando um parâmetro AllowKey=system.run[<comando>,\*] para cada comando permitido na configuração do agent, \* representa o modo wait e nowait;
-   Para comandos remotos executados no Zabbix proxy:
    - **Atenção: Não é necessário habilitar comandos remotos no Zabbix proxy se os comandos remotos forem executados no Zabbix agent que é monitorado pelo Zabbix proxy.** Se, no entanto, for necessário executar comandos remotos no Zabbix proxy, defina o parâmetro *EnableRemoteCommands* como '1' na configuração do proxy.

A execução de scripts globais no Zabbix server pode ser desabilitada definindo `EnableGlobalScripts=0` na [configuração do server](/manual/appendix/config/zabbix_server).
Para novas instalações, desde o Zabbix 7.0, a execução de scripts globais no Zabbix server está desabilitada por padrão.

Uma listagem dos scripts existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/scripts.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do script. Clicar no nome do script abre o [formulário de configuração](scripts#configuring_a_global_script) do script.|
|*Escopo*|Escopo do script - operação de ação, ação manual de host ou ação manual de evento. Esta configuração determina onde o script está disponível.|
|*Usado em ações*|Todas as ações onde o script é usado são exibidas, (desde o Zabbix 7.0.4) precedidas pelo número total dessas ações.<br>Clicar no nome da ação abre o formulário de configuração da ação. Se o usuário não tiver permissões para a ação, o nome não será clicável.|
|*Tipo*|O tipo de script é exibido - comando *URL*, *Webhook*, *Script*, *SSH*, *Telnet* ou *IPMI*.|
|*Executar em*|É exibido se o script será executado no Zabbix agent, Zabbix proxy ou server, ou apenas no Zabbix server.|
|*Comandos*|Todos os comandos a serem executados dentro do script são exibidos.<br>Nada é exibido aqui para webhooks.|
|*Grupo de usuários*|O grupo de usuários para o qual o script está disponível é exibido (ou *Todos* para todos os grupos de usuários).|
|*Grupo de hosts*|O grupo de hosts para o qual o script está disponível é exibido (ou *Todos* para todos os grupos de hosts).|
|*Acesso ao host*|O nível de permissão para o grupo de hosts é exibido - *Leitura* ou *Escrita*. Apenas usuários com o nível de permissão necessário terão acesso à execução do script.|

Para configurar um novo script, clique no botão *Criar script* no canto superior direito.

[comment]: # ({/d3ba9214-58923c7d})

[comment]: # ({c3aba318-44c45ea0})
##### Opções de edição em massa

Um botão abaixo da lista oferece uma opção de edição em massa:

-   *Excluir* - exclui os scripts

Para usar esta opção, marque as caixas de seleção antes dos scripts respectivos e clique em *Excluir*.

[comment]: # ({/c3aba318-44c45ea0})

[comment]: # ({3804292d-1c5dd978})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os scripts do seu interesse.
Para melhor desempenho de pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de scripts.
Se você clicar nele, um filtro ficará disponível onde você pode filtrar scripts por nome e escopo.

![](../../../../../assets/pt/manual/web_interface/script_filter.png){width="600"}

[comment]: # ({/3804292d-1c5dd978})

[comment]: # ({aad43755-201a0633})
#### Configurando um script global

![](../../../../../assets/en/manual/web_interface/script.png){width="600"}

::: noteclassic
Recomenda-se usar [funções de macro](/manual/config/macros/macro_functions) em vez de macros simples em scripts globais para aumentar a segurança, pois as macros não são automaticamente escapadas.
:::

Atributos do script:

|Parâmetro|<|Descrição|
|-|----------|----------------------------------------|
|*Nome*|<|Nome exclusivo do script.<br>Ex.: `Limpar sistema de arquivos /tmp`|
|*Escopo*|<|Escopo do script - operação de ação, ação manual de host ou ação manual de evento. Esta configuração determina onde o script pode ser usado - em comandos remotos de operações de ação, a partir do [menu de host](/manual/web_interface/menu/host_menu) ou do [menu de evento](/manual/web_interface/menu/event_menu), respectivamente.<br>Definir o escopo como 'Operação de ação' torna o script disponível para todos os usuários com acesso a *Alertas* > *Ações*.<br>Se um script estiver realmente sendo usado em uma ação, seu escopo não pode ser alterado de 'operação de ação'.<br>**Suporte a macros**<br>O escopo afeta o alcance das macros disponíveis. Por exemplo, macros relacionadas ao usuário ({USER.\*}) são suportadas em scripts para permitir o envio de informações sobre o usuário que iniciou o script. No entanto, elas não são suportadas se o escopo do script for operação de ação, pois as operações de ação são executadas automaticamente.<br>A macro {MANUALINPUT} permite especificar uma entrada manual no momento da execução do script. Ela é suportada para scripts de ação manual de host e de ação manual de evento.<br>Para saber quais outras macros são suportadas, faça uma busca por 'Notificações e comandos baseados em trigger/Comandos baseados em trigger', 'Scripts de ação manual de host' e 'Scripts de ação manual de evento' na tabela de [macros suportadas](/manual/appendix/macros/supported_by_location). Observe que, se uma macro puder ser resolvida para um valor com espaços (por exemplo, nome do host), não se esqueça de colocar aspas conforme necessário.|
|*Caminho do menu*|<|O caminho de menu desejado para o script. Por exemplo, `Padrão` ou `Padrão/`, exibirá o script no respectivo diretório. Os menus podem ser aninhados, por exemplo, `Menu principal/Submenu1/Submenu2`. Ao acessar scripts pelo menu de host/evento nas seções de monitoramento, eles serão organizados de acordo com os diretórios fornecidos.<br>Este campo é exibido apenas se 'Ação manual de host' ou 'Ação manual de evento' for selecionado como *Escopo*.|
|*Tipo*|<|Clique no botão respectivo para selecionar o tipo de script:<br>**URL**, **Webhook**, **Script**, **SSH**, **Telnet** ou comando **[IPMI](/manual/config/notifications/action/operation/remote_command#ipmi_remote_commands)**.<br> O tipo **URL** está disponível apenas quando 'Ação manual de host' ou 'Ação manual de evento' é selecionado como *Escopo*. |
| |Tipo de script: **URL**|<|
|^|*URL*|Especifique a URL para acesso rápido a partir do [menu de host](/manual/web_interface/menu/host_menu) ou [menu de evento](/manual/web_interface/menu/event_menu).<br>[Macros](/manual/appendix/macros/supported_by_location) e [macros de usuário](/manual/config/macros/user_macros) personalizadas são suportadas. O suporte a macros depende do escopo do script (veja *Escopo* acima).<br>Use a macro {MANUALINPUT} neste campo para poder especificar uma entrada manual no momento da execução do script, por exemplo:<br>`http://{MANUALINPUT}/zabbix/zabbix.php?action=dashboard.view`<br>Os valores das macros não devem ser codificados em URL. |
|^|*Abrir em nova janela*|Determina se a URL deve ser aberta em uma nova guia do navegador ou na mesma.|
| |Tipo de script: **Webhook**|<|
|^|*Parâmetros*|Especifique as variáveis do webhook como pares atributo-valor.<br>Veja também: configuração de mídia [Webhook](/manual/config/notifications/media/webhook).<br>[Macros](/manual/appendix/macros/supported_by_location) e [macros de usuário](/manual/config/macros/user_macros) personalizadas são suportadas nos valores dos parâmetros. O suporte a macros depende do escopo do script (veja *Escopo* acima).|
|^|*Script*|Digite o código JavaScript no editor modal que é aberto ao clicar no campo de parâmetro ou no ícone de lápis ao lado dele.<br>O suporte a macros depende do escopo do script (veja *Escopo* acima).<br>Veja também: configuração de mídia [Webhook](/manual/config/notifications/media/webhook), [Objetos Javascript adicionais](/manual/config/items/preprocessing/javascript/javascript_objects).|
|^|*Timeout*|Tempo limite de execução do JavaScript (1-60s, padrão 30s).<br>Sufixos de tempo são suportados, por exemplo, 30s, 1m.|
| |Tipo de script: **Script**|<|
|^|*Executar em*|Clique no botão respectivo para executar o script shell em:<br>**Zabbix agent** - o script será executado pelo Zabbix agent (se o item system.run estiver [permitido](/manual/config/items/restrict_checks)) no host<br>**Zabbix proxy ou server** - o script será executado pelo Zabbix proxy ou server - dependendo se o host é monitorado por proxy ou server.<br>Será executado no proxy se ativado por [EnableRemoteCommands](/manual/appendix/config/zabbix_proxy#enableremotecommands).<br>Será executado no server se scripts globais estiverem ativados pelo parâmetro [EnableGlobalScripts](/manual/appendix/config/zabbix_server#enableglobalscripts) do server.<br>**Zabbix server** - o script será executado apenas pelo Zabbix server.<br>Esta opção não estará disponível se scripts globais estiverem desativados pelo parâmetro [EnableGlobalScripts](/manual/appendix/config/zabbix_server#enableglobalscripts) do server.|
|^|*Comandos*|Digite o caminho completo para os comandos a serem executados dentro do script.<br>O suporte a macros depende do escopo do script (veja *Escopo* acima). [Macros de usuário](/manual/config/macros/user_macros) personalizadas são suportadas.|
| |Tipo de script: **SSH**|<|
|^|*Método de autenticação*|Selecione o método de autenticação - senha ou chave pública.|
|^|*Nome de usuário*|Digite o nome de usuário.|
|^|*Senha*|Digite a senha.<br>Este campo está disponível se 'Senha' for selecionado como método de autenticação.|
|^|*Arquivo de chave pública*|Digite o caminho para o arquivo de chave pública.<br>Este campo está disponível se 'Chave pública' for selecionado como método de autenticação.|
|^|*Arquivo de chave privada*|Digite o caminho para o arquivo de chave privada.<br>Este campo está disponível se 'Chave pública' for selecionado como método de autenticação.|
|^|*Frase secreta*|Digite a frase secreta.<br>Este campo está disponível se 'Chave pública' for selecionado como método de autenticação.|
|^|*Porta*|Digite a porta do serviço SSH remoto no host de destino ao qual o Zabbix irá se conectar.|
|^|*Comandos*|Digite os comandos.<br>O suporte a macros depende do escopo do script (veja *Escopo* acima). [Macros de usuário](/manual/config/macros/user_macros) personalizadas são suportadas.|
| |Tipo de script: **Telnet**|<|
|^|*Nome de usuário*|Digite o nome de usuário.|
|^|*Senha*|Digite a senha.|
|^|*Porta*|Digite a porta do serviço Telnet remoto no host de destino ao qual o Zabbix irá se conectar.|
|^|*Comandos*|Digite os comandos.<br>O suporte a macros depende do escopo do script (veja *Escopo* acima). [Macros de usuário](/manual/config/macros/user_macros) personalizadas são suportadas.|
| |Tipo de script: **IPMI**|<|
|^|*Comando*|Digite o comando IPMI.<br>O suporte a macros depende do escopo do script (veja *Escopo* acima). [Macros de usuário](/manual/config/macros/user_macros) personalizadas são suportadas.|
|*Descrição*|<|Digite uma descrição para o script.|
|*Grupo de hosts*|<|Selecione o grupo de hosts para o qual o script estará disponível (ou *Todos* para todos os grupos de hosts).|
|*Grupo de usuários*|<|Selecione o grupo de usuários para o qual o script estará disponível (ou *Todos* para todos os grupos de usuários).<br>Este campo é exibido apenas se 'Ação manual de host' ou 'Ação manual de evento' for selecionado como *Escopo*.|
|*Permissões de host necessárias*|<|Selecione o nível de permissão para o grupo de hosts - *Leitura* ou *Escrita*. Apenas usuários com o nível de permissão necessário terão acesso à execução do script.<br>Este campo é exibido apenas se 'Ação manual de host' ou 'Ação manual de evento' for selecionado como *Escopo*.|
|*Configuração avançada*|<|Clique no rótulo *Configuração avançada* para exibir as opções de [configuração avançada](#advanced-configuration).<br>Este campo é exibido apenas se 'Ação manual de host' ou 'Ação manual de evento' for selecionado como *Escopo*.|

[comment]: # ({/aad43755-201a0633})

[comment]: # ({cdcf3a33-71b76cf1})
#### Configuração avançada

Opções de configuração avançada estão disponíveis em uma seção recolhível *Configuração avançada*:

![](../../../../../assets/en/manual/web_interface/script_advanced.png){width="600"}

|Parâmetro|Descrição|
|----------|----------------------------------------|
|*Habilitar entrada do usuário*|Marque a caixa de seleção para habilitar a entrada manual do usuário antes de executar o script.<br>A entrada manual do usuário substituirá o valor da macro {MANUALINPUT} no script.<br>Veja também: [Entrada manual do usuário](#manual-user-input).|
|*Mensagem de entrada*|Insira um texto personalizado solicitando a entrada personalizada do usuário. Este texto será exibido acima do campo de entrada no popup *Entrada manual*.<br>Para ver uma prévia do popup *Entrada manual*, clique em *Testar entrada do usuário*. A prévia também permite testar se a string de entrada está em conformidade com a regra de validação de entrada (veja os parâmetros abaixo).<br>O suporte a macro e macro de usuário depende do escopo do script (veja *Escopo* nos parâmetros gerais de configuração do script).|
|*Tipo de entrada*|Selecione o tipo de entrada manual:<br>**String** - string única;<br>**Dropdown** - o valor é selecionado entre várias opções do menu suspenso.|
|*Opções do menu suspenso*|Insira valores exclusivos para o menu suspenso de entrada do usuário em uma lista separada por vírgulas.<br>Para incluir uma opção vazia no menu suspenso, adicione uma vírgula extra no início, meio ou final da lista.<br>Este campo é exibido apenas se 'Dropdown' for selecionado como *Tipo de entrada*.|
|*String de entrada padrão*|Insira a string padrão para a entrada do usuário (ou nenhuma).<br>Este campo será validado em relação à expressão regular fornecida no campo *Regra de validação de entrada*.<br>O valor inserido aqui será exibido por padrão no popup *Entrada manual*.<br>Este campo é exibido apenas se 'String' for selecionado como *Tipo de entrada*.|
|*Regra de validação de entrada*|Insira uma expressão regular para validar a string de entrada do usuário.<br>Expressões regulares globais são suportadas.<br>Este campo é exibido apenas se 'String' for selecionado como *Tipo de entrada*.|
|*Habilitar confirmação*|Marque a caixa de seleção para exibir uma mensagem de confirmação antes de executar o script. Este recurso pode ser especialmente útil com operações potencialmente perigosas (como um script de reinicialização) ou aquelas que podem levar muito tempo.|
|*Texto de confirmação*|Insira um texto de confirmação personalizado para o popup de confirmação habilitado com a caixa de seleção acima (por exemplo, *O sistema remoto será reiniciado. Tem certeza?*). Para ver como o texto ficará, clique em *Testar confirmação* ao lado do campo.<br>[Macros](/manual/appendix/macros/supported_by_location) e [macros de usuário](/manual/config/macros/user_macros) personalizadas são suportadas.<br>*Nota:* as macros não serão expandidas ao testar a mensagem de confirmação.|

Se tanto a entrada manual do usuário quanto uma mensagem de confirmação forem configuradas, elas serão exibidas em janelas popup consecutivas.

[comment]: # ({/cdcf3a33-71b76cf1})

[comment]: # ({90545584-346cf40f})
#### Entrada manual do usuário

A entrada manual do usuário permite fornecer um parâmetro personalizado em cada execução do script.
Isso elimina a necessidade de criar vários scripts de usuário semelhantes com apenas uma diferença de parâmetro.

Por exemplo, você pode querer fornecer um número inteiro diferente ou um endereço de URL diferente para o script durante a execução.

Para habilitar a entrada manual do usuário:

-   use a macro {MANUALINPUT} no script (comandos, script, parâmetro do script) onde necessário; ou no campo URL de scripts de URL;
-   na [configuração avançada do script](#advanced-configuration), habilite a entrada manual do usuário e configure as opções de entrada.

Com a entrada do usuário habilitada, antes da execução do script, um popup *Entrada manual* aparecerá para o usuário solicitando o fornecimento de um valor personalizado.
O valor fornecido substituirá {MANUALINPUT} no script.

Dependendo da configuração, o usuário será solicitado a inserir um valor de string:

![](../../../../../assets/en/manual/web_interface/manual_input_field.png)

Ou selecionar o valor em uma lista suspensa de opções predefinidas:

![](../../../../../assets/en/manual/web_interface/manual_input_field2.png)

A entrada manual do usuário está disponível apenas para scripts cujo escopo seja 'Ação manual do host' ou 'Ação manual do evento'.

[comment]: # ({/90545584-346cf40f})

[comment]: # ({a5032892-ca68e16a})
#### Execução do script e resultado

Os scripts executados pelo Zabbix server são executados na ordem descrita na [página de execução de comandos](/manual/appendix/command_execution).

O resultado do script é exibido em uma janela pop-up que aparece após a execução do script.
O valor de retorno do script é uma saída padrão:

-   Se o script for finalizado com sucesso ([código de saída](/manual/appendix/command_execution#exit-code-checking) `0`), o valor de retorno é limitado a 16MB (incluindo espaços em branco à direita, que são truncados).
-   Se o script for finalizado com erro (código de saída diferente de zero), o valor de retorno é um erro padrão limitado a 2KB.

O Zabbix não armazena a saída estendida do script por padrão.
Para preservar todos os detalhes da saída, você pode implementar o registro de logs dentro do próprio script (por exemplo, redirecionando a saída para um arquivo de log local).

Observe que, para scripts executados no Zabbix server ou Zabbix proxy, os [limites do banco de dados](/manual/config/items/item#text-data-limits) também se aplicam.

Abaixo está um exemplo de script e a janela de resultado:

```bash
uname -v
/tmp/non_existing_script.sh
echo "This script was started by {USER.USERNAME}"
```

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/script_result.png)

O resultado do script não exibe o próprio script.

[comment]: # ({/a5032892-ca68e16a})

[comment]: # ({e2de8f0f-5b600786})
#### Tempo limite do script no agent Zabbix

Você pode se deparar com uma situação em que ocorre um tempo limite ao executar um script.

Veja um exemplo de script rodando no agent Zabbix e a janela de resultado abaixo:

```bash
sleep 5
df -h
```

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/script_timeout_1.png)

A mensagem de erro, neste caso, é a seguinte:

```default
Timeout while executing a shell script.
```

Para evitar tais situações, recomenda-se otimizar o próprio script (no exemplo acima, "5") ao invés de ajustar o parâmetro `Timeout` na [configuração do agent Zabbix](/manual/appendix/config/zabbix_agentd#timeout) e na [configuração do server Zabbix](/manual/appendix/config/zabbix_server#timeout).

Caso o parâmetro `Timeout` tenha sido alterado na [configuração do agent Zabbix](/manual/appendix/config/zabbix_agentd), a seguinte mensagem de erro aparecerá:

```default
Get value from agent failed: ZBX_TCP_READ() timed out.
```

Isso significa que a modificação foi feita na [configuração do agent Zabbix](/manual/appendix/config/zabbix_agentd), mas é necessário modificar o parâmetro `Timeout` também na [configuração do server Zabbix](/manual/appendix/config/zabbix_server).

[comment]: # ({/e2de8f0f-5b600786})

[comment]: # ({9970c016-f4f6f7e1})
#### Tempo limite de script em agents ativos

É possível executar [scripts](/manual/web_interface/frontend_sections/alerts/scripts) em agents operando apenas no modo ativo (desde o Zabbix 7.0).
Uma vez que a execução do script é acionada por uma [operação](/manual/config/notifications/action/operation) de ação ou execução manual de script, o comando é incluído na configuração de verificação ativa e executado assim que o agent ativo o recebe.

Scripts manuais são enviados para o agent ativo juntamente com o tempo limite do server/proxy para execução do script. Por favor, aumente o tempo limite padrão do [server](/manual/appendix/config/zabbix_server#timeout)/[proxy](/manual/appendix/config/zabbix_proxy#timeout) para execução do script.
O tempo limite deve ser maior que a frequência de atualização da verificação ativa, caso contrário, o tempo limite será excedido antes que o agent ativo receba o script e seja capaz de retornar o resultado.

[comment]: # ({/9970c016-f4f6f7e1})

[comment]: # ({b2fcdb2b-0b38e381})
#### Tempo limite do script no Zabbix server/proxy

Veja abaixo um exemplo de um script rodando no Zabbix server e a janela de resultado:

```bash
sleep 11
df -h
```

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/script_timeout_3.png)

Também é aconselhável otimizar o próprio script (em vez de ajustar o parâmetro `TrapperTimeout` para um valor correspondente (no nosso caso, > `11`) modificando a [configuração do Zabbix server](/manual/appendix/config/zabbix_server)).

[comment]: # ({/b2fcdb2b-0b38e381})
