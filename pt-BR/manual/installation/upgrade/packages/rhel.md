[comment]: # ({c3117020-83c2fbfb})
# 1 Red Hat Enterprise Linux

[comment]: # ({/c3117020-83c2fbfb})

[comment]: # ({4d5ddb84-f5a2912b})
#### Visão geral

Esta seção fornece instruções para atualizar do Zabbix **6.4.x** para a versão mais recente do Zabbix **7.0.x** usando os pacotes oficiais do Zabbix para Red Hat Enterprise Linux ou seus derivados - AlmaLinux, CentOS Stream, Oracle Linux e Rocky Linux.

::: notetip
Antes do Zabbix 7.0, pacotes de instalação únicos eram fornecidos para distribuições baseadas em RHEL e RHEL.
A partir da versão 7.0, pacotes separados são usados para o RHEL e cada um de seus derivados mencionados acima
para evitar possíveis problemas de incompatibilidade binária.
:::

::: notewarning
Antes de atualizar, revise as [notas de atualização](/manual/installation/upgrade) relevantes e certifique-se de que seu sistema atenda aos [requisitos](/manual/installation/requirements) para o Zabbix 7.0.
:::

::: noteclassic
Considere executar duas sessões SSH paralelas durante a atualização: uma para executar as etapas de atualização e outra para monitorar os logs do server/proxy.
Por exemplo, execute `tail -f zabbix_server.log` ou `tail -f zabbix_proxy.log` na segunda sessão para visualizar as entradas de log mais recentes e possíveis erros em tempo real.
Isso pode ser crítico para instâncias de produção.
:::

Para instruções sobre como atualizar entre versões menores do Zabbix 7.0.x (por exemplo, da 7.0.1 para a 7.0.3), consulte [Atualização entre versões menores](#upgrade-between-minor-versions).

[comment]: # ({/4d5ddb84-f5a2912b})

[comment]: # ({93ff8b03-93ff8b03})
#### Procedimento de atualização

[comment]: # ({/93ff8b03-93ff8b03})

[comment]: # ({b7813e36-165cddb5})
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

[comment]: # ({/b7813e36-165cddb5})

[comment]: # ({906e7b99-ab13a6a4})
##### 2 Faça backup do banco de dados do Zabbix

Faça backup do seu banco de dados Zabbix existente para se proteger contra falhas de atualização (por exemplo, problemas de espaço em disco, falta de energia ou problemas inesperados).

[comment]: # ({/906e7b99-ab13a6a4})

[comment]: # ({cd95da4b-bddc3d2b})
##### 3 Faça backup dos arquivos de configuração do Zabbix, arquivos PHP e binários do Zabbix

Faça backup dos arquivos de configuração existentes do Zabbix, arquivos PHP e binários do Zabbix.

Para os arquivos de configuração, execute:

```bash
mkdir /opt/zabbix-backup/
cp /etc/zabbix/zabbix_server.conf /opt/zabbix-backup/
cp /etc/httpd/conf.d/zabbix.conf  /opt/zabbix-backup/
```

Para arquivos PHP e binários do Zabbix, execute:

```bash
cp -R /usr/share/zabbix/ /opt/zabbix-backup/
cp -R /usr/share/zabbix-* /opt/zabbix-backup/
```

[comment]: # ({/cd95da4b-bddc3d2b})

[comment]: # ({9fb454cc-f9da6e1f})
##### 4 Atualizar o pacote de configuração do repositório

Antes de prosseguir com a atualização, atualize o pacote de repositório atual para a versão mais recente para garantir a compatibilidade com os pacotes mais novos e incluir quaisquer correções de segurança ou bugs recentes.

No **RHEL 9**, execute:

```bash
rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rhel/9/x86_64/zabbix-release-latest.el9.noarch.rpm
```

No **RHEL 8**, execute:

```bash
rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rhel/8/x86_64/zabbix-release-latest.el8.noarch.rpm
```

::: noteclassic
Para versões mais antigas do RHEL ou seus derivados, substitua o link acima pelo correto do [repositório Zabbix](https://repo.zabbix.com/zabbix/7.0/). Observe, no entanto, que os pacotes para essas versões podem não incluir todos os componentes do Zabbix e, para atualizar esses componentes a partir dos pacotes, considere atualizar seu sistema operacional. Para uma lista dos componentes incluídos, consulte [Pacotes Zabbix](https://www.zabbix.com/download?zabbix=7.0&os_distribution=red_hat_enterprise_linux&os_version=7&components=agent&db=&ws=).
:::

Em seguida, limpe o cache do gerenciador de pacotes `dnf` (incluindo cabeçalhos, metadados e arquivos de pacotes baixados durante instalações ou atualizações anteriores):

```bash
dnf clean all
```

Na próxima operação do `dnf`, o `dnf` fará o download de metadados atualizados dos repositórios, pois os metadados antigos foram limpos.

Veja também: [Problemas conhecidos](/manual/installation/known_issues#expired-signing-key-for-rhel-packages) para atualizar o pacote de configuração do repositório no RHEL.

[comment]: # ({/9fb454cc-f9da6e1f})

[comment]: # ({96e57e43-9524156f})
##### 5 Atualizar componentes do Zabbix

Para atualizar os componentes do Zabbix, execute:

```bash
dnf install zabbix-server-mysql zabbix-web-mysql zabbix-agent
```

-   Se estiver usando PostgreSQL, substitua `mysql` por `pgsql` no comando.
-   Se estiver atualizando o proxy, substitua `server` por `proxy` no comando.
-   Se estiver atualizando o agent 2, substitua `zabbix-agent` por `zabbix-agent2 zabbix-agent2-plugin-*` no comando.

::: noteimportant
Atualizar o Zabbix agent 2 com o comando `dnf install zabbix-agent2` pode causar um erro.
Para mais informações, consulte [*Problemas conhecidos*](/manual/installation/known_issues#upgrading-zabbix-agent-2-6.0.5-or-older).
:::

Em seguida, para atualizar o frontend do Zabbix com Apache e reiniciar o Apache, execute:

```bash
dnf install zabbix-apache-conf
systemctl restart httpd
```

[comment]: # ({/96e57e43-9524156f})

[comment]: # ({c8bff2fc-f25076e1})
##### 6 Revisar os parâmetros de configuração dos componentes

Revise as [notas de atualização](/manual/installation/upgrade_notes_700) relevantes para verificar se são necessárias alterações nos parâmetros de configuração.

Para novos parâmetros opcionais, consulte a página [O que há de novo](/manual/introduction/whatsnew700).

[comment]: # ({/c8bff2fc-f25076e1})

[comment]: # ({e83479d6-3190fa72})
##### 7 Inicie os processos do Zabbix

Inicie os componentes atualizados do Zabbix:

```bash
systemctl start zabbix-server
systemctl start zabbix-proxy
systemctl start zabbix-agent
systemctl start zabbix-agent2
```

[comment]: # ({/e83479d6-3190fa72})

[comment]: # ({0d20ecac-49e4f43e})
##### 8 Limpe os cookies e o cache do navegador

Após a atualização, pode ser necessário limpar os cookies e o cache do navegador para que a interface web do Zabbix funcione corretamente.

[comment]: # ({/0d20ecac-49e4f43e})

[comment]: # ({6fd8523d-ad85b70b})
#### Atualização entre versões secundárias

É possível atualizar entre versões secundárias do Zabbix 7.0.x (por exemplo, de 7.0.1 para 7.0.3).

Para atualizar todos os componentes do Zabbix, execute:

```bash
dnf upgrade 'zabbix-*'
```

-   Para atualizar apenas o Zabbix server, substitua `'zabbix-*'` por `'zabbix-server-*'` no comando.
-   Para atualizar apenas o Zabbix proxy, substitua `'zabbix-*'` por `'zabbix-proxy-*'` no comando.
-   Para atualizar apenas o Zabbix agent, substitua `'zabbix-*'` por `'zabbix-agent-*'` no comando.
-   Para atualizar apenas o Zabbix agent 2, substitua `'zabbix-*'` por `'zabbix-agent2-*'` no comando.

[comment]: # ({/6fd8523d-ad85b70b})
