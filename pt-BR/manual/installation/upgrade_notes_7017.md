[comment]: # ({88ee58d6-d4bbb0ef})
# 28 Notas de atualização para 7.0.17

[comment]: # ({/88ee58d6-d4bbb0ef})

[comment]: # ({8b1b72cc-e0a0f8af})
#### Saída de controle de tempo de execução do Agent 2

Os comandos de [controle de tempo de execução](/manual/concepts/agent2#runtime-control) do Zabbix agent 2 (`zabbix_agent2 -R <option>`) agora escrevem a saída em `stdout` (saída padrão) em vez de `stderr` (erro padrão).
Atualize quaisquer scripts que dependam do comportamento anterior.

[comment]: # ({/8b1b72cc-e0a0f8af})
