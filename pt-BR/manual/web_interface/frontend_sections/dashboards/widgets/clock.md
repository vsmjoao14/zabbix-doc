[comment]: # ({7074b2d8-7074b2d8})
# 2 Relógio

[comment]: # ({/7074b2d8-7074b2d8})

[comment]: # ({cad26905-07a1c7da})
#### Visão geral

No widget de relógio, você pode exibir a hora local, do server ou de um host
especificado.

Relógios analógicos e digitais podem ser exibidos:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/clock_analog.png)

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/clock_digital.png)

[comment]: # ({/cad26905-07a1c7da})

[comment]: # ({0df1e75c-009b8658})
#### Configuração

Para configurar, selecione *Relógio* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/clock.png){width=600}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Tipo de hora*|Selecione hora local, do servidor ou de um host especificado.<br>A hora do servidor será idêntica ao fuso horário definido globalmente ou para o usuário Zabbix.|
|*Item*|Selecione o item para exibir a hora. Para exibir a hora do host, use o [item](/manual/config/items/itemtypes/zabbix_agent) `system.localtime[local]`. Este item deve existir no host.<br>Este campo está disponível apenas quando *Hora do host* é selecionado.|
|*Tipo de relógio*|Selecione o tipo de relógio:<br>**Analógico** - relógio analógico<br>**Digital** - relógio digital|
|*Mostrar*|Selecione as unidades de informação (data, hora, fuso horário) para exibir no relógio digital.<br>O tamanho da unidade é dinâmico, preenchendo todo o espaço disponível do widget com base nas unidades exibidas, no tamanho do widget e na escala de exibição.<br>Este campo está disponível apenas se "Digital" for selecionado no campo *Tipo de relógio*; pelo menos um tipo de unidade de informação deve ser selecionado.|
|*Configuração avançada*|Clique no rótulo *Configuração avançada* para exibir as opções de [configuração avançada](#advanced-configuration) para o relógio digital.<br>Esta seção está disponível apenas se "Digital" for selecionado no campo *Tipo de relógio*.|

[comment]: # ({/0df1e75c-009b8658})

[comment]: # ({d221b484-5e3f567f})
#### Configuração avançada

As opções de configuração avançada estão disponíveis na seção recolhível *Configuração avançada*,
e apenas para os elementos que estão selecionados no campo *Mostrar* (veja acima).

Além disso, a configuração avançada permite alterar a cor de fundo
de todo o widget.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/clock_advanced.png){width=600}

|   |   |
|--|--------|
|*Cor de fundo* |Selecione a cor de fundo no seletor de cores.<br>`D` significa cor padrão (depende do tema do frontend). Para retornar ao valor padrão, clique no botão *Usar padrão* no seletor de cores. |
|_**Data**_ ||
|*Negrito* |Marque a caixa de seleção para exibir a data em negrito. |
|*Cor* |Selecione a cor da data no seletor de cores.<br>`D` significa cor padrão (depende do tema do frontend). Para retornar ao valor padrão, clique no botão *Usar padrão* no seletor de cores. |
|_**Hora**_ ||
|*Negrito* |Marque a caixa de seleção para exibir a hora em negrito. |
|*Cor* |Selecione a cor da hora no seletor de cores.<br>`D` significa cor padrão (depende do tema do frontend). Para retornar ao valor padrão, clique no botão *Usar padrão* no seletor de cores. |
|*Segundos* |Marque a caixa de seleção para exibir os segundos. Caso contrário, apenas horas e minutos serão exibidos.|
|*Formato* |Selecione para exibir a hora em formato de 24 horas ou 12 horas. |
|_**Fuso horário**_ ||
|*Negrito* |Marque a caixa de seleção para exibir o fuso horário em negrito. |
|*Cor* |Selecione a cor do fuso horário no seletor de cores.<br>`D` significa cor padrão (depende do tema do frontend). Para retornar ao valor padrão, clique no botão *Usar padrão* no seletor de cores. |
|*Fuso horário*|Selecione o fuso horário.|
|*Formato* |Selecione para exibir o fuso horário em formato curto (por exemplo, `New York`) ou formato completo (por exemplo, `(UTC-04:00) America/New York`). |

[comment]: # ({/d221b484-5e3f567f})
