[comment]: # ({5e482050-5e482050})
# 12 Itens trapper

[comment]: # ({/5e482050-5e482050})

[comment]: # ({1d22eb90-03e7aedb})
#### Visão geral

Itens do tipo trapper aceitam dados recebidos em vez de consultá-los.
Isso é útil para qualquer dado que você queira enviar ao Zabbix.

[comment]: # ({/1d22eb90-03e7aedb})

[comment]: # ({5479d0c4-62c22fbb})
#### Configuração

Para configurar um item trapper:

1. Vá para *Coleta de dados* → *Hosts*.
2. Clique em *Itens* na linha do host.
3. Clique em *Criar item*.
4. Insira os parâmetros do item no formulário de configuração.

![](../../../../../assets/en/manual/config/items/itemtypes/trapper_item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os campos que requerem informações específicas para itens trapper são:

|   |   |
|--|--------|
|*Tipo*|Selecione "Zabbix trapper".|
|*Chave*|Insira uma chave que será usada para reconhecer o item ao enviar dados para o Zabbix server.|
|*Tipo de informação*|Selecione o tipo de informação que corresponderá ao formato dos dados que serão enviados.|
|*Hosts permitidos*|Lista de endereços IP separados por vírgula (opcionalmente na notação CIDR) ou nomes DNS.<br><br>Se especificado, conexões recebidas serão aceitas apenas dos hosts listados aqui.<br>Se o suporte a IPv6 estiver habilitado, então '127.0.0.1', '::127.0.0.1', '::ffff:127.0.0.1' são tratados igualmente e '::/0' permitirá qualquer endereço IPv4 ou IPv6. '0.0.0.0/0' pode ser usado para permitir qualquer endereço IPv4.<br><br>Observe que "endereços IPv6 compatíveis com IPv4" (prefixo 0000::/96) são suportados, mas obsoletos pelo [RFC4291](https://tools.ietf.org/html/rfc4291#section-2.5.5).<br><br>Exemplo: 127.0.0.1, 192.168.1.0/24, 192.168.3.1-255, 192.168.1-10.1-255, ::1,2001:db8::/32, mysqlserver1, zabbix.example.com, {HOST.HOST}<br><br>Espaços, [macros de usuário](/manual/config/macros/user_macros) e macros de host {HOST.HOST}, {HOST.NAME}, {HOST.IP}, {HOST.DNS}, {HOST.CONN} são suportados.|

::: noteclassic
Antes de enviar valores, pode ser necessário aguardar até 60 segundos após salvar o item até que o Zabbix server atualize o cache de configuração.
:::

[comment]: # ({/5479d0c4-62c22fbb})

[comment]: # ({600c73cf-9dd69c0b})
#### Enviando dados

O envio de dados para o Zabbix server ou proxy é possível usando a ferramenta [Zabbix sender](/manual/concepts/sender) ou o [protocolo do Zabbix sender](/manual/appendix/protocols/zabbix_sender).
O envio de dados para o Zabbix server também é possível usando o método de API [`history.push`](/manual/api/reference/history/push).

[comment]: # ({/600c73cf-9dd69c0b})

[comment]: # ({b0cb1dbc-5f246209})
**Zabbix sender**

Para enviar dados para o Zabbix server ou proxy usando o utilitário Zabbix sender, você pode executar o seguinte comando para enviar o "test value":

```bash
zabbix_sender -z <endereço IP do server> -p 10051 -s "New host" -k trap -o "test value"
```

Para enviar o "test value", as seguintes opções de comando são usadas:

- `-z` para especificar o endereço IP do Zabbix server
- `-p` para especificar o número da porta do Zabbix server (10051 por padrão)
- `-s` para especificar o host (certifique-se de usar o nome técnico em vez do [nome visível do host](/manual/config/hosts/host#configuration))
- `-k` para especificar a chave do item [configurado](#configuration) no item trapper
- `-o` para especificar o valor a ser enviado

::: noteimportant
O processo Zabbix trapper não expande macros usadas na chave do item para verificar a existência da chave do item correspondente para o host de destino.
:::

Para mais informações sobre a comunicação entre o Zabbix sender e o Zabbix server ou proxy, consulte [*Protocolo do Zabbix sender*](/manual/appendix/protocols/zabbix_sender).

[comment]: # ({/b0cb1dbc-5f246209})

[comment]: # ({dd754fba-afb50125})
**history.push**

Para enviar dados para o Zabbix server usando o método de API `history.push`, você pode fazer a seguinte solicitação HTTP POST contendo alguns valores de teste:

```bash
curl --request POST \
  --url 'https://example.com/zabbix/api_jsonrpc.php' \
  --header 'Authorization: Bearer 0424bd59b807674191e7d77572075f33' \
  --header 'Content-Type: application/json-rpc' \
  --data '{"jsonrpc":"2.0","method":"history.push","params":[{"itemid":10600,"value":"test value 1"},{"itemid":10601,"value":"test value 2"},{"itemid":99999,"value":"test value 3"}],"id":1}'
```

Se a solicitação estiver correta, a resposta retornada pela API pode ser semelhante a:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "response": "success",
        "data": [
            {
                "itemid": "10600"
            },
            {
                "itemid": "10601",
                "error": "Item is disabled."
            },
            {
                "error": "No permissions to referred object or it does not exist."
            }
        ]
    },
    "id": 1
}
```

Os erros nos dados de resposta indicam que o envio de dados para itens específicos falhou na validação pelo Zabbix server.
Isso pode acontecer pelos seguintes motivos:

-   o usuário que está enviando os dados não tem permissão de *leitura* para o host do item;
-   o host está desabilitado ou em manutenção sem coleta de dados;
-   o item não existe ou ainda não está incluído no cache de configuração do server;
-   o item está desabilitado ou seu tipo é diferente de Zabbix trapper ou [HTTP agent](/manual/config/items/itemtypes/http) (com trapping habilitado);
-   o IP ou DNS do usuário não está definido na lista de *Allowed hosts* do item;
-   outro item possui um valor com timestamp duplicado no nível de nanossegundos.

A ausência de erros indica que os valores enviados foram aceitos para processamento, o que inclui pré-processamento (se houver), processamento de trigger e salvamento no banco de dados.
Observe que o processamento de um valor aceito também pode falhar (por exemplo, durante o [pré-processamento](/manual/config/items/preprocessing)), resultando no descarte do valor.

Para mais informações sobre como trabalhar com a API do Zabbix, consulte [API](/manual/api).

[comment]: # ({/dd754fba-afb50125})

[comment]: # ({e87bc718-1e9d760a})
#### Exibindo dados

Depois que os dados são enviados, você pode navegar até *Monitoramento* → [*Últimos dados*](/manual/web_interface/frontend_sections/monitoring/latest_data) para ver o resultado:

![](../../../../../assets/en/manual/config/items/itemtypes/trapped_data.png){width="600"}

::: noteclassic
Se um único valor numérico for enviado, o [gráfico](/manual/config/visualization/graphs/simple) de dados mostrará uma linha horizontal à esquerda e à direita do ponto de tempo do valor.
:::

[comment]: # ({/e87bc718-1e9d760a})
