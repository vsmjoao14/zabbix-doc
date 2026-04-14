[comment]: # aside: 1

[comment]: # ({6f7a4854-05585755})
# Objeto de alerta

Os seguintes objetos estão diretamente relacionados à API 'alert'.

[comment]: # ({/6f7a4854-05585755})

[comment]: # ({c99eb067-933fed24})
### Alerta

::: noteclassic
Alertas são criados pelo Zabbix server e não podem ser modificados via API.
:::

O objeto alerta contém informações sobre se determinadas operações de ação foram executadas com sucesso. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|alertid|ID|ID do alerta.|
|actionid|ID|ID da ação que gerou o alerta.|
|alerttype|integer|Tipo de alerta.<br><br>Valores possíveis:<br>0 - mensagem;<br>1 - comando remoto.|
|clock|timestamp|Hora em que o alerta foi gerado.|
|error|string|Texto do erro se houver problemas ao enviar uma mensagem ou executar um comando.|
|esc\_step|integer|Etapa de escalonamento da ação durante a qual o alerta foi gerado.|
|eventid|ID|ID do evento que acionou a ação.|
|mediatypeid|ID|ID do tipo de mídia que foi usado para enviar a mensagem.|
|message|text|Texto da mensagem.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `alerttype` estiver definido como "mensagem"|
|retries|integer|Número de vezes que o Zabbix tentou enviar a mensagem.|
|sendto|string|Endereço, nome de usuário ou outro identificador do destinatário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `alerttype` estiver definido como "mensagem"|
|status|integer|Status indicando se a operação de ação foi executada com sucesso.<br><br>Valores possíveis se `alerttype` estiver definido como "mensagem":<br>0 - mensagem não enviada;<br>1 - mensagem enviada;<br>2 - falhou após várias tentativas;<br>3 - novo alerta ainda não processado pelo gerenciador de alertas.<br><br>Valores possíveis se `alerttype` estiver definido como "comando remoto":<br>0 - comando não executado;<br>1 - comando executado;<br>2 - tentou executar o comando no Zabbix agent, mas ele estava indisponível.|
|subject|string|Assunto da mensagem.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `alerttype` estiver definido como "mensagem"|
|userid|ID|ID do usuário para o qual a mensagem foi enviada.|
|p\_eventid|ID|ID do evento de problema que gerou o alerta.|
|acknowledgeid|ID|ID do reconhecimento que gerou o alerta.|

[comment]: # ({/c99eb067-933fed24})
