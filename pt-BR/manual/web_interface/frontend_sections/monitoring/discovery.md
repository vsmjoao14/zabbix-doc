[comment]: # ({968b5cfd-a637692c})
# 5 Descoberta

[comment]: # ({/968b5cfd-a637692c})

[comment]: # ({1c7924fa-6877d127})
#### Visão geral

Na seção *Monitoramento → Descoberta*, são exibidos os resultados da [descoberta de rede](/manual/discovery/network_discovery). Os dispositivos descobertos são classificados pela regra de descoberta.

![](../../../../../assets/en/manual/web_interface/discovery_status0.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Dispositivo descoberto*|Os dispositivos descobertos são listados, agrupados pela regra de descoberta. Clicar na regra de descoberta exibe o menu da regra contendo o link para o [formulário de configuração](/manual/discovery/network_discovery/rule) da regra de descoberta.|
|*Host monitorado*|Se um dispositivo já estiver sendo monitorado, o nome do host será listado nesta coluna.<br>Clicar no nome do host exibe o [menu do host](/manual/web_interface/menu/host_menu).|
|*Tempo de atividade/inatividade*|A duração do dispositivo sendo descoberto ou perdido após a descoberta anterior é exibida nesta coluna.|
|*Verificação de descoberta*|O estado do serviço individual (verificação de descoberta) para cada dispositivo descoberto é exibido. Uma célula vermelha indica que o serviço está inativo. O tempo de atividade ou inatividade do serviço é incluído dentro da célula.<br>Esta coluna é exibida apenas se o serviço foi encontrado em pelo menos um dispositivo descoberto.|

[comment]: # ({/1c7924fa-6877d127})

[comment]: # ({84099469-84099469})
##### Botões

Os botões do modo de visualização, comuns a todas as seções, estão descritos na
[Monitoramento](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons)
página.

[comment]: # ({/84099469-84099469})

[comment]: # ({8b46b0e3-8b46b0e3})
##### Usando filtro

Você pode usar o filtro para exibir apenas as regras de descoberta que você está
interesse. Para um melhor desempenho de pesquisa, os dados são pesquisados com
macros não resolvidas.

Sem nada selecionado no filtro, todas as regras de descoberta habilitadas são
exibido. Para selecionar uma regra de descoberta específica para exibição, comece a digitar
seu nome no filtro. Todas as regras de descoberta habilitadas correspondentes serão
listados para seleção. Mais de uma regra de descoberta pode ser selecionada.

[comment]: # ({/8b46b0e3-8b46b0e3})
