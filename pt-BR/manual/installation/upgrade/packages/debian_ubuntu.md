[comment]: # ({91aab3e5-91aab3e5})
# 2 Debian/Ubuntu

[comment]: # ({/91aab3e5-91aab3e5})

[comment]: # ({4b6fc5c9-d02acea9})
#### Visão geral

Esta seção fornece instruções para atualizar do Zabbix **6.4.x** para a versão mais recente do Zabbix **7.0.x** usando os pacotes oficiais do Zabbix para Debian/Ubuntu.

::: notewarning
Antes de atualizar, revise as [notas de atualização](/manual/installation/upgrade) relevantes e certifique-se de que seu sistema atenda aos [requisitos](/manual/installation/requirements) para o Zabbix 7.0.
:::

::: noteclassic
Considere executar duas sessões SSH paralelas durante a atualização: uma para executar as etapas de atualização e outra para monitorar os logs do server/proxy.
Por exemplo, execute `tail -f zabbix_server.log` ou `tail -f zabbix_proxy.log` na segunda sessão para visualizar as entradas de log mais recentes e possíveis erros em tempo real.
Isso pode ser crítico para instâncias de produção.
:::

Para instruções sobre como atualizar entre versões menores do Zabbix 7.0.x (por exemplo, de 7.0.1 para 7.0.3), consulte [Atualizar entre versões menores](#upgrade-between-minor-versions).

[comment]: # ({/4b6fc5c9-d02acea9})

[comment]: # ({93ff8b03-93ff8b03})
#### Procedimento de atualização

[comment]: # ({/93ff8b03-93ff8b03})

[comment]: # ({b7813e36-f8102233})
##### 1 Parar os processos do Zabbix

Pare o servidor Zabbix para garantir que nenhum novo dado seja inserido no banco de dados:

```bash
systemctl stop zabbix-server
```

Se estiver atualizando o proxy, agent ou agent 2 do Zabbix, pare esses componentes também:

```bash
systemctl stop zabbix-proxy
systemctl stop zabbix-agent
systemctl stop zabbix-agent2
```

[comment]: # ({/b7813e36-f8102233})

[comment]: # ({906e7b99-ab13a6a4})
##### 2 Faça backup do banco de dados do Zabbix

Faça backup do seu banco de dados Zabbix existente para se proteger contra falhas de atualização (por exemplo, problemas de espaço em disco, falta de energia ou problemas inesperados).

[comment]: # ({/906e7b99-ab13a6a4})

[comment]: # ({9978590c-6c141723})
##### 3 Faça backup dos arquivos de configuração do Zabbix, arquivos PHP e binários do Zabbix

Faça backup dos arquivos de configuração existentes do Zabbix, arquivos PHP e binários do Zabbix.

Para os arquivos de configuração, execute:

```bash
mkdir /opt/zabbix-backup/
cp /etc/zabbix/zabbix_server.conf /opt/zabbix-backup/
cp /etc/apache2/conf-enabled/zabbix.conf /opt/zabbix-backup/
```

Para os arquivos PHP e binários do Zabbix, execute:

```bash
cp -R /usr/share/zabbix/ /opt/zabbix-backup/
cp -R /usr/share/zabbix-* /opt/zabbix-backup/
```

[comment]: # ({/9978590c-6c141723})

[comment]: # ({a8d25d0b-31c75b55})
##### 4 Atualizar o pacote de configuração do repositório

Antes de prosseguir com a atualização, desinstale o pacote de repositório Zabbix atual:

```bash
rm -Rf /etc/apt/sources.list.d/zabbix.list
```

Você também pode precisar remover manualmente quaisquer pacotes antigos do Zabbix do seu diretório de trabalho (por exemplo, ``rm zabbix-release_latest+debian12_all.deb``) antes de baixar o novo, para evitar que o gerenciador de pacotes reutilize uma versão desatualizada durante o processo de atualização.

Em seguida, instale o pacote de configuração do repositório mais recente para garantir a compatibilidade com os pacotes mais recentes e incluir quaisquer correções de segurança ou bugs recentes.

No **Debian 12**, execute:

```bash
wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest+debian12_all.deb
dpkg -i zabbix-release_latest+debian12_all.deb
```

::: noteclassic
Para versões mais antigas do Debian, substitua o link acima pelo correto do [repositório Zabbix](https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/). Observe, no entanto, que os pacotes para essas versões podem não incluir todos os componentes do Zabbix e, para atualizar esses componentes a partir dos pacotes, considere atualizar seu sistema operacional. Para uma lista de componentes incluídos, consulte o [repositório Zabbix](https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/).
:::

No **Ubuntu 24.04**, execute:

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest+ubuntu24.04_all.deb
dpkg -i zabbix-release_latest+ubuntu24.04_all.deb
```

No **Ubuntu 22.04**, execute:

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest+ubuntu22.04_all.deb
dpkg -i zabbix-release_latest+ubuntu22.04_all.deb
```

::: noteclassic
Para versões mais antigas do Ubuntu, substitua o link acima pelo correto do [repositório Zabbix](https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/). Observe, no entanto, que os pacotes para essas versões podem não incluir todos os componentes do Zabbix e, para atualizar esses componentes a partir dos pacotes, considere atualizar seu sistema operacional. Para uma lista de componentes incluídos, consulte [Zabbix packages](https://www.zabbix.com/download?zabbix=7.0&os_distribution=ubuntu&os_version=20.04&components=agent&db=&ws=).
:::

Você pode ver um prompt sobre a configuração do repositório Zabbix:

```bash
Configuration file '/etc/apt/sources.list.d/zabbix.list'
==> Deleted (by you or by a script) since installation.
==> Package distributor has shipped an updated version.
What would you like to do about it ?  Your options are:
Y or I  : install the package maintainer's version
N or O  : keep your currently-installed version
D       : show the differences between the versions
Z       : start a shell to examine the situation
The default action is to keep your current version.
*** zabbix.list (Y/I/N/O/D/Z) [default=N] ?
```

Digite `Y` (ou `I`) para instalar a versão do mantenedor do pacote da configuração do repositório Zabbix.

Em seguida, atualize as informações do repositório:

```bash
apt update
```

[comment]: # ({/a8d25d0b-31c75b55})

[comment]: # ({a78e76d3-08c7383c})
##### 5 Atualizar componentes do Zabbix

Para atualizar os componentes do Zabbix, execute:

```bash
apt install --only-upgrade zabbix-server-mysql zabbix-frontend-php zabbix-agent
```

-   Se estiver usando PostgreSQL, substitua `mysql` por `pgsql` no comando.
-   Se estiver atualizando o proxy, substitua `server` por `proxy` no comando.
-   Se estiver atualizando o Zabbix agent 2, substitua `zabbix-agent` por `zabbix-agent2 zabbix-agent2-plugin-*` no comando.

::: noteimportant
Atualizar o Zabbix agent 2 com o comando `apt install zabbix-agent2` pode causar um erro.
Para mais informações, consulte [*Problemas conhecidos*](/manual/installation/known_issues#upgrading-zabbix-agent-2-6.0.5-or-older).
:::

Você pode ver um prompt sobre a configuração do Zabbix server (ou proxy):

```bash
Configuration file '/etc/zabbix/zabbix_server.conf'
==> Modified (by you or by a script) since installation.
==> Package distributor has shipped an updated version.
What would you like to do about it ?  Your options are:
Y or I  : install the package maintainer's version
N or O  : keep your currently-installed version
D       : show the differences between the versions
Z       : start a shell to examine the situation
The default action is to keep your current version.
*** zabbix_server.conf (Y/I/N/O/D/Z) [default=N] ?
```

Digite a opção que melhor se encaixa na sua situação.
Por exemplo, digite `D` para comparar a configuração atual e a nova, depois decida se deseja instalar a versão do mantenedor do pacote (`Y` ou `I`).

Em seguida, para atualizar o frontend do Zabbix com Apache e reiniciar o Apache, execute:

```bash
apt install zabbix-apache-conf
systemctl restart apache2
```

[comment]: # ({/a78e76d3-08c7383c})

[comment]: # ({c8bff2fc-455f4e97})
##### 6 Revisar os parâmetros de configuração dos componentes

Revise as [notas de atualização](/manual/installation/upgrade_notes_700) relevantes para verificar se são necessárias alterações nos parâmetros de configuração.

Para novos parâmetros opcionais, consulte a página [O que há de novo](/manual/introduction/whatsnew700).

[comment]: # ({/c8bff2fc-455f4e97})

[comment]: # ({e83479d6-624a8fc7})
##### 7 Inicie os processos do Zabbix

Inicie os componentes atualizados do Zabbix:

```bash
systemctl start zabbix-server
systemctl start zabbix-proxy
systemctl start zabbix-agent
systemctl start zabbix-agent2
```

[comment]: # ({/e83479d6-624a8fc7})

[comment]: # ({0d20ecac-49e4f43e})
##### 8 Limpar cookies e cache do navegador

Após a atualização, pode ser necessário limpar os cookies e o cache do navegador para que a interface web do Zabbix funcione corretamente.

[comment]: # ({/0d20ecac-49e4f43e})

[comment]: # ({c481d7a6-9bab02f2})
#### Atualização entre versões secundárias

É possível atualizar entre versões secundárias do Zabbix 7.0.x (por exemplo, de 7.0.1 para 7.0.3).

Primeiro, atualize as informações do repositório:

```bash
apt update
```

Em seguida, para atualizar todos os componentes do Zabbix, execute:

```bash
apt install --only-upgrade 'zabbix*'
```

-   Para atualizar apenas o Zabbix server, substitua `'zabbix*'` por `'zabbix-server*'` no comando.
-   Para atualizar apenas o Zabbix proxy, substitua `'zabbix*'` por `'zabbix-proxy*'` no comando.
-   Para atualizar apenas o Zabbix agent, substitua `'zabbix*'` por `'zabbix-agent*'` no comando.
-   Para atualizar apenas o Zabbix agent 2, substitua `'zabbix*'` por `'zabbix-agent2*'` no comando.

[comment]: # ({/c481d7a6-9bab02f2})
