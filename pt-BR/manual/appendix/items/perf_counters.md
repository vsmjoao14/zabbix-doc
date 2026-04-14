[comment]: # ({2ff5f110-e03ef403})
# 15 Criando nomes personalizados de contadores de desempenho para VMware

[comment]: # ({/2ff5f110-e03ef403})

[comment]: # ({24b7e9a0-eaab320d})
### Visão geral

O caminho do contador de desempenho do VMware tem o formato
`group/counter[rollup]`, onde:

-   `group` - o grupo do contador de desempenho, por exemplo *cpu*
-   `counter` - o nome do contador de desempenho, por exemplo *usagemhz*
-   `rollup` - o tipo de rollup do contador de desempenho, por exemplo
    *average*

Portanto, o exemplo acima resultaria no seguinte caminho de contador:
`cpu/usagemhz[average]`

As descrições dos grupos de contadores de desempenho, nomes de contadores e tipos de rollup podem ser encontradas na [documentação da VMware](https://developer.broadcom.com/xapis/vsphere-web-services-api/latest/).

É possível obter nomes internos e criar nomes personalizados de contadores de desempenho usando um item de script no Zabbix.

[comment]: # ({/24b7e9a0-eaab320d})

[comment]: # ({99add2e1-2d867bd9})
### Configuração

1. Crie um item Script desabilitado no host principal do VMware (onde o item **eventlog[]** está presente) com os seguintes parâmetros:

![](../../../../assets/en/manual/appendix/items/perf_counter_item.png){width="600"}

- *Nome*:  VMware metrics
- *Tipo*: Script
- *Chave*: vmware.metrics
- *Tipo de informação*: Texto
- *Script*: copie e cole o [script](#script) fornecido abaixo
- *Timeout*: 10
- *Histórico*: Não armazenar
- *Habilitado*: desmarcado


#### Script

    try {
        Zabbix.log(4, 'vmware metrics script');

        var result, resp,
        req = new HttpRequest();
        req.addHeader('Content-Type: application/xml');
        req.addHeader('SOAPAction: "urn:vim25/6.0"');

        login = '<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:vim25">\
        <soapenv:Header/>\
        <soapenv:Body>\
            <urn:Login>\
                <urn:_this type="SessionManager">SessionManager</urn:_this>\
                <urn:userName>{$VMWARE.USERNAME}</urn:userName>\
                <urn:password>{$VMWARE.PASSWORD}</urn:password>\
            </urn:Login>\
        </soapenv:Body>\
    </soapenv:Envelope>'
        resp = req.post("{$VMWARE.URL}", login);
        if (req.getStatus() != 200) {
            throw 'Response code: '+req.getStatus();
        }

        query = '<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:vim25">\
    <soapenv:Header/>\
        <soapenv:Body>\
            <urn:RetrieveProperties>\
                <urn:_this type="PropertyCollector">propertyCollector</urn:_this>\
                <urn:specSet>\
                    <urn:propSet>\
                       <urn:type>PerformanceManager</urn:type>\
                       <urn:pathSet>perfCounter</urn:pathSet>\
                    </urn:propSet>\
                    <urn:objectSet>\
                       <urn:obj type="PerformanceManager">PerfMgr</urn:obj>\
                    </urn:objectSet>\
                </urn:specSet>\
            </urn:RetrieveProperties>\
        </soapenv:Body>\
    </soapenv:Envelope>'
        resp = req.post("{$VMWARE.URL}", query);
        if (req.getStatus() != 200) {
            throw 'Response code: '+req.getStatus();
        }
        Zabbix.log(4, 'vmware metrics=' + resp);
        result = resp;

        logout = '<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:vim25">\
        <soapenv:Header/>\
        <soapenv:Body>\
            <urn:Logout>\
                <urn:_this type="SessionManager">SessionManager</urn:_this>\
            </urn:Logout>\
        </soapenv:Body>\
    </soapenv:Envelope>'

        resp = req.post("{$VMWARE.URL}",logout);         
        if (req.getStatus() != 200) {
            throw 'Response code: '+req.getStatus();
        }

    } catch (error) {
        Zabbix.log(4, 'vmware call failed : '+error);
        result = {};
    }

    return result;


Depois que o item for configurado, pressione o botão *Testar* e, em seguida, pressione *Obter valor*.

![](../../../../assets/en/manual/appendix/items/perf_counter_item1.png){width=600}

Copie o XML recebido para qualquer formatador de XML e encontre a métrica desejada.

Um exemplo de XML para uma métrica:

    <PerfCounterInfo xsi:type="PerfCounterInfo">
        <key>6</key>
        <nameInfo>
            <label>Usage in MHz</label>
            <summary>CPU usage in megahertz during the interval</summary>
            <key>usagemhz</key>
        </nameInfo>
        <groupInfo>
            <label>CPU</label>
            <summary>CPU</summary>
            <key>cpu</key>
        </groupInfo>
        <unitInfo>
            <label>MHz</label>
            <summary>Megahertz</summary>
            <key>megaHertz</key>
        </unitInfo>
        <rollupType>average</rollupType>
        <statsType>rate</statsType>
        <level>1</level>
        <perDeviceLevel>3</perDeviceLevel>
    </PerfCounterInfo>

Use XPath para extrair o caminho do contador do XML recebido. Para o exemplo acima, o XPath será:

|campo |xPath | valor |
|--|--|--|
|group | //groupInfo[../key=6]/key | cpu |
|counter |//nameInfo[../key=6]/key |usagemhz |
|rollup |//rollupType[../key=6] |average |

O caminho do contador de desempenho resultante, neste caso, é: `cpu/usagemhz[average]`

[comment]: # ({/99add2e1-2d867bd9})
