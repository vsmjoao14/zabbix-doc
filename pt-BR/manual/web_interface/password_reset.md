[comment]: # ({4de0e0fb-862df6f7})
# 12 Redefinindo senha

[comment]: # ({/4de0e0fb-862df6f7})

[comment]: # ({2edac0a3-1ccf89df})
### Visão geral

Esta seção descreve os passos para redefinir senhas de usuários no Zabbix.

[comment]: # ({/2edac0a3-1ccf89df})

[comment]: # ({72f70ca6-f217f2e7})
### Etapas

Procure o administrador do Zabbix se você esqueceu sua senha do Zabbix e não consegue fazer login.

Um usuário Superadministrador pode alterar as senhas de todos os usuários no [formulário de configuração](/manual/config/users_and_usergroups/user#general-attributes) de usuários.

Se um Superadministrador esqueceu sua senha e não consegue fazer login, a seguinte consulta SQL deve ser executada para aplicar a senha padrão ao usuário Superadministrador (substitua 'Admin' pelo nome de usuário apropriado do Superadministrador):

    UPDATE users SET passwd = '$2a$10$ZXIvHAEP2ZM.dLXTm6uPHOMVlARXX7cqjbhM6Fn0cANzkCQBWpMrS' WHERE username = 'Admin';

Após executar esta consulta, a senha do usuário será definida como *zabbix*. Certifique-se de alterar a senha padrão no primeiro login.

[comment]: # ({/72f70ca6-f217f2e7})
