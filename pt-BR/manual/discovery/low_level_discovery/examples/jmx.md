[comment]: # ({1cf00713-386ff732})
# 6 Descoberta de objetos JMX

[comment]: # ({/1cf00713-386ff732})

[comment]: # ({c07df864-c07df864})
#### Visão geral

É possível [descobrir](/manual/discovery/low_level_discovery) todos
JMX MBeans ou atributos MBean ou para especificar um padrão para a descoberta
desses objetos.

É obrigatório entender a diferença entre um MBean e um MBean
atributos para configuração de regras de descoberta. Um MBean é um objeto que
pode representar um dispositivo, um aplicativo ou qualquer recurso que precise ser
gerenciou.

Por exemplo, existe um MBean que representa um servidor web. Seu
atributos são contagem de conexão, contagem de threads, tempo limite de solicitação, http
cache de arquivos, uso de memória, etc.
linguagem abrangente podemos definir uma máquina de café como um MBean que
possui os seguintes atributos a serem monitorados: quantidade de água por xícara,
consumo médio de água por um determinado período de tempo, número de
grãos de café necessários por xícara, grãos de café e tempo de recarga de água, etc.

[comment]: # ({/c07df864-c07df864})

[comment]: # ({b2fd2d1f-ccae3f99})
#### Chave do item

Na configuração da [regra de descoberta](/manual/discovery/low_level_discovery#discovery_rule), selecione **JMX agent** no campo *Tipo*.

Duas chaves de item são suportadas para descoberta de objetos JMX - jmx.discovery\[\] e jmx.get\[\]:

|**Chave do item**|<|<|<|
|-|--------|--------|----------|
|<|Valor de retorno|Parâmetros|Comentário|
|**jmx.discovery**\[<modo de descoberta>,<nome do objeto>,<descrição curta única>\]|<|<|<|
|<|Este item retorna um array JSON com macros LLD descrevendo objetos MBean ou seus atributos.|**modo de descoberta** - um dos seguintes: *attributes* (recuperar atributos JMX MBean, padrão) ou *beans* (recuperar JMX MBeans)<br>**nome do objeto** - padrão de nome do objeto (veja a [documentação](https://docs.oracle.com/javase/7/docs/api/javax/management/ObjectName.html)) identificando os nomes dos MBeans a serem recuperados (vazio por padrão, recuperando todos os beans registrados)<br>**descrição curta única** - uma descrição única que permite múltiplos itens JMX com o mesmo modo de descoberta e nome do objeto no host (opcional)|Exemplos:<br>→ jmx.discovery - recupera todos os atributos JMX MBean<br>→ jmx.discovery\[beans\] - recupera todos os JMX MBeans<br>→ jmx.discovery\[attributes,"\*:type=GarbageCollector,name=\*"\] - recupera todos os atributos do coletor de lixo<br>→ jmx.discovery\[beans,"\*:type=GarbageCollector,name=\*"\] - recupera todos os coletores de lixo<br><br>Existem algumas [limitações](#limitations) sobre quais propriedades MBean este item pode retornar com base nos caracteres limitados que são suportados na geração do nome da macro (os caracteres suportados podem ser descritos pela seguinte expressão regular: `A-Z0-9_\.`). Portanto, por exemplo, para descobrir propriedades MBean com uma palavra hifenizada ou caracteres não ASCII, você precisa usar `jmx.get[]`.|
|**jmx.get**\[<modo de descoberta>,<nome do objeto>,<descrição curta única>\]|<|<|<|
|<|Este item retorna um array JSON com objetos MBean ou seus atributos.<br><br>Comparado ao `jmx.discovery[]` ele não define macros LLD.|**modo de descoberta** - um dos seguintes: *attributes* (recuperar atributos JMX MBean, padrão) ou *beans* (recuperar JMX MBeans)<br>**nome do objeto** - padrão de nome do objeto (veja a [documentação](https://docs.oracle.com/javase/7/docs/api/javax/management/ObjectName.html)) identificando os nomes dos MBeans a serem recuperados (vazio por padrão, recuperando todos os beans registrados)<br>**descrição curta única** - uma descrição única que permite múltiplos itens JMX com o mesmo modo de descoberta e nome do objeto no host (opcional)|Ao usar este item, é necessário definir macros de descoberta de baixo nível personalizadas, apontando para valores extraídos do JSON retornado usando JSONPath.|

::: noteimportant
Se nenhum parâmetro for passado, todos os atributos MBean do JMX serão solicitados. Não especificar parâmetros para a descoberta JMX ou tentar receber todos os atributos para um intervalo amplo como `*:type=*,name=*` pode levar a potenciais problemas de desempenho.
:::

[comment]: # ({/b2fd2d1f-ccae3f99})

[comment]: # ({cbb39bec-dbdbb9bc})
#### Usando jmx.discovery

Este item retorna um objeto JSON com macros de descoberta de baixo nível
descrevendo objetos ou atributos MBean. Por exemplo, na descoberta de
atributos MBean (reformatado para maior clareza):

```json
[
    {
        "{#JMXVALUE}":"0",
        "{#JMXTYPE}":"java.lang.Long",
        "{#JMXOBJ}":"java.lang:type=GarbageCollector,name=PS Scavenge",
        "{#JMXDESC}":"java.lang:type=GarbageCollector,name=PS Scavenge,CollectionCount",
        "{#JMXATTR}":"CollectionCount"
    },
    {
        "{#JMXVALUE}":"0",
        "{#JMXTYPE}":"java.lang.Long",
        "{#JMXOBJ}":"java.lang:type=GarbageCollector,name=PS Scavenge",
        "{#JMXDESC}":"java.lang:type=GarbageCollector,name=PS Scavenge,CollectionTime",
        "{#JMXATTR}":"CollectionTime"
    },
    {
        "{#JMXVALUE}":"true",
        "{#JMXTYPE}":"java.lang.Boolean",
        "{#JMXOBJ}":"java.lang:type=GarbageCollector,name=PS Scavenge",
        "{#JMXDESC}":"java.lang:type=GarbageCollector,name=PS Scavenge,Valid",
        "{#JMXATTR}":"Valid"
    },
    {
        "{#JMXVALUE}":"PS Scavenge",
        "{#JMXTYPE}":"java.lang.String",
        "{#JMXOBJ}":"java.lang:type=GarbageCollector,name=PS Scavenge",
        "{#JMXDESC}":"java.lang:type=GarbageCollector,name=PS Scavenge,Name",
        "{#JMXATTR}":"Name"
    },
    {
        "{#JMXVALUE}":"java.lang:type=GarbageCollector,name=PS Scavenge",
        "{#JMXTYPE}":"javax.management.ObjectName",
        "{#JMXOBJ}":"java.lang:type=GarbageCollector,name=PS Scavenge",
        "{#JMXDESC}":"java.lang:type=GarbageCollector,name=PS Scavenge,ObjectName",
        "{#JMXATTR}":"ObjectName"
    }
]
```

Na descoberta de MBeans (reformatado para maior clareza):

```json
[
    {
        "{#JMXDOMAIN}":"java.lang",
        "{#JMXTYPE}":"GarbageCollector",
        "{#JMXOBJ}":"java.lang:type=GarbageCollector,name=PS Scavenge",
        "{#JMXNAME}":"PS Scavenge"
    }
]

```

[comment]: # ({/cbb39bec-dbdbb9bc})

[comment]: # ({41c7d097-41c7d097})
##### Macros compatíveis

As seguintes macros têm suporte para uso na regra de descoberta
[filtro](/manual/discovery/low_level_discovery#discovery_rule_filter)
e protótipos de itens, gatilhos e gráficos:

|Macro|Descrição|
|-----|-----------|
|Descoberta de atributos MBean|<|
|{\#JMXVALUE}|Valor do atributo.|
|{\#JMXTYPE}|Tipo de atributo.|
|{\#JMXOBJ}|Nome do objeto.|
|{\#JMXDESC}|Nome do objeto incluindo o nome do atributo.|
|{\#JMXATTR}|Nome do atributo.|
|Descoberta de MBeans|<|
|{\#JMXDOMAIN}|domínio MBean. (*Nome reservado Zabbix*)|
|{\#JMXOBJ}|Nome do objeto. (*Nome reservado Zabbix*)|
|{\#JMX<propriedade da chave>}|Propriedades MBean (como {\#JMXTYPE}, {\#JMXNAME}) (consulte [Limitações](#limitations) abaixo).|

[comment]: # ({/41c7d097-41c7d097})

[comment]: # ({9f385f18-8c9889ad})
##### Limitações

Existem algumas limitações associadas ao algoritmo de criação de nomes de macros LLD a partir de nomes de propriedades MBean:

-   os nomes dos atributos são convertidos para maiúsculas
-   os nomes dos atributos são ignorados (nenhuma macro LLD é gerada) se consistirem em caracteres não suportados para nomes de macros LLD. Os caracteres suportados podem ser descritos pela seguinte expressão regular: `A-Z0-9_\.`
-   se um atributo for chamado "obj" ou "domain", eles serão ignorados devido à sobreposição com os valores das propriedades reservadas do Zabbix {\#JMXOBJ} e {\#JMXDOMAIN}

Considere este exemplo de jmx.discovery (com modo "beans"). O MBean tem as seguintes propriedades definidas (algumas das quais serão ignoradas; veja abaixo):

    name=test
    тип=Type
    attributes []=1,2,3
    Name=NameOfTheTest
    domAin=some

Como resultado da descoberta JMX, as seguintes macros LLD serão geradas:

-   {\#JMXDOMAIN} - interna do Zabbix, descrevendo o domínio do MBean
-   {\#JMXOBJ} - interna do Zabbix, descrevendo o objeto MBean
-   {\#JMXNAME} - criada a partir da propriedade "name"

As propriedades ignoradas são:

-   тип : seu nome contém caracteres não suportados (não-ASCII)
-   attributes\[\] : seu nome contém caracteres não suportados (colchetes não são suportados)
-   Name : já está definida (name=test)
-   domAin : é um nome reservado do Zabbix

[comment]: # ({/9f385f18-8c9889ad})

[comment]: # ({396d61ba-905ac1fe})
##### Exemplos

Vamos revisar dois exemplos mais práticos de criação de uma regra de LLD com o
uso de MBean. Para entender melhor a diferença entre uma regra de LLD que coleta
MBeans e uma regra de LLD que coleta atributos de MBean, por favor, veja a tabela a seguir:

|   |   |   |
|---|---|---|
|**MBean1**|**MBean2**|**MBean3**|
|MBean1Attribute1|MBean2Attribute1|MBean3Attribute1|
|MBean1Attribute2|MBean2Attribute2|MBean3Attribute2|
|MBean1Attribute3|MBean2Attribute3|MBean3Attribute3|

[comment]: # ({/396d61ba-905ac1fe})

[comment]: # ({724a4e9c-f7377f35})
##### Exemplo 1: Descobrindo MBeans

Esta regra retornará 3 objetos: a linha superior da coluna: MBean1,
MBean2, MBean3.

Para mais informações sobre objetos, consulte a tabela de [macros
suportadas](/manual/discovery/low_level_discovery/examples/jmx#supported_macros),
seção *Descoberta de MBeans*.

A configuração da regra de descoberta coletando MBeans (sem os atributos)
fica assim:

![lld\_rule\_mbean.png](../../../../../assets/en/manual/discovery/low_level_discovery/lld_rule_mbean.png)

A chave usada aqui:

    jmx.discovery[beans,"*:type=GarbageCollector,name=*"]

Todos os coletores de lixo sem atributos serão descobertos. Como os
coletores de lixo possuem o mesmo conjunto de atributos, podemos usar os
atributos desejados nos protótipos de item da seguinte forma:

![lld\_rule\_mbean\_prototypes.png](../../../../../assets/en/manual/discovery/low_level_discovery/lld_rule_mbean_prototypes.png)

As chaves usadas aqui:

    jmx[{#JMXOBJ},CollectionCount] 
    jmx[{#JMXOBJ},CollectionTime] 
    jmx[{#JMXOBJ},Valid] 

A regra de descoberta LLD resultará em algo próximo a isto (itens são
descobertos para dois coletores de lixo):

![discovery\_rule\_mbean\_3.png](../../../../../assets/en/manual/discovery/low_level_discovery/discovery_rule_mbean_3.png){width="600"}

[comment]: # ({/724a4e9c-f7377f35})

[comment]: # ({3c5773c1-ded9e4d5})
##### Exemplo 2: Descobrindo atributos do MBean

Esta regra retornará 9 objetos com os seguintes campos:
MBean1Attribute1, MBean2Attribute1,
MBean3Attribute1,MBean1Attribute2,MBean2Attribute2, MBean3Attribute2,
MBean1Attribute3, MBean2Attribute3, MBean3Attribute3.

Para mais informações sobre objetos, consulte a tabela de [macros suportadas](/manual/discovery/low_level_discovery/examples/jmx#supported_macros), seção *Descoberta de atributos do MBean*.

A configuração da regra de descoberta coletando atributos do MBean é semelhante à seguinte:

![lld\_rule\_mbean\_attr.png](../../../../../assets/pt/manual/discovery/low_level_discovery/lld_rule_mbean_attr.png)

A chave usada aqui:

    jmx.discovery[attributes,"*:type=GarbageCollector,name=*"]

Todos os coletores de lixo com um único atributo de item serão descobertos.

![lld\_rule\_mbean\_attr\_prototypes.png](../../../../../assets/pt/manual/discovery/low_level_discovery/lld_rule_mbean_attr_prototypes.png)

Neste caso específico, um item será criado a partir do protótipo para cada atributo do MBean. A principal desvantagem desta configuração é que a criação de trigger a partir de protótipos de trigger é impossível, pois há apenas um protótipo de item para todos os atributos. Portanto, esta configuração pode ser usada para coleta de dados, mas não é recomendada para monitoramento automático.

[comment]: # ({/3c5773c1-ded9e4d5})

[comment]: # ({55dac68c-6d62dc78})
#### Usando jmx.get

`jmx.get[]` é semelhante ao item `jmx.discovery[]`, mas não transforma as propriedades do objeto Java em nomes de macros de descoberta de baixo nível e, portanto, pode retornar valores sem as [limitações](#limitations) associadas à geração de nomes de macros LLD, como hífens ou caracteres não ASCII.

Ao usar `jmx.get[]` para descoberta, macros de descoberta de baixo nível podem ser definidas separadamente na guia personalizada de [macro LLD](/manual/discovery/low_level_discovery#discovery_rule) da configuração da regra de descoberta, usando JSONPath para apontar para os valores necessários.

[comment]: # ({/55dac68c-6d62dc78})

[comment]: # ({b087c327-b087c327})
##### Descobrindo MBeans

Item de descoberta: `jmx.get[beans,"com.example:type=*,*"]`

Resposta:

``` {.json}
[
    {
        "object": "com.example:type=Hello,data-src=data-base,ключ=значение",
        "domínio": "com.exemplo",
        "propriedades": {
            "data-src": "base de dados",
            "ключ": "значение",
            "tipo": "Olá"
        }
    },
    {
        "object": "com.example:type=Atomic",
        "domínio": "com.exemplo",
        "propriedades": {
            "tipo": "Atômica"
        }
    }
]
```

[comment]: # ({/b087c327-b087c327})

[comment]: # ({cb2449af-cb2449af})
##### Descobrindo os atributos do MBean

Item de descoberta: `jmx.get[attributes,"com.example:type=*,*"]`

Resposta:

``` {.json}
[
    {
        "object": "com.example:type="*",
        "domínio": "com.exemplo",
        "propriedades": {
            "tipo": "Simples"
        }
    },
    {
        "object": "com.zabbix:type=yes,domain=zabbix.com,data-source=/dev/rand,ключ=значение,obj=true",
        "domínio": "com.zabbix",
        "propriedades": {
            "tipo": "Olá",
            "domínio": "com.exemplo",
            "fonte de dados": "/dev/rand",
            "ключ": "значение",
            "obj": verdadeiro
        }
    }
]
```

[comment]: # ({/cb2449af-cb2449af})
