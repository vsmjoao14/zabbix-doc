[comment]: # ({86b74647-d3c68ec7})
# 2 Grupos de hosts

[comment]: # ({/86b74647-d3c68ec7})

[comment]: # ({f0a831fc-884d1193})
#### Visão geral

Na seção *Coleta de dados* → *Grupos de hosts*, os usuários podem configurar e manter grupos de hosts.

Uma listagem dos grupos de hosts existentes com seus detalhes é exibida. Você pode pesquisar e filtrar grupos de hosts pelo nome.

![](../../../../../assets/en/manual/web_interface/host_groups1.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do grupo de hosts. Clicar no nome do grupo abre o [formulário de configuração](/manual/config/hosts/host_groups#configuration) do grupo.<br>Grupos de hosts descobertos são exibidos com os nomes das regras de descoberta de baixo nível como prefixo. Clicar no nome da regra LLD abre o [formulário de configuração](/manual/discovery/low_level_discovery/host_prototypes#configuration) do protótipo de host. Observe que grupos de hosts descobertos são excluídos quando todas as regras LLD que os descobriram são excluídas.|
|*Hosts*|Número de hosts no grupo (exibido em cinza) seguido pela lista de membros do grupo.<br>Clicar no nome do host abrirá o formulário de configuração do host.<br>Clicar no número, na listagem completa de hosts, filtrará apenas aqueles que pertencem ao grupo.|
|*Info*|Informações de erro (se houver) relacionadas ao grupo de hosts são exibidas.|

[comment]: # ({/f0a831fc-884d1193})

[comment]: # ({c42ef3e9-f7827105})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Habilitar hosts* - altera o status de todos os hosts do grupo para
    "Monitorado".
-   *Desabilitar hosts* - altera o status de todos os hosts do grupo para
    "Não monitorado".
-   *Excluir* - exclui os grupos de hosts. Observe que excluir um grupo de hosts exclui apenas o grupo lógico, não os hosts do grupo. Não é possível excluir um grupo de hosts que seja o único grupo de alguns hosts.

Para usar essas opções, marque as caixas de seleção antes dos respectivos grupos de hosts e clique no botão desejado.

[comment]: # ({/c42ef3e9-f7827105})

[comment]: # ({f0d59a13-f0d59a13})
##### Usando filtro

Você pode usar o filtro para exibir apenas os grupos de hosts que você está
interesse. Para um melhor desempenho de pesquisa, os dados são pesquisados com
macros não resolvidas.

[comment]: # ({/f0d59a13-f0d59a13})
