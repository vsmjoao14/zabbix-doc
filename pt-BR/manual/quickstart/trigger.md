[comment]: # ({848667e6-848667e6})
# 4 Novo trigger

[comment]: # ({/848667e6-848667e6})

[comment]: # ({97bd6e32-97bd6e32})
#### Visão geral

Nesta seção você aprenderá como configurar um gatilho.

Itens apenas coletam dados. Para avaliar automaticamente os dados entrantes
nós precisamos definir gatilhos. Um gatilho contém uma expressão que define
um limite do que é um nível aceitável para o dado.

Se este nível é ultrapassado pelo dado de entrada, um gatilho irá "disparar"
ou entrará em um estado de 'Problema' - permitindo que tomemos consciência
de que algo aconteceu e que pode necessitar de atenção. Se o nível voltar a
ser aceitável, o gatilho retorna para um estado 'Ok'.

[comment]: # ({/97bd6e32-97bd6e32})

[comment]: # ({7f28e37f-e69902f4})
#### Adicionando um trigger

Para configurar um trigger para nosso item, vá para *Coleta de dados → Hosts*.
Clique no link *Triggers* na linha do 'Novo host' e, em seguida, clique em *Criar trigger*.
Isso apresentará um formulário de configuração de trigger.

![](../../../assets/en/manual/quickstart/new_trigger.png){width="600"}

Para nosso trigger, as informações essenciais a serem inseridas aqui são:

*Nome*

-   Insira *Carga de CPU muito alta no 'Novo host' por 3 minutos* como valor.
    Este será o nome do trigger exibido em listas e outros lugares.

*Expressão*

-   Insira: avg(/Novo host/system.cpu.load,3m)>2

Esta é a expressão do trigger. Certifique-se de que a expressão seja inserida corretamente, até o último símbolo. A chave do item aqui (system.cpu.load) é usada para se referir ao item. Esta expressão específica basicamente diz que o limite de problema é excedido quando o valor médio da carga da CPU por 3 minutos está acima de 2. Você pode aprender mais sobre a [sintaxe das expressões de trigger](/manual/config/triggers/expression).

Quando terminar, clique em *Adicionar*. O novo trigger deve aparecer na lista de triggers.

[comment]: # ({/7f28e37f-e69902f4})

[comment]: # ({7a7f221f-7a7f221f})
#### Exibindo estado do gatilho

Com um gatilho definido, você deve estar interessado em ver seu estado.

Se a carga de CPU excedeu o nível limite que você definiu no gatilho,
o problema será exibido em *Monitoramento → Problemas*.

![](../../../assets/en/manual/quickstart/trigger_status0.png){width="600"}

A intermitência na coluna de estado indica uma mudança recente do estado
do gatilho, uma que tenha surgido nos últimos 30 minutos.

[comment]: # ({/7a7f221f-7a7f221f})
