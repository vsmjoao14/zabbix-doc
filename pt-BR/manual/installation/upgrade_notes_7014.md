[comment]: # ({c16c2484-44101fd6})
# 25 Notas de atualização para 7.0.14

[comment]: # ({/c16c2484-44101fd6})

[comment]: # ({2eff42de-0572a51a})
::: notewarning
Nesta versão, o gerenciador de [pré-processamento](/manual/config/items/preprocessing) do Zabbix pode causar alta utilização da CPU quando vários valores são recebidos para um único item ao mesmo tempo (como durante o monitoramento de logs) e mais de um worker de pré-processamento está configurado.
Como solução temporária, defina o parâmetro de configuração `StartPreprocessors` do [server](/manual/appendix/config/zabbix_server#startpreprocessors)/[proxy](/manual/appendix/config/zabbix_proxy#startpreprocessors) como `1`.
O problema foi corrigido no Zabbix 7.0.15.<br><br>
Recomendamos atualizar para o Zabbix 7.0.15 o mais rápido possível.
:::

[comment]: # ({/2eff42de-0572a51a})

[comment]: # ({d356ad7d-f5a3f2f9})
#### SNMP walk e get com tentativas aumentadas

[SNMP agent](/manual/config/items/itemtypes/snmp) `walk` e `get` agora fazem até 5 tentativas (em vez de 1) para recuperar todos os valores se as tentativas anteriores expirarem ou falharem.
Cada tentativa redefine o tempo limite e retoma a partir da última solicitação bem-sucedida, melhorando a confiabilidade dos dados em caso de perda de pacotes ou respostas atrasadas durante a coleta de dados SNMP.

Considere definir um tempo limite baixo no formulário de [configuração do item](/manual/config/items/item#configuration) para evitar longos atrasos se o dispositivo estiver inacessível (por exemplo, um tempo limite de 3 segundos pode resultar em um tempo de espera de 15 segundos).

[comment]: # ({/d356ad7d-f5a3f2f9})

[comment]: # ({6b2e934c-67cb4917})
#### Versão mínima do Go suportada

A versão mínima do Go suportada foi aumentada de 1.21 para 1.23.

Se você compilou anteriormente o [agent 2](/manual/concepts/agent2) do Zabbix, [plugins carregáveis](/manual/extensions/plugins#loadable-plugins) do agent 2 ou o [web service](/manual/concepts/web_service) a partir do código-fonte usando uma versão do Go mais antiga que 1.23, é recomendável recompilar esses componentes usando uma [versão do Go suportada](/manual/installation/requirements#agent-2) para receber as últimas atualizações de segurança e correções de bugs.
Componentes compilados com uma versão mais antiga do Go continuarão funcionando, mas [atualizá-los](/manual/installation/upgrade/sources#agent-upgrade-process) exigirá um ambiente Go mais recente.

[comment]: # ({/6b2e934c-67cb4917})

[comment]: # ({3d7f2be9-fdf1e4ea})
#### Parâmetros de conexão com o banco de dados

[DBPort](/manual/appendix/config/zabbix_server#dbport) e [DBSocket](/manual/appendix/config/zabbix_server#dbsocket) agora são mutuamente exclusivos. Ao especificar os parâmetros de conexão com o banco de dados, você pode definir DBPort ou DBSocket, ou deixar ambos indefinidos para usar os valores padrão.

[comment]: # ({/3d7f2be9-fdf1e4ea})
