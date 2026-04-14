[comment]: # ({0e24f32a-7b37d2bb})
# 4 Mapas

[comment]: # ({/0e24f32a-7b37d2bb})

[comment]: # ({20a11f83-20a11f83})
#### Visão geral

Na seção *Monitoramento → Mapas* você pode configurar, gerenciar e visualizar
[mapas de rede](/manual/config/visualization/maps).

Ao abrir esta seção, você verá o último mapa acessado ou uma lista de todos os mapas aos quais você tem acesso.

Todos os mapas podem ser públicos ou privados. Mapas públicos estão disponíveis para todos os usuários, enquanto mapas privados são acessíveis apenas ao seu proprietário e aos usuários com quem o mapa foi compartilhado.

[comment]: # ({/20a11f83-20a11f83})

[comment]: # ({4e46e679-c1cb6946})
#### Listagem de mapas

![](../../../../../assets/en/manual/web_interface/map_list.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do mapa. Clique no nome para [visualizar](/manual/web_interface/frontend_sections/monitoring/maps#viewing_maps) o mapa.|
|*Largura*|A largura do mapa é exibida.|
|*Altura*|A altura do mapa é exibida.|
|*Ações*|Duas ações estão disponíveis:<br>**Propriedades** - define as [propriedades](/manual/config/visualization/maps/map#creating_a_map) gerais do mapa<br>**Editar** - acessa a grade para adicionar [elementos ao mapa](/manual/config/visualization/maps/map#adding_elements)|

Para [configurar](/manual/config/visualization/maps/map#creating_a_map) um
novo mapa, clique no botão *Criar mapa* no canto superior direito.
Para importar um mapa de um arquivo YAML, XML ou JSON, clique no botão
*Importar* no canto superior direito. O usuário que importar o mapa será
definido como seu proprietário.

Dois botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Exportar* - exporta os mapas para um arquivo YAML, XML ou JSON
-   *Excluir* - exclui os mapas

Para usar essas opções, marque as caixas de seleção antes dos respectivos mapas
e clique no botão necessário.

[comment]: # ({/4e46e679-c1cb6946})

[comment]: # ({1d312fad-1d312fad})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os mapas de seu interesse.
Para melhor desempenho de pesquisa, os dados são pesquisados com macros não resolvidas.

[comment]: # ({/1d312fad-1d312fad})

[comment]: # ({a9b8dc1b-a9b8dc1b})
#### Visualizando mapas

Para visualizar um mapa, clique em seu nome na lista de todos os mapas.

![](../../../../../assets/en/manual/web_interface/maps.png){width="600"}

Você pode usar o menu suspenso na barra de título do mapa para selecionar o menor nível de gravidade dos triggers de problema a serem exibidos. A gravidade marcada como *padrão* é o nível definido na configuração do mapa. Se o mapa contiver um submapa, navegar até o submapa manterá a gravidade do mapa de nível superior (exceto se for *Não classificado*, nesse caso, não será passada para o submapa).

[comment]: # ({/a9b8dc1b-a9b8dc1b})

[comment]: # ({3ec152a5-f6436c14})
##### Realce de ícone

Se um elemento do mapa estiver em status de problema, ele será destacado com um círculo redondo. A cor de preenchimento do círculo corresponde à cor de gravidade do problema. Somente problemas no nível de gravidade selecionado ou acima dele serão exibidos com o elemento. Se todos os problemas forem reconhecidos, uma borda verde grossa ao redor do círculo será exibida.

Adicionalmente:

-   um host em [manutenção](/manual/maintenance) é destacado com um quadrado laranja preenchido. Observe que o destaque de manutenção tem prioridade sobre o destaque de gravidade do problema, se o elemento do mapa for um host.
-   um host desabilitado (não monitorado) é destacado com um quadrado cinza preenchido.

O destaque é exibido se a caixa de seleção *Realce de ícone* estiver marcada na [configuração](/manual/config/visualization/maps/map#creating_a_map) do mapa.

[comment]: # ({/3ec152a5-f6436c14})

[comment]: # ({89ad8a4d-89ad8a4d})
##### Marcadores de alteração recente

Triângulos vermelhos apontando para dentro ao redor de um elemento indicam uma alteração recente no status do trigger - uma alteração que ocorreu nos últimos 30 minutos.
Esses triângulos são exibidos se a caixa de seleção *Marcar elementos na alteração do status do trigger* estiver marcada na
[configuração](/manual/config/visualization/maps/map#creating_a_map) do mapa.

[comment]: # ({/89ad8a4d-89ad8a4d})

[comment]: # ({0a65a833-0e0ddb36})
##### Links

Clicar em um elemento do mapa abre um menu com alguns links disponíveis.
Clicar no nome do host exibe o [menu do host](/manual/web_interface/menu/host_menu).

[comment]: # ({/0a65a833-0e0ddb36})

[comment]: # ({7e40007c-8bceddc5})
##### Botões

Os botões à direita oferecem as seguintes opções:

|   |   |
|--|--------|
|![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/edit_map.png)|Ir para a edição do conteúdo do mapa.|
|![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/add_to_fav1.png)|Adicionar o mapa ao widget de favoritos em [Dashboards](/manual/web_interface/frontend_sections/dashboards).|
|![](../../../../../assets/en/manual/web_interface/button_add_fav2.png)|O mapa está no widget de favoritos em [Dashboards](/manual/web_interface/frontend_sections/dashboards). Clique para remover o mapa do widget de favoritos.|

Os botões do modo de visualização, comuns a todas as seções, estão descritos na página
[Monitoramento](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons).

[comment]: # ({/7e40007c-8bceddc5})

[comment]: # ({15da840f-15da840f})
##### Resumo legível em mapas

Uma propriedade oculta "aria-label" está disponível permitindo que as informações do mapa sejam lidas por um leitor de tela. Tanto a descrição geral do mapa quanto a descrição individual dos elementos estão disponíveis, no seguinte formato:

-   para descrição do mapa:
    `<Nome do mapa>, <* de * itens em estado de problema>, <* problemas no total>.`
-   para descrever um elemento com um problema:
    `<Tipo de elemento>, Status <Status do elemento>, <Nome do elemento>, <Descrição do problema>.`
-   para descrever um elemento com múltiplos problemas:
    `<Tipo de elemento>, Status <Status do elemento>, <* problemas>.`
-   para descrever um elemento sem problemas:
    `<Tipo de elemento>, Status <Status do elemento>, <Nome do elemento>.`

Por exemplo, esta descrição está disponível:

    'Rede local, 1 de 6 elementos em estado de problema, 1 problema no total. Host, Status problema, Meu host, O espaço livre em disco é menor que 20% no volume \/. Grupo de hosts, Status ok, Servidores virtuais. Host, Status ok, Servidor 1. Host, Status ok, Servidor 2. Host, Status ok, Servidor 3. Host, Status ok, Servidor 4. '

para o seguinte mapa:

![](../../../../../assets/en/manual/web_interface/map_aria_label.png){width="600"}

[comment]: # ({/15da840f-15da840f})

[comment]: # ({c4642e16-c4642e16})
##### Referenciando um mapa de rede

Os mapas de rede podem ser referenciados tanto pelos parâmetros GET `sysmapid` quanto `mapname`. Por exemplo,

    http://zabbix/zabbix/zabbix.php?action=map.view&mapname=Local%20network

abrirá o mapa com esse nome (Local network).

Se ambos `sysmapid` (ID do mapa) e `mapname` (nome do mapa) forem especificados, `mapname` terá prioridade.

[comment]: # ({/c4642e16-c4642e16})
