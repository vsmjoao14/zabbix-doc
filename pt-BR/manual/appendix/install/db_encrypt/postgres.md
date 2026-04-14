[comment]: # ({f65323a6-f65323a6})
# 2 Configuração de criptografia do PostgreSQL

[comment]: # ({/f65323a6-f65323a6})

[comment]: # ({63be0cfa-63be0cfa})
### Visão geral

Esta seção fornece vários exemplos de configuração de criptografia para
CentOS 8.2 e PostgreSQL 13.

::: noteclassic
 A conexão entre o frontend do Zabbix e o PostgreSQL não pode ser
criptografada (os parâmetros na interface gráfica estão desabilitados) se o valor do campo *Database host* começar com uma barra ou se o campo estiver vazio.
:::

[comment]: # ({/63be0cfa-63be0cfa})

[comment]: # ({5bd8b8ac-47df7706})
### Pré-requisitos

Instale o banco de dados PostgreSQL usando o [repositório
oficial](https://www.postgresql.org/download/linux/redhat/).

O PostgreSQL não está configurado para aceitar conexões TLS por padrão.
Siga as instruções da documentação do PostgreSQL para
[preparação de certificado com
postgresql.conf](https://www.postgresql.org/docs/13/ssl-tcp.html) e
também para [controle de acesso de
usuário](https://www.postgresql.org/docs/13/auth-pg-hba-conf.html)
através do ph\_hba.conf.

Por padrão, o socket do PostgreSQL está vinculado ao localhost, para
as conexões remotas de rede permitirem a escuta na interface de rede real.

As configurações do PostgreSQL para todos os
[modos](/manual/appendix/install/db_encrypt#terminology) podem ser assim:

**/var/lib/pgsql/13/data/postgresql.conf:**

    ...
    ssl = on
    ssl_ca_file = 'root.crt'
    ssl_cert_file = 'server.crt'
    ssl_key_file = 'server.key'
    ssl_ciphers = 'HIGH:MEDIUM:+3DES:!aNULL'
    ssl_prefer_server_ciphers = on
    ssl_min_protocol_version = 'TLSv1.3'
    ...

Para controle de acesso ajuste */var/lib/pgsql/13/data/pg\_hba.conf*:

    ...
    ### require
    hostssl all all 0.0.0.0/0 md5

    ### verify CA
    hostssl all all 0.0.0.0/0 md5 clientcert=verify-ca

    ### verify full
    hostssl all all 0.0.0.0/0 md5 clientcert=verify-full
    ...

[comment]: # ({/5bd8b8ac-47df7706})

[comment]: # ({7b44fd81-fda36821})
### Criptografia apenas de transporte

[comment]: # ({/7b44fd81-fda36821})

[comment]: # ({3c0e876a-3c0e876a})
#### Frontend

Para habilitar a criptografia apenas de transporte para conexões entre o frontend do Zabbix e o banco de dados:

-   Marque *Criptografia TLS do banco de dados*
-   Deixe *Verificar certificado do banco de dados* desmarcado

![](../../../../../assets/en/manual/appendix/install/encrypt_db_transport2.png){width="600"}

[comment]: # ({/3c0e876a-3c0e876a})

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

[comment]: # ({68301bc1-ef3e06b2})
### Criptografia com verificação de autoridade de certificação

[comment]: # ({/68301bc1-ef3e06b2})

[comment]: # ({ebbac498-e8c8dbd8})
#### Frontend

Para habilitar a criptografia com verificação de autoridade certificadora para
conexões entre o frontend do Zabbix e o banco de dados:

-   Marque *Criptografia TLS do banco de dados* e *Verificar certificado do banco de dados*
-   Especifique o caminho para o *Arquivo CA TLS do banco de dados*

![](../../../../../assets/en/manual/appendix/install/encrypt_db_verify_ca2.png){width="600"}

Alternativamente, isso pode ser definido em */etc/zabbix/web/zabbix.conf.php:*

    ...
    $DB['ENCRYPTION'] = true;
    $DB['KEY_FILE'] = '';
    $DB['CERT_FILE'] = '';
    $DB['CA_FILE'] = '/etc/ssl/pgsql/root.crt';
    $DB['VERIFY_HOST'] = false;
    $DB['CIPHER_LIST'] = '';
    ...

[comment]: # ({/ebbac498-e8c8dbd8})

[comment]: # ({bbddedec-bbddedec})
#### Server

Para habilitar a criptografia com verificação de certificado para conexões
entre o Zabbix server e o banco de dados, configure
*/etc/zabbix/zabbix\_server.conf:*

    ...
    DBHost=10.211.55.9
    DBName=zabbix
    DBUser=zbx_srv
    DBPassword=<strong_password>
    DBTLSConnect=verify_ca
    DBTLSCAFile=/etc/ssl/pgsql/root.crt
    ...

[comment]: # ({/bbddedec-bbddedec})

[comment]: # ({edf12bed-ef07b8a6})
### Criptografia com verificação completa

[comment]: # ({/edf12bed-ef07b8a6})

[comment]: # ({83615cf7-83615cf7})
#### Frontend

Para habilitar a criptografia com certificado e verificação de identidade do host do banco de dados para conexões entre o frontend do Zabbix e o banco de dados:

-   Marque *Criptografia TLS do banco de dados* e *Verificar certificado do banco de dados*
-   Especifique o caminho para o *Arquivo de chave TLS do banco de dados*
-   Especifique o caminho para o *Arquivo CA TLS do banco de dados*
-   Especifique o caminho para o *Arquivo de certificado TLS do banco de dados*
-   Marque *Verificação do host do banco de dados*

![](../../../../../assets/en/manual/appendix/install/encrypt_db_verify_full2.png){width="600"}

Alternativamente, isso pode ser definido em */etc/zabbix/web/zabbix.conf.php:*

    $DB['ENCRYPTION'] = true;
    $DB['KEY_FILE'] = '';
    $DB['CERT_FILE'] = '';
    $DB['CA_FILE'] = '/etc/ssl/pgsql/root.crt';
    $DB['VERIFY_HOST'] = true;
    $DB['CIPHER_LIST'] = '';
    ...

[comment]: # ({/83615cf7-83615cf7})

[comment]: # ({61b8c8f3-61b8c8f3})
#### Server

Para habilitar a criptografia com verificação de certificado e identidade do host do banco de dados para conexões entre o Zabbix server e o banco de dados, configure */etc/zabbix/zabbix\_server.conf*:

    ...
    DBHost=10.211.55.9
    DBName=zabbix
    DBUser=zbx_srv
    DBPassword=<strong_password>
    DBTLSConnect=verify_full
    DBTLSCAFile=/etc/ssl/pgsql/root.crt
    DBTLSCertFile=/etc/ssl/pgsql/client.crt
    DBTLSKeyFile=/etc/ssl/pgsql/client.key
    ...

[comment]: # ({/61b8c8f3-61b8c8f3})
