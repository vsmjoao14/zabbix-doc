[comment]: # ({e62e1497-e62e1497})
# 5 Instalação a partir de containers

[comment]: # ({/e62e1497-e62e1497})

[comment]: # ({169e95fb-a3ac452e})
### Visão geral

Esta seção descreve como implantar o Zabbix com [Docker](#docker) ou [Docker Compose](#docker-compose).

O Zabbix fornece oficialmente:

- Imagens Docker separadas para cada componente do Zabbix para serem executadas como containers portáteis e autossuficientes.
- Arquivos Compose para definir e executar componentes Zabbix de múltiplos containers no Docker.

::: noteimportant
Desde o Zabbix 6.0, triggers determinísticos precisam ser criados durante a instalação.
Se o log binário estiver habilitado para MySQL/MariaDB, isso requer privilégios de superusuário ou a configuração da variável/parâmetro de configuração *log_bin_trust_function_creators = 1*.
Veja [Scripts de criação de banco de dados](/manual/appendix/install/db_scripts#mysqlmariadb) para instruções de como definir a variável.<br>
Observe que, se executar a partir de um console, a variável será definida apenas temporariamente e será descartada quando o Docker for reiniciado.
Neste caso, mantenha seu serviço SQL em execução, pare apenas o serviço zabbix-server executando 'docker compose down zabbix-server' e depois 'docker compose up -d zabbix-server'.<br>
Alternativamente, você pode definir esta variável no arquivo de configuração.
:::

[comment]: # ({/169e95fb-a3ac452e})

[comment]: # ({e7981adf-fba82ded})
#### Arquivos de origem

Os arquivos de origem do Docker estão armazenados no [repositório oficial](https://github.com/zabbix/zabbix-docker) do Zabbix no GitHub, onde você pode acompanhar as últimas alterações nos arquivos ou fazer um fork do projeto para criar suas próprias imagens.

[comment]: # ({/e7981adf-fba82ded})

[comment]: # ({751553ac-f9acea87})
### Docker

O Zabbix fornece imagens baseadas em uma variedade de imagens de sistemas operacionais.
Para obter a lista de imagens de sistemas operacionais base suportadas para um componente específico do Zabbix, consulte a descrição do componente no [Docker Hub](https://hub.docker.com/u/zabbix).
Todas as imagens do Zabbix são configuradas para reconstruir as imagens mais recentes se as imagens base forem atualizadas.

#### Instalação

Para obter a imagem do componente Zabbix, execute:

```bash
docker pull zabbix/zabbix-server-mysql
```

Substitua `zabbix/zabbix-server-mysql` pelo nome do repositório docker necessário.

Este comando irá baixar a versão estável mais recente do componente Zabbix baseada no sistema operacional Alpine Linux.
Você pode adicionar [tags](#tags) ao nome do repositório para obter uma imagem baseada em outro sistema operacional ou de uma versão principal ou secundária específica do Zabbix.

Os seguintes repositórios estão disponíveis no Docker Hub:

|Componente|<|Repositório Docker|
|-|---------|----------|
|*Zabbix agent*|<|[zabbix/zabbix-agent](https://hub.docker.com/r/zabbix/zabbix-agent/)|
|*Zabbix server*|<|<|
| |com suporte a MySQL |[zabbix/zabbix-server-mysql](https://hub.docker.com/r/zabbix/zabbix-server-mysql/)|
|^|com suporte a PostgreSQL |[zabbix/zabbix-server-pgsql](https://hub.docker.com/r/zabbix/zabbix-server-pgsql/)|
|*Zabbix web interface* |<|<|
| |baseado no servidor web Apache2 com suporte a MySQL|[zabbix/zabbix-web-apache-mysql](https://hub.docker.com/r/zabbix/zabbix-web-apache-mysql/)|
|^|baseado no servidor web Apache2 com suporte a PostgreSQL|[zabbix/zabbix-web-apache-pgsql](https://hub.docker.com/r/zabbix/zabbix-web-apache-pgsql/)|
|^|baseado no servidor web Nginx com suporte a MySQL |[zabbix/zabbix-web-nginx-mysql](https://hub.docker.com/r/zabbix/zabbix-web-nginx-mysql/)|
|^|baseado no servidor web Nginx com suporte a PostgreSQL |[zabbix/zabbix-web-nginx-pgsql](https://hub.docker.com/r/zabbix/zabbix-web-nginx-pgsql/)|
|*Zabbix proxy* |<|<|
| |com suporte a SQLite3 |[zabbix/zabbix-proxy-sqlite3](https://hub.docker.com/r/zabbix/zabbix-proxy-sqlite3/)|
|^|com suporte a MySQL |[zabbix/zabbix-proxy-mysql](https://hub.docker.com/r/zabbix/zabbix-proxy-mysql/)|
|*Zabbix Java gateway* |<|[zabbix/zabbix-java-gateway](https://hub.docker.com/r/zabbix/zabbix-java-gateway/)|

::: noteclassic
O suporte a SNMP trap é fornecido em um repositório separado [zabbix/zabbix-snmptraps](https://hub.docker.com/r/zabbix/zabbix-snmptraps/).
Ele pode ser vinculado ao Zabbix server e ao Zabbix proxy.
:::

[comment]: # ({/751553ac-f9acea87})

[comment]: # ({ac9cb81a-e498c2aa})
#### Tags

As imagens oficiais dos componentes Zabbix podem conter as seguintes tags:

|Tag|Descrição|Exemplo|
|--|----------|----|
|latest            | A versão estável mais recente de um componente Zabbix baseada na imagem Alpine Linux. |zabbix-agent:latest |
|<OS>-trunk | O build noturno mais recente da versão Zabbix que está sendo desenvolvida atualmente em um sistema operacional específico. <br> <br> **<OS>** - o sistema operacional base. Valores suportados: <br> *alpine* - Alpine Linux; <br> *ltsc2019* -  Windows 10 LTSC 2019 (apenas agent); <br> *ol* - Oracle Linux; <br> *ltsc2022* - Windows 11 LTSC 2022 (apenas agent); <br> *ubuntu* - Ubuntu  |zabbix-agent:ubuntu-trunk |
|<OS>-latest     | A versão estável mais recente de um componente Zabbix em um sistema operacional específico. <br> <br> **<OS>** - o sistema operacional base. Valores suportados:  <br> *alpine* - Alpine Linux; <br> *ltsc2019* -  Windows 10 LTSC 2019 (apenas agent); <br> *ol* - Oracle Linux; <br> *ltsc2022* - Windows 11 LTSC 2022 (apenas agent); <br> *ubuntu* - Ubuntu|zabbix-agent:ol-latest |
|<OS>-X.X-latest |A versão menor mais recente de um componente Zabbix de uma versão principal e sistema operacional específicos. <br> <br> **<OS>** - o sistema operacional base. Valores suportados:  <br> *alpine* - Alpine Linux;  <br> *ltsc2019* -  Windows 10 LTSC 2019 (apenas agent); <br> *ol* - Oracle Linux; <br> *ltsc2022* - Windows 11 LTSC 2022 (apenas agent); <br> *ubuntu* - Ubuntu<br><br>**X.X** - a versão principal do Zabbix (ex.: *6.0*, *7.0*, *7.2*). |zabbix-agent:alpine-7.0-latest |
|<OS>-X.X.*      |A versão menor específica de um componente Zabbix de uma versão principal e sistema operacional específicos. <br> <br> **<OS>** - o sistema operacional base. Valores suportados:  <br> *alpine* - Alpine Linux;  <br> *ltsc2019* -  Windows 10 LTSC 2019 (apenas agent); <br> *ol* - Oracle Linux; <br> *ltsc2022* - Windows 11 LTSC 2022 (apenas agent); <br> *ubuntu* - Ubuntu<br><br>**X.X** - a versão principal do Zabbix (ex.: *6.0*, *7.0*, *7.2*). <br><br> **\*** - a versão menor do Zabbix  |zabbix-agent:alpine-7.0.1|

[comment]: # ({/ac9cb81a-e498c2aa})

[comment]: # ({1865f465-0b4b68c7})
#### Configuração inicial

Após baixar as imagens, inicie os containers executando o comando `docker run` seguido de argumentos adicionais para especificar as [variáveis de ambiente](#environment-variables) e/ou [pontos de montagem](#volumes) necessários.
Alguns [exemplos de configuração](#examples) são fornecidos abaixo.

:::noteimportant
O Zabbix não deve ser executado como PID1/como um processo init em containers nas versões 7.0.0-7.0.2 do Zabbix.
:::

::: noteclassic
Para habilitar a comunicação entre os componentes do Zabbix, algumas portas, como 10051/TCP para o Zabbix server (trapper), 10050/TCP para o Zabbix agent, 162/UDP para traps SNMP e 80/TCP para a interface web do Zabbix, serão expostas para a máquina host.
A lista completa das portas padrão usadas pelos componentes do Zabbix está disponível na página de [Requisitos](/manual/installation/requirements#default-port-numbers).
Para o Zabbix server e agent, a porta padrão pode ser alterada definindo a variável de ambiente ZBX_LISTENPORT [environment variable](#environment-variables).
:::

[comment]: # ({/1865f465-0b4b68c7})

[comment]: # ({02d221af-de9f41d4})
##### Variáveis de ambiente

Todas as imagens dos componentes do Zabbix fornecem variáveis de ambiente para controlar a configuração.
As variáveis de ambiente suportadas estão listadas no [repositório do componente](#installation).

Essas variáveis de ambiente são opções dos arquivos de configuração do Zabbix, mas com um método de nomenclatura diferente.
Por exemplo, `ZBX_LOGSLOWQUERIES` é igual a `LogSlowQueries` dos arquivos de configuração do Zabbix [server](/manual/appendix/config/zabbix_server#logslowqueries) ou do Zabbix [proxy](/manual/appendix/config/zabbix_proxy#logslowqueries).

::: noteimportant
Algumas opções de configuração (por exemplo, `PIDFile` e `LogType`) não podem ser alteradas.
:::

As seguintes variáveis de ambiente são específicas para componentes Docker e não existem nos arquivos de configuração do Zabbix:

|Variável|Componentes|Valor padrão|Descrição|
|--|--|--|------|
|`DB_SERVER_HOST`|Server<br>Proxy<br>Web interface|`mysql-server` para MYSQL <br> `postgres-server` para PostgreSQL | IP ou nome DNS do servidor MySQL ou PostgreSQL.|
|`DB_SERVER_PORT`|Server<br>Proxy<br>Web interface|`3306` para MYSQL <br> `5432` para PostgreSQL |Porta do servidor MySQL ou PostgreSQL.|
|`MYSQL_USER`|Server<br>Proxy<br>Web-interface| `zabbix` |  Usuário do banco de dados MySQL.|
|`MYSQL_PASSWORD`|Server<br>Proxy<br>Web interface|`zabbix` |Senha do banco de dados MySQL.|
|`MYSQL_DATABASE`|Server<br>Proxy<br>Web interface|`zabbix` para Zabbix server <br> `zabbix_proxy` para Zabbix proxy |Nome do banco de dados Zabbix.|
|`POSTGRES_USER`|Server<br>Web interface|`zabbix` |Usuário do banco de dados PostgreSQL.|
|`POSTGRES_PASSWORD`|Server<br>Web interface|`zabbix` |Senha do banco de dados PostgreSQL.|
|`POSTGRES_DB`|Server<br>Web interface|`zabbix` para Zabbix server <br> `zabbix_proxy` para Zabbix proxy |Nome do banco de dados Zabbix.|
|`PHP_TZ`|Web-interface|`Europe/Riga`|Fuso horário no formato PHP. A lista completa de fusos horários suportados está disponível em [php.net](http://php.net/manual/en/timezones.php).|
|`ZBX_SERVER_NAME`|Web interface|`Zabbix Docker`|Nome da instalação do Zabbix visível abaixo do logotipo do Zabbix no menu vertical da interface web.|
|`ZBX_JAVAGATEWAY_ENABLE`|Server<br>Proxy|`false`|Habilita a comunicação com o Zabbix Java gateway para coletar verificações relacionadas ao Java.|
|`ZBX_ENABLE_SNMP_TRAPS`|Server<br>Proxy|`false` |Habilita o recurso de SNMP trap. Requer uma instância **zabbix-snmptraps** e o volume compartilhado */var/lib/zabbix/snmptraps* para o Zabbix server ou Zabbix proxy.|

[comment]: # ({/02d221af-de9f41d4})

[comment]: # ({82ccce46-7d10f7dc})
##### Volumes

As imagens permitem montar volumes usando os seguintes pontos de montagem:

|Volume|<|Descrição|
|-|---------|----------------------------------------------|
|**Zabbix agent**|<|<|
| |*/etc/zabbix/zabbix\_agentd.d*|O volume permite incluir arquivos *\*.conf* e estender o Zabbix agent usando o recurso `UserParameter`|
|^|*/var/lib/zabbix/modules*|O volume permite carregar módulos adicionais e estender o Zabbix agent usando o recurso [LoadModule](/manual/extensions/loadablemodules)|
|^|*/var/lib/zabbix/enc*|O volume é usado para armazenar arquivos relacionados a TLS. Os nomes desses arquivos são especificados usando as variáveis de ambiente `ZBX_TLSCAFILE`, `ZBX_TLSCRLFILE`, `ZBX_TLSKEY_FILE` e `ZBX_TLSPSKFILE`|
|**Zabbix server**|<|<|
| |*/usr/lib/zabbix/alertscripts*|O volume é usado para scripts de alerta personalizados. É o parâmetro `AlertScriptsPath` em [zabbix\_server.conf](/manual/appendix/config/zabbix_server)|
|^|*/usr/lib/zabbix/externalscripts*|O volume é usado por [external checks](/manual/config/items/itemtypes/external). É o parâmetro `ExternalScripts` em [zabbix\_server.conf](/manual/appendix/config/zabbix_server)|
|^|*/var/lib/zabbix/modules*|O volume permite carregar módulos adicionais e estender o Zabbix server usando o recurso [LoadModule](/manual/extensions/loadablemodules)|
|^|*/var/lib/zabbix/enc*|O volume é usado para armazenar arquivos relacionados a TLS. Os nomes desses arquivos são especificados usando as variáveis de ambiente `ZBX_TLSCAFILE`, `ZBX_TLSCRLFILE`, `ZBX_TLSKEY_FILE` e `ZBX_TLSPSKFILE`|
|^|*/var/lib/zabbix/ssl/certs*|O volume é usado como local dos arquivos de certificado de cliente SSL para autenticação de cliente. É o parâmetro `SSLCertLocation` em zabbix\_server.conf|
|^|*/var/lib/zabbix/ssl/keys*|O volume é usado como local dos arquivos de chave privada SSL para autenticação de cliente. É o parâmetro `SSLKeyLocation` em [zabbix\_server.conf](/manual/appendix/config/zabbix_server)|
|^|*/var/lib/zabbix/ssl/ssl\_ca*|O volume é usado como local dos arquivos da autoridade certificadora (CA) para verificação do certificado do servidor SSL. É o parâmetro `SSLCALocation` em [zabbix\_server.conf](/manual/appendix/config/zabbix_server)|
|^|*/var/lib/zabbix/snmptraps*|O volume é usado como local do arquivo snmptraps.log. Ele pode ser compartilhado pelo container zabbix-snmptraps e herdado usando a opção volumes\_from do Docker ao criar uma nova instância do Zabbix server. O recurso de processamento de SNMP trap pode ser habilitado usando o volume compartilhado e alterando a variável de ambiente `ZBX_ENABLE_SNMP_TRAPS` para 'true'|
|^|*/var/lib/zabbix/mibs*|O volume permite adicionar novos arquivos MIB. Não suporta subdiretórios, todas as MIBs devem ser colocadas em `/var/lib/zabbix/mibs`|
|**Zabbix proxy**|<|<|
| |*/usr/lib/zabbix/externalscripts*|O volume é usado por [external checks](/manual/config/items/itemtypes/external). É o parâmetro `ExternalScripts` em [zabbix\_proxy.conf](/manual/appendix/config/zabbix_proxy)|
|^|*/var/lib/zabbix/db_data/*| O volume permite armazenar arquivos de banco de dados em dispositivos externos. Suportado apenas para Zabbix proxy com SQLite3|
|^|*/var/lib/zabbix/modules*|O volume permite carregar módulos adicionais e estender o Zabbix server usando o recurso [LoadModule](/manual/extensions/loadablemodules)|
|^|*/var/lib/zabbix/enc*|O volume é usado para armazenar arquivos relacionados a TLS. Os nomes desses arquivos são especificados usando as variáveis de ambiente `ZBX_TLSCAFILE`, `ZBX_TLSCRLFILE`, `ZBX_TLSKEY_FILE` e `ZBX_TLSPSKFILE`|
|^|*/var/lib/zabbix/ssl/certs*|O volume é usado como local dos arquivos de certificado de cliente SSL para autenticação de cliente. É o parâmetro `SSLCertLocation` em [zabbix\_proxy.conf](/manual/appendix/config/zabbix_proxy)|
|^|*/var/lib/zabbix/ssl/keys*|O volume é usado como local dos arquivos de chave privada SSL para autenticação de cliente. É o parâmetro `SSLKeyLocation` em [zabbix\_proxy.conf](/manual/appendix/config/zabbix_proxy)|
|^|*/var/lib/zabbix/ssl/ssl\_ca*|O volume é usado como local dos arquivos da autoridade certificadora (CA) para verificação do certificado do servidor SSL. É o parâmetro `SSLCALocation` em [zabbix\_proxy.conf](/manual/appendix/config/zabbix_proxy)|
|^|*/var/lib/zabbix/snmptraps*|O volume é usado como local do arquivo snmptraps.log. Ele pode ser compartilhado pelo container zabbix-snmptraps e herdado usando a opção volumes\_from do Docker ao criar uma nova instância do Zabbix server. O recurso de processamento de SNMP trap pode ser habilitado usando o volume compartilhado e alterando a variável de ambiente `ZBX_ENABLE_SNMP_TRAPS` para 'true'|
|^|*/var/lib/zabbix/mibs*|O volume permite adicionar novos arquivos MIB. Não suporta subdiretórios, todas as MIBs devem ser colocadas em `/var/lib/zabbix/mibs`|
|**Zabbix web interface based on Apache2 web server**|<|<|
| |*/etc/ssl/apache2*|O volume permite habilitar HTTPS para a interface web do Zabbix. O volume deve conter os dois arquivos `ssl.crt` e `ssl.key` preparados para conexões SSL do Apache2|
|**Zabbix web interface based on Nginx web server**|<|<|
| |*/etc/ssl/nginx*|O volume permite habilitar HTTPS para a interface web do Zabbix. O volume deve conter os dois arquivos `ssl.crt`, `ssl.key` e o arquivo `dhparam.pem` preparados para conexões SSL do Nginx|
|**Zabbix snmptraps**|<|<|
| |*/var/lib/zabbix/snmptraps*|O volume contém o arquivo de log `snmptraps.log` nomeado com os SNMP traps recebidos|
|^|*/var/lib/zabbix/mibs*|O volume permite adicionar novos arquivos MIB. Não suporta subdiretórios, todas as MIBs devem ser colocadas em `/var/lib/zabbix/mibs`|

Para informações adicionais, consulte os repositórios oficiais do Zabbix no Docker Hub.

[comment]: # ({/82ccce46-7d10f7dc})

[comment]: # ({c2f0ff4f-492bd3ba})
##### Exemplos

**Exemplo 1**

O exemplo demonstra como executar o Zabbix server com suporte ao banco de dados MySQL, interface web do Zabbix baseada no servidor web Nginx e Zabbix Java gateway.

1\. Crie uma rede dedicada para os containers dos componentes do Zabbix:

```bash
docker network create --subnet 172.20.0.0/16 --ip-range 172.20.240.0/20 zabbix-net
```

2\. Inicie uma instância vazia do MySQL server:

::: noteimportant
Para versões do MySQL 8.4+, `caching_sha2_password` deve ser usado em vez de `mysql_native_password`.
:::

```bash
docker run --name mysql-server -t \
      -e MYSQL_DATABASE="zabbix" \
      -e MYSQL_USER="zabbix" \
      -e MYSQL_PASSWORD="zabbix_pwd" \
      -e MYSQL_ROOT_PASSWORD="root_pwd" \
      --network=zabbix-net \
      --restart unless-stopped \
      -d mysql:8.0-oracle \
      --character-set-server=utf8 --collation-server=utf8_bin \
      --default-authentication-plugin=mysql_native_password
```

3\. Inicie a instância do Zabbix Java gateway:

```bash
docker run --name zabbix-java-gateway -t \
      --network=zabbix-net \
      --restart unless-stopped \
      -d zabbix/zabbix-java-gateway:alpine-7.0-latest
```

4\. Inicie a instância do Zabbix server e vincule a instância à instância do MySQL server criada:

```bash
docker run --name zabbix-server-mysql -t \
      -e DB_SERVER_HOST="mysql-server" \
      -e MYSQL_DATABASE="zabbix" \
      -e MYSQL_USER="zabbix" \
      -e MYSQL_PASSWORD="zabbix_pwd" \
      -e MYSQL_ROOT_PASSWORD="root_pwd" \
      -e ZBX_JAVAGATEWAY="zabbix-java-gateway" \
      --network=zabbix-net \
      -p 10051:10051 \
      --restart unless-stopped \
      -d zabbix/zabbix-server-mysql:alpine-7.0-latest
```

5\. Inicie a interface web do Zabbix e vincule a instância às instâncias do MySQL server e do Zabbix server criadas:

```bash
docker run --name zabbix-web-nginx-mysql -t \
      -e ZBX_SERVER_HOST="zabbix-server-mysql" \
      -e DB_SERVER_HOST="mysql-server" \
      -e MYSQL_DATABASE="zabbix" \
      -e MYSQL_USER="zabbix" \
      -e MYSQL_PASSWORD="zabbix_pwd" \
      -e MYSQL_ROOT_PASSWORD="root_pwd" \
      --network=zabbix-net \
      -p 80:8080 \
      --restart unless-stopped \
      -d zabbix/zabbix-web-nginx-mysql:alpine-7.0-latest
```

**Exemplo 2**

O exemplo demonstra como executar o Zabbix server com suporte ao banco de dados PostgreSQL, interface web do Zabbix baseada no servidor web Nginx e recurso de SNMP trap.

1\. Crie uma rede dedicada para os containers dos componentes do Zabbix:

```bash
docker network create --subnet 172.20.0.0/16 --ip-range 172.20.240.0/20 zabbix-net
```

2\. Inicie uma instância vazia do PostgreSQL server:

```bash
docker run --name postgres-server -t \
      -e POSTGRES_USER="zabbix" \
      -e POSTGRES_PASSWORD="zabbix_pwd" \
      -e POSTGRES_DB="zabbix" \
      --network=zabbix-net \
      --restart unless-stopped \
      -d postgres:latest
```

3\. Inicie a instância do Zabbix snmptraps:

```bash
docker run --name zabbix-snmptraps -t \
      -v /zbx_instance/snmptraps:/var/lib/zabbix/snmptraps:rw \
      --network=zabbix-net \
      -p 162:1162/udp \
      --restart unless-stopped \
      -d zabbix/zabbix-snmptraps:alpine-7.0-latest
```

4\. Inicie a instância do Zabbix server e vincule a instância à instância do PostgreSQL server criada:

```bash
docker run --name zabbix-server-pgsql -t \
      -e DB_SERVER_HOST="postgres-server" \
      -e POSTGRES_USER="zabbix" \
      -e POSTGRES_PASSWORD="zabbix_pwd" \
      -e POSTGRES_DB="zabbix" \
      -e ZBX_ENABLE_SNMP_TRAPS="true" \
      --network=zabbix-net \
      -p 10051:10051 \
      --volumes-from zabbix-snmptraps \
      --restart unless-stopped \
      -d zabbix/zabbix-server-pgsql:alpine-7.0-latest
```

5\. Inicie a interface web do Zabbix e vincule a instância às instâncias do PostgreSQL server e do Zabbix server criadas:

```bash
docker run --name zabbix-web-nginx-pgsql -t \
      -e ZBX_SERVER_HOST="zabbix-server-pgsql" \
      -e DB_SERVER_HOST="postgres-server" \
      -e POSTGRES_USER="zabbix" \
      -e POSTGRES_PASSWORD="zabbix_pwd" \
      -e POSTGRES_DB="zabbix" \
      --network=zabbix-net \
      -p 443:8443 \
      -p 80:8080 \
      -v /etc/ssl/nginx:/etc/ssl/nginx:ro \
      --restart unless-stopped \
      -d zabbix/zabbix-web-nginx-pgsql:alpine-7.0-latest
```

**Exemplo 3**

O exemplo demonstra como executar o Zabbix server com suporte ao banco de dados MySQL, interface web do Zabbix baseada no servidor web Nginx e Zabbix Java gateway usando `podman` no Red Hat 8.

1\. Crie um novo pod com o nome `zabbix` e portas expostas (interface web, Zabbix server trapper):

```bash
podman pod create --name zabbix -p 80:8080 -p 10051:10051
```

2\. (opcional) Inicie o container do Zabbix agent na localização do pod `zabbix`:

```bash
podman run --name zabbix-agent \
    -e ZBX_SERVER_HOST="127.0.0.1,localhost" \
    --restart=always \
    --pod=zabbix \
    -d registry.connect.redhat.com/zabbix/zabbix-agent-70:latest
```

3\. Crie o diretório `./mysql/` no host e inicie o Oracle MySQL server 8.0:

::: noteimportant
Para versões do MySQL 8.4+, `caching_sha2_password` deve ser usado em vez de `mysql_native_password`.
:::

```bash
podman run --name mysql-server -t \
      -e MYSQL_DATABASE="zabbix" \
      -e MYSQL_USER="zabbix" \
      -e MYSQL_PASSWORD="zabbix_pwd" \
      -e MYSQL_ROOT_PASSWORD="root_pwd" \
      -v ./mysql/:/var/lib/mysql/:Z \
      --restart=always \
      --pod=zabbix \
      -d mysql:8.0 \
      --character-set-server=utf8 --collation-server=utf8_bin \
      --default-authentication-plugin=mysql_native_password
```

4\. Inicie o container do Zabbix server:

```bash
podman run --name zabbix-server-mysql -t \
                  -e DB_SERVER_HOST="127.0.0.1" \
                  -e MYSQL_DATABASE="zabbix" \
                  -e MYSQL_USER="zabbix" \
                  -e MYSQL_PASSWORD="zabbix_pwd" \
                  -e MYSQL_ROOT_PASSWORD="root_pwd" \
                  -e ZBX_JAVAGATEWAY="127.0.0.1" \
                  --restart=always \
                  --pod=zabbix \
                  -d registry.connect.redhat.com/zabbix/zabbix-server-mysql-70
```

5\. Inicie o container do Zabbix Java Gateway:

```bash
podman run --name zabbix-java-gateway -t \
      --restart=always \
      --pod=zabbix \
      -d registry.connect.redhat.com/zabbix/zabbix-java-gateway-70
```

6\. Inicie o container da interface web do Zabbix:

```bash
podman run --name zabbix-web-mysql -t \
                  -e ZBX_SERVER_HOST="127.0.0.1" \
                  -e DB_SERVER_HOST="127.0.0.1" \
                  -e MYSQL_DATABASE="zabbix" \
                  -e MYSQL_USER="zabbix" \
                  -e MYSQL_PASSWORD="zabbix_pwd" \
                  -e MYSQL_ROOT_PASSWORD="root_pwd" \
                  --restart=always \
                  --pod=zabbix \
                  -d registry.connect.redhat.com/zabbix/zabbix-web-mysql-70
```

::: noteclassic
O pod `zabbix` expõe a porta 80/TCP (HTTP) para a máquina host a partir da porta 8080/TCP do container `zabbix-web-mysql`.
:::

[comment]: # ({/c2f0ff4f-492bd3ba})

[comment]: # ({f57c9798-c443c22e})
### Docker Compose
Como alternativa, o Zabbix pode ser instalado usando o plugin Docker Compose.
Os arquivos Compose para definir e executar componentes Zabbix multi-contêiner estão disponíveis no [repositório oficial do Zabbix Docker](https://github.com/zabbix/zabbix-docker) no GitHub.

::: noteimportant
Os arquivos compose oficiais do Zabbix suportam a versão 3 do Docker Compose.
:::

Esses arquivos compose são adicionados como exemplos; eles são sobrecarregados.
Por exemplo, eles contêm proxies com suporte tanto para MySQL quanto para SQLite3.

Para obter os arquivos Docker compose fornecidos pelo Zabbix, clone o repositório:

```bash
git clone https://github.com/zabbix/zabbix-docker.git
```

Altere para a versão necessária: 

```bash
git checkout 7.0
```

Configure os arquivos de configuração e crie e inicie os contêineres:

```bash
docker compose -f ./docker-compose_v3_alpine_mysql_latest.yaml up
```

Substitua `docker-compose_v3_alpine_mysql_latest.yaml` no comando acima pelo arquivo de configuração necessário.

As seguintes opções estão disponíveis:

|Nome do arquivo|Descrição|
|--|--------|
|`docker-compose_v3_alpine_mysql_latest.yaml`|O arquivo compose executa a versão mais recente dos componentes do Zabbix 7.0 no Alpine Linux com suporte ao banco de dados MySQL.|
|`docker-compose_v3_alpine_mysql_local.yaml`|O arquivo compose constrói localmente a versão mais recente do Zabbix 7.0 e executa os componentes do Zabbix no Alpine Linux com suporte ao banco de dados MySQL.|
|`docker-compose_v3_alpine_pgsql_latest.yaml`|O arquivo compose executa a versão mais recente dos componentes do Zabbix 7.0 no Alpine Linux com suporte ao banco de dados PostgreSQL.|
|`docker-compose_v3_alpine_pgsql_local.yaml`|O arquivo compose constrói localmente a versão mais recente do Zabbix 7.0 e executa os componentes do Zabbix no Alpine Linux com suporte ao banco de dados PostgreSQL.|
|`docker-compose_v3_ol_mysql_latest.yaml`|O arquivo compose executa a versão mais recente dos componentes do Zabbix 7.0 no Oracle Linux com suporte ao banco de dados MySQL.|
|`docker-compose_v3_ol_mysql_local.yaml`|O arquivo compose constrói localmente a versão mais recente do Zabbix 7.0 e executa os componentes do Zabbix no Oracle Linux com suporte ao banco de dados MySQL.|
|`docker-compose_v3_ol_pgsql_latest.yaml`|O arquivo compose executa a versão mais recente dos componentes do Zabbix 7.0 no Oracle Linux com suporte ao banco de dados PostgreSQL.|
|`docker-compose_v3_ol_pgsql_local.yaml`|O arquivo compose constrói localmente a versão mais recente do Zabbix 7.0 e executa os componentes do Zabbix no Oracle Linux com suporte ao banco de dados PostgreSQL.|
|`docker-compose_v3_ubuntu_mysql_latest.yaml`|O arquivo compose executa a versão mais recente dos componentes do Zabbix 7.0 no Ubuntu 20.04 com suporte ao banco de dados MySQL.|
|`docker-compose_v3_ubuntu_mysql_local.yaml`|O arquivo compose constrói localmente a versão mais recente do Zabbix 7.0 e executa os componentes do Zabbix no Ubuntu 20.04 com suporte ao banco de dados MySQL.|
|`docker-compose_v3_ubuntu_pgsql_latest.yaml`|O arquivo compose executa a versão mais recente dos componentes do Zabbix 7.0 no Ubuntu 20.04 com suporte ao banco de dados PostgreSQL.|
|`docker-compose_v3_ubuntu_pgsql_local.yaml`|O arquivo compose constrói localmente a versão mais recente do Zabbix 7.0 e executa os componentes do Zabbix no Ubuntu 20.04 com suporte ao banco de dados PostgreSQL.|

[comment]: # ({/f57c9798-c443c22e})

[comment]: # ({549510ed-52e39127})
#### Armazenamento

Os arquivos Compose são configurados para suportar armazenamento local em uma máquina host.
O Docker Compose criará um diretório `zbx_env` na pasta com o arquivo compose quando você executar os componentes do Zabbix usando o arquivo compose.
O diretório conterá a mesma estrutura descrita na seção [Volumes](#Volumes) e o diretório para armazenamento do banco de dados.

Também existem volumes no modo somente leitura para os arquivos `/etc/localtime` e `/etc/timezone`.

[comment]: # ({/549510ed-52e39127})

[comment]: # ({82c8e635-0be3c140})
#### Variáveis de ambiente

Os arquivos de variáveis têm a seguinte estrutura de nomenclatura: `.env_<tipo de componente>` e estão localizados no diretório *env_vars* [diretório](https://github.com/zabbix/zabbix-docker/tree/7.0/env_vars).
Veja [variáveis de ambiente](#environment-variables) para detalhes sobre a nomenclatura das variáveis e seleção disponível.

[comment]: # ({/82c8e635-0be3c140})

[comment]: # ({c7200fec-ad55959c})
#### Exemplos

**Exemplo 1**

```bash
git checkout 7.0
docker compose -f ./docker-compose_v3_alpine_mysql_latest.yaml up -d
```

O comando irá baixar as imagens mais recentes do Zabbix 7.0 para cada componente do Zabbix e executá-las em modo detach.

::: noteimportant
Não se esqueça de baixar os arquivos `.env_<tipo de componente>` do repositório oficial do Zabbix no github.com com os arquivos compose.
:::

**Exemplo 2**

```bash
git checkout 7.0
docker compose -f ./docker-compose_v3_ubuntu_mysql_local.yaml up -d
```

O comando irá baixar a imagem base Ubuntu 24.04 (noble), então irá construir os componentes do Zabbix 7.0 localmente e executá-los em modo detach.

[comment]: # ({/c7200fec-ad55959c})
