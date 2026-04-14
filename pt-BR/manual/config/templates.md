[comment]: # ({1d542baa-bd7905d8})
# 8 Templates e grupos de templates

[comment]: # ({/1d542baa-bd7905d8})

[comment]: # ({20b30003-59f74d33})
#### Visão geral

O uso de templates é uma excelente maneira de reduzir o trabalho e simplificar a configuração do Zabbix. Um template é um conjunto de entidades que podem ser convenientemente aplicadas a vários hosts.

As entidades podem ser:

-   items
-   triggers
-   gráficos
-   dashboards
-   regras de descoberta de baixo nível
-   cenários web

Como muitos hosts na vida real são idênticos ou bastante semelhantes, é natural que o conjunto de entidades (items, triggers, gráficos,...) que você criou para um host possa ser útil para muitos outros. Claro, você poderia copiá-los para cada novo host, mas isso seria muito trabalho manual. Em vez disso, com templates você pode copiá-los para um template e então aplicar o template a quantos hosts forem necessários.

Quando um template é vinculado a um host, todas as entidades (items, triggers, gráficos,...) do template são adicionadas ao host. Os templates são atribuídos a cada host individualmente (e não a um grupo de hosts).

Os templates são frequentemente usados para agrupar entidades para serviços ou aplicativos específicos (como Apache, MySQL, PostgreSQL, Postfix...) e, em seguida, aplicados aos hosts que executam esses serviços.

Outro benefício do uso de templates é quando algo precisa ser alterado para todos os hosts. Alterar algo no nível do template uma vez propagará a alteração para todos os hosts vinculados.

Os templates são organizados em [grupos de templates](/manual/config/templates/template_groups).


Continue para [criar e configurar um template](/manual/config/templates/template).

[comment]: # ({/20b30003-59f74d33})
