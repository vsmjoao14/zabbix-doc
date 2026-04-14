[comment]: # ({1b92a060-f7ba1792})
# 17 Novidades do Zabbix 7.0.12

[comment]: # ({/1b92a060-f7ba1792})

[comment]: # ({28d29835-73b74a1f})
#### Item interno de taxa de transferência de pré-processamento

Um novo [``zabbix[preprocessing]``](/manual/config/items/itemtypes/internal#preprocessing) item interno foi adicionado que retorna um JSON contendo estatísticas dos valores recebidos pelo gerenciador de pré-processamento:

- *queued* - o número e o tamanho dos valores em fila que requerem pré-processamento (contador);
- *direct* - o número e o tamanho dos valores em fila que não requerem pré-processamento (contador);
- *queue* - a contagem de valores enfileirados na fila de pré-processamento (igual a `zabbix[preprocessing_queue]`)

[comment]: # ({/28d29835-73b74a1f})

[comment]: # ({ff2f1618-6d74ea5d})
#### Precisão aprimorada no tempo de consulta do net.dns.get

O item [``net.dns.get``](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#net.dns.get) agora relata o atributo ``query_time`` com precisão de microssegundos, aumentando de duas para seis casas decimais. Para mais detalhes sobre os valores de retorno, consulte a página [Valores de retorno para net.dns.get](/manual/appendix/items/return_values_net_dns_get).

[comment]: # ({/ff2f1618-6d74ea5d})

[comment]: # ({f47c9b17-a4bce26f})
#### Plugin MSSQL para o agent 2 do Zabbix atualizado

No [plugin MSSQL para o agent 2 do Zabbix](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0), o item `mssql.last.backup.get` foi atualizado para excluir bancos de dados inexistentes da consulta.

[comment]: # ({/f47c9b17-a4bce26f})

[comment]: # ({499d3b59-6218ee18})
#### Comportamento de `ListenPort` no endpoint `/status` do Zabbix agent 2

Quando as verificações passivas estão desabilitadas na [configuração](/manual/appendix/config) do Zabbix agent 2, o parâmetro `ListenPort` não possui mais um valor.

[comment]: # ({/499d3b59-6218ee18})

[comment]: # ({3093688b-34091eaa})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.12).

[comment]: # ({/3093688b-34091eaa})
