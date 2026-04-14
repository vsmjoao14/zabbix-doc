[comment]: # ({9884b1d2-9884b1d2})
# 10 Agent Zabbix no Microsoft Windows

[comment]: # ({/9884b1d2-9884b1d2})

[comment]: # ({9134e90f-bc82b50c})
#### Configurando o agent

Ambas as gerações dos agents Zabbix são executadas como um serviço do Windows. Para o Zabbix agent 2, substitua *agentd* por *agent2* nas instruções abaixo.

Você pode executar uma única instância do agent Zabbix ou várias instâncias do agent em um host Microsoft Windows. Uma única instância pode usar:

-   o arquivo de configuração padrão, localizado no mesmo diretório que o binário do agent;
-   um arquivo de configuração especificado na linha de comando.

No caso de múltiplas instâncias, cada instância do agent deve ter seu próprio arquivo de configuração (uma das instâncias pode usar o arquivo de configuração padrão).

Um arquivo de configuração de exemplo está disponível no arquivo-fonte do Zabbix como:

-   `conf/zabbix_agentd.conf` para o Zabbix agent;
-   `conf/zabbix_agent2.conf` para o Zabbix agent2.

Se você deseja instalar o agent/agent 2 do Zabbix para Windows como um serviço a partir de um [arquivo compactado](https://www.zabbix.com/download_agents) sem especificar explicitamente o arquivo de configuração, então, antes de instalar o agent:

-   `conf/zabbix_agentd.conf` deve ser copiado manualmente para o diretório onde o zabbix_agentd.exe será instalado;
-   `conf/zabbix_agent2.conf` e o diretório `conf/zabbix_agent2.d` devem ser copiados manualmente para o diretório onde o zabbix_agent2.exe será instalado.

Consulte as opções do [arquivo de configuração](/manual/appendix/config/zabbix_agentd_win) para obter detalhes sobre como configurar o agent Zabbix para Windows.

[comment]: # ({/9134e90f-bc82b50c})

[comment]: # ({352c2165-011f29f0})
##### Parâmetro Hostname

Para executar [cheques ativos](/manual/appendix/items/activepassive#active_checks) em um host, o agent Zabbix precisa ter o hostname definido. Além disso, o valor do hostname definido no lado do agent deve corresponder exatamente ao "[Nome do host](/manual/config/hosts/host)" configurado para o host no frontend.

O valor do hostname no lado do agent pode ser definido pelo parâmetro **Hostname** ou **HostnameItem** no [arquivo de configuração](/manual/appendix/config/zabbix_agentd_win) do agent - ou os valores padrão são usados se nenhum desses parâmetros for especificado.

O valor padrão para o parâmetro **HostnameItem** é o valor retornado pela chave do agent "system.hostname". Para Windows, retorna o resultado da função gethostname(), que consulta os provedores de namespace para determinar o nome do host local. Se nenhum provedor de namespace responder, o nome NetBIOS é retornado.

O valor padrão para **Hostname** é o valor retornado pelo parâmetro HostnameItem. Portanto, na prática, se ambos os parâmetros não forem especificados, o hostname real será o nome NetBIOS do host; o agent Zabbix usará o nome NetBIOS do host para recuperar a lista de cheques ativos do server Zabbix e enviar os resultados para ele.

A chave "system.hostname" suporta dois parâmetros opcionais - *type* e *transform*.

*Type* determina o tipo de nome que o item deve retornar:

-   *netbios* (padrão) - retorna o nome NetBIOS do host, que é limitado a 15 símbolos e está apenas em MAIÚSCULAS;
-   *host* - sensível a maiúsculas e minúsculas, retorna o nome completo e real do host Windows (sem domínio);
-   *shorthost* - retorna a parte do hostname antes do primeiro ponto.
    Retornará a string completa se o nome não contiver um ponto.
-   *fqdn* - retorna o Fully Qualified Domain Name (sem o ponto final).

*Transform* permite especificar uma regra de transformação adicional para o hostname:

-   *none* (padrão) - usa o caso original das letras;
-   *lower* - converte o texto para minúsculas.

Portanto, para simplificar a configuração do arquivo zabbix_agentd.conf e torná-lo unificado, três abordagens diferentes podem ser usadas:

1.  Deixe os parâmetros **Hostname** ou **HostnameItem** indefinidos e o agent Zabbix usará o nome NetBIOS do host como hostname.
2.  Deixe o parâmetro **Hostname** indefinido e defina **HostnameItem** assim:<br>
    **HostnameItem=system.hostname\[host\]** - para que o agent Zabbix use o nome completo e real (sensível a maiúsculas e minúsculas) do host Windows como hostname.<br>
    **HostnameItem=system.hostname\[shorthost,lower\]** - para que o agent Zabbix use apenas a parte do hostname antes do primeiro ponto, convertida em minúsculas.<br>
    **HostnameItem=system.hostname\[fqdn\]** - para que o agent Zabbix use o Fully Qualified Domain Name como hostname.

O nome do host também é usado como parte do nome do serviço do Windows, que é usado para instalar, iniciar, parar e desinstalar o serviço do Windows. Por exemplo, se o arquivo de configuração do agent Zabbix especificar `Hostname=Windows_db_server`, então o agent será instalado como um serviço do Windows "`Zabbix Agent [Windows_db_server]`". Portanto, para ter um nome de serviço do Windows diferente para cada instância do agent Zabbix, cada instância deve usar um nome de host diferente.

[comment]: # ({/352c2165-011f29f0})

[comment]: # ({0c3a3ff4-1c178c2a})
#### Instalando o agent como serviço do Windows

Antes de instalar o agent, copie manualmente o arquivo `conf/zabbix_agentd.conf` para o
diretório onde o zabbix_agentd.exe será instalado.

Para instalar uma única instância do agent Zabbix com o arquivo de configuração padrão:

    zabbix_agentd.exe --install

::: noteimportant
Em um sistema de 64 bits, é necessária uma versão de agent Zabbix de 64 bits
para que todas as verificações relacionadas à execução de processos de 64 bits funcionem
corretamente.
:::

Se você deseja usar um arquivo de configuração diferente do padrão,
deve usar o seguinte comando para instalar o serviço:

    zabbix_agentd.exe --config <seu_arquivo_de_configuração> --install

Um caminho completo para o arquivo de configuração deve ser especificado.

Múltiplas instâncias do agent Zabbix podem ser instaladas como serviços assim:

      zabbix_agentd.exe --config <arquivo_de_configuração_para_instância_1> --install --multiple-agents
      zabbix_agentd.exe --config <arquivo_de_configuração_para_instância_2> --install --multiple-agents
      ...
      zabbix_agentd.exe --config <arquivo_de_configuração_para_instância_N> --install --multiple-agents

O serviço instalado agora deve estar visível no Painel de Controle.

[comment]: # ({/0c3a3ff4-1c178c2a})

[comment]: # ({635edc59-635edc59})
#### Iniciando o agente

Para iniciar o serviço do agente você pode usar o painel de controle ou
faze-lo a partir da linha de comando.

Iniciar uma instância simples do Zabbix Agent com arquivo padrão de
configuração:

 zabbix_agentd.exe --start

Iniciar uma instância simples do Zabbix Agent com arquivo de
configuração específico:

 zabbix_agentd.exe --config <your_configuration_file> --start

Iniciar múltiplas instâncias do Zabbix Agent com arquivo de configuração
específicos:

 zabbix_agentd.exe --config <configuration_file_for_this_instance> --start --multiple-agents

[comment]: # ({/635edc59-635edc59})

[comment]: # ({f3f0d3db-f3f0d3db})
#### Parando o agente

Para parar o serviço do agente você pode usar o painel de controle ou
faze-lo a partir da linha de comando.

Parar uma instância simples do Zabbix Agent com arquivo padrão de
configuração:

  zabbix_agentd.exe --stop

Parar uma instância simples do Zabbix Agent com arquivo de configuração
específico:

  zabbix_agentd.exe --config <your_configuration_file> --stop

Parar múltiplas instâncias do Zabbix Agent com arquivo de configuração
específicos:

 zabbix_agentd.exe --config <configuration_file_for_this_instance> --stop --multiple-agents

[comment]: # ({/f3f0d3db-f3f0d3db})

[comment]: # ({db2e6708-db2e6708})
#### Desinstalar o serviço do agente

Para desinstalar uma instância simples do Zabbix Agent com arquivo
padrão de configuração:

 zabbix_agentd.exe --uninstall

Para desinstalar uma instância simples do Zabbix Agent com arquivo de
configuração específico:

 zabbix_agentd.exe --config <your_configuration_file> --uninstall

Para desinstalar múltiplas instâncias do Zabbix Agent com arquivo de
configuração específicos:

 zabbix_agentd.exe --config <configuration_file_for_instance_1> --uninstall --multiple-agents
 zabbix_agentd.exe --config <configuration_file_for_instance_2> --uninstall --multiple-agents
 ...
 zabbix_agentd.exe --config <configuration_file_for_instance_N> --uninstall --multiple-agents

[comment]: # ({/db2e6708-db2e6708})

[comment]: # ({dec5f8ea-b7b226d1})
#### Limitações

O agent Zabbix para Windows não suporta
configurações não padrão do Windows onde as CPUs são distribuídas
de forma não uniforme entre os nós NUMA. Se as CPUs lógicas forem distribuídas
de forma não uniforme, as métricas de desempenho da CPU podem não estar disponíveis para
algumas CPUs. Por exemplo, se houver 72 CPUs lógicas com 2 nós NUMA,
ambos os nós devem ter 36 CPUs cada.

[comment]: # ({/dec5f8ea-b7b226d1})
