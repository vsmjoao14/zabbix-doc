[comment]: # ({012ab79b-f9e8f670})
# 1 Árvore de serviços

A árvore de serviços é configurada na seção de menu *Serviços -> Serviços*. No canto superior direito, alterne de 
[Visualizar](/manual/web_interface/frontend_sections/services/service#viewing-services) para o modo de Edição.

![](../../../assets/en/manual/config/service_config.png){width=600}

Para [configurar](#service_configuration) um novo serviço, clique no botão
*Criar serviço* no canto superior direito.

Para adicionar rapidamente um serviço filho, você pode, alternativamente, pressionar o ícone de mais ao lado do serviço pai.
Isso abrirá o mesmo formulário de configuração de serviço, mas o parâmetro *Serviços pai* será preenchido automaticamente.

[comment]: # ({/012ab79b-f9e8f670})

[comment]: # ({02d9ab67-6faf3b84})
### Configuração do serviço

Na aba **Serviço**, especifique os parâmetros necessários do serviço:

![](../../../assets/en/manual/web_interface/service.png){width=600}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

|Parâmetro|Descrição|
|--|--------|
|_**Nome**_|Nome do serviço.|
|_**Serviços pai**_|Serviços pai aos quais o serviço pertence.<br> Deixe este campo vazio se você estiver adicionando o serviço de nível mais alto.<br> Um serviço pode ter vários serviços pai. Neste caso, ele será exibido na árvore de serviços sob cada um dos serviços pai.  |
|_**Tags de problema**_|Especifique tags para mapear os dados do problema ao serviço.<br>Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br>Existem dois operadores disponíveis para cada condição:<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas)<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, diferencia maiúsculas de minúsculas)|
|_**Ordem de classificação**_|Ordem de classificação para exibição, o menor vem primeiro.|
|_**Regra de cálculo de status**_|Regra para calcular o status do serviço:<br>**Mais crítico se todos os filhos tiverem problemas** - o problema mais crítico nos serviços filhos é usado para colorir o status do serviço, se todos os filhos tiverem problemas<br>**Mais crítico dos serviços filhos** - o problema mais crítico nos serviços filhos é usado para colorir o status do serviço<br>**Definir status como OK** - não calcula o status do serviço<br>Regras adicionais de cálculo de status podem ser configuradas nas opções de [configuração avançada](#advanced-configuration).|
|_**Descrição**_|Descrição do serviço.|
|_**Criado em**_|A hora em que o serviço foi criado; exibido ao editar um serviço existente.|
|_**Configuração avançada**_|Clique no rótulo *Configuração avançada* para exibir as opções de [configuração avançada](#advanced-configuration).|

[comment]: # ({/02d9ab67-6faf3b84})

[comment]: # ({5c73872f-23bc31ba})
#### Configuração avançada

![](../../../assets/en/manual/web_interface/service_a.png){width=600}

|Parâmetro|Descrição|
|--|--------|
|_**Regras adicionais**_|Clique em *Adicionar* para configurar regras adicionais de cálculo de status.|
|*Definir status como*|Defina o status do serviço como *OK* (padrão), *Não classificado*, *Informação*, *Aviso*, *Média*, *Alta* ou *Desastre* em caso de correspondência de condição.|
|*Condição*|Selecione a condição para serviços filhos diretos:<br>**se pelo menos (N) serviços filhos tiverem status (Status) ou superior**<br>**se pelo menos (N%) dos serviços filhos tiverem status (Status) ou superior**<br>**se menos de (N) serviços filhos tiverem status (Status) ou inferior**<br>**se menos de (N%) dos serviços filhos tiverem status (Status) ou inferior**<br>**se o peso dos serviços filhos com status (Status) ou superior for pelo menos (W)**<br>**se o peso dos serviços filhos com status (Status) ou superior for pelo menos (N%)**<br>**se o peso dos serviços filhos com status (Status) ou inferior for menor que (W)**<br>**se o peso dos serviços filhos com status (Status) ou inferior for menor que (N%)** <br><br> Se várias condições forem especificadas e a situação corresponder a mais de uma condição, a maior gravidade será definida.|
|*N (W)*|Defina o valor de N ou W (1-100000), ou N% (1-100) na condição.|
|*Status*|Selecione o valor de *Status* na condição: *OK* (padrão), *Não classificado*, *Informação*, *Aviso*, *Média*, *Alta* ou *Desastre*.|
|_**Regra de propagação de status**_|Regra para propagar o status do serviço para o serviço pai:<br>**Como está** - o status é propagado sem alteração<br>**Aumentar em** - você pode aumentar o status propagado em 1 a 5 níveis de gravidade<br>**Diminuir em** - você pode diminuir o status propagado em 1 a 5 níveis de gravidade<br>**Ignorar este serviço** - o status não é propagado para o serviço pai<br>**Status fixo** - o status é propagado estaticamente, ou seja, sempre o mesmo|
|_**Peso**_|Peso do serviço (inteiro no intervalo de 0 (padrão) a 1000000).|

:::noteclassic
Regras adicionais de cálculo de status só podem ser usadas para aumentar o nível de gravidade em relação ao nível calculado de acordo com o parâmetro principal *Regra de cálculo de status*. Se, de acordo com as regras adicionais, o status deve ser Aviso, mas de acordo com a *Regra de cálculo de status* o status é Desastre - o serviço terá status Desastre.
:::

[comment]: # ({/5c73872f-23bc31ba})

[comment]: # ({c613d9ab-eb22558f})
A aba **Tags** contém [tags de nível de serviço](#service-tags). As tags de nível de serviço são usadas para identificar um serviço. As tags desse tipo não são usadas para mapear problemas para o serviço (para isso, use as *[Tags de problema](#problem-tags)* da primeira aba).

A aba **Serviços filhos** permite especificar serviços dependentes.
Clique em *Adicionar* para adicionar um serviço da lista de serviços existentes. Se você quiser adicionar um novo serviço filho, salve este serviço primeiro, depois clique no ícone de mais ao lado do serviço que você acabou de criar.

[comment]: # ({/c613d9ab-eb22558f})

[comment]: # ({2155bf29-cbeb5931})
### Tags
Existem dois tipos diferentes de tags em serviços:

 - Tags de serviço
 - Tags de problema

#### Tags de serviço

As tags de serviço são usadas para associar serviços a [ações de serviço](/manual/config/notifications/action) e [SLAs](/manual/it_services/sla). Essas tags são especificadas na aba *Tags* da configuração do serviço.
Para o mapeamento de SLAs, é usada a lógica *OU*: um serviço será mapeado para um SLA se tiver pelo menos uma tag correspondente.
Nas ações de serviço, as regras de mapeamento são configuráveis e podem usar lógica *E*, *OU* ou *E/OU*.

![](../../../assets/en/manual/config/service_tags.png)

[comment]: # ({/2155bf29-cbeb5931})

[comment]: # ({4de853b6-b5d55da8})
#### Tags de problema

As tags de problema são usadas para correlacionar problemas e serviços. Essas tags são especificadas na aba principal de configuração do serviço.

Apenas serviços filhos do nível mais baixo da hierarquia podem ter tags de problema definidas e serem correlacionados diretamente a problemas. Se as tags de problema corresponderem,
o status do serviço mudará para o mesmo status do problema. No caso de vários problemas, um serviço terá o status do mais severo. O status de um
serviço pai é então calculado com base nos status dos serviços filhos de acordo com as regras de cálculo de status.

Se várias tags forem especificadas, a lógica *E* é usada: um problema deve ter todas as tags
especificadas na configuração do serviço para ser mapeado para o serviço.

![](../../../assets/en/manual/config/problem_tags.png)

:::noteclassic
Um problema no Zabbix herda tags de toda a cadeia de templates, hosts, items, cenários web e triggers. Qualquer uma dessas tags pode ser usada para correlacionar problemas a serviços.
:::

[comment]: # ({/4de853b6-b5d55da8})

[comment]: # ({3d44f431-637a1377})
*Exemplo:*

O problema *Web camera 3 is down* possui as tags `type:video-surveillance`, `floor:1` e `name:webcam-3` e status *Warning*

O serviço **Web camera 3** possui apenas a tag de problema especificada: `name:webcam-3`  

   ![](../../../assets/en/manual/config/services_example_tags.png)
   
O status do serviço mudará de *OK* para *Warning* quando este problema for detectado.

Se o serviço **Web camera 3** tivesse as tags de problema `name:webcam-3` e `floor:2`, seu status não seria alterado quando o problema fosse detectado, porque as condições seriam atendidas apenas parcialmente.

[comment]: # ({/3d44f431-637a1377})

[comment]: # ({3e17fdce-95d1a0ea})
### Modificando serviços existentes

:::noteclassic
Os botões descritos abaixo são visíveis apenas quando a seção *Serviços* está no modo de Edição.
:::

Para editar um serviço existente, pressione o ícone de lápis ao lado do serviço.

Para clonar um serviço existente, pressione o ícone de lápis para abrir sua configuração e, em seguida, pressione o botão Clonar. Quando um serviço é clonado, seus links de pai são preservados, enquanto os links de filho não.

Para excluir um serviço, pressione o ícone `x` ao lado dele. Ao excluir um serviço pai, seus serviços filhos não serão excluídos e passarão para um nível acima na árvore de serviços (os filhos de 1º nível terão o mesmo nível do serviço pai excluído).

Dois botões abaixo da lista de serviços oferecem algumas opções de edição em massa:

-   *Atualização em massa* - atualiza em massa as propriedades do serviço
-   *Excluir* - exclui os serviços

Para usar essas opções, marque as caixas de seleção antes dos respectivos serviços e clique no botão desejado.

[comment]: # ({/3e17fdce-95d1a0ea})
