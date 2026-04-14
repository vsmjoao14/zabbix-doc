[comment]: # ({ef4f3c90-6cfe5a3b})
# 2 Criptografia

[comment]: # ({/ef4f3c90-6cfe5a3b})

[comment]: # ({0f9857da-4b448800})
#### Visão geral

Esta seção contém as melhores práticas para configurar a criptografia de forma segura.

[comment]: # ({/0f9857da-4b448800})

[comment]: # ({369e2c77-f8f5054e})
#### Configurando SSL para o frontend do Zabbix

Em sistemas baseados em RHEL, instale o pacote `mod_ssl`:

```bash
dnf install mod_ssl
```

Crie um diretório para as chaves SSL:

```bash
mkdir -p /etc/httpd/ssl/private
chmod 700 /etc/httpd/ssl/private
```

Crie o certificado SSL:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/httpd/ssl/private/apache-selfsigned.key -out /etc/httpd/ssl/apache-selfsigned.crt
```

Preencha os prompts adequadamente.
A linha mais importante é a que solicita o `Common Name`.
Você deve inserir o nome de domínio que deseja associar ao seu servidor.
Você pode inserir o endereço IP público se não tiver um nome de domínio.

```ini
Country Name (2 letter code) [XX]:
State or Province Name (full name) []:
Locality Name (eg, city) [Default City]:
Organization Name (eg, company) [Default Company Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (eg, your name or your server's hostname) []:example.com
Email Address []:
```

Edite o arquivo de configuração SSL do Apache (`/etc/httpd/conf.d/ssl.conf`):

```ini
DocumentRoot "/usr/share/zabbix"
ServerName example.com:443
SSLCertificateFile /etc/httpd/ssl/apache-selfsigned.crt
SSLCertificateKeyFile /etc/httpd/ssl/private/apache-selfsigned.key
```

Reinicie o serviço Apache para aplicar as alterações:

```bash
systemctl restart httpd.service
```

[comment]: # ({/369e2c77-f8f5054e})
