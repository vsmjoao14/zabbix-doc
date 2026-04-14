[comment]: # ({8e572e45-8e572e45})
# 9 Serviço da Web

[comment]: # ({/8e572e45-8e572e45})

[comment]: # ({cee119a2-cac50ff6})
#### Visão geral

O serviço web do Zabbix é um processo utilizado para comunicação com serviços web externos.
Atualmente, o serviço web do Zabbix é utilizado para gerar e enviar [relatórios agendados](/manual/config/reports), com planos para adicionar funcionalidades adicionais no futuro.

O servidor Zabbix conecta-se ao serviço web via HTTP(S).
O serviço web do Zabbix requer que o [Google Chrome](/manual/installation/requirements#web-service) esteja instalado no mesmo host;
em algumas distribuições, o serviço também pode funcionar com o Chromium (consulte [problemas conhecidos](/manual/installation/known_issues#chromium_for_zabbix_web_service_on_ubuntu_20)).

[comment]: # ({/cee119a2-cac50ff6})

[comment]: # ({93b548d8-704910f2})
#### Instalação

O pacote oficial zabbix-web-service está disponível no [repositório Zabbix](https://repo.zabbix.com/zabbix/).

Para compilar o Zabbix web service [a partir do código-fonte](/manual/installation/install#installing_zabbix_web_service), especifique a opção de configuração `--enable-webservice`.

Para configurar o Zabbix web service, atualize os parâmetros do arquivo de configuração [`zabbix_web_service.conf`](/manual/appendix/config/zabbix_web_service).

::: noteimportant
É altamente recomendável configurar a criptografia entre o Zabbix server e o Zabbix web service [usando certificados](/manual/encryption/using_certificates).
Por padrão, os dados transmitidos entre o Zabbix server e o Zabbix web service não são criptografados, o que pode levar ao acesso não autorizado.
:::

[comment]: # ({/93b548d8-704910f2})
