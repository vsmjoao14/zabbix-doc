[comment]: # ({3ca85094-3ca85094})
# 10. Monitoramento de máquina virtual

[comment]: # ({/3ca85094-3ca85094})

[comment]: # ({9629b83b-621e23e6})
#### Visão geral

O Zabbix pode usar regras de [descoberta de baixo nível](/manual/discovery/low_level_discovery) para descobrir automaticamente hipervisores VMware e máquinas virtuais,
e criar hosts para monitorá-los com base em [prototipos de host](/manual/discovery/low_level_discovery/host_prototypes) predefinidos.

O Zabbix também inclui [templates prontos para uso](/manual/config/templates_out_of_the_box/vmware) para monitorar o VMware vCenter ou hipervisores ESXi.

A versão mínima exigida do VMware vCenter ou vSphere é 5.1.

[comment]: # ({/9629b83b-621e23e6})

[comment]: # ({7c4732bd-4c2e8939})
#### Coleta de dados

O monitoramento de máquinas virtuais consiste em duas etapas:

1. Os processos *vmware collector* do Zabbix coletam dados da máquina virtual - os processos obtêm as informações necessárias dos serviços web do VMware pelo protocolo SOAP, pré-processam e armazenam na memória compartilhada do Zabbix server.

2. Os processos *poller* do Zabbix recuperam os dados usando as [chaves de item de monitoramento VMware](/manual/vm_monitoring/vmware_keys) de verificação simples do Zabbix.

O Zabbix divide os dados coletados em dados de configuração do VMware e dados de contadores de desempenho do VMware.
Ambos os tipos de dados são coletados independentemente pelos processos *vmware collector*.

As seguintes estatísticas estão disponíveis com base nas informações dos contadores de desempenho do VMware:

- Datastore
- Dispositivo de disco
- CPU
- Energia
- Interface de rede
- Itens de contador de desempenho personalizados

Para a lista completa de itens que obtêm dados dos contadores de desempenho do VMware, consulte [*chaves de item de monitoramento VMware*](/manual/vm_monitoring/vmware_keys#footnotes).

Observe que a frequência de recuperação de eventos do VMware depende do intervalo de polling do [vmware.eventlog](/manual/vm_monitoring/vmware_keys#vmware.eventlog), mas não pode ser inferior a 5 segundos.

[comment]: # ({/7c4732bd-4c2e8939})

[comment]: # ({ef4a06c9-68c3f7d5})
#### Configuração

Se o Zabbix server for compilado a partir dos [códigos-fonte](/manual/installation/install#configure_the_sources), ele deve ser compilado com as opções de configuração `--with-libcurl --with-libxml2` para habilitar o monitoramento de máquinas virtuais.
Os pacotes do Zabbix já são compilados com essas opções habilitadas.

Os seguintes parâmetros do arquivo de configuração do Zabbix server podem ser modificados para o monitoramento de máquinas virtuais:

- [`StartVMwareCollectors`](/manual/appendix/config/zabbix_server#startvmwarecollectors)

::: noteclassic
Recomenda-se habilitar mais coletores do que o número de serviços VMware monitorados;
caso contrário, a obtenção de estatísticas de contadores de desempenho do VMware pode ser atrasada pela obtenção de dados de configuração do VMware (o que leva um tempo em instalações grandes).
<br><br>
Geralmente, o valor de `StartVMwareCollectors` não deve ser inferior a `2` e não deve exceder o dobro da quantidade de serviços VMware monitorados: Quantidade de serviços < `StartVMwareCollectors` < (Quantidade de serviços \* 2).
Por exemplo, ao monitorar um serviço VMware, defina `StartVMwareCollectors` como `2`; ao monitorar três serviços, defina `StartVMwareCollectors` como `5`.
<br><br>
Observe que o número necessário de coletores também depende do escopo do ambiente VMware, e dos parâmetros de configuração `VMwareFrequency` e `VMwarePerfFrequency`.
:::

- [`VMwareCacheSize`](/manual/appendix/config/zabbix_server#vmwarecachesize)
- [`VMwareFrequency`](/manual/appendix/config/zabbix_server#vmwarefrequency)
- [`VMwarePerfFrequency`](/manual/appendix/config/zabbix_server#vmwareperffrequency)
- [`VMwareTimeout`](/manual/appendix/config/zabbix_server#vmwaretimeout)

::: noteimportant
Para suportar métricas de capacidade de datastore, certifique-se de que o valor da chave VMware `vpxd.stats.maxQueryMetrics` esteja definido para pelo menos `64`.
Para mais informações, consulte o artigo da [*Base de Conhecimento VMware*](https://kb.vmware.com/s/article/2107096).
:::

[comment]: # ({/ef4a06c9-68c3f7d5})

[comment]: # ({dc05cb06-e5966479})
##### Descoberta

O Zabbix pode usar regras de descoberta de baixo nível (por exemplo, *vmware.hv.discovery\[{$VMWARE.URL}\]*) para descobrir automaticamente hipervisores VMware e máquinas virtuais.
Além disso, o Zabbix pode usar protótipos de host para gerar automaticamente hosts reais para as entidades descobertas.
Para mais informações, consulte [*Protótipos de host*](/manual/discovery/low_level_discovery/host_prototypes).

[comment]: # ({/dc05cb06-e5966479})

[comment]: # ({b1610a0a-38145b5c})
##### Exemplos de configuração

Para um exemplo básico de como configurar o Zabbix para monitorar o VMware usando o template *VMware FQDN*, consulte [*Monitorar VMware com Zabbix*](/manual/guides/monitor_vmware).

Para um exemplo mais detalhado de como criar um host, uma regra de descoberta de baixo nível e um protótipo de host para monitorar o VMware, consulte [*Exemplo de configuração*](/manual/vm_monitoring/example).

[comment]: # ({/b1610a0a-38145b5c})

[comment]: # ({6f6ab067-44948bb1})
#### Log estendido

Os dados coletados pelos processos *vmware collector* podem ser registrados para depuração detalhada usando o nível de depuração 5.
O nível de depuração pode ser configurado nos arquivos de configuração do [server](/manual/appendix/config/zabbix_server#debuglevel) e do [proxy](/manual/appendix/config/zabbix_proxy#debuglevel)
ou usando a opção de controle em tempo de execução `-R log_level_increase="vmware collector,N"`, onde "N" é o número do processo.

Por exemplo, para aumentar o nível de depuração de 4 para 5 para todos os processos *vmware collector*, execute o seguinte comando:

    zabbix_server -R log_level_increase="vmware collector"

Para aumentar o nível de depuração de 4 para 5 para o segundo processo *vmware collector*, execute o seguinte comando:

    zabbix_server -R log_level_increase="vmware collector,2"

Quando o log estendido dos dados do VMware collector não for mais necessário, recomenda-se diminuir o nível de depuração para o padrão (3) executando o comando `-R log_level_decrease`.

[comment]: # ({/6f6ab067-44948bb1})

[comment]: # ({cc21c6f6-f6f9d3ef})
#### Solução de problemas

- Em caso de métricas indisponíveis, verifique se elas não estão indisponíveis ou desativadas por padrão nas versões recentes do VMware vSphere, ou se não há algum limite imposto nas consultas ao banco de dados de métricas de desempenho.
  Para mais informações, consulte [ZBX-12094](https://support.zabbix.com/browse/ZBX-12094).
- Se `config.vpxd.stats.maxQueryMetrics` for inválido ou exceder o número máximo de caracteres permitidos, adicione um parâmetro `config.vpxd.stats.maxQueryMetrics` nas configurações do vCenter Server.
  O valor deste parâmetro deve ser o mesmo que o valor de `maxQuerysize` no arquivo *web.xml* do VMware.
  Para mais informações, consulte o [artigo da *Base de Conhecimento VMware*](https://kb.vmware.com/s/article/2107096).
- Se você suspeitar que sua instalação do Zabbix está usando muita memória, consulte [Perfilando uso excessivo de memória com tcmalloc](/manual/installation/known_issues#profiling-excessive-memory-usage-with-tcmalloc).

[comment]: # ({/cc21c6f6-f6f9d3ef})
