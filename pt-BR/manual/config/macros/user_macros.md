[comment]: # ({d30dc182-d30dc182})
# 2 Macros de usuário

[comment]: # ({/d30dc182-d30dc182})

[comment]: # ({c282a934-3e220640})
#### Visão geral

Macros de usuário são suportadas no Zabbix para maior flexibilidade, além das macros [suportadas](/manual/appendix/macros/supported_by_location) por padrão.

Macros de usuário podem ser definidas em nível global, de template e de host. Essas macros têm uma sintaxe especial:

    {$MACRO}

O Zabbix resolve as macros de acordo com a seguinte precedência:

1.  macros em nível de host (verificadas primeiro)
2.  macros definidas para templates de primeiro nível do host (ou seja, templates vinculados diretamente ao host), ordenadas pelo ID do template
3.  macros definidas para templates de segundo nível do host, ordenadas pelo ID do template
4.  macros definidas para templates de terceiro nível do host, ordenadas pelo ID do template, etc.
5.  macros globais (verificadas por último)

Em outras palavras, se uma macro não existir para um host, o Zabbix tentará encontrá-la nos templates do host em profundidade crescente. Se ainda não for encontrada, uma macro global será usada, se existir.

::: notewarning
Se uma macro com o **mesmo nome** existir em vários templates vinculados do mesmo nível, a macro do template com o menor ID será usada. Portanto, ter macros com o mesmo nome em vários templates é um risco de configuração.
:::

Se o Zabbix não conseguir encontrar uma macro, a macro não será resolvida.

::: noteimportant
As macros (incluindo macros de usuário) permanecem não resolvidas na seção de Configuração (por exemplo, na lista de triggers) por design, para tornar a configuração complexa mais transparente.
:::

Macros de usuário podem ser usadas em:

-   nome do item
-   parâmetro da chave do item
-   intervalos de atualização do item e intervalos flexíveis
-   nome e descrição do trigger
-   parâmetros e constantes de expressão do trigger (veja [exemplos](#examples))
-   muitos outros locais - veja a [lista completa](/manual/appendix/macros/supported_by_location_user)

[comment]: # ({/c282a934-3e220640})

[comment]: # ({e3755145-e3755145})
##### Casos de uso comuns de macros globais e de host

-   use uma macro global em vários locais; depois altere o valor da macro
    e aplique as alterações de configuração a todos os locais com um clique
-   aproveite os templates com atributos específicos do host:
    senhas, números de porta, nomes de arquivos, expressões regulares, etc.

[comment]: # ({/e3755145-e3755145})

[comment]: # ({be6c0958-60e46db2})
::: notetip
É recomendável usar macros de host em vez de macros globais, pois adicionar, atualizar ou excluir macros globais força a atualização incremental da configuração para todos os hosts. Para mais informações, consulte [Verificações passivas e ativas do agent](/manual/appendix/items/activepassive#active-checks).
:::

[comment]: # ({/be6c0958-60e46db2})

[comment]: # ({f66c4949-561314a3})
#### Configuração

Para definir macros de usuário, vá até o local correspondente no frontend:

-   para macros globais, acesse *Administração → Macros*
-   para macros em nível de host e template, abra as propriedades do host ou template e procure pela aba *Macros*

Uma macro de usuário possui os seguintes atributos:

![](../../../../assets/en/manual/config/macros/user_macros.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Macro*|Nome da macro. O nome deve estar entre chaves e começar com um cifrão.<br>Exemplo: {$FRONTEND\_URL}. Os seguintes caracteres são permitidos nos nomes das macros: **A-Z** (apenas maiúsculas), **0-9**, **\_**, **.**|
|*Valor*|Valor da macro. Três tipos de valor são suportados:<br>**Texto** (padrão) - valor em texto simples<br>**[Texto secreto](/manual/config/macros/secret_macros#secret_text)** - o valor é mascarado com asteriscos<br> **[Segredo do Vault](/manual/config/macros/secret_macros#vault_secret)** - o valor contém um caminho/consulta para um [segredo do vault](/manual/config/secrets). <br><br>Para alterar o tipo de valor, clique no botão ao final do campo de valor.<br><br>O comprimento máximo do valor de uma macro de usuário é de 2048 caracteres.|
|*Descrição*|Campo de texto usado para fornecer mais informações sobre esta macro.|

Ao configurar macros de usuário, **observe** os seguintes comportamentos específicos de contexto:

-   se macros de usuário forem usadas em items ou triggers de template, considere adicionar essas macros também ao template (mesmo que estejam definidas globalmente); dessa forma, macros do tipo *Texto* funcionarão conforme o esperado após exportar o template para XML e importar em outro sistema (valores de macros secretas não são [exportados](/manual/xml_export_import))
-   se macros de usuário forem usadas em expressões de trigger, essas macros serão resolvidas apenas se fizerem referência a um parâmetro ou constante; elas NÃO serão resolvidas se fizerem referência a um host, chave de item, função, operador ou outra expressão de trigger (macros secretas não podem ser usadas em expressões de trigger)
-   se macros de usuário forem usadas em um host que possui uma regra de descoberta de baixo nível com protótipos de host, os [hosts descobertos](/manual/discovery/low_level_discovery/host_prototypes#discovered-hosts) herdarão todas as macros de usuário definidas nesse host

[comment]: # ({/f66c4949-561314a3})

[comment]: # ({4c860844-4c860844})
#### Exemplos

[comment]: # ({/4c860844-4c860844})

[comment]: # ({b9cf8f56-b9cf8f56})
##### Exemplo 1

Uso de macro de nível de host na chave do item "Status do daemon SSH":

`net.tcp.service[ssh,,{$SSH_PORT}]`

Este item pode ser atribuído a vários hosts, desde que o valor de
**{$SSH\_PORT}** esteja definido nesses hosts.

[comment]: # ({/b9cf8f56-b9cf8f56})

[comment]: # ({0fa7cf4a-0fa7cf4a})
##### Exemplo 2

Uso de macro de nível de host no trigger "CPU load is too high":

`last(/ca_001/system.cpu.load[,avg1])>{$MAX_CPULOAD}`

Esse trigger seria criado no template, não editado em hosts individuais.

::: notetip
Se você quiser usar a quantidade de valores como parâmetro da função (por exemplo, **max(/host/key,\#3)**), inclua o símbolo de cerquilha na definição da macro assim: SOME\_PERIOD => \#3
:::

[comment]: # ({/0fa7cf4a-0fa7cf4a})

[comment]: # ({36dc94ca-36dc94ca})
##### Exemplo 3

Uso de duas macros no trigger "CPU load is too high":

`min(/ca_001/system.cpu.load[,avg1],{$CPULOAD_PERIOD})>{$MAX_CPULOAD}`

Observe que uma macro pode ser usada como parâmetro da função do trigger, neste exemplo a função **min()**.

[comment]: # ({/36dc94ca-36dc94ca})

[comment]: # ({0dabfae5-0dabfae5})
##### Exemplo 4

Sincronize a condição de indisponibilidade do agent com o intervalo de atualização do item:

-   defina a macro {$INTERVAL} e use-a no intervalo de atualização do item;
-   use {$INTERVAL} como parâmetro do trigger de indisponibilidade do agent:

`nodata(/ca_001/agent.ping,{$INTERVAL})=1`

[comment]: # ({/0dabfae5-0dabfae5})

[comment]: # ({2d346656-0f8052f1})
##### Exemplo 5

Centralize a configuração do horário de trabalho:

-   crie uma macro global {$WORKING\_HOURS} igual a `1-5,09:00-18:00`;
-   use-a no campo *Horário de trabalho* em *Administração* → *Geral* →
    *GUI*;
-   use-a no campo *Quando ativo* em *Usuários* → *Usuários*, aba *Mídias* de um usuário;
-   use-a para configurar uma coleta de item mais frequente durante o horário de trabalho:

![](../../../../assets/en/manual/config/macros/usermacro_example5.png)

-   use-a na condição de ação *Período de tempo*;
-   ajuste o horário de trabalho em *Administração* → *Macros*,
    se necessário.

[comment]: # ({/2d346656-0f8052f1})

[comment]: # ({3c2ac944-3c2ac944})
##### Exemplo 6

Use a macro de protótipo de host para configurar items para hosts descobertos:

-   em um protótipo de host, defina a macro de usuário {$SNMPVALUE} com
    a macro {\#SNMPVALUE} [descoberta de baixo nível](/manual/config/macros/lld_macros) como valor:

![](../../../../assets/en/manual/config/macros/usermacro_example6.png)

-   atribua o template *Generic SNMPv2* ao protótipo de host;
-   use {$SNMPVALUE} no campo *SNMP OID* dos items do template *Generic SNMPv2*.

[comment]: # ({/3c2ac944-3c2ac944})

[comment]: # ({44ca625a-44ca625a})
#### Contexto de macro de usuário

Veja [macros de usuário com contexto](/manual/config/macros/user_macros_context).

[comment]: # ({/44ca625a-44ca625a})
