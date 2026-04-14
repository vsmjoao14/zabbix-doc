[comment]: # ({e7ec04e2-13e47fde})
# 4 Pesquisa global

É possível pesquisar o frontend do Zabbix por hosts, grupos de hosts e
modelos.

A caixa de entrada de pesquisa está localizada abaixo do logotipo do Zabbix no menu. O
a pesquisa pode ser iniciada pressionando *Enter* ou clicando no botão
![](../../../assets/en/manual/web_interface/search_icon.png) pesquisa
ícone.

![](../../../assets/en/manual/web_interface/global_search_dropdown.png)

Se houver um host que contenha a string inserida em qualquer parte do
nome, uma lista suspensa aparecerá, listando todos esses hosts (com a correspondência
parte destacada em laranja). A lista suspensa também listará um host se esse
o nome visível do host corresponde ao nome técnico inserido como pesquisa
corda; o host correspondente será listado, mas sem nenhum destaque.

[comment]: # ({/e7ec04e2-13e47fde})

[comment]: # ({9e65e960-5ca91d97})
#### Atributos pesquisáveis

Os hosts podem ser pesquisados pelas seguintes propriedades:

-   Nome do host
-   Nome visível
-   Endereço IP
-   Nome DNS

Os templates podem ser pesquisados por nome ou nome visível. Se você pesquisar por um nome que seja diferente do nome visível (de um template/host), nos resultados da pesquisa ele será exibido abaixo do nome visível entre parênteses.

Os grupos de host e de template podem ser pesquisados por nome. Especificar um grupo pai seleciona implicitamente todos os grupos aninhados.

[comment]: # ({/9e65e960-5ca91d97})

[comment]: # ({8593e5f5-c51d2c6b})
#### Resultados da pesquisa

Os resultados da pesquisa consistem em quatro blocos separados para hosts, grupos de hosts, templates e grupos de templates.

![](../../../assets/en/manual/web_interface/global_search_results.png){width="600"}

É possível recolher/expandir cada bloco individualmente.
A contagem de entradas é exibida na parte inferior de cada bloco, por exemplo, *Exibindo 13 de 13 encontrados*.
Se não houver entradas, a contagem de entradas não é exibida.
O total de entradas exibidas em um bloco é limitado a 100.

Cada entrada fornece links para dados de monitoramento e configuração. Veja a
[lista completa](/manual/web_interface/global_search#links_available) de
links.

Para todos os dados de configuração (como items, triggers, gráficos), a quantidade
de entidades encontradas é exibida por um número ao lado do nome da entidade, em
cinza. **Observe** que, se houver zero entidades, nenhum número será exibido.

Hosts habilitados são exibidos em azul, hosts desabilitados em vermelho.

[comment]: # ({/8593e5f5-c51d2c6b})

[comment]: # ({e709446a-1a40034e})
#### Links disponíveis

Para cada entrada, os seguintes links estão disponíveis:

-   Hosts
    -   Monitoramento
        -   Últimos dados
        -   Problemas
        -   Gráficos
        -   Dashboards do host
        -   Cenários web
    -   Configuração
        -   Items
        -   Triggers
        -   Gráficos
        -   Regras de descoberta
        -   Cenários web


-   Grupos de hosts
    -   Monitoramento
        -   Últimos dados
        -   Problemas
        -   Cenários web
    -   Configuração
        -   Hosts


-   Templates
    -   Configuração
        -   Items
        -   Triggers
        -   Gráficos
        -   Dashboards do template
        -   Regras de descoberta
        -   Cenários web


-   Grupos de templates
    -   Configuração
        -   Templates

[comment]: # ({/e709446a-1a40034e})
