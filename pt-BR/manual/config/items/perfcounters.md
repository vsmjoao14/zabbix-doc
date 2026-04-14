[comment]: # ({e93b7644-f89c7380})
# 6 Contadores de desempenho do Windows

[comment]: # ({/e93b7644-f89c7380})

[comment]: # ({47e1ae8b-47e1ae8b})
#### Visão geral

Você pode monitorar efetivamente os contadores de desempenho do Windows usando o
*perf\_counter\[\]* tecla.

Por exemplo:

     perf_counter["\Processor(0)\Interrupções/s"]

ou

     perf_counter["\Processor(0)\Interrupções/s", 10]

Para obter mais informações sobre como usar esta chave ou seu equivalente somente em inglês
`perf_counter_en`, consulte [item específico do Windows
keys](/manual/config/items/itemtypes/zabbix_agent/win_keys).

Para obter uma lista completa de contadores de desempenho disponíveis para
monitoramento, você pode executar:

     typeperf -qx

Você também pode usar a descoberta de baixo nível para descobrir vários [object
instâncias](/manual/discovery/low_level_discovery/examples/windows_perf_instances)
dos contadores de desempenho do Windows e automatizar a criação de
perf\_counter itens para vários objetos de instância.

[comment]: # ({/47e1ae8b-47e1ae8b})

[comment]: # ({8a2ce6ff-38d80c32})
#### Representação numérica

O Windows mantém representações numéricas (índices) para nomes de objetos e contadores de desempenho. O Zabbix suporta essas representações numéricas como parâmetros para as chaves de item `perf_counter`, `perf_counter_en` e nos parâmetros de configuração `PerfCounter`, `PerfCounterEn`.

No entanto, não é recomendado usá-las, a menos que você possa garantir que seus índices numéricos correspondam às strings corretas em hosts específicos. Se você precisar criar items portáteis que funcionem em diferentes hosts com várias versões do Windows localizadas, pode usar a chave `perf_counter_en` ou o parâmetro de configuração `PerfCounterEn`, que permitem usar nomes em inglês independentemente da localidade do sistema.

Para descobrir os equivalentes numéricos, execute o **regedit** e localize *Counter* em
*HKEY\_LOCAL\_MACHINE\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Perflib\\009*.

A entrada do registro contém informações como esta:

    1
    1847
    2
    System
    4
    Memory
    6
    % Processor Time
    10
    File Read Operations/sec
    12
    File Write Operations/sec
    14
    File Control Operations/sec
    16
    File Read Bytes/sec
    18
    File Write Bytes/sec
    ....

Aqui você pode encontrar os números correspondentes para cada parte da string do contador de desempenho, como em '\\System\\% Processor Time':

    System → 2
    % Processor Time → 6

Então você pode usar esses números para representar o caminho em números:

    \2\6

[comment]: # ({/8a2ce6ff-38d80c32})

[comment]: # ({96efda14-96efda14})
#### Parâmetros do contador de desempenho

Você pode implantar alguns parâmetros PerfCounter para o monitoramento do Windows
contadores de desempenho.

Por exemplo, você pode adicioná-los ao arquivo de configuração do agente Zabbix:

        PerfCounter=UserPerfCounter1,"\Memory\Page Reads/s",30
        ou
        PerfCounter=UserPerfCounter2,"\4\24",30

Com esses parâmetros em vigor, você pode simplesmente usar
*UserPerfCounter1* ou *UserPerfCounter2* como as chaves para criar o
respectivos itens.

Lembre-se de reiniciar o agente Zabbix depois de fazer alterações no
arquivo de configuração.

[comment]: # ({/96efda14-96efda14})
