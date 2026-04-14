[comment]: # ({5e1e3ceb-e03ef403})
# 19 Novidades no Zabbix 7.0.14

[comment]: # ({/5e1e3ceb-e03ef403})

[comment]: # ({d356ad7d-f5a3f2f9})
#### SNMP walk e get com tentativas aumentadas

[SNMP agent](/manual/config/items/itemtypes/snmp) `walk` e `get` agora fazem até 5 tentativas (em vez de 1) para recuperar todos os valores se as tentativas anteriores expirarem ou falharem.
Cada tentativa redefine o tempo limite e retoma a partir da última solicitação bem-sucedida, melhorando a confiabilidade dos dados em caso de perda de pacotes ou respostas atrasadas durante a coleta de dados SNMP.

Considere definir um tempo limite baixo no formulário de [configuração do item](/manual/config/items/item#configuration) para evitar longos atrasos se o dispositivo estiver inacessível (por exemplo, um tempo limite de 3 segundos pode resultar em um tempo de espera de 15 segundos).

[comment]: # ({/d356ad7d-f5a3f2f9})

[comment]: # ({4cb4dedf-9e703ee5})
#### Informações de diagnóstico de pré-processamento do server/proxy

Seções de principais items classificadas pelo número e tamanho do valor recebido foram adicionadas à seção de pré-processamento das informações de diagnóstico em tempo de execução do server/proxy (acessadas executando o comando de tempo de execução `diaginfo`).

[comment]: # ({/4cb4dedf-9e703ee5})

[comment]: # ({2c6ac456-8b3f0169})
#### Integrações de Webhook atualizadas

Os seguintes webhooks prontos para uso foram atualizados, com alterações refletidas na documentação:

-   [OTRS CE](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/otrs_ce/README.md?at=refs%2Fheads%2Frelease%2F7.0) - parâmetro de tipo de ticket e arquivo de serviço web ausente adicionados.
-   [Telegram](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/telegram/README.md?at=refs%2Fheads%2Frelease%2F7.0) - suporte para tópicos de supergrupo adicionado.

[comment]: # ({/2c6ac456-8b3f0169})

[comment]: # ({dc64ec0b-4211896c})
#### Plugin do Oracle Database para o Zabbix agent 2 atualizado

O [plugin do Oracle Database](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/oracle?at=refs%2Fheads%2Frelease%2F7.0) para o Zabbix agent 2 agora suporta tanto o nome do container quanto o ID do container no parâmetro `conname` da chave `oracle.ts.stats`.

[comment]: # ({/dc64ec0b-4211896c})

[comment]: # ({bbad155c-d1b0fd3a})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.14).

[comment]: # ({/bbad155c-d1b0fd3a})

[comment]: # ({15241645-80a99c1d})
## Widgets

[comment]: # ({/15241645-80a99c1d})

[comment]: # ({856170c0-1d09b783})
#### Tamanho dinâmico da unidade no widget Clock

O tamanho da unidade de informação do relógio digital (data, hora, fuso horário) do widget [Clock](/manual/web_interface/frontend_sections/dashboards/widgets/clock) agora se ajusta dinamicamente para preencher todo o espaço disponível com base nas unidades exibidas, no tamanho do widget e na escala de exibição.
Os parâmetros de configuração para definir o tamanho da unidade foram removidos.

[comment]: # ({/856170c0-1d09b783})
