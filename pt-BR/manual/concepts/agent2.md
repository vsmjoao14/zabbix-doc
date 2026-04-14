[comment]: # ({d60be363-d60be363})
# 3 Agent 2

[comment]: # ({/d60be363-d60be363})

[comment]: # ({72fba9e6-734dc3ed})
#### Visão geral

O agent 2 do Zabbix é uma nova geração do [agent do Zabbix](/manual/concepts/agent), escrito em Go (com algum código C reutilizado do agent do Zabbix).
Ele foi projetado para:

-   Reduzir o número de conexões TCP.
-   Fornecer melhor [concorrência de verificações](#check-concurrency).
-   Ser facilmente extensível com [plugins](/manual/extensions/plugins), que fornecem verificações simples com código mínimo e suportam verificações complexas consistindo em scripts de longa duração e coleta de dados independente com relatórios periódicos.
-   Funcionar como um substituto para o agent do Zabbix, suportando todos os recursos anteriores.

Todas as métricas suportadas pelo agent 2 do Zabbix são coletadas por plugins.

[comment]: # ({/72fba9e6-734dc3ed})

[comment]: # ({1b14c074-eaa0f2bb})
##### Checagens passivas e ativas

O Zabbix agent 2 suporta [checagens passivas e ativas](/manual/concepts/agent#passive-and-active-checks), assim como o Zabbix agent.
Além disso, as checagens ativas do Zabbix agent 2 suportam [intervalos flexíveis/agendados](/manual/config/items/item/custom_intervals) e [concorrência de checagens](#check-concurrency) dentro de um mesmo server ativo.

::: noteclassic
  Por padrão, após uma reinicialização, o Zabbix agent 2 agendará a primeira coleta de dados para checagens ativas em um momento condicionalmente aleatório 
  dentro do intervalo de atualização do item para evitar picos no uso de recursos. Para realizar checagens ativas que não possuem 
  *Agendamento* [intervalo de atualização](/manual/config/items/item/custom_intervals#scheduling-intervals) imediatamente após a reinicialização do agent, 
  defina o parâmetro `ForceActiveChecksOnStart` (nível global) ou `Plugins.<Plugin name>.System.ForceActiveChecksOnStart` (afeta apenas checagens de plugins específicos) 
  no [arquivo de configuração](/manual/appendix/config/zabbix_agent2). O parâmetro no nível do plugin, se definido, substituirá o parâmetro global.
:::

[comment]: # ({/1b14c074-eaa0f2bb})

[comment]: # ({05315122-05ea1336})
##### Verificação de concorrência

As verificações de diferentes plugins podem ser executadas simultaneamente. O número de verificações simultâneas dentro de um plugin é limitado pela configuração de capacidade do plugin. Cada plugin pode ter uma configuração de capacidade codificada (1000 por padrão) que pode ser reduzida usando a configuração `Plugins.<PluginName>.System.Capacity=N` no parâmetro de [configuração](#configuration-file) *Plugins*.

[comment]: # ({/05315122-05ea1336})

[comment]: # ({ec9f8f5e-a2064519})
#### Plataformas suportadas

Para plataformas suportadas, consulte a página de [Requisitos](/manual/installation/requirements#supported-platforms).

[comment]: # ({/ec9f8f5e-a2064519})

[comment]: # ({873a3d8f-72764340})
#### Agent 2 em sistemas UNIX-like

O agent 2 do Zabbix em sistemas UNIX-like é executado no host que está sendo monitorado.

[comment]: # ({/873a3d8f-72764340})

[comment]: # ({67720010-cabc0f5f})
##### Instalação

O agent 2 do Zabbix pode ser instalado em sistemas baseados em Linux usando um dos seguintes métodos:

-   [Pacotes Zabbix](https://www.zabbix.com/download?zabbix=7.0) - selecione o componente Agent 2 (após selecionar sua versão do Zabbix, distribuição do SO e versão do SO) e siga as instruções.
-   [Fontes do Zabbix](https://www.zabbix.com/download_sources#70LTS) - baixe os arquivos fonte e compile o agent [configurando](/manual/installation/install#configure-the-sources) com a opção `--enable-agent2`.

::: noteclassic
As capacidades de monitoramento do agent 2 do Zabbix podem ser estendidas com plugins carregáveis, que estão disponíveis separadamente.
Para mais detalhes, veja [Plugins carregáveis](/manual/extensions/plugins#loadable-plugins).
:::

::: noteimportant
Desde o Zabbix 7.0.5, os pacotes do agent 2 do Zabbix não estão mais disponíveis para [RHEL 6](https://repo.zabbix.com/zabbix/6.0/rhel/6/x86_64/) devido ao Go 1.22 (e mais recente) ser incompatível com o GCC 4.4.7 fornecido pelo RHEL 6, o que resulta em erros de compilação.
Note, entretanto, que os [pacotes do agent do Zabbix](/manual/installation/install_from_packages/rhel) ainda são suportados.
:::

[comment]: # ({/67720010-cabc0f5f})

[comment]: # ({f79f1140-8b65e9b6})
##### Se instalado como pacote

O agent Zabbix 2 é executado como um processo em primeiro plano e depende de um gerenciador de serviços externo (por exemplo, systemd) para execução em segundo plano;
O agent Zabbix 2 não possui suporte interno à execução como daemon no Linux.

O agent pode ser iniciado executando:

    systemctl start zabbix-agent2

Para parar, reiniciar ou verificar o status do agent Zabbix 2, use
os seguintes comandos:

    systemctl stop zabbix-agent2
    systemctl restart zabbix-agent2
    systemctl status zabbix-agent2

[comment]: # ({/f79f1140-8b65e9b6})

[comment]: # ({2208a6cd-8774d810})
##### Iniciar manualmente

Você pode iniciar o agent do Zabbix localizando o binário zabbix\_agent2 e executando-o diretamente; por exemplo:

    zabbix_agent2

[comment]: # ({/2208a6cd-8774d810})

[comment]: # ({27b40128-802c2766})
#### Agent 2 em sistemas Windows

O agent 2 do Zabbix é executado como um processo independente; no entanto, também pode ser executado como um serviço do Windows.

[comment]: # ({/27b40128-802c2766})

[comment]: # ({d3593e47-e7f8f342})
##### Instalação

O agent Zabbix 2 pode ser instalado no Windows usando um dos seguintes métodos:

-   [Binários pré-compilados do agent Zabbix](https://www.zabbix.com/download_agents?version=7.0+LTS) - baixe o pacote do instalador MSI do agent e siga as instruções na página [Instalação do agent no Windows a partir do MSI](/manual/installation/install_from_packages/win_msi).
-   [Fontes do Zabbix](https://www.zabbix.com/download_sources#70LTS) - baixe os arquivos fonte e siga as instruções na página [Compilando o agent Zabbix 2 no Windows](/manual/installation/install/building_zabbix_agent_2_on_windows).

::: noteclassic
As capacidades de monitoramento do agent Zabbix 2 podem ser estendidas com plugins carregáveis, que estão disponíveis separadamente.
Para mais detalhes, veja [Plugins carregáveis](/manual/extensions/plugins#loadable-plugins).
:::

Veja a página [Agent Zabbix no Microsoft Windows](/manual/appendix/install/windows_agent#installing_agent_as_windows_service) para detalhes adicionais sobre a instalação do agent Zabbix 2 (a partir de um arquivo ZIP) como um serviço do Windows.

[comment]: # ({/d3593e47-e7f8f342})

[comment]: # ({9893a40f-45c02f12})
#### Opções

Os seguintes parâmetros de linha de comando podem ser usados com o Zabbix agent 2:

|Parâmetro|Descrição|
|--|--------|
|**agent UNIX e Windows**|<|
|-c --config <config-file>|Caminho para o arquivo de configuração.<br>Você pode usar esta opção para especificar um arquivo de configuração que não seja o padrão.<br>No UNIX, o padrão é /usr/local/etc/zabbix\_agent2.conf ou conforme definido pelas variáveis de [tempo de compilação](/manual/installation/install#installing_zabbix_daemons) *--sysconfdir* ou *--prefix*<br>No Windows, o padrão é C:\\Program Files\\Zabbix Agent 2\\zabbix\_agent2.conf|
|-f --foreground|Executa o Zabbix agent em primeiro plano (padrão: true).|
|-p --print|Imprime os items conhecidos e sai.<br>*Nota*: Para retornar também os resultados de [parâmetros de usuário](/manual/config/items/userparameters), você deve especificar o arquivo de configuração (se não estiver no local padrão).|
|-t --test <item key>|Testa o item especificado e sai.<br>*Nota*: Para retornar também os resultados de [parâmetros de usuário](/manual/config/items/userparameters), você deve especificar o arquivo de configuração (se não estiver no local padrão).|
|-T --test-config|Valida o arquivo de configuração e sai.|
|-h --help|Imprime informações de ajuda e sai.|
|-v --verbose|Imprime informações de depuração. Use esta opção com as opções -p e -t.|
|-V --version|Imprime a versão do agent e informações de licença.|
|-R --runtime-control <option>|Executa funções administrativas. Veja [controle em tempo de execução](/manual/concepts/agent2#runtime_control).|
|**Somente agent Windows**|<|
|-m --multiple-agents|Usa múltiplas instâncias do agent (com as opções -i, -d, -s, -x).<br>Para distinguir os nomes dos serviços das instâncias, cada nome de serviço incluirá o valor de Hostname do arquivo de configuração especificado.|
|-S --startup-type <value>|Define o tipo de inicialização do serviço Zabbix agent para Windows. Valores permitidos:<br>`automatic` - *(padrão)* inicia o serviço automaticamente na inicialização do Windows;<br>`delayed` - atrasa o início do serviço após a conclusão da inicialização dos serviços iniciados automaticamente;<br>`manual` - inicia o serviço manualmente (por um usuário ou aplicativo);<br>`disabled` - desativa o serviço, para que não possa ser iniciado por um usuário ou aplicativo.<br>Você pode usar esta opção junto com a opção -i, ou separadamente para modificar o tipo de inicialização de um serviço já instalado.|
|-i --install|Instala o Zabbix agent para Windows como serviço.|
|-d --uninstall|Desinstala o serviço Zabbix agent para Windows.|
|-s --start|Inicia o serviço Zabbix agent para Windows.|
|-x --stop|Para o serviço Zabbix agent para Windows.|


**Exemplos** específicos de uso de parâmetros de linha de comando:

-   imprime todos os items internos do agent com valores
-   testa um parâmetro de usuário com a chave "mysql.ping" definida no arquivo de configuração especificado
-   instala um serviço "Zabbix Agent" para Windows usando o caminho padrão
    para o arquivo de configuração C:\\Program Files\\Zabbix Agent 2\\zabbix\_agent2.conf
-   modifica o tipo de inicialização de um serviço "Zabbix Agent" já instalado para Windows
    usando o arquivo de configuração zabbix\_agent2.conf localizado na mesma
    pasta que o executável do agent

```bash
zabbix_agent2 --print
zabbix_agent2 -t "mysql.ping" -c /etc/zabbix/zabbix_agentd.conf
zabbix_agent2.exe -i
zabbix_agent2.exe -c zabbix_agent2.conf -S delayed
```

[comment]: # ({/9893a40f-45c02f12})

[comment]: # ({cb3974d3-11aa0de0})
##### Controle em tempo de execução

O controle em tempo de execução fornece algumas opções para controle remoto.

|Opção|Descrição|
|--|--------|
|log\_level\_increase|Aumenta o nível de log.|
|log\_level\_decrease|Diminui o nível de log.|
|metrics|Lista as métricas disponíveis.|
|version|Exibe a versão do agent.|
|userparameter\_reload|Recarrega os valores das opções *UserParameter* e *Include* do arquivo de configuração atual.|
|help|Exibe informações de ajuda sobre o controle em tempo de execução.|

Exemplos:

-   aumentando o nível de log para o agent 2
-   imprimindo as opções de controle em tempo de execução

```bash
zabbix_agent2 -R log_level_increase
zabbix_agent2 -R help
```

Desde o Zabbix 7.0.17, os comandos de controle em tempo de execução do agent 2 escrevem a saída em `stdout` (saída padrão) em vez de `stderr` (erro padrão).

[comment]: # ({/cb3974d3-11aa0de0})

[comment]: # ({6a884732-77e9b590})
#### Arquivo de configuração

Os parâmetros de configuração do Zabbix agent 2 correspondem em sua maioria aos do Zabbix agent, com algumas exceções:

|Parâmetros|<|Descrição|
|-|---------|----------|
|Parâmetros de configuração específicos do Zabbix agent 2 |<|<|
| |*ControlSocket* |O caminho do socket de controle em tempo de execução. O Zabbix agent 2 usa um socket de controle para [comandos em tempo de execução](#runtime_control). |
| |*EnablePersistentBuffer*,<br>*PersistentBufferFile*,<br>*PersistentBufferPeriod* |Esses parâmetros são usados para configurar o armazenamento persistente no Zabbix agent 2 para itens ativos. |
| |*ForceActiveChecksOnStart* |Determina se o agent deve realizar verificações ativas imediatamente após a reinicialização ou distribuí-las uniformemente ao longo do tempo. |
| |*Plugins* |Os plugins podem ter seus próprios parâmetros, no formato `Plugins.<Nome do Plugin>.<Parâmetro>=<valor>`. Um parâmetro comum de plugin é `System.Capacity`, que define o limite de verificações que podem ser executadas ao mesmo tempo. |
| |*StatusPort* |A porta em que o Zabbix agent 2 ficará ouvindo para solicitações de status HTTP e exibição de uma lista de plugins configurados e alguns parâmetros internos. |
|Parâmetros de configuração específicos do Zabbix agent não suportados no Zabbix agent 2 |<|<|
| |*AllowRoot*,<br>*User* |Não suportado no Zabbix agent 2 porque ele não suporta daemonização. |
| |*EnableRemoteCommands* |Obsoleto; os parâmetros `AllowKey` e `DenyKey` são usados em ambos os agents. |
| |*ListenBacklog* |Usado no Zabbix agent para definir o número máximo de conexões pendentes na fila TCP. Não suportado no Zabbix agent 2.|
| |*LoadModule*,<br>*LoadModulePath* |Módulos carregáveis não são suportados no Zabbix agent 2. |
| |*MaxLinesPerSecond*,<br>*LogRemoteCommands* |No Zabbix agent 2, `Plugins.Log.MaxLinesPerSecond` e `Plugins.SystemRun.LogRemoteCommands` são usados em vez disso. |
| |*StartAgents* |Este parâmetro é usado no Zabbix agent para aumentar a concorrência de verificações passivas ou desativá-las. No Zabbix agent 2, a concorrência é configurada em nível de plugin e pode ser limitada por uma configuração de capacidade. As verificações passivas são desativadas no Zabbix Agent 2 se o parâmetro `Server` não for especificado.|

Para mais detalhes, consulte as opções do arquivo de configuração para o [Zabbix agent2](/manual/appendix/config/zabbix_agent2).

[comment]: # ({/6a884732-77e9b590})

[comment]: # ({c8c94187-472820ac})
#### Códigos de saída

O agent 2 do Zabbix também pode ser compilado com versões mais antigas do OpenSSL (1.0.1, 1.0.2).

Neste caso, o Zabbix fornece mutexes para bloqueio no OpenSSL. Se um bloqueio ou desbloqueio de mutex falhar, uma mensagem de erro é impressa no fluxo de erro padrão (STDERR) e o Agent 2 é encerrado com o código de retorno 2 ou 3, respectivamente.

[comment]: # ({/c8c94187-472820ac})
