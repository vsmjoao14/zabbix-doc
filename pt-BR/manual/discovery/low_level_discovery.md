[comment]: # ({a14b62f1-a14b62f1})
# 3 Descoberta de baixo nível

[comment]: # ({/a14b62f1-a14b62f1})

[comment]: # ({24c06666-4fc0f22c})
### Visão geral

A descoberta de baixo nível (LLD) fornece uma maneira de criar automaticamente items, triggers e gráficos para diferentes entidades em um host.
Por exemplo, o Zabbix pode começar a monitorar automaticamente sistemas de arquivos ou interfaces de rede em sua máquina, sem a necessidade de criar items para cada sistema de arquivos ou interface de rede manualmente.
A LLD também pode criar hosts, por exemplo, para [preencher máquinas virtuais](/manual/vm_monitoring) descobertas em um hipervisor.
Além disso, é possível configurar o Zabbix para remover automaticamente entidades desnecessárias com base nos resultados reais da descoberta realizada periodicamente.

Um usuário pode definir seus próprios tipos de descoberta, desde que siga um protocolo JSON específico.

A arquitetura geral do processo de descoberta é a seguinte.

Primeiro, um usuário cria uma regra de descoberta em *Coleta de dados > Templates*, na coluna *Descoberta*.
Uma regra de descoberta consiste em (1) um item que descobre as entidades necessárias (por exemplo, sistemas de arquivos ou interfaces de rede) e (2) protótipos de items, triggers e gráficos que devem ser criados com base no valor desse item.

Um item que descobre as entidades necessárias é como um item regular visto em outros lugares: o server solicita a um agent Zabbix (ou qualquer que seja o tipo do item definido) um valor para esse item, o agent responde com um valor textual.
A diferença é que o valor que o agent responde deve conter uma lista de entidades descobertas em formato JSON.
Embora os detalhes desse formato sejam importantes apenas para implementadores de verificações de descoberta personalizadas, é necessário saber que o valor retornado contém uma lista de pares macro → valor.
Por exemplo, o item "net.if.discovery" pode retornar dois pares: "{\#IFNAME}" → "lo" e "{\#IFNAME}" → "eth0".

Essas macros são usadas em nomes, chaves e outros campos de protótipo, onde são então substituídas pelos valores recebidos para criar items, triggers, gráficos ou até mesmo hosts reais para cada entidade descoberta.
Veja a lista completa de [opções](/manual/config/macros/lld_macros) para usar macros LLD.

Quando o server recebe um valor para um item de descoberta, ele analisa os pares macro → valor e, para cada par, gera items, triggers e gráficos reais, com base em seus protótipos.
No exemplo com "net.if.discovery" acima, o server geraria um conjunto de items, triggers e gráficos para a interface de loopback "lo" e outro conjunto para a interface "eth0".

Observe que desde o **Zabbix 4.2**, o formato do JSON retornado pelas regras de descoberta de baixo nível foi alterado.
Não é mais esperado que o JSON contenha o objeto "data".
A descoberta de baixo nível agora aceitará um JSON normal contendo um array, para suportar novos recursos, como o pré-processamento do valor do item e caminhos personalizados para valores de macros de descoberta de baixo nível em um documento JSON.

As chaves de descoberta integradas foram atualizadas para retornar um array de linhas LLD na raiz do documento JSON.
O Zabbix extrairá automaticamente uma macro e um valor se um campo de array usar a sintaxe {\#MACRO} como chave.
Quaisquer novas verificações de descoberta nativas usarão a nova sintaxe sem os elementos "data".
Ao processar um valor de descoberta de baixo nível, primeiro a raiz é localizada (array em `$.` ou `$.data`).

Embora o elemento "data" tenha sido removido de todos os items nativos relacionados à descoberta, para compatibilidade com versões anteriores, o Zabbix ainda aceitará a notação JSON com um elemento "data", embora seu uso seja desencorajado.
Se o JSON contiver um objeto com apenas um elemento de array "data", então ele extrairá automaticamente o conteúdo do elemento usando JSONPath `$.data`.
A descoberta de baixo nível agora aceita macros LLD opcionais definidas pelo usuário com um caminho personalizado especificado na sintaxe JSONPath.

::: notewarning
Como resultado das alterações acima, agents mais recentes não poderão mais trabalhar com um server Zabbix mais antigo.
:::

Veja também: [Entidades descobertas](#discovered_entities)

[comment]: # ({/24c06666-4fc0f22c})

[comment]: # ({efc60eb3-61b5f21c})
### Configurando a descoberta de baixo nível

Vamos ilustrar a descoberta de baixo nível com base em um exemplo de descoberta de sistema de arquivos.

Para configurar a descoberta, faça o seguinte:

-   Vá para: *Coleta de dados* > *Templates* ou *Hosts*.
-   Clique em *Descoberta* na linha do template/host apropriado.

![](../../../assets/en/manual/discovery/low_level_discovery/fs_templates.png){width="600"}

-   Clique em *Criar regra de descoberta* no canto superior direito da tela.
-   Preencha o formulário da regra de descoberta com os detalhes necessários.

[comment]: # ({/efc60eb3-61b5f21c})

[comment]: # ({36140e35-ae1c521e})
#### Regra de descoberta

O formulário de regra de descoberta contém cinco abas, representando, da esquerda para a direita, o fluxo de dados durante a descoberta:

-   *Regra de descoberta* - especifica, principalmente, o item interno ou script personalizado para obter os dados de descoberta.
-   *Pré-processamento* - aplica algum pré-processamento aos dados descobertos.
-   *Macros LLD* - permite extrair alguns valores de macro para usar em items, triggers, etc. descobertos.
-   *Filtros* - permite filtrar os valores descobertos.
-   *Substituições* - permite modificar items, triggers, gráficos ou protótipos de host ao aplicar a objetos descobertos específicos.

A aba **Regra de descoberta** contém a chave do item a ser usada para descoberta (bem como alguns atributos gerais da regra de descoberta):

![](../../../assets/en/manual/discovery/low_level_discovery/lld_rule_fs.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome da regra de descoberta.|
|*Tipo*|O tipo de verificação para realizar a descoberta.<br>Neste exemplo estamos usando um tipo de item *Zabbix agent*.<br>A regra de descoberta também pode ser um [item dependente](/manual/config/items/itemtypes/dependent_items), dependendo de um item regular. Não pode depender de outra regra de descoberta. Para um item dependente, selecione o respectivo tipo (*Item dependente*) e especifique o item mestre no campo 'Item mestre'. O item mestre deve existir.|
|*Chave*|Insira a chave do item de descoberta (até 2048 caracteres).<br>Por exemplo, você pode usar a chave de item interna "vfs.fs.discovery" para retornar uma string JSON com a lista de sistemas de arquivos presentes no computador, seus tipos e opções de montagem.<br>Observe que outra opção para descoberta de sistemas de arquivos é usar os resultados de descoberta pela chave de agent "vfs.fs.get" (veja [exemplo](/manual/discovery/low_level_discovery/examples/mounted_filesystems)).|
|*Intervalo de atualização*|Este campo especifica com que frequência o Zabbix realiza a descoberta. No início, quando você está apenas configurando a descoberta de sistemas de arquivos, pode desejar definir um intervalo pequeno, mas, uma vez que saiba que está funcionando, pode definir para 30 minutos ou mais, pois os sistemas de arquivos geralmente não mudam com frequência.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 30s, 1m, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.<br>*Nota*: O intervalo de atualização só pode ser definido como '0' se existirem intervalos personalizados com valor diferente de zero. Se definido como '0', e existir um intervalo personalizado (flexível ou agendado) com valor diferente de zero, o item será coletado durante a duração do intervalo personalizado.<br>Novas regras de descoberta serão verificadas em até 60 segundos após sua criação, a menos que tenham Agendamento ou Intervalo de atualização flexível e o *Intervalo de atualização* esteja definido como 0.<br>*Nota* que para uma regra de descoberta existente, a descoberta pode ser realizada imediatamente pressionando o [botão](#form_buttons) *Executar agora*.|
|*Intervalos personalizados*|Você pode criar regras personalizadas para checar o item:<br>**Flexível** - cria uma exceção ao *Intervalo de atualização* (intervalo com frequência diferente)<br>**Agendamento** - cria um agendamento de coleta personalizado.<br>Para informações detalhadas, veja [Intervalos personalizados](/manual/config/items/item/custom_intervals).|
|*Timeout*|Defina o timeout da verificação de descoberta. Selecione a opção de timeout:<br>**Global** - o timeout do proxy/global é usado (exibido no campo *Timeout* desabilitado);<br>**Substituir** - um timeout personalizado é usado (definido no campo *Timeout*; intervalo permitido: 1 - 600s). [Sufixos de tempo](/manual/appendix/suffixes#time-suffixes), por exemplo, 30s, 1m, e [macros de usuário](/manual/config/macros/user_macros) são suportados.<br>Clicar no link *Timeouts* permite configurar os timeouts do [proxy](/manual/distributed_monitoring/proxies#configuration) ou [globais](/manual/web_interface/frontend_sections/administration/general#timeouts) (se um proxy não for usado). Observe que o link *Timeouts* é visível apenas para usuários do tipo *Super admin* com permissões para as seções do frontend *Administração* > [*Geral*](/manual/web_interface/frontend_sections/administration/general) ou *Administração* > [*Proxies*](/manual/web_interface/frontend_sections/administration/proxies).|
|*Excluir recursos perdidos*|Especifique em quanto tempo a entidade descoberta será excluída assim que seu status de descoberta se tornar "Não descoberto mais":<br>*Nunca* - não será excluída;<br>*Imediatamente* - será excluída imediatamente;<br>*Após* - será excluída após o período de tempo especificado. O valor deve ser maior que o valor de *Desabilitar recursos perdidos*.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.<br>*Nota*: Usar "Imediatamente" não é recomendado, pois apenas editar o filtro incorretamente pode acabar excluindo a entidade com todos os dados históricos.<br>Observe que recursos desabilitados manualmente não serão excluídos pela descoberta de baixo nível.|
|*Desabilitar recursos perdidos*|Especifique em quanto tempo a entidade descoberta será desabilitada assim que seu status de descoberta se tornar "Não descoberto mais":<br>*Nunca* - não será desabilitada;<br>*Imediatamente* - será desabilitada imediatamente;<br>*Após* - será desabilitada após o período de tempo especificado. O valor deve ser maior que o intervalo de atualização da regra de descoberta.<br>Observe que recursos desabilitados automaticamente serão habilitados novamente, se redescobertos pela descoberta de baixo nível. Recursos desabilitados manualmente não serão habilitados novamente se redescobertos.<br>Este campo não é exibido se *Excluir recursos perdidos* estiver definido como "Imediatamente".<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*Descrição*|Insira uma descrição.|
|*Habilitado*|Se marcado, a regra será processada.|

::: noteclassic
O histórico da regra de descoberta não é preservado.
:::

[comment]: # ({/36140e35-ae1c521e})

[comment]: # ({a52c6519-0e438e85})
#### Pré-processamento

A aba **Pré-processamento** permite definir regras de transformação a serem aplicadas ao resultado da descoberta.
Uma ou várias transformações são possíveis nesta etapa.
As transformações são executadas na ordem em que são definidas.
Todo o pré-processamento é feito pelo Zabbix server.

Veja também:

-   [Detalhes do pré-processamento](/manual/config/items/preprocessing/preprocessing_details)
-   [Testando o pré-processamento](/manual/config/items/preprocessing#testing)

![](../../../assets/en/manual/discovery/low_level_discovery/lld_fs_b.png)


|Tipo|<|<|
|-|----------|----------------------------------------|
| |*Transformação*|Descrição|
|Texto|<|<|
|<|*Expressão regular*|Corresponde o valor recebido à expressão regular <pattern> e substitui o valor pelo <output> extraído. A expressão regular suporta a extração de no máximo 10 grupos capturados com a sequência \\N.<br>Parâmetros:<br>**pattern** - expressão regular<br>**output** - modelo de formatação de saída. Uma sequência de escape \\N (onde N=1…9) é substituída pelo N-ésimo grupo correspondente. Uma sequência de escape \\0 é substituída pelo texto correspondente.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|^|*Substituir*|Encontra a string de pesquisa e a substitui por outra (ou nada). Todas as ocorrências da string de pesquisa serão substituídas.<br>Parâmetros:<br>**string de pesquisa** - a string a ser encontrada e substituída, diferencia maiúsculas de minúsculas (obrigatório)<br>**substituição** - a string para substituir a string de pesquisa. A string de substituição também pode estar vazia, permitindo efetivamente excluir a string de pesquisa quando encontrada.<br>É possível usar sequências de escape para pesquisar ou substituir quebras de linha, retorno de carro, tabulações e espaços "\\n \\r \\t \\s"; a barra invertida pode ser escapada como "\\\\" e as sequências de escape podem ser escapadas como "\\\\n". O escape de quebras de linha, retorno de carro e tabulações é feito automaticamente durante a descoberta de baixo nível.|
|Dados estruturados|<|<|
|<|*JSONPath*|Extrai valor ou fragmento de dados JSON usando a [funcionalidade JSONPath](/manual/config/items/preprocessing/jsonpath_functionality).<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|<|*XML XPath*|Extrai valor ou fragmento de dados XML usando a funcionalidade XPath.<br>Para que esta opção funcione, o Zabbix server deve ser compilado com suporte a libxml.<br>Exemplos:<br>`number(/document/item/value)` extrairá `10` de `<document><item><value>10</value></item></document>`<br>`number(/document/item/@attribute)` extrairá `10` de `<document><item attribute="10"></item></document>`<br>`/document/item` extrairá `<item><value>10</value></item>` de `<document><item><value>10</value></item></document>`<br>Observe que namespaces não são suportados.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|<|*CSV para JSON*|Converte dados de arquivo CSV para o formato JSON.<br>Para mais informações, veja: [Pré-processamento CSV para JSON](/manual/config/items/preprocessing/csv_to_json#csv_header_processing).|
|^|*XML para JSON*|Converte dados em formato XML para JSON.<br>Para mais informações, veja: [Regras de serialização](/manual/config/items/preprocessing/javascript/javascript_objects#serialization_rules).<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|SNMP|<|<|
| |*Valor SNMP walk*|Extrai o valor pelo OID/nome MIB especificado e aplica opções de formatação:<br>**Inalterado** - retorna Hex-STRING como string hexadecimal não escapada (*observe* que dicas de exibição ainda são aplicadas);<br>**UTF-8 de Hex-STRING** - converte Hex-STRING para string UTF-8;<br>**MAC de Hex-STRING** - converte Hex-STRING para string de endereço MAC (que terá `' '` substituído por `':'`);<br>**Inteiro de BITS** - converte os primeiros 8 bytes de uma string de bits expressa como uma sequência de caracteres hexadecimais (por exemplo, "1A 2B 3C 4D") em um inteiro sem sinal de 64 bits. Em strings de bits com mais de 8 bytes, os bytes subsequentes serão ignorados.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
| |*SNMP walk para JSON*|Converte valores SNMP para JSON. Especifique um nome de campo no JSON e o caminho OID SNMP correspondente. Os valores dos campos serão preenchidos pelos valores no caminho OID SNMP especificado.<br>Você pode usar esta etapa de pré-processamento para [descoberta de OIDs SNMP](/manual/discovery/low_level_discovery/examples/snmp_oids_walk).<br>Opções de formatação de valor semelhantes às da etapa *Valor SNMP walk* estão disponíveis.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
| |*Valor SNMP get*|Aplica opções de formatação ao valor SNMP get:<br>**UTF-8 de Hex-STRING** - converte Hex-STRING para string UTF-8;<br>**MAC de Hex-STRING** - converte Hex-STRING para string de endereço MAC (que terá `' '` substituído por `':'`);<br>**Inteiro de BITS** - converte os primeiros 8 bytes de uma string de bits expressa como uma sequência de caracteres hexadecimais (por exemplo, "1A 2B 3C 4D") em um inteiro sem sinal de 64 bits. Em strings de bits com mais de 8 bytes, os bytes subsequentes serão ignorados.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|Scripts personalizados|<|<|
|<|*JavaScript*|Digite o código JavaScript no editor modal que é aberto ao clicar no campo de parâmetro ou no ícone de lápis ao lado dele.<br>Observe que o comprimento do JavaScript disponível depende do [banco de dados usado](/manual/config/items/item#custom_script_limit).<br>Para mais informações, veja: [Pré-processamento Javascript](/manual/config/items/preprocessing/javascript)|
|Validação|<|<|
|<|*Não corresponde à expressão regular*|Especifique uma expressão regular à qual um valor não deve corresponder.<br>Ex.: `Error:(.*?)\.`<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|^|*Verificar erro em JSON*|Verifica uma mensagem de erro em nível de aplicação localizada em JSONPath. Interrompe o processamento se for bem-sucedido e a mensagem não estiver vazia; caso contrário, continua o processamento com o valor que estava antes desta etapa de pré-processamento. Observe que esses erros de serviço externo são relatados ao usuário como estão, sem adicionar informações da etapa de pré-processamento.<br>Ex.: `$.errors`. Se um JSON como `{"errors":"e1"}` for recebido, a próxima etapa de pré-processamento não será executada.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|^|*Verificar erro em XML*|Verifica uma mensagem de erro em nível de aplicação localizada em Xpath. Interrompe o processamento se for bem-sucedido e a mensagem não estiver vazia; caso contrário, continua o processamento com o valor que estava antes desta etapa de pré-processamento. Observe que esses erros de serviço externo são relatados ao usuário como estão, sem adicionar informações da etapa de pré-processamento.<br>Nenhum erro será relatado em caso de falha ao analisar XML inválido.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|<|*Corresponde à expressão regular*|Especifique uma expressão regular à qual um valor deve corresponder.<br>Se você marcar a caixa *Personalizar em caso de falha*, é possível especificar opções personalizadas de tratamento de erro: descartar o valor, definir um valor especificado ou definir uma mensagem de erro especificada.|
|Limitação|<|<|
|<|*Descartar inalterado com heartbeat*|Descarta um valor se ele não tiver mudado dentro do período de tempo definido (em segundos).<br>Valores inteiros positivos são suportados para especificar os segundos (mínimo - 1 segundo). Sufixos de tempo podem ser usados neste campo (por exemplo, 30s, 1m, 2h, 1d). Macros de usuário e macros de descoberta de baixo nível podem ser usadas neste campo.<br>Apenas uma opção de limitação pode ser especificada para um item de descoberta.<br>Ex.: `1m`. Se um texto idêntico for passado para esta regra duas vezes em 60 segundos, ele será descartado.<br>*Nota*: Alterar protótipos de item não redefine a limitação. A limitação é redefinida apenas quando as etapas de pré-processamento são alteradas.|
|Prometheus|<|<|
|<|*Prometheus para JSON*|Converte as métricas Prometheus necessárias para JSON.<br>Veja [Verificações Prometheus](/manual/config/items/itemtypes/prometheus) para mais detalhes.|

Observe que se a regra de descoberta foi aplicada ao host via template, o conteúdo desta aba é somente leitura.

[comment]: # ({/a52c6519-0e438e85})

[comment]: # ({e23af783-c5db0ca2})
#### Macros personalizadas

A aba **Macros LLD** permite especificar macros de descoberta de baixo nível personalizadas.

Macros personalizadas são úteis em casos em que o JSON retornado não possui as macros necessárias já definidas.
Então, por exemplo:

-   A chave nativa `vfs.fs.discovery` para descoberta de sistemas de arquivos retorna um JSON com algumas macros LLD predefinidas, como {\#FSNAME}, {\#FSTYPE}.
Essas macros podem ser usadas diretamente em protótipos de item, trigger (veja as seções subsequentes da página); não é necessário definir macros personalizadas;
-   O item agent `vfs.fs.get` também retorna um JSON com [dados do sistema de arquivos](/manual/discovery/low_level_discovery/examples/mounted_filesystems), mas sem nenhuma macro LLD predefinida.
Neste caso, você pode definir as macros manualmente e mapeá-las para os valores no JSON usando JSONPath:

![](../../../assets/en/manual/discovery/low_level_discovery/lld_fs_c.png)

Os valores extraídos podem ser usados em items, triggers, etc. descobertos.
Observe que os valores serão extraídos do resultado da descoberta e de quaisquer etapas de pré-processamento até o momento.

|Parâmetro|Descrição|
|--|--------|
|*Macro LLD*|Nome da macro de descoberta de baixo nível, usando a seguinte sintaxe: {\#MACRO}.|
|*JSONPath*|Caminho usado para extrair o valor da macro LLD de uma linha LLD, usando a sintaxe JSONPath.<br>Os valores extraídos do JSON retornado são usados para substituir as macros LLD nos campos dos protótipos de item, trigger, etc.<br>O JSONPath pode ser especificado usando a notação de ponto ou a notação de colchetes. A notação de colchetes deve ser usada em caso de caracteres especiais e Unicode, como `$['unicode + special chars #1']['unicode + special chars #2']`.<br><br>Por exemplo, `$.foo` irá extrair "bar" e "baz" deste JSON: `[{"foo":"bar"}, {"foo":"baz"}]`<br>Observe que `$.foo` também irá extrair "bar" e "baz" deste JSON: `{"data":[{"foo":"bar"}, {"foo":"baz"}]}` porque um único objeto "data" é processado automaticamente (para [compatibilidade com versões anteriores](#overview) com a implementação de descoberta de baixo nível nas versões do Zabbix anteriores à 4.2).|

[comment]: # ({/e23af783-c5db0ca2})

[comment]: # ({db7ca1d0-db0f5889})
#### Filtro

Um filtro pode ser usado para gerar itens, triggers e gráficos reais apenas para entidades que correspondam aos critérios.
A aba **Filtros** contém definições de filtro de regra de descoberta, permitindo filtrar valores de descoberta:

![](../../../assets/en/manual/discovery/low_level_discovery/lld_fs_d.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Tipo de cálculo*|As seguintes opções para calcular filtros estão disponíveis:<br>**E** - todos os filtros devem ser aprovados;<br>**Ou** - basta que um filtro seja aprovado;<br>**E/Ou** - usa *E* com nomes de macro diferentes e *Ou* com o mesmo nome de macro;<br>**Expressão personalizada** - oferece a possibilidade de definir um cálculo personalizado de filtros. A fórmula deve incluir todos os filtros da lista. Limitado a 255 símbolos.|
|*Filtros*|Os seguintes operadores de condição de filtro estão disponíveis: *corresponde*, *não corresponde*, *existe*, *não existe*.<br>Os operadores *corresponde* e *não corresponde* esperam uma [Expressão Regular Compatível com Perl](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions) (PCRE). Por exemplo, se você estiver interessado apenas nos sistemas de arquivos C:, D: e E:, você pode colocar {\#FSNAME} em "Macro" e a expressão regular "\^C\|\^D\|\^E" no campo de texto "Expressão regular". A filtragem também é possível por tipos de sistema de arquivos usando a macro {\#FSTYPE} (por exemplo, "\^ext\|\^reiserfs") e por tipos de unidade (suportado apenas pelo agent do Windows) usando a macro {\#FSDRIVETYPE} (por exemplo, "fixed").<br>Você pode inserir uma expressão regular ou referenciar uma [expressão regular](/manual/regular_expressions) global no campo "Expressão regular".<br>Para testar uma expressão regular, você pode usar "grep -E", por exemplo: ````for f in ext2 nfs reiserfs smbfs; do echo $f | grep -E '^ext|^reiserfs' || echo "SKIP: $f"; done```` <br><br>Os operadores *existe* e *não existe* permitem filtrar entidades com base na presença ou ausência da macro LLD especificada na resposta.<br>Observe que se uma macro do filtro estiver ausente na resposta, a entidade encontrada será ignorada, a menos que uma condição "não existe" seja especificada para essa macro.<br><br>Um aviso será exibido se a ausência de uma macro afetar o resultado da expressão. Por exemplo, se {#B} estiver ausente em:<br>{#A} corresponde a 1 e {#B} corresponde a 2 - exibirá um aviso<br>{#A} corresponde a 1 ou {#B} corresponde a 2 - sem aviso|

::: notewarning
Um erro ou um erro de digitação na expressão regular usada na regra LLD (por exemplo, uma expressão regular incorreta em "Sistemas de arquivos para descoberta") pode causar a exclusão de milhares de elementos de configuração, valores históricos e eventos para muitos hosts.
:::

::: noteimportant
O banco de dados Zabbix no MySQL deve ser criado como case-sensitive se nomes de sistemas de arquivos que diferem apenas por maiúsculas/minúsculas precisarem ser descobertos corretamente.
:::

[comment]: # ({/db7ca1d0-db0f5889})

[comment]: # ({ccbbdd06-8d616544})
#### Substituição

A aba **Substituições** permite definir regras para modificar a lista de protótipos de item, trigger, gráfico e host ou seus atributos para objetos descobertos que atendam a determinados critérios.

![](../../../assets/en/manual/discovery/low_level_discovery/lld_fs_e.png)

As substituições (se houver) são exibidas em uma lista reordenável por arrastar e soltar e executadas na ordem em que são definidas. Para configurar os detalhes de uma nova substituição, clique em ![](../../../assets/en/manual/config/add_link.png) no bloco *Substituições*.
Para editar uma substituição existente, clique no nome da substituição.
Uma janela pop-up será aberta permitindo editar os detalhes da regra de substituição.

![](../../../assets/en/manual/discovery/low_level_discovery/lld_override.png)

Todos os parâmetros obrigatórios são marcados com asteriscos vermelhos.

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Um nome de substituição exclusivo (por regra LLD).|
|*Se o filtro corresponder*|Define se as próximas substituições devem ser processadas quando as condições do filtro forem atendidas:<br>**Continuar substituições** - as substituições subsequentes serão processadas.<br>**Parar processamento** - as operações das substituições anteriores (se houver) e desta substituição serão executadas, as substituições subsequentes serão ignoradas para as linhas LLD correspondentes.|
|*Filtros*|Determina a quais entidades descobertas a substituição deve ser aplicada. Os filtros de substituição são processados após os [filtros](low_level_discovery#filter) da regra de descoberta e têm a mesma funcionalidade.|
|*Operações*|As operações de substituição são exibidas com estes detalhes:<br>**Condição** - um tipo de objeto e uma condição a ser atendida para o nome do objeto; por exemplo: O protótipo de trigger não é igual a *Disk space is low (used > 50%)*.<br>**Ação** - são exibidos links para editar e remover uma operação.|

**Configurando uma operação**

Para configurar os detalhes de uma nova operação, clique em ![](../../../assets/en/manual/config/add_link.png) no bloco Operações.
Para editar uma operação existente, clique em ![](../../../assets/en/manual/config/edit_link.png) ao lado da operação.
Uma janela pop-up será aberta onde você pode editar os detalhes da operação.

![](../../../assets/en/manual/discovery/low_level_discovery/lld_override_op.png)

|Parâmetro|<|<|Descrição|
|-|-|----------|----------------------------------------|
|*Objeto*|<|<|Quatro tipos de objetos estão disponíveis:<br>Protótipo de item<br>Protótipo de trigger<br>Protótipo de gráfico<br>Protótipo de host|
|*Condição*|<|<|Permite filtrar as entidades às quais a operação deve ser aplicada.|
| |Operador|<|Operadores suportados:<br>**igual** - aplicar a este protótipo<br>**diferente** - aplicar a todos os protótipos, exceto este<br>**contém** - aplicar se o nome do protótipo contiver esta string<br>**não contém** - aplicar se o nome do protótipo não contiver esta string<br>**corresponde** - aplicar se o nome do protótipo corresponder à expressão regular<br>**não corresponde** - aplicar se o nome do protótipo não corresponder à expressão regular<br>|
|^|Padrão|<|Uma [expressão regular](/manual/regular_expressions) ou uma string para pesquisar.|
|^|Objeto: *Protótipo de item*|<|<|
|^| |*Criar habilitado*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo substituir as configurações originais do protótipo de item:<br>*Sim* - o item será adicionado em estado habilitado.<br>*Não* - o item será adicionado a uma entidade descoberta, mas em estado desabilitado.|
|^|^|*Descobrir*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo substituir as configurações originais do protótipo de item:<br>*Sim* - o item será adicionado.<br>*Não* - o item não será adicionado.|
|^|^|*Intervalo de atualização*|Quando a caixa de seleção estiver marcada, duas opções aparecerão, permitindo definir um intervalo diferente para o item:<br>*Atraso* - Intervalo de atualização do item. [Macros de usuário](/manual/config/macros/user_macros) e [sufixos de tempo](/manual/appendix/suffixes) (por exemplo, 30s, 1m, 2h, 1d) são suportados. Deve ser definido como 0 se *Intervalo personalizado* for usado.<br>*Intervalo personalizado* - clique em ![](../../../assets/en/manual/config/add_link.png) para especificar intervalos flexíveis/agendados. Para informações detalhadas, consulte [Intervalos personalizados](/manual/config/items/item/custom_intervals).|
|^|^|*Histórico*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo definir um período de armazenamento de histórico diferente para o item:<br>*Não armazenar* - se selecionado, o histórico não será armazenado.<br>*Armazenar até* - se selecionado, um campo de entrada para especificar o período de armazenamento aparecerá à direita. [Macros de usuário](/manual/config/macros/user_macros) e [macros LLD](/manual/config/macros/lld_macros) são suportados.|
|^|^|*Tendências*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo definir um período de armazenamento de tendências diferente para o item:<br>*Não armazenar* - se selecionado, as tendências não serão armazenadas.<br>*Armazenar até* - se selecionado, um campo de entrada para especificar o período de armazenamento aparecerá à direita. [Macros de usuário](/manual/config/macros/user_macros) e [macros LLD](/manual/config/macros/lld_macros) são suportados.|
|^|^|*Tags*|Quando a caixa de seleção estiver marcada, um novo bloco aparecerá, permitindo especificar pares tag-valor.<br>Essas tags serão adicionadas às tags especificadas no protótipo de item, mesmo que os nomes das tags coincidam.|
|^|Objeto: *Protótipo de trigger*|<|<|
|^| |*Criar habilitado*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo substituir as configurações originais do protótipo de trigger:<br>*Sim* - o trigger será adicionado em estado habilitado.<br>*Não* - o trigger será adicionado a uma entidade descoberta, mas em estado desabilitado.|
|^|^|*Descobrir*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo substituir as configurações originais do protótipo de trigger:<br>*Sim* - o trigger será adicionado.<br>*Não* - o trigger não será adicionado.|
|^|^|*Gravidade*|Quando a caixa de seleção estiver marcada, os botões de gravidade do trigger aparecerão, permitindo modificar a gravidade do trigger.|
|^|^|*Tags*|Quando a caixa de seleção estiver marcada, um novo bloco aparecerá, permitindo especificar pares tag-valor.<br>Essas tags serão adicionadas às tags especificadas no protótipo de trigger, mesmo que os nomes das tags coincidam.|
|^|Objeto: *Protótipo de gráfico*|<|<|
|^| |*Descobrir*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo substituir as configurações originais do protótipo de gráfico:<br>*Sim* - o gráfico será adicionado.<br>*Não* - o gráfico não será adicionado.|
|^|Objeto: *Protótipo de host*|<|<|
|^| |*Criar habilitado*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo substituir as configurações originais do protótipo de host:<br>*Sim* - o host será criado em estado habilitado.<br>*Não* - o host será criado em estado desabilitado.|
|^|^|*Descobrir*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo substituir as configurações originais do protótipo de host:<br>*Sim* - o host será descoberto.<br>*Não* - o host não será descoberto.|
|^|^|*Vincular templates*|Quando a caixa de seleção estiver marcada, um campo de entrada para especificar templates aparecerá. Comece a digitar o nome do template ou clique em *Selecionar* ao lado do campo e selecione os templates da lista em uma janela pop-up.<br>Os templates desta substituição são adicionados a todos os templates já vinculados ao protótipo de host.|
|^|^|*Tags*|Quando a caixa de seleção estiver marcada, um novo bloco aparecerá, permitindo especificar pares tag-valor.<br>Essas tags serão adicionadas às tags especificadas no protótipo de host, mesmo que os nomes das tags coincidam.|
|^|^|*Inventário do host*|Quando a caixa de seleção estiver marcada, os botões aparecerão, permitindo selecionar um [modo](/manual/config/hosts/inventory) de inventário diferente para o protótipo de host:<br>*Desabilitado* - não preencher o inventário do host<br>*Manual* - fornecer detalhes manualmente<br>*Automático* - preencher automaticamente os dados do inventário do host com base nas métricas coletadas.|

[comment]: # ({/ccbbdd06-8d616544})

[comment]: # ({3688758a-50cefaf6})
#### Botões do formulário

Os botões na parte inferior do formulário permitem realizar várias operações.

|   |   |
|--|--------|
|![](../../../assets/en/manual/config/button_add.png)|Adiciona uma regra de descoberta. Este botão está disponível apenas para novas regras de descoberta.|
|![](../../../assets/en/manual/config/button_update.png)|Atualiza as propriedades de uma regra de descoberta. Este botão está disponível apenas para regras de descoberta já existentes.|
|![](../../../assets/en/manual/config/button_clone.png)|Cria outra regra de descoberta com base nas propriedades da regra de descoberta atual.|
|![](../../../assets/en/manual/config/button_execute.png)|Executa a descoberta com base na regra de descoberta imediatamente. A regra de descoberta já deve existir. Veja [mais detalhes](/manual/config/items/check_now).<br>*Observe* que ao executar a descoberta imediatamente, o cache de configuração não é atualizado, portanto, o resultado não refletirá alterações muito recentes na configuração da regra de descoberta.|
|![](../../../assets/en/manual/config/button_test.png)|Testa a configuração da regra de descoberta. Use este botão para verificar as configurações (como conectividade e correção de parâmetros) sem aplicar permanentemente nenhuma alteração.|
|![](../../../assets/en/manual/config/button_delete.png)|Exclui a regra de descoberta.|
|![](../../../assets/en/manual/config/button_cancel.png)|Cancela a edição das propriedades da regra de descoberta.|

[comment]: # ({/3688758a-50cefaf6})

[comment]: # ({5721dd55-0dea10fa})
### Entidades descobertas

As capturas de tela abaixo ilustram como os items, triggers e gráficos descobertos aparecem na configuração do host.
As entidades descobertas são prefixadas com um link laranja para a regra de descoberta de onde vieram.

![](../../../assets/en/manual/discovery/low_level_discovery/discovered_items1.png){width="600"}

Observe que as entidades descobertas não serão criadas caso já existam entidades com os mesmos critérios de exclusividade, por exemplo, um item com a mesma chave ou um gráfico com o mesmo nome.
Uma mensagem de erro é exibida neste caso no frontend informando que a regra de descoberta de baixo nível não pôde criar determinadas entidades.
A própria regra de descoberta, no entanto, não ficará como não suportada porque alguma entidade não pôde ser criada e teve que ser ignorada.
A regra de descoberta continuará criando/atualizando outras entidades.

Se uma entidade descoberta (host, sistema de arquivos, interface, etc) parar de ser descoberta (ou não passar mais no filtro), as entidades que foram criadas com base nela podem ser automaticamente desativadas e eventualmente excluídas.

Recursos perdidos podem ser automaticamente desativados com base no valor do parâmetro *Desativar recursos perdidos*.
Isso afeta hosts, items e triggers perdidos.

Recursos perdidos podem ser automaticamente excluídos com base no valor do parâmetro *Excluir recursos perdidos*.
Isso afeta hosts, grupos de hosts, items, triggers e gráficos perdidos.

Quando entidades descobertas se tornam 'Não descobertas mais', um indicador de tempo de vida é exibido na lista de entidades.
Mova o ponteiro do mouse sobre ele e uma mensagem será exibida indicando os detalhes do status.

![](../../../assets/en/manual/discovery/low_level_discovery/not_discovered_message.png)

Se as entidades foram marcadas para exclusão, mas não foram excluídas no momento esperado (regra de descoberta ou host do item desativado), elas serão excluídas na próxima vez que a regra de descoberta for processada.

Entidades que contêm outras entidades, que estão marcadas para exclusão, não serão atualizadas se forem alteradas no nível da regra de descoberta.
Por exemplo, triggers baseados em LLD não serão atualizados se contiverem items que estão marcados para exclusão.

![](../../../assets/en/manual/discovery/low_level_discovery/discovered_triggers1.png)

![](../../../assets/en/manual/discovery/low_level_discovery/discovered_graphs1.png){width="600"}

[comment]: # ({/5721dd55-0dea10fa})

[comment]: # ({ea9a0925-ab744aed})
### Outros tipos de descoberta

Mais detalhes e tutoriais sobre outros tipos de descoberta prontos para uso estão disponíveis nas seguintes seções:

-   descoberta de [interfaces de rede](/manual/discovery/low_level_discovery/examples/network_interfaces)
-   descoberta de [CPUs e núcleos de CPU](/manual/discovery/low_level_discovery/examples/cpu)
-   descoberta de [OIDs SNMP](/manual/discovery/low_level_discovery/examples/snmp_oids)
-   descoberta de [objetos JMX](/manual/discovery/low_level_discovery/examples/jmx);
-   descoberta usando [consultas SQL ODBC](/manual/discovery/low_level_discovery/examples/sql_queries)
-   descoberta de [serviços do Windows](/manual/discovery/low_level_discovery/examples/windows_services)
-   descoberta de [interfaces de host](/manual/discovery/low_level_discovery/examples/host_interfaces) no Zabbix

Para mais detalhes sobre o formato JSON para items de descoberta e um exemplo de como implementar seu próprio descobridor de sistema de arquivos como um script Perl, veja [criando regras LLD personalizadas](/manual/discovery/low_level_discovery/custom_rules).

[comment]: # ({/ea9a0925-ab744aed})

