[comment]: # ({1359fe15-1359fe15})
# configuration.import

[comment]: # ({/1359fe15-1359fe15})

[comment]: # ({347dffb3-fe885a4a})
### Descrição

`boolean configuration.import(object parameters)`

Este método permite importar dados de configuração a partir de uma string serializada.

::: noteclassic
Este método está disponível para usuários de qualquer tipo.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/347dffb3-fe885a4a})

[comment]: # ({2870849b-147fd272})
### Parâmetros

`(object)` Parâmetros contendo os dados a serem importados e regras de como os dados devem ser tratados.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|format|string|Formato da string serializada.<br><br>Valores possíveis:<br>`yaml` - YAML;<br>`xml` - XML;<br>`json` - JSON.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|source|string|String serializada contendo os dados de configuração.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|rules|object|Regras sobre como novos objetos e objetos existentes devem ser importados.<br><br>Usuários do tipo *Admin* podem importar apenas aqueles objetos para os quais possuem permissão de *leitura-escrita* ([permissão](/manual/api/reference/usergroup/object#permission)), bem como mapas. Por exemplo, um host e suas entidades (items, triggers, gráficos, etc.) só podem ser importados se o grupo de usuários do usuário tiver permissão para o grupo de hosts ao qual o host importado pertencerá. Imagens e tipos de mídia não podem ser importados por usuários do tipo *Admin*.<br><br>O parâmetro `rules` é descrito em detalhes na tabela abaixo.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

::: noteimportant
Se nenhuma regra for fornecida, a configuração não será atualizada.
:::

O objeto `rules` suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|discoveryRules|object|Regras sobre como importar regras LLD.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novas regras LLD serão criadas; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, regras LLD existentes serão atualizadas; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, regras LLD não presentes nos dados importados serão excluídas do banco de dados; padrão: `false`.|
|graphs|object|Regras sobre como importar gráficos.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos gráficos serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, gráficos existentes serão atualizados; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, gráficos não presentes nos dados importados serão excluídos do banco de dados; padrão: `false`.|
|host_groups|object|Regras sobre como importar grupos de hosts.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos grupos de hosts serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, grupos de hosts existentes serão atualizados; padrão: `false`.|
|template_groups|object|Regras sobre como importar grupos de templates.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos grupos de templates serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, grupos de templates existentes serão atualizados; padrão: `false`.|
|hosts|object|Regras sobre como importar hosts.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos hosts serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, hosts existentes serão atualizados; padrão: `false`.|
|httptests|object|Regras sobre como importar cenários web.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos cenários web serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, cenários web existentes serão atualizados; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, cenários web não presentes nos dados importados serão excluídos do banco de dados; padrão: `false`.|
|images|object|Regras sobre como importar imagens.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novas imagens serão criadas; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, imagens existentes serão atualizadas; padrão: `false`.|
|items|object|Regras sobre como importar items.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos items serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, items existentes serão atualizados; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, items não presentes nos dados importados serão excluídos do banco de dados; padrão: `false`.|
|maps|object|Regras sobre como importar mapas.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos mapas serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, mapas existentes serão atualizados; padrão: `false`.|
|mediaTypes|object|Regras sobre como importar tipos de mídia.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos tipos de mídia serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, tipos de mídia existentes serão atualizados; padrão: `false`.|
|templateLinkage|object|Regras sobre como importar links de template.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, templates que não estão vinculados ao host ou template sendo importado, mas estão presentes nos dados importados, serão vinculados; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, templates que estão vinculados ao host ou template sendo importado, mas não estão presentes nos dados importados, serão desvinculados sem remover entidades (items, triggers, etc.) herdadas dos templates desvinculados; padrão: `false`.|
|templates|object|Regras sobre como importar templates.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos templates serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, templates existentes serão atualizados; padrão: `false`.|
|templateDashboards|object|Regras sobre como importar dashboards de template.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos dashboards de template serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, dashboards de template existentes serão atualizados; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, dashboards de template não presentes nos dados importados serão excluídos do banco de dados; padrão: `false`.|
|triggers|object|Regras sobre como importar triggers.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos triggers serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, triggers existentes serão atualizados; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, triggers não presentes nos dados importados serão excluídos do banco de dados; padrão: `false`.|
|valueMaps|object|Regras sobre como importar mapas de valor de host ou template.<br><br>Parâmetros suportados:<br>`createMissing` - `(boolean)` se definido como `true`, novos mapas de valor serão criados; padrão: `false`;<br>`updateExisting` - `(boolean)` se definido como `true`, mapas de valor existentes serão atualizados; padrão: `false`;<br>`deleteMissing` - `(boolean)` se definido como `true`, mapas de valor não presentes nos dados importados serão excluídos do banco de dados; padrão: `false`.|

[comment]: # ({/2870849b-147fd272})

[comment]: # ({08d02880-08d02880})
### Valores de retorno

`(boolean)` Retorna `true` se a importação foi bem sucedida.

[comment]: # ({/08d02880-08d02880})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({cd128153-0801380e})
#### Importando um template

Importa a configuração do template contida na string XML.
Se algum item ou trigger na string XML estiver ausente, ele será excluído do banco de dados e todo o restante permanecerá inalterado.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "configuration.import",
    "params": {
        "format": "xml",
        "rules": {
            "templates": {
                "createMissing": true,
                "updateExisting": true
            },
            "items": {
                "createMissing": true,
                "updateExisting": true,
                "deleteMissing": true
            },
            "triggers": {
                "createMissing": true,
                "updateExisting": true,
                "deleteMissing": true
            },
            "valueMaps": {
                "createMissing": true,
                "updateExisting": false
            }
        },
        "source": "<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n<zabbix_export><version>7.0</version><template_groups><template_group><uuid>7df96b18c230490a9a0a9e2307226338</uuid><name>Templates</name></template_group></template_groups><templates><template><uuid>5aef0444a82a4d8cb7a95dc4c0c85330</uuid><template>New template</template><name>New template</name><groups><group><name>Templates</name></group></groups><items><item><uuid>7f1e6f1e48aa4a128e5b6a958a5d11c3</uuid><name>Zabbix agent ping</name><key>agent.ping</key></item><item><uuid>77ba228662be4570830aa3c503fcdc03</uuid><name>Apache server uptime</name><type>DEPENDENT</type><key>apache.server.uptime</key><delay>0</delay><trends>0</trends><value_type>TEXT</value_type><preprocessing><step><type>REGEX</type><parameters><parameter>&lt;dt&gt;Server uptime: (.*)&lt;\/dt&gt;</parameter><parameter>\\1</parameter></parameters></step></preprocessing><master_item><key>web.page.get[127.0.0.1/server-status]</key></master_item></item><item><uuid>6805d4c39a624a8bab2cc8ab63df1ab3</uuid><name>CPU load</name><key>system.cpu.load</key><value_type>FLOAT</value_type><triggers><trigger><uuid>ab4c2526c2bc42e48a633082255ebcb3</uuid><expression>avg(/New template/system.cpu.load,3m)&gt;2</expression><name>CPU load too high on {HOST.HOST} for 3 minutes</name><priority>WARNING</priority></trigger></triggers></item><item><uuid>590efe5731254f089265c76ff9320726</uuid><name>Apache server status</name><key>web.page.get[127.0.0.1/server-status]</key><trends>0</trends><value_type>TEXT</value_type></item></items><valuemaps><valuemap><uuid>8fd5814c45d44a00a15ac6eaae1f3946</uuid><name>Zabbix agent ping</name><mappings><mapping><value>1</value><newvalue>Available</newvalue></mapping><mapping><value>0</value><newvalue>Not available</newvalue></mapping></mappings></valuemap></valuemaps></template></templates></zabbix_export>\n"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": true,
    "id": 1
}
```

[comment]: # ({/cd128153-0801380e})

[comment]: # ({b6dce61f-c5744b74})
### Fonte

CConfiguration::import() em *ui/include/classes/api/services/CConfiguration.php*.

[comment]: # ({/b6dce61f-c5744b74})
