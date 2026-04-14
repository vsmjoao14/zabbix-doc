[comment]: # ({d4c2e042-97796c37})
# 8 Problemas conhecidos

Veja também: [Problemas de compilação](/manual/installation/known_issues/compilation_issues).

[comment]: # ({/d4c2e042-97796c37})

[comment]: # ({59bf15f1-ac66370d})
#### Problemas conhecidos na 7.0.20

Não é recomendado atualizar para esta versão devido a:

-    aumento repentino de uso de CPU se você estiver usando o plugin MySQL do Zabbix agent 2 (veja [ZBX-27156](https://support.zabbix.com/browse/ZBX-27156))
-    gráfico para itens ativos do Zabbix agent exibindo um aviso "Undefined array key" devido a um erro de índice indefinido (veja [ZBX-27153](https://support.zabbix.com/browse/ZBX-27153))

[comment]: # ({/59bf15f1-ac66370d})

[comment]: # ({acc59e29-60337342})
#### Atualização

[comment]: # ({/acc59e29-60337342})

[comment]: # ({4128d758-9dcbc232})
##### Configuração do modo SQL para atualização bem-sucedida

A configuração `sql_mode` no MySQL/MariaDB deve ter o modo "STRICT_TRANS_TABLES" definido.
Se estiver ausente, a atualização do banco de dados Zabbix falhará (veja também [ZBX-19435](https://support.zabbix.com/browse/ZBX-19435)).

[comment]: # ({/4128d758-9dcbc232})

[comment]: # ({62592ed3-5c2a7ea7})
##### Atualização com MariaDB 10.2.1 e anteriores

A atualização do Zabbix pode falhar se as tabelas do banco de dados foram criadas com o MariaDB 10.2.1 ou anterior, porque nessas versões o formato de linha padrão é o compact.
Isso pode ser corrigido alterando o formato de linha para dynamic (veja também [ZBX-17690](https://support.zabbix.com/browse/ZBX-17690)).

[comment]: # ({/62592ed3-5c2a7ea7})

[comment]: # ({468fcd25-284cbce4})
#### Templates

[comment]: # ({/468fcd25-284cbce4})

[comment]: # ({fe6574bb-e0ea85e4})
##### Compatibilidade de template em ambientes dual-stack (IPv4/IPv6)

Em ambientes dual-stack (sistemas configurados para suportar tanto IPv4 quanto IPv6), o nome de host `localhost` normalmente é resolvido para endereços IPv4 e IPv6.
Devido à priorização comum do IPv6 sobre o IPv4 por muitos sistemas operacionais e resolvedores de DNS, os templates do Zabbix podem não funcionar corretamente se o serviço monitorado estiver configurado para escutar apenas em IPv4.

Serviços que não estão configurados para escutar em endereços IPv6 podem se tornar inacessíveis, levando a falhas no monitoramento.
Os usuários podem configurar o acesso corretamente para IPv4, mas ainda assim enfrentar problemas de conectividade devido ao comportamento padrão de priorizar o IPv6.

Uma solução alternativa para isso é garantir que os serviços (Nginx, Apache, PostgreSQL, etc.) estejam configurados para escutar em endereços IPv4 e IPv6, e que o Zabbix server/agent tenha permissão de acesso via IPv6.
Além disso, nos templates e configurações do Zabbix, utilize `localhost` explicitamente em vez de `127.0.0.1` para garantir a compatibilidade com IPv4 e IPv6.

**Por exemplo**, ao monitorar o PostgreSQL com o template [PostgreSQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2?at=refs%2Fheads%2Frelease%2F7.0), pode ser necessário editar o arquivo `pg_hba.conf` para permitir conexões para o usuário `zbx_monitor`.
Se o ambiente dual-stack priorizar o IPv6 (o sistema resolve localhost para `::1`) e você configurar `localhost`, mas adicionar apenas uma entrada IPv4 (`127.0.0.1/32`), a conexão falhará porque não há uma entrada correspondente para IPv6.

O exemplo a seguir do arquivo `pg_hba.conf` garante que o usuário `zbx_monitor` possa se conectar a qualquer banco de dados a partir da máquina local usando endereços IPv4 e IPv6 com diferentes métodos de autenticação:

```ini
# TYPE     DATABASE     USER            ADDRESS          METHOD
  host     all          zbx_monitor     localhost        trust
  host     all          zbx_monitor     127.0.0.1/32     md5
  host     all          zbx_monitor     ::1/128          scram-sha-256
```

Se necessário, você também pode usar o endereço IPv4 (`127.0.0.1`) diretamente ao configurar a macro de string de conexão do template [PostgreSQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/fe6574bb-e0ea85e4})

[comment]: # ({56ece64f-5da64b1a})
#### Instalação acidental de pacotes Zabbix do EPEL

Se o repositório EPEL estiver instalado e habilitado, a instalação de pacotes Zabbix pode puxar versões do EPEL em vez dos pacotes oficiais do Zabbix.
Para resolver isso:

1\. Remova quaisquer pacotes Zabbix instalados a partir do EPEL:

```bash
dnf remove zabbix-server-mysql
```

2\. Exclua os pacotes Zabbix do EPEL adicionando a seguinte linha ao arquivo `/etc/yum.repos.d/epel.repo`:

```ini
[epel]
...
excludepkgs=zabbix*
```

3.\ Reinstale o pacote oficial do Zabbix server:

```bash
dnf install zabbix-server-mysql
```

Durante a instalação, os pacotes oficiais do Zabbix incluem a palavra `release` em sua string de versão (por exemplo, `7.0.0-release1.el8`), distinguindo-os dos pacotes do EPEL.

[comment]: # ({/56ece64f-5da64b1a})

[comment]: # ({16623e24-ca1706ae})
#### Pacotes Zabbix para RHEL em ambientes Red Hat UBI

Ao instalar o Zabbix a partir de pacotes do Red Hat Enterprise Linux em ambientes [Red Hat Universal Base Image](https://catalog.redhat.com/software/base-images), garanta o acesso aos repositórios e dependências necessários.
Os pacotes do Zabbix dependem das bibliotecas `libOpenIPMI.so` e `libOpenIPMIposix.so`, que não são fornecidas por nenhum pacote nos repositórios padrão do gerenciador de pacotes habilitados em sistemas UBI e resultarão em falhas na instalação.

As bibliotecas `libOpenIPMI.so` e `libOpenIPMIposix.so` estão disponíveis no pacote `OpenIPMI-libs`, que é fornecido pelo repositório `redhat-#-for-<arch>-appstream-rpms`.
O acesso a este repositório é controlado por assinaturas, que, no caso de ambientes UBI, são propagadas montando os diretórios de configuração do repositório e de segredos do host RHEL no namespace do sistema de arquivos do container.

Para mais informações, consulte [ZBX-24291](https://support.zabbix.com/browse/ZBX-24291).

[comment]: # ({/16623e24-ca1706ae})

[comment]: # ({ddb884e8-af503946})
#### Chave de assinatura expirada para pacotes RHEL

Ao atualizar o Zabbix no [Red Hat Enterprise Linux](/manual/installation/upgrade/packages/rhel#update-repository-configuration-package) ou em seus derivados, você pode encontrar um problema de chave de assinatura expirada para pacotes no [repositório Zabbix](https://repo.zabbix.com/zabbix/7.0/).
Quando uma chave de assinatura expira, as tentativas de verificar as assinaturas dos pacotes resultarão em um erro indicando que o certificado ou a chave não é mais válida.
Por exemplo:

```bash
error: Verifying a signature using certificate D9AA84C2B617479C6E4FCF4D19F2475308EFA7DD (Zabbix LLC (Jul 2022) <packager@zabbix.com>):
  1. Certificate 19F2475308EFA7DD invalid: certificate is not alive
      because: The primary key is not live
      because: Expired on 2024-07-04T11:41:23Z
  2. Key 19F2475308EFA7DD invalid: key is not alive
      because: The primary key is not live
      because: Expired on 2024-07-04T11:41:23Z
```

Para resolver esses problemas, reinstale manualmente o pacote `zabbix-release` mais recente para sua variante específica do RHEL (substitua o link abaixo pelo correto do [repositório Zabbix](https://repo.zabbix.com/zabbix/7.0/)).

Por exemplo, no **RHEL 9**, execute:

```bash
rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rhel/9/x86_64/zabbix-release-latest.el9.noarch.rpm
```

Em seguida, atualize as informações do repositório:

```bash
dnf update
```

Para mais informações, consulte [ZBX-24761](https://support.zabbix.com/browse/ZBX-24761).

[comment]: # ({/ddb884e8-af503946})

[comment]: # ({1247e44f-40e33d04})
#### Conexão TLS com banco de dados MariaDB

A conexão TLS com banco de dados não é suportada com a opção 'verify\_ca' para o parâmetro DBTLSConnect [parâmetro](/manual/appendix/config/zabbix_server) se MariaDB for usado.

[comment]: # ({/1247e44f-40e33d04})

[comment]: # ({fa488c09-40ea4656})
#### Possíveis deadlocks com MySQL/MariaDB

Ao executar sob alta carga e com mais de um worker LLD envolvido, é possível encontrar um deadlock causado por um erro do InnoDB relacionado à estratégia de bloqueio de linhas (veja o [bug upstream](https://github.com/mysql/mysql-server/commit/7037a0bdc83196755a3bf3e935cfb3c0127715d5)).
O erro foi corrigido no MySQL a partir da versão 8.0.29, mas não no MariaDB.
Para mais detalhes, veja [ZBX-21506](https://support.zabbix.com/browse/ZBX-21506).

[comment]: # ({/fa488c09-40ea4656})

[comment]: # ({1ca1b80c-70c19e71})
#### Correlação de eventos globais

Os eventos podem não ser correlacionados corretamente se o intervalo de tempo entre o primeiro e o segundo evento for muito pequeno, ou seja, meio segundo ou menos.

[comment]: # ({/1ca1b80c-70c19e71})

[comment]: # ({6c096f65-215c95a7})
#### Intervalo do tipo de dado numérico (float) com PostgreSQL 11 e versões anteriores

O PostgreSQL 11 e versões anteriores suportam apenas o intervalo de valores de ponto flutuante de aproximadamente -1.34E-154 a 1.34E+154.

[comment]: # ({/6c096f65-215c95a7})

[comment]: # ({782693b6-dfc40df7})
#### NetBSD 8.0 e mais recentes

Vários processos do Zabbix podem travar aleatoriamente na inicialização nas versões 8.X e 9.X do NetBSD.
Isso ocorre devido ao tamanho de pilha padrão ser muito pequeno (4MB), que deve ser aumentado executando:

```bash
ulimit -s 10240
```

Para mais informações, consulte o relatório de problema relacionado: [ZBX-18275](https://support.zabbix.com/browse/ZBX-18275).

[comment]: # ({/782693b6-dfc40df7})

[comment]: # ({9e6b7b54-ca368d3f})
#### Limitações de expressões regulares no Zabbix agent 2

O Zabbix agent 2 não suporta lookaheads e lookbehinds em expressões regulares devido às limitações da biblioteca padrão Go regexp.

[comment]: # ({/9e6b7b54-ca368d3f})

[comment]: # ({153d6a2b-3cf04fe3})
#### Verificações IPMI

As verificações IPMI não funcionarão com o pacote padrão da biblioteca OpenIPMI no Debian anterior ao 9 (stretch) e no Ubuntu anterior ao 16.04 (xenial).
Para corrigir isso, recompile a biblioteca OpenIPMI com o OpenSSL habilitado, conforme discutido em [ZBX-6139](https://support.zabbix.com/browse/ZBX-6139).

[comment]: # ({/153d6a2b-3cf04fe3})

[comment]: # ({4584bdf5-bcfb94d3})
#### IPMI — hosts não confiáveis podem travar o OpenIPMI

Existe um bug na biblioteca OpenIPMI usada pelo Zabbix para coletar dados IPMI que pode ser acionado por respostas especialmente criadas de um dispositivo não confiável.  
Um dispositivo IPMI não confiável pode enviar dados manipulados que fazem com que a biblioteca OpenIPMI trave, o que, por sua vez, pode fazer com que o processo do Zabbix server que executa a coleta IPMI seja encerrado.

[comment]: # ({/4584bdf5-bcfb94d3})

[comment]: # ({aa786b9a-8c5cdd23})
#### Verificações SSH

-   Algumas distribuições Linux como Debian, Ubuntu não suportam chaves privadas criptografadas (com senha) se a biblioteca libssh2 estiver instalada a partir de pacotes.
Consulte [ZBX-4850](https://support.zabbix.com/browse/ZBX-4850) para mais detalhes.
-   Ao usar libssh 0.9.x em algumas distribuições Linux com OpenSSH 8, as verificações SSH podem ocasionalmente relatar "Cannot read data from SSH server".
Isso é causado por um [problema](https://gitlab.com/libssh/libssh-mirror/-/merge_requests/101) na libssh ([relatório mais detalhado](https://bugs.libssh.org/T231)).
Espera-se que o erro tenha sido corrigido na versão estável libssh 0.9.5.
Veja também [ZBX-17756](https://support.zabbix.com/browse/ZBX-17756) para detalhes.
-   Usar o pipe "|" no script SSH pode levar ao erro "Cannot read data from SSH server".
Neste caso, recomenda-se atualizar a versão da biblioteca libssh.
Veja também [ZBX-21337](https://support.zabbix.com/browse/ZBX-21337) para detalhes.

[comment]: # ({/aa786b9a-8c5cdd23})

[comment]: # ({ce3da609-0c2fc2b9})
#### Verificações ODBC

-   O driver MySQL unixODBC não deve ser usado com o Zabbix server ou Zabbix proxy compilado com a biblioteca conectora MariaDB e vice-versa; se possível, também é melhor evitar usar o mesmo conector que o driver devido a um [bug upstream](https://bugs.mysql.com/bug.php?id=73709).
Configuração sugerida:

    Conector PostgreSQL, SQLite ou Oracle → driver MariaDB ou MySQL unixODBC<br>Conector MariaDB → driver MariaDB unixODBC<br>Conector MySQL → driver MySQL unixODBC

    Veja [ZBX-7665](https://support.zabbix.com/browse/ZBX-7665) para mais informações e soluções alternativas disponíveis.

-   Dados XML consultados do Microsoft SQL Server podem ser truncados de várias formas em sistemas Linux e UNIX.

-   Foi observado que o uso de verificações ODBC para monitorar bancos de dados Oracle usando várias versões do Oracle Instant Client para Linux faz com que o Zabbix server falhe.<br> 
Veja também: [ZBX-18402](https://support.zabbix.com/browse/ZBX-18402), [ZBX-20803](https://support.zabbix.com/browse/ZBX-20803).

-   Se estiver usando o driver FreeTDS UnixODBC, você precisa adicionar uma instrução 'SET NOCOUNT ON' no início de uma consulta SQL (por exemplo, ````SET NOCOUNT ON DECLARE @strsql NVARCHAR(max) SET @strsql = ....````).
Caso contrário, o item monitor de banco de dados no Zabbix não conseguirá recuperar as informações e apresentará o erro 
"A consulta SQL retornou resultado vazio".<br>
Veja [ZBX-19917](https://support.zabbix.com/browse/ZBX-19917) para mais informações.

[comment]: # ({/ce3da609-0c2fc2b9})

[comment]: # ({fa40a989-1db730d3})
#### Parâmetro de método de requisição incorreto em items

O parâmetro do método de requisição, usado apenas em verificações HTTP, pode estar incorretamente definido como '1', um valor não padrão para todos os items como resultado da atualização de uma versão do Zabbix anterior à 4.0.
Para obter detalhes sobre como corrigir essa situação, consulte [ZBX-19308](https://support.zabbix.com/browse/ZBX-19308).

[comment]: # ({/fa40a989-1db730d3})

[comment]: # ({6b07e4f0-4713dff4})
#### Monitoramento web e agente HTTP

O Zabbix server apresenta vazamento de memória em algumas distribuições Linux devido a um [bug upstream](https://bugzilla.redhat.com/show_bug.cgi?id=1057388) quando a opção "SSL verify peer" está habilitada em cenários web ou no agente HTTP.
Consulte [ZBX-10486](https://support.zabbix.com/browse/ZBX-10486) para mais informações e soluções alternativas disponíveis.

[comment]: # ({/6b07e4f0-4713dff4})

[comment]: # ({5aaa698c-9cd7efe1})
#### Verificações simples

Existe um bug nas versões do **fping** anteriores à v3.10 que lida incorretamente com pacotes de resposta de eco duplicados.
Isso pode causar resultados inesperados para os items `icmpping`, `icmppingloss`, `icmppingsec`.
Recomenda-se usar a versão mais recente do **fping**.
Consulte [ZBX-11726](https://support.zabbix.com/browse/ZBX-11726) para mais detalhes.

[comment]: # ({/5aaa698c-9cd7efe1})

[comment]: # ({7d921240-49c461f1})
#### Erros na execução do fping em containers rootless

Quando os containers estão sendo executados em modo rootless ou em um ambiente com restrições específicas, você pode enfrentar erros relacionados à execução do fping ao realizar verificações ICMP, como `fping: Operation not permitted` ou todos os pacotes para todos os recursos perdidos.

Para corrigir esse problema, adicione `--cap-add=net_raw` aos comandos "docker run" ou "podman run".

Além disso, a execução do fping em ambientes sem root pode exigir a modificação do sysctl, ou seja:

```bash
sudo sysctl -w "net.ipv4.ping_group_range=0 1995"
```

onde "1995" é o GID do zabbix.
Para mais detalhes, consulte [ZBX-22833](https://support.zabbix.com/browse/ZBX-22833).

[comment]: # ({/7d921240-49c461f1})

[comment]: # ({4356fdf8-a4574c73})
#### Verificações SNMP

Se o sistema operacional OpenBSD for usado, um bug de use-after-free na biblioteca Net-SNMP até a versão 5.7.3 pode causar uma falha no Zabbix server se o parâmetro SourceIP estiver definido no arquivo de configuração do Zabbix server.
Como solução alternativa, por favor, não defina o parâmetro SourceIP.
O mesmo problema também se aplica ao Linux, mas não faz com que o Zabbix server pare de funcionar.
Um patch local para o pacote net-snmp no OpenBSD foi aplicado e será lançado com o OpenBSD 6.3.

[comment]: # ({/4356fdf8-a4574c73})

[comment]: # ({4cdd7794-d699f9d6})
#### Picos de dados SNMP

Foram observados picos em dados SNMP que podem estar relacionados a certos fatores físicos, como picos de tensão na rede elétrica.
Veja [ZBX-14318](https://support.zabbix.com/browse/ZBX-14318) para mais detalhes.

[comment]: # ({/4cdd7794-d699f9d6})

[comment]: # ({219609d4-7aeb682d})
#### Traps SNMP

O pacote "net-snmp-perl", necessário para traps SNMP, foi removido no RHEL 8.0-8.2; readicionado no RHEL 8.3.

Portanto, se você estiver usando o RHEL 8.0-8.2, a melhor solução é atualizar para o RHEL 8.3.

Veja também [ZBX-17192](https://support.zabbix.com/browse/ZBX-17192) para mais informações.

[comment]: # ({/219609d4-7aeb682d})

[comment]: # ({9a52cca5-f46cb486})
#### Falha do processo de alerta no RHEL 7

Foram encontrados casos de falha do processo de alerta do Zabbix server no RHEL 7.
Consulte [ZBX-10461](https://support.zabbix.com/browse/ZBX-10461) para obter mais detalhes.

[comment]: # ({/9a52cca5-f46cb486})

[comment]: # ({e54095e6-e9907d15})
#### Atualizando o Zabbix agent 2 (6.0.5 ou anterior)

Ao atualizar o Zabbix agent 2 (versão 6.0.5 ou anterior) a partir de pacotes, pode ocorrer um erro de conflito de arquivos relacionado a plugins.
Para corrigir o erro, faça backup da configuração do agent 2 (se necessário), desinstale o agent 2 e instale-o novamente.

Em sistemas baseados em RHEL, execute:

```bash
dnf remove zabbix-agent2
dnf install zabbix-agent2
```

Em sistemas baseados em Debian, execute:

```bash
apt remove zabbix-agent2
apt install zabbix-agent2
```

Para mais informações, consulte [ZBX-23250](https://support.zabbix.com/browse/ZBX-23250).

[comment]: # ({/e54095e6-e9907d15})

[comment]: # ({70349327-6e1fb8fe})
#### Alternância de idiomas no frontend

Foi observado que os idiomas do frontend podem alternar sem lógica aparente, ou seja, algumas páginas (ou partes de páginas) são exibidas em um idioma enquanto outras páginas (ou partes de páginas) em outro idioma.
Normalmente, o problema pode aparecer quando há vários usuários, alguns dos quais usam um idioma, enquanto outros usam outro.

Uma solução conhecida para isso é desabilitar o multithreading no PHP e no Apache.

O problema está relacionado a como a configuração de idioma funciona [no PHP](https://www.php.net/manual/en/function.setlocale): as informações de idioma são mantidas por processo, não por thread.
Portanto, em um ambiente multithread, quando há vários projetos executados pelo mesmo processo do Apache, é possível que o idioma seja alterado em outra thread e isso mude a forma como os dados podem ser processados na thread do Zabbix.

Para mais informações, consulte os relatórios de problemas relacionados:

-   [ZBX-10911](https://support.zabbix.com/browse/ZBX-10911) (Problema com alternância de idiomas no frontend)
-   [ZBX-16297](https://support.zabbix.com/browse/ZBX-16297) (Problema com processamento de números em gráficos usando a função `bcdiv` das funções BC Math)

[comment]: # ({/70349327-6e1fb8fe})

[comment]: # ({7925147c-4f3b73ce})
#### Gráficos

##### Problemas com gráficos (clássicos)

Se você encontrar problemas com gráficos clássicos, recomenda-se atualizar a biblioteca GD (libgd) para a versão 2.3.3-13 ou superior, e o PHP para a versão 8.0.19, 8.1.33, 8.2.29, 8.3.25, 8.4.12 ou superior.

##### Horário de verão

Alterações no horário de verão (DST) resultam em irregularidades ao exibir os rótulos do eixo X (duplicação de datas, datas ausentes, etc).

##### Agregação de soma

Ao usar [agregação de soma](/manual/config/visualization/graphs/aggregate#configuration) em um gráfico para um período inferior a uma hora, os gráficos exibem valores incorretos (multiplicados) quando os dados vêm de tendências.

##### Sobreposição de texto

Para alguns idiomas do frontend (por exemplo, japonês), fontes locais podem causar sobreposição de texto na legenda do gráfico.
Para evitar isso, use a versão 2.3.0 (ou posterior) da extensão PHP GD.

[comment]: # ({/7925147c-4f3b73ce})

[comment]: # ({d77e6a97-357fdb5b})
#### Monitoramento de arquivos de log

Os items `log[]` e `logrt[]` relêem repetidamente o arquivo de log desde o início se o sistema de arquivos estiver 100% cheio e o arquivo de log estiver sendo anexado (veja [ZBX-10884](https://support.zabbix.com/browse/ZBX-10884) para mais informações).

[comment]: # ({/d77e6a97-357fdb5b})

[comment]: # ({726d79e5-82ff58c2})
#### Consultas lentas do MySQL

O Zabbix server gera consultas `SELECT` lentas no caso de valores inexistentes para os items.
Esse [problema](https://bugs.mysql.com/bug.php?id=74602) é conhecido por ocorrer nas versões 5.6/5.7 do MySQL (para uma discussão mais detalhada, veja [ZBX-10652](https://support.zabbix.com/browse/ZBX-10652)), e, em casos específicos, também pode ocorrer em versões mais recentes do MySQL.
Uma solução alternativa para isso é desabilitar o otimizador [`index_condition_pushdown`](https://dev.mysql.com/doc/refman/8.0/en/switchable-optimizations.html#optflag_index-condition-pushdown) ou [`prefer_ordering_index`](https://dev.mysql.com/doc/refman/8.0/en/switchable-optimizations.html#optflag_prefer-ordering-index) no MySQL.
Observe, no entanto, que essa solução alternativa pode não corrigir todos os problemas relacionados a consultas lentas.

[comment]: # ({/726d79e5-82ff58c2})

[comment]: # ({4271402d-7ed39efb})
#### Sincronização de configuração lenta com Oracle

A sincronização de configuração pode ser lenta em instalações do Zabbix com Oracle DB que possuem um grande número de items e etapas de pré-processamento de items.
Isso é causado pela velocidade de processamento do mecanismo de banco de dados Oracle para campos do tipo *nclob*.

Para melhorar o desempenho, você pode converter os tipos de campo de *nclob* para *nvarchar2* aplicando manualmente o patch de banco de dados [items_nvarchar_prepare.sql](/../assets/en/manual/installation/items_nvarchar_prepare.sql).
Observe que essa conversão reduzirá o limite máximo de tamanho do campo de 65535 bytes para 4000 bytes para parâmetros de pré-processamento de items e parâmetros de items como *Description*, campo *Script* do item Script, campos *Request body* e *Headers* do item HTTP agent, campo *SQL query* do item Database monitor.
Consultas para determinar os nomes de templates que precisam ser excluídos antes de aplicar o patch são fornecidas no patch como comentário.
Como alternativa, se MAX_STRING_SIZE estiver definido, você pode alterar *nvarchar2(4000)* para *nvarchar2(32767)* nas consultas do patch para definir o limite de tamanho do campo para 32767 bytes.

Para uma discussão mais detalhada, consulte [ZBX-22363](https://support.zabbix.com/browse/ZBX-22363).

[comment]: # ({/4271402d-7ed39efb})

[comment]: # ({7b21750b-e6d094e6})
#### Configurações de filtro persistentes a partir de links

Ao abrir um link para uma página do frontend do Zabbix que contenha configurações de filtro, incluindo o seletor de tempo, o filtro é salvo automaticamente no banco de dados para o usuário, substituindo as configurações de filtro e/ou seletor de tempo salvas anteriormente para essa página.
Essas configurações permanecem ativas até que o usuário as atualize ou redefina manualmente.

[comment]: # ({/7b21750b-e6d094e6})

[comment]: # ({7e8483c4-17c4463f})
#### Problema de endereço IPv6 em traps SNMPv3

Devido a um bug no net-snmp, o endereço IPv6 pode não ser exibido corretamente ao usar SNMPv3 em traps SNMP.
Para mais detalhes e uma possível solução alternativa, consulte [ZBX-14541](https://support.zabbix.com/browse/ZBX-14541).

[comment]: # ({/7e8483c4-17c4463f})

[comment]: # ({ca8e0df9-d77627ce})
#### Endereço IP IPv6 longo aparado nas informações de login com falha

Uma mensagem de tentativa de login com falha exibirá apenas os primeiros 39 caracteres de um endereço IP armazenado, pois esse é o limite de caracteres no campo do banco de dados.
Isso significa que endereços IP IPv6 com mais de 39 caracteres serão exibidos de forma incompleta.

[comment]: # ({/ca8e0df9-d77627ce})

[comment]: # ({e11e57ad-57420738})
#### Verificações do agent Zabbix no Windows

Entradas DNS inexistentes em um parâmetro `Server` no arquivo de configuração do agent Zabbix (zabbix\_agentd.conf) podem aumentar o tempo de resposta do agent Zabbix no Windows.
Isso acontece porque o daemon de cache DNS do Windows não armazena respostas negativas para endereços IPv4.
No entanto, para endereços IPv6, as respostas negativas são armazenadas em cache, então uma possível solução alternativa para isso é desabilitar o IPv4 no host.

[comment]: # ({/e11e57ad-57420738})

[comment]: # ({a4766858-40001075})
#### Exportação/importação YAML

Existem alguns problemas conhecidos com a [exportação/importação](/manual/xml_export_import) YAML:

-   As mensagens de erro não são traduzíveis;
-   JSON válido com uma extensão de arquivo .yaml às vezes não pode ser importado;
-   Datas legíveis por humanos não citadas são automaticamente convertidas em timestamps Unix.

[comment]: # ({/a4766858-40001075})

[comment]: # ({d08dcd7b-fcbf4bce})
#### Assistente de configuração no SUSE com NGINX e php-fpm

O assistente de configuração do frontend não pode salvar o arquivo de configuração no SUSE com NGINX + php-fpm.
Isso é causado por uma configuração na unidade /usr/lib/systemd/system/php-fpm.service, que impede o Zabbix de gravar em /etc. (introduzido no [PHP 7.4](https://bugs.php.net/bug.php?id=72510)).

Existem duas opções de solução alternativa disponíveis:

-   Defina a opção [ProtectSystem](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#ProtectSystem=) como 'true' em vez de 'full' na unidade systemd do php-fpm.
-   Salve manualmente o arquivo /etc/zabbix/web/zabbix.conf.php.

[comment]: # ({/d08dcd7b-fcbf4bce})

[comment]: # ({48a90962-b776ce1f})
#### Encaminhamento do cabeçalho de autorização

Em alguns casos, o Apache ou o NGINX podem impedir que o cabeçalho Authorization em solicitações de API chegue ao Zabbix.
Isso pode causar problemas de autenticação ao usar a API do Zabbix ou serviços de logon único (SSO), como SAML com Okta.

Para resolver isso, atualize a configuração do seu servidor web.

Para o **Apache**, se você estiver usando-o como um proxy reverso (configuração não-CGI), adicione a seguinte diretiva em `/etc/httpd/conf/httpd.conf` (em sistemas baseados em RHEL) ou `/etc/apache2/apache2.conf` (em Debian/Ubuntu):

```ini
SetEnvIfNoCase ^Authorization$ "(.+)" HTTP_AUTHORIZATION=$1
```

Se o Apache executar scripts diretamente para lidar com solicitações (por exemplo, usando mod\_cgi), adicione a seguinte diretiva:

```ini
CGIPassAuth On
```

Por outro lado, o **NGINX** lida automaticamente com o cabeçalho Authorization.
No entanto, se o NGINX estiver atuando como um proxy reverso, você pode encaminhar explicitamente o cabeçalho Authorization adicionando as seguintes diretivas em `/etc/nginx/nginx.conf` (para o local do seu frontend Zabbix):

```ini
...
location / {
...
    proxy_set_header Authorization $http_authorization;
    proxy_pass http://backend_server;
...
}
```

Após atualizar a configuração, reinicie o seu servidor web.

Para mais detalhes, consulte:

-   [ZBX-22952](https://support.zabbix.com/browse/ZBX-22952)
-   [Apache 2.4 + PHP-FPM e cabeçalhos de autorização](https://stackoverflow.com/questions/17018586/apache-2-4-php-fpm-and-authorization-headers)
-   Diretrizes [SetEnvIfNoCase](https://httpd.apache.org/docs/2.4/mod/mod_setenvif.html#setenvifnocase) e [CGIPassAuth](https://httpd.apache.org/docs/2.4/mod/core.html#CGIPassAuth)
-   [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)

[comment]: # ({/48a90962-b776ce1f})

[comment]: # ({862e7b88-8009b04b})
#### Chromium para o serviço web do Zabbix no Ubuntu 20

Embora na maioria dos casos o serviço web do Zabbix possa ser executado com o Chromium, no Ubuntu 20.04 o uso do Chromium causa o seguinte erro:

```default
Cannot fetch data: chrome failed to start:cmd_run.go:994:
WARNING: cannot create user data directory: cannot create 
"/var/lib/zabbix/snap/chromium/1564": mkdir /var/lib/zabbix: permission denied
Sorry, home directories outside of /home are not currently supported. See https://forum.snapcraft.io/t/11209 for details.
```

Esse erro ocorre porque `/var/lib/zabbix` é usado como diretório home do usuário 'zabbix'.

[comment]: # ({/862e7b88-8009b04b})

[comment]: # ({d669982d-1f99c5d8})
#### Códigos de erro personalizados do MySQL

Quando o Zabbix detecta que o banco de dados backend está inacessível, ele envia uma notificação e continua tentando se conectar.
Para certos mecanismos de banco de dados, códigos de erro específicos são reconhecidos.
No MySQL, esses códigos de erro reconhecidos incluem:

-   CR\_CONN\_HOST\_ERROR
-   CR\_SERVER\_GONE\_ERROR
-   CR\_CONNECTION\_ERROR
-   CR\_SERVER\_LOST
-   CR\_UNKNOWN\_HOST
-   ER\_SERVER\_SHUTDOWN
-   ER\_ACCESS\_DENIED\_ERROR
-   ER\_ILLEGAL\_GRANT\_FOR\_TABLE
-   ER\_TABLEACCESS\_DENIED\_ERROR
-   ER\_UNKNOWN\_ERROR

Além disso, ao usar o Zabbix com uma instalação MySQL no Azure, a mensagem de erro genérica *\[9002\] Some errors occurred* pode aparecer nos logs do Zabbix.
Esta mensagem é enviada pelo banco de dados para o servidor ou proxy Zabbix.
Para determinar a causa do erro, consulte os logs do Azure.

[comment]: # ({/d669982d-1f99c5d8})

[comment]: # ({1ecb446e-eb422070})
#### Expressões regulares inválidas após a mudança para PCRE2

No Zabbix 6.0, o suporte ao PCRE2 foi adicionado.
Embora o PCRE ainda seja suportado, os pacotes de instalação do Zabbix para RHEL 7 e mais recentes, SLES (todas as versões), Debian 9 e mais recentes, Ubuntu 16.04 e mais recentes foram atualizados para usar o PCRE2.
Embora forneça muitos benefícios, a mudança para o PCRE2 pode fazer com que certos padrões de regexp do PCRE existentes se tornem inválidos ou se comportem de maneira diferente.
Em particular, isso afeta o padrão *\^[\\w-\\.]*.
Para tornar essa regexp válida novamente sem afetar a semântica, altere a expressão para *\^[-\\w\\.]* .
Isso acontece devido ao fato de que o PCRE2 trata o sinal de traço como um delimitador, criando um intervalo dentro de uma classe de caracteres.

[comment]: # ({/1ecb446e-eb422070})

[comment]: # ({17e0a154-093b78e2})
#### Erro no widget Geomap

Os mapas no widget Geomap podem não carregar corretamente se você atualizou de uma versão mais antiga do Zabbix com NGINX e não mudou para o novo arquivo de configuração do NGINX durante a atualização.

Para corrigir o problema, você pode descartar o arquivo de configuração antigo, usar o arquivo de configuração do pacote da versão atual e reconfigurá-lo conforme descrito nas [instruções de download](https://www.zabbix.com/download?zabbix=6.0&os_distribution=red_hat_enterprise_linux&os_version=8&db=mysql&ws=nginx) na seção *e. Configure o PHP para o frontend do Zabbix*.

Como alternativa, você pode editar manualmente um arquivo de configuração NGINX existente (normalmente, */etc/zabbix/nginx.conf*).
Para isso, abra o arquivo e localize o seguinte bloco:

```ini
location ~ /(api\/|conf[^\.]|include|locale|vendor) {
        deny            all;
        return          404;
}
```

Em seguida, substitua este bloco por:

```ini
location ~ /(api\/|conf[^\.]|include|locale) {
        deny            all;
        return          404;
}

location /vendor {
        deny            all;
        return          404;
}
```

[comment]: # ({/17e0a154-093b78e2})

[comment]: # ({f73f4f1f-4654fb6f})
#### Pré-processamento — variáveis globais não são seguras

O JavaScript de pré-processamento é executado por solicitação, mas atribuições a identificadores não declarados (por exemplo, `secret = value`) criam variáveis globais implícitas que podem persistir além da execução atual.
Armazenar dados sensíveis (tokens, senhas, etc.) em variáveis globais implícitas aumenta o risco de exposição acidental ou reutilização por execuções subsequentes de pré-processamento ou outras integrações executando no mesmo ambiente.

Não confie em variáveis globais implícitas.
Sempre declare variáveis com `var` ou `const` e evite anexar segredos a objetos globais (por exemplo, `globalThis` ou `window`).
Não há uma maneira suportada de substituir objetos globais internos a partir do pré-processamento.

Exemplo seguro:

```javascript
var apiToken = payload.token;
var count = 1;
return JSON.stringify({ token: apiToken, calls: count });
```

[comment]: # ({/f73f4f1f-4654fb6f})

[comment]: # ({3a50967e-d2d024db})
#### Falha do server com TimescaleDB após atualização da versão 7.0

Atualizar para o Zabbix 7.0.1 (ou posterior) a partir do Zabbix 7.0.0 com TimescaleDB resulta em uma falha do server.
Esse problema é causado por uma solução alternativa para um problema de job de compressão na tabela auditlog no Zabbix 7.0 que alterou irreversivelmente a política de compressão da tabela auditlog.

Para corrigir o problema, execute uma reconstrução manual da tabela auditlog.
A tabela auditlog com problema pode ser detectada usando esta consulta:

```default
SELECT config FROM timescaledb_information.jobs WHERE application_name LIKE 'Compression%' AND hypertable_schema='public' AND hypertable_name='auditlog';.
```

Se retornar um objeto JSON contendo a propriedade `compress_after` (como {"hypertable_id": 14, "compress_after": 612000}) então você deve reconstruir a tabela.

:::noteimportant
Certifique-se de que o Zabbix server esteja pelo menos na versão 7.0.1rc2 (ou posterior); caso contrário, ele definirá novamente a política de compressão incorreta.
Além disso, pare o Zabbix server antes de executar o script e confirme que `auditlog` pertence ao usuário *zabbix*.
:::

A maneira mais simples de reconstruir a tabela auditlog é:

```sql
CREATE TABLE auditlog_tmp (
	LIKE auditlog INCLUDING DEFAULTS INCLUDING CONSTRAINTS INCLUDING INDEXES
);

SELECT create_hypertable('auditlog_tmp', 'auditid', chunk_time_interval => 604800,
		time_partitioning_func => 'cuid_timestamp', migrate_data => true, if_not_exists => true);

WITH moved_rows AS (
	DELETE FROM auditlog
	RETURNING *
)
INSERT INTO auditlog_tmp
SELECT * FROM moved_rows;

DROP TABLE auditlog;
ALTER TABLE auditlog_tmp RENAME TO auditlog;
```

Veja também a [documentação do TimescaleDB](https://docs.timescale.com/self-hosted/latest/migration/same-db/) para formas mais otimizadas de migrar dados.

:::noteclassic
Como o timestamp necessário para o particionamento é extraído do campo `auditid` com uma função personalizada, os procedimentos auxiliares usados para migração de dados do timescaledb-extras não funcionarão.
:::

[comment]: # ({/3a50967e-d2d024db})

[comment]: # ({3f0c39a4-0049c3e1})
#### Erro de restauração do banco de dados com PostgreSQL/TimescaleDB após atualização da versão 7.0.0-7.0.4

Usar [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) para restaurar um backup do PostgreSQL ou TimescaleDB criado no Zabbix 7.0.0-7.0.4 resultará em um erro de função `base36_decode` ausente, fazendo com que a restauração falhe:

```sql
ERROR:  function base36_decode(text) does not exist
LINE 1: CAST(base36_decode(substring(cuid FROM 2 FOR 8))/1000 AS int...
             ^
HINT:  No function matches the given name and argument types. You might need to add explicit type casts.
```

Esse erro ocorre ao restaurar um backup criado com [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

Para corrigir esse problema, substitua a função `cuid_timestamp` no seu banco de dados Zabbix **antes** de criar o backup (é recomendável parar o PostgreSQL/TimescaleDB antes de executar o script):

```sql
CREATE OR REPLACE FUNCTION cuid_timestamp(cuid varchar(25)) RETURNS integer AS $$
DECLARE
    base36 varchar;
    a char[];
    ret bigint;
    i int;
    val int;
    chars varchar;
BEGIN
    base36 := substring(cuid FROM 2 FOR 8);

    chars := '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ';

    FOR i IN REVERSE char_length(base36)..1 LOOP
        a := a || substring(upper(base36) FROM i FOR 1)::char;
    END LOOP;
    i := 0;
    ret := 0;
    WHILE i < (array_length(a, 1)) LOOP
        val := position(a[i + 1] IN chars) - 1;
        ret := ret + (val * (36 ^ i));
        i := i + 1;
    END LOOP;

    RETURN CAST(ret/1000 AS integer);
END;
$$ LANGUAGE 'plpgsql' IMMUTABLE;
DROP FUNCTION IF EXISTS base36_decode(character varying);
```

Veja também [ZBX-24955](https://support.zabbix.com/browse/ZBX-24955) (para detalhes adicionais sobre o erro) e [documentação do TimescaleDB](https://docs.timescale.com/self-hosted/latest/backup-and-restore/) (para opções adicionais de backup e restauração).

[comment]: # ({/3f0c39a4-0049c3e1})

[comment]: # ({3cc25c44-9701964f})
#### Grupos de processadores no Windows {#win-proc-groups}

A documentação da Microsoft afirma que sistemas com menos de 64 processadores lógicos sempre têm um único grupo de processadores, o Grupo 0.
No entanto, usuários do Zabbix relataram um bug raro [ZBX-20260](https://support.zabbix.com/browse/ZBX-20260), quando há dois grupos de processadores em sistemas com 64 ou menos processadores lógicos.
Isso resultou em ter os contadores de desempenho "\Processor(n)" para apenas um grupo de processadores entre dois.
A causa raiz real desse bug não é conhecida.
No entanto, um caso semelhante foi descrito em [stackoverflow.com](https://stackoverflow.com/questions/28098082/unable-to-use-more-than-one-processor-group-for-my-threads-in-a-c-sharp-app), e a causa raiz lá estava na interoperabilidade entre BIOS e Windows.

[comment]: # ({/3cc25c44-9701964f})

[comment]: # ({b8259264-e9a9a589})
#### Limites de filtragem com collations utf8mb4

Os filtros (por exemplo, em *Coleta de dados* > [*Manutenção*](/manual/web_interface/frontend_sections/data_collection/maintenance#using-filter)) podem não funcionar corretamente quando aplicados a entidades que contêm certos caracteres Unicode (por exemplo, ȼ, ɇ).
Esse problema ocorre devido à forma como a collation padrão utf8mb4\_bin para bancos de dados MySQL ou MariaDB lida com a ordenação e comparação de caracteres Unicode.

Para contornar essa limitação, os usuários podem alterar a collation das colunas do banco de dados para alternativas como utf8mb4\_0900\_bin, utf8mb4\_0900\_ai\_ci ou utf8mb4\_unicode\_520\_ci.
Observe, no entanto, que a alteração da collation pode causar comportamentos inesperados no tratamento de espaços em branco, bem como na ordenação e filtragem de outros caracteres.

Para mais informações sobre como alterar collations, consulte a [documentação do MySQL](https://dev.mysql.com/doc/refman/8.4/en/alter-table.html#alter-table-character-set) ou a [documentação do MariaDB](https://mariadb.com/kb/en/alter-database/).
Para detalhes sobre diferenças entre collations, consulte [Unicode Character Sets](https://dev.mysql.com/doc/refman/8.4/en/charset-unicode-sets.html) na documentação do MySQL.

[comment]: # ({/b8259264-e9a9a589})

[comment]: # ({ef04ad04-6555f84a})
#### Informações incorretas de grupos de hosts aninhados em mapas

As informações de grupos de hosts aninhados são exibidas incorretamente em mapas, por exemplo:

-   O rótulo do grupo de hosts exibe o resumo do problema sem incluir todos os hosts nos grupos de hosts aninhados;
-   A visualização "Elementos do grupo de hosts" não exibe um elemento de mapa separado para cada host nos grupos de hosts aninhados;
-   O rótulo do mapa exibe o resumo de todos os problemas sem incluir aqueles nos grupos de hosts aninhados.

[comment]: # ({/ef04ad04-6555f84a})

[comment]: # ({6be27fed-bc1758f9})
#### Substituições de regras LLD quebradas no 7.0.7

Na versão 7.0.7, o Zabbix server trava ao processar [substituições](/manual/discovery/low_level_discovery#override) de regras de descoberta de baixo nível.
Como solução alternativa, desative as regras LLD que contenham substituições.
O problema foi corrigido no Zabbix 7.0.8rc2.

[comment]: # ({/6be27fed-bc1758f9})

[comment]: # ({40c5a82b-fd33c026})
#### Problema de desempenho do gerenciador de pré-processamento no Zabbix 7.0.14

Na versão 7.0.14, o gerenciador de [pré-processamento](/manual/config/items/preprocessing) do Zabbix pode causar alta utilização da CPU quando vários valores são recebidos para um único item de uma só vez (como durante o monitoramento de logs) e mais de um worker de pré-processamento está configurado.
Como solução temporária, defina o parâmetro de configuração `StartPreprocessors` do [server](/manual/appendix/config/zabbix_server#startpreprocessors)/[proxy](/manual/appendix/config/zabbix_proxy#startpreprocessors) como `1`.
O problema foi corrigido no Zabbix 7.0.15.

[comment]: # ({/40c5a82b-fd33c026})

[comment]: # ({7fd01df7-0b2a4404})
#### Funções de macro

As funções de macro não funcionam nos parâmetros de item de script e nos parâmetros de script de item de navegador.
Corrigido no Zabbix 7.0.7.

[comment]: # ({/7fd01df7-0b2a4404})

[comment]: # ({dc8128f7-08e30174})
#### Acesso aos elementos da interface com MariaDB 10.5.1–10.5.9

Acessar o frontend web do Zabbix com uma função diferente de Super Admin pode resultar na mensagem: "Ocorreu um erro no sistema.
Por favor, entre em contato com o administrador do Zabbix.".
Esse problema afeta instalações que utilizam as [versões do MariaDB](/manual/installation/requirements#third-party-external-surrounding-software) de 10.5.1 até 10.5.9.

Para evitar esse problema, atualize o MariaDB para uma versão superior à 10.5.9.
Para mais detalhes, consulte [ZBX-25746](https://support.zabbix.com/browse/ZBX-25746).

[comment]: # ({/dc8128f7-08e30174})

[comment]: # ({1b095acd-a2d54ba5})
#### Perfilando uso excessivo de memória com tcmalloc

Se você suspeita que sua instalação do Zabbix está usando muita memória, pode usar o recurso de profiling de memória do [tcmalloc](https://github.com/google/tcmalloc) para investigar o consumo de memória do Zabbix server/proxy.

1\. Ao instalar o Zabbix [a partir do código-fonte](/manual/installation/install#configure-the-sources), configure flags adicionais:

```bash
export CFLAGS="-std=gnu99 -g -O0"
```

A flag `-std=gnu99` é necessária para compilar o Zabbix server, Zabbix proxy ou Zabbix agent.
A flag `-g` adiciona informações extras de depuração, enquanto `-O0` desativa otimizações, que podem interferir no profiling do tcmalloc.

2\. Defina as seguintes variáveis de ambiente antes de iniciar o Zabbix server.
Essas variáveis informam ao tcmalloc como rastrear e relatar o uso de memória:

```bash
LD_PRELOAD="/usr/lib/aarch64-linux-gnu/libtcmalloc.so" \
HEAPPROFILE=./heap_profile \
HEAP_PROFILE_ALLOCATION_INTERVAL=0 \
HEAP_PROFILE_INUSE_INTERVAL=4294967296 \
HEAPPROFILESIGNAL=5 \
MALLOCSTATS=1 \
./sbin/zabbix_server -f -c /etc/zabbix/zabbix_server.conf
```

3\. Dispare um dump de perfil enviando o sinal 5 para o processo de destino.
Substitua 1234 pelo ID real do processo (PID):

```bash
kill -5 1234
```

4\. Imprima o perfil gerado:

```bash
pprof-symbolize -text ./sbin/zabbix_server ./heap_profile.0001.heap

Using local file ./sbin/zabbix_server.
Using local file ./heap_profile.0001.heap.
Total: 1078.1 MB
  1076.8  99.9%  99.9%   1076.8  99.9% zbx_malloc2
     1.0   0.1% 100.0%      1.0   0.1% __GI___strdup
     0.2   0.0% 100.0%      0.2   0.0% CRYPTO_zalloc@@OPENSSL_3.0.0
     0.1   0.0% 100.0%      0.1   0.0% OPENSSL_LH_insert@@OPENSSL_3.0.0
     0.0   0.0% 100.0%      0.0   0.0% zbx_realloc2
     0.0   0.0% 100.0%      0.1   0.0% PKCS7_decrypt@@OPENSSL_3.0.0
     0.0   0.0% 100.0%      0.0   0.0% find_best_tree_node
     0.0   0.0% 100.0%      0.0   0.0% CRYPTO_strndup@@OPENSSL_3.0.0
     ...
     0.0   0.0% 100.0%      0.0   0.0% preprocessing_flush_value
     0.0   0.0% 100.0%   1074.0  99.6% preprocessor_add_request
```

Neste exemplo, zbx\_malloc2 é responsável por quase todas as alocações de memória.

Veja também:

-   [ZBX-25050](https://support.zabbix.com/browse/ZBX-25050) e [ZBX-25584](https://support.zabbix.com/browse/ZBX-25584) para relatórios de problemas relacionados.
-   [Resumo das opções do GCC](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Option-Summary.html) sobre opções de compilação (`-std=gnu99`, `-g`, `-O0`, etc.).
-   Documentação do [Gperftools Heap Profiler](https://gperftools.github.io/gperftools/heapprofile.html) sobre variáveis de ambiente para profiling do tcmalloc.

[comment]: # ({/1b095acd-a2d54ba5})

[comment]: # ({97871c1e-265a3af4})
#### MySQL 8.0 Group Replication em modo multi‐primary

Ao usar o MySQL 8.0 Group Replication em modo multi‐primary, você pode encontrar um erro durante a confirmação de transações semelhante ao seguinte:

```default
1531697:20250128:064734.697 query [txnlev:1] [update alerts set status=1,retries=0,error='' where alertid=154618;
1531697:20250128:064734.713 query [txnlev:1] [commit;]
1531697:20250128:064734.753 [Z3005] query failed: [3101] Plugin instructed the server to rollback the current transaction. [commit;]
```

Esse erro parece ser causado por problemas com operações de rollback envolvendo restrições de chave estrangeira.

Veja também:

-   [ZBX-26060](https://support.zabbix.com/browse/ZBX-26060) para o relatório de problema relacionado.
-   [MySQL Bug #96758 "Rollbacks with Foreign Keys on single node"](https://bugs.mysql.com/bug.php?id=96758) para o problema upstream.

[comment]: # ({/97871c1e-265a3af4})
