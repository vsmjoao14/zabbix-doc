[comment]: # ({a5e1894b-b2259b50})
# 3 Lançamentos instáveis

[comment]: # ({/a5e1894b-b2259b50})

[comment]: # ({fbeda870-9e4d6713})
### Visão geral

As instruções abaixo são para habilitar os repositórios de versões instáveis do Zabbix (desabilitados por padrão) usados para candidatos a lançamento de versões menores do Zabbix.

Primeiro, instale ou atualize para o pacote zabbix-release mais recente. Para habilitar os pacotes rc em seu sistema, faça o seguinte:

[comment]: # ({/fbeda870-9e4d6713})

[comment]: # ({f7832119-05fb2800})
### Red Hat Enterprise Linux

Abra o arquivo `/etc/yum.repos.d/zabbix.repo` e defina enabled=1 para o repositório `zabbix-unstable`.

```ini
[zabbix-unstable]
name=Zabbix Official Repository (unstable) - $basearch
baseurl=https://repo.zabbix.com/zabbix/6.5/rhel/8/$basearch/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-ZABBIX-A14FE591
```

[comment]: # ({/f7832119-05fb2800})

[comment]: # ({4cbec985-f13e36b3})
### Debian/Ubuntu

Abra o arquivo `/etc/apt/sources.list.d/zabbix.list` e descomente o repositório "Zabbix unstable repository".

```ini
# Zabbix unstable repository
deb https://repo.zabbix.com/zabbix/6.5/debian bullseye main
deb-src https://repo.zabbix.com/zabbix/6.5/debian bullseye main
```

[comment]: # ({/4cbec985-f13e36b3})

[comment]: # ({9a4679f3-37a29df2})
### SUSE

Abra o arquivo `/etc/zypp/repos.d/zabbix.repo` e defina enable=1 para o repositório `zabbix-unstable`.

```ini
[zabbix-unstable]
name=Zabbix Official Repository
type=rpm-md
baseurl=https://repo.zabbix.com/zabbix/6.5/sles/15/x86_64/
gpgcheck=1
gpgkey=https://repo.zabbix.com/zabbix/6.5/sles/15/x86_64/repodata/repomd.xml.key
enabled=1
update=1
```

[comment]: # ({/9a4679f3-37a29df2})
