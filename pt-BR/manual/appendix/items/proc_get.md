[comment]: # ({82c8bc6c-f9e8f670})
# 10 parâmetros proc.get

[comment]: # ({/82c8bc6c-f9e8f670})

[comment]: # ({f0ae0bf9-b5ff62ed})
#### Visão geral

O item [**proc.get**\[<name>,<user>,<cmdline>,<mode>\]](/manual/config/items/itemtypes/zabbix_agent#proc.get) é suportado em Linux, Windows, FreeBSD, OpenBSD e NetBSD.

A lista de parâmetros de processo retornados pelo item varia dependendo do sistema operacional e do valor do argumento 'mode'.

[comment]: # ({/f0ae0bf9-b5ff62ed})

[comment]: # ({ac042e2e-f5f4da9b})
#### Linux

Os seguintes parâmetros de processo são retornados no Linux para cada modo:

|mode=process|mode=thread|mode=summary|
|--|--|--|
|pid: PID |pid: PID|name: nome do processo |
|ppid: PID pai|ppid: PID pai| processes: número de processos |
|name: nome do processo|name: nome do processo | vsize: tamanho da memória virtual |
|cmdline: comando com argumentos |user: usuário (real) sob o qual o processo é executado  |pmem: porcentagem de memória real |
|user: usuário (real) sob o qual o processo é executado |group: grupo (real) sob o qual o processo é executado |rss: tamanho do conjunto residente |
|group: grupo (real) sob o qual o processo é executado |uid: ID do usuário  |data: tamanho do segmento de dados |
|uid: ID do usuário |gid: ID do grupo sob o qual o processo é executado|exe: tamanho do segmento de código  |
|gid: ID do grupo sob o qual o processo é executado | tid: ID da thread |lib: tamanho das bibliotecas compartilhadas  |
|vsize: tamanho da memória virtual | tname: nome da thread |lck: tamanho da memória travada |
|pmem: porcentagem de memória real |cputime_user: tempo total de CPU gasto no modo usuário (valor expresso em clock ticks — divida por `getconf CLK_TCK` ou `sysconf(_SC_CLK_TCK)` para obter segundos)|pin: tamanho das páginas fixadas |
|rss: tamanho do conjunto residente |cputime_system: tempo total de CPU gasto no modo sistema (valor expresso em clock ticks — divida por `getconf CLK_TCK` ou `sysconf(_SC_CLK_TCK)` para obter segundos)|pte: tamanho das entradas da tabela de páginas |
|data: tamanho do segmento de dados |state: estado da thread |size: tamanho do código do processo + dados + segmentos de pilha |
|exe: tamanho do segmento de código |ctx_switches: número de trocas de contexto |stk: tamanho do segmento de pilha |
|hwm: pico do conjunto residente | page_faults: número de falhas de página |swap: tamanho do espaço de swap usado  |
|lck: tamanho da memória travada | |cputime_user: tempo total de CPU gasto no modo usuário (valor expresso em clock ticks — divida por `getconf CLK_TCK` ou `sysconf(_SC_CLK_TCK)` para obter segundos) |
|lib: tamanho das bibliotecas compartilhadas| |cputime_system: tempo total de CPU gasto no modo sistema (valor expresso em clock ticks — divida por `getconf CLK_TCK` ou `sysconf(_SC_CLK_TCK)` para obter segundos) |
|peak: pico da memória virtual| |ctx_switches: número de trocas de contexto |
|pin: tamanho das páginas fixadas| |threads: número de threads|
|pte: tamanho das entradas da tabela de páginas| |page_faults: número de falhas de página |
|size: tamanho do código do processo + dados + segmentos de pilha| |pss: memória proporcional do conjunto residente|
|stk: tamanho do segmento de pilha| | |
|swap: tamanho do espaço de swap usado| | |
|cputime_user: tempo total de CPU gasto no modo usuário (valor expresso em clock ticks — divida por `getconf CLK_TCK` ou `sysconf(_SC_CLK_TCK)` para obter segundos)| | |
|cputime_system: tempo total de CPU gasto no modo sistema (valor expresso em clock ticks — divida por `getconf CLK_TCK` ou `sysconf(_SC_CLK_TCK)` para obter segundos)| | |
|state: estado do processo (recuperado transparentemente do procfs, forma longa)| | |
|ctx_switches: número de trocas de contexto| | |
|threads: número de threads| | |
|page_faults: número de falhas de página| | |
|pss: memória proporcional do conjunto residente| | |

[comment]: # ({/ac042e2e-f5f4da9b})

[comment]: # ({9d8d4aec-306ee774})
#### Sistemas operacionais baseados em BSD

Os seguintes parâmetros de processo são retornados no FreeBSD, OpenBSD e NetBSD para cada modo:

|mode=process |mode=thread |mode=summary |
|---|---|---|
|pid: PID |pid: PID |name: nome do processo |
|ppid: PID do processo pai |ppid: PID do processo pai |processes: número de processos |
|jid: ID da jail (apenas FreeBSD) |jid: ID da jail (apenas FreeBSD) |vsize: tamanho da memória virtual |
|jname: nome da jail (apenas FreeBSD) |jname: nome da jail (apenas FreeBSD) |pmem: porcentagem de memória real (apenas FreeBSD) |
|name: nome do processo |name: nome do processo |rss: tamanho do conjunto residente |
|cmdline: comando com argumentos |user: usuário (real) sob o qual o processo é executado |size: tamanho do processo (código + dados + pilha) |
|user: usuário (real) sob o qual o processo é executado |group: grupo (real) sob o qual o processo é executado |tsize: tamanho do texto (código) |
|group: grupo (real) sob o qual o processo é executado |uid: ID do usuário |dsize: tamanho dos dados |
|uid: ID do usuário |gid: ID do grupo sob o qual o processo é executado |ssize: tamanho da pilha |
|gid: ID do grupo sob o qual o processo é executado |tid: ID da thread |cputime_user: tempo total de CPU gasto no modo usuário (relatado em segundos) |
|vsize: tamanho da memória virtual |tname: nome da thread |cputime_system: tempo total de CPU gasto no modo sistema (relatado em segundos) |
|pmem: porcentagem de memória real (apenas FreeBSD) |cputime_user: tempo total de CPU gasto no modo usuário (relatado em segundos) |ctx_switches: número de trocas de contexto |
|rss: tamanho do conjunto residente |cputime_system: tempo total de CPU gasto no modo sistema (relatado em segundos) |threads: número de threads (não suportado para NetBSD) |
|size: tamanho do processo (código + dados + pilha) |state: estado da thread |stk: tamanho do segmento de pilha |
|tsize: tamanho do texto (código) |ctx_switches: número de trocas de contexto |page_faults: número de falhas de página |
|dsize: tamanho dos dados |io_read_op: número de vezes que o sistema teve que realizar entrada |fds: número de descritores de arquivos (apenas OpenBSD) |
|ssize: tamanho da pilha |io_write_op: número de vezes que o sistema teve que realizar saída |swap: tamanho do espaço de swap usado |
|cputime_user: tempo total de CPU gasto no modo usuário (relatado em segundos) | |io_read_op: número de vezes que o sistema teve que realizar entrada |
|cputime_system: tempo total de CPU gasto no modo sistema (relatado em segundos) | |io_write_op: número de vezes que o sistema teve que realizar saída |
|state: estado do processo (espera por disco/executando/dormindo/parada por rastreamento/zumbi/outro) | | |
|ctx_switches: número de trocas de contexto | | |
|threads: número de threads (não suportado para NetBSD) | | |
|page_faults: número de falhas de página | | |
|fds: número de descritores de arquivos (apenas OpenBSD) | | |
|swap: tamanho do espaço de swap usado | | |
|io_read_op: número de vezes que o sistema teve que realizar entrada | | |
|io_write_op: número de vezes que o sistema teve que realizar saída | | |

[comment]: # ({/9d8d4aec-306ee774})

[comment]: # ({627d3ac0-fdd0d9d4})
#### Windows

Os seguintes parâmetros de processo são retornados no Windows para cada modo:

|mode=process|mode=thread|mode=summary|
|--|--|--|
|pid: PID |pid: PID |name: nome do processo |
|ppid: PID pai |ppid: PID pai |processes: número de processos |
|name: nome do processo |name: nome do processo |vmsize: tamanho da memória virtual |
|user: usuário sob o qual o processo é executado |user: usuário sob o qual o processo é executado | wkset: tamanho do conjunto de trabalho do processo|
|sid: SID do usuário |sid: SID do usuário | cputime_user: tempo total de CPU gasto no modo usuário (relatado em milissegundos)|
|vmsize: tamanho da memória virtual |tid: ID do thread |cputime_system: tempo total de CPU gasto no modo sistema (relatado em milissegundos) |
|wkset: tamanho do conjunto de trabalho do processo |  |threads: número de threads |
|cputime_user: tempo total de CPU gasto no modo usuário (relatado em milissegundos) | |page_faults: número de falhas de página |
|cputime_system: tempo total de CPU gasto no modo sistema (relatado em milissegundos) | |handles: número de handles |
|threads: número de threads | |io_read_b: bytes de IO lidos |
|page_faults: número de falhas de página | |io_write_b: bytes de IO gravados |
|handles: número de handles | |io_read_op: operações de leitura de IO |
|io_read_b: bytes de IO lidos | |io_write_op: operações de gravação de IO |
|io_write_b: bytes de IO gravados | |io_other_b: bytes de IO transferidos, exceto operações de leitura e gravação |
|io_read_op: operações de leitura de IO | |io_other_op: operações de IO, exceto operações de leitura e gravação |
|io_write_op: operações de gravação de IO | | |
|io_other_b: bytes de IO transferidos, exceto operações de leitura e gravação | | |
|io_other_op: operações de IO, exceto operações de leitura e gravação | | |

[comment]: # ({/627d3ac0-fdd0d9d4})
