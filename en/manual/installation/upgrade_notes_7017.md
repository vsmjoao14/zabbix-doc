[comment]: # ({88ee58d6-d4bbb0ef})
# 28 Upgrade notes for 7.0.17

[comment]: # ({/88ee58d6-d4bbb0ef})

[comment]: # ({8b1b72cc-e0a0f8af})
#### Agent 2 runtime control output stream

Zabbix agent 2 [runtime control](/manual/concepts/agent2#runtime-control) commands (`zabbix_agent2 -R <option>`) now write output to `stdout` (standard output) instead of `stderr` (standard error).
Please update any scripts that rely on previous behavior.

[comment]: # ({/8b1b72cc-e0a0f8af})
