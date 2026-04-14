[comment]: # ({627e4087-627e4087})
# 13 Monitoramento JMX

[comment]: # ({/627e4087-627e4087})

[comment]: # ({c24e6196-e3fddc4c})
#### Visão geral

O monitoramento JMX pode ser usado para monitorar contadores JMX de uma aplicação Java.

O monitoramento JMX possui suporte nativo no Zabbix na forma de um daemon Zabbix chamado "Zabbix Java gateway".

Para recuperar o valor de um contador JMX específico em um host, o Zabbix server consulta o **Java gateway** do Zabbix, que por sua vez usa a [API de gerenciamento JMX](http://java.sun.com/javase/technologies/core/mntr-mgmt/javamanagement/) para consultar remotamente a aplicação de interesse.

Para mais detalhes e configuração, consulte a seção [Zabbix Java gateway](/manual/concepts/java).

::: notewarning
A comunicação entre o Java gateway e a aplicação JMX monitorada não deve ser bloqueada por firewall.
:::

[comment]: # ({/c24e6196-e3fddc4c})

[comment]: # ({a779159e-7feef73e})
#### Habilitando o monitoramento remoto JMX para aplicações Java

Uma aplicação Java não precisa de nenhum software adicional instalado, mas
precisa ser iniciada com as opções de linha de comando especificadas abaixo para
ter suporte ao monitoramento remoto JMX.

No mínimo, se você deseja apenas começar monitorando uma
aplicação Java simples em um host local sem segurança aplicada, inicie-a
com estas opções:

    java \
    -Dcom.sun.management.jmxremote \
    -Dcom.sun.management.jmxremote.port=12345 \
    -Dcom.sun.management.jmxremote.authenticate=false \
    -Dcom.sun.management.jmxremote.ssl=false \
    -Dcom.sun.management.jmxremote.registry.ssl=false \
    -jar /path/to/your/application.jar

Isso faz com que o Java escute conexões JMX na porta 12345, apenas do
host local, e diz para não exigir autenticação ou SSL.

Se você quiser permitir conexões em outra interface, defina o
parâmetro -Djava.rmi.server.hostname para o IP dessa interface.

Se você deseja ser mais rigoroso quanto à segurança, há muitas outras
opções Java disponíveis para você. Por exemplo, o próximo exemplo inicia a
aplicação com um conjunto de opções mais versátil e a abre para uma rede mais ampla,
não apenas o host local.

    java \
    -Djava.rmi.server.hostname=192.168.3.14 \
    -Dcom.sun.management.jmxremote \
    -Dcom.sun.management.jmxremote.port=12345 \
    -Dcom.sun.management.jmxremote.authenticate=true \
    -Dcom.sun.management.jmxremote.password.file=/etc/java-6-openjdk/management/jmxremote.password \
    -Dcom.sun.management.jmxremote.access.file=/etc/java-6-openjdk/management/jmxremote.access \
    -Dcom.sun.management.jmxremote.ssl=true \
    -Dcom.sun.management.jmxremote.registry.ssl=true \
    -Djavax.net.ssl.keyStore=$YOUR_KEY_STORE \
    -Djavax.net.ssl.keyStorePassword=$YOUR_KEY_STORE_PASSWORD \
    -Djavax.net.ssl.trustStore=$YOUR_TRUST_STORE \
    -Djavax.net.ssl.trustStorePassword=$YOUR_TRUST_STORE_PASSWORD \
    -Dcom.sun.management.jmxremote.ssl.need.client.auth=true \
    -jar /path/to/your/application.jar

A maioria (senão todas) dessas configurações pode ser especificada em
`$JRE/lib/management/management.properties` (ou onde quer que esse
arquivo esteja em seu sistema).

Observe que, se você deseja usar SSL, é necessário modificar o script startup.sh
adicionando as opções `-Djavax.net.ssl.*` ao Java gateway, para que ele saiba
onde encontrar os arquivos de chave e trust stores.

Veja [Monitoring and Management Using
JMX](http://download.oracle.com/javase/1.5.0/docs/guide/management/agent.html)
para uma descrição detalhada.

[comment]: # ({/a779159e-7feef73e})

[comment]: # ({4b8fd32c-4b8fd32c})
#### Configurando interfaces e items JMX no frontend do Zabbix

Com o Java gateway em execução, o server sabendo onde encontrá-lo e um aplicativo Java iniciado com suporte para monitoramento remoto JMX, é hora de configurar as interfaces e items na interface gráfica do Zabbix.

[comment]: # ({/4b8fd32c-4b8fd32c})

[comment]: # ({1b504993-01c1becc})
##### Configurando a interface JMX

Você começa criando uma interface do tipo JMX no host de interesse.

![](../../../../../assets/en/manual/config/items/itemtypes/jmx_interface.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

[comment]: # ({/1b504993-01c1becc})

[comment]: # ({80acb0d4-f55573f5})
##### Adicionando um item de agent JMX

Para cada contador JMX que você deseja monitorar, adicione um item de **agent JMX** vinculado àquela interface.

A chave na captura de tela abaixo diz
`jmx["java.lang:type=Memory","HeapMemoryUsage.used"]`.

![](../../../../../assets/en/manual/config/items/itemtypes/jmx_item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os campos que exigem informações específicas para itens JMX são:

|   |   |
|--|--------|
|*Tipo*|Defina **agent JMX** aqui.|
|*Chave*|A chave do item `jmx[]` contém três parâmetros:<br>**nome do objeto** - o nome do objeto de um MBean<br>**nome do atributo** - um nome de atributo de MBean com nomes de campos de dados compostos opcionais separados por pontos<br>**descrição curta exclusiva** - uma descrição exclusiva que permite vários itens JMX com o mesmo nome de objeto e nome de atributo no host (opcional)<br>Veja abaixo mais detalhes sobre as chaves dos itens JMX.<br>Você pode descobrir MBeans e atributos de MBean usando um item de descoberta de baixo nível [jmx.discovery[]](/manual/discovery/low_level_discovery/examples/jmx).|
|*Endpoint JMX*|Você pode especificar um endpoint JMX personalizado. Certifique-se de que os parâmetros de conexão do endpoint JMX correspondam à interface JMX. Isso pode ser feito usando macros {HOST.\*} como feito no endpoint JMX padrão.<br>As [macros](/manual/appendix/macros/supported_by_location) {HOST.\*} e macros de usuário são suportadas.|
|*Nome de usuário*|Especifique o nome de usuário (até 255 caracteres), se você configurou autenticação em seu aplicativo Java.<br>Macros de usuário são suportadas.|
|*Senha*|Especifique a senha (até 255 caracteres), se você configurou autenticação em seu aplicativo Java.<br>Macros de usuário são suportadas.|

Se você deseja monitorar um contador Booleano que seja "true" ou "false", então especifique o tipo de informação como "Numérico (sem sinal)" e selecione a etapa de pré-processamento "Booleano para decimal" na aba Pré-processamento. O server armazenará valores Booleanos como 1 ou 0, respectivamente.

[comment]: # ({/80acb0d4-f55573f5})

[comment]: # ({9430cb1d-9430cb1d})
#### Chaves de item JMX em mais detalhes

[comment]: # ({/9430cb1d-9430cb1d})

[comment]: # ({2fbbf1c5-105cc785})
##### Atributos simples

Um nome de objeto MBean nada mais é do que uma string que você define em sua
aplicação Java. Um nome de atributo, por outro lado, pode ser mais
complexo. Caso um atributo retorne um tipo de dado primitivo (um inteiro, uma
string, etc.), não há com o que se preocupar, a chave será assim:

    jmx[com.example:Type=Hello,weight]

Neste exemplo, o nome do objeto é "com.example:Type=Hello", o nome do atributo
é "weight" e o tipo de valor retornado provavelmente deve ser "Numérico
(flutuante)".

[comment]: # ({/2fbbf1c5-105cc785})

[comment]: # ({00e3fc9b-00e3fc9b})
##### Atributos que retornam dados compostos

Fica mais complicado quando seu atributo retorna dados compostos.
Por exemplo: o nome do seu atributo é "apple" e ele retorna um hash
representando seus parâmetros, como "weight", "color" etc. Sua chave pode
ser assim:

    jmx[com.example:Type=Hello,apple.weight]

É assim que o nome do atributo e a chave do hash são separados, usando um
ponto. Da mesma forma, se um atributo retorna dados compostos aninhados, as
partes são separadas por um ponto:

    jmx[com.example:Type=Hello,fruits.apple.weight]

[comment]: # ({/00e3fc9b-00e3fc9b})

[comment]: # ({ae61b0e7-ae61b0e7})
##### Atributos que retornam dados tabulares

Atributos de dados tabulares consistem em um ou vários atributos compostos.
Se tal atributo for especificado no parâmetro de nome do atributo, então
este valor de item retornará a estrutura completa do atributo no formato
JSON. Os valores dos elementos individuais dentro do atributo de dados
tabulares podem ser recuperados usando pré-processamento.

Exemplo de atributo de dados tabulares:

     jmx[com.example:type=Hello,foodinfo]

Valor do item:

``` {.javascript}
[
  {
    "a": "apple",
    "b": "banana",
    "c": "cherry"
  },
  {
    "a": "potato",
    "b": "lettuce",
    "c": "onion"
  }
]
```

[comment]: # ({/ae61b0e7-ae61b0e7})

[comment]: # ({1c76819e-3a5802d2})
##### Problema com pontos

Até agora tudo bem. Mas e se um nome de atributo ou uma chave de hash contiver um ponto?
Aqui está um exemplo:

    jmx[com.example:Type=Hello,all.fruits.apple.weight]

Isso é um problema. Como dizer ao Zabbix que o nome do atributo é
"all.fruits", e não apenas "all"? Como distinguir um ponto que faz parte do
nome de um ponto que separa um nome de atributo e chaves de hash?

Isso é possível, tudo o que você precisa fazer é escapar os pontos que fazem parte do
nome com uma barra invertida:

    jmx[com.example:Type=Hello,all\.fruits.apple.weight]

Da mesma forma, se sua chave de hash contiver um ponto, você deve escapá-lo:

    jmx[com.example:Type=Hello,all\.fruits.apple.total\.weight]

[comment]: # ({/1c76819e-3a5802d2})

[comment]: # ({7312cd38-80aedcd9})
##### Outros problemas

Um caractere de barra invertida em um nome de atributo deve ser escapado:

    jmx[com.example:type=Hello,c:\\documents]

Para lidar com quaisquer outros caracteres especiais na chave do item JMX, consulte a seção
de formato de chave de item
[section](/manual/config/items/item/key#parameter---quoted-string).

Isso é tudo o que há para isso. Feliz monitoramento JMX!

[comment]: # ({/7312cd38-80aedcd9})

[comment]: # ({0a7df462-1813b2fc})
##### Tipos de dados não primitivos

É possível trabalhar com MBeans personalizados retornando
tipos de dados não primitivos, que substituem o método **toString()**.

[comment]: # ({/0a7df462-1813b2fc})

[comment]: # ({f719c9d8-ffdec0f9})
#### Usando endpoint personalizado com JBoss EAP 6.4

Endpoints personalizados permitem trabalhar com diferentes protocolos de transporte além do RMI padrão.

Para ilustrar essa possibilidade, vamos tentar configurar o monitoramento do JBoss EAP 6.4 como exemplo. Primeiro, vamos fazer algumas suposições:

-   Você já instalou o Zabbix Java gateway. Caso não tenha feito isso, siga a [documentação](/manual/concepts/java).
-   O Zabbix server e o Java gateway estão instalados com o prefixo `/usr/local/`
-   O JBoss já está instalado em `/opt/jboss-eap-6.4/` e está rodando em modo standalone
-   Vamos assumir que todos esses componentes estão funcionando no mesmo host
-   O firewall e o SELinux estão desativados (ou configurados adequadamente)

Vamos fazer algumas configurações simples no zabbix\_server.conf:

    JavaGateway=127.0.0.1
    StartJavaPollers=5

E no arquivo de configuração `zabbix_java/settings.sh` (ou `zabbix_java_gateway.conf`):

    START_POLLERS=5

Verifique se o JBoss está ouvindo em sua porta de gerenciamento padrão:

    $ netstat -natp | grep 9999
    tcp        0      0 127.0.0.1:9999          0.0.0.0:*               LISTEN      10148/java

Agora vamos criar um host com a interface JMX 127.0.0.1:9999 no Zabbix.

![](../../../../../assets/en/manual/config/items/itemtypes/jmx_jboss_example.png){width="600"}

Como sabemos que esta versão do JBoss usa o protocolo JBoss Remoting em vez do RMI, podemos atualizar em massa o parâmetro endpoint JMX para os items em nosso template JMX da seguinte forma:

    service:jmx:remoting-jmx://{HOST.CONN}:{HOST.PORT}

![](../../../../../assets/en/manual/config/items/itemtypes/jmx_jboss_example_b.png)

Vamos atualizar o cache de configuração:

    /usr/local/sbin/zabbix_server -R config_cache_reload

Observe que você pode encontrar um erro inicialmente.

![](../../../../../assets/en/manual/config/items/itemtypes/jmx_jboss_example4.png){width="600"}

"Unsupported protocol: remoting-jmx" significa que o Java gateway não sabe como trabalhar com o protocolo especificado. Isso pode ser corrigido criando um arquivo `~/needed_modules.txt` com o seguinte conteúdo:

    jboss-as-remoting
    jboss-logging
    jboss-logmanager
    jboss-marshalling
    jboss-remoting
    jboss-sasl
    jcl-over-slf4j
    jul-to-slf4j-stub
    log4j-jboss-logmanager
    remoting-jmx
    slf4j-api
    xnio-api
    xnio-nio

e então executando o comando:

    for i in $(cat ~/needed_modules.txt); do find /opt/jboss-eap-6.4 -iname "${i}*.jar" -exec cp '{}' /usr/local/sbin/zabbix_java/lib/ \; ; done

Assim, o Java gateway terá todos os módulos necessários para trabalhar com jmx-remoting. O que resta é reiniciar o Java gateway, aguardar um pouco e, se você fez tudo certo, verá que os dados de monitoramento JMX começam a chegar no Zabbix (veja também: [Últimos dados](/manual/web_interface/frontend_sections/monitoring/latest_data)).

[comment]: # ({/f719c9d8-ffdec0f9})
