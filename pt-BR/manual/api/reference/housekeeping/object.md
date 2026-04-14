[comment]: # aside: 1

[comment]: # ({55550cfd-1a412580})
# Objeto de limpeza

Os seguintes objetos estão diretamente relacionados à API `housekeeping`.

[comment]: # ({/55550cfd-1a412580})

[comment]: # ({e215e7f0-9d9d905d})
### Housekeeping

O objeto de configurações possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hk\_events\_mode|integer|Habilitar housekeeping interno para eventos e alertas.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|hk\_events\_trigger|string|Período de armazenamento dos dados de trigger. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 365d.|
|hk\_events\_service|string|Período de armazenamento dos dados de serviço. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 1d.|
|hk\_events\_internal|string|Período de armazenamento dos dados internos. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 1d.|
|hk\_events\_discovery|string|Período de armazenamento dos dados de descoberta de rede. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 1d.|
|hk\_events\_autoreg|string|Período de armazenamento dos dados de auto-registro. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 1d.|
|hk\_services\_mode|integer|Habilitar housekeeping interno para serviços.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|hk\_services|string|Período de armazenamento dos dados de serviços. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 365d.|
|hk\_audit\_mode|integer|Habilitar housekeeping interno para auditoria.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|hk\_audit|string|Período de armazenamento dos dados de auditoria. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 31d.|
|hk\_sessions\_mode|integer|Habilitar housekeeping interno para sessões.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|hk\_sessions|string|Período de armazenamento dos dados de sessões. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 365d.|
|hk\_history\_mode|integer|Habilitar housekeeping interno para histórico.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|hk\_history\_global|integer|Sobrescrever o período de histórico do item.<br><br>Valores possíveis:<br>0 - Não sobrescrever;<br>1 - *(padrão)* Sobrescrever.|
|hk\_history|string|Período de armazenamento dos dados de histórico. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 31d.|
|hk\_trends\_mode|integer|Habilitar housekeeping interno para tendências.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|hk\_trends\_global|integer|Sobrescrever o período de tendências do item.<br><br>Valores possíveis:<br>0 - Não sobrescrever;<br>1 - *(padrão)* Sobrescrever.|
|hk\_trends|string|Período de armazenamento dos dados de tendências. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 365d.|
|db\_extension|string|Flag de configuração de extensão do banco de dados. Se esta flag estiver definida como "timescaledb", o server altera seu comportamento para housekeeping e exclusão de item.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|compression\_availability|integer|Se a compactação de dados é suportada pelo banco de dados (ou sua extensão).<br><br>Valores possíveis:<br>0 - Indisponível;<br>1 - Disponível.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|compression\_status|integer|Habilitar a compactação do TimescaleDB para histórico e tendências.<br><br>Valores possíveis:<br>0 - *(padrão)* Desligado;<br>1 - Ligado.|
|compress\_older|string|Compactar registros de histórico e tendências mais antigos que o período especificado. Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 7d.|

[comment]: # ({/e215e7f0-9d9d905d})
