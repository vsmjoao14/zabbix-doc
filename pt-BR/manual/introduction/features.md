[comment]: # ({09ce3b2e-09ce3b2e})
# 3 Funcionalidades do Zabbix

[comment]: # ({/09ce3b2e-09ce3b2e})

[comment]: # ({4acdc3d4-a70701e6})
#### Visão geral

O Zabbix é uma solução de monitoramento de rede altamente integrada, oferecendo uma multiplicidade de recursos em um único pacote.

**[Coleta de dados](/manual/config/items)**

-   verificações de disponibilidade e desempenho
-   suporte para SNMP (tanto trap quanto polling), IPMI, JMX, monitoramento VMware
-   verificações personalizadas
-   coleta de dados desejados em intervalos personalizados
-   realizado por server/proxy e por agents

**[Definições de limiares flexíveis](/manual/config/triggers)**

-   você pode definir limiares de problema muito flexíveis, chamados triggers, referenciando valores do banco de dados backend

**[Alertas altamente configuráveis](/manual/config/notifications)**

-   o envio de notificações pode ser personalizado para o cronograma de escalonamento, destinatário, tipo de mídia
-   as notificações podem ser significativas e úteis usando variáveis de macro
-   ações automáticas incluem comandos remotos

**[Gráficos em tempo real](/manual/config/visualization/graphs/simple)**

-   os items monitorados são imediatamente exibidos em gráficos usando a funcionalidade de gráficos incorporada

**[Capacidades de monitoramento web](/manual/web_monitoring)**

-   o Zabbix pode seguir um caminho de cliques simulados em um site e verificar a funcionalidade e o tempo de resposta

**[Opções extensas de visualização](/manual/config/visualization)**

-   capacidade de criar gráficos personalizados que podem combinar múltiplos items em uma única visualização
-   mapas de rede
-   apresentações de slides em uma visão geral no estilo dashboard
-   relatórios
-   visão de alto nível (negócios) dos recursos monitorados

**[Armazenamento de dados históricos](/manual/installation/requirements#database_size)**

-   dados armazenados em um banco de dados
-   histórico configurável
-   procedimento de limpeza incorporado

**[Configuração fácil](/manual/config/hosts)**

-   adicione dispositivos monitorados como hosts
-   hosts são selecionados para monitoramento, uma vez no banco de dados
-   aplique templates aos dispositivos monitorados

**[Uso de templates](/manual/config/templates)**

-   agrupamento de verificações em templates
-   templates podem herdar outros templates

**[Descoberta de rede](/manual/discovery)**

-   descoberta automática de dispositivos de rede
-   autorregistro de agent
-   descoberta de sistemas de arquivos, interfaces de rede e OIDs SNMP

**[Interface web rápida](/manual/web_interface)**

-   um frontend baseado na web em PHP
-   acessível de qualquer lugar
-   você pode navegar clicando
-   log de auditoria

**[Zabbix API](/manual/api)**

-   a Zabbix API fornece uma interface programável para o Zabbix para manipulações em massa, integração com software de terceiros e outros propósitos.

**[Sistema de permissões](/manual/config/users_and_usergroups)**

-   autenticação segura de usuários
-   certos usuários podem ser limitados a certas visualizações

**[Agent completo e facilmente extensível](/manual/concepts/agent)**

-   implantado nos alvos de monitoramento
-   pode ser implantado tanto em Linux quanto em Windows

**[Daemons binários](/manual/concepts/server)**

-   escrito em C, para desempenho e baixo consumo de memória
-   facilmente portável

**[Pronto para ambientes complexos](/manual/distributed_monitoring)**

-   monitoramento remoto facilitado pelo uso de um Zabbix proxy

[comment]: # ({/4acdc3d4-a70701e6})
