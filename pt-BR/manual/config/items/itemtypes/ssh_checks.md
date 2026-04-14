[comment]: # ({26d9bc44-26d9bc44})
# 9 Verificações SSH

[comment]: # ({/26d9bc44-26d9bc44})

[comment]: # ({a37eff2e-4cdff2c1})
### Visão geral

As verificações SSH são realizadas como monitoramento sem agent. O agent Zabbix não é necessário para verificações SSH.

Para realizar verificações SSH, o server Zabbix deve ser inicialmente [configurado](/manual/installation/install#configure-the-sources) com suporte a SSH2 (libssh ou libssh2). Veja também: [Requisitos](/manual/installation/requirements#serverproxy).

::: noteimportant
A partir do RHEL 8, apenas libssh é suportado. Para outras distribuições, libssh é sugerido em vez de libssh2.
:::

[comment]: # ({/a37eff2e-4cdff2c1})

[comment]: # ({76b2e481-5d32b87c})
### Configuração

[comment]: # ({/76b2e481-5d32b87c})

[comment]: # ({69e9c4a5-753f5c30})
##### Autenticação por senha

As verificações SSH fornecem dois métodos de autenticação - um par usuário/senha e baseado em arquivo de chave.

Se você não pretende usar chaves, nenhuma configuração adicional é necessária, além de vincular libssh ou libssh2 ao Zabbix, se você estiver compilando a partir do código-fonte.

[comment]: # ({/69e9c4a5-753f5c30})

[comment]: # ({8e89bf18-44fd07da})
##### Autenticação por arquivo de chave

Para usar a autenticação baseada em chave para items SSH, certas alterações na
configuração do server são necessárias.

Abra o arquivo de configuração do Zabbix server
([*zabbix\_server.conf*](/manual/appendix/config/zabbix_server)) como `root`
e procure pela seguinte linha:

```ini
# SSHKeyLocation=
```

Descomente-a e defina o caminho completo para a pasta onde as chaves públicas e privadas
serão localizadas:

```ini
SSHKeyLocation=/home/zabbix/.ssh
```

Salve o arquivo e reinicie o Zabbix server em seguida.

O caminho */home/zabbix* aqui é o diretório home para a conta de usuário *zabbix*,
e *.ssh* é um diretório onde, por padrão, as chaves públicas e privadas serão
geradas por um comando [ssh-keygen](http://en.wikipedia.org/wiki/Ssh-keygen)
dentro do diretório home.

Normalmente, os pacotes de instalação do Zabbix server de diferentes distribuições de SO
criam a conta de usuário *zabbix* com um diretório home em outro local,
por exemplo, */var/lib/zabbix* (como para contas de sistema).

Antes de gerar as chaves, você pode realocar o diretório home
para */home/zabbix*, para que ele
corresponda ao parâmetro de configuração do Zabbix server `SSHKeyLocation`
mencionado acima.

::: noteclassic
As etapas a seguir podem ser ignoradas se a conta *zabbix* foi adicionada manualmente
de acordo com a [seção de instalação](/manual/installation/install#create_user_account).
Nesse caso, o diretório home para a conta *zabbix* provavelmente já é
*/home/zabbix*.
:::

Para alterar o diretório home da conta de usuário *zabbix*, todos os processos em execução
que o utilizam devem ser parados:

```bash
systemctl stop zabbix-agent
systemctl stop zabbix-server
```

Para alterar o local do diretório home com uma tentativa de movê-lo (se ele
existir), o seguinte comando deve ser executado:

```bash
usermod -m -d /home/zabbix zabbix
```

Também é possível que um diretório home não existisse no local antigo,
então ele deve ser criado no novo local. Uma tentativa segura de fazer isso é:

```bash
test -d /home/zabbix || mkdir /home/zabbix
```

Para garantir que tudo está seguro, comandos adicionais podem ser executados para
definir permissões para o diretório home:

```bash
chown zabbix:zabbix /home/zabbix
chmod 700 /home/zabbix
```

Os processos parados anteriormente agora podem ser iniciados novamente:

```bash
systemctl start zabbix-agent
systemctl start zabbix-server
```

Agora, as etapas para gerar as chaves públicas e privadas podem ser realizadas
com os seguintes comandos (para melhor legibilidade, os prompts dos comandos estão comentados):

```bash
sudo -u zabbix ssh-keygen -t rsa
# Generating public/private rsa key pair.
# Enter file in which to save the key (/home/zabbix/.ssh/id_rsa):
/home/zabbix/.ssh/id_rsa
# Enter passphrase (empty for no passphrase):
<Deixe em branco>
# Enter same passphrase again: 
<Deixe em branco>
# Your identification has been saved in /home/zabbix/.ssh/id_rsa.
# Your public key has been saved in /home/zabbix/.ssh/id_rsa.pub.
# The key fingerprint is:
# 90:af:e4:c7:e3:f0:2e:5a:8d:ab:48:a2:0c:92:30:b9 zabbix@it0
# The key's randomart image is:
# +--[ RSA 2048]----+
# |                 |
# |       .         |
# |      o          |
# | .     o         |
# |+     . S        |
# |.+   o =         |
# |E .   * =        |
# |=o . ..* .       |
# |... oo.o+        |
# +-----------------+
```

::: noteclassic
As chaves pública e privada (*id\_rsa.pub* e *id\_rsa*)
foram geradas por padrão no diretório */home/zabbix/.ssh*,
que corresponde ao parâmetro de configuração `SSHKeyLocation`
do Zabbix server.
:::

::: noteimportant
Tipos de chave diferentes de "rsa" podem ser suportados pela
ferramenta ssh-keygen e por servidores SSH, mas podem não ser suportados pela
libssh2 usada pelo Zabbix.
:::

[comment]: # ({/8e89bf18-44fd07da})

[comment]: # ({b84f1792-7e6b0273})
##### Formulário de configuração do Shell

Esta etapa deve ser executada apenas uma vez para cada host que será monitorado por verificações SSH.

Usando os seguintes comandos, o arquivo de chave **pública** pode ser instalado em um host remoto *10.10.10.10*, para que as verificações SSH possam ser realizadas com uma conta *root* (para melhor legibilidade, os prompts de comando estão comentados):

```bash
sudo -u zabbix ssh-copy-id root@10.10.10.10
# The authenticity of host '10.10.10.10 (10.10.10.10)' can't be established.
# RSA key fingerprint is 38:ba:f2:a4:b5:d9:8f:52:00:09:f7:1f:75:cc:0b:46.
# Are you sure you want to continue connecting (yes/no)?
yes
# Warning: Permanently added '10.10.10.10' (RSA) to the list of known hosts.
# root@10.10.10.10's password:
<Enter root password>
# Now try logging into the machine, with "ssh 'root@10.10.10.10'",
# and check to make sure that only the key(s) you wanted were added.
```

Agora é possível verificar o login SSH usando a chave privada padrão (*/home/zabbix/.ssh/id\_rsa*) para a conta de usuário *zabbix*:

```bash
sudo -u zabbix ssh root@10.10.10.10
```

Se o login for bem-sucedido, a parte de configuração no shell estará concluída e a sessão SSH remota poderá ser fechada.

[comment]: # ({/b84f1792-7e6b0273})

[comment]: # ({89eac3fe-fe23daa8})
##### Configuração do item

O(s) comando(s) real(is) a ser(em) executado(s) devem ser colocados no campo *Script executado* na configuração do item.
Vários comandos podem ser executados um após o outro, colocando-os em uma nova linha. Neste caso, os valores retornados também serão formatados como multilinhas.

![](../../../../../assets/en/manual/config/items/itemtypes/ssh_item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os campos que exigem informações específicas para itens SSH são:

|Parâmetro|Descrição|Comentários|
|--|------|------|
|*Tipo*|Selecione **SSH agent** aqui.| |
|*Chave*|Chave de item única (por host) no formato **ssh.run\[descrição curta única,<ip>,<porta>,<codificação>,<opções ssh>\]**|**descrição curta única** é obrigatória e deve ser única para cada item SSH por host.<br><br>A porta padrão é 22, não a porta especificada na interface à qual este item está atribuído.<br><br>**opções ssh** permitem passar opções SSH adicionais no formato *chave1=valor1;chave2=valor2,valor3*. Vários valores para uma chave podem ser passados separados por vírgula (neste caso, o parâmetro deve ser [entre aspas](/manual/config/items/item/key#parameter---quoted-string)); várias chaves de opção podem ser passadas separadas por ponto e vírgula.<br><br>As seguintes chaves de opção são suportadas: `KexAlgorithms`, `HostkeyAlgorithms`, `Ciphers`, `MACs`. O suporte à chave de opção e ao valor depende da biblioteca SSH; se uma opção não for suportada, um erro será retornado e o item se tornará não suportado.<br><br>Observe que o sinal "+" para anexar configurações de cifra e "!" para desabilitar configurações de cifra específicas (como no GnuTLS e OpenSSL) não são suportados.<br><br>Exemplos:<br>=> `ssh.run[KexAlgorithms,127.0.0.1,,,Ciphers=aes128-ctr]`<br>=> `ssh.run[KexAlgorithms,,,,"KexAlgorithms=diffie-hellman-group1-sha1;HostkeyAlgorithms=ssh-rsa,ssh-dss,ecdh-sha2-nistp256"]`|
|*Método de autenticação*|Um dos "Senha" ou "Chave pública".| |
|*Nome de usuário*|Nome de usuário (até 255 caracteres) para autenticar no host remoto. Obrigatório.| |
|*Arquivo de chave pública*|Nome do arquivo da chave pública se o *Método de autenticação* for "Chave pública". Obrigatório.|Exemplo: *id\_rsa.pub* - nome padrão do arquivo de chave pública gerado por um comando [ssh-keygen](http://en.wikipedia.org/wiki/Ssh-keygen).|
|*Arquivo de chave privada*|Nome do arquivo da chave privada se o *Método de autenticação* for "Chave pública". Obrigatório.|Exemplo: *id\_rsa* - nome padrão do arquivo de chave privada.|
|*Senha* ou<br>*Senha da chave*|Senha (até 255 caracteres) para autenticação ou<br>Senha **se** ela foi usada para a chave privada.|Deixe o campo *Senha da chave* vazio se a senha não foi usada.<br>Veja também [problemas conhecidos](/manual/installation/known_issues#ssh_checks) sobre o uso de senha.|
|*Script executado*|Comando(s) de shell executado(s) usando sessão remota SSH.|O valor de retorno do(s) comando(s) de shell executado(s) é limitado a 16MB (incluindo espaços em branco finais que são truncados); [limites do banco de dados](/manual/config/items/item#text-data-limits) também se aplicam.<br><br>Observe que a biblioteca libssh2 pode truncar scripts executáveis para \~32kB.<br><br>Exemplos:<br>*date +%s*<br>*systemctl status mysql-server*<br>*ps auxww \| grep httpd \| wc -l*|

[comment]: # ({/89eac3fe-fe23daa8})
