[comment]: # ({840eea1a-840eea1a})
# 8 Notas específicas de distribuição sobre a configuração do Nginx para o Zabbix

[comment]: # ({/840eea1a-840eea1a})

[comment]: # ({48ad819b-4b966990})
#### RHEL

No RHEL 8, 9 e 10, o Nginx está incluído no AppStream—não são necessários repositórios extras.
Basta habilitar e instalar com:

```bash
dnf module list nginx
dnf -y install nginx
```

No RHEL 7, o Nginx pode ser instalado a partir do repositório CentOS 7 Extras (se estiver usando CentOS) via:

```bash
yum -y install nginx
```

Se preferir as versões mais recentes do upstream, configure o repositório oficial do NGINX em `/etc/yum.repos.d/nginx.repo`:

```bash
cat > /etc/yum.repos.d/nginx.repo << 'EOF'
[nginx-stable]
name=nginx stable repo
baseurl=https://nginx.org/packages/rhel/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
EOF
dnf -y install nginx
```

[comment]: # ({/48ad819b-4b966990})

[comment]: # ({d5f7bb10-31bd54eb})
#### SLES 15

No SUSE Linux Enterprise Server 15, você precisa configurar o `php-fpm` (o caminho para o arquivo de configuração pode variar um pouco dependendo do service pack):

```bash
cp /etc/php8/fpm/php-fpm.conf{.default,}
cp /etc/php8/fpm/php-fpm.d/www.conf{.default,}
sed -i 's/user = nobody/user = wwwrun/; s/group = nobody/group = www/' /etc/php8/fpm/php-fpm.d/www.conf
```

[comment]: # ({/d5f7bb10-31bd54eb})
