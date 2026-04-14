[comment]: # ({7ae3b8e5-475b92bc})
# Log de depuração

Para solucionar problemas ao trabalhar com a API do Zabbix, coletar dados do agent do Zabbix ou enviar dados para o server ou proxy do Zabbix, você pode ativar o log de depuração.

A biblioteca zabbix\_utils usa o módulo padrão `logging` do Python.

Para ver mensagens detalhadas de depuração da biblioteca:

1. Importe o módulo `logging` do Python em seu script.
2. Configure o sistema de logging para exibir mensagens em um formato legível e defina o nível de logging como DEBUG.

```python
import logging
from zabbix_utils import Getter

logging.basicConfig(
    format=u'[%(asctime)s] %(levelname)s %(message)s',
    level=logging.DEBUG
)

agent = Getter(host='127.0.0.1', port=10050)
resp = agent.get('system.uname')

print(resp.value)
```

Com o log de depuração ativado, informações detalhadas sobre as solicitações e respostas são impressas, por exemplo:

```bash
[2023-10-01 12:00:01,587] DEBUG Content of the packet: b'ZBXD\x01\x0c\x00\x00\x00\x00\x00\x00\x00system.uname'
[2023-10-01 12:00:01,722] DEBUG Zabbix response header: b'ZBXD\x01C\x00\x00\x00C\x00\x00\x00'
[2023-10-01 12:00:01,723] DEBUG Zabbix response body: Linux test_server 5.15.0-3.60.5.1.el9uek.x86_64
[2023-10-01 12:00:01,724] DEBUG Response from [127.0.0.1:10050]: Linux test_server 5.15.0-3.60.5.1.el9uek.x86_64
Linux test_server 5.15.0-3.60.5.1.el9uek.x86_64
```

[comment]: # ({/7ae3b8e5-475b92bc})
