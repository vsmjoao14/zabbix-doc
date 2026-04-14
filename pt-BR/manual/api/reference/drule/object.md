[comment]: # aside: 1

[comment]: # ({8ab5cca4-141f308b})
# Objeto de regra de descoberta

Os seguintes objetos estão diretamente relacionados à API `drule`.

[comment]: # ({/8ab5cca4-141f308b})

[comment]: # ({14b9f670-8884a1d1})
### Regra de descoberta

O objeto de regra de descoberta define uma regra de descoberta de rede. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|druleid|ID|ID da regra de descoberta.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|iprange|string|Um ou vários intervalos de IP a serem verificados, separados por vírgulas.<br><br>Consulte a seção de [configuração de descoberta de rede](/manual/discovery/network_discovery/rule) para obter mais informações sobre os formatos suportados de intervalos de IP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|name|string|Nome da regra de descoberta.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|delay|string|Intervalo de execução da regra de descoberta.<br><br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m, 2h, 1d), ou uma macro de usuário.<br><br>Padrão: 1h.|
|proxyid|ID|ID do proxy usado para descoberta.|
|status|integer|Se a regra de descoberta está habilitada.<br><br>Valores possíveis:<br>0 - *(padrão)* habilitada;<br>1 - desabilitada.|
|concurrency\_max|integer|Número máximo de verificações simultâneas por regra de descoberta.<br><br>Valores possíveis:<br>0 - *(padrão)* número ilimitado de verificações;<br>1 - uma verificação;<br>2-999 - número personalizado de verificações.|
|error|string|Texto do erro caso tenha havido algum problema ao executar a regra de descoberta.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/14b9f670-8884a1d1})
