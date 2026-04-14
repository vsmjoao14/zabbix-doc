[comment]: # ({55a0994a-5d090816})
# 1 Exportar para arquivos

[comment]: # ({/55a0994a-5d090816})

[comment]: # ({5628d94e-0a31d68c})
#### Visão geral

É possível configurar a exportação em tempo real de eventos de trigger, valores de item e tendências em um formato JSON delimitado por nova linha.

A exportação é feita em arquivos, onde cada linha do arquivo de exportação é um objeto JSON. Mapeamentos de valores não são aplicados.

Em caso de erros (os dados não podem ser gravados no arquivo de exportação ou o arquivo de exportação não pode ser renomeado ou um novo não pode ser criado após renomeá-lo), o item de dados é descartado e nunca gravado no arquivo de exportação. Ele é gravado apenas no banco de dados do Zabbix. A gravação de dados no arquivo de exportação é retomada quando o problema de gravação é resolvido.

Desde o Zabbix 7.0.22, o arquivo de exportação é criado com permissões de leitura e gravação apenas para o proprietário do arquivo. Além disso, o arquivo é legível pelo grupo do proprietário. Todas as outras permissões são negadas.

Para detalhes precisos sobre quais informações são exportadas, consulte a página do [protocolo de exportação](/manual/appendix/protocols/real_time_export).

Observe que o host/item pode não ter metadados (grupos de host, nome do host, nome do item) se o host/item foi removido após o recebimento dos dados, mas antes do server exportar os dados.

[comment]: # ({/5628d94e-0a31d68c})

[comment]: # ({fa87b8ca-d3aad59d})
#### Configuração

A exportação em tempo real de eventos de trigger, valores de item e tendências é configurada especificando um diretório para os arquivos de exportação - veja o parâmetro [ExportDir](/manual/appendix/config/zabbix_server#exportdir) na configuração do server.

Outros dois parâmetros estão disponíveis:

-   `ExportFileSize` pode ser usado para definir o tamanho máximo permitido de um arquivo de exportação individual. Quando um processo precisa gravar em um arquivo, ele verifica primeiro o tamanho do arquivo. Se exceder o limite de tamanho configurado, o arquivo é renomeado adicionando .old ao seu nome e um novo arquivo com o nome original é criado.

::: noteimportant
Um arquivo será criado para cada processo que irá gravar dados (ou seja, aproximadamente 4-30 arquivos). Como o tamanho padrão por arquivo de exportação é 1G, manter arquivos de exportação grandes pode esgotar rapidamente o espaço em disco.
:::

-   `ExportType` permite especificar quais tipos de entidades (eventos, histórico, tendências) serão exportados.

[comment]: # ({/fa87b8ca-d3aad59d})


