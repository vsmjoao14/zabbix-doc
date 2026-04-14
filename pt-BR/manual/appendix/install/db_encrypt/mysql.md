[comment]: # ({f745f323-f745f323})
# 1 Configuração de criptografia do MySQL

[comment]: # ({/f745f323-f745f323})

[comment]: # ({93731ed5-f87c5964})
### Visão geral

Esta seção fornece vários exemplos de configuração de criptografia para CentOS 8.2 e MySQL 8.0.30 e pode ser usada como um guia rápido para criptografar a conexão com o banco de dados.

::: noteimportant
Se o host do MySQL estiver definido como localhost, as opções de criptografia não estarão disponíveis. Neste caso, uma conexão entre o frontend do Zabbix e o banco de dados usa um arquivo de soquete (no Unix) ou memória compartilhada (no Windows) e não pode ser criptografada.
:::

::: noteclassic
A lista de combinações de criptografia não se limita às listadas nesta página. Existem muitas outras combinações disponíveis.
:::

[comment]: # ({/93731ed5-f87c5964})

[comment]: # ({30b5ee7b-30b5ee7b})
### Pré-requisitos

Instale o banco de dados MySQL a partir do [repositório
oficial](https://dev.mysql.com/downloads/repo/yum/).

Consulte a [documentação do
MySQL](https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/)
para obter detalhes sobre como usar o repositório do MySQL.

O servidor MySQL está pronto para aceitar conexões seguras usando um certificado autoassinado.

Para ver quais usuários estão usando uma conexão criptografada, execute a seguinte consulta (Performance Schema deve estar ativado):

    mysql> SELECT sbt.variable_value AS tls_version, t2.variable_value AS cipher, processlist_user AS user, processlist_host AS host 
            FROM performance_schema.status_by_thread  AS sbt
            JOIN performance_schema.threads AS t ON t.thread_id = sbt.thread_id
            JOIN performance_schema.status_by_thread AS t2 ON t2.thread_id = t.thread_id
            WHERE sbt.variable_name = 'Ssl_version' and t2.variable_name = 'Ssl_cipher'
            ORDER BY tls_version;

[comment]: # ({/30b5ee7b-30b5ee7b})

[comment]: # ({7b44fd81-fda36821})
### Criptografia apenas de transporte

[comment]: # ({/7b44fd81-fda36821})

[comment]: # ({e042f1eb-9ebeae19})
#### Configuração do MySQL

Versões modernas do banco de dados já estão prontas para uso no modo de
[criptografia](/manual/appendix/install/db_encrypt#terminology) `required`.
Um certificado do lado do servidor será criado após a configuração e inicialização.

Crie usuários e funções para os principais componentes:

::: noteimportant
Para versões do MySQL 8.4+, `caching_sha2_password` deve ser usado em vez de `mysql_native_password`.
:::

```mysql
mysql> CREATE USER   
 'zbx_srv'@'%' IDENTIFIED WITH mysql_native_password BY '<strong_password>',   
 'zbx_web'@'%' IDENTIFIED WITH mysql_native_password BY '<strong_password>'
 REQUIRE SSL   
 PASSWORD HISTORY 5; 

mysql> CREATE ROLE 'zbx_srv_role', 'zbx_web_role'; 

mysql> GRANT SELECT, UPDATE, DELETE, INSERT, CREATE, DROP, ALTER, INDEX, REFERENCES ON zabbix.* TO 'zbx_srv_role'; 
mysql> GRANT SELECT, UPDATE, DELETE, INSERT ON zabbix.* TO 'zbx_web_role'; 

mysql> GRANT 'zbx_srv_role' TO 'zbx_srv'@'%'; 
mysql> GRANT 'zbx_web_role' TO 'zbx_web'@'%'; 

mysql> SET DEFAULT ROLE 'zbx_srv_role' TO 'zbx_srv'@'%'; 
mysql> SET DEFAULT ROLE 'zbx_web_role' TO 'zbx_web'@'%';
```

Observe que o protocolo X.509 não é usado para verificar a identidade, mas o
usuário está configurado para usar apenas conexões criptografadas. Consulte a
[documentação do MySQL](https://dev.mysql.com/doc/refman/8.0/en/create-user.html#create-user-tls)
para mais detalhes sobre a configuração de usuários.

Execute para verificar a conexão (a conexão via socket não pode ser usada para testar conexões seguras):

    mysql -u zbx_srv -p -h 10.211.55.9 --ssl-mode=REQUIRED 

Verifique o status atual e as suítes de criptografia disponíveis:

    mysql> status
    --------------
    mysql Ver 8.0.21 for Linux on x86_64 (MySQL Community Server - GPL)

    Connection id: 62
    Current database:
    Current user: zbx_srv@bfdb.local
    SSL: Cipher in use is TLS_AES_256_GCM_SHA384


    mysql> SHOW SESSION STATUS LIKE 'Ssl_cipher_list'\G;
    *************************** 1. row ***************************
    Variable_name: Ssl_cipher_list
    Value: TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256:TLS_AES_128_CCM_SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:DHE-RSA-AES128-SHA256:DHE-DSS-AES128-SHA256:DHE-DSS-AES256-GCM-SHA384:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-DSS-AES128-SHA:DHE-RSA-AES128-SHA:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES256-SHA:CAMELLIA256-SHA:CAMELLIA128-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA
    1 row in set (0.00 sec)

    ERROR:
    No query specified

[comment]: # ({/e042f1eb-9ebeae19})

[comment]: # ({68afdcc8-68afdcc8})
#### Frontend

Para habilitar a criptografia apenas de transporte para conexões entre o frontend do Zabbix e o banco de dados:

-   Marque *Criptografia TLS do banco de dados*
-   Deixe *Verificar certificado do banco de dados* desmarcado

![](../../../../../assets/en/manual/appendix/install/encrypt_db_transport.png){width="600"}

[comment]: # ({/68afdcc8-68afdcc8})

[comment]: # ({99c0e65b-99c0e65b})
#### Server

Para habilitar a criptografia apenas para transporte nas conexões entre o server e o banco de dados, configure */etc/zabbix/zabbix\_server.conf*:

    ...
    DBHost=10.211.55.9
    DBName=zabbix
    DBUser=zbx_srv
    DBPassword=<strong_password>
    DBTLSConnect=required
    ...

[comment]: # ({/99c0e65b-99c0e65b})

[comment]: # ({baccf022-82e1ed59})
### Criptografia com verificação de autoridade certificadora

Copie o CA do MySQL necessário para o servidor frontend do Zabbix, atribua as permissões adequadas para permitir que o servidor web leia este arquivo.

::: noteclassic
 Este modo não funciona no SLES 12 e RHEL 7 devido a
bibliotecas MySQL antigas. 
:::

[comment]: # ({/baccf022-82e1ed59})

[comment]: # ({f7df2e5a-9776435f})
#### Frontend

Para habilitar a criptografia com verificação de certificado para conexões
entre o frontend do Zabbix e o banco de dados:

-   Marque *Criptografia TLS do banco de dados* e *Verificar certificado do banco de dados*
-   Especifique o caminho para o arquivo CA TLS do banco de dados

![](../../../../../assets/en/manual/appendix/install/encrypt_db_verify_ca.png){width="600"}

Alternativamente, isso pode ser definido em */etc/zabbix/web/zabbix.conf.php*:

    ...
    $DB['ENCRYPTION'] = true;
    $DB['KEY_FILE'] = '';
    $DB['CERT_FILE'] = '';
    $DB['CA_FILE'] = '/etc/ssl/mysql/ca.pem';
    $DB['VERIFY_HOST'] = false;
    $DB['CIPHER_LIST'] = '';
    ...

Solucione problemas usando a ferramenta de linha de comando para verificar se a conexão é
possível para o usuário necessário:

    mysql -u zbx_web -p -h 10.211.55.9 --ssl-mode=REQUIRED --ssl-ca=/var/lib/mysql/ca.pem

[comment]: # ({/f7df2e5a-9776435f})

[comment]: # ({a7a54f92-a7a54f92})
#### Server

Para habilitar a criptografia com verificação de certificado para conexões
entre o Zabbix server e o banco de dados, configure
*/etc/zabbix/zabbix\_server.conf*:

    ...
    DBHost=10.211.55.9
    DBName=zabbix
    DBUser=zbx_srv
    DBPassword=<strong_password>
    DBTLSConnect=verify_ca
    DBTLSCAFile=/etc/ssl/mysql/ca.pem
    ...

[comment]: # ({/a7a54f92-a7a54f92})

[comment]: # ({edf12bed-fa5d4760})
### Criptografia com verificação completa

[comment]: # ({/edf12bed-fa5d4760})

[comment]: # ({5370b6de-22fb0ddd})
#### Configuração do MySQL

Defina a opção de configuração do servidor MySQL CE
(*/etc/my.cnf.d/server-tls.cnf*) para:

    [mysqld]
    ...
    # neste exemplo, as chaves estão localizadas no diretório datadir do MySQL CE
    ssl_ca=ca.pem
    ssl_cert=server-cert.pem
    ssl_key=server-key.pem

    require_secure_transport=ON
    tls_version=TLSv1.3
    ...

As chaves para o servidor MySQL CE e o cliente (frontend do Zabbix) devem ser
criadas manualmente de acordo com a documentação do MySQL CE: [Criando certificados e chaves SSL e RSA usando o
MySQL](https://dev.mysql.com/doc/refman/8.0/en/creating-ssl-rsa-files-using-mysql.html) ou
[Criando certificados e chaves SSL usando o
openssl](https://dev.mysql.com/doc/refman/5.7/en/creating-ssl-files-using-openssl.html)

::: noteimportant
 O certificado do servidor MySQL deve conter o
campo Common Name definido para o nome FQDN, pois o frontend do Zabbix usará o
nome DNS para se comunicar com o banco de dados ou o endereço IP do host do banco de dados.
:::

Crie o usuário MySQL:

::: noteimportant
Para versões do MySQL 8.4+, `caching_sha2_password` deve ser usado em vez de `mysql_native_password`.
:::

```mysql
mysql> CREATE USER
  'zbx_srv'@'%' IDENTIFIED WITH mysql_native_password BY '<strong_password>',
  'zbx_web'@'%' IDENTIFIED WITH mysql_native_password BY '<strong_password>'
  REQUIRE X509
  PASSWORD HISTORY 5;
```

Verifique se é possível fazer login com esse usuário:

    mysql -u zbx_web -p -h 10.211.55.9 --ssl-mode=VERIFY_IDENTITY --ssl-ca=/var/lib/mysql/ca.pem --ssl-cert=/var/lib/mysql/client-cert.pem --ssl-key=/var/lib/mysql/client-key.pem

[comment]: # ({/5370b6de-22fb0ddd})

[comment]: # ({86a97b70-2f3a5c57})
#### Frontend

Para habilitar a criptografia com verificação completa para conexões entre o frontend do Zabbix e o banco de dados:

-   Marque *Database TLS encryption* e *Verify database certificate*
-   Especifique o caminho para *Database TLS key file*
-   Especifique o caminho para *Database TLS CA file*
-   Especifique o caminho para *Database TLS certificate file*

Observe que *Database host verification* está marcada e desabilitada - esta etapa não pode ser ignorada para MySQL.

::: notewarning
 Se o campo *Database TLS cipher list* for deixado em branco, os cifradores comuns permitidos tanto pelo frontend (cliente) quanto pelo servidor serão habilitados.
 Alternativamente, os cifradores podem ser definidos explicitamente, em conformidade com os
 [requisitos de configuração de cifradores](https://dev.mysql.com/doc/refman/8.0/en/encrypted-connection-protocols-ciphers.html#encrypted-connection-cipher-configuration).
:::

![](../../../../../assets/en/manual/appendix/install/encrypt_db_verify_full1.png){width=600}

Alternativamente, isso pode ser definido em */etc/zabbix/web/zabbix.conf.php*:

    ...
    // Usado para conexão TLS com lista de cifradores estritamente definida.
    $DB['ENCRYPTION'] = true;
    $DB['KEY_FILE'] = '/etc/ssl/mysql/client-key.pem';
    $DB['CERT_FILE'] = '/etc/ssl/mysql/client-cert.pem';
    $DB['CA_FILE'] = '/etc/ssl/mysql/ca.pem';
    $DB['VERIFY_HOST'] = true;
    $DB['CIPHER_LIST'] = 'TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256:TLS_AES_128_CCM_SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-GC';
    ...
    // ou
    ...
    // Usado para conexão TLS sem lista de cifradores definida - selecionada pelo servidor MySQL
    $DB['ENCRYPTION'] = true;
    $DB['KEY_FILE'] = '/etc/ssl/mysql/client-key.pem';
    $DB['CERT_FILE'] = '/etc/ssl/mysql/client-cert.pem';
    $DB['CA_FILE'] = '/etc/ssl/mysql/ca.pem';
    $DB['VERIFY_HOST'] = true;
    $DB['CIPHER_LIST'] = '';
    ...

[comment]: # ({/86a97b70-2f3a5c57})

[comment]: # ({c0090000-c0090000})
#### Server

Para habilitar a criptografia com verificação completa para conexões entre
o Zabbix server e o banco de dados, configure
*/etc/zabbix/zabbix\_server.conf*:

    ...
    DBHost=10.211.55.9
    DBName=zabbix
    DBUser=zbx_srv
    DBPassword=<strong_password>
    DBTLSConnect=verify_full
    DBTLSCAFile=/etc/ssl/mysql/ca.pem
    DBTLSCertFile=/etc/ssl/mysql/client-cert.pem
    DBTLSKeyFile=/etc/ssl/mysql/client-key.pem
    ...

[comment]: # ({/c0090000-c0090000})
