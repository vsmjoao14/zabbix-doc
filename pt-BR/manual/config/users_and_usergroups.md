[comment]: # translation:outdated

[comment]: # ({9685d873-9685d873})
# 12 Usuários e grupos de usuários

[comment]: # ({/9685d873-9685d873})

[comment]: # ({07f1c89b-07f1c89b})
#### Visão geral

Todos os usuários do Zabbix acessam o aplicativo Zabbix através do
a parte dianteira. Cada usuário recebe um nome de login exclusivo e uma senha.

Todas as senhas dos usuários são criptografadas e armazenadas no banco de dados Zabbix.
Os usuários não podem usar seu ID de usuário e senha para fazer login diretamente no
servidor UNIX, a menos que também tenham sido configurados de acordo com o UNIX.
A comunicação entre o servidor web e o navegador do usuário pode ser
protegidos por SSL.

Com um flexível [permissão de usuário
esquema](/manual/config/users_and_usergroups/permissions) você pode
restringir e diferenciar os direitos de:

- acessar funções administrativas de frontend do Zabbix
- executar certas ações no frontend
- acessar hosts monitorados em grupos de hosts
- use métodos de API específicos

[comment]: # ({/07f1c89b-07f1c89b})
