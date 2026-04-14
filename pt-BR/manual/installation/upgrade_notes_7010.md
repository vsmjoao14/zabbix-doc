[comment]: # ({7b8071e2-d617909d})
# 21 Notas de atualização para 7.0.10

[comment]: # ({/7b8071e2-d617909d})

[comment]: # ({b7a15027-7956e0fa})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-7956e0fa})

[comment]: # ({ff3388e2-015fd01e})
#### Atualização do plugin MSSQL Zabbix agent 2

O template [MSSQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado com filtros para incluir ou excluir membros de quórum descobertos por nome, bem como um filtro de serviço que permite filtrar por nome do cluster para excluir clusters vazios. Para que o template funcione sem erros, o [plugin MSSQL Zabbix agent 2](/manual/appendix/config/zabbix_agent2_plugins/mssql_plugin) deve ser atualizado para uma versão igual ou superior à 7.0.10.

[comment]: # ({/ff3388e2-015fd01e})

[comment]: # ({d336b73c-d9c132ec})
## Outros

[comment]: # ({/d336b73c-d9c132ec})

[comment]: # ({44194c3e-ea4717af})
#### Manipulação aprimorada da resolução de DNS para agentes de polling

Nesta versão, o agente de polling tentará se conectar a todos os endereços retornados pela pesquisa de DNS. Essa melhoria garante que, se um endereço IP estiver inacessível, o agente de polling possa tentar o próximo, aumentando a probabilidade de uma conexão bem-sucedida.

[comment]: # ({/44194c3e-ea4717af})
