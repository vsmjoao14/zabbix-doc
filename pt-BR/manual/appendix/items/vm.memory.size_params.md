[comment]: # ({e8dfa374-e8dfa374})
# 1 parâmetros vm.memory.size

[comment]: # ({/e8dfa374-e8dfa374})

[comment]: # ({a7cd8163-0863fe63})
#### Visão geral

Esta seção fornece alguns detalhes dos parâmetros para o item agent [vm.memory.size\[<mode>\]](/manual/config/items/itemtypes/zabbix_agent#vm.memory.size).

[comment]: # ({/a7cd8163-0863fe63})

[comment]: # ({52533ba3-4ea4e379})
#### Parâmetros

Os seguintes parâmetros estão disponíveis para este item:

-   **active** - memória atualmente em uso ou usada recentemente, portanto está na RAM
-   **anon** - memória não associada a um arquivo (não pode ser relida a partir dele)
-   **available** - memória disponível, calculada de forma diferente dependendo da plataforma (veja a tabela abaixo)
-   **buffers** - cache para coisas como metadados do sistema de arquivos
-   **cached** - cache para várias coisas
-   **exec** - código executável, normalmente de um arquivo (programa)
-   **file** - cache para conteúdos de arquivos acessados recentemente
-   **free** - memória que está prontamente disponível para qualquer entidade que solicitar memória
-   **inactive** - memória marcada como não utilizada
-   **pavailable** - memória 'disponível' como porcentagem do 'total' (calculada como `available`/`total`\*100)
-   **pinned** - igual a 'wired'
-   **pused** - memória 'usada' como porcentagem do 'total' (calculada como `used`/`total`\*100)
-   **shared** - memória que pode ser acessada simultaneamente por vários processos
-   **slab** - quantidade total de memória usada pelo kernel para armazenar estruturas de dados para seu próprio uso
-   **total** - memória física total disponível
-   **used** - memória usada, calculada de forma diferente dependendo da plataforma (veja a tabela abaixo)
-   **wired** - memória marcada para sempre permanecer na RAM. Nunca é movida para o disco.

::: notewarning
Alguns desses parâmetros são específicos de plataforma e podem não estar disponíveis na sua plataforma. Veja [itens do agent Zabbix](/manual/config/items/itemtypes/zabbix_agent) para detalhes.
:::

Cálculo específico de plataforma de **available** e **used**:

|Plataforma|**"available"**|**"used"**|
|--------|---------------|----------|
|*AIX*|free + cached|memória real em uso|
|*FreeBSD*|inactive + cached + free|active + wired + cached|
|*HP UX*|free|total - free|
|*Linux<3.14*|free + buffers + cached|total - free|
|*Linux 3.14+*<br>(também retroportado para 3.10 no RHEL 7)|/proc/meminfo, veja "MemAvailable" na [documentação](https://www.kernel.org/doc/Documentation/filesystems/proc.txt) do kernel Linux para detalhes.<br>Observe que free + buffers + cached não é mais igual a 'available' devido ao fato de nem todo o cache de páginas poder ser liberado e ao uso do low watermark no cálculo.|total - free|
|*NetBSD*|inactive + execpages + file + free|total - free|
|*OpenBSD*|inactive + free + cached|active + wired|
|*OSX*|inactive + free|active + wired|
|*Solaris*|free|total - free|
|*Win32*|free|total - free|

::: noteimportant
A soma de *vm.memory.size\[used\]* e *vm.memory.size\[available\]* não é necessariamente igual ao total. Por exemplo, no FreeBSD:<br>
\* Memórias ativas, inativas, wired e cached são consideradas usadas, porque armazenam algumas informações úteis.<br>
\* Ao mesmo tempo, memórias inativas, cached e livres são consideradas disponíveis, porque esses tipos de memórias podem ser dadas instantaneamente a processos que solicitam mais memória.

Portanto, a memória inativa é usada e disponível simultaneamente. Por causa disso, o item *vm.memory.size\[used\]* é projetado apenas para fins informativos, enquanto *vm.memory.size\[available\]* é projetado para ser usado em triggers.
:::

[comment]: # ({/52533ba3-4ea4e379})

[comment]: # ({f80ad839-f80ad839})
### Veja também

1. [Detalhes adicionais sobre cálculo de memória em diferentes
    SO](http://blog.zabbix.com/when-alexei-isnt-looking#vm.memory.size)

[comment]: # ({/f80ad839-f80ad839})
