[comment]: # ({69d2274b-26ee4daf})
# 22 Novidades do Zabbix 7.0.17

[comment]: # ({/69d2274b-26ee4daf})

[comment]: # ({32008273-8b3f0169})
#### Suporte ao TimescaleDB 2.20

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o TimescaleDB agora é 2.20.X.

[comment]: # ({/32008273-8b3f0169})

[comment]: # ({87113c8e-1090ba37})
#### Informações de diagnóstico de pré-processamento do server/proxy

O diagnóstico de pré-processamento foi aprimorado destacando os principais IDs de item com os maiores tempos de processamento. Essas informações podem ser acessadas executando o server ou proxy do Zabbix com a opção de tempo de execução diaginfo, por exemplo, `zabbix_server -R diaginfo=preprocessing`.

[comment]: # ({/87113c8e-1090ba37})

[comment]: # ({315cf30a-ab5d60b2})
#### Ignorar o gerenciador de pré-processamento para items sem pré-processamento

Para reduzir a carga de processamento, os valores de item de items que não possuem pré-processamento nem items dependentes são adicionados diretamente ao cache de histórico ou enviados ao gerenciador LLD (consulte [Detalhes do pré-processamento](/manual/config/items/preprocessing/preprocessing_details)).
Anteriormente, todos os valores de item passavam pelo gerenciador de pré-processamento, independentemente da configuração de pré-processamento.

[comment]: # ({/315cf30a-ab5d60b2})

[comment]: # ({e063190c-55b7badf})
#### Integração do webhook GLPI atualizada

O [tipo de mídia GLPI](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/glpi/README.md?at=refs%2Fheads%2Frelease%2F7.0) agora suporta autenticação usando tokens de aplicativo.

[comment]: # ({/e063190c-55b7badf})

[comment]: # ({5a50f806-725f833a})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.17).

[comment]: # ({/5a50f806-725f833a})
