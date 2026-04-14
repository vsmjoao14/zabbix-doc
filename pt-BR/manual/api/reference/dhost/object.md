[comment]: # aside: 1

[comment]: # ({5413225f-854803de})
# Objeto host descoberto

Os seguintes objetos estão diretamente relacionados à API `dhost`.

[comment]: # ({/5413225f-854803de})

[comment]: # ({55047eb3-236628fe})
### Host descoberto

::: noteclassic
Hosts descobertos são criados pelo Zabbix server e não podem
ser modificados via API.
:::

O objeto host descoberto contém informações sobre um host descoberto
por uma regra de descoberta de rede. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dhostid|ID|ID do host descoberto.|
|druleid|ID|ID da regra de descoberta que detectou o host.|
|lastdown|timestamp|Hora em que o host descoberto ficou inativo pela última vez.|
|lastup|timestamp|Hora em que o host descoberto ficou ativo pela última vez.|
|status|integer|Se o host descoberto está ativo ou inativo. Um host está ativo se tiver pelo menos um serviço descoberto ativo.<br><br>Valores possíveis:<br>0 - host ativo;<br>1 - host inativo.|

[comment]: # ({/55047eb3-236628fe})
