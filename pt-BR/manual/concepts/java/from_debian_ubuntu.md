[comment]: # ({e983a9df-e983a9df})
# 3 Instalação a partir de pacotes Debian/Ubuntu

[comment]: # ({/e983a9df-e983a9df})

[comment]: # ({f697f501-a044dd01})
#### Visão geral

Se [instalado a partir de pacotes](/manual/installation/install_from_packages), as informações a seguir irão ajudá-lo a configurar o Zabbix [Java gateway](/manual/concepts/java).

[comment]: # ({/f697f501-a044dd01})

[comment]: # ({988fae0c-01191552})
#### Configurando e executando o Java gateway

A configuração do Java gateway pode ser ajustada no arquivo:

    /etc/zabbix/zabbix_java_gateway.conf

Para mais detalhes, consulte os parâmetros de configuração do Zabbix Java gateway
[parâmetros](/manual/appendix/config/zabbix_java).

Para iniciar o Zabbix Java gateway:

    systemctl restart zabbix-java-gateway

Para iniciar automaticamente o Zabbix Java gateway na inicialização:

    systemctl enable zabbix-java-gateway

[comment]: # ({/988fae0c-01191552})

[comment]: # ({81ca4902-81ca4902})
#### Configurando o server para uso com o Java gateway

Com o Java gateway em execução, você deve informar ao Zabbix server onde encontrar o Zabbix Java gateway. Isso é feito especificando os parâmetros JavaGateway e JavaGatewayPort no [arquivo de configuração do server](/manual/appendix/config/zabbix_server). Se o host no qual a aplicação JMX está sendo executada for monitorado por um Zabbix proxy, então você deve especificar os parâmetros de conexão no [arquivo de configuração do proxy](/manual/appendix/config/zabbix_proxy).

    JavaGateway=192.168.3.14
    JavaGatewayPort=10052

Por padrão, o server não inicia nenhum processo relacionado ao monitoramento JMX. Se você deseja usá-lo, deve especificar o número de instâncias pré-iniciadas de Java pollers. Você faz isso da mesma forma que especifica pollers e trappers regulares.

    StartJavaPollers=5

Não se esqueça de reiniciar o server ou o proxy após terminar de configurá-los.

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
para mais detalhes.

[comment]: # ({/4332cfb8-4332cfb8})
