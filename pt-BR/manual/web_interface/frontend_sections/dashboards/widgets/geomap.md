[comment]: # ({2444c88a-2091b9ba})
# 8 Geomap

[comment]: # ({/2444c88a-2091b9ba})

[comment]: # ({4603440c-ea309297})
#### Visão geral

O widget de mapa geográfico exibe hosts como marcadores em um mapa geográfico usando a biblioteca de mapas interativos JavaScript de código aberto Leaflet.

::: noteclassic
O Zabbix oferece vários provedores de serviço de tiles de mapa predefinidos e uma opção para adicionar um provedor de serviço de tiles personalizado ou até mesmo hospedar os tiles (configurável em *Administração > Geral > Mapas geográficos* [seção do menu](/manual/web_interface/frontend_sections/administration/general#geographical_maps)).
:::

[comment]: # ({/4603440c-ea309297})

[comment]: # ({8153884d-8e1da957})
Por padrão, o widget exibe todos os hosts habilitados que possuem coordenadas válidas definidas em seu [inventário](/manual/config/hosts/inventory).
É possível configurar o filtro de hosts nos parâmetros do widget.

As coordenadas válidas do host são:

- Latitude: de -90 a 90 (pode ser um número inteiro ou decimal)
- Longitude: de -180 a 180 (pode ser um número inteiro ou decimal)

[comment]: # ({/8153884d-8e1da957})

[comment]: # ({98ed7bd1-08db40dc})
#### Configuração

Para adicionar o widget, selecione *Geomap* como tipo.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/geomap.png)

[comment]: # ({/98ed7bd1-08db40dc})

[comment]: # ({bd432379-e0aba304})
Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione os grupos de hosts a serem exibidos no mapa.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo possui preenchimento automático, portanto, ao começar a digitar o nome de um grupo, será exibida uma lista suspensa com os grupos correspondentes.<br>Se nada for selecionado nos campos *Grupos de hosts* e *Hosts*, todos os hosts com coordenadas válidas serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione os hosts a serem exibidos no mapa.<br>Como alternativa, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo possui preenchimento automático, portanto, ao começar a digitar o nome de um host, será exibida uma lista suspensa com os hosts correspondentes.<br>Se nada for selecionado nos campos *Grupos de hosts* e *Hosts*, todos os hosts com coordenadas válidas serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tags*|Especifique tags para limitar o número de hosts exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados cujos valores de tag contenham a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados cujos valores de tag contenham a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Visualização inicial*|Coordenadas centrais separadas por vírgula e um nível de zoom opcional para exibir quando o widget for carregado inicialmente no formato `<latitude>,<longitude>,<zoom>`<br>Se o zoom inicial for especificado, o widget Geomap será carregado no nível de zoom fornecido. Caso contrário, o zoom inicial será calculado como metade do [zoom máximo](/manual/web_interface/frontend_sections/administration/general#geographical_maps) para o provedor de mapas específico.<br>A visualização inicial será ignorada se a visualização padrão estiver definida (veja abaixo).<br>Exemplos:<br>40.6892494,-74.0466891<br>40.6892494,-122.0466891|

[comment]: # ({/bd432379-e0aba304})

[comment]: # ({67de882a-620ce415})
Os marcadores de host exibidos no mapa têm a cor do problema mais grave do host e a cor verde se um host não tiver problemas.
Clicar em um marcador de host permite visualizar o nome visível do host e o número de
problemas não resolvidos agrupados por gravidade.
Clicar no nome visível abrirá o [menu do host](/manual/web_interface/menu/host_menu).

Os hosts exibidos no mapa podem ser filtrados por gravidade do problema.
Pressione o ícone de filtro no canto superior direito do widget e marque as gravidades necessárias.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/geomap_widget_filter.png)

[comment]: # ({/67de882a-620ce415})

[comment]: # ({8d80d372-e9bb04a4})
É possível aumentar e diminuir o zoom do mapa usando os botões de mais e menos no canto superior esquerdo do widget ou usando a roda de rolagem do mouse ou o touchpad.
Para definir a visualização atual como padrão, clique com o botão direito em qualquer lugar do mapa e selecione *Definir esta visualização como padrão*.
Essa configuração substituirá o parâmetro *Visualização inicial* do widget para o usuário atual.
Para desfazer essa ação, clique com o botão direito novamente em qualquer lugar do mapa e selecione *Redefinir para visualização inicial*.

Quando *Visualização inicial* ou *Visualização padrão* estiver definida, você pode retornar a essa visualização a qualquer momento pressionando o ícone de casa à esquerda.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/geomap_widget3.png)

[comment]: # ({/8d80d372-e9bb04a4})

