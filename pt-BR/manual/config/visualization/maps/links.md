[comment]: # ({38173e9c-38173e9c})
# 3 Indicadores de links

[comment]: # ({/38173e9c-38173e9c})

[comment]: # ({6eabc005-6eabc005})
#### Visão geral

Você pode atribuir alguns gatilhos a um
[link](/manual/config/visualization/maps/map#linking_elements) entre
elementos em um mapa de rede. Quando esses gatilhos entram em um estado de problema,
o link pode refletir isso.

Ao configurar um link, você define o tipo e a cor do link padrão. Quando
você atribui gatilhos a um link, você pode atribuir diferentes tipos de link e
cores com esses gatilhos.

Se algum desses gatilhos entrar em um estado de problema, seu estilo de link
e a cor será exibida no link. Então, talvez seu link padrão fosse
uma linha verde. Agora, com o gatilho no estado do problema, seu link pode
tornar-se vermelho em negrito (se você definiu assim).

[comment]: # ({/6eabc005-6eabc005})

[comment]: # ({bcebbfa2-bcebbfa2})
#### Configuração

Para atribuir acionadores como indicadores de link, faça o seguinte:

- selecione um elemento do mapa
- clique em *Editar* na seção *Links* para obter o link apropriado
- clique em *Adicionar* no bloco *Indicadores de link* e selecione um ou mais
    gatilhos

![](../../../../../assets/en/manual/config/visualization/map_triggers.png){width="600"}

Todos os campos de entrada obrigatórios estão marcados com um asterisco vermelho.

Os gatilhos adicionados podem ser vistos na lista *Indicadores de link*.

Você pode definir o tipo e a cor do link para cada acionador diretamente do
Lista. Quando terminar, clique em *Aplicar*, feche o formulário e clique em *Atualizar*
para salvar as alterações do mapa.

[comment]: # ({/bcebbfa2-bcebbfa2})

[comment]: # ({aec172c0-41bb80f3})
#### Exibição

Em *Monitoramento → Mapas*, a respectiva cor será exibida no link se o trigger entrar em estado de problema.

![](../../../../../assets/en/manual/config/visualization/map_problem.png)

::: noteclassic
Se vários triggers entrarem em estado de problema, o problema com a maior severidade determinará o estilo e a cor do link. Se vários triggers com a mesma severidade forem atribuídos ao mesmo link do mapa, aquele com o menor ID terá precedência. Observe também que:

1. As configurações *Severidade mínima do trigger* e *Exibir problema suprimido* da configuração do mapa afetam quais problemas são considerados.
2. No caso de triggers com múltiplos problemas (geração múltipla de problemas), cada problema pode ter uma severidade diferente da severidade do trigger (alterada manualmente), pode ter tags diferentes (devido a macros) e pode ser suprimido.
:::

[comment]: # ({/aec172c0-41bb80f3})
