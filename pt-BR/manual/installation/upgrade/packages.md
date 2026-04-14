[comment]: # ({372d583f-490a37c2})
# 2 Atualização a partir de pacotes

[comment]: # ({/372d583f-490a37c2})

[comment]: # ({0a98b19f-0fa07e9f})
#### Visão geral

Esta seção fornece as etapas necessárias para uma [atualização](/manual/installation/upgrade) bem-sucedida usando os pacotes oficiais RPM e DEB fornecidos pelo Zabbix para:

-   [Red Hat Enterprise Linux](/manual/installation/upgrade/packages/rhel)
-   [Debian/Ubuntu](/manual/installation/upgrade/packages/debian_ubuntu)

[comment]: # ({/0a98b19f-0fa07e9f})

[comment]: # ({693bdbfe-69a2013d})
##### Pacotes Zabbix dos repositórios do sistema operacional

Algumas distribuições de sistema operacional (em particular, distribuições baseadas em Debian) fornecem seus próprios pacotes Zabbix.
Esses pacotes **não são suportados pelo Zabbix** e podem estar desatualizados ou sem os recursos e correções de bugs mais recentes.
Recomenda-se usar apenas pacotes oficiais do [Repositório Oficial do Zabbix](https://repo.zabbix.com/).

Se você estiver atualizando a partir de pacotes fornecidos por distribuições de sistema operacional (ou os teve instalados em algum momento), siga este procedimento para mudar para os pacotes oficiais do Zabbix:

1.  Desinstale os pacotes antigos.
2.  Verifique e remova quaisquer arquivos restantes da instalação antiga.
3.  Instale os pacotes oficiais do Zabbix seguindo as [instruções de instalação](https://www.zabbix.com/download) fornecidas pelo Zabbix.

Não faça uma atualização direta, pois isso pode resultar em uma instalação corrompida.

[comment]: # ({/693bdbfe-69a2013d})
