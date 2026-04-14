[comment]: # ({b41f1f26-9d5fef8b})
# 1 Protegendo o MySQL/MariaDB

[comment]: # ({/b41f1f26-9d5fef8b})

[comment]: # ({c0b8383a-b13c92bf})
#### Visão geral

Esta seção contém as melhores práticas para proteger um banco de dados MySQL/MariaDB.

::: noteclassic
Para uma configuração básica, consulte as instruções padrão de [criação do banco de dados MySQL/MariaDB](/manual/appendix/install/db_scripts#mysqlmariadb), que incluem a criação do usuário 'zabbix' com privilégios totais no banco de dados do Zabbix.
Este usuário é o proprietário do banco de dados e também possui os privilégios necessários para modificar a estrutura do banco de dados ao [atualizar](/manual/installation/upgrade) o Zabbix.
:::

Para melhorar a segurança, recomenda-se criar funções e usuários adicionais no banco de dados com privilégios mínimos.
Essas funções e usuários devem ser configurados com base no [princípio do menor privilégio](/manual/best_practices/security/access_control#principle-of-least-privilege),
ou seja, eles devem ter apenas os privilégios essenciais para executar as funções pretendidas.

[comment]: # ({/c0b8383a-b13c92bf})

[comment]: # ({30fb25d8-4286041a})
#### Criando funções de usuário

Crie as seguintes funções com os privilégios correspondentes:

-   **zbx_srv** - função para executar o Zabbix server e proxy:

```sql
CREATE ROLE 'zbx_srv';
GRANT DELETE, INSERT, SELECT, UPDATE ON zabbix.* TO 'zbx_srv';
FLUSH PRIVILEGES;
```

-   **zbx_web** - função para executar o Zabbix frontend e API:

```sql
CREATE ROLE 'zbx_web';
GRANT DELETE, INSERT, SELECT, UPDATE ON zabbix.* TO 'zbx_web';
FLUSH PRIVILEGES;
```

-   **zbx_bckp** - função para backup de tabelas:

```sql
CREATE ROLE 'zbx_bckp';
GRANT LOCK TABLES, TRIGGER, SELECT ON zabbix.* TO 'zbx_bckp';
GRANT process ON *.* TO 'zbx_bckp';
FLUSH PRIVILEGES;
```

::: noteclassic
A restauração e atualização de tabelas devem ser realizadas pelo proprietário do banco de dados.
:::

-   **zbx_part** - função com um conjunto reduzido de privilégios para particionamento do banco de dados;
    observe que esta função só pode ser criada após o banco de dados ter sido criado, pois concede privilégios em tabelas específicas do banco de dados:

```sql
CREATE ROLE 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_uint TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_str TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_text TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_log TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.trends TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.trends_uint TO 'zbx_part';
-- Para MariaDB: pule a próxima linha (GRANT session_variables_admin ON *.* TO 'zbx_part';)
GRANT session_variables_admin ON *.* TO 'zbx_part';
GRANT SELECT ON zabbix.dbversion TO 'zbx_part';
GRANT SELECT, DELETE ON zabbix.housekeeper TO 'zbx_part';
FLUSH PRIVILEGES;
```

Após criar as funções, elas podem ser atribuídas aos usuários.

[comment]: # ({/30fb25d8-4286041a})

[comment]: # ({62efa295-bf4c15fa})
#### Atribuindo funções de usuário

Para atribuir as funções de usuário criadas, crie usuários e atribua as funções relevantes a eles.
Substitua `<user>`, `<host>`, `<role>` e `<password>` conforme necessário.

```sql
CREATE USER '<user>'@'<host>' IDENTIFIED BY '<password>';
GRANT '<role>' TO '<user>'@'<host>';
SET DEFAULT ROLE '<role>' TO '<user>'@'<host>';
-- Para MariaDB: SET DEFAULT ROLE '<role>' FOR '<user>'@'<host>'
FLUSH PRIVILEGES;
```

Por exemplo, para criar e atribuir a função para executar o Zabbix server e proxy:

```sql
CREATE USER 'usr_srv'@'localhost' IDENTIFIED BY 'password';
GRANT 'zbx_srv' TO 'usr_srv'@'localhost';
SET DEFAULT ROLE ALL TO 'usr_srv'@'localhost';
FLUSH PRIVILEGES;
```

[comment]: # ({/62efa295-bf4c15fa})
