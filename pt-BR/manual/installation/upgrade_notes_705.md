[comment]: # ({e1ae4c65-192929f7})
# 16 Notas de atualização para 7.0.5

[comment]: # ({/e1ae4c65-192929f7})

[comment]: # ({b7a15027-7d198729})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-7d198729})

[comment]: # ({e69b2de0-ecd28cac})
#### Erro de restauração do banco de dados com PostgreSQL/TimescaleDB após atualização da versão 7.0.0-7.0.4

Usar o [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) para restaurar um backup do PostgreSQL ou TimescaleDB criado no Zabbix 7.0.0-7.0.4 resultará em um erro de função `base36_decode` ausente, fazendo com que a restauração falhe.
Esse erro ocorre ao restaurar um backup criado com [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

Veja [problemas conhecidos](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) para detalhes sobre como corrigir esse problema manualmente **antes** de criar o backup.

Se você ainda não atualizou para o Zabbix 7.0.0, observe que não deve haver tais problemas para atualizações de versões do Zabbix anteriores à 7.0 para a 7.0.5.
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-ecd28cac})

[comment]: # ({d336b73c-620dff4b})
## Outros

[comment]: # ({/d336b73c-620dff4b})

[comment]: # ({897f5f7f-9859ffd9})
#### Suporte ao pacote Agent 2 para RHEL 6 removido

Desde o Zabbix 7.0.5, os pacotes do Zabbix agent 2 não estão mais disponíveis para [RHEL 6](https://repo.zabbix.com/zabbix/6.0/rhel/6/x86_64/) devido ao Go 1.22 (e mais recente) ser incompatível com o GCC 4.4.7 fornecido pelo RHEL 6, o que resulta em erros de compilação.
Observe, no entanto, que os [pacotes do Zabbix agent](/manual/installation/install_from_packages/rhel) ainda são suportados.

[comment]: # ({/897f5f7f-9859ffd9})

[comment]: # ({f6c5f79c-cbe7e4be})
#### Widget de histórico de item

As quebras de linha agora são observadas ao exibir um valor textual com retornos de linha no widget *[Histórico de item](/manual/web_interface/frontend_sections/dashboards/widgets/item_history)* com a opção de exibição definida como "Como está". Além disso, não foi implementada quebra de linha no caso de exibição "Como está" com layout horizontal ou layout vertical com uma coluna. Com layout vertical e mais de uma coluna, a quebra de linha é observada.

[comment]: # ({/f6c5f79c-cbe7e4be})
