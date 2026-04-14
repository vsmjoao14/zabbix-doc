[comment]: # ({c90ed234-7050624a})
# 1 Instalação do agent do Windows a partir do MSI

[comment]: # ({/c90ed234-7050624a})

[comment]: # ({649b9b39-04777b60})
#### Visão geral

O agent do Zabbix pode ser instalado no Windows usando pacotes de instalação MSI de 32 ou 64 bits, disponíveis para [download](https://www.zabbix.com/download_agents?os=Windows).

Os requisitos mínimos do sistema operacional para instalação via MSI são:

-   **Para o agent do Zabbix:** Windows XP (64 bits) ou Windows Server 2003
-   **Para o agent 2 do Zabbix:** Windows 10 (32 bits) ou Windows Server 2016

Pacotes de 32 bits não podem ser instalados em sistemas de 64 bits.

Os pacotes incluem:

-   Suporte a TLS (a configuração de TLS é opcional)
-   Utilitários [Zabbix get](/manual/concepts/get) e [Zabbix sender](/manual/concepts/sender) (podem ser instalados junto com o agent/agent 2 do Zabbix ou separadamente)

::: noteimportant
Os pacotes do agent 2 do Zabbix não incluem plugins carregáveis (MongoDB, PostgreSQL, MSSQL), que precisam ser [baixados e instalados](#zabbix-agent-2-loadable-plugins) separadamente.
:::

A instalação pode ser feita usando o [Assistente de Instalação](#installation-from-setup-wizard) ou a [linha de comando](#installation-from-command-line).

Embora a instalação usando pacotes MSI seja totalmente suportada, recomenda-se instalar pelo menos o [Microsoft .NET Framework 2](https://dotnet.microsoft.com/en-us/download/dotnet-framework) para um tratamento adequado de erros.

::: noteimportant
Recomenda-se usar o local de instalação padrão fornecido pelo instalador.
Usar um local personalizado sem as permissões necessárias pode comprometer a segurança da instalação.
:::

[comment]: # ({/649b9b39-04777b60})

[comment]: # ({f3073f83-0fc3b21c})
#### Instalação pelo Assistente de Configuração

As etapas de instalação a seguir se aplicam tanto ao Zabbix agent quanto ao Zabbix agent 2.

1\. Clique duas vezes no arquivo MSI baixado para iniciar a instalação:

![](../../../../assets/en/manual/installation/install_from_packages/msi0_b.png){width="600"}

2\. Aceite o Contrato de Licença do Usuário Final:

![](../../../../assets/en/manual/installation/install_from_packages/msi0_c.png){width="600"}

3\. Selecione os componentes do Zabbix ([Agent daemon](/manual/concepts/agent), [Zabbix sender](/manual/concepts/sender), [Zabbix get](/manual/concepts/get)) a serem instalados:

::: noteimportant
Recomenda-se usar o local de instalação padrão fornecido pelo instalador.
Usar um local personalizado sem as permissões necessárias pode comprometer a segurança da instalação.
:::

![](../../../../assets/en/manual/installation/install_from_packages/msi0_f.png){width="600"}

4\. Configure os seguintes parâmetros.
Seus valores serão definidos no arquivo de configuração do Zabbix agent:

|Parâmetro|Descrição|
|--|--------|
|*Host name*|O nome do host da máquina onde o Zabbix agent está sendo instalado. Define o parâmetro [Hostname](/manual/appendix/config/zabbix_agentd_win#hostname).|
|*Zabbix server IP/DNS*|Uma lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS dos Zabbix servers ou Zabbix proxies. Este parâmetro é **obrigatório**. Define o parâmetro [Server](/manual/appendix/config/zabbix_agentd_win#server).|
|*Agent listen port*|O agent irá escutar neste porto por conexões do server. Define o parâmetro [ListenPort](/manual/appendix/config/zabbix_agentd_win#listenport).|
|*Server or Proxy for active checks*|O endereço do Zabbix server/proxy ou configuração de cluster para obter [verificações ativas](/manual/appendix/items/activepassive). O endereço do server/proxy é um endereço IP ou nome DNS e porta opcional separada por dois pontos. Define o parâmetro [ServerActive](/manual/appendix/config/zabbix_agentd_win#serveractive).|
|*Enable PSK*|Marque a caixa de seleção para habilitar o suporte a TLS [usando chaves pré-compartilhadas](/manual/encryption/using_pre_shared_keys). Define os parâmetros [TLSConnect](/manual/appendix/config/zabbix_agentd_win#tlsconnect) e [TLSAccept](/manual/appendix/config/zabbix_agentd_win#tlsaccept) como `psk`.|
|*Add agent location to the PATH*|Marque a caixa de seleção para adicionar o local do Zabbix agent à variável PATH do sistema.|

::: noteclassic
Se um Zabbix agent existente for detectado, os valores dos parâmetros de seu arquivo de configuração serão exibidos.
Além disso, o arquivo de configuração existente será renomeado durante a instalação e um novo arquivo de configuração será criado.
:::

![](../../../../assets/en/manual/installation/install_from_packages/msi0_d.png){width="600"}

5\. Configure os parâmetros PSK se você marcou a caixa *Enable PSK* na etapa anterior.
Esses parâmetros também serão definidos no arquivo de configuração do Zabbix agent:

|Parâmetro|Descrição|
|--|--------|
|*Pre-shared key identity*|A string de identidade da chave pré-compartilhada. Define o parâmetro [TLSPSKIdentity](/manual/appendix/config/zabbix_agentd_win#tlspskidentity).|
|*Pre-shared key value*|O valor da string da chave pré-compartilhada. Cria o arquivo psk.key contendo a chave e define o parâmetro [TLSPSKFile](/manual/appendix/config/zabbix_agentd_win#tlspskfile) para o local da chave (padrão: `C:\Program Files\Zabbix Agent\psk.key`). É **recomendado** restringir o acesso ao arquivo da chave pré-compartilhada ajustando as configurações de segurança do arquivo para que apenas o Zabbix agent (ou o usuário que executa o agent) possa lê-lo.|

![](../../../../assets/en/manual/installation/install_from_packages/msi0_e.png){width="600"}

6\. Clique em *Install* para iniciar a instalação.

Todos os componentes Zabbix selecionados e o arquivo de configuração do Zabbix agent serão instalados no local especificado (padrão: `C:\Program Files\Zabbix Agent`).
O mesmo se aplica ao Zabbix agent 2, exceto que arquivos de configuração adicionais para seus [plugins integrados](/manual/extensions/plugins#built-in-plugins) serão instalados na subpasta `zabbix_agent2.d\plugins.d`.

Além disso, o zabbix\_agentd.exe (ou zabbix\_agent2.exe) será configurado como um serviço do Windows com inicialização automática atrasada (ou inicialização automática em versões do Windows anteriores ao Windows Vista/Server 2008).

Se uma versão diferente do Zabbix agent estiver em execução durante a instalação, será solicitado que você escolha entre fechar o aplicativo e tentar reiniciá-lo ou deixá-lo aberto, caso em que será necessário reiniciar o computador.

![](../../../../assets/en/manual/installation/install_from_packages/msi0_g.png){width="600"}

7\. Clique no botão *Finish* para sair do Assistente de Configuração.

![](../../../../assets/en/manual/installation/install_from_packages/msi0_h.png){width="600"}

[comment]: # ({/f3073f83-0fc3b21c})

[comment]: # ({66a1b122-1ca3dd90})
#### Instalação pela linha de comando

O agent do Zabbix pode ser instalado pela linha de comando executando o instalador MSI com o [msiexec](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msiexec). Por exemplo:

```bash
msiexec.exe /l*v "C:\package.log" /i "C:\zabbix_agent-7.0.0-windows-amd64-openssl.msi" /qn+ SERVER=192.0.2.0
```

Este método permite instalações não assistidas e configurações personalizadas usando parâmetros.

[comment]: # ({/66a1b122-1ca3dd90})

[comment]: # ({a831554a-89028c66})
##### Parâmetros suportados

Os pacotes de instalação MSI do Zabbix agent suportam os seguintes parâmetros tanto para o Zabbix agent quanto para o Zabbix agent 2.

::: noteclassic
Os parâmetros do Zabbix agent/agent2 são definidos no arquivo de configuração durante a instalação.
Clique no nome do parâmetro para ver sua descrição detalhada e exemplos de configuração na página [Zabbix agent (Windows)](/manual/appendix/config/zabbix_agentd_win).
Para o Zabbix agent 2, consulte a página [Zabbix agent 2 (Windows)](/manual/appendix/config/zabbix_agent2_win).
:::

|Parâmetro|Descrição|
|--|--------|
|ADDDEFAULT|Uma lista de componentes separados por vírgula para instalar em sua configuração padrão. Para mais informações, consulte [propriedade ADDDEFAULT](https://learn.microsoft.com/en-us/windows/win32/msi/adddefault).<br>Valores possíveis: `AgentProgram`, `GetProgram`, `SenderProgram`, `ALL`<br>Exemplo: `ADDDEFAULT=AgentProgram,GetProgram`|
|ADDLOCAL|Uma lista de componentes separados por vírgula para instalar localmente. Para mais informações, consulte [propriedade ADDLOCAL](https://learn.microsoft.com/en-us/windows/win32/msi/addlocal).<br>Valores possíveis: `AgentProgram`, `GetProgram`, `SenderProgram`, `ALL`<br>Exemplo: `ADDLOCAL=AgentProgram,SenderProgram`|
|ALLOWDENYKEY|Uma lista de parâmetros AllowKey ou DenyKey separados por ponto e vírgula para [restringir verificações do Zabbix agent](/manual/config/items/restrict_checks). Se necessário, use uma barra invertida para escapar o delimitador (`\;`). Define os parâmetros [AllowKey](/manual/appendix/config/zabbix_agentd#allowkey) e [DenyKey](/manual/appendix/config/zabbix_agentd#denykey) no arquivo de configuração do agent.<br>Exemplo: `ALLOWDENYKEY="AllowKey=system.run[more C:\Windows\System32\drivers\etc\hosts\\; echo 'File read complete'];DenyKey=system.run[*]"`|
|CONF|O caminho completo para um [arquivo de configuração de template](#examples) para o Zabbix agent. Durante a instalação, este arquivo se tornará o arquivo de configuração do agent. O arquivo deve conter pelo menos os parâmetros [Server](/manual/appendix/config/zabbix_agentd#server) e [LogFile](/manual/appendix/config/zabbix_agentd#logfile).<br>Exemplo: `CONF="C:\full\path\to\example.conf"`|
|DONOTSTART|Use `DONOTSTART=1` para impedir que o instalador MSI inicie o serviço do Zabbix agent.<br>Suportado em pacotes de instalação MSI desde o Zabbix 7.0.22.|
|ENABLEPATH|Use `ENABLEPATH=1` para adicionar a localização do Zabbix agent à variável PATH do sistema.|
|[ENABLEPERSISTENTBUFFER](/manual/appendix/config/zabbix_agent2_win#enablepersistentbuffer)|Somente Zabbix agent 2. Habilita o uso de armazenamento persistente local para itens ativos.|
|[HOSTINTERFACE](/manual/appendix/config/zabbix_agentd_win#hostinterface)|Um parâmetro opcional que define a interface do host.|
|[HOSTMETADATA](/manual/appendix/config/zabbix_agentd_win#hostmetadata)|Um parâmetro opcional que define os metadados do host.|
|[HOSTMETADATAITEM](/manual/appendix/config/zabbix_agentd_win#hostmetadataitem)|Um parâmetro opcional que define um item usado para obter os metadados do host.|
|[HOSTNAME](/manual/appendix/config/zabbix_agentd_win#hostname)|Um parâmetro opcional que define o nome do host.|
|[HOSTNAMEITEM](/manual/appendix/config/zabbix_agentd_win#hostnameitem)|Um parâmetro opcional que define um item usado para obter o nome do host.<br>Suportado em pacotes de instalação MSI desde o Zabbix 7.0.22.|
|[INCLUDE](/manual/appendix/config/zabbix_agentd_win#include)|Uma lista de arquivos individuais separados por ponto e vírgula ou todos os arquivos em um diretório para incluir no arquivo de configuração do Zabbix agent.|
|INSTALLFOLDER|O caminho completo para uma pasta onde os componentes do Zabbix e o arquivo de configuração do Zabbix agent serão instalados. Para o Zabbix agent 2, arquivos de configuração adicionais para [plugins embutidos](/manual/extensions/plugins#built-in-plugins) serão instalados na subpasta `zabbix_agent2.d\plugins.d`.<br>Exemplo: `INSTALLFOLDER="C:\Program Files\Zabbix Agent"`|
|[LISTENIP](/manual/appendix/config/zabbix_agentd_win#listenip)|Uma lista de endereços IP separados por vírgula nos quais o agent deve escutar.|
|[LISTENPORT](/manual/appendix/config/zabbix_agentd_win#listenport)|O agent irá escutar nesta porta por conexões do server.|
|[LOGFILE](/manual/appendix/config/zabbix_agentd_win#logfile)|O nome do arquivo de log do Zabbix agent.|
|[LOGTYPE](/manual/appendix/config/zabbix_agentd_win#logtype)|O tipo de saída do log.|
|NONMSICONFNAME|O caminho completo para um [arquivo de configuração personalizado](#examples) para o Zabbix agent. Durante a instalação, quaisquer parâmetros de configuração válidos do agent presentes neste arquivo (limitados aos listados nesta tabela) serão gravados no novo arquivo de configuração do agent. O arquivo deve conter pelo menos o parâmetro [Server](/manual/appendix/config/zabbix_agentd#server).<br>Exemplo: `NONMSICONFNAME="C:\full\path\to\example.conf"`|
|[PERSISTENTBUFFERFILE](/manual/appendix/config/zabbix_agent2_win#persistentbufferfile)|Somente Zabbix agent 2. O arquivo onde o Zabbix agent 2 deve manter o banco de dados SQLite.|
|[PERSISTENTBUFFERPERIOD](/manual/appendix/config/zabbix_agent2_win#persistentbufferperiod)|Somente Zabbix agent 2. O período de tempo pelo qual os dados devem ser armazenados quando não houver conexão com o server ou proxy.|
|[SERVER](/manual/appendix/config/zabbix_agentd_win#server)|Uma lista de endereços IP separados por vírgula, opcionalmente em notação CIDR, ou nomes DNS de Zabbix servers ou Zabbix proxies. Este parâmetro é **obrigatório**, exceto quando STARTAGENTS está definido como 0.|
|[SERVERACTIVE](/manual/appendix/config/zabbix_agentd_win#serveractive)|O endereço do Zabbix server/proxy ou configuração de cluster para obter verificações ativas.|
|SKIP|Use `SKIP=fw` para impedir que o instalador MSI adicione uma regra de exceção do Firewall do Windows para o Zabbix agent.|
|[SOURCEIP](/manual/appendix/config/zabbix_agentd_win#sourceip)|O endereço IP de origem para conexões de saída para o Zabbix server ou Zabbix proxy, ou para fazer conexões ao executar alguns itens (web.page.get, net.tcp.port, etc.).<br>Suportado em pacotes de instalação MSI desde o Zabbix 7.0.22.|
|[STARTAGENTS](/manual/appendix/config/zabbix_agentd_win#startagents)|O número de instâncias pré-forked do zabbix_agentd que processam verificações passivas.<br>Se definido como 0, as verificações passivas são desabilitadas e o agent não escutará em nenhuma porta TCP.<br>Suportado em pacotes de instalação MSI desde o Zabbix 7.0.22.|
|STARTUPTYPE|Tipo de inicialização do serviço do Zabbix agent. Valores possíveis:<br>**automatic** - inicia o serviço automaticamente na inicialização do Windows;<br>**delayed** - *(padrão)* atrasa o início do serviço após a conclusão da inicialização dos serviços iniciados automaticamente (disponível no Windows Vista/Server 2008 e versões posteriores);<br>**manual** - inicia o serviço manualmente (por um usuário ou aplicativo);<br>**disabled** - desabilita o serviço para que ele não possa ser iniciado por um usuário ou aplicativo.<br>Exemplo: `STARTUPTYPE=disabled`|
|[STATUSPORT](/manual/appendix/config/zabbix_agent2_win#statusport)|Somente Zabbix agent 2. Se definido, o agent irá escutar nesta porta por solicitações de status HTTP (http://localhost:<port>/status).|
|[TIMEOUT](/manual/appendix/config/zabbix_agentd_win#timeout)|Especifica quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com o Zabbix proxy ou server.|
|[TLSACCEPT](/manual/appendix/config/zabbix_agentd_win#tlsaccept)|As conexões de entrada a serem aceitas (usado para verificações passivas). Se definido como `psk`, então TLSCONNECT também será definido como `psk` (a menos que especificado de outra forma).|
|[TLSCAFILE](/manual/appendix/config/zabbix_agentd_win#tlscafile)|O caminho completo de um arquivo contendo os certificados CA(s) de nível superior para verificação do certificado do peer.|
|[TLSCERTFILE](/manual/appendix/config/zabbix_agentd_win#tlscertfile)|O caminho completo de um arquivo contendo o certificado do agent ou cadeia de certificados.|
|[TLSCONNECT](/manual/appendix/config/zabbix_agentd_win#tlsconnect)|Como o agent deve se conectar ao Zabbix server ou proxy (usado para verificações ativas). Se definido como `psk`, então TLSACCEPT também será definido como `psk` (a menos que especificado de outra forma).|
|[TLSCRLFILE](/manual/appendix/config/zabbix_agentd_win#tlscrlfile)|O caminho completo de um arquivo contendo certificados revogados.|
|[TLSKEYFILE](/manual/appendix/config/zabbix_agentd_win#tlskeyfile)|O caminho completo de um arquivo contendo a chave privada do Zabbix agent.|
|[TLSPSKFILE](/manual/appendix/config/zabbix_agentd_win#tlspskfile)|O caminho completo de um arquivo contendo a chave pré-compartilhada do Zabbix agent. Se ambos TLSPSKFILE e TLSPSKVALUE estiverem definidos, o valor de TLSPSKVALUE será gravado no arquivo especificado em TLSPSKFILE. É **recomendado** restringir o acesso ao arquivo da chave pré-compartilhada ajustando as configurações de segurança do arquivo para que apenas o Zabbix agent (ou o usuário que executa o agent) possa lê-lo.|
|[TLSPSKIDENTITY](/manual/appendix/config/zabbix_agentd_win#tlspskidentity)|A string de identidade da chave pré-compartilhada.|
|TLSPSKVALUE|O valor da string da chave pré-compartilhada. Se ambos TLSPSKFILE e TLSPSKVALUE estiverem definidos, o valor de TLSPSKVALUE será gravado no arquivo especificado em TLSPSKFILE.<br>Exemplo: `TLSPSKVALUE=1f87b595725ac58dd977beef14b97461a7c1045b9a1c963065002c5473194952`|
|[TLSSERVERCERTISSUER](/manual/appendix/config/zabbix_agentd_win#tlsservercertissuer)|O emissor do certificado do server (proxy) permitido.|
|[TLSSERVERCERTSUBJECT](/manual/appendix/config/zabbix_agentd_win#tlsservercertsubject)|O assunto do certificado do server (proxy) permitido.|
|[UNSAFEUSERPARAMETERS](/manual/appendix/config/zabbix_agentd_win#unsafeuserparameters)|Permite que todos os caracteres sejam passados como argumentos para parâmetros definidos pelo usuário.<br>Suportado em pacotes de instalação MSI desde o Zabbix 7.0.22.|

[comment]: # ({/a831554a-89028c66})

[comment]: # ({39c275d5-bfabef9c})
##### Exemplos

O exemplo a seguir instala o agent Zabbix com configuração personalizada.
Também habilita o suporte a TLS [usando chaves pré-compartilhadas](/manual/encryption/using_pre_shared_keys).

```bash
mkdir "C:\Program Files\Zabbix Agent" 2>nul
msiexec.exe /l*v "C:\package.log" /i "C:\zabbix_agent-7.0.0-windows-amd64-openssl.msi" /qn+^
 SERVER=192.0.2.0^
 INSTALLFOLDER="C:\Program Files\Zabbix Agent"^
 HOSTNAME=LAPTOP-IKP7S51S^
 TLSACCEPT=psk^
 TLSCONNECT=psk^
 TLSPSKIDENTITY="PSK 001"^
 TLSPSKFILE="C:\Program Files\Zabbix Agent\psk.key"^
 TLSPSKVALUE=1f87b595725ac58dd977beef14b97461a7c1045b9a1c963065002c5473194952^
 ENABLEPATH=1^
 ALLOWDENYKEY="AllowKey=system.run[type C:\Windows\System32\drivers\etc\hosts];DenyKey=system.run[*]"
```

O próximo exemplo instala uma versão mais recente do agent Zabbix e usa um **arquivo de configuração de template** (`CONF="C:\agent-template.conf"`).
Durante a instalação, este arquivo se tornará o arquivo de configuração do agent.
Para herdar parâmetros do arquivo de configuração antigo, use marcadores de parâmetro (por exemplo, `[AllowDenyKey]`).

```bash
msiexec.exe /l*v "C:\package.log" /i "C:\zabbix_agent-7.0.1-windows-amd64-openssl.msi" /qn+ CONF="C:\agent-template.conf"

# Exemplo de agent-template.conf:
LogFile=[LogFile]
[AllowDenyKey]
Server=192.0.2.8
Hostname=DESKTOP-X9F4A2B
[Include]
[TLSConnect]
[TLSAccept]
[TLSPSKIdentity]
[TLSPSKFile]
```

Alternativamente, você pode usar um **arquivo de configuração personalizado** (`NONMSICONFNAME="C:\agent-custom.conf"`).
Durante a instalação, quaisquer parâmetros de configuração válidos do agent presentes neste arquivo (limitados aos listados na tabela acima) serão gravados no novo arquivo de configuração do agent criado.
Para manter a configuração existente do agent, defina os parâmetros a serem preservados.

```bash
msiexec.exe /l*v "C:\package.log" /i "C:\zabbix_agent-7.0.1-windows-amd64-openssl.msi" /qn+ NONMSICONFNAME="C:\agent-custom.conf"

# Exemplo de agent-custom.conf:
Server=192.0.2.8
Hostname=DESKTOP-X9F4A2B
```

[comment]: # ({/39c275d5-bfabef9c})

[comment]: # ({cfbca45f-9b130c01})
#### Plugins carregáveis do Zabbix agent 2

Plugins [carregáveis](/manual/extensions/plugins#loadable-plugins) do Zabbix agent 2 podem ser instalados no Windows usando pacotes de instalação MSI de 64 bits, disponíveis para [download](https://www.zabbix.com/download_agents?version=7.0+LTS&os=Windows&encryption=No+encryption).
O plugin Ember+ está incluído nesses pacotes desde o Zabbix 7.0.10.

Os requisitos mínimos de SO para instalação via MSI são Windows 10 (64 bits) ou Windows Server 2016.

Assim como o Zabbix agent/agent2, os plugins carregáveis podem ser instalados usando o Assistente de Instalação ou a linha de comando.

::: noteimportant
Antes de instalar um plugin, verifique o arquivo README do mesmo.
Ele pode conter requisitos específicos e instruções de instalação.
:::

[comment]: # ({/cfbca45f-9b130c01})

[comment]: # ({5511d19a-a26895d4})
##### Instalação pelo Assistente de Configuração

1\. Clique duas vezes no arquivo MSI baixado para iniciar a instalação.

2\. Aceite o Contrato de Licença do Usuário Final.

3\. Selecione os plugins carregáveis do Zabbix agent 2 a serem instalados.

::: noteimportant
Recomenda-se usar o local de instalação padrão fornecido pelo instalador.
Usar um local personalizado sem as permissões necessárias pode comprometer a segurança da instalação.
:::

4\. Clique em *Instalar* para iniciar a instalação.

Todos os plugins carregáveis do Zabbix agent 2 selecionados serão instalados no local especificado (padrão: `C:\Program Files\Zabbix Agent 2`), com seus arquivos de configuração instalados na subpasta `zabbix_agent2.d`.

5\. Clique no botão *Concluir* para sair do Assistente de Configuração.

[comment]: # ({/5511d19a-a26895d4})

[comment]: # ({07becd64-66e05c49})
##### Instalação pela linha de comando

Os plugins carregáveis do agent 2 do Zabbix podem ser instalados pela linha de comando executando o instalador MSI com o [msiexec](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msiexec). Por exemplo:

```bash
msiexec.exe /l*v "C:\package.log" /i "C:\zabbix_agent2_plugins-7.0.0-windows-amd64.msi" /qn+
```

Os pacotes do instalador MSI dos plugins carregáveis do agent 2 do Zabbix suportam os seguintes parâmetros.

|Parâmetro|Descrição|
|--|--------|
|ADDDEFAULT|Uma lista de componentes separados por vírgula para instalar em sua configuração padrão. Para mais informações, veja [propriedade ADDDEFAULT](https://learn.microsoft.com/en-us/windows/win32/msi/adddefault).<br>Valores possíveis: `ALL`, `EmberplusPlugin`, `MongodbPlugin`, `MssqlPlugin`, `PostgresqlPlugin`<br>Exemplo: `ADDDEFAULT=MongodbPlugin,PostgresqlPlugin`|
|ADDLOCAL|Uma lista de componentes separados por vírgula para instalar localmente. Para mais informações, veja [propriedade ADDLOCAL](https://learn.microsoft.com/en-us/windows/win32/msi/addlocal).<br>Valores possíveis: `ALL`, `EmberplusPlugin`, `MongodbPlugin`, `MssqlPlugin`, `PostgresqlPlugin`<br>Exemplo: `ADDLOCAL=MongodbPlugin,MssqlPlugin`|
|INSTALLFOLDER|O caminho completo para uma pasta onde os componentes do Zabbix serão instalados, com seus arquivos de configuração instalados na subpasta `zabbix_agent2.d`.<br>Exemplo: `INSTALLFOLDER="C:\Program Files\Zabbix Agent 2"`|

[comment]: # ({/07becd64-66e05c49})
