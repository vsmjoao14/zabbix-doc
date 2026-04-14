[comment]: # translation:outdated

[comment]: # ({95266075-2ef2416e})
# 11 Notas de atualização para 7.0.0

Estas notas são para atualização do Zabbix 6.4.x para o Zabbix 7.0.0.

Todas as notas estão agrupadas em:

-   **Alterações incompatíveis** - alterações que podem quebrar instalações existentes e outras
    informações críticas relacionadas ao processo de atualização
-   **Outras** - todas as demais informações descrevendo as mudanças
    na funcionalidade do Zabbix

Veja também:

-   [Procedimento de atualização](/manual/installation/upgrade) para todas as informações relevantes sobre atualização a partir de versões anteriores ao Zabbix 6.4.0;
-   [Atualizando cluster HA](/manual/concepts/server/ha#upgrading-ha-cluster) para instruções sobre atualização de servers em um cluster de **alta disponibilidade** (HA).

[comment]: # ({/95266075-2ef2416e})

[comment]: # ({5f77a7e6-6f14cd5e})
#### Processo de atualização

Para concluir uma atualização bem-sucedida do Zabbix server no MySQL/MariaDB, pode ser necessário definir `GLOBAL log_bin_trust_function_creators = 1` no MySQL 
se o log binário estiver ativado, não houver privilégios de superusuário e `log_bin_trust_function_creators = 1` não estiver definido no arquivo de configuração do MySQL.

Para definir a variável usando o console do MySQL, execute:

    mysql> SET GLOBAL log_bin_trust_function_creators = 1;

Após a conclusão bem-sucedida da atualização, esta opção pode ser desativada:

    mysql> SET GLOBAL log_bin_trust_function_creators = 0;

[comment]: # ({/5f77a7e6-6f14cd5e})

[comment]: # ({b7a15027-2a68033f})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-2a68033f})

[comment]: # ({2fe2b607-cdcdb920})
#### Falha do servidor com TimescaleDB após atualização para 7.0.1 a partir de 7.0.0

Atualizar para o Zabbix 7.0.1 (ou posterior) a partir do Zabbix 7.0.0 com TimescaleDB resulta em uma falha do servidor.
Esse problema é causado por uma solução alternativa para um problema de job de compressão na tabela auditlog no Zabbix 7.0 que altera irreversivelmente a política de compressão da tabela auditlog.

Veja [problemas conhecidos](/manual/installation/known_issues#server-crash-with-timescaledb-after-upgrade-from-7.0) para detalhes de como corrigir manualmente a tabela auditlog.

Se você ainda não atualizou para o Zabbix 7.0.0, observe que não deve haver tais problemas para atualizações de versões do Zabbix anteriores à 7.0 para a 7.0.1.
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/2fe2b607-cdcdb920})

[comment]: # ({e69b2de0-4bb98944})
#### Erro de restauração do banco de dados com PostgreSQL/TimescaleDB após atualização da versão 7.0.0-7.0.4

Usar o [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) para restaurar um backup do PostgreSQL ou TimescaleDB criado no Zabbix 7.0.0-7.0.4 resultará em um erro de função `base36_decode` ausente, fazendo com que a restauração falhe.
Esse erro ocorre ao restaurar um backup criado com [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

Veja [problemas conhecidos](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) para detalhes sobre como corrigir esse problema manualmente **antes** de criar o backup.

Se você ainda não atualizou para o Zabbix 7.0.0, observe que não deve haver tais problemas para atualizações de versões anteriores ao Zabbix 7.0 para a 7.0.5.
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-4bb98944})

[comment]: # ({38033b0f-a197aafd})
#### Versão mínima do PHP necessária

A versão mínima do PHP necessária foi alterada de 7.4.0 para 8.0.0.

[comment]: # ({/38033b0f-a197aafd})

[comment]: # ({d4fb7d9f-219ac1d4})
#### Comandos remotos em agents ativos

Comandos remotos agora também podem ser executados em um agent 7.0 que está operando apenas no modo ativo.

Observe que, para scripts que são executados apenas em um agent ativo, é provável que o [timeout](/manual/appendix/config/zabbix_server#timeout) padrão do [server](/manual/appendix/config/zabbix_server#timeout) ou do [proxy](/manual/appendix/config/zabbix_proxy#timeout) precise ser aumentado.
O timeout do server/proxy deve ser maior do que a frequência de atualização da verificação ativa, caso contrário, o timeout do server/proxy pode ser excedido antes mesmo que o agent ativo receba o script.

[comment]: # ({/d4fb7d9f-219ac1d4})

[comment]: # ({a3be5c67-9f3d525c})
#### Escape de barras invertidas nos parâmetros da função de histórico

O escape adequado de barras invertidas foi adicionado nos parâmetros de string da função de histórico.

Como barras invertidas adicionais são adicionadas durante a atualização de versões do Zabbix anteriores à 7.0, isso leva a parâmetros mais longos, o que pode resultar em funções de trigger quebradas se o comprimento do parâmetro exceder o tamanho máximo de dados de 255 caracteres.

Para evitar esse problema, sugere-se mover manualmente parâmetros longos para macros de usuário antes da atualização.

Observe que, desde o Zabbix 7.0.11, verificações adicionais para o comprimento do parâmetro resultante foram adicionadas para atualizações de versões do Zabbix anteriores à 7.0. Se o comprimento resultante exceder o tamanho máximo, tais parâmetros **não são atualizados**, enquanto uma mensagem de aviso é impressa nos logs pedindo aos usuários que corrijam manualmente os parâmetros listados.

Veja também [problemas de atualização relacionados ao escape](/manual/installation/known_issues/db_upgrade_escaping).

[comment]: # ({/a3be5c67-9f3d525c})

[comment]: # ({3d1c97f3-9d29bbc1})
#### Local padrão para o arquivo de configuração do agent no Windows

O local padrão onde o agent do Zabbix no Windows procura o arquivo de configuração 
foi alterado. Agora o agent o procura no diretório onde o binário do agent 
zabbix_agentd.exe está localizado (em vez de `C:\zabbix_agentd.conf`, como anteriormente).

O agent 2 do Zabbix no Windows já procurava o arquivo de configuração padrão no 
diretório onde o binário zabbix_agent2.exe está localizado. No entanto, na nova versão 
o agent 2 espera que o arquivo de configuração seja nomeado como `zabbix_agent2.conf` (em vez de 
`zabbix_agent2.win.conf`)

Veja também: [Instalando o agent do Zabbix no Windows](/manual/appendix/install/windows_agent).

[comment]: # ({/3d1c97f3-9d29bbc1})

[comment]: # ({6f2cc8c0-c498c55b})
#### Valores vazios permitidos na configuração do plugin do agent 2

Agora, valores vazios são permitidos nos parâmetros de configuração relacionados ao plugin no agent 2 do Zabbix.

[comment]: # ({/6f2cc8c0-c498c55b})

[comment]: # ({92ca876a-190db5e1})
#### TimescaleDB 1.x não é mais suportado

O suporte ao TimescaleDB 1.x foi removido.

[comment]: # ({/92ca876a-190db5e1})

[comment]: # ({c1564508-4eea0f2d})
#### Tipos de dados de precisão dupla no TimescaleDB

Antes de atualizar para o Zabbix 7.0.0, é necessário atualizar manualmente o TimescaleDB para usar tipos de dados de precisão dupla se o TimescaleDB for usado com compressão.
Você pode saber se o TimescaleDB não está usando tipos de dados de precisão dupla pelo aviso na seção [Informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix) do frontend ou no log do server do Zabbix:
"O banco de dados não foi atualizado para usar valores de precisão dupla. O suporte para o tipo numérico antigo será removido em versões futuras."

Para mais informações, consulte [Atualizando para valores numéricos de faixa estendida](/manual/appendix/install/db_float_range).

[comment]: # ({/c1564508-4eea0f2d})

[comment]: # ({4b0423db-65428198})
#### Auditlog convertido em hypertable no TimescaleDB

A tabela `auditlog` foi convertida em hypertable no TimescaleDB em novas instalações para se beneficiar do particionamento automático por tempo (7 dias por padrão) e melhor desempenho.

Para atualizar com sucesso instalações existentes, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

Veja também: [Versões do TimescaleDB suportadas](/manual/installation/requirements#third-party-external-surrounding-software)

[comment]: # ({/4b0423db-65428198})

[comment]: # ({abcdc9b8-0e322c4a})
#### Tabela de banco de dados separada para proxies

Os registros de proxy foram movidos da tabela `hosts` e agora são armazenados na nova tabela `proxy`.

Além disso, os dados operacionais dos proxies (como último acesso, versão, compatibilidade) foram movidos da tabela `host_rtdata` e agora são armazenados na nova tabela `proxy_rtdata`.

Há também um novo objeto **proxy** na API. Todas as operações com proxies devem ser atualizadas para serem feitas por meio desse novo objeto proxy.

[comment]: # ({/abcdc9b8-0e322c4a})

[comment]: # ({508d580f-d88d45c1})
#### Tempo limite de execução da consulta para itens de monitoramento de banco de dados

Com base nas alterações na [configuração de tempo limite do item](#item-timeout-configuration-changes), tanto o tempo limite de login ODBC quanto o tempo limite de execução da consulta para itens de [monitoramento de banco de dados](/manual/config/items/itemtypes/odbc_checks#item-configuration-in-zabbix-frontend) agora são limitados ao valor do parâmetro *Timeout* definido no formulário de [configuração do item](/manual/config/items/item#configuration).

[comment]: # ({/508d580f-d88d45c1})

[comment]: # ({d7b96324-176664ec})
#### Itens de agent/agent2 atualizados

-   [`wmi.get`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi-get) e [`wmi.getall`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi-getall), 
quando usados com o Zabbix agent 2, agora retornam um JSON com valores booleanos representados como strings (por exemplo, `"RealTimeProtectionEnabled": "True"` 
em vez de `"RealTimeProtectionEnabled": true` retornado anteriormente) para corresponder ao formato de saída desses itens no Zabbix agent;
-   [`oracle.ts.stats`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.ts.stats) possui um novo parâmetro **conname** para especificar o 
nome do container de destino. O formato JSON dos dados retornados foi atualizado. Quando nenhum **tablespace**, **type** ou **conname** for especificado nos parâmetros da chave, 
os dados retornados incluirão um nível adicional de JSON com o nome do container, permitindo a diferenciação entre containers.
-   Itens [`net.dns.*`](/manual/config/items/itemtypes/zabbix_agent#net.dns) não podem mais ser configurados sem o parâmetro **name**.
    Embora sempre listado como obrigatório, o parâmetro **name**, se omitido, anteriormente era resolvido para um valor padrão (zabbix.com), o que não é mais o caso.

Para a lista de alterações de itens que não quebram a compatibilidade, consulte [Novidades no Zabbix 7.0.0](/manual/introduction/whatsnew700#items).

[comment]: # ({/d7b96324-176664ec})

[comment]: # ({977c7866-c8718bc7})
#### Traps SNMP com alta disponibilidade do Zabbix

O Zabbix agora pode ler arquivos de trap SNMP do local correto caso o nó ativo seja alternado em uma configuração de alta disponibilidade.

No entanto, para que essa funcionalidade funcione, é necessário atualizar o formato de data/hora em todos os scripts bash, perl e SNMPTT para "%Y-%m-%dT%H:%M:%S%z" (ou seja, `2024-01-10T11:56:14+0300`).

[comment]: # ({/977c7866-c8718bc7})

[comment]: # ({f9e0b4f3-138b2aea})
#### Tamanho máximo e número de widgets do dashboard aumentados

A largura padrão foi aumentada 3 vezes para todos os widgets. Observe que, se você estiver usando widgets personalizados, talvez seja necessário atualizar os respectivos [parâmetros](/manual/api/changes#dashboard) do arquivo *manifest.json* (por exemplo, ao configurar um widget [*Clock*](/manual/api/reference/dashboard/widget_fields/clock#configuring-a-clock-widget) personalizado, o parâmetro `width` deve ser alterado de `4` para `12`).

Agora, um widget pode ter até 72 colunas de largura (anteriormente 24) e de 1 a 64 linhas de altura (anteriormente de 2 a 32). Portanto, o dashboard agora pode conter até 72 widgets horizontalmente.

[comment]: # ({/f9e0b4f3-138b2aea})

[comment]: # ({7a80acb5-bc34d016})
#### Histórico de item e widgets de Texto simples

O novo widget de dashboard [*Histórico de item*](/manual/web_interface/frontend_sections/dashboards/widgets/item_history) substituiu o widget *Texto simples*, oferecendo várias melhorias.

Ao contrário do widget *Texto simples*, que exibia apenas o dado mais recente do item em texto simples, o widget *Histórico de item* suporta várias opções de exibição para múltiplos tipos de item (numérico, caractere, log, texto e binário).
Por exemplo, ele pode mostrar barras de progresso ou indicadores, imagens para tipos de dados binários (útil para [itens de navegador](/manual/config/items/itemtypes/browser)) e destacar valores de texto (útil para [monitoramento de arquivos de log](/manual/config/items/itemtypes/log_items)).

Após a atualização, todos os widgets *Texto simples* previamente configurados serão automaticamente substituídos por widgets *Histórico de item*, mantendo as mesmas configurações.
No entanto, quaisquer scripts de API que [referenciem o widget *Texto simples*](/manual/api/changes#dashboard) devem ser atualizados manualmente.

[comment]: # ({/7a80acb5-bc34d016})

[comment]: # ({d367a08d-c445e263})
#### Alterações na resolução de certas macros internas após a atualização para 7.0.4

No Zabbix 7.0.4, o comportamento de resolução das macros `{HOST.CONN}`, `{HOST.DNS}`, `{HOST.IP}`, `{EVENT.CAUSE.*}`, `{EVENT.TAGS.*}` e `{EVENT.SYMPTOMS}` foi corrigido para garantir consistência com outras macros internas. Agora, elas serão resolvidas como `*UNKNOWN*` se ocorrer um erro ao avaliar seu valor.

Como resultado dessa alteração, para garantir o funcionamento adequado, é necessário atualizar os tipos de mídia para as seguintes integrações: [iTop](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/itop?at=refs%2Fheads%2Frelease%2F7.0), [Jira Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [ManageEngine ServiceDesk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/manageengine_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [SolarWinds Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/solarwinds?at=refs%2Fheads%2Frelease%2F7.0).

Essa alteração também pode afetar quaisquer scripts personalizados ou integrações que utilizem as macros mencionadas acima.

[comment]: # ({/d367a08d-c445e263})

[comment]: # ({21c0d126-8e8f1e49})
#### Mudanças na API

Veja a lista de [mudanças na API](/manual/api/changes) no Zabbix 7.0.0.

[comment]: # ({/21c0d126-8e8f1e49})

[comment]: # ({d336b73c-57e1557d})
## Outros

[comment]: # ({/d336b73c-57e1557d})

[comment]: # ({8d9b1c18-44c1c727})
#### Oracle DB obsoleto

O suporte ao Oracle como banco de dados backend está obsoleto desde o Zabbix 7.0 
e espera-se que seja completamente removido em versões futuras.

[comment]: # ({/8d9b1c18-44c1c727})

[comment]: # ({435ec039-f9952ef3})
#### Verificação de atualização de software

Uma verificação de atualização de software agora é adicionada por padrão a novas instalações e instalações existentes - o frontend do Zabbix se comunicará com o endpoint público do Zabbix para verificar atualizações.

Você pode desabilitar essa verificação definindo AllowSoftwareUpdateCheck=0 na [configuração](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) do server.

[comment]: # ({/435ec039-f9952ef3})

[comment]: # ({a6913e68-48fce5e4})
#### Valores de ponto flutuante truncados para itens inteiros

Agora, se um valor de ponto flutuante for recebido para um item inteiro sem sinal,
o valor será truncado da parte decimal e salvo como um inteiro.
Anteriormente, um valor de ponto flutuante tornava um item inteiro não suportado.

[comment]: # ({/a6913e68-48fce5e4})

[comment]: # ({da78c95b-a5652cca})
#### Formato de hora dos EUA

As exibições de hora e data no frontend agora estão em conformidade com o padrão de exibição de hora/data dos EUA quando o idioma padrão (en_US) do frontend é usado.

|Antes|Agora|
|-----|-----|
|![](../../../assets/en/manual/introduction/time_before.png)|![](../../../assets/en/manual/introduction/us_time_now.png)|

[comment]: # ({/da78c95b-a5652cca})

[comment]: # ({6f7a5ee6-75f79e6e})
#### Pollers assíncronos

Após a atualização, todas as verificações de agent, HTTP agent e SNMP `walk[OID]` serão movidas para [pollers assíncronos](/manual/introduction/whatsnew700#asynchronous-pollers). Os itens get[oid] recém-adicionados usam pollers assíncronos por padrão.

[comment]: # ({/6f7a5ee6-75f79e6e})

[comment]: # ({97641129-613d692d})
#### Detectando recursos da biblioteca cURL em tempo de execução

Anteriormente, os recursos da biblioteca cURL eram detectados no momento da compilação do Zabbix server, proxy ou agent. Se os recursos do cURL fossem atualizados, para utilizá-los, o respectivo componente do Zabbix precisava ser recompilado.

Agora, apenas um reinício é necessário para que os recursos atualizados da biblioteca cURL fiquem disponíveis no Zabbix. A recompilação não é mais necessária. Isso é válido para o Zabbix server, proxy ou agent.

Além disso:

- A versão mínima exigida do cURL em tempo de compilação foi elevada para 7.19.1;
- Ao ser compilado, o Zabbix apenas verifica se a biblioteca cURL está disponível (se solicitado) e atende ao requisito de versão;
- Ao emitir um erro da biblioteca cURL em tempo de execução, a versão em uso será adicionada (por exemplo, "A biblioteca cURL não suporta SSL/TLS (usando a versão 7.88.1)");
- Quando o Zabbix server é iniciado e a autenticação SMTP é registrada, ele escreverá a disponibilidade da autenticação SMTP da biblioteca cURL em uso.

[comment]: # ({/97641129-613d692d})

[comment]: # ({9e953c13-6b4bbd0e})
#### Alterações na configuração do timeout do item

Após a atualização, os [timeouts globais](/manual/web_interface/frontend_sections/administration/general#timeouts) para todos os tipos de item suportados serão definidos com base no valor do parâmetro [`Timeout`](/manual/appendix/config/zabbix_server#timeout) do arquivo de configuração do server.
Se um proxy estiver configurado, por padrão, ele usará as configurações globais de timeout do server.

Ao usar um server atualizado (versão 7.0.0 ou mais recente) com um proxy ou agent mais antigo, o proxy ou agent funcionará como antes:

- o proxy usará o parâmetro [`Timeout`](/manual/appendix/config/zabbix_proxy#timeout) do arquivo de configuração do proxy;
- o agent usará o parâmetro [`Timeout`](/manual/appendix/config/zabbix_agentd#timeout) do arquivo de configuração do agent.

Os parâmetros de timeout foram removidos dos arquivos de configuração dos plugins [Modbus](/manual/appendix/config/zabbix_agent2_plugins/modbus_plugin) e [MQTT](/manual/appendix/config/zabbix_agent2_plugins/mqtt_plugin).
Os timeouts de execução das requisições agora podem ser definidos usando o formulário de [configuração do item](/manual/config/items/item#configuration).

[comment]: # ({/9e953c13-6b4bbd0e})

[comment]: # ({992fc84c-72d926a0})
#### Itens de navegador

Um novo tipo de item - [Item de navegador](/manual/config/items/itemtypes/browser) - foi adicionado ao Zabbix, permitindo o monitoramento de sites e aplicações web complexas usando um navegador.
Itens de navegador permitem a execução de código JavaScript definido pelo usuário para simular ações relacionadas ao navegador, como clicar, inserir texto, navegar por páginas da web, etc.

Além disso, este recurso adiciona as seguintes alterações:

-   O template [Website by Browser](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/website_browser) foi adicionado aos [templates prontos para uso](/manual/config/templates_out_of_the_box);
-   O tipo de item ITEM\_TYPE\_BROWSER (22) foi adicionado à exportação/importação de configuração de item, regra de descoberta de baixo nível e protótipo de item de [template](/manual/xml_export_import/templates) ou [host](/manual/xml_export_import/hosts);
-   Os parâmetros de arquivo de configuração do Zabbix [server](/manual/appendix/config/zabbix_server#webdriverurl)/[proxy](/manual/appendix/config/zabbix_proxy#webdriverurl) `StartBrowserPollers` e `WebDriverURL` foram adicionados;
-   O timeout do item de navegador foi adicionado aos timeouts do [proxy](/manual/distributed_monitoring/proxies#configuration) ou aos [timeouts globais](/manual/web_interface/frontend_sections/administration/general#timeouts) (se um proxy não for usado);
-   O parâmetro de linha de comando `-w <webdriver url>` para habilitar o monitoramento de navegador foi adicionado à [utilidade de linha de comando `zabbix_js`](/manual/concepts/js).

[comment]: # ({/992fc84c-72d926a0})

[comment]: # ({4c12e57e-31ba4eba})
#### Concorrência na descoberta de rede

Na nova versão, o processo de descoberta de rede foi reformulado para permitir a concorrência entre as verificações de serviço.
Um novo processo de gerenciador de descoberta foi adicionado juntamente com um número configurável de workers de descoberta (ou threads). O gerenciador de descoberta
processa as regras de descoberta e cria um job de descoberta para cada regra com tarefas (verificações de serviço). As verificações de serviço são coletadas e
executadas pelos workers de descoberta.

O parâmetro [StartDiscoverers](/manual/appendix/config/zabbix_server#startdiscoverers) agora determina o número total de workers de descoberta disponíveis para a descoberta.
O número padrão de StartDiscoverers foi aumentado de 1 para 5, e o intervalo de 0-250 para 0-1000. Os processos `discoverer` das versões anteriores do Zabbix foram removidos.

Além disso, o número de workers disponíveis para cada regra agora é configurável no frontend. Este parâmetro é opcional.
Durante a atualização, ele será definido como "Um", como nas versões anteriores do Zabbix.

[comment]: # ({/4c12e57e-31ba4eba})

[comment]: # ({b23d45bf-62464d3d})
#### Ícones substituídos por fontes

Todos os ícones no frontend foram trocados de imagens para fontes.

[comment]: # ({/b23d45bf-62464d3d})

[comment]: # ({1b037494-f0c57a0b})
#### Filtro de dados mais recentes

Em *Monitoramento* → [*Dados mais recentes*](/manual/web_interface/frontend_sections/monitoring/latest_data), o subfiltro e os dados não são mais exibidos por padrão se o filtro não estiver definido.
Observe, no entanto, que os [filtros salvos](/manual/web_interface/frontend_sections/monitoring/latest_data#saving-filter) anteriormente que foram definidos usando apenas o subfiltro permanecem inalterados.
Nesses casos, o subfiltro permanecerá visível e os dados serão exibidos mesmo sem que o filtro principal seja definido.

[comment]: # ({/1b037494-f0c57a0b})

[comment]: # ({f835e1ac-c483ec8d})
#### Parâmetros de configuração

O valor padrão de vários parâmetros de configuração foi alterado:

-    O parâmetro de configuração [BufferSize](/manual/appendix/config/zabbix_agent2#buffersize) para o Zabbix agent 2 foi aumentado de 100 para 1000;
-    O parâmetro de configuração [Plugins.<PluginName>.System.Capacity](/manual/appendix/config/zabbix_agent2#plugins.systemcapacity) para o Zabbix agent 2 foi aumentado de 100 para 1000 (máximo). Observe que o parâmetro `Plugins.<PluginName>.Capacity`, obsoleto no Zabbix 6.0, foi removido completamente;
-    O parâmetro de configuração [StartAgents](/manual/appendix/config/zabbix_agentd#startagents) para o Zabbix agent foi aumentado de 3 para 10. Observe que, para sistemas menores (ou seja, Raspberry Pi), o valor padrão pode permanecer 3.

Essas alterações não afetam instalações existentes onde esses parâmetros estão definidos explicitamente.

[comment]: # ({/f835e1ac-c483ec8d})

[comment]: # ({846bc1f1-cf88e75a})
#### Cálculos agregados

Várias funções agregadas foram atualizadas. Agora:

-   As funções agregadas agora também suportam tipos não numéricos para cálculo. Isso pode ser útil, por exemplo, com as funções [count](/manual/appendix/functions/aggregate#count) e [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters).
-   As funções agregadas [count](/manual/appendix/functions/aggregate#count) e [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters) suportam os parâmetros opcionais *operator* e *pattern*, que podem ser usados para ajustar a filtragem de items e contar apenas valores que correspondam a determinados critérios.
-   Todas as [funções foreach](/manual/appendix/functions/aggregate/foreach) não incluem mais items não suportados na contagem.
-   A função **[last_foreach](/manual/appendix/functions/aggregate/foreach#time-period)**, anteriormente configurada para ignorar o argumento de período de tempo, agora o aceita como parâmetro opcional.

[comment]: # ({/846bc1f1-cf88e75a})

[comment]: # ({b0ca8a5c-e970b3e1})
#### Tipo de valor numérico antigo (float) removido

Desde o Zabbix 5.0, o tipo de dado numérico (float) suporta precisão de aproximadamente 15 dígitos e intervalo de aproximadamente -1,79E+308 a 1,79E+308.
O tipo numérico antigo foi desabilitado, mas ainda era suportado. A partir do Zabbix 6.4, ele foi depreciado e, a partir do Zabbix 7.0, foi totalmente removido.

Se sua instalação não foi atualizada para usar valores numéricos de intervalo estendido, o seguinte aviso é exibido em *Relatórios* → [*Informações do sistema*](/manual/web_interface/frontend_sections/reports/status_of_zabbix):
"Tabelas de histórico do banco de dados atualizadas: Não. O suporte ao tipo numérico antigo está depreciado. Atualize para valores numéricos de intervalo estendido".

Ao atualizar para o Zabbix 7.0, os seguintes bancos de dados são atualizados **automaticamente**:

-   MySQL
-   PostgreSQL/TimescaleDB (sem compressão)
-   Oracle

No entanto, para Oracle, versões antigas do MySQL e instalações grandes, recomenda-se atualizar o tipo de dado manualmente antes de atualizar para o Zabbix 7.0.

Para TimescaleDB com compressão, o banco de dados deve ser atualizado **manualmente**.

Para detalhes sobre a atualização, consulte [Atualizando para valores numéricos de intervalo estendido](/manual/appendix/install/db_float_range).

[comment]: # ({/b0ca8a5c-e970b3e1})

[comment]: # ({f79a9256-c9c41e36})
#### Definindo o tipo de inicialização do serviço do agent no Windows

A opção para definir o tipo de inicialização do serviço do [agent](/manual/concepts/agent#options)/[agent 2](/manual/concepts/agent2#options) do Zabbix no Windows (`-S --startup-type`) foi adicionada.
Esta opção permite configurar o serviço do agent/agent 2 para iniciar automaticamente na inicialização do Windows (`automatic`), após a inicialização dos serviços iniciados automaticamente ter sido concluída (`delayed`), quando iniciado manualmente por um usuário ou aplicativo (`manual`) ou para desabilitar o serviço completamente (`disabled`).

Ao realizar a [instalação do agent do Windows a partir do MSI](/manual/installation/install_from_packages/win_msi), o tipo de inicialização padrão no Windows Server 2008/Vista e versões posteriores agora é `delayed` se não for especificado de outra forma no parâmetro de linha de comando `STARTUPTYPE` [parâmetro de linha de comando](/manual/installation/install_from_packages/win_msi#installation-from-command-line).
Isso melhora a confiabilidade e o desempenho do serviço do agent/agent 2 do Zabbix no Windows, especialmente durante reinicializações do sistema.

[comment]: # ({/f79a9256-c9c41e36})

[comment]: # ({0ddc32c5-560b5bde})
#### Templates

Para novos templates e alterações em templates existentes, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.0).

[comment]: # ({/0ddc32c5-560b5bde})

[comment]: # ({beb5a3c9-b676e1e0})
#### Nova estrutura de diretórios para arquivos relacionados ao banco de dados

Ao [instalar o Zabbix a partir de pacotes](/manual/installation/install_from_packages) e preparar o schema do banco de dados, a localização dos arquivos relacionados ao banco de dados foi alterada para corresponder melhor à estrutura de arquivos nas fontes:

-   **Arquivos de inicialização base** (`schema.sql`, `data.sql`, `images.sql`) estão localizados na raiz do diretório do banco de dados.
-   **Arquivos/patches opcionais** para [atualização de tabelas do banco de dados](/manual/appendix/install/db_primary_keys) estão localizados no diretório `option-patches`.
-   **Extensões e complementos do banco de dados** agora são subdiretórios, nomeados de acordo com a extensão e localizados no respectivo diretório do banco de dados.
-   **Alterações específicas do TimescaleDB:**
    -   A abreviação `tsdb` foi substituída por `timescaledb`.
    -   O diretório `option-patches` inclui os subdiretórios `with-compression` e `without-compression`;
        estes contêm arquivos/patches opcionais para [atualização de tabelas do banco de dados](/manual/appendix/install/db_primary_keys#postgresql-timescaledb) dependendo das configurações de [compressão do TimescaleDB](/manual/appendix/install/timescaledb#timescaledb-compression).
    -   O arquivo de criação do schema hypertable para o TimescaleDB foi movido para `database/postgresql/timescaledb/schema.sql`.

Além disso, observe as seguintes alterações:

-   Todos os arquivos `history_pk_*.sql` foram renomeados para `history_upgrade_*.sql`, e um arquivo `trends_upgrade.sql` foi adicionado para melhorar os scripts de atualização do banco de dados.
-   O arquivo `double.sql` foi removido devido à [remoção do antigo tipo de valor numérico (float)](#old-numeric-float-value-type-dropped).

Abaixo está uma comparação da estrutura de diretórios anterior e atual para os bancos de dados MySQL e PostgreSQL.

```ini
# Anterior:                                         # Atual:

database                                            database
├── mysql                                           ├── mysql
│  ├── data.sql                                     │  ├── option-patches
│  ├── double.sql                                   │  │  └── history_upgrade_prepare.sql
│  ├── history_pk_prepare.sql                       │  ├── data.sql
│  ├── images.sql                                   │  ├── images.sql
│  └── schema.sql                                   │  └── schema.sql
│                                                   │
│                                                   │
├── postgresql                                      ├── postgresql
│  ├── tsdb_history_pk_upgrade_no_compression       │  ├── option-patches
│  │  ├── history_pk.sql                            │  │  └── history_upgrade_prepare.sql
│  │  ├── history_pk_log.sql                        │  ├── timescaledb
│  │  ├── history_pk_str.sql                        │  │  ├── option-patches
│  │  ├── history_pk_text.sql                       │  │  │  ├── with-compression
│  │  └── history_pk_uint.sql                       │  │  │  │  ├── history_upgrade.sql
│  ├── tsdb_history_pk_upgrade_with_compression     │  │  │  │  ├── history_upgrade_log.sql
│  │  ├── history_pk.sql                            │  │  │  │  ├── history_upgrade_str.sql
│  │  ├── history_pk_log.sql                        │  │  │  │  ├── history_upgrade_text.sql
│  │  ├── history_pk_str.sql                        │  │  │  │  ├── history_upgrade_uint.sql
│  │  ├── history_pk_text.sql                       │  │  │  │  └── trends_upgrade.sql
│  │  └── history_pk_uint.sql                       │  │  │  └── without-compression
│  ├── data.sql                                     │  │  │     ├── history_upgrade.sql
│  ├── double.sql                                   │  │  │     ├── history_upgrade_log.sql
│  ├── history_pk_prepare.sql                       │  │  │     ├── history_upgrade_str.sql
│  ├── images.sql                                   │  │  │     ├── history_upgrade_text.sql
│  ├── schema.sql                                   │  │  │     ├── history_upgrade_uint.sql
│  └── timescaledb.sql                              │  │  │     └── trends_upgrade.sql
│                                                   │  │  └── schema.sql
│                                                   │  ├── data.sql
│                                                   │  ├── images.sql
│                                                   │  └── schema.sql
├── ...                                             ├── ...
```

Atualize seus scripts, se houver, que contenham referências à estrutura de diretórios ou arquivos anteriores.

[comment]: # ({/beb5a3c9-b676e1e0})

[comment]: # ({1cac331c-dcc966d6})
#### Protocolo JSON para verificações passivas do agent

Um protocolo baseado em JSON para [verificações passivas do agent](/manual/appendix/items/activepassive#passive-checks) foi implementado.

Para compatibilidade com agents mais antigos, foi adicionado um failover para o antigo protocolo de texto simples. Se o agent retornar "ZBX_NOTSUPPORTED", o Zabbix irá armazenar em cache a interface como protocolo antigo e tentar novamente a verificação enviando apenas a chave do item em texto simples.

O [Zabbix get](/manual/concepts/get) agora pode ser executado com uma nova opção `-P --protocol <valor>`, onde "valor" pode ser:

-   auto - conecta usando o protocolo JSON, faz fallback e tenta novamente com o protocolo de texto simples (padrão);
-   json - conecta usando a chave do protocolo JSON;
-   plaintext - conecta usando o protocolo de texto simples, onde apenas a chave do item é enviada.

Se uma chave de item não for suportada, o Zabbix get agora retornará o código de saída `1` em vez de `0`.

[comment]: # ({/1cac331c-dcc966d6})

