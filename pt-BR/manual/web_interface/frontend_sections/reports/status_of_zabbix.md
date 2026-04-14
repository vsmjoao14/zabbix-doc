[comment]: # ({290553c7-290553c7})
# 1 Informações do sistema

[comment]: # ({/290553c7-290553c7})

[comment]: # ({9db07734-ede74e69})
#### Visão geral

Em *Relatórios → Informações do sistema*, é exibido um resumo dos principais dados do server e do sistema Zabbix. Os dados do sistema são coletados usando [items internos](/manual/config/items/itemtypes/internal).

Observe que, em uma configuração de alta disponibilidade, é possível redirecionar a fonte das informações do sistema (instância do server). Para isso, edite o arquivo *zabbix.conf.php* - descomente e defina `$ZBX_SERVER` ou ambos `$ZBX_SERVER` e `$ZBX_SERVER_PORT` para um server diferente daquele exibido como ativo. Observe que, ao definir apenas `$ZBX_SERVER`, um valor padrão (10051) para `$ZBX_SERVER_PORT` será usado.

Com a configuração de alta disponibilidade ativada, um bloco separado é exibido abaixo das estatísticas do sistema com detalhes dos nós de alta disponibilidade. Este bloco é visível apenas para usuários *Super Admin* do Zabbix.

*Informações do sistema* também estão disponíveis como um [widget](/manual/web_interface/frontend_sections/dashboards/widgets) do dashboard.

[comment]: # ({/9db07734-ede74e69})

[comment]: # ({9e8c9c13-bfa24672})
#### Estatísticas do sistema

![](../../../../../assets/en/manual/web_interface/system_information.png){width="600"}

Dados exibidos:

|Parâmetro|Valor|Detalhes|
|--|------|------|
|*Zabbix server is running*|Status do Zabbix server:<br>**Yes** - server está em execução<br>**No** - server não está em execução<br>*Nota:* Para exibir o restante das informações, o frontend precisa que o server esteja em execução e que pelo menos um processo trapper esteja iniciado no server (parâmetro StartTrappers no arquivo [zabbix\_server.conf](/manual/appendix/config/zabbix_server) > 0).|Localização e porta do Zabbix server.|
|*Zabbix server version*|O número da versão atual do server é exibido.<br>*Nota:* Só é exibido quando o Zabbix server está em execução.|O status da versão do server é exibido:<br>**Up to date** - usando a versão mais recente;<br>**New update available** - uma versão mais atual está disponível;<br>**Outdated** - o período de suporte completo para esta versão expirou.<br>Esta informação só está disponível se a verificação de atualização de software estiver habilitada na [configuração](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) do Zabbix server. Nada é exibido se a última verificação de atualização de software foi realizada há mais de uma semana ou não existem dados sobre a versão atual.|
|*Zabbix frontend version*|O número da versão do Zabbix frontend é exibido.|O status da versão do Zabbix frontend é exibido:<br>**Up to date** - usando a versão mais recente;<br>**New update available** - uma versão mais atual está disponível;<br>**Outdated** - o período de suporte completo para esta versão expirou.<br>Esta informação só está disponível se a verificação de atualização de software estiver habilitada na [configuração](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) do Zabbix server. Nada é exibido se a última verificação de atualização de software foi realizada há mais de uma semana ou não existem dados sobre a versão atual.|
|*Software update last checked*|A data da última verificação de atualização de software do Zabbix é exibida.<br>Esta informação só está disponível se a verificação de atualização de software estiver habilitada na [configuração](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) do Zabbix server.| |
|*Latest release*|O número de uma versão mais recente (se disponível) para a versão atual do Zabbix é exibido.<br>Esta informação só está disponível se a verificação de atualização de software estiver habilitada na [configuração](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) do Zabbix server. Nada é exibido se a última verificação de atualização de software foi realizada há mais de uma semana ou não existem dados sobre a versão atual.|Um link para as notas de lançamento da versão mais recente do Zabbix disponível é exibido.|
|*Number of hosts*|O número total de hosts configurados é exibido.|Número de hosts monitorados/hosts não monitorados.|
|*Number of templates*|O número total de templates é exibido.| |
|*Number of items*|O número total de items é exibido.|Número de items de host monitorados/desabilitados/não suportados.<br>Items em hosts desabilitados são contados como desabilitados.|
|*Number of triggers*|O número total de triggers é exibido.|Número de triggers de host habilitadas/desabilitadas; divisão das triggers habilitadas de acordo com os estados "Problem"/"OK".<br><br>Triggers listadas sob o estado "OK" incluem triggers com o status "Unknown".<br>Triggers dependentes de items desabilitados ou atribuídas a hosts desabilitados são contadas como desabilitadas.|
|*Number of users*|O número total de usuários configurados é exibido.|Número de usuários online.|
|*Required server performance, new values per second*|O número esperado de novos valores processados pelo Zabbix server por segundo é exibido.|*Required server performance* é uma estimativa e pode ser útil como diretriz. Para números precisos de valores processados, use o [item interno](/manual/config/items/itemtypes/internal) `zabbix[wcache,values,all]`.<br><br>Items habilitados de hosts monitorados são incluídos no cálculo. Items de log são contados como um valor por intervalo de atualização do item. Valores de intervalo regular são contados; valores de intervalo flexível e de agendamento não são. O cálculo não é ajustado durante um período de manutenção "nodata". Items trapper não são contados.|
|*Global scripts on Zabbix server*|**Disabled** será exibido neste campo se os scripts globais estiverem desabilitados no Zabbix server, configurando EnableGlobalScripts=0 na configuração do server.|
|*High availability cluster*|Status do [cluster de alta disponibilidade](/manual/concepts/server/ha) para o Zabbix server:<br>**Disabled** - server standalone<br>**Enabled** - pelo menos um nó de alta disponibilidade existe|Se habilitado, o atraso de failover é exibido.|

*System information* também exibirá uma mensagem de erro nas seguintes condições:

-   O banco de dados utilizado não possui o conjunto de caracteres ou collation necessários (UTF-8).
-   A versão do banco de dados está abaixo ou acima do [intervalo suportado](/manual/installation/requirements#required_software) (disponível apenas para usuários com o tipo *Super admin role*).
-   O [housekeeping](/manual/web_interface/frontend_sections/administration/housekeeping) para o [TimescaleDB](/manual/appendix/install/timescaledb) está configurado incorretamente (as tabelas de histórico ou tendência contêm chunks comprimidos, mas as opções *Override item history period* ou *Override item trend period* estão desabilitadas).

[comment]: # ({/9e8c9c13-bfa24672})

[comment]: # ({e5b17c24-76697959})
#### Nós de alta disponibilidade

Se o [cluster de alta disponibilidade](/manual/concepts/server/ha) estiver habilitado, outro bloco de dados será exibido com o status de cada nó de alta disponibilidade.

![](../../../../../assets/en/manual/web_interface/ha_nodes.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do nó, conforme definido na configuração do server.|
|*Endereço*|Endereço IP e porta do nó.|
|*Último acesso*|Hora do último acesso do nó.<br>Ao passar o mouse sobre a célula, é exibido o timestamp do último acesso em formato longo.|
|*Status*|Status do nó. As linhas da tabela são classificadas por esses status nesta ordem de prioridade:<br>**Ativo** - o nó está ativo e funcionando<br>**Indisponível** - o nó não foi visto por mais tempo do que o atraso de failover (você pode querer descobrir o motivo)<br>**Parado** - o nó foi parado ou não pôde ser iniciado (você pode querer iniciá-lo ou excluí-lo)<br>**Standby** - o nó está ativo e aguardando|

[comment]: # ({/e5b17c24-76697959})
