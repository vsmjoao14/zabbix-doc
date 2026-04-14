[comment]: # aside: 1

[comment]: # ({66e4c1be-c9539601})
# Objeto de manutenção

Os seguintes objetos estão diretamente relacionados à API `maintenance`.

[comment]: # ({/66e4c1be-c9539601})

[comment]: # ({e31fd204-6c1a70bc})
### Manutenção

O objeto de manutenção possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|maintenanceid|ID|ID da manutenção.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome da manutenção.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|active\_since|timestamp|Hora em que a manutenção se torna ativa (inclusiva).<br><br>O valor fornecido será arredondado para baixo para minutos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|active\_till|timestamp|Hora em que a manutenção deixa de estar ativa (exclusiva).<br><br>O valor fornecido será arredondado para baixo para minutos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|description|string|Descrição da manutenção.|
|maintenance\_type|integer|Tipo de manutenção.<br><br>Valores possíveis:<br>0 - *(padrão)* com coleta de dados;<br>1 - sem coleta de dados.|
|tags\_evaltype|integer|[Método de avaliação](/manual/maintenance#configuration) de tags de problema.<br><br>Valores possíveis:<br>0 - *(padrão)* E/Ou;<br>2 - Ou.|

[comment]: # ({/e31fd204-6c1a70bc})

[comment]: # ({b0bb932e-506f52aa})
### Período de tempo

O objeto de período de tempo é usado para definir períodos em que a manutenção deve entrar em vigor.
Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|period|integer|Duração do período de manutenção em segundos.<br><br>O valor fornecido será arredondado para baixo para minutos.<br><br>Valores possíveis: 300 - 86399940.<br><br>Padrão: 3600.|
|timeperiod\_type|integer|Tipo de período de tempo.<br><br>Valores possíveis:<br>0 - *(padrão)* apenas uma vez;<br>2 - diariamente;<br>3 - semanalmente;<br>4 - mensalmente.|
|start\_date|timestamp|Data em que o período de manutenção deve entrar em vigor.<br>O valor fornecido será arredondado para baixo para minutos.<br><br>Padrão: data atual.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `timeperiod_type` for definido como "apenas uma vez"|
|start\_time|integer|Hora do dia em que a manutenção começa em segundos.<br>O valor fornecido será arredondado para baixo para minutos.<br><br>Padrão: 0.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `timeperiod_type` for definido como "diariamente", "semanalmente" ou "mensalmente"|
|every|integer|Para períodos diários e semanais, `every` define os intervalos de dias ou semanas em que a manutenção deve entrar em vigor.<br>Valor padrão se `timeperiod_type` for definido como "diariamente" ou "semanalmente": 1.<br><br>Para períodos mensais quando `day` está definido, a propriedade `every` define o dia do mês em que a manutenção deve entrar em vigor.<br>Valor padrão se `timeperiod_type` for definido como "mensalmente" e `day` estiver definido: 1.<br><br>Para períodos mensais quando `dayofweek` está definido, a propriedade `every` define a semana do mês em que a manutenção deve entrar em vigor.<br>Valores possíveis se `timeperiod_type` for definido como "mensalmente" e `dayofweek` estiver definido:<br>1 - *(padrão)* primeira semana;<br>2 - segunda semana;<br>3 - terceira semana;<br>4 - quarta semana;<br>5 - última semana.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `timeperiod_type` for definido como "diariamente", "semanalmente" ou "mensalmente"|
|dayofweek|integer|Dias da semana em que a manutenção deve entrar em vigor.<br><br>Valores possíveis de bitmap:<br>1 - Segunda-feira;<br>2 - Terça-feira;<br>4 - Quarta-feira;<br>8 - Quinta-feira;<br>16 - Sexta-feira;<br>32 - Sábado;<br>64 - Domingo.<br><br>Este é um campo de máscara de bits; qualquer soma dos valores possíveis é aceitável (por exemplo, 21 para segunda, quarta e sexta-feira).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `timeperiod_type` for definido como "semanalmente" ou se `timeperiod_type` for definido como "mensalmente" e `day` não estiver definido|
|day|integer|Dia do mês em que a manutenção deve entrar em vigor.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `timeperiod_type` for definido como "mensalmente" e `dayofweek` não estiver definido|
|month|integer|Meses em que a manutenção deve entrar em vigor.<br><br>Valores possíveis de bitmap:<br>1 - Janeiro;<br>2 - Fevereiro;<br>4 - Março;<br>8 - Abril;<br>16 - Maio;<br>32 - Junho;<br>64 - Julho;<br>128 - Agosto;<br>256 - Setembro;<br>512 - Outubro;<br>1024 - Novembro;<br>2048 - Dezembro.<br><br>Este é um campo de máscara de bits; qualquer soma dos valores possíveis é aceitável (por exemplo, 585 para janeiro, abril, julho e outubro).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `timeperiod_type` for definido como "mensalmente"|

[comment]: # ({/b0bb932e-506f52aa})

[comment]: # ({da08e754-2913a3ae})
### Tag de problema

O objeto de tag de problema é usado para definir quais problemas devem ser suprimidos quando a manutenção entrar em vigor.
As tags só podem ser especificadas se o `maintenance_type` do [objeto Maintenance](#maintenance) estiver definido como "com coleta de dados".
Possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag do problema.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|operator|integer|[Operador](/manual/maintenance#configuration) da condição.<br><br>Valores possíveis:<br>0 - Igual;<br>2 - *(padrão)* Contém.|
|value|string|Valor da tag do problema.|

[comment]: # ({/da08e754-2913a3ae})
