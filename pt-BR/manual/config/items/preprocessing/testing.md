[comment]: # ({d3fd8a91-0aa26ab0})
# 1 Teste de pré-processamento

[comment]: # ({/d3fd8a91-0aa26ab0})

[comment]: # ({168568ad-ad67af50})
### Testando

Testar as etapas de pré-processamento é útil para garantir que pipelines de pré-processamento complexos produzam os resultados esperados, sem precisar esperar que o valor do item seja recebido e pré-processado.

![](../../../../../assets/en/manual/config/items/test_item_steps.png){width="600"}

É possível testar:

-   contra um valor hipotético
-   contra um valor real de um host

Cada etapa de pré-processamento pode ser testada individualmente, assim como todas as etapas podem ser testadas juntas. Ao clicar no botão *Testar* ou *Testar todas as etapas* respectivamente no bloco de Ações, uma janela de teste é aberta.

[comment]: # ({/168568ad-ad67af50})

[comment]: # ({339ea8bf-45423233})
##### Testando valor hipotético

![](../../../../../assets/en/manual/config/items/test_item_p.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Obter valor do host*|Se você deseja testar um valor hipotético, deixe esta caixa de seleção desmarcada.<br>Veja também: [Testando valor real](#testing_real_value).|
|*Valor*|Insira o valor de entrada para testar.<br>Clicar no campo do parâmetro ou no botão de visualizar/editar ![](../../../../../assets/en/manual/config/items/pencil.png) abrirá uma janela de área de texto para inserir o valor ou bloco de código.|
|*Não suportado*|Marque esta caixa de seleção para testar um valor não suportado.<br>Esta opção é útil para testar a etapa de pré-processamento *Verificar valor não suportado*.|
|*Erro*|Insira o texto do erro.<br>Este campo é habilitado quando *Obter valor do host* está desmarcado, mas *Não suportado* está marcado.<br>Se *Obter valor do host* estiver marcado, este campo será preenchido com a mensagem de erro real (somente leitura) do host.|
|*Hora*|A hora do valor de entrada é exibida: `agora` (somente leitura).|
|*Valor anterior*|Insira um valor de entrada anterior para comparar.<br>Somente para as etapas de pré-processamento *Alteração* e *Throttling*.|
|*Hora anterior*|Insira a hora do valor de entrada anterior para comparar.<br>Somente para as etapas de pré-processamento *Alteração* e *Throttling*.<br>O valor padrão é baseado no valor do campo 'Intervalo de atualização' do item (se '1m', então este campo é preenchido com `agora-1m`). Se nada for especificado ou o usuário não tiver acesso ao host, o padrão é `agora-30s`.|
|*Macros*|Se houver macros utilizadas, elas são listadas juntamente com seus valores. Os valores são editáveis para fins de teste, mas as alterações só serão salvas dentro do contexto de teste.|
|*Sequência de fim de linha*|Selecione a sequência de fim de linha para valores de entrada multilinha:<br>**LF** - sequência LF (line feed)<br>**CRLF** - sequência CRLF (carriage-return line-feed).|
|*Etapas de pré-processamento*|As etapas de pré-processamento são listadas; o resultado do teste é exibido para cada etapa após clicar no botão *Testar*.<br>Os resultados dos testes são truncados para um tamanho máximo de 512KB quando enviados para o frontend. Se um resultado for truncado, um ícone de aviso será exibido. A descrição do aviso é exibida ao passar o mouse. Observe que dados maiores que 512KB ainda são processados totalmente pelo Zabbix server.<br>Se a etapa falhar no teste, um ícone de erro será exibido. A descrição do erro é exibida ao passar o mouse.<br>Caso "Personalizado em falha" seja especificado para a etapa e essa ação seja executada, uma nova linha aparece logo após a linha da etapa de teste de pré-processamento, mostrando qual ação foi realizada e qual resultado produziu (erro ou valor).|
|*Resultado*|O resultado final do teste das etapas de pré-processamento é exibido em todos os casos quando todas as etapas são testadas juntas (quando você clica no botão *Testar todas as etapas*).<br>O tipo de conversão para o tipo de valor do item também é exibido, por exemplo `Resultado convertido para Numérico (sem sinal)`.<br>Os resultados dos testes são truncados para um tamanho máximo de 512KB quando enviados para o frontend. Se um resultado for truncado, um ícone de aviso será exibido. A descrição do aviso é exibida ao passar o mouse. Observe que dados maiores que 512KB ainda são processados totalmente pelo Zabbix server.|

Clique em *Testar* para ver o resultado após cada etapa de pré-processamento.

Os valores de teste são armazenados entre as sessões de teste para etapas
individuais ou todas as etapas, permitindo que o usuário altere as etapas
de pré-processamento ou a configuração do item e, em seguida, retorne à
janela de teste sem precisar inserir as informações novamente. No entanto,
os valores são perdidos ao atualizar a página.

O teste é realizado pelo Zabbix server. O frontend envia uma solicitação
correspondente ao server e aguarda o resultado. A solicitação contém o
valor de entrada e as etapas de pré-processamento (com macros de usuário
expandidas). Para as etapas *Alteração* e *Throttling*, um valor e hora
anteriores opcionais podem ser especificados. O server responde com os
resultados para cada etapa de pré-processamento.

Todos os erros técnicos ou erros de validação de entrada são exibidos na
caixa de erro na parte superior da janela de teste.

[comment]: # ({/339ea8bf-45423233})

[comment]: # ({7d8fead2-43637da5})
##### Testando valor real

Para testar o pré-processamento com um valor real:

-   Marque a caixa de seleção *Obter valor do host*
-   Insira ou verifique os parâmetros do host (endereço do host, porta, nome do proxy/sem proxy) e detalhes específicos do item (como comunidade SNMPv2 ou credenciais de segurança SNMPv3). Esses campos são sensíveis ao contexto:
    -   Os valores são preenchidos automaticamente quando possível, ou seja, para itens que exigem um agent, obtendo as informações da interface agent selecionada do host
    -   Os valores devem ser preenchidos manualmente para itens de template
    -   Valores de macros em texto simples são resolvidos
    -   Quando o valor do campo (ou parte do valor) for uma macro secreta ou macro do Vault, o campo ficará vazio e deverá ser preenchido manualmente. Se qualquer parâmetro do item contiver um valor de macro secreto, a seguinte mensagem de aviso será exibida: "O item contém macros definidas pelo usuário com valores secretos. Os valores dessas macros devem ser inseridos manualmente."
    -   Os campos são desabilitados quando não são necessários no contexto do tipo de item (por exemplo, os campos de endereço do host e proxy são desabilitados para itens calculados)
-   Clique em *Obter valor e testar* para testar o pré-processamento

![](../../../../../assets/en/manual/config/items/test_item_p2.png){width="600"}

Se você especificou um mapeamento de valor no formulário de configuração do item (campo 'Exibir valor'), a caixa de diálogo de teste do item mostrará outra linha após o resultado final, chamada 'Resultado com mapeamento de valor aplicado'.

Parâmetros específicos para obter um valor real de um host:

|Parâmetro|Descrição|
|--|--------|
|*Obter valor do host*|Marque esta caixa de seleção para obter um valor real do host.|
|*Endereço do host*|Insira o endereço do host.<br>Este campo é preenchido automaticamente pelo endereço da interface do host do item.|
|*Porta*|Insira a porta do host.<br>Este campo é preenchido automaticamente pela porta da interface do host do item.|
|*Campos adicionais para interfaces SNMP<br>(Versão SNMP, Comunidade SNMP, Nome do contexto, etc.)*|Veja [Configurando o monitoramento SNMP](/manual/config/items/itemtypes/snmp#step_2) para detalhes adicionais sobre a configuração de uma interface SNMP (v1, v2 e v3).<br>Esses campos são preenchidos automaticamente a partir da interface do host do item.|
|*Proxy*|Especifique o proxy se o host for monitorado por um proxy.<br>Este campo é preenchido automaticamente pelo proxy do host (se houver).|
|*Valor*|Valor recuperado do host.<br>Clicar no campo de parâmetro ou no botão de visualizar/editar ![](../../../../../assets/en/manual/config/items/pencil.png) abrirá uma janela de área de texto do valor ou bloco de código.<br>Os valores são truncados para um tamanho máximo de 512KB e apenas no frontend. Se um resultado for truncado, um ícone de aviso será exibido. A descrição do aviso é exibida ao passar o mouse. Observe que dados maiores que 512KB ainda são processados totalmente pelo Zabbix server.|

Para os demais parâmetros, consulte [Testando valor hipotético](#testing_hypothetical_value) acima.

[comment]: # ({/7d8fead2-43637da5})
