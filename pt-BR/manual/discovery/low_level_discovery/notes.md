[comment]: # ({f9c9612b-54ecc26e})
# 5 Notas sobre descoberta de baixo nível

[comment]: # ({/f9c9612b-54ecc26e})

[comment]: # ({40e2ce9f-40e2ce9f})
#### Usando macros LLD em contextos de macro de usuário

As macros LLD podem ser usadas dentro do contexto da macro do usuário, por exemplo, [em
acionar
protótipos](/manual/config/macros/user_macros_context#use_cases).

[comment]: # ({/40e2ce9f-40e2ce9f})

[comment]: # ({92711dd2-071e9701})
#### Várias regras de LLD para o mesmo item

É possível definir várias regras de descoberta de baixo nível com o mesmo item de descoberta.

Para isso, você precisa definir o parâmetro Alias do agent
[parâmetro](/manual/appendix/config/zabbix_agentd), permitindo usar
chaves de item de descoberta alteradas em diferentes regras de descoberta, por exemplo
`vfs.fs.discovery[foo]`, `vfs.fs.discovery[bar]`, etc.

[comment]: # ({/92711dd2-071e9701})

[comment]: # ({d2ce5cab-a8d6d602})
#### Limites de dados para valores de retorno

Não há limite para os dados JSON da regra de descoberta de baixo nível se forem recebidos diretamente pelo Zabbix server.
Isso ocorre porque os valores de retorno são processados sem serem armazenados em um banco de dados.

Também não há limite para regras de descoberta de baixo nível personalizadas.
No entanto, se os dados da regra de descoberta de baixo nível personalizada forem recuperados usando um parâmetro de usuário, o [limite de valor de retorno do parâmetro de usuário](/manual/config/items/userparameters#command-result) se aplica.

Se os dados tiverem que passar pelo Zabbix proxy, eles terão que ser armazenados no banco de dados.
Nesse caso, os [limites do banco de dados](/manual/config/items/item#text-data-limits) se aplicam.

[comment]: # ({/d2ce5cab-a8d6d602})
