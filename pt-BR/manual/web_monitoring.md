[comment]: # ({734ebac5-734ebac5})
# 9. Monitoramento web

[comment]: # ({/734ebac5-734ebac5})

[comment]: # ({fde339d9-f37bc18c})
#### Visão geral

Com o Zabbix você pode verificar vários aspectos de disponibilidade de sites.

::: noteimportant
Para realizar o monitoramento web, o Zabbix server deve ser
inicialmente [configurado](/manual/installation/install#from_the_sources)
com suporte a cURL (libcurl).
:::

Para ativar o monitoramento web, você precisa definir cenários web. Um cenário web consiste em uma ou várias requisições HTTP ou "etapas". As etapas são executadas periodicamente pelo Zabbix server em uma ordem pré-definida. Se um host for monitorado por um proxy, as etapas são executadas pelo proxy.

Os cenários web são vinculados a hosts/templates da mesma forma que items,
triggers, etc. Isso significa que cenários web também podem ser criados em nível de template e, em seguida, aplicados a vários hosts de uma só vez.

As seguintes informações são coletadas em qualquer cenário web:

-   velocidade média de download por segundo para todas as etapas do cenário inteiro
-   número da etapa que falhou
-   última mensagem de erro

As seguintes informações são coletadas em qualquer etapa de cenário web:

-   velocidade de download por segundo
-   tempo de resposta
-   código de resposta

Para mais detalhes, veja [itens de monitoramento
web](/manual/web_monitoring/items).

Os dados coletados a partir da execução de cenários web são mantidos no banco de dados. Os dados são usados automaticamente para gráficos, triggers e notificações.

O Zabbix também pode verificar se uma página HTML recuperada contém uma string pré-definida. Ele pode executar um login simulado e seguir um caminho de cliques simulados do mouse na página.

O monitoramento web do Zabbix suporta HTTP e HTTPS. Ao executar um cenário web, o Zabbix seguirá redirecionamentos opcionalmente (veja a opção *Seguir redirecionamentos* abaixo). O número máximo de redirecionamentos é definido em 10
(usando a opção cURL
[CURLOPT\_MAXREDIRS](http://curl.haxx.se/libcurl/c/CURLOPT_MAXREDIRS.html)).
Todos os cookies são preservados durante a execução de um único cenário.

[comment]: # ({/fde339d9-f37bc18c})

[comment]: # ({1166cfed-f007debe})
#### Configurando um cenário web

Para configurar um cenário web:

-   Vá para: *Coleta de dados → Hosts* (ou *Templates*)
-   Clique em *Web* na linha do host/template
-   Clique em *Criar cenário web* à direita (ou no nome do cenário para
    editar um cenário existente)
-   Insira os parâmetros do cenário no formulário

A aba **Cenário** permite configurar os parâmetros gerais de um cenário web.

![](../../assets/en/manual/config/scenario.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Parâmetros do cenário:

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome único do cenário.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas. *Observação*: se macros de usuário forem usadas, essas macros permanecerão não resolvidas nos nomes dos [itens de monitoramento web](/manual/web_monitoring/items).|
|*Intervalo de atualização*|Com que frequência o cenário será executado.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 30s, 1m, 2h, 1d.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas. *Observação*: se uma macro de usuário for usada e seu valor for alterado (por exemplo, 5m → 30s), a próxima verificação será executada de acordo com o valor anterior (mais distante no futuro com os valores de exemplo).<br> Novos cenários web serão verificados em até 60 segundos após sua criação.|
|*Tentativas*|O número de tentativas para executar as etapas do cenário web. Em caso de problemas de rede (timeout, sem conectividade, etc), o Zabbix pode repetir a execução de uma etapa várias vezes. O valor definido afetará igualmente cada etapa do cenário. Até 10 tentativas podem ser especificadas, o valor padrão é 1.<br>*Observação*: o Zabbix não repetirá uma etapa devido a um código de resposta errado ou à incompatibilidade de uma string obrigatória.|
|*Agent*|Selecione um agent cliente.<br>O Zabbix irá simular ser o navegador selecionado. Isso é útil quando um site retorna conteúdo diferente para navegadores diferentes.<br>Macros de usuário podem ser usadas neste campo.|
|*Proxy HTTP*|Você pode especificar um proxy HTTP para usar, usando o formato `[protocol://][username[:password]@]proxy.example.com[:port]`.<br>Isso define a opção cURL [CURLOPT\_PROXY](https://curl.haxx.se/libcurl/c/CURLOPT_PROXY.html).<br>O prefixo opcional `protocol://` pode ser usado para especificar protocolos de proxy alternativos (o suporte ao prefixo de protocolo foi adicionado no cURL 7.21.7). Sem protocolo especificado, o proxy será tratado como um proxy HTTP.<br>Por padrão, a porta 1080 será usada.<br>Se especificado, o proxy sobrescreverá as variáveis de ambiente relacionadas ao proxy, como http\_proxy, HTTPS\_PROXY. Se não especificado, o proxy não sobrescreverá as variáveis de ambiente relacionadas ao proxy. O valor inserido é passado "como está", sem verificação de sanidade.<br>Você também pode inserir um endereço de proxy SOCKS. Se você especificar o protocolo errado, a conexão falhará e o item se tornará não suportado.<br>*Observação*: apenas autenticação simples é suportada com proxy HTTP.<br>Macros de usuário podem ser usadas neste campo.|
|*Variáveis*|Variáveis que podem ser usadas nas etapas do cenário (URL, variáveis post).<br>Elas têm o seguinte formato:<br>**{macro1}**=valor1<br>**{macro2}**=valor2<br>**{macro3}**=regex:<expressão regular><br>**{macro4}**=jsonpath:<jsonpath><br>**{macro5}**=xmlxpath:<xmlxpath><br>**{macro6}**={{macro}.function()} (veja [funções de macro](/manual/config/macros/macro_functions)).<br>*Observação*: o uso de JSONPath, XML XPath e funções de macro em variáveis é suportado desde o Zabbix 7.0.4.<br>Por exemplo:<br>{username}=Alexei<br>{password}=kj3h5kJ34bd<br>{hostid}=regex:hostid is (\[0-9\]+)<br>{url}=jsonpath:$.host_url<br>{status}=xmlxpath://host/response/status<br>{newvar}={{myvar}.btoa()}<br>As macros podem então ser referenciadas nas etapas como {username}, {password}, {hostid}, etc. O Zabbix irá substituí-las automaticamente pelos valores reais. Observe que variáveis com `regex:` precisam de uma etapa para obter o valor da expressão regular, para que o valor extraído só possa ser aplicado à etapa seguinte.<br>Se a parte do valor começar com `regex:`, então a parte após ela é tratada como uma expressão regular que pesquisa a página web e, se encontrada, armazena a correspondência na variável. Pelo menos um subgrupo deve estar presente para que o valor correspondente possa ser extraído.<br>Macros de usuário e {HOST.\*} [macros](/manual/appendix/macros/supported_by_location) são suportadas.<br>As variáveis são automaticamente codificadas em URL quando usadas em campos de consulta ou dados de formulário para variáveis post, mas devem ser codificadas manualmente em URL quando usadas em post bruto ou diretamente na URL.|
|*Cabeçalhos*|Cabeçalhos HTTP são usados ao realizar uma requisição. Cabeçalhos padrão e personalizados podem ser usados.<br>Cabeçalhos serão atribuídos usando as configurações padrão dependendo do tipo de Agent selecionado em uma lista suspensa no nível do cenário, e serão aplicados a todas as etapas, a menos que sejam definidos de forma personalizada em uma etapa.<br>**Deve-se observar que definir o cabeçalho em uma etapa descarta automaticamente todos os cabeçalhos definidos anteriormente, exceto o cabeçalho padrão que é atribuído selecionando o 'User-Agent' em uma lista suspensa no nível do cenário.**<br>No entanto, mesmo o cabeçalho padrão 'User-Agent' pode ser sobrescrito especificando-o em uma etapa.<br>Para desabilitar o cabeçalho no nível do cenário, o cabeçalho deve ser nomeado e atribuído sem valor no nível da etapa.<br>Cabeçalhos devem ser listados usando a mesma sintaxe que apareceriam no protocolo HTTP, opcionalmente usando alguns recursos adicionais suportados pela opção cURL [CURLOPT\_HTTPHEADER](http://curl.haxx.se/libcurl/c/CURLOPT_HTTPHEADER.html).<br>Por exemplo:<br>Accept-Charset=utf-8<br>Accept-Language=en-US<br>Content-Type=application/xml; charset=utf-8<br>Macros de usuário e {HOST.\*} [macros](/manual/appendix/macros/supported_by_location) são suportadas.|
|*Ativado*|O cenário está ativo se esta caixa estiver marcada, caso contrário, está desativado.|

Observe que ao editar um cenário existente, dois botões extras estão disponíveis no formulário:

|   |   |
|--|--------|
|![](../../assets/en/manual/web_monitoring/buttons_clone.png)|Cria outro cenário com base nas propriedades do cenário existente.|
|![](../../assets/en/manual/web_monitoring/buttons_clear.png)|Exclui o histórico e os dados de tendência do cenário. Isso fará com que o server execute o cenário imediatamente após a exclusão dos dados.|

::: notetip
Se o campo *Proxy HTTP* for deixado em branco, outra maneira de
usar um proxy HTTP é definir variáveis de ambiente relacionadas ao proxy.

Para verificações HTTP - defina a variável de ambiente **http\_proxy** para o
usuário do server Zabbix. Por exemplo,
`http_proxy=http://proxy_ip:proxy_port`.

Para verificações HTTPS - defina a variável de ambiente **HTTPS\_PROXY**. Por
exemplo, `HTTPS_PROXY=http://proxy_ip:proxy_port`. Mais detalhes estão
disponíveis executando o comando shell: *\# man curl*.
:::

A aba **Etapas** permite configurar as etapas do cenário web. Para adicionar
uma etapa ao cenário web, clique em *Adicionar* no bloco *Etapas*.

![](../../assets/en/manual/config/scenario_b.png){width="600"}

::: noteclassic
[Macros de usuário](/manual/config/macros/user_macros#configuration)
secretas não devem ser usadas em URLs, pois serão resolvidas como "\*\*\*\*\*\*".
:::

[comment]: # ({/1166cfed-f007debe})

[comment]: # ({ea3cd5e5-74c8baab})
#### Configurando etapas

![](../../assets/en/manual/config/scenario_step.png){width="600"}

Parâmetros da etapa:

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome único da etapa.<br>[Macros de usuário](/manual/config/macros/user_macros) são suportadas. *Nota* que se macros de usuário forem usadas, essas macros permanecerão não resolvidas nos nomes dos [itens de monitoramento web](/manual/web_monitoring/items).|
|*URL*|URL para conectar e recuperar dados. Por exemplo:<br>https://www.exemplo.com.br<br>http://www.exemplo.com.br/download<br>Nomes de domínio podem ser especificados em caracteres Unicode. Eles são automaticamente convertidos para ASCII em punycode ao executar a etapa do cenário web.<br>O botão *Analisar* pode ser usado para separar campos de consulta opcionais (como ?name=Admin&password=mypassword) da URL, movendo os atributos e valores para *Campos de consulta* para codificação automática da URL.<br>Variáveis podem ser usadas na URL, usando a sintaxe {macro}. Variáveis podem ser codificadas manualmente na URL usando a sintaxe {{macro}.urlencode()}.<br>Macros de usuário e {HOST.\*} [macros](/manual/appendix/macros/supported_by_location) são suportadas.<br>Limitado a 2048 caracteres.|
|*Campos de consulta*|Variáveis HTTP GET para a URL.<br>Especificadas como pares de atributo e valor.<br>Os valores são codificados automaticamente na URL. Valores de variáveis de cenário, macros de usuário ou macros {HOST.\*} são resolvidos e então codificados automaticamente na URL. Usar a sintaxe {{macro}.urlencode()} irá codificá-los duas vezes.<br>Macros de usuário e {HOST.\*} [macros](/manual/appendix/macros/supported_by_location) são suportadas.|
|*Post*|Variáveis HTTP POST.<br>No modo **Dados do formulário**, especificadas como pares de atributo e valor.<br>Os valores são codificados automaticamente na URL. Valores de variáveis de cenário, macros de usuário ou macros {HOST.\*} são resolvidos e então codificados automaticamente na URL.<br>No modo **Dados brutos**, atributos/valores são exibidos em uma única linha e concatenados com o símbolo **&**.<br>Valores brutos podem ser codificados/decodificados manualmente na URL usando a sintaxe {{macro}.urlencode()} ou {{macro}.urldecode()}.<br>Por exemplo: id=2345&userid={user}<br>Se {user} for definida como uma variável do cenário web, ela será substituída por seu valor quando a etapa for executada. Se você deseja codificar a variável na URL, substitua {user} por {{user}.urlencode()}.<br>Macros de usuário e {HOST.\*} [macros](/manual/appendix/macros/supported_by_location) são suportadas.|
|*Variáveis*|Variáveis no nível da etapa que podem ser usadas para funções GET e POST.<br>Especificadas como pares de atributo e valor.<br>Variáveis no nível da etapa substituem variáveis no nível do cenário ou variáveis da etapa anterior. No entanto, o valor de uma variável no nível da etapa só afeta a etapa seguinte (e não a etapa atual).<br>Elas têm o seguinte formato:<br>**{macro}**=valor<br>**{macro}**=regex:<expressão regular><br>Para mais informações, veja a descrição da variável no nível do [cenário](web_monitoring#configuring_a_web_scenario).<br>As variáveis são automaticamente codificadas na URL quando usadas em campos de consulta ou dados de formulário para variáveis post, mas devem ser codificadas manualmente na URL quando usadas em post bruto ou diretamente na URL.|
|*Cabeçalhos*|Cabeçalhos HTTP personalizados que serão enviados ao executar uma requisição.<br>Especificados como pares de atributo e valor.<br>Um cabeçalho definido no nível da etapa será usado para aquela etapa específica.<br>**Deve-se observar que definir o cabeçalho no nível da etapa descarta automaticamente todos os cabeçalhos definidos anteriormente, exceto o cabeçalho padrão que é atribuído ao selecionar o 'User-Agent' em uma lista suspensa no nível do cenário.**<br>No entanto, até mesmo o cabeçalho padrão 'User-Agent' pode ser substituído ao especificá-lo no nível da etapa.<br>Por exemplo, atribuir o nome a um cabeçalho, mas não definir valor, irá desativar o cabeçalho padrão no nível do cenário.<br>Macros de usuário e macros {HOST.\*} são suportadas.<br>Isso define a opção cURL [CURLOPT\_HTTPHEADER](http://curl.haxx.se/libcurl/c/CURLOPT_HTTPHEADER.html).|
|*Seguir redirecionamentos*|Marque a caixa de seleção para seguir redirecionamentos HTTP.<br>Isso define a opção cURL [CURLOPT\_FOLLOWLOCATION](http://curl.haxx.se/libcurl/c/CURLOPT_FOLLOWLOCATION.html).|
|*Modo de recuperação*|Selecione o modo de recuperação:<br>**Corpo** - recupera apenas o corpo da resposta HTTP<br>**Cabeçalhos** - recupera apenas os cabeçalhos da resposta HTTP<br>**Corpo e cabeçalhos** - recupera corpo e cabeçalhos da resposta HTTP|
|*Timeout*|O Zabbix não gastará mais do que o tempo definido no processamento da URL (de um segundo até o máximo de 1 hora). Na verdade, este parâmetro define o tempo máximo para fazer a conexão com a URL e o tempo máximo para executar uma requisição HTTP. Portanto, o Zabbix não gastará mais do que **2 x Timeout** segundos na etapa.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 30s, 1m, 1h. [Macros de usuário](/manual/config/macros/user_macros) são suportadas.|
|*String obrigatória*|Padrão de expressão regular obrigatório.<br>A menos que o conteúdo recuperado (HTML) corresponda ao padrão obrigatório, a etapa falhará. Se vazio, nenhuma verificação de string obrigatória é realizada.<br>Por exemplo:<br>Página inicial do Zabbix<br>Bem-vindo.\*admin<br>*Nota*: Referenciar [expressões regulares](regular_expressions) criadas no frontend do Zabbix não é suportado neste campo.<br>Macros de usuário e {HOST.\*} [macros](/manual/appendix/macros/supported_by_location) são suportadas.|
|*Códigos de status obrigatórios*|Lista de códigos de status HTTP esperados. Se o Zabbix receber um código que não está na lista, a etapa falhará.<br>Se vazio, nenhuma verificação de códigos de status é realizada.<br>Por exemplo: 200,201,210-299<br>Macros de usuário são suportadas.|

::: noteclassic
Quaisquer alterações nas etapas do cenário web só serão salvas quando
todo o cenário for salvo.
:::

Veja também um [exemplo real](/manual/web_monitoring/example) de como
as etapas de monitoramento web podem ser configuradas.

[comment]: # ({/ea3cd5e5-74c8baab})

[comment]: # ({6f40ea68-6f40ea68})
#### Configurando etiquetas

A aba de **Etiquetas** permite definir [etiquetas](/manual/config/tagging) 
no nível de cenário.

![](../../assets/en/manual/config/scenario_c.png)

A etiquetagem permite filtrar cenários web e [itens](/manual/web_monitoring/items) 
de monitoramento web.

[comment]: # ({/6f40ea68-6f40ea68})

[comment]: # ({b880b77b-4cce2d90})
#### Configurando autenticação

A aba **Autenticação** permite configurar as opções de autenticação do cenário. Um ponto verde ao lado do nome da aba indica que algum tipo de autenticação HTTP está habilitado.

![](../../assets/en/manual/config/scenario_d.png)

Parâmetros de autenticação:

|Parâmetro|Descrição|
|--|--------|
|*Autenticação HTTP*|Selecione a opção de autenticação:<br>**Nenhuma** - nenhuma autenticação é usada;<br>**Básica** - autenticação básica é usada;<br>**NTLM** - autenticação NTLM ([Windows NT LAN Manager](http://en.wikipedia.org/wiki/NTLM)) é usada;<br>**Kerberos** - autenticação Kerberos é usada (veja também: [Configurando Kerberos com Zabbix](/manual/appendix/items/kerberos));<br>**Digest** - autenticação Digest é usada.|
|*Usuário*|Informe o nome do usuário (até 255 caracteres).<br>Este campo está disponível se *Autenticação HTTP* estiver definida como Básica, NTLM, Kerberos ou Digest. Macros de usuário são suportadas.|
|*Senha*|Informe a senha do usuário (até 255 caracteres).<br>Este campo está disponível se *Autenticação HTTP* estiver definida como Básica, NTLM, Kerberos ou Digest. Macros de usuário são suportadas.|
|*Verificar SSL peer*|Marque a caixa de seleção para verificar o certificado SSL do servidor web.<br>O certificado do servidor será automaticamente obtido do local da autoridade certificadora (CA) do sistema. Você pode sobrescrever o local dos arquivos CA usando o parâmetro de configuração do Zabbix server ou proxy [SSLCALocation](/manual/appendix/config/zabbix_server#sslcalocation).<br>Isso define a opção cURL [CURLOPT\_SSL\_VERIFYPEER](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYPEER.html).|
|*Verificar host SSL*|Marque a caixa de seleção para verificar se o campo *Common Name* ou o campo *Subject Alternate Name* do certificado do servidor web corresponde.<br>Isso define a opção cURL [CURLOPT\_SSL\_VERIFYHOST](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html).|
|*Arquivo de certificado SSL*|Nome do arquivo de certificado SSL usado para autenticação do cliente. O arquivo de certificado deve estar no formato PEM^1^. Se o arquivo de certificado também contiver a chave privada, deixe o campo *Arquivo de chave SSL* em branco. Se a chave estiver criptografada, especifique a senha no campo *Senha da chave SSL*. O diretório que contém este arquivo é especificado pelo parâmetro de configuração do Zabbix server ou proxy [SSLCertLocation](/manual/appendix/config/zabbix_server).<br>Macros `HOST.*` e macros de usuário podem ser usadas neste campo.<br>Isso define a opção cURL [CURLOPT\_SSLCERT](http://curl.haxx.se/libcurl/c/CURLOPT_SSLCERT.html).|
|*Arquivo de chave SSL*|Nome do arquivo de chave privada SSL usado para autenticação do cliente. O arquivo de chave privada deve estar no formato PEM^1^. O diretório que contém este arquivo é especificado pelo parâmetro de configuração do Zabbix server ou proxy [SSLKeyLocation](/manual/appendix/config/zabbix_server).<br>Macros `HOST.*` e macros de usuário podem ser usadas neste campo.<br>Isso define a opção cURL [CURLOPT\_SSLKEY](http://curl.haxx.se/libcurl/c/CURLOPT_SSLKEY.html).|
|*Senha da chave SSL*|Senha do arquivo de chave privada SSL.<br>Macros de usuário podem ser usadas neste campo.<br>Isso define a opção cURL [CURLOPT\_KEYPASSWD](http://curl.haxx.se/libcurl/c/CURLOPT_KEYPASSWD.html).|

::: noteimportant
 \[1\] O Zabbix suporta apenas arquivos de certificado e chave privada no formato PEM. Caso você tenha seu certificado e chave privada em um arquivo no formato PKCS \#12 (normalmente com extensão \*.p12 ou \*.pfx), você pode gerar o arquivo PEM a partir dele usando os seguintes comandos:

    openssl pkcs12 -in ssl-cert.p12 -clcerts -nokeys -out ssl-cert.pem
    openssl pkcs12 -in ssl-cert.p12 -nocerts -nodes  -out ssl-cert.key


:::

::: noteclassic
 O Zabbix server detecta alterações nos certificados sem necessidade de reinicialização.
:::

::: noteclassic
 Se você tiver o certificado do cliente e a chave privada em um único arquivo, basta especificá-lo no campo "Arquivo de certificado SSL" e deixar o campo "Arquivo de chave SSL" em branco. O certificado e a chave ainda devem estar no formato PEM. Combinar o certificado e a chave é fácil:

    cat client.crt client.key > client.pem


:::

[comment]: # ({/b880b77b-4cce2d90})

[comment]: # ({f2d5e43e-ae869848})
#### Exibição

Para visualizar os cenários web configurados para um host, vá para *Monitoramento → Hosts*,
localize o host na lista e clique no hiperlink *Web* na última
coluna. Clique no nome do cenário para obter informações detalhadas.

![](../../assets/en/manual/web_monitoring/scenario_details2.png){width="600"}

Uma visão geral dos cenários web também pode ser exibida em *Dashboards* pelo widget de monitoramento web.

Os resultados recentes da execução do cenário web estão disponíveis na
seção *Monitoramento → Últimos dados*.

[comment]: # ({/f2d5e43e-ae869848})

[comment]: # ({1520b096-42ab5787})
#### Monitoramento estendido

Às vezes, é necessário registrar o conteúdo da página HTML recebida.
Isso é especialmente útil se alguma etapa do cenário web falhar.
O nível de depuração 5 (trace) serve para esse propósito.
Esse nível pode ser definido nos arquivos de configuração do [server](/manual/appendix/config/zabbix_server#debuglevel) e do [proxy](/manual/appendix/config/zabbix_proxy#debuglevel) ou usando uma opção de [controle em tempo de execução](/manual/concepts/server#runtime-control) (`-R log_level_increase="http poller,N"`, onde N é o número do processo).
Os exemplos a seguir demonstram como o monitoramento estendido pode ser iniciado, desde que o nível de depuração 4 já esteja definido:

    # Aumentar o nível de log de todos os http pollers:
    zabbix_server -R log_level_increase="http poller"

    # Aumentar o nível de log do segundo http poller:
    zabbix_server -R log_level_increase="http poller,2"

Se o monitoramento web estendido não for necessário, ele pode ser interrompido usando a opção
`-R log_level_decrease`.

[comment]: # ({/1520b096-42ab5787})
