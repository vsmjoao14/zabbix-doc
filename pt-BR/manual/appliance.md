[comment]: # ({8c911baa-8c911baa})
# 6 Zabbix appliance

[comment]: # ({/8c911baa-8c911baa})

[comment]: # ({8af848f9-cfa1a361})
#### Visão geral

Como alternativa à configuração manual ou reutilização de um servidor existente para o Zabbix, os usuários podem [baixar](http://www.zabbix.com/download_appliance) um appliance Zabbix ou uma imagem de CD de instalação do appliance Zabbix.

As versões do appliance Zabbix e do CD de instalação são baseadas no AlmaLinux 8 (x86\_64).

O CD de instalação do appliance Zabbix pode ser usado para implantação instantânea do Zabbix server (MySQL).

::: noteimportant
 Você pode usar este Appliance para avaliar o Zabbix.
O Appliance não se destina ao uso sério em produção.
:::

[comment]: # ({/8af848f9-cfa1a361})

[comment]: # ({58ec830a-cffa82a3})
##### Requisitos do sistema:

-   *RAM*: 4 GB
-   *Espaço em disco*: pelo menos 8 GB devem ser alocados para a máquina virtual
-   *CPU*: mínimo de 2 núcleos

Menu de inicialização do CD/DVD de instalação do Zabbix:

![](../../assets/en/manual/installation_cd_boot_menu1.png){width="600"}

O appliance Zabbix contém um Zabbix server (configurado e em execução no MySQL) e um frontend.

O appliance virtual Zabbix está disponível nos seguintes formatos:

-   VMware (.vmx)
-   Formato de virtualização aberto (.ovf)
-   Microsoft Hyper-V (.vhd / .vhdx)
-   KVM, Parallels, QEMU, USB stick, VirtualBox, Xen (.raw)
-   KVM, QEMU (.qcow2)

Para começar, inicialize o appliance e aponte um navegador para o IP que o appliance recebeu via DHCP.

::: noteimportant
 O DHCP deve estar habilitado no host. 
:::

Para obter o endereço IP de dentro da máquina virtual, execute:

    ip addr show

Para acessar o frontend do Zabbix, vá para **http://<host\_ip>** (para acesso a partir do navegador do host, o modo bridge deve estar habilitado nas configurações de rede da VM).

::: notetip
Se o appliance não iniciar no Hyper-V, você pode pressionar `Ctrl+Alt+F2` para alternar as sessões tty.
:::

[comment]: # ({/58ec830a-cffa82a3})

[comment]: # ({84299878-589fd5e2})
#### Alterações na configuração do AlmaLinux 8

O appliance é baseado no AlmaLinux 8. Algumas alterações são aplicadas à configuração base do AlmaLinux.

[comment]: # ({/84299878-589fd5e2})

[comment]: # ({fc9d725b-193d3b23})
##### Repositórios

O [repositório](/manual/installation/install_from_packages/rhel) oficial do Zabbix foi adicionado em */etc/yum.repos.d*:

    [zabbix]
    name=Zabbix Official Repository - $basearch
    baseurl=http://repo.zabbix.com/zabbix/7.0/rhel/8/$basearch/
    enabled=1
    gpgcheck=1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-ZABBIX-A14FE591

[comment]: # ({/fc9d725b-193d3b23})

[comment]: # ({e0363b7d-589dc798})
##### Configuração do firewall

O appliance usa o firewall iptables com regras predefinidas:

-   Porta SSH aberta (22 TCP);
-   Portas do agent Zabbix (10050 TCP) e do trapper Zabbix (10051 TCP) abertas;
-   Portas HTTP (80 TCP) e HTTPS (443 TCP) abertas;
-   Porta SNMP trap aberta (162 UDP);
-   Conexões de saída abertas para a porta NTP (123 UDP);
-   Pacotes ICMP limitados a 5 pacotes por segundo;
-   Todas as outras conexões de entrada são descartadas.

[comment]: # ({/e0363b7d-589dc798})

[comment]: # ({3c315ab6-b2283a9a})
##### Usando um endereço IP estático

Por padrão, o appliance usa DHCP para obter o endereço IP. Para especificar
um endereço IP estático:

-   Faça login como usuário root;
-   Abra o arquivo */etc/sysconfig/network-scripts/ifcfg-eth0*;
-   Substitua *BOOTPROTO=dhcp* por *BOOTPROTO=none*
-   Adicione as seguintes linhas:
    -   *IPADDR=<endereço IP do appliance>*
    -   *PREFIX=<prefixo CIDR>*
    -   *GATEWAY=<endereço IP do gateway>*
    -   *DNS1=<endereço IP do servidor DNS>*
-   Execute o comando **systemctl restart network**.

Consulte a
[documentação](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/deployment_guide/s1-networkscripts-interfaces)
oficial da Red Hat se necessário.

[comment]: # ({/3c315ab6-b2283a9a})

[comment]: # ({2f62f149-acf06935})
##### Alterando o fuso horário

Por padrão, o appliance usa UTC para o relógio do sistema. Para alterar o
fuso horário, copie o arquivo apropriado de */usr/share/zoneinfo* para
*/etc/localtime*, por exemplo:

    cp /usr/share/zoneinfo/Europe/Riga /etc/localtime

[comment]: # ({/2f62f149-acf06935})

[comment]: # ({093d61cb-2c378c8d})
#### Configuração do Zabbix

A configuração do appliance Zabbix possui as seguintes senhas e alterações de configuração:

[comment]: # ({/093d61cb-2c378c8d})

[comment]: # ({2cbef0f6-d39b5151})
##### Credenciais (login:senha)

Sistema:

-   root:zabbix

Zabbix frontend:

-   Admin:zabbix

Banco de dados:

-   root:<random>
-   zabbix:<random>

::: noteclassic
As senhas do banco de dados são geradas aleatoriamente durante o processo de instalação.<br>
A senha do root é armazenada no arquivo /root/.my.cnf. Não é necessário inserir uma senha na conta "root".
:::

Para alterar a senha do usuário do banco de dados, as alterações devem ser feitas nos
seguintes locais:

-   MySQL;
-   /etc/zabbix/zabbix\_server.conf;
-   /etc/zabbix/web/zabbix.conf.php.

::: noteclassic
 Usuários separados `zabbix_srv` e `zabbix_web` são definidos
para o server e para o frontend, respectivamente. 
:::

[comment]: # ({/2cbef0f6-d39b5151})

[comment]: # ({10e10c3a-f11ee379})
##### Localização dos arquivos

-   Os arquivos de configuração estão localizados em **/etc/zabbix**.
-   Os arquivos de log do server, proxy e agent do Zabbix estão localizados em **/var/log/zabbix**.
-   O frontend do Zabbix está localizado em **/usr/share/zabbix**.
-   O diretório home do usuário **zabbix** é **/var/lib/zabbix**.

[comment]: # ({/10e10c3a-f11ee379})

[comment]: # ({403955d2-e00773c5})
##### Alterações na configuração do Zabbix

-   O fuso horário do frontend é definido como Europe/Riga (isso pode ser modificado em
    **/etc/php-fpm.d/zabbix.conf**);

[comment]: # ({/403955d2-e00773c5})

[comment]: # ({43f6d978-2c4e4239})
#### Acesso ao frontend

Por padrão, o acesso ao frontend é permitido de qualquer lugar.

O frontend pode ser acessado em *http://<host>*.

Isso pode ser personalizado em **/etc/nginx/conf.d/zabbix.conf**. O Nginx precisa ser reiniciado após modificar este arquivo. Para isso, faça login via SSH como usuário **root** e execute:

    systemctl restart nginx

[comment]: # ({/43f6d978-2c4e4239})

[comment]: # ({ad32b296-4fbc391b})
#### Firewall

Por padrão, apenas as portas listadas nas [alterações de configuração](#firewall_configuration) acima estão abertas. Para abrir portas adicionais, modifique o arquivo "*/etc/sysconfig/iptables*" e recarregue as regras do firewall:

    systemctl reload iptables

[comment]: # ({/ad32b296-4fbc391b})

[comment]: # ({d1c12f84-bf60554b})
#### Atualizando

Os pacotes do appliance Zabbix podem ser atualizados. Para isso, execute:

    dnf update zabbix*

[comment]: # ({/d1c12f84-bf60554b})

[comment]: # ({16da773b-d167c766})
#### Serviços do sistema

Serviços systemd estão disponíveis:

    systemctl list-units zabbix*

[comment]: # ({/16da773b-d167c766})

[comment]: # ({d1708fa1-a582d1bf})
#### Notas específicas do formato

[comment]: # ({/d1708fa1-a582d1bf})

[comment]: # ({c8d7371c-a45df55b})
##### VMware

As imagens no formato *vmdk* podem ser usadas diretamente nos produtos VMware Player, Server e Workstation. Para uso no ESX, ESXi e vSphere, elas devem ser convertidas usando o [VMware vCenter Converter](https://support.broadcom.com/group/ecx/productfiles?subFamily=VMware%20vCenter%20converter&displayGroup=Standard&release=6.6.0&os=&servicePk=203348&language=EN) (autenticação necessária para download).
Se você usar o VMWare vCenter Converter, pode encontrar problemas com o adaptador de rede híbrido. Nesse caso, você pode tentar especificar o adaptador E1000 durante o processo de conversão. Alternativamente, após a conversão ser concluída, você pode excluir o adaptador existente e adicionar um adaptador E1000.

[comment]: # ({/c8d7371c-a45df55b})

[comment]: # ({cdf0108d-7d1c1440})
##### Imagem HDD/flash (raw)

    dd if=./zabbix_appliance_7.0.0.raw of=/dev/sdc bs=4k conv=fdatasync

Substitua */dev/sdc* pelo dispositivo do seu disco Flash/HDD.

[comment]: # ({/cdf0108d-7d1c1440})

[comment]: # ({c4ea6515-226011f2})
#### Solução de problemas

Se você encontrar a mensagem de erro *Access denied for user 'replace_user'@'localhost' (using password: YES)* ao tentar fazer login no frontend, isso pode indicar que a instalação ainda está em andamento.

![](../../assets/en/manual/appliance_troubleshoot.png)

Se o erro persistir após aguardar alguns minutos, ou se você observar qualquer outro comportamento inesperado, provavelmente significa que o processo de instalação não foi concluído com sucesso.
Nesse caso, recomendamos excluir o appliance atual e implantá-lo novamente seguindo as mesmas instruções de instalação.
Essa etapa geralmente resolve o problema.

Observe que tentar corrigir manualmente uma instalação corrompida não é recomendado, pois pode levar a complicações adicionais.

[comment]: # ({/c4ea6515-226011f2})
