[comment]: # ({5b8827ad-d25f4c9e})
# 10 Compatibilidade de versões

[comment]: # ({/5b8827ad-d25f4c9e})

[comment]: # ({ad3f48ef-eefa9a73})
#### Agents suportados

Para ser compatível com o Zabbix 7.0, o agent do Zabbix não deve ser mais antigo que
a versão 1.4 e não deve ser mais novo que 7.0.

Pode ser necessário revisar a configuração de agents mais antigos, pois alguns
parâmetros foram alterados, por exemplo, parâmetros relacionados ao
[log](https://www.zabbix.com/documentation/3.0/manual/installation/upgrade_notes_300#changes_in_configuration_parameters_related_to_logging)
para versões anteriores à 3.0.

Para aproveitar ao máximo as funcionalidades mais recentes, métricas, desempenho aprimorado e
redução do uso de memória, utilize o agent mais recente suportado.

**Notas para Windows XP**

-   No Windows XP 32 bits, não utilize agents do Zabbix mais recentes que 6.0.x;
-   No Windows XP/Server 2003, não utilize templates de agent mais recentes que o Zabbix 4.0.x. Os templates mais recentes
usam contadores de desempenho em inglês, que só são suportados a partir do Windows Vista/Server 2008.

[comment]: # ({/ad3f48ef-eefa9a73})

[comment]: # ({e140f238-1a5df00a})
#### Agentes 2 suportados

Agentes Zabbix 2 mais antigos da versão 4.4 em diante são compatíveis com o Zabbix 7.0; o agent 2 do Zabbix não deve ser mais recente que a versão 7.0.

Observe que, ao usar as versões 4.4 e 5.0 do agent 2 do Zabbix, o intervalo padrão de 10 minutos é usado para atualizar os items não suportados.

Para aproveitar ao máximo as funcionalidades mais recentes, métricas, desempenho aprimorado e menor uso de memória, use o agent 2 mais recente suportado.

[comment]: # ({/e140f238-1a5df00a})

[comment]: # ({b81fb751-5be689b0})
#### Proxies Zabbix suportados

Para total compatibilidade com o Zabbix 7.0, os proxies devem corresponder à versão principal do server.
Apenas proxies Zabbix 7.0.x são totalmente compatíveis com um server Zabbix 7.0.x.

Proxies desatualizados são parcialmente suportados: eles ainda podem coletar dados e executar scripts, mas não podem receber atualizações de configuração, como novos items.

[comment]: # ({/b81fb751-5be689b0})

[comment]: # ({602cba0f-78c6278a})
Em relação ao Zabbix server, os proxies podem ser:

-   *Atual* (proxy e server possuem a mesma versão principal);
-   *Desatualizado* (a versão do proxy é mais antiga que a do server, mas é parcialmente suportada);
-   *Não suportado* (a versão do proxy é mais antiga que a versão LTS anterior do server *ou* a versão do proxy é mais recente que a versão principal do server).

Exemplos:

|Versão do server|*Versão atual* do proxy|*Versão desatualizada* do proxy|*Versão não suportada* do proxy|
|----------------|-----------------------|-------------------------------|-------------------------------|
|6.4|6.4|6.0, 6.2|Anterior a 6.0; posterior a 6.4|
|7.0|7.0|6.0, 6.2, 6.4|Anterior a 6.0; posterior a 7.0|
|7.2|7.2|7.0|Anterior a 7.0; posterior a 7.2|

[comment]: # ({/602cba0f-78c6278a})

[comment]: # ({d21568c4-9f9fce98})
Funcionalidade suportada por proxies:

|Versão do proxy|Atualização de dados|[Atualização de configuração](/manual/distributed_monitoring/proxies/sync#incremental-update)|Tarefas|
|--|--|--|----|
|*Atual*|Sim|Sim|Sim|
|*Desatualizado*|Sim|Não|[Comandos remotos](/manual/config/notifications/action/operation/remote_command) (por exemplo, scripts shell);<br>Verificações imediatas de valores de item (ou seja, *[Executar agora](/manual/config/items/check_now)*);<br>Nota: Testes de pré-processamento [com valor real](/manual/config/items/preprocessing/testing#testing-real-value) não são suportados.|
|*Não suportado*|Não|Não|Não|

[comment]: # ({/d21568c4-9f9fce98})

[comment]: # ({20b1eccd-f9a2762b})
Avisos sobre o uso de versões incompatíveis dos daemons do Zabbix são registrados.

[comment]: # ({/20b1eccd-f9a2762b})

[comment]: # ({8a4c7d5a-5f9e54ca})
#### Arquivos XML suportados

Arquivos XML não mais antigos que a versão 1.8 são suportados para importação no Zabbix 7.0.

::: noteimportant
No formato de exportação XML, as dependências de trigger são armazenadas apenas pelo nome. Se houver vários triggers com o mesmo nome (por exemplo, com diferentes severidades e expressões) que tenham uma dependência definida entre eles, não será possível importá-los. Essas dependências devem ser removidas manualmente do arquivo XML e adicionadas novamente após a importação.
:::

[comment]: # ({/8a4c7d5a-5f9e54ca})
