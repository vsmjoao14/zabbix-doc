[comment]: # ({743dcf62-e7084ece})
# 2 Instalação a partir de pacotes RHEL

[comment]: # ({/743dcf62-e7084ece})

[comment]: # ({f697f501-0ca7fa76})
#### Visão geral

Se [instalado a partir de pacotes](/manual/installation/install_from_packages), as informações a seguir ajudarão você a configurar o Zabbix [Java gateway](/manual/concepts/java).

[comment]: # ({/f697f501-0ca7fa76})

[comment]: # ({f54c4f8c-5ba1c3a0})
#### Configurando e executando o Java gateway

Os parâmetros de configuração do Zabbix Java gateway podem ser ajustados no arquivo:

    /etc/zabbix/zabbix_java_gateway.conf

Para mais detalhes, consulte os [parâmetros](/manual/appendix/config/zabbix_java) de configuração do Zabbix Java gateway.

Para iniciar o Zabbix Java gateway:

    systemctl restart zabbix-java-gateway

Para iniciar automaticamente o Zabbix Java gateway na inicialização:

RHEL 7 e posterior:

    systemctl enable zabbix-java-gateway

RHEL anterior ao 7:

    chkconfig --level 12345 zabbix-java-gateway on

[comment]: # ({/f54c4f8c-5ba1c3a0})

[comment]: # ({81ca4902-81ca4902})
#### Configurando o server para uso com o Java gateway

Com o Java gateway em execução, você deve informar ao Zabbix server onde encontrar o Zabbix Java gateway. Isso é feito especificando os parâmetros JavaGateway e JavaGatewayPort no [arquivo de configuração do server](/manual/appendix/config/zabbix_server). Se o host no qual a aplicação JMX está sendo executada for monitorado por um Zabbix proxy, então você deve especificar os parâmetros de conexão no [arquivo de configuração do proxy](/manual/appendix/config/zabbix_proxy).

    JavaGateway=192.168.3.14
    JavaGatewayPort=10052

Por padrão, o server não inicia nenhum processo relacionado ao monitoramento JMX. Se você deseja usá-lo, no entanto, deve especificar o número de instâncias pré-iniciadas de Java pollers. Você faz isso da mesma forma que especifica os pollers e trappers regulares.

    StartJavaPollers=5

Não se esqueça de reiniciar o server ou proxy após terminar de configurá-los.

[comment]: # ({/81ca4902-81ca4902})

[comment]: # ({05f991d0-05f991d0})
#### Depurando o Java gateway

O arquivo de log do Zabbix Java gateway é:

    /var/log/zabbix/zabbix_java_gateway.log

Se você quiser aumentar o nível de log, edite o arquivo:

    /etc/zabbix/zabbix_java_gateway_logback.xml

e altere `level="info"` para "debug" ou até mesmo "trace" (para uma
depuração mais profunda):

    <configuration scan="true" scanPeriod="15 seconds">
    [...]
          <root level="info">
                  <appender-ref ref="FILE" />
          </root>

    </configuration>

[comment]: # ({/05f991d0-05f991d0})

[comment]: # ({4332cfb8-4332cfb8})
#### Monitoramento JMX

Consulte a página [Monitoramento JMX](/manual/config/items/itemtypes/jmx_monitoring)
para obter mais detalhes.

[comment]: # ({/4332cfb8-4332cfb8})
