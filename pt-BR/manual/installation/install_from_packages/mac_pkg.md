[comment]: # ({17a855d5-bfa3f768})
# 2 Instalação do agent do macOS a partir do PKG

[comment]: # ({/17a855d5-bfa3f768})

[comment]: # ({21f34336-5eec6c30})
#### Visão geral

O agent do Zabbix pode ser instalado no macOS usando pacotes de instalação PKG, disponíveis para [download](https://www.zabbix.com/download_agents?os=macOS).

Os pacotes do agent do Zabbix estão disponíveis com ou sem [criptografia](/manual/encryption).

[comment]: # ({/21f34336-5eec6c30})

[comment]: # ({afc209f0-3688af62})
#### Instalando o agent

O agent pode ser instalado usando a interface gráfica do usuário ou a partir da linha de comando, por exemplo:

```bash
sudo installer -pkg zabbix_agent-7.0.0-macos-arm64-openssl.pkg -target /
```

Certifique-se de usar a versão correta do pacote Zabbix no comando.
Ela deve corresponder ao nome do pacote baixado.

[comment]: # ({/afc209f0-3688af62})

[comment]: # ({4c36c45b-052e551c})
#### Executando o agent

O agent será iniciado automaticamente após a instalação ou reinicialização.

Você pode editar o arquivo de configuração em `/usr/local/etc/zabbix/zabbix_agentd.conf` se necessário.

Para iniciar o agent manualmente, execute:

```bash
sudo launchctl start com.zabbix.zabbix_agentd
```

Para parar o agent manualmente:

```bash
sudo launchctl stop com.zabbix.zabbix_agentd
```

Durante a atualização, o arquivo de configuração existente não é sobrescrito.
Em vez disso, um novo arquivo `zabbix_agentd.conf.NEW` é criado para ser usado na revisão e atualização do arquivo de configuração existente, se necessário.
Lembre-se de reiniciar o agent após alterações manuais no arquivo de configuração.

[comment]: # ({/4c36c45b-052e551c})

[comment]: # ({8f3bd62c-3150eaf4})
#### Solucionando problemas e removendo o agent

Esta seção lista alguns comandos úteis que podem ser usados para solucionar problemas e remover a instalação do agent do Zabbix.

Veja se o agent do Zabbix está em execução:

```bash
ps aux | grep zabbix_agentd
```

Veja se o agent do Zabbix foi instalado a partir de pacotes:

```bash
pkgutil --pkgs | grep zabbix 
com.zabbix.pkg.ZabbixAgent
```

Veja os arquivos que foram instalados a partir do pacote do instalador (observe que o `/` inicial não é exibido nesta visualização):

```bash
pkgutil --only-files --files com.zabbix.pkg.ZabbixAgent
Library/LaunchDaemons/com.zabbix.zabbix_agentd.plist                                                                                                                                                                                                                           
usr/local/bin/zabbix_get                                                                                                                                                                                                                                                       
usr/local/bin/zabbix_sender                                                                                                                                                                                                                                                    
usr/local/etc/zabbix/zabbix_agentd/userparameter_examples.conf.NEW                                                                                                                                                                                                             
usr/local/etc/zabbix/zabbix_agentd/userparameter_mysql.conf.NEW                                                                                                                                                                                                                
usr/local/etc/zabbix/zabbix_agentd.conf.NEW                                                                                                                                                                                                                                    
usr/local/sbin/zabbix_agentd
```

Pare o agent do Zabbix se ele foi iniciado com `launchctl`:

```bash
sudo launchctl unload /Library/LaunchDaemons/com.zabbix.zabbix_agentd.plist
```

Remova os arquivos (incluindo configuração e logs) que foram instalados com o pacote do instalador:

```bash
sudo rm -f /Library/LaunchDaemons/com.zabbix.zabbix_agentd.plist
sudo rm -f /usr/local/sbin/zabbix_agentd
sudo rm -f /usr/local/bin/zabbix_get
sudo rm -f /usr/local/bin/zabbix_sender
sudo rm -rf /usr/local/etc/zabbix
sudo rm -rf /var/log/zabbix
```

Esqueça que o agent do Zabbix foi instalado:

```bash
sudo pkgutil --forget com.zabbix.pkg.ZabbixAgent
```

[comment]: # ({/8f3bd62c-3150eaf4})
