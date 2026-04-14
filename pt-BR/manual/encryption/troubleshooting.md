[comment]: # ({ad64ebf5-ad64ebf5})
# 3 Solução de problemas

[comment]: # ({/ad64ebf5-ad64ebf5})

[comment]: # ({12be222f-385ec312})
#### Recomendações gerais

-   Comece entendendo qual componente atua como cliente TLS e qual atua como servidor TLS no caso do problema.<br>
    O Zabbix server, proxies e agents, dependendo da interação entre eles, podem funcionar como servidores e clientes TLS.<br>
    Por exemplo, o Zabbix server conectando-se ao agent para uma verificação passiva, atua como um cliente TLS. O agent está no papel de servidor TLS.<br>
    O Zabbix agent, solicitando uma lista de verificações ativas ao proxy, atua como um cliente TLS. O proxy está no papel de servidor TLS.<br>
    As utilitários `zabbix_get` e `zabbix_sender` sempre atuam como clientes TLS.
-   O Zabbix usa autenticação mútua.<br>
    Cada lado verifica seu par e pode recusar a conexão.<br>
    Por exemplo, o Zabbix server conectando-se ao agent pode fechar a conexão imediatamente se o certificado do agent for inválido. E vice-versa - o Zabbix agent aceitando uma conexão do server pode fechar a conexão se o server não for confiável para o agent.
-   Examine os arquivos de log em ambos os lados - no cliente TLS e no servidor TLS.<br>
    O lado que recusa a conexão pode registrar um motivo preciso pelo qual ela foi recusada. O outro lado geralmente relata um erro mais geral (por exemplo, "Connection closed by peer", "connection was non-properly terminated").
-   Às vezes, a criptografia mal configurada resulta em mensagens de erro confusas que não apontam para a causa real.<br>
    Nas subseções abaixo, tentamos fornecer uma coleção (longe de ser exaustiva) de mensagens e possíveis causas que podem ajudar na solução de problemas.<br>
    Observe que diferentes toolkits de criptografia (OpenSSL, GnuTLS) geralmente produzem mensagens de erro diferentes nas mesmas situações problemáticas.<br>
    Às vezes, as mensagens de erro dependem até mesmo da combinação específica de toolkits de criptografia em ambos os lados.

[comment]: # ({/12be222f-385ec312})
