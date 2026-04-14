[comment]: # ({c176fd71-2d9d6e33})
# 5 Macros de descoberta de baixo nível

[comment]: # ({/c176fd71-2d9d6e33})

[comment]: # ({210528fe-bb12a85a})
#### Visão geral

Existe um tipo de macro usada dentro da função de [descoberta de baixo nível](/manual/discovery/low_level_discovery) (LLD):

```default
{#MACRO} 
```

É uma macro que é usada em uma regra LLD e retorna valores reais do nome do sistema de arquivos, interface de rede, OID SNMP, etc.

Essas macros podem ser usadas para criar protótipos de entidades (protótipos de item, trigger, gráfico, host e grupo de hosts).
Durante a descoberta de [sistemas de arquivos](/manual/discovery/low_level_discovery/examples/mounted_filesystems), [interfaces de rede](/manual/discovery/low_level_discovery/examples/network_interfaces), [máquinas virtuais](/manual/vm_monitoring), etc., essas macros são substituídas por valores reais e são a base para a criação de entidades reais.

Algumas macros de descoberta de baixo nível já vêm "pré-embaladas" com a função LLD no Zabbix - {\#FSNAME}, {\#FSTYPE}, {\#IFNAME}, {\#SNMPINDEX}, {\#SNMPVALUE}.
No entanto, não é obrigatório aderir a esses nomes ao criar uma regra de descoberta de baixo nível [personalizada](/manual/discovery/low_level_discovery/custom_rules).
Nesse caso, você pode usar qualquer outro nome de macro LLD e referenciar esse nome.

[comment]: # ({/210528fe-bb12a85a})

[comment]: # ({fe3a506a-ab24d69c})
#### Tipos de dados suportados

Ao definir regras de descoberta personalizadas, os valores das propriedades retornados em objetos JSON para macros LLD devem ser um dos seguintes tipos primitivos:

-   string
-   number
-   boolean

Arrays, objetos e valores nulos não são suportados.
Qualquer macro LLD que se refira a esse valor permanecerá não expandida e aparecerá literalmente (por exemplo, `'{#MY_MACRO}'`) durante o pré-processamento e criação do item.

[comment]: # ({/fe3a506a-ab24d69c})

[comment]: # ({fbb2ee48-fc325ce1})
#### Locais suportados

As macros LLD podem ser usadas:

-   no filtro da regra de descoberta de baixo nível
-   para protótipos de item em
    -   nome
    -   parâmetros da chave
    -   unidade
    -   intervalo de atualização^[1](lld_macros#footnotes)^
    -   tempo limite^[1](lld_macros#footnotes)^
    -   período de armazenamento do histórico^[1](lld_macros#footnotes)^
    -   período de armazenamento das tendências^[1](lld_macros#footnotes)^
    -   etapas de pré-processamento do valor do item
    -   OID SNMP
    -   campo do sensor IPMI
    -   expressão de item calculado/agregado, em:
        -   constantes de expressão e parâmetros de função
        -   parâmetros da chave do item
    -   condições de filtro de item agregado (nome do grupo de hosts e nome da tag)
    -   script SSH e script Telnet
    -   consulta SQL de monitoramento de banco de dados
    -   campo endpoint do item JMX
    -   descrição
    -   campo URL do agente HTTP
    -   campo de parâmetros de consulta HTTP do agente HTTP
    -   campo de corpo da requisição do agente HTTP
    -   campo de códigos de status obrigatórios do agente HTTP
    -   campo de chave e valor dos cabeçalhos do agente HTTP
    -   campo de nome de usuário de autenticação HTTP do agente HTTP
    -   campo de senha de autenticação HTTP do agente HTTP
    -   campo de proxy HTTP do agente HTTP
    -   campo de arquivo de certificado SSL HTTP do agente HTTP
    -   campo de arquivo de chave SSL HTTP do agente HTTP
    -   campo de senha da chave SSL HTTP do agente HTTP
    -   tags
-   para protótipos de trigger em
    -   nome
    -   dados operacionais
    -   expressão (apenas em constantes e parâmetros de função)
    -   URL
    -   descrição
    -   tags
-   para protótipos de gráfico em
    -   nome
-   para protótipos de host em
    -   nome
    -   nome visível
    -   campos de interface personalizada: IP, DNS, porta, comunidade SNMP v1/v2, nome de contexto SNMP v3, nome de segurança SNMP v3, senha de autenticação SNMP v3, senha de privacidade SNMP v3
    -   nome do protótipo de grupo de hosts
    -   valor da tag do host
    -   valor da macro do host
    -   (veja a [lista completa](/manual/vm_monitoring/discovery_fields))

Em todos esses locais, exceto no filtro da regra de descoberta de baixo nível, as macros LLD podem ser usadas dentro do contexto de [macro de usuário](/manual/config/macros/user_macros_context) estática.

[comment]: # ({/fbb2ee48-fc325ce1})

[comment]: # ({235132cb-5b26ab61})
#### Usando funções de macro

Funções de macro são suportadas com macros de descoberta de baixo nível (exceto na [regra de descoberta de baixo nível](/manual/discovery/low_level_discovery#filter)), permitindo extrair uma determinada parte do valor da macro usando uma expressão regular.

Por exemplo, você pode querer extrair o nome do cliente e o número da interface da seguinte macro LLD para fins de marcação de eventos:

```default
{#IFALIAS}=customername_1
```

Para isso, a função de macro `regsub` pode ser usada com a macro no campo de valor da tag de evento de um protótipo de trigger:

![](../../../../assets/en/manual/config/macros/lld_macro_function.png)

Observe que vírgulas não são permitidas em [parâmetros de chave](/manual/config/items/item/key#key_parameters) de item não citados, portanto, o parâmetro contendo uma função de macro deve ser citado.
O caractere barra invertida (`\`) deve ser usado para escapar aspas duplas dentro do parâmetro.
Exemplo:

```default
net.if.in["{{#IFALIAS}.regsub(\"(.*)_([0-9]+)\", \1)}",bytes]
```

Para mais informações sobre a sintaxe da função de macro, veja: [Funções de macro](/manual/config/macros/macro_functions)

Funções de macro são suportadas em macros de descoberta de baixo nível desde o Zabbix 4.0.

[comment]: # ({/235132cb-5b26ab61})

[comment]: # ({e463c54b-25a5f07d})
##### Prototipagem de item sem parâmetros de chave

Quando os parâmetros de chave do item não são usados, coloque a macro LLD dentro dos colchetes do parâmetro [item key](/manual/config/items/item/key) `[...]` para que seja tratada como um parâmetro e substituída durante a descoberta:

```default
v_[{#MACRO}]
```

[comment]: # ({/e463c54b-25a5f07d})

[comment]: # ({47156e66-573cd0dc})
##### Notas de rodapé

^**1**^ Nos campos marcados com ^[1](lld_macros#footnotes)^, uma única macro deve preencher todo o campo.
Múltiplas macros em um campo ou macros misturadas com texto não são suportadas.

[comment]: # ({/47156e66-573cd0dc})
