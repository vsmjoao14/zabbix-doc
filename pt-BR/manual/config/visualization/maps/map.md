[comment]: # ({825145a8-825145a8})
# 1 Configurando um mapa de rede

[comment]: # ({/825145a8-825145a8})

[comment]: # ({11de3571-b1737d97})
#### Visão geral

Configurar um mapa no Zabbix requer que você primeiro crie um mapa definindo seus parâmetros gerais e, em seguida, comece a preencher o mapa real com elementos e seus links.

Você pode preencher o mapa com elementos que podem ser um host, um grupo de hosts, um trigger, uma imagem ou outro mapa.

Ícones são usados para representar elementos do mapa. Você pode definir as informações que serão exibidas com os ícones e definir que problemas recentes sejam exibidos de uma maneira especial. Você pode vincular os ícones e definir informações a serem exibidas nos links.

Você pode adicionar URLs personalizadas para serem acessadas ao clicar nos ícones. Assim, você pode vincular um ícone de host às propriedades do host ou um ícone de mapa a outro mapa.

A contagem de problemas nos mapas é exibida apenas para problemas de causa.

Os mapas são gerenciados em *Monitoramento* > *[Mapas](/manual/web_interface/frontend_sections/monitoring/maps)*, onde podem ser configurados, gerenciados e visualizados. Na visualização de monitoramento, você pode clicar nos ícones e aproveitar os links para alguns scripts e URLs.

Os mapas de rede são baseados em gráficos vetoriais (SVG).

[comment]: # ({/11de3571-b1737d97})

[comment]: # ({d3a50f08-8ca16024})
#### Mapas públicos e privados

Todos os usuários no Zabbix (incluindo usuários não administradores) podem criar mapas de rede.
Os mapas têm um proprietário - o usuário que os criou. Os mapas podem ser tornados públicos
ou privados.

-   *Mapas públicos* são visíveis para todos os usuários, embora, para vê-los, o usuário
    deva ter permissão de leitura para pelo menos um elemento do mapa. Mapas públicos podem
    ser editados caso um usuário/grupo de usuários tenha permissões de leitura e escrita para
    este mapa e pelo menos permissões de leitura para todos os elementos do
    mapa correspondente, incluindo triggers nos links.

```{=html}
<!-- -->
```
-   *Mapas privados* são visíveis apenas para seu proprietário e para os usuários/grupos de usuários
    com os quais o mapa é [compartilhado](/manual/config/visualization/maps/map#sharing)
    pelo proprietário. Usuários regulares (não Super administradores) só podem compartilhar
    com os grupos aos quais pertencem e usuários que pertencem a esses grupos. Usuários com nível de administrador podem
    ver mapas privados independentemente de serem o proprietário ou pertencerem à
    lista de usuários compartilhados. Mapas privados podem ser editados pelo proprietário do mapa
    e caso um usuário/grupo de usuários tenha permissões de leitura e escrita para este
    mapa e pelo menos permissões de leitura para todos os elementos do
    mapa correspondente, incluindo triggers nos links.

Elementos do mapa para os quais o usuário não tem permissão de leitura são
exibidos com um ícone acinzentado e todas as informações textuais sobre o
elemento são ocultadas. No entanto, o rótulo do trigger é visível mesmo que o
usuário não tenha permissão para o trigger.

Para adicionar um elemento ao mapa, o usuário também deve ter pelo menos permissão de leitura para o elemento.

[comment]: # ({/d3a50f08-8ca16024})

[comment]: # ({4855f693-2202cec4})
#### Criando um mapa

Para criar um mapa, faça o seguinte:

-   Vá para *Monitoramento > Mapas*
-   Vá para a visualização com todos os mapas
-   Clique em *Criar mapa*

Você também pode usar o botão *Clonar* no formulário de configuração de um mapa existente para criar um novo mapa.
Este mapa terá todas as propriedades do mapa existente, incluindo atributos gerais de layout, bem como os elementos do mapa existente.

A aba **Mapa** contém os atributos gerais do mapa:

![](../../../../../assets/en/manual/config/visualization/map_config.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Atributos gerais do mapa:

|Parâmetro|Descrição|
|--|--------|
|*Proprietário*|Nome do proprietário do mapa.|
|*Nome*|Nome único do mapa.|
|*Largura*|Largura do mapa em pixels.|
|*Altura*|Altura do mapa em pixels.|
|*Imagem de fundo*|Usar imagem de fundo:<br>**Sem imagem** - sem imagem de fundo (fundo branco)<br>**Imagem** - imagem selecionada para ser usada como imagem de fundo. Nenhum redimensionamento é realizado. Você pode usar um mapa geográfico ou qualquer outra imagem para aprimorar seu mapa.|
|*Mapeamento automático de ícones*|Você pode definir o uso de um mapeamento automático de ícones, configurado em *Administração → Geral → Mapeamento de ícones*. O mapeamento de ícones permite mapear certos ícones para determinados campos de inventário do host.|
|*Destaque de ícone*|Se você marcar esta caixa, os elementos do mapa serão destacados.<br>Elementos com um trigger ativo receberão um fundo circular, na mesma cor do trigger de maior severidade. Além disso, uma linha verde grossa será exibida ao redor do círculo se todos os problemas forem reconhecidos.<br>Elementos com status "desabilitado" ou "em manutenção" receberão um fundo quadrado, cinza e laranja, respectivamente.<br>Veja também: [Visualizando mapas](/manual/web_interface/frontend_sections/monitoring/maps#viewing_maps)|
|*Marcar elementos na mudança de status do trigger*|Uma mudança recente no status do trigger (problema recente ou resolução) será destacada com marcadores (triângulos vermelhos apontando para dentro) nos três lados do ícone do elemento que estiverem livres do rótulo. Os marcadores são exibidos por 30 minutos.|
|*Exibir problemas*|Selecione como os problemas são exibidos com um elemento do mapa:<br>**Expandir problema único** - se houver apenas um problema, o nome do problema é exibido. Caso contrário, o número total de problemas é exibido.<br>**Número de problemas** - o número total de problemas é exibido<br>**Número de problemas e expandir o mais crítico** - o nome do problema mais crítico e o número total de problemas são exibidos.<br>'Mais crítico' é determinado com base na severidade do problema e, se igual, no ID do evento do problema (ID maior ou problema mais recente exibido primeiro). Para um *elemento de mapa de trigger* é baseado na severidade do problema e, se igual, na posição do trigger na lista de triggers. No caso de vários problemas do mesmo trigger, o mais recente será exibido.|
|*Rótulos avançados*|Se você marcar esta caixa, poderá definir tipos de rótulos separados para tipos de elementos separados.|
|*Tipo de rótulo do elemento do mapa*|Tipo de rótulo usado para elementos do mapa:<br>**Rótulo** - rótulo do elemento do mapa<br>**Endereço IP** - endereço IP<br>**Nome do elemento** - nome do elemento (por exemplo, nome do host)<br>**Apenas status** - apenas status (OK ou PROBLEMA)<br>**Nada** - nenhum rótulo é exibido|
|*Localização do rótulo do elemento do mapa*|Localização do rótulo em relação ao elemento do mapa:<br>**Inferior** - abaixo do elemento do mapa<br>**Esquerda** - à esquerda<br>**Direita** - à direita<br>**Superior** - acima do elemento do mapa|
|*Exibição de problemas*|Exibir a contagem de problemas como:<br>**Todos** - a contagem total de problemas será exibida<br>**Separados** - a contagem de problemas não reconhecidos será exibida separadamente como um número da contagem total de problemas<br>**Apenas não reconhecidos** - apenas a contagem de problemas não reconhecidos será exibida|
|*Severidade mínima do trigger*|Problemas abaixo do nível mínimo de severidade selecionado não serão exibidos no mapa.<br>Por exemplo, com *Aviso* selecionado, alterações com triggers de nível *Informação* e *Não classificado* não serão refletidas no mapa.|
|*Mostrar problemas suprimidos*|Marque a caixa para exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host.|
|*URLs*|URLs (até 2048 caracteres) para cada tipo de elemento podem ser definidas. Um rótulo para a URL também pode ser definido. Eles serão exibidos como links quando um usuário clicar no elemento no modo de visualização do mapa.<br>Macros podem ser usadas em nomes e valores de URLs de mapas. Para uma lista completa, consulte [macros suportadas](/manual/appendix/macros/supported_by_location) e pesquise por 'nomes e valores de URLs de mapas'.|

[comment]: # ({/4855f693-2202cec4})

[comment]: # ({d27196d6-01e19658})
#### Compartilhamento

A guia **Compartilhamento** contém o tipo de mapa, bem como as opções de compartilhamento
(grupos de usuários, usuários) para mapas privados:

![](../../../../../assets/en/manual/config/visualization/map_config2.png)

|Parâmetro|Descrição|
|--|--------|
|*Tipo*|Selecione o tipo de mapa:<br>**Privado** - o mapa é visível apenas para grupos de usuários e usuários selecionados<br>**Público** - o mapa é visível para todos|
|*Lista de compartilhamento de grupos de usuários*|Selecione os grupos de usuários que terão acesso ao mapa.<br>Você pode permitir acesso somente leitura ou leitura e gravação.|
|*Lista de compartilhamento de usuários*|Selecione os usuários que terão acesso ao mapa.<br>Você pode permitir acesso somente leitura ou leitura e gravação.|

Ao clicar em *Adicionar* para salvar este mapa, você criou um mapa vazio
com um nome, dimensões e algumas preferências. Agora você precisa adicionar
alguns elementos. Para isso, clique em *Editar* na lista de mapas para abrir
a área editável.

[comment]: # ({/d27196d6-01e19658})

[comment]: # ({39efe0a6-3ed51336})
#### Adicionando elementos

Para adicionar um elemento, clique em *Adicionar* ao lado de `Elemento do mapa`. O novo elemento aparecerá no canto superior esquerdo do mapa. Arraste e solte-o onde desejar.

Observe que, com a opção Grade "Ligada", os elementos sempre se alinharão à grade (você pode escolher vários tamanhos de grade no menu suspenso, além de ocultar/exibir a grade). Se quiser posicionar elementos em qualquer lugar sem alinhamento, altere a opção para "Desligada". (Você pode alinhar elementos aleatórios à grade posteriormente, clicando em *Alinhar elementos do mapa*.)

Agora que você já tem alguns elementos no lugar, talvez queira começar a diferenciá-los dando nomes, etc. Ao clicar no elemento, um formulário é exibido e você pode definir o tipo de elemento, dar um nome, escolher um ícone diferente, etc.

![](../../../../../assets/en/manual/config/visualization/map_element.png){width="600"}

Atributos do elemento do mapa:

|Parâmetro|Descrição|
|--|--------|
|*Tipo*|Tipo do elemento:<br>**Host** - ícone representando o status de todos os triggers do host selecionado<br>**Mapa** - ícone representando o status de todos os elementos de um mapa<br>**Trigger** - ícone representando o status de um ou mais triggers<br>**[Grupo de hosts](/manual/config/visualization/maps/host_groups)** - ícone representando o status de todos os triggers de todos os hosts pertencentes ao grupo selecionado<br>**Imagem** - um ícone, não vinculado a nenhum recurso|
|*Rótulo*|Rótulo do ícone, qualquer string.<br>Macros e strings multilinha podem ser usadas.<br>Expressões de [macros](/manual/appendix/macros/supported_by_location) são suportadas neste campo, mas apenas com as funções `avg`, `last`, `min` e `max`, com o tempo como parâmetro (por exemplo, `{?avg(/host/key,1h)}`).<br>Para uma lista completa de macros suportadas, consulte [macros suportadas](/manual/appendix/macros/supported_by_location) e pesquise por 'rótulos de elementos do mapa'.|
|*Localização do rótulo*|Localização do rótulo em relação ao ícone:<br>**Padrão** - localização padrão do rótulo do mapa<br>**Inferior** - abaixo do ícone<br>**Esquerda** - à esquerda<br>**Direita** - à direita<br>**Superior** - acima do ícone|
|*Host*|Informe o host se o tipo de elemento for 'Host'. Este campo é autocompletável, então ao começar a digitar o nome de um host será exibida uma lista suspensa de hosts correspondentes. Role para baixo para selecionar. Clique em 'x' para remover o selecionado.|
|*Mapa*|Selecione o mapa se o tipo de elemento for 'Mapa'. Este campo é autocompletável, então ao começar a digitar o nome de um mapa será exibida uma lista suspensa de mapas correspondentes. Role para baixo para selecionar. Clique em 'x' para remover o selecionado.|
|*Triggers*|Se o tipo de elemento for 'Trigger', selecione um ou mais triggers no campo *Novos triggers* abaixo e clique em *Adicionar*.<br>A ordem dos triggers selecionados pode ser alterada, mas apenas dentro da mesma severidade de triggers. A seleção de múltiplos triggers também afeta a resolução de macros {HOST.\*} tanto nos modos de edição quanto de visualização.<br>No modo de edição, as primeiras macros {HOST.\*} exibidas serão resolvidas dependendo do primeiro trigger na lista (com base na severidade do trigger).<br>O modo de visualização depende do parâmetro [Exibir problemas](/manual/config/visualization/maps/map#creating_a_map) nos atributos gerais do mapa:<br>- Se o modo *Expandir único problema* for escolhido, as primeiras macros {HOST.\*} exibidas serão resolvidas dependendo do último trigger de problema detectado (não importando a severidade) ou do primeiro trigger na lista (caso nenhum problema seja detectado).<br>- Se o modo *Número de problemas e expandir o mais crítico* for escolhido, as primeiras macros {HOST.\*} exibidas serão resolvidas dependendo da severidade do trigger.<br>|
|*Grupo de hosts*|Informe o grupo de hosts se o tipo de elemento for 'Grupo de hosts'. Este campo é autocompletável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes. Role para baixo para selecionar. Clique em 'x' para remover o selecionado.|
|*Tags*|Especifique tags para limitar o número de problemas exibidos no widget. É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas)<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contenham a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>**Não existe** - exclui os nomes de tags especificados<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas)<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contenham a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou<br>**Ou** - basta que uma condição seja atendida<br>Este campo está disponível para os tipos de elemento host e grupo de hosts.|
|*Seleção automática de ícone*|Neste caso, um mapeamento de ícone será usado para determinar qual ícone exibir.|
|*Ícones*|Você pode escolher exibir ícones diferentes para o elemento nestes casos: padrão, problema, manutenção, desabilitado.|
|*Coordenada X*|Coordenada X do elemento do mapa.|
|*Coordenada Y*|Coordenada Y do elemento do mapa.|
|*URLs*|URLs específicas do elemento (até 2048 caracteres) podem ser definidas para o elemento. Um rótulo para a URL também pode ser definido. Elas serão exibidas como links quando um usuário clicar no elemento no modo de visualização do mapa. Se o elemento tiver suas próprias URLs e houver URLs em nível de mapa para seu tipo definidas, elas serão combinadas no mesmo menu.<br>Macros podem ser usadas em nomes e valores de elementos do mapa. Para uma lista completa, consulte [macros suportadas](/manual/appendix/macros/supported_by_location) e pesquise por 'nomes e valores de URL do mapa'.|

::: noteimportant
Os elementos adicionados não são salvos automaticamente. Se você
navegar para fora da página, todas as alterações podem ser perdidas.

Portanto, é uma boa ideia clicar no botão **Atualizar** no canto superior direito. Uma vez clicado, as alterações são salvas independentemente do que você
escolher no pop-up seguinte.

As opções de grade selecionadas também são salvas com cada mapa.
:::

[comment]: # ({/39efe0a6-3ed51336})

[comment]: # ({e720d30b-e720d30b})
#### Selecionando elementos

Para selecionar elementos, selecione um e, em seguida, mantenha pressionado *Ctrl* para selecionar o
outras.

Você também pode selecionar vários elementos arrastando um retângulo na
área editável e selecionando todos os elementos nela.

Depois de selecionar mais de um elemento, a forma de propriedade do elemento muda
para o modo de atualização em massa para que você possa alterar os atributos de
elementos de uma só vez. Para fazer isso, marque o atributo usando a caixa de seleção e
insira um novo valor para ele. Você pode usar macros aqui (por exemplo,
{HOST.NAME} para o rótulo do elemento).

![](../../../../../assets/en/manual/config/visualization/map_update.png){width="600"}

[comment]: # ({/e720d30b-e720d30b})

[comment]: # ({55e2211e-d9136de4})
#### Ligando elementos

Depois de colocar alguns elementos no mapa, é hora de começar a ligá-los.
Para ligar dois elementos, você deve primeiro selecioná-los. Com os elementos
selecionados, clique em *Adicionar* ao lado de Link.

Com um link criado, o formulário de elemento único agora contém uma seção adicional
*Links*. Clique em *Editar* para editar os atributos do link.

![](../../../../../assets/en/manual/config/visualization/map_links.png){width="600"}

Atributos do link:

|Parâmetro|Descrição|
|--|--------|
|*Rótulo*|Rótulo que será exibido sobre o link.<br>Expressões [macros](/manual/appendix/macros/supported_by_location) são suportadas neste campo, mas apenas com as funções `avg`, `last`, `min` e `max`, com o tempo como parâmetro (por exemplo, `{?avg(/host/key,1h)}`).|
|*Conectar a*|O elemento ao qual o link se conecta.|
|*Tipo (OK)*|Estilo padrão do link:<br>**Linha** - linha simples<br>**Linha em negrito** - linha em negrito<br>**Pontos** - pontos<br>**Linha tracejada** - linha tracejada|
|*Cor (OK)*|Cor padrão do link.|
|*[Indicadores de link](links)*|Lista de triggers vinculados ao link. Caso um trigger tenha status PROBLEM, seu estilo será aplicado ao link.|

[comment]: # ({/55e2211e-d9136de4})

[comment]: # ({726a54c2-726a54c2})
#### Movendo e copiando e colando elementos

Vários elementos selecionados podem ser **movidos** para outro lugar no mapa
clicando em um dos elementos selecionados, mantendo pressionado o mouse
botão e movendo o cursor para o local desejado.

Um ou mais elementos podem ser **copiados** selecionando os elementos e, em seguida,
clicando em um elemento selecionado com o botão direito do mouse e selecionando
*Copiar* do menu.

![](../../../../../assets/en/manual/config/visualization/map_copy.png){width="600"}

Para colar os elementos, clique em uma área do mapa com o botão direito do mouse
e selecione *Colar* no menu. O *Colar sem links externos*
opção irá colar os elementos retendo apenas os links que estão entre
os elementos selecionados.

Copiar e colar funciona na mesma janela do navegador. Atalhos do teclado
não são suportados.

[comment]: # ({/726a54c2-726a54c2})

[comment]: # ({31a59fea-26543c2f})
#### Adicionando formas

Além dos elementos do mapa, também é possível adicionar algumas formas.
As formas não são elementos do mapa; são apenas uma representação visual. Por
exemplo, uma forma de retângulo pode ser usada como fundo para agrupar alguns
hosts. É possível adicionar formas de retângulo e elipse.

Para adicionar uma forma, clique em *Adicionar* ao lado de Forma. A nova forma aparecerá
no canto superior esquerdo do mapa. Arraste e solte onde quiser.

Uma nova forma é adicionada com cores padrão. Ao clicar na forma, um
formulário é exibido e você pode personalizar a aparência da forma, adicionar texto,
etc.

![](../../../../../assets/en/manual/config/visualization/map_shape.png){width="600"}

Para selecionar formas, selecione uma e depois mantenha pressionada a tecla *Ctrl* para selecionar as
outras. Com várias formas selecionadas, propriedades comuns podem ser atualizadas em massa,
da mesma forma que com os elementos.

É possível adicionar texto nas formas. Expressões
[macros](/manual/appendix/macros/supported_by_location) são suportadas no
texto, mas apenas com as funções `avg`, `last`, `min` e `max`, com
tempo como parâmetro (por exemplo, `{?avg(/host/key,1h)}`).

Para exibir apenas texto, a forma pode ser tornada invisível removendo a
borda da forma (selecione 'Nenhuma' no campo *Borda*). Por exemplo, observe
como a macro {MAP.NAME}, visível na captura de tela acima, é
na verdade uma forma de retângulo com texto, que pode ser vista ao clicar na
macro:

![](../../../../../assets/en/manual/config/visualization/map_name_macro.png)

{MAP.NAME} é resolvida para o nome do mapa configurado ao visualizar o mapa.

Se hiperlinks forem usados no texto, eles se tornam clicáveis ao visualizar
o mapa.

A quebra de linha para texto está sempre "ativada" dentro das formas. No entanto, dentro de uma
elipse, as linhas são quebradas como se a elipse fosse um retângulo.
A quebra de palavras não é implementada, portanto, palavras longas (palavras que não cabem
na forma) não são quebradas, mas são mascaradas (na página de edição do mapa) ou cortadas
(em outras páginas com mapas).

[comment]: # ({/31a59fea-26543c2f})

[comment]: # ({ef42602b-ef42602b})
#### Adicionando linhas

Além das formas, também é possível adicionar algumas linhas. As linhas podem
ser usado para vincular elementos ou formas em um mapa.

Para adicionar uma linha, clique em *Adicionar* ao lado de Forma. Uma nova forma aparecerá em
no canto superior esquerdo do mapa. Selecione-o e clique em *Linha* no
formulário de edição para alterar a forma em uma linha. Em seguida, ajuste a linha
propriedades, como tipo de linha, largura, cor, etc.

![map\_line.png](../../../../../assets/en/manual/config/visualization/map_line.png){width="600"}

[comment]: # ({/ef42602b-ef42602b})

[comment]: # ({5750972e-1b4ca573})
#### Ordenando formas e linhas

Para trazer uma forma para frente da outra (ou vice-versa), clique na forma com o botão direito do mouse para abrir o menu de formas do mapa.

![](../../../../../assets/en/manual/config/visualization/map_shape_menu.png)

[comment]: # ({/5750972e-1b4ca573})
