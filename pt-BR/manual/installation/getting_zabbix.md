[comment]: # ({8d986b3b-8d986b3b})
# 1 Obtendo o Zabbix

[comment]: # ({/8d986b3b-8d986b3b})

[comment]: # ({431cc5dc-74ef7c01})
#### Visão geral

Há quatro formas de obter o Zabbix:

-   Instale-o através dos [pacotes de distribuição](/manual/installation/install_from_packages)
-   Baixe o arquivo fonte mais recente e o [compile você mesmo](/manual/installation/install)
-   Instale a partir dos [contêineres](/manual/installation/containers)
-   Baixe a [aplicação virtual](/manual/appliance)

Para baixar os pacotes de distribuição mais recentes, fontes 
pré-compilados ou a aplicação virtual, acesse a 
[página de download do Zabbix](https://www.zabbix.com/download), onde links diretos para as versões
mais recentes são disponibilizados.

[comment]: # ({/431cc5dc-74ef7c01})

[comment]: # ({a6300164-e88f42af})
#### Obtendo o código-fonte do Zabbix

Existem várias maneiras de obter o código-fonte do Zabbix:

-   Você pode [baixar](https://www.zabbix.com/download_sources#70LTS) as versões estáveis lançadas no site oficial do Zabbix
-   Você pode [baixar](https://www.zabbix.com/developers) builds noturnos na página de desenvolvedores do site oficial do Zabbix
-   Você pode obter a versão de desenvolvimento mais recente do sistema de repositório de código-fonte Git:
    -   O local principal do repositório completo é em <https://git.zabbix.com/scm/zbx/zabbix.git>
    -   O master e os lançamentos suportados também são espelhados no Github em <https://github.com/zabbix/zabbix>

Um cliente Git deve ser instalado para clonar o repositório. O pacote oficial do cliente Git de linha de comando é comumente chamado de **git** nas distribuições. Para instalar, por exemplo, no Debian/Ubuntu, execute:

    sudo apt-get update
    sudo apt-get install git

Para obter todo o código-fonte do Zabbix, altere para o diretório onde deseja colocar o código e execute:

    git clone https://git.zabbix.com/scm/zbx/zabbix.git

[comment]: # ({/a6300164-e88f42af})
