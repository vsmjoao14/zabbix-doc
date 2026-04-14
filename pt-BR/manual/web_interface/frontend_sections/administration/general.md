[comment]: # ({fa0262ff-fa0262ff})
# 1 Geral

[comment]: # ({/fa0262ff-fa0262ff})

[comment]: # ({f36c2788-f36c2788})
#### Visão geral

A seção *Administração → Geral* contém várias subseções para definir padrões relacionados ao frontend e personalizar o Zabbix.

A lista de subseções disponíveis aparece ao pressionar *Geral* na seção de menu *Administração*. Também é possível alternar entre as subseções usando o menu suspenso de título no canto superior esquerdo.

[comment]: # ({/f36c2788-f36c2788})

[comment]: # ({f2b61e57-4513c0d7})
#### GUI

Esta seção fornece a personalização de vários padrões relacionados ao frontend.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_gui.png)

Parâmetros de configuração:

|Parâmetro|Descrição|
|--|--------|
|*Idioma padrão*|Idioma padrão para usuários que não especificaram um idioma em seus perfis e usuários convidados.<br>Para mais informações, consulte [Instalação de idiomas adicionais do frontend](/manual/appendix/install/locales).|
|*Fuso horário padrão*|[Fuso horário](/manual/web_interface/time_zone#overview) padrão para usuários que não especificaram um fuso horário em seus perfis e usuários convidados.|
|*Tema padrão*|Tema padrão para usuários que não especificaram um tema em seus perfis e usuários convidados.|
|*Limite para resultados de pesquisa e filtro*|Quantidade máxima de elementos (linhas) que serão exibidos em uma lista da interface web, por exemplo, em *Coleta de dados > Hosts*.<br>*Nota*: Se definido, por exemplo, como '50', apenas os primeiros 50 elementos serão exibidos em todas as listas afetadas do frontend. Se alguma lista contiver mais de cinquenta elementos, a indicação disso será o sinal '+' em *"Exibindo de 1 a 50 de **50+** encontrados"*. Além disso, se o filtro for usado e ainda houver mais de 50 correspondências, apenas as primeiras 50 serão exibidas.<br>Observe que aumentar o valor deste parâmetro pode levar à diminuição do desempenho e ao aumento do consumo de memória no lado do servidor web.|
|*Número máximo de colunas<br>e linhas nas tabelas de visão geral*|Número máximo de colunas e linhas a serem exibidas nos widgets de painel Visão geral de dados e Visão geral de triggers. O mesmo limite se aplica tanto às colunas quanto às linhas. Se existirem mais linhas e/ou colunas do que as exibidas, o sistema exibirá um aviso na parte inferior da tabela: "Nem todos os resultados são exibidos. Por favor, forneça critérios de pesquisa mais específicos."|
|*Quantidade máxima de elementos<br>para mostrar dentro da célula da tabela*|Para entradas que são exibidas em uma única célula da tabela, não serão mostradas mais do que o configurado aqui.|
|*Exibir aviso se o Zabbix server estiver inativo*|Este parâmetro permite que uma mensagem de aviso seja exibida em uma janela do navegador se o Zabbix server não puder ser alcançado (possivelmente inativo). A mensagem permanece visível mesmo se o usuário rolar a página para baixo. Ao passar o mouse sobre ela, a mensagem é temporariamente ocultada para revelar o conteúdo abaixo dela.|
|*Horário de trabalho*|Este parâmetro do sistema define o horário de trabalho. Nos gráficos, o horário de trabalho é exibido como fundo branco e o horário fora do expediente é exibido como cinza.<br>Consulte a página [Especificação do período de tempo](/manual/appendix/time_period) para descrição do formato de tempo.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*Exibir erros técnicos*|Se marcado, todos os usuários registrados poderão ver erros técnicos (PHP/SQL). Se desmarcado, as informações estarão disponíveis apenas para [Zabbix Super Admins](/manual/web_interface/frontend_sections/users/user_list#users-1) e usuários pertencentes a grupos de usuários com [modo de depuração](/manual/web_interface/debug_mode) ativado.|
|*Período máximo de exibição do histórico*|Período máximo de tempo para exibir dados históricos em *Monitoramento > Últimos dados*, informações do [cenário web](/manual/web_interface/frontend_sections/monitoring/hosts/web) do host em *Monitoramento > Hosts* e no widget de painel *Visão geral de dados*.<br>Intervalo permitido: 24 horas (padrão) - 1 semana. [Sufixos de tempo](/manual/appendix/suffixes), por exemplo, 1w (uma semana), 36h (36 horas), são suportados.|
|*Período padrão do filtro de tempo*|Período de tempo a ser usado em gráficos e painéis por padrão. Intervalo permitido: 1 minuto - 10 anos (padrão: 1 hora).<br>[Sufixos de tempo](/manual/appendix/suffixes), por exemplo, 10m (dez minutos), 5w (cinco semanas), são suportados.<br>Nota: quando um usuário altera o período de tempo ao visualizar um gráfico, esse período de tempo é armazenado como preferência do usuário, substituindo o padrão global ou uma seleção anterior do usuário.|
|*Período máximo para o seletor de tempo*|Período máximo disponível para gráficos e painéis. Os usuários não poderão visualizar dados mais antigos. Intervalo permitido: 1 ano - 10 anos (padrão: 2 anos).<br>[Sufixos de tempo](/manual/appendix/suffixes), por exemplo, 1y (um ano), 365w (365 semanas), são suportados.|

[comment]: # ({/f2b61e57-4513c0d7})

[comment]: # ({2e989d1e-2cf4d492})
#### Autoregistro

Nesta seção, você pode configurar o nível de criptografia para o autoregistro de agent ativo.

![adm\_autoreg2.png](../../../../../assets/en/manual/web_interface/frontend_sections/administration/adm_autoreg2.png)

Os parâmetros marcados com um asterisco são obrigatórios.

Parâmetros de configuração:

|Parâmetro|Descrição|
|--|--------|
|*Nível de criptografia*|Selecione uma ou ambas as opções para o nível de criptografia:<br>**Sem criptografia** - conexões não criptografadas são permitidas<br>**PSK** - conexões criptografadas TLS com uma chave pré-compartilhada são permitidas|
|*Identidade PSK*|Insira a string de identidade da chave pré-compartilhada.<br>Este campo só está disponível se 'PSK' for selecionado como *Nível de criptografia*.<br>Não coloque informações confidenciais na identidade PSK, pois ela é transmitida sem criptografia pela rede para informar ao receptor qual PSK usar.|
|*PSK*|Insira a chave pré-compartilhada (um número par de caracteres hexadecimais).<br>Comprimento máximo: 512 dígitos hexadecimais (PSK de 256 bytes) se o Zabbix usar a biblioteca GnuTLS ou OpenSSL, 64 dígitos hexadecimais (PSK de 32 bytes) se o Zabbix usar a biblioteca mbed TLS (PolarSSL).<br>Exemplo: 1f87b595725ac58dd977beef14b97461a7c1045b9a1c963065002c5473194952<br>Este campo só está disponível se 'PSK' for selecionado como *Nível de criptografia*.|

Veja também: [Autoregistro seguro](/manual/discovery/auto_registration#secure_autoregistration)

[comment]: # ({/2e989d1e-2cf4d492})

[comment]: # ({5a2ce09b-5efe6051})
#### Timeouts

Nesta seção, é possível definir timeouts globais por tipo de item e timeouts de rede.
Todos os campos deste formulário são obrigatórios.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/global_timeout.png)

|Parâmetro|<|Descrição|
|-|-|--------|
|*Timeouts para tipos de item*|<|Quantos segundos esperar por uma resposta de um item monitorado (com base em seu tipo).<br>Intervalo permitido: 1 - 600s (padrão: 3s; padrão para o tipo de item [Browser](/manual/config/items/itemtypes/browser): 60s).<br>[Sufixos de tempo](/manual/appendix/suffixes#time-suffixes), por exemplo, 30s, 1m, e [macros de usuário](/manual/config/macros/user_macros) são suportados.<br><br>Tipos de item suportados:<br>- [Zabbix agent](/manual/config/items/itemtypes/zabbix_agent) (checagens passivas e ativas)<br>- [Simple check](/manual/config/items/itemtypes/simple_checks) (exceto itens `icmpping*`, `vmware.*`)<br>- [SNMP agent](/manual/config/items/itemtypes/snmp) (apenas para itens SNMP `walk[OID]` e `get[OID]`)<br>- [External check](/manual/config/items/itemtypes/external)<br>- [Database monitor](/manual/config/items/itemtypes/odbc_checks)<br>- [HTTP agent](/manual/config/items/itemtypes/http)<br>- [SSH agent](/manual/config/items/itemtypes/ssh_checks)<br>- [TELNET agent](/manual/config/items/itemtypes/telnet_checks)<br>- [Script](/manual/config/items/itemtypes/script)<br>- [Browser](/manual/config/items/itemtypes/browser)<br><br>Observe que, se um proxy for usado e tiver timeouts [configurados](/manual/distributed_monitoring/proxies#adding-proxies), as configurações de timeout do proxy substituirão as globais. Se houver timeouts definidos para [itens](/manual/config/items/item#configuration) específicos, eles substituirão as configurações do proxy e globais.|
|*Timeouts de rede para a UI*|<|<|
| |*Comunicação*|Quantos segundos esperar antes de fechar um socket ocioso (se uma conexão com o Zabbix server foi estabelecida anteriormente, mas o frontend não consegue concluir a operação de leitura/envio de dados durante esse tempo, a conexão será encerrada). Intervalo permitido: 1 - 300s (padrão: 3s).|
|^|*Conexão*|Quantos segundos esperar antes de interromper uma tentativa de conexão com o Zabbix server. Intervalo permitido: 1 - 30s (padrão: 3s).|
|^|*Teste de tipo de mídia*|Quantos segundos esperar por uma resposta ao testar um tipo de mídia. Intervalo permitido: 1 - 300s (padrão: 65s).|
|^|*Execução de script*|Quantos segundos esperar por uma resposta ao executar um script. Intervalo permitido: 1 - 300s (padrão: 60s).<br>Esse timeout é para toda a cadeia de execução do script, que pode ter vários comprimentos. Por exemplo, se o script for executado no agent, é uma viagem de ida e volta pelo server (possivelmente também proxy) até o agent e de volta.<br>Para scripts executados no agent, o timeout do [server](/manual/appendix/config/zabbix_server#timeout) ou do [proxy]((/manual/appendix/config/zabbix_proxy#timeout)) se aplica.<br>Para scripts executados apenas em agent ativo, é provável que o timeout padrão do server/proxy precise ser aumentado. O timeout do server/proxy deve ser maior que a frequência de atualização da checagem ativa, caso contrário, o timeout do server/proxy pode ser excedido antes mesmo que o agent ativo receba o script.<br>Veja também: [Timeout de script](/manual/web_interface/frontend_sections/alerts/scripts#script-timeout)|
|^|*Teste de item*|Quantos segundos esperar pelos dados retornados ao testar um item. Intervalo permitido: 1 - 600s (padrão: 60s).|
|^|*Teste de relatório agendado*|Quantos segundos esperar pelos dados retornados ao testar um relatório agendado. Intervalo permitido: 1 - 300s (padrão: 60s).|

[comment]: # ({/5a2ce09b-5efe6051})

[comment]: # ({5d9d0397-6905e224})
#### Imagens

A seção Imagens exibe todas as imagens disponíveis no Zabbix. As imagens são armazenadas no banco de dados.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_images.png){width="600"}

O menu suspenso *Tipo* permite alternar entre ícones e imagens de fundo:

-   Ícones são usados para exibir elementos de [mapas de rede](/manual/config/visualization/maps/map)
-   Fundos são usados como imagens de fundo dos mapas de rede

**Adicionando imagem**

Você pode adicionar sua própria imagem clicando no botão *Criar ícone* ou *Criar fundo* no canto superior direito.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_img_upload.png)

Atributos da imagem:

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome exclusivo da imagem.|
|*Upload*|Selecione o arquivo (PNG, JPEG, GIF ou WebP) do sistema local para ser enviado ao Zabbix.<br>*Observação*: pode ser possível enviar outros formatos que serão convertidos para PNG durante o upload. A biblioteca GD é usada para o processamento de imagens, portanto, os formatos suportados dependem da versão da biblioteca utilizada (o Zabbix requer a versão 2.0.28 ou superior).|

::: noteclassic
O tamanho máximo do arquivo de upload é limitado pelo valor de ZBX\_MAX\_IMAGE\_SIZE, que é de 1024x1024 bytes ou 1 MB.

O upload de uma imagem pode falhar se o tamanho da imagem estiver próximo de 1 MB e o parâmetro de configuração do MySQL `max_allowed_packet` estiver no padrão de 1 MB. Nesse caso, aumente o parâmetro [max\_allowed\_packet](http://dev.mysql.com/doc/refman/5.5/en/server-system-variables.html#sysvar_max_allowed_packet).
:::

[comment]: # ({/5d9d0397-6905e224})

[comment]: # ({40228f1c-f8d0c75f})
#### Mapeamento de ícones

Esta seção permite criar o mapeamento de determinados hosts com determinados ícones. As informações do campo de inventário do host são usadas para criar o mapeamento.

Os mapeamentos podem então ser usados na [configuração do mapa de rede](/manual/config/visualization/maps/map) para atribuir automaticamente ícones apropriados aos hosts correspondentes.

Para criar um novo mapa de ícones, clique em *Criar mapa de ícones* no canto superior direito.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_icon_map.png){width="600"}

Parâmetros de configuração:

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome exclusivo do mapa de ícones.|
|*Mapeamentos*|Uma lista de mapeamentos. A ordem dos mapeamentos determina qual terá prioridade. Você pode mover os mapeamentos para cima e para baixo na lista com arrastar e soltar.|
|*Campo de inventário*|Campo de inventário do host que será analisado para buscar uma correspondência.|
|*Expressão*|Expressão regular que descreve a correspondência.|
|*Ícone*|Ícone a ser usado se uma correspondência para a expressão for encontrada.|
|*Padrão*|Ícone padrão a ser usado.|

[comment]: # ({/40228f1c-f8d0c75f})

[comment]: # ({553ecd38-b9fd47e9})
#### Expressões regulares

Esta seção permite criar expressões regulares personalizadas que podem ser usadas em vários lugares no frontend. Veja a seção [Expressões regulares](/manual/regular_expressions) para mais detalhes.

[comment]: # ({/553ecd38-b9fd47e9})

[comment]: # ({44478c3a-cca854b5})
#### Opções de exibição de trigger

Esta seção permite personalizar como o status do trigger é exibido no
frontend e os nomes e cores da [severidade do trigger](/manual/config/triggers/severity).

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_triggers.png)

|Parâmetro|Descrição|
|--|--------|
|*Usar cores personalizadas para status de evento*|Ao marcar este parâmetro, ativa-se a personalização das cores para problemas reconhecidos/não reconhecidos.|
|*Eventos de PROBLEMA não reconhecidos*,<br>*Eventos de PROBLEMA reconhecidos*,<br>*Eventos de RESOLVIDO não reconhecidos*,<br>*Eventos de RESOLVIDO reconhecidos*|Digite um novo código de cor ou clique na cor para selecionar uma nova na paleta fornecida.<br>Se a caixa de seleção *piscando* estiver marcada, os triggers piscarão por algum tempo após a mudança de status para se tornarem mais visíveis.|
|*Exibir triggers OK por*|Período de tempo para exibir triggers OK. Faixa permitida: 0 - 24 horas. [Sufixos de tempo](/manual/appendix/suffixes), por exemplo, 5m, 2h, 1d, são suportados.|
|*Ao mudar o status, triggers piscam por*|Duração do piscar do trigger. Faixa permitida: 0 - 24 horas. [Sufixos de tempo](/manual/appendix/suffixes), por exemplo, 5m, 2h, 1d, são suportados.|
|*Não classificado*,<br>*Informação*,<br>*Aviso*,<br>*Média*,<br>*Alta*,<br>*Desastre*|Nomes e/ou cores de severidade personalizados para exibir em vez do padrão do sistema.<br>Digite um novo código de cor ou clique na cor para selecionar uma nova na paleta fornecida.<br><br>Observe que os nomes de severidade personalizados inseridos aqui serão usados em todos os idiomas. Se você precisar traduzi-los para outros idiomas para determinados usuários, consulte a página [Personalizando severidades de trigger](/manual/config/triggers/customseverities).|

[comment]: # ({/44478c3a-cca854b5})

[comment]: # ({563631b6-09d9d657})
#### Mapas geográficos

Esta seção permite selecionar o provedor de serviço de mapas geográficos e configurar as configurações do provedor de serviço para o [widget de mapa geográfico](/manual/web_interface/frontend_sections/dashboards/widgets/geomap) do dashboard.
Para fornecer visualização usando mapas geográficos, o Zabbix utiliza a biblioteca de mapas interativos JavaScript de código aberto Leaflet. Observe que o Zabbix não tem controle sobre a qualidade das imagens fornecidas por provedores de tiles de terceiros, incluindo os provedores de tiles predefinidos.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/geo_maps.png)

|Parâmetro|Descrição|
|--|--------|
|Tile provider|Selecione um dos provedores de serviço de tiles disponíveis ou selecione *Outro* para adicionar outro provedor de tiles ou tiles hospedados localmente (veja [Usando um provedor de serviço de tiles personalizado](#using_a_custom_tile_service_provider)).|
|Tile URL|O template de URL (até 2048 caracteres) para carregar e exibir a camada de tiles nos mapas geográficos.<br>Este campo é editável apenas se o *Tile provider* estiver definido como *Outro*.<br><br>Os seguintes placeholders são suportados:<br>*{s}* representa um dos subdomínios disponíveis;<br>*{z}* representa o parâmetro de nível de zoom na URL;<br>*{x}* e *{y}* representam as coordenadas do tile;<br>*{r}* pode ser usado para adicionar "\@2x" à URL para carregar tiles retina.<br><br>Exemplo: `https://{s}.example.com/{z}/{x}/{y}{r}.png`|
|Attribution text|Texto de atribuição do provedor de tiles a ser exibido em uma pequena caixa de texto no mapa. Este campo é visível apenas se o *Tile provider* estiver definido como *Outro*.|
|Max zoom level|Nível máximo de zoom do mapa. Este campo é editável apenas se o *Tile provider* estiver definido como *Outro*.|

[comment]: # ({/563631b6-09d9d657})

[comment]: # ({ef76d5b4-ef76d5b4})
##### Usando um provedor de serviço de tile personalizado

O widget Geomap é capaz de carregar imagens de tile raster de um serviço de provedor de tile personalizado, auto-hospedado ou de terceiros. Para usar um serviço de provedor de tile de terceiros personalizado ou uma pasta ou servidor de tile auto-hospedado, selecione *Outro* no campo *Provedor de tile* e especifique a URL personalizada no campo *URL do tile* usando os placeholders apropriados.

[comment]: # ({/ef76d5b4-ef76d5b4})

[comment]: # ({12805fef-72ef5238})
#### Módulos

Esta seção permite administrar módulos [frontend](/manual/extensions/frontendmodules) personalizados, bem como os integrados.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_modules.png){width="600"}

Clique em *Procurar diretório* para registrar/remover o registro de quaisquer módulos personalizados.
Os módulos registrados aparecerão na lista; os módulos não registrados serão removidos da lista.

Clique no status do módulo na lista para ativar/desativar um módulo.
Você também pode ativar/desativar vários módulos de uma vez, selecionando-os na lista e, em seguida, clicando nos botões *Ativar/Desativar* abaixo da lista.

Clique no nome do módulo na lista para visualizar seus [detalhes](/devel/modules/file_structure/manifest) em uma janela pop-up.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_modules_details.png){width="600"}

O status do módulo também pode ser atualizado na janela pop-up de detalhes do módulo; para isso, marque/desmarque a caixa de seleção *Ativado* e clique em *Atualizar*.

Você pode filtrar os módulos por nome ou status (ativado/desativado).

[comment]: # ({/12805fef-72ef5238})

[comment]: # ({372d4b47-0e5d17fd})
#### Conectores

Esta seção permite configurar conectores para [transmissão de dados do Zabbix para sistemas externos](/manual/config/export/streaming) via HTTP.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_connectors.png){width="600"}

Clique em *Criar conector* para configurar um novo [conector](/manual/config/export/streaming#configuration).

Você pode filtrar conectores por nome ou status (habilitado/desabilitado). Clique no status do conector na lista para habilitar/desabilitar um conector.
Você também pode habilitar/desabilitar conectores em massa selecionando-os na lista e, em seguida, clicando nos botões *Habilitar/Desabilitar* abaixo da lista.

[comment]: # ({/372d4b47-0e5d17fd})

[comment]: # ({1b4f7117-10e8eeaa})
#### Outros

Esta seção permite configurar outros parâmetros diversos do frontend.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_other.png)

|Parâmetro|Descrição|
|--|--------|
|*URL do frontend*|URL (até 2048 caracteres) para a interface web do Zabbix.<br>Este parâmetro é usado pelo serviço web do Zabbix para comunicação com o frontend e deve ser especificado para habilitar relatórios agendados.|
|*Grupo para hosts descobertos*|Hosts descobertos por [descoberta de rede](/manual/discovery/network_discovery) e [autoregistro de agent](/manual/discovery/auto_registration) serão automaticamente colocados no grupo de hosts selecionado aqui.|
|*Modo padrão de inventário de host*|[Modo](/manual/config/hosts/inventory) padrão para inventário de host. Ele será seguido sempre que um novo host ou protótipo de host for criado pelo server ou frontend, a menos que seja substituído durante a descoberta/autoregistro do host pela operação *Definir modo de inventário de host*.|
|*Grupo de usuários para mensagem de banco de dados fora do ar*|Grupo de usuários para envio de mensagem de alarme ou 'Nenhum'.<br>O server Zabbix depende da disponibilidade do banco de dados backend. Ele não pode funcionar sem um banco de dados. Se o banco de dados estiver fora do ar, usuários selecionados podem ser notificados pelo Zabbix. As notificações serão enviadas para o grupo de usuários definido aqui usando as entradas de mídia de usuário habilitadas. As notificações são transmitidas usando os seguintes [tipos de mídia](/manual/config/notifications/media) (quando habilitados): e-mail; SMS; scripts de alerta personalizados. Mesmo que uma entrada de mídia webhook seja configurada e habilitada, ela não acionará notificações.<br> O server Zabbix não irá parar; ele aguardará até que o banco de dados volte para continuar o processamento.<br>A notificação consiste no seguinte conteúdo:<br>``[MySQL|PostgreSQL|Oracle] database <DB Name> [on <DB Host>:<DB Port>] is not available: <mensagem de erro dependendo do tipo de SGBD (banco de dados)>``<br><DB Host> não é adicionado à mensagem se for definido como um valor vazio e <DB Port> não é adicionado se for o valor padrão ("0"). O gerenciador de alertas (um processo especial do server Zabbix) tenta estabelecer uma nova conexão com o banco de dados a cada 10 segundos. Se o banco de dados ainda estiver fora do ar, o gerenciador de alertas repete o envio de alertas, mas não mais frequentemente do que a cada 15 minutos.|
|*Registrar traps SNMP não correspondentes*|Registra [trap SNMP](/manual/config/items/itemtypes/snmptrap) se nenhuma interface SNMP correspondente for encontrada.|

[comment]: # ({/1b4f7117-10e8eeaa})

[comment]: # ({c7e83356-1ff15253})
##### Autorização

|Parâmetro|Descrição|
|--|--------|
|*Tentativas de login*|Número de tentativas de login sem sucesso antes que a possibilidade de login seja bloqueada.|
|*Intervalo de bloqueio de login*|Período de tempo durante o qual o login será proibido quando o limite de *Tentativas de login* for excedido. Faixa permitida: 30 - 3600 segundos. [Sufixos de tempo](/manual/appendix/suffixes), por exemplo, 90s, 5m, 1h, são suportados.|

[comment]: # ({/c7e83356-1ff15253})

[comment]: # ({4200dccc-99496c72})
##### Armazenamento de segredos

O parâmetro *Vault provider* permite selecionar o software de gerenciamento de segredos para armazenar os valores das [macros de usuário](/manual/config/macros/user_macros#configuration). Opções suportadas:

- *HashiCorp Vault* (padrão)
- *CyberArk Vault*

Veja também: [Armazenamento de segredos](/manual/config/secrets).

[comment]: # ({/4200dccc-99496c72})

[comment]: # ({7d0a44e4-2b1937dd})
##### Segurança

|Parâmetro|Descrição|
|--|--------|
|*Validar esquemas de URI*|Desmarque esta caixa para desabilitar a validação de esquema de URI (habilitado por padrão).<br>Se marcada, você pode especificar uma lista separada por vírgulas de esquemas de URI permitidos (padrão: http,https,ftp,file,mailto,tel,ssh). Aplica-se a todos os campos no frontend onde URIs são usados (por exemplo, URLs de elementos de mapas).|
|*Usar cabeçalho HTTP X-Frame-Options*|Desmarque esta caixa para desabilitar o cabeçalho HTTP X-Frame-options (não recomendado).<br>Se marcada, você pode especificar o valor do cabeçalho HTTP X-Frame-options. Valores suportados:<br>**SAMEORIGIN** (padrão) ou **'self'** (deve estar entre aspas simples) - a página só pode ser exibida em um frame na mesma origem que a própria página;<br>**DENY** ou **'none'** (deve estar entre aspas simples) - a página não pode ser exibida em um frame, independentemente do site que tente fazê-lo;<br>**uma string de nomes de host separados por espaço**; adicionar **'self'** (deve estar entre aspas simples) à lista permite que a página seja exibida em um frame na mesma origem que a própria página.<br>Observe que usar **'self'** ou **'none'** sem aspas simples fará com que sejam considerados como nomes de host.|
|*Usar sandboxing em iframe*|Desmarque esta caixa para desabilitar a colocação do conteúdo da URL recuperada em sandbox (não recomendado).<br>Se marcada, você pode especificar as exceções de sandboxing do iframe; restrições não especificadas ainda serão aplicadas. Se este campo estiver vazio, todas as restrições do atributo sandbox serão aplicadas.<br>Para mais informações, veja a descrição do atributo [`sandbox`](https://www.w3.org/TR/2010/WD-html5-20100624/the-iframe-element.html#attr-iframe-sandbox).|

[comment]: # ({/7d0a44e4-2b1937dd})

