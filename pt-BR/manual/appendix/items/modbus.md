[comment]: # ({7f7de2a1-7f7de2a1})
# 14 parâmetros modbus.get

[comment]: # ({/7f7de2a1-7f7de2a1})

[comment]: # ({adb58880-e6f6ba81})
#### Visão geral

A tabela abaixo apresenta detalhes dos parâmetros do [item](/manual/config/items/itemtypes/zabbix_agent#modbus) `modbus.get`.

[comment]: # ({/adb58880-e6f6ba81})

[comment]: # ({3b1784ab-6dc501ad})
#### Parâmetros

|Parâmetro|Descrição|Padrão|Exemplo|
|--|------|--|---|
|*endpoint*|Protocolo e endereço do endpoint, definido como `protocol://connection_string`<br><br>Valores possíveis para o protocolo: *rtu*, *ascii* (apenas Agent 2), *tcp*<br><br>Formato da string de conexão:<br><br>com *tcp* - `address:port`<br>com linha serial: *rtu*, *ascii* - `port_name:speed:params`<br>onde<br>'speed' - 1200, 9600 etc<br>'params' - bits de dados (5,6,7 ou 8), paridade (n,e ou o para nenhuma/par/e/ou ímpar), bits de parada (1 ou 2)|protocol: nenhum<br><br>protocolo *rtu/ascii*:<br>port\_name: nenhum<br>speed: 115200<br>params: 8n1<br><br>protocolo *tcp*:<br>address: nenhum<br>port: 502|tcp://192.168.6.1:511<br>tcp://192.168.6.2<br>tcp://\[::1\]:511<br>tcp://::1<br>tcp://localhost:511<br>tcp://localhost<br>rtu://COM1:9600:8n<br>ascii://COM2:1200:7o2<br>rtu://ttyS0:9600<br>ascii://ttyS1|
|*slave id*|Endereço Modbus do dispositivo para o qual se destina (1 a 247), veja [MODBUS Messaging Implementation Guide](https://modbus.org/docs/Modbus_Messaging_Implementation_Guide_V1_0b.pdf) (página 23)<br><br>dispositivo tcp (não GW) irá ignorar o campo|serial: 1<br><br>tcp: 255 (0xFF)|2|
|*function*|Vazio ou valor de uma função suportada:<br><br>1 - Read Coil,<br>2 - Read Discrete Input,<br>3 - Read Holding Registers,<br>4 - Read Input Registers|vazio|3|
|*address*|Endereço do primeiro registrador, bobina ou entrada.<br><br>Se 'function' estiver vazio, então 'address' deve estar no intervalo para:<br>Coil - 00001 - 09999<br>Discrete input - 10001 - 19999<br>Input register - 30001 - 39999<br>Holding register - 40001 - 49999<br><br>Se 'function' não estiver vazio, o campo 'address' será de 0 até 65535 e usado sem modificação (PDU)|função vazia: 00001<br><br>função não vazia: 0|9999|
|*count*|Quantidade sequencial de 'type' que será lida do dispositivo, onde:<br><br>para Coil ou Discrete input o 'type' = 1 bit<br>para outros casos: (count\*sizeof(type))/2 = quantidade real de registradores para leitura<br>Se 'offset' não for 0, o valor será adicionado à 'quantidade real'<br>O intervalo aceitável para 'quantidade real' é 1:65535|1|2|
|*type*|Tipo de dado:<br><br>para Read Coil e Read Discrete Input - *bit*<br><br>para Read Holding Registers e Read Input Registers:<br>*int8* - 8bit<br>*uint8* - 8bit (sem sinal)<br>*int16* - 16bit<br>*uint16* - 16bit (sem sinal)<br>*int32* - 32bit<br>*uint32* - 32bit (sem sinal)<br>*float* - 32bit<br>*uint64* - 64bit (sem sinal)<br>*double* - 64bit|bit<br>uint16|uint64|
|*endianness*|Tipo de endianness:<br>*be* - Big Endian<br>*le* - Little Endian<br>*mbe* - Mid-Big Endian<br>*mle* - Mid-Little Endian<br><br>Limitações:<br>para 1 bit - be<br>para 8 bits - be,le<br>para 16 bits - be,le|be|le|
|*offset*|Número de registradores, a partir de 'address', cujo resultado será descartado.<br><br>O tamanho de cada registrador é 16bit (necessário para suportar equipamentos que não suportam acesso de leitura aleatória).|0|4|

[comment]: # ({/3b1784ab-6dc501ad})
