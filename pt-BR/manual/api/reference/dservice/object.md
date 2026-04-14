[comment]: # aside: 1

[comment]: # ({4b9de593-01e2c406})
# Objeto de serviço descoberto

Os seguintes objetos estão diretamente relacionados à API `dservice`.

[comment]: # ({/4b9de593-01e2c406})

[comment]: # ({6f43f624-507852d3})
### Serviço descoberto

::: noteclassic
Serviços descobertos são criados pelo Zabbix server e
não podem ser modificados via API.
:::

O objeto de serviço descoberto contém informações sobre um serviço
descoberto por uma regra de descoberta de rede em um host. Ele possui as seguintes
propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dserviceid|ID|ID do serviço descoberto.|
|dcheckid|ID|ID da verificação de descoberta usada para detectar o serviço.|
|dhostid|ID|ID do host descoberto executando o serviço.|
|dns|string|DNS do host executando o serviço.|
|ip|string|Endereço IP do host executando o serviço.|
|lastdown|timestamp|Hora em que o serviço descoberto ficou indisponível pela última vez.|
|lastup|timestamp|Hora em que o serviço descoberto ficou disponível pela última vez.|
|port|integer|Número da porta do serviço.|
|status|integer|Status do serviço.<br><br>Valores possíveis:<br>0 - serviço disponível;<br>1 - serviço indisponível.|
|value|string|Valor retornado pelo serviço ao executar uma verificação de descoberta do Zabbix agent, SNMPv1, SNMPv2 ou SNMPv3.|

[comment]: # ({/6f43f624-507852d3})
