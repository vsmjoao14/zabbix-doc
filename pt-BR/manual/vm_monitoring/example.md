[comment]: # ({7ddf901c-7bc79a95})
# 4 Exemplo de configuração de monitoramento do VMware

[comment]: # ({/7ddf901c-7bc79a95})

[comment]: # ({3c9549aa-4948cb9c})
#### Visão geral

O exemplo a seguir descreve como configurar o Zabbix para monitorar máquinas virtuais VMware. Isso envolve:

- criar um host que representa seu ambiente VMware;
- criar uma regra de descoberta de baixo nível que descobre máquinas virtuais em seu ambiente VMware;
- criar um protótipo de host, com base no qual o Zabbix irá gerar hosts reais para as máquinas virtuais descobertas pela regra de descoberta de baixo nível.

[comment]: # ({/3c9549aa-4948cb9c})

[comment]: # ({8d40aabd-5d265fdc})
#### Pré-requisitos

::: noteclassic
Este exemplo não cobre a configuração do VMware. Pressupõe-se que o VMware já esteja configurado.
:::

Antes de prosseguir, defina o parâmetro [`StartVMwareCollectors`](/manual/appendix/config/zabbix_server#startvmwarecollectors) no arquivo de configuração do Zabbix server para `2` [ou mais](/manual/vm_monitoring#configuration) (o valor padrão é `0`).

[comment]: # ({/8d40aabd-5d265fdc})

[comment]: # ({ae84527f-05232a19})
#### Crie um host

1\. Vá para *Coleta de dados* → [*Hosts*](/manual/web_interface/frontend_sections/data_collection/hosts).

2\. [Crie](/manual/config/hosts/host) um host:

- No campo *Nome do host*, insira um nome para o host (por exemplo, "VMware VMs").
- No campo *Grupos de hosts*, digite ou selecione um grupo de hosts (por exemplo, "Virtual machines").

![](../../../assets/en/manual/vm_monitoring/vmware_host.png){width="600"}

- Na aba *Macros*, defina as seguintes macros de host:
    - {$VMWARE.URL} - URL do SDK do serviço VMware (hypervisor ESXi) (https://servername/sdk)
    - {$VMWARE.USERNAME} - Nome de usuário do serviço VMware
    - {$VMWARE.PASSWORD} - Senha do usuário {$VMWARE.USERNAME} do serviço VMware

![](../../../assets/en/manual/vm_monitoring/vmware_host_macros.png){width="600"}

3\. Clique no botão *Adicionar* para criar o host. Este host representará seu ambiente VMware.

[comment]: # ({/ae84527f-05232a19})

[comment]: # ({7fa8a958-967b85cf})
#### Crie uma regra de descoberta de baixo nível

1\. Clique em *Descoberta* para o host criado para acessar a lista de regras de descoberta de baixo nível para esse host.

2\. [Crie](/manual/discovery/low_level_discovery#configuring-low-level-discovery) uma regra de descoberta de baixo nível:

- No campo *Nome*, insira um nome para a regra de descoberta de baixo nível (por exemplo, "Descobrir VMs VMware").
- No campo *Tipo*, selecione "[Verificação simples](/manual/config/items/itemtypes/simple_checks)".
- No campo *Chave*, insira a chave de item interna para descobrir máquinas virtuais VMware: [`vmware.vm.discovery[{$VMWARE.URL}]`](/manual/vm_monitoring/vmware_keys#vmware.vm.discovery)
- Nos campos *Nome de usuário* e *Senha*, insira as macros correspondentes previamente configuradas no host.

![](../../../assets/en/manual/vm_monitoring/vmware_host_discovery.png){width="600"}

3\. Clique no botão *Adicionar* para criar a regra de descoberta de baixo nível.
Esta regra de descoberta irá descobrir máquinas virtuais em seu ambiente VMware.

[comment]: # ({/7fa8a958-967b85cf})

[comment]: # ({3c0bd2af-4202131d})
#### Criar um protótipo de host

1\. Na lista de regras de descoberta de baixo nível, clique em *Protótipos de host* para a regra de descoberta de baixo nível criada anteriormente.

2\. [Crie](/manual/discovery/low_level_discovery/host_prototypes#configuration) um protótipo de host.
Como os protótipos de host são modelos para criar hosts por meio de regras de descoberta de baixo nível, a maioria dos campos conterá [macros de descoberta de baixo nível](/manual/config/macros/lld_macros).
Isso garante que os hosts sejam criados com propriedades baseadas no [conteúdo recuperado](/manual/vm_monitoring/discovery_fields) pela regra de descoberta de baixo nível criada anteriormente.

- No campo *Nome do host*, insira a macro {#VM.UUID}.
- No campo *Nome visível*, insira a macro {#VM.NAME}.
- No campo *Templates*, insira ou selecione o template "VMware Guest".
Esse template contém [itens VMware](/manual/vm_monitoring/vmware_keys) e regras de descoberta para monitorar o estado de energia de uma máquina virtual, uso de CPU, uso de memória, dispositivos de rede, etc.
- No campo *Grupos de hosts*, insira ou selecione um grupo de hosts (por exemplo, "Hosts descobertos").
- No campo *Interfaces*, adicione uma [interface de host](/manual/discovery/low_level_discovery/host_prototypes#host-interfaces) personalizada.
Em seguida, insira a macro {#VM.DNS} no campo *Nome DNS* ou insira a macro {#VM.IP} no campo *Endereço IP*.
Alternativamente, se as máquinas virtuais do seu ambiente VMware tiverem várias interfaces, prossiga para a seção [*Configuração avançada de interface de host*](#advanced-host-interface-configuration).
Configurar uma interface de host personalizada é necessário para o funcionamento correto do template *VMware Guest*.

![](../../../assets/en/manual/vm_monitoring/vmware_host_prototype.png){width="600"}

- Na aba *Macros*, defina a macro {$VMWARE.VM.UUID} com o valor {#VM.UUID}.
Isso é necessário para o funcionamento correto do template *VMware Guest*, que utiliza essa macro como uma macro de usuário em nível de host nos parâmetros do item
(por exemplo, *vmware.vm.net.if.discovery\[{$VMWARE.URL}, {$VMWARE.VM.UUID}\]*).

![](../../../assets/en/manual/vm_monitoring/vmware_host_prototype_macros.png){width="600"}

3\. Clique no botão *Adicionar* para criar o protótipo de host.
Esse protótipo de host será usado para criar hosts para máquinas virtuais descobertas pela regra de descoberta de baixo nível criada anteriormente.

[comment]: # ({/3c0bd2af-4202131d})

[comment]: # ({3e8fd594-92a7e887})
#### Visualizar hosts e métricas

Após a criação do protótipo de host, a regra de descoberta de baixo nível criará hosts para as máquinas virtuais VMware descobertas, e o Zabbix começará a monitorá-las.
Observe que a descoberta e a criação de hosts também podem ser [executadas manualmente](/manual/config/items/check_now), se necessário.

Para visualizar os hosts criados, navegue até a seção de menu [*Coleta de dados* → *Hosts*](/manual/web_interface/frontend_sections/data_collection/hosts).

![](../../../assets/en/manual/vm_monitoring/vmware_discovered_hosts.png){width="600"}

Para visualizar as métricas coletadas, navegue até a seção de menu [*Monitoramento* → *Hosts*](/manual/web_interface/frontend_sections/monitoring/hosts) e clique em *Últimos dados* para um dos hosts.

![](../../../assets/en/manual/vm_monitoring/vmware_monitored_hosts.png){width="600"}

[comment]: # ({/3e8fd594-92a7e887})

[comment]: # ({2e5060fa-2c1d07a4})
#### Configuração avançada de interface de host

A chave de item `vmware.vm.discovery[{$VMWARE.URL}]`, configurada na seção [*Criar uma regra de descoberta de baixo nível*](#create-a-low-level-discovery-rule), retorna dados das interfaces de rede no [campo "net_if"](/manual/vm_monitoring/discovery_fields):

```json
"net_if": [
      {
        "ifname": "5000",
        "ifdesc": "Network adapter 1",
        "ifmac": "00:11:22:33:44:55",
        "ifconnected": true,
        "iftype": "VirtualVmxnet3",
        "ifbackingdevice": "VLAN(myLab)",
        "ifdvswitch_uuid": "",
        "ifdvswitch_portgroup": "",
        "ifdvswitch_port": "",
        "ifip": [
          "127.0.0.1",
          "::1"
        ]
      },
      {
        "ifname": "5001",
        "ifdesc": "Network adapter 2",
        "ifmac": "00:11:22:33:44:55",
        "ifconnected": false,
        "iftype": "VirtualVmxnet3",
        "ifbackingdevice": "VLAN(myLab2)",
        "ifdvswitch_uuid": "",
        "ifdvswitch_portgroup": "",
        "ifdvswitch_port": "",
        "ifip": []
      }
    ]
```

Esses dados podem ser usados para configurar uma interface de host personalizada.

1\. Ao [criar uma regra de descoberta de baixo nível](#create-a-low-level-discovery-rule), configure adicionalmente uma [macro de descoberta de baixo nível](/manual/config/macros/lld_macros).
Na aba *Macros LLD*, crie uma macro LLD personalizada com um valor [JSONPath](/manual/config/items/preprocessing/jsonpath_functionality). Por exemplo:

- {#MYLAB.NET.IF} - `$.net_if[?(@.ifbackingdevice=="VLAN(myLab)")].ifip[0].first()`

![](../../../assets/en/manual/vm_monitoring/vmware_lld_macro.png){width="600"}

2\. Ao [criar um protótipo de host](#create-a-host-prototype), adicione uma interface de host personalizada e insira a macro LLD no campo *Nome DNS* ou *Endereço IP*.

![](../../../assets/en/manual/vm_monitoring/vmware_lld_macro_host_prototype.png){width="600"}

[comment]: # ({/2e5060fa-2c1d07a4})
