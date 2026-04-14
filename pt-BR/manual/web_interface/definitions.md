[comment]: # ({39f5a4d3-39f5a4d3})
# 7 Definições

[comment]: # ({/39f5a4d3-39f5a4d3})

[comment]: # ({57cbb9b2-a9697948})
#### Visão geral

Embora muitas coisas no frontend possam ser configuradas usando o próprio frontend, algumas personalizações atualmente só são possíveis editando um arquivo de definições.

Este arquivo é o `defines.inc.php` localizado em /include do diretório de documentos HTML do Zabbix.

[comment]: # ({/57cbb9b2-a9697948})

[comment]: # ({39ce93d4-3260c875})
#### Parâmetros

Parâmetros neste arquivo que podem ser de interesse dos usuários:

-   ZBX\_MIN\_PERIOD

Período mínimo do gráfico, em segundos. Um minuto por padrão.

-   GRAPH\_YAXIS\_SIDE\_DEFAULT

Localização padrão do eixo Y em gráficos simples e valor padrão para a caixa suspensa ao adicionar items a gráficos personalizados. Valores possíveis: 0 - esquerda, 1 - direita.

Padrão: 0

-   ZBX\_SESSION\_NAME

String usada como o nome do cookie de sessão do frontend do Zabbix.

Padrão: zbx\_sessionid

-   ZBX\_DATA\_CACHE\_TTL

Tempo limite de TTL em segundos usado para invalidar o cache de dados da [resposta do Vault](/manual/config/secrets). Defina 0 para desabilitar o cache de resposta do Vault.

Padrão: 60

-   SUBFILTER\_VALUES\_PER\_GROUP

Número de valores de subfiltro por grupo (por exemplo, no subfiltro de [dados mais recentes](/manual/web_interface/frontend_sections/monitoring/latest_data)).

Padrão: 1000

-   ZBX\_MAX\_WIDGET\_LINES

Número máximo de linhas de widget a serem exibidas.

Padrão: 1000

[comment]: # ({/39ce93d4-3260c875})
