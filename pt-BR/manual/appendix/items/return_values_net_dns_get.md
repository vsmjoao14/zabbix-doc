[comment]: # ({d112b113-c53dbd53})
# 17 Valores de retorno para net.dns.get

[comment]: # ({/d112b113-c53dbd53})

[comment]: # ({1e586c8a-20702625})
#### Visão geral

Esta seção fornece detalhes sobre o valor de retorno para o item [`net.dns.get`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#net.dns.get) do Zabbix agent 2.

[comment]: # ({/1e586c8a-20702625})

[comment]: # ({ae3b6ced-c86961d7})
#### Detalhes

A saída deste item é um objeto contendo informações do registro DNS com base nos parâmetros fornecidos na chave do item.

Por exemplo, o item `net.dns.get[,example.com]` pode retornar o seguinte JSON de uma consulta recusada:

```json
{
    "flags": [
        "RA"
    ],
    "query_time": "0.019030",
    "question_section": [
        {
            "qclass": "IN",
            "qname": "example.com.",
            "qtype": "SOA"
        }
    ],
    "response_code": "REFUSED",
    "zbx_error_code": 0
}
```

Ao especificar o endereço IP do servidor DNS, o item `net.dns.get[192.0.2.0,example.com]` pode retornar o seguinte JSON:

```json
{
    "answer_section": [
        {
            "class": "IN",
            "name": "example.com.",
            "rdata": {
                "expire": 1209600,
                "mbox": "noc.dns.example.org.",
                "minttl": 3600,
                "ns": "ns.example.org.",
                "refresh": 7200,
                "retry": 3600,
                "serial": 2022091378
            },
            "rdlength": 44,
            "ttl": 1205,
            "type": "SOA"
        }
    ],
    "flags": [
        "RA"
    ],
    "query_time": "0.029556",
    "question_section": [
        {
            "qclass": "IN",
            "qname": "example.com.",
            "qtype": "SOA"
        }
    ],
    "response_code": "NOERROR",
    "zbx_error_code": 0
}
```

Se houver um problema de conexão, o item `net.dns.get[192.0.2.0,example.com]` pode retornar um erro:

```json
{
    "zbx_error_code": -1,
    "zbx_error_msg": "Communication error: read udp 192.0.2.0:12345->192.0.2.0:53: i/o timeout"
}
```

Os seguintes tipos de códigos de erro são possíveis:

|Cenário|"zbx_error_code"|"zbx_error_msg"|
|----|--|----|
|Sem erros e a resposta DNS foi recebida e analisada.|0| |
|DNS está fora do ar.|-1|"Communication error"|
|Ocorre erro durante a análise do JSON|-2|"Received unexpected response"|

Com parâmetros adicionais, o item `net.dns.get[192.0.2.0,example.com,ANY,5,5,tcp,"cdflag,rdflag,dnssec,nsid,edns0,aaflag,adflag"]` pode retornar o seguinte JSON:

```json
{
    "additional_section": [
        {
            "extended_rcode": 32768,
            "name": ".",
            "rdata": {
                "options": [
                {
                    "code": 0,
                    "nsid": "67 70 64 6e 73 2d 6c 70 70"
                }
            ]
        },
            "rdlength": 13,
            "type": "OPT",
            "udp_payload": 512
        }
    ],
    "answer_section": [
        {
            "class": "IN",
            "name": "example.com.",
            "rdata": {
                "a": "192.0.2.0"
            },
            "rdlength": 4,
            "ttl": 19308,
            "type": "A"
        },
        {
            "class": "IN",
            "name": "example.com.",
            "rdata": {
                "algorithm": 13,
                "expiration": 1704715951,
                "inception": 1702910624,
                "key_tag": 21021,
                "labels": 2,
                "orig_ttl": 86400,
                "signature": "HVBOBcJJQy0S08J3f8kviPj8UkEUj7wmyiMyQqPSWgQIY9SCEJ5plq6KuxJmtAek1txZWXDo+6tpIC6DIVBnuw==",
                "signer_name": "example.com.",
                "type_covered": "A"
            },
            "rdlength": 95,
            "ttl": 19308,
            "type": "RRSIG"
        }
    ],
    "flags": [
        "RD",
        "RA",
        "AD",
        "CD"
    ],
    "query_time": "0.058221",
    "question_section": [
        {
            "qclass": "IN",
            "qname": "example.com.",
            "qtype": "ANY"
        }
    ],
    "response_code": "NOERROR",
    "zbx_error_code": 0
}
```

[comment]: # ({/ae3b6ced-c86961d7})

[comment]: # ({a2fa5372-89da787d})
#### Veja também

Para mais informações sobre registros DNS, consulte:

-   [Domain Names - Implementation and Specification](https://datatracker.ietf.org/doc/html/rfc1035)
-   [Domain Name System (DNS) Parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml)

[comment]: # ({/a2fa5372-89da787d})
