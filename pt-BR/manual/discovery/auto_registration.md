[comment]: # ({1c2455b7-1c2455b7})
# 2 Registro automático de agente ativo

[comment]: # ({/1c2455b7-1c2455b7})

[comment]: # ({0a2dd413-81edbbe2})
#### Visão geral

É possível permitir a autorregistro de agent ativos do Zabbix, após o qual o server pode começar a monitorá-los.
Dessa forma, novos hosts podem ser adicionados para monitoramento sem configurá-los manualmente no server.

O autorregistro pode ocorrer quando um agent ativo, até então desconhecido, solicita verificações.

Esse recurso pode ser muito útil para o monitoramento automático de novos nós em Cloud.
Assim que você tiver um novo nó na Cloud, o Zabbix começará automaticamente a coleta de dados de desempenho e disponibilidade do host.

O autorregistro de agent ativo também suporta o monitoramento de hosts adicionados com verificações passivas.
Quando o agent ativo solicita verificações, desde que os parâmetros de configuração [`ListenIP`](/manual/appendix/config/zabbix_agentd?hl=ListenIP#listenip) ou [`ListenPort`](/manual/appendix/config/zabbix_agentd?hl=ListenIP#listenport) estejam definidos no arquivo de configuração, eles são enviados ao server.
Se vários endereços IP forem especificados, o primeiro é enviado ao server.

O server, ao adicionar o novo host autorregistrado, usa o endereço IP e a porta recebidos para configurar o agent.
Se nenhum valor de endereço IP for recebido, será usado o endereço da conexão recebida.
Se nenhum valor de porta for recebido, será usada a porta 10050.

É possível especificar que o host deve ser autorregistrado com um [nome DNS](#using_dns_as_default_interface) como interface padrão do agent.

O autorregistro é reexecutado:

-   se as informações de [metadados](#using_host_metadata) do host forem alteradas:
    -   devido à alteração do HostMetadata e reinicialização do agent
    -   devido à alteração do valor retornado por HostMetadataItem
-   para hosts criados manualmente sem metadados
-   se um host for alterado manualmente para ser monitorado por outro proxy do Zabbix
-   se o autorregistro para o mesmo host vier de um novo proxy do Zabbix

O intervalo de heartbeat do autorregistro de agent ativo para o Zabbix server e o Zabbix proxy é de 120 segundos.
Portanto, caso um host descoberto seja excluído, o autorregistro será reexecutado em 120 segundos.

[comment]: # ({/0a2dd413-81edbbe2})

[comment]: # ({5d32b87c-5d32b87c})
#### Configuração

[comment]: # ({/5d32b87c-5d32b87c})

[comment]: # ({9340f4a0-bf3762f0})
##### Especificar o servidor

Certifique-se de que o Zabbix server está identificado no [arquivo de configuração](/manual/appendix/config/zabbix_agentd) do agent - `zabbix_agentd.conf`:

```ini
ServerActive=10.0.0.1
```

A menos que você defina especificamente um *Hostname* em `zabbix_agentd.conf`, o nome do host do sistema onde o agent está localizado será usado pelo server para nomear o host.
O nome do host do sistema no Linux pode ser obtido executando o comando `hostname`.

Se *Hostname* for definido na configuração do Zabbix agent como uma lista de hosts separada por vírgulas, hosts serão criados para todos os nomes de host listados.

Reinicie o agent após fazer qualquer alteração no arquivo de configuração.

[comment]: # ({/9340f4a0-bf3762f0})

[comment]: # ({85d2dacb-7b103292})
##### Ação para autoregistro de agent ativo

Quando o server recebe uma solicitação de autoregistro de um agent, ele chama uma [ação](/manual/config/notifications/action).
Uma ação com fonte de evento "Autoregistration" deve ser configurada para o autoregistro de agent.

::: noteclassic
Configurar a [descoberta de rede](network_discovery) não é necessário para que agents ativos se autoregistrem.
:::

No frontend do Zabbix, vá para *Alertas → Ações*, selecione *Ações de autoregistro* e clique em *Criar ação*:

-   Na aba Ação, dê um nome para sua ação
-   Opcionalmente, especifique as [condições](/manual/config/notifications/action/conditions#autoregistration_actions).
Você pode fazer uma correspondência de substring ou expressão regular nas condições para nome do host/metadados do host.
Se você for usar a condição "Host metadata", veja a próxima seção.
-   Na aba Operações, adicione as operações relevantes, como - 'Adicionar host', 'Adicionar ao grupo de hosts' (por exemplo, *Discovered hosts*), 'Vincular templates', etc.

::: notetip
Se os hosts que irão se autoregistrar provavelmente serão suportados apenas para monitoramento ativo (como hosts que estão protegidos por firewall do seu Zabbix server), talvez você queira criar um template específico como *Template\_Linux-active* para vincular.
:::

Os hosts criados são adicionados ao grupo *Discovered hosts* (por padrão, configurável em *Administração* > *Geral* > *[Outros](/manual/web_interface/frontend_sections/administration/general#other_parameters)*).
Se você deseja que os hosts sejam adicionados a outro grupo, adicione uma operação *Remover do grupo de hosts* (especificando "Discovered hosts") e também adicione uma operação *Adicionar ao grupo de hosts* (especificando outro grupo de hosts), porque um host deve pertencer a um grupo de hosts.

[comment]: # ({/85d2dacb-7b103292})

[comment]: # ({96641bd1-66cac4ef})
#### Autoregistro seguro

Uma forma segura de autoregistro é possível configurando a autenticação baseada em PSK com conexões criptografadas.

O nível de criptografia é configurado globalmente em *Administração* >
*Geral* > *[Autoregistro](/manual/web_interface/frontend_sections/administration/general#autoregistration)*.
É possível selecionar sem criptografia, criptografia TLS com autenticação PSK ou ambos (de modo que alguns hosts possam se registrar sem criptografia enquanto outros através de criptografia).

A autenticação por PSK é verificada pelo Zabbix server antes de adicionar um host.
Se for bem-sucedido, o host é adicionado e as *[Conexões de/para o host](/manual/config/hosts/host#encryption)* são definidas apenas como 'PSK' com identidade/chave pré-compartilhada igual à configuração global de autoregistro.

::: noteimportant
Para garantir a segurança do autoregistro em instalações que usam proxies, a criptografia entre o Zabbix server e o proxy deve ser ativada.
:::

[comment]: # ({/96641bd1-66cac4ef})

[comment]: # ({6f85d554-9c275675})
#### Usando DNS como interface padrão

Os parâmetros de configuração HostInterface e HostInterfaceItem [parâmetros de configuração](/manual/appendix/config/zabbix_agentd) permitem especificar um valor personalizado para a interface do host durante a autorregistro.

Mais especificamente, eles são úteis se o host deve ser autorregistrado com um nome DNS como a interface agent padrão em vez de seu endereço IP.
Nesse caso, o nome DNS deve ser especificado ou retornado como o valor dos parâmetros HostInterface ou HostInterfaceItem.
Se o valor de um desses parâmetros mudar — por exemplo, de um endereço IP para um nome DNS ou vice-versa — a interface padrão do host autorregistrado será atualizada de acordo.
Essa atualização é aplicada ao host existente, não criando um novo.
Para enviar o novo valor, o agent deve ser reiniciado para que ele reinicie o processo de autorregistro.

::: noteclassic
Se os parâmetros HostInterface ou HostInterfaceItem não estiverem configurados, o parâmetro listen\_dns será usado.
Esse valor é determinado realizando uma pesquisa reversa de DNS do endereço IP do agent.
Se o DNS reverso não estiver devidamente configurado ou retornar um nome inválido, isso pode resultar em autorregistro incorreto ou com falha devido a um valor de interface inválido.
:::

[comment]: # ({/6f85d554-9c275675})

[comment]: # ({32a8b833-af247ed6})
#### Usando metadados do host

Quando o agent envia uma solicitação de autorregistro para o server, ele envia seu hostname.
Em alguns casos (por exemplo, nós da nuvem Amazon) um hostname não é suficiente para o Zabbix server diferenciar os hosts descobertos.
Os metadados do host podem ser usados opcionalmente para enviar outras informações de um agent para o server.

Os metadados do host são configurados no [arquivo de configuração](/manual/appendix/config/zabbix_agentd) do agent - `zabbix_agentd.conf`.
Existem 2 maneiras de especificar os metadados do host no arquivo de configuração:

```ini
HostMetadata
HostMetadataItem
```

Veja a descrição das opções no link acima.

O parâmetro HostMetadataItem pode retornar até 65535 pontos de código UTF-8.
Um valor mais longo será truncado.

Observe que, no MySQL, o comprimento máximo efetivo em caracteres será menor se o valor retornado contiver caracteres multibyte.
Por exemplo, um valor contendo apenas caracteres de 3 bytes será limitado a 21844 caracteres no total, enquanto um valor contendo apenas caracteres de 4 bytes será limitado a 16383 símbolos.

::: noteimportant
Uma tentativa de autorregistro ocorre toda vez que um agent ativo envia uma solicitação para atualizar as verificações ativas para o server.
O atraso entre as solicitações é especificado no parâmetro [RefreshActiveChecks](/manual/appendix/config/zabbix_agentd) do agent.
A primeira solicitação é enviada imediatamente após o agent ser reiniciado.
:::

[comment]: # ({/32a8b833-af247ed6})

[comment]: # ({4c860844-e2de662b})
#### Exemplos

[comment]: # ({/4c860844-e2de662b})

[comment]: # ({30b1e8da-070aaeb4})
##### Autoregistro por SO usando HostMetadata

Suponha que você queira que os hosts sejam registrados automaticamente pelo servidor Zabbix.
Você possui agents Zabbix ativos (consulte a seção "Configuração" acima) em sua rede.
Existem hosts Windows e hosts Linux em sua rede e você tem os templates "Linux by Zabbix agent" e "Windows by Zabbix agent" disponíveis em seu frontend Zabbix.
Portanto, no registro do host, você gostaria que o template Linux/Windows apropriado fosse aplicado ao host que está sendo registrado.
Por padrão, apenas o nome do host é enviado ao servidor no autoregistro, o que pode não ser suficiente.
Para garantir que o template correto seja aplicado ao host, você deve usar a metadados do host.

[comment]: # ({/30b1e8da-070aaeb4})

[comment]: # ({e73b011d-9543f562})
**Configuração do frontend**

A primeira coisa a fazer é configurar o frontend.
Crie 2 ações.
A primeira ação:

-   Nome: Autoregistro de host Linux
-   Condições: Metadados do host contém *Linux*
-   Operações: Vincular templates: Linux por Zabbix agent

::: noteclassic
Você pode pular a operação "Adicionar host" neste caso.
Vincular um template a um host requer adicionar o host primeiro, então o server fará isso automaticamente.
:::

A segunda ação:

-   Nome: Autoregistro de host Windows
-   Condições: Metadados do host contém *Windows*
-   Operações: Vincular templates: Windows por Zabbix agent

[comment]: # ({/e73b011d-9543f562})

[comment]: # ({5c00417a-110dbc2b})
**Configuração do agent**

Agora você precisa configurar os agents.
Adicione a seguinte linha aos arquivos de configuração do agent:

```ini
HostMetadataItem=system.uname
```

Dessa forma, você garante que os metadados do host conterão "Linux" ou "Windows", dependendo do host em que o agent está sendo executado.
Um exemplo de metadados do host neste caso:

```default
Linux: Linux server3 3.2.0-4-686-pae #1 SMP Debian 3.2.41-2 i686 GNU/Linux
Windows: Windows WIN-0PXGGSTYNHO 6.0.6001 Windows Server 2008 Service Pack 1 Intel IA-32
```

Não se esqueça de reiniciar o agent após fazer qualquer alteração no arquivo de configuração.

[comment]: # ({/5c00417a-110dbc2b})

[comment]: # ({4906ecf5-85f695d6})
##### Usando HostMetadata para controlar o registro automático e os templates

[comment]: # ({/4906ecf5-85f695d6})

[comment]: # ({ccdb1681-c5ffa817})
***Etapa 1 - Proteger o registro com HostMetadata***

Usando metadados do host para permitir alguma proteção básica contra o registro de hosts indesejados.

[comment]: # ({/ccdb1681-c5ffa817})

[comment]: # ({7cbf997b-c9e24581})
**Configuração do frontend**

Crie uma ação no frontend, usando algum código secreto difícil de adivinhar para impedir hosts indesejados:

-   Nome: Ação de autorregistro Linux
-   Condições:
    - Tipo de cálculo: AND
    - Condição (A): Metadados do host contém //Linux//
    - Condição (B): Metadados do host contém //21df83bf21bf0be663090bb8d4128558ab9b95fba66a6dbf834f8b91ae5e08ae//
-   Operações: 
    - Enviar mensagem para usuários: Admin via todos os meios
    - Adicionar aos grupos de hosts: Servidores Linux
    - Associar templates: Linux pelo agent Zabbix

Observe que este método sozinho não fornece proteção forte porque os dados são transmitidos em texto simples.
É necessário recarregar o cache de configuração para que as alterações tenham efeito imediato.

[comment]: # ({/7cbf997b-c9e24581})

[comment]: # ({498ec3de-9fca761d})
**Configuração do agent**

Adicione a seguinte linha ao arquivo de configuração do agent:

```ini
HostMetadata=Linux    21df83bf21bf0be663090bb8d4128558ab9b95fba66a6dbf834f8b91ae5e08ae
```

onde "Linux" é uma plataforma e o restante da string é o texto secreto difícil de adivinhar.

Não se esqueça de reiniciar o agent após fazer qualquer alteração no arquivo de configuração.

[comment]: # ({/498ec3de-9fca761d})

[comment]: # ({60f2763f-c93c8a99})
***Etapa 2 - Adicionar template ao host registrado***

É possível adicionar templates adicionais para um host já registrado.
Neste caso, o template MySQL by Zabbix agent será vinculado apenas aos hosts cujo HostMetadata contenha o token `MySQL`.

[comment]: # ({/60f2763f-c93c8a99})

[comment]: # ({f0fc5068-6eb51339})
**Configuração do frontend**

Atualize a ação no frontend:

-   Nome: Autoregistration action Linux
-   Condições:
    - Tipo de cálculo: AND
    - Condição (A): Host metadata contém Linux
    - Condição (B): Host metadata contém 21df83bf21bf0be663090bb8d4128558ab9b95fba66a6dbf834f8b91ae5e08ae
    - Condição (C): Host metadata contém MySQL
-   Operações:
    - Enviar mensagem para usuários: Admin via todos os meios
    - Adicionar aos grupos de hosts: Linux servers
    - Associar templates: Linux by Zabbix agent
    - Associar templates: MySQL by Zabbix Agent

[comment]: # ({/f0fc5068-6eb51339})

[comment]: # ({c0627a72-15c86816})
**Configuração do agent**

Atualize a seguinte linha no arquivo de configuração do agent:

```ini
HostMetadata=MySQL on Linux 21df83bf21bf0be663090bb8d4128558ab9b95fba66a6dbf834f8b91ae5e08ae
```

Não se esqueça de reiniciar o agent após fazer qualquer alteração no arquivo de configuração.

[comment]: # ({/c0627a72-15c86816})
