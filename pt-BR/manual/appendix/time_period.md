[comment]: # ({562dc936-e723903a})
# 8 Sintaxe do período de tempo

[comment]: # ({/562dc936-e723903a})

[comment]: # ({3d8a1e1c-c717cede})
#### Visão geral

Para definir um período de tempo, o seguinte formato deve ser usado:

    d-d,hh:mm-hh:mm

onde os símbolos significam o seguinte:

|Símbolo|Descrição|
|------|-----------|
|*d*|Dia da semana: 1 - Segunda-feira, 2 - Terça-feira, ..., 7 - Domingo|
|*hh*|Horas: 00-24|
|*mm*|Minutos: 00-59|

Você pode especificar mais de um período de tempo usando um ponto e vírgula (;) como separador:

    d-d,hh:mm-hh:mm;d-d,hh:mm-hh:mm...

Deixar o período de tempo vazio equivale a 1-7,00:00-24:00, que é o valor padrão.

::: noteimportant
O limite superior de um período de tempo não está incluído.
Assim, se você especificar 09:00-18:00, o último segundo incluído no período de tempo é 17:59:59.
:::

[comment]: # ({/3d8a1e1c-c717cede})

[comment]: # ({a352b97d-a352b97d})
#### - Descrição

|Símbolo|Descrição|
|--------|-----------|
|**d**|Dia da semana: 1 - Segunda, 2 - Terça ,... , 7 - Domingo|
|**hh**|Horas: 00-24|
|**mm**|Minutos: 00-59|

#### - Padrão

Deixar um período de tempo vazio é o mesmo que definir
`01-07,00:00-24:00`, que é o valor padrão.

::: noteimportant
O limite de um período de tempo não é incluído.
Assim, se você definir `09:00-18:00` o último momento considerado no
período de tempo será `17:59:59`. É assim que é tratado desde o Zabbix
1.8.7, e sempre foi tradado desta forma nos [horários de
trabalho](/pt/manual/web_interface/frontend_sections/administration/general#working_time).
:::

#### - Exemplos

Horário de trabalho. Segunda - Sexta das 9:00 às 18:00:

    1-5,09:00-18:00

Horário de trabalho com final de semana. Segunda - Sexta das 9:00 às
18:00 e sábados e domingos das 10:00 às 16:00:

    1-5,09:00-18:00;6-7,10:00-16:00

[comment]: # ({/a352b97d-a352b97d})
