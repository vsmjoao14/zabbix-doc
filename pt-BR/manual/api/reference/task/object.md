[comment]: # aside: 1

[comment]: # ({582254cb-92e6c52c})
# Objeto task

Os seguintes objetos estão diretamente relacionados à API `task`.

### Task

O objeto task possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|taskid|ID|ID da task.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|type|integer|Tipo da task.<br><br>Valores possíveis:<br>1 - Informação de diagnóstico;<br>2 - Atualizar configuração do proxy;<br>6 - Executar agora.<br><br>Desde o Zabbix 7.0.19, usuários do tipo *Admin* e *User* podem criar tasks 'Executar agora'.<br><br>Note que `task.get` sempre retorna "7" (Resumo da execução da task).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|status|integer|Status da task.<br><br>Valores possíveis:<br>1 - nova task;<br>2 - task em andamento;<br>3 - task concluída;<br>4 - task expirada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|clock|timestamp|Hora em que a task foi criada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|ttl|integer|Tempo em segundos após o qual a task expira.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|proxyid|ID|ID do proxy sobre o qual a estatística de informação de diagnóstico é coletada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` estiver definido como "Informação de diagnóstico" ou "Atualizar configuração do proxy"|
|request|object|Objeto de requisição da task de acordo com o tipo da task:<br>O objeto da task 'Executar agora' é [descrito em detalhes abaixo](/manual/api/reference/task/object#check-now-request-object);<br>O objeto da task 'Atualizar configuração do proxy' é [descrito em detalhes abaixo](/manual/api/reference/task/object#refresh-proxy-configuration);<br>O objeto da task 'Informação de diagnóstico' é [descrito em detalhes abaixo](/manual/api/reference/task/object#diagnostic-information-request-object).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|result|object|Objeto de resultado da task de informação de diagnóstico.<br>Pode conter NULL se o resultado ainda não estiver pronto.<br>O objeto de resultado é [descrito em detalhes abaixo](/manual/api/reference/task/object#statistic-result-object).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/582254cb-92e6c52c})

[comment]: # ({479c7177-cd63c2fd})
#### Objeto de solicitação 'Executar agora'

O objeto de solicitação da tarefa 'Executar agora' possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|itemid|ID|ID do item e das regras de descoberta de baixo nível.<br><br>Desde o Zabbix 7.0.19, usuários do tipo *Admin* e *User* podem 'Executar agora' itens em hosts para os quais possuem permissão de *leitura-escrita* [permission](/manual/api/reference/usergroup/object#permission), ou permissão de *leitura* e a ação `invoke_execute_now` [action](/manual/api/reference/role/object#action) habilitada para sua função. O mesmo se aplica a usuários do tipo *Admin* para regras de descoberta de baixo nível (LLD).|

[comment]: # ({/479c7177-cd63c2fd})

[comment]: # ({f395f844-b5d3bd1c})
#### Objeto de solicitação 'Atualizar configuração do proxy'

O objeto de solicitação da tarefa 'Atualizar configuração do proxy' possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|proxyids|array|IDs do proxy.|

[comment]: # ({/f395f844-b5d3bd1c})

[comment]: # ({1249a0ab-52d75b77})
#### Objeto de solicitação de 'Informações de diagnóstico'

O objeto de solicitação de tarefa de informações de diagnóstico possui as seguintes propriedades. O objeto de solicitação de estatísticas para todos os tipos de propriedades é [descrito em detalhes abaixo](/manual/api/reference/task/object#statistic-request-object).

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|historycache|object|Solicitação de estatísticas do cache de histórico. Disponível no server e proxy.|
|valuecache|object|Solicitação de estatísticas do cache de items. Disponível no server.|
|preprocessing|object|Solicitação de estatísticas do gerenciador de pré-processamento. Disponível no server e proxy.|
|alerting|object|Solicitação de estatísticas do gerenciador de alertas. Disponível no server.|
|lld|object|Solicitação de estatísticas do gerenciador de LLD. Disponível no server.|

[comment]: # ({/1249a0ab-52d75b77})

[comment]: # ({643b017b-5149852c})
##### Objeto de solicitação de estatísticas

O objeto de solicitação de estatísticas é usado para definir que tipo de informação
deve ser coletada sobre os processos internos do server/proxy. Ele possui as
seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|stats|query|Propriedades do objeto de estatísticas a serem retornadas.<br>A lista de campos disponíveis para cada tipo de informação estatística de diagnóstico está [descrita em detalhes abaixo](object#list-of-statistic-fields-available-for-each-type-of-diagnostic-information-request).<br><br>Padrão: `extend` retornará todos os campos de estatísticas disponíveis.|
|top|object|Objeto para ordenar e limitar os valores de estatísticas retornados.<br>A lista de campos disponíveis para cada tipo de informação estatística de diagnóstico está [descrita em detalhes abaixo](object#list-of-sorting-fields-available-for-each-type-of-diagnostic-information-request).<br><br>Exemplo: { "source.alerts": 10 }|

[comment]: # ({/643b017b-5149852c})

[comment]: # ({50ca4dca-60e59ca2})
###### Lista de campos estatísticos disponíveis para cada tipo de solicitação de informação de diagnóstico

Os seguintes campos estatísticos podem ser solicitados para cada tipo de propriedade de solicitação de informação de diagnóstico.

|Tipo de diagnóstico|Campos disponíveis|Descrição|
|--|--|------|
|historycache|items|Número de items em cache.|
|^|values|Número de valores em cache.|
|^|memory|Estatísticas de memória compartilhada (espaço livre, número de blocos usados, número de blocos livres, tamanho máximo do bloco livre).|
|^|memory.data|Estatísticas de memória compartilhada do cache de dados históricos.|
|^|memory.index|Estatísticas de memória compartilhada do cache de índice histórico.|
|valuecache|items|Número de items em cache.|
|^|values|Número de valores em cache.|
|^|memory|Estatísticas de memória compartilhada (espaço livre, número de blocos usados, número de blocos livres, tamanho máximo do bloco livre).|
|^|mode|Modo do cache de valores.|
|preprocessing|values|Número de valores em fila.|
|^|preproc.values|Número de valores em fila com etapas de pré-processamento.|
|alerting|alerts|Número de alertas em fila.|
|lld|rules|Número de regras em fila.|
|^|values|Número de valores em fila.|

[comment]: # ({/50ca4dca-60e59ca2})

[comment]: # ({a768b834-09dc3377})
###### Lista de campos de ordenação disponíveis para cada tipo de solicitação de informação de diagnóstico

Os seguintes campos estatísticos podem ser usados para ordenar e limitar as informações solicitadas.

|Tipo de diagnóstico|Campos disponíveis|[Tipo](/manual/api/reference_commentary#data-types)|
|--|--|------|
|historycache|values|integer|
|valuecache|values|integer|
|^|request.values|integer|
|preprocessing|values|integer|
|alerting|media.alerts|integer|
|^|source.alerts|integer|
|lld|values|integer|

[comment]: # ({/a768b834-09dc3377})

[comment]: # ({13093171-e680be6c})
##### Objeto de resultado estatístico

O objeto de resultado estatístico é recuperado no campo `result` do objeto de tarefa.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|status|integer|Status do resultado da tarefa.<br><br>Valores possíveis:<br>-1 - ocorreu um erro durante a execução da tarefa;<br>0 - resultado da tarefa foi criado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|data|string/object|Resultados de acordo com o objeto de solicitação estatística de uma tarefa de informação de diagnóstico específica.<br>Contém a mensagem de erro se ocorreu um erro durante a execução da tarefa.|

[comment]: # ({/13093171-e680be6c})
