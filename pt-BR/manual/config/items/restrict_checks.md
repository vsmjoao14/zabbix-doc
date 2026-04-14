[comment]: # ({5024b934-780b1aa2})
# 12 Restringindo verificações do agent

[comment]: # ({/5024b934-780b1aa2})

[comment]: # ({40953ae4-9de656b2})
#### Visão geral

Você pode controlar quais keys de item o agent Zabbix ou agent 2 está autorizado ou proibido de usar ao executar verificações de item, comandos remotos ou scripts.

Para isso, utilize estes parâmetros de [configuração do agent](/manual/appendix/config/zabbix_agentd) para definir regras de permissão/negação:

-   `AllowKey=<pattern>`
-   `DenyKey=<pattern>`

O `<pattern>` deve conter uma única key de item e suporta curingas (`*`).
O curinga corresponde a qualquer número de quaisquer caracteres em sua posição e pode ser usado para corresponder a keys de item ou parâmetros (por exemplo, `vfs.file.*[*]`).

::: noteimportant
Para melhorar a segurança, recomenda-se usar keys de item exatas em vez de curingas.
Para mais detalhes, consulte [Protegendo regras de permissão/negação](#securing-allowdeny-rules).
:::

Ao contrário de outros parâmetros de configuração do agent, você pode especificar um número ilimitado de parâmetros `AllowKey` ou `DenyKey`.

[comment]: # ({/40953ae4-9de656b2})

[comment]: # ({6fa61f9f-3145c750})
#### Notas importantes

-   Todos os itens [`system.run`](/manual/config/items/itemtypes/zabbix_agent/#system.run) estão desabilitados por padrão (mesmo quando `DenyKey` está vazio), como se `DenyKey=system.run[*]` estivesse definido como a [última regra](#allowdeny-rule-order).
    Por causa disso, você pode permitir itens `system.run` específicos sem negar explicitamente outros itens `system.run`.

-   Um item especificado em `AllowKey` também deve ser especificado em `DenyKey` (exceto para itens `system.run`); caso contrário, o agent Zabbix **não iniciará**.

-   Se possível, use `AllowKey` para permitir apenas os itens necessários e negar todo o resto.
    Algumas chaves podem ser abusadas para ler arquivos não intencionais via path traversal (por exemplo, `vfs.file.contents["../../../../etc/passwd"]`), e novas versões do agent Zabbix podem introduzir chaves não cobertas por suas regras `DenyKey`.

-   A configuração de `AllowKey` e `DenyKey` não afeta os parâmetros do agent `HostnameItem`, `HostMetadataItem` ou `HostInterfaceItem`.

-   Itens negados tornam-se não suportados sem qualquer dica ou mensagem de erro; por exemplo:
    -   O parâmetro de linha de comando do agent Zabbix [`--print (-p)`](/manual/concepts/agent#options) não mostrará as chaves de itens negados.
    -   O parâmetro de linha de comando do agent Zabbix [`--test (-t)`](/manual/concepts/agent#options) retornará "Unsupported item key." para as chaves de itens negados.
    -   Quando o log está ativado (`LogRemoteCommands=1`), o arquivo de log do agent Zabbix não registrará [comandos remotos](/manual/config/notifications/action/operation/remote_command) negados.

[comment]: # ({/6fa61f9f-3145c750})

[comment]: # ({071aae59-66ec4bb8})
#### Ordem das regras de permitir/negar

Você pode especificar um número ilimitado de regras `AllowKey` ou `DenyKey`, embora a ordem delas seja importante.

-   As regras são avaliadas uma a uma, de cima para baixo.
-   Quando uma chave de item corresponde a uma regra, ela é permitida ou negada, e a avaliação das regras é interrompida.

Por exemplo, ao avaliar `vfs.file.contents[/etc/passwd]`, as regras são processadas da seguinte forma:

```default
AllowKey=vfs.file.contents[/tmp/app.log]    # O padrão da chave do item não corresponde, o agent prossegue para a próxima regra.
AllowKey=vfs.file.contents[/etc/passwd]     # O padrão da chave do item corresponde; o agent permite a checagem do item e interrompe a avaliação das regras.
DenyKey=vfs.file.*[*]                       # O agent ignora a regra, pois a avaliação foi interrompida.
```

A seguinte ordem de regras irá negar a checagem do item:

```default
DenyKey=vfs.file.*[*]                       # O padrão da chave do item corresponde; o agent nega a checagem do item e interrompe a avaliação das regras.
AllowKey=vfs.file.contents[/etc/passwd]     # O agent ignora a regra, pois a avaliação foi interrompida.
AllowKey=vfs.file.contents[/tmp/app.log]    # O agent ignora a regra, pois a avaliação foi interrompida.
```

[comment]: # ({/071aae59-66ec4bb8})

[comment]: # ({cb10c569-253ad144})
#### Exemplos

Os exemplos a seguir mostram padrões comuns de configuração para `AllowKey` e `DenyKey`.

[comment]: # ({/cb10c569-253ad144})

[comment]: # ({0fd42e58-19895d10})
##### Permitindo verificações e comandos específicos

Permitir apenas duas verificações de item [`vfs.file`](/manual/config/items/itemtypes/zabbix_agent#vfs.file.cksum) e dois comandos [`system.run`](/manual/config/items/itemtypes/zabbix_agent#system.run):

```default
AllowKey=vfs.file.contents[/tmp/app.log]
AllowKey=vfs.file.size[/tmp/app.log]
AllowKey=system.run[/usr/bin/uptime]
AllowKey=system.run[/usr/bin/df -h /]
DenyKey=vfs.file.*[*]
```

::: noteclassic
Definir `DenyKey=system.run[*]` é desnecessário, pois todos os outros comandos `system.run` são negados por padrão.
:::

[comment]: # ({/0fd42e58-19895d10})

[comment]: # ({b0df3494-3cc5f239})
##### Permitindo scripts

Permita que o agent Zabbix execute scripts em hosts por todos os métodos disponíveis:

-   [Scripts globais](/manual/web_interface/frontend_sections/alerts/scripts) que podem ser executados no frontend ou via API (este método sempre usa a chave `system.run[myscript.sh]`)
-   Comandos remotos de [operações de ação](/manual/config/notifications/action/operation#operation-details) (este método sempre usa a chave `system.run[myscript.sh,nowait]`)
-   Itens do agent Zabbix [`system.run`](/manual/config/items/itemtypes/zabbix_agent#system.run) com o script, por exemplo:
    -   `system.run[myscript.sh]`
    -   `system.run[myscript.sh,wait]`
    -   `system.run[myscript.sh,nowait]`

```default
AllowKey=system.run[myscript.sh,*]
```

Para controlar o parâmetro `wait`/`nowait`, você deve definir uma regra diferente.
Por exemplo, você pode permitir apenas itens `system.run[myscript.sh,wait]`, excluindo assim outros métodos:

```default
AllowKey=system.run[myscript.sh,wait]
```

[comment]: # ({/b0df3494-3cc5f239})

[comment]: # ({abfd7422-1965a7d7})
##### Protegendo regras allow/deny

Este exemplo mostra como proteger regras `AllowKey` ou `DenyKey` excessivamente permissivas.

Considere as seguintes regras:

```default
AllowKey=system.run["C:\Program^ Files\Zabbix^ Agent^ 2\scripts\test.bat*"]
DenyKey=vfs.file.*
DenyKey=system.cpu.load[*]
```

::: noteclassic
No Windows, você deve escapar os espaços no caminho usando um acento circunflexo (`^`).
:::

Essas regras contêm um curinga (`*`), que pode ser mal utilizado:

-   O script `test.bat` pode ser executado com quaisquer argumentos, incluindo argumentos não intencionais.
-   O padrão `vfs.file.*` corresponde apenas a chaves de item sem parâmetros; no entanto, todos os itens [`vfs.file`](/manual/config/items/itemtypes/zabbix_agent#vfs.file.cksum) requerem parâmetros.
-   O padrão `system.cpu.load[*]` corresponde apenas a chaves de item com parâmetros; no entanto, os itens [`system.cpu.load`](/manual/config/items/itemtypes/zabbix_agent#system.cpu.load) não requerem parâmetros.

Para proteger essas regras, permita explicitamente a execução de `test.bat` apenas com argumentos específicos e negue padrões corretos de chaves de item; por exemplo:

```default
AllowKey=system.run["C:\Program^ Files\Zabbix^ Agent^ 2\scripts\test.bat status"]
AllowKey=system.run["C:\Program^ Files\Zabbix^ Agent^ 2\scripts\test.bat version"]
DenyKey=vfs.file.*[*]
DenyKey=system.cpu.load
DenyKey=system.cpu.load[*]
```

Você pode testar as regras executando os seguintes comandos, que retornarão `ZBX_NOTSUPPORTED`.

```bash
cd "C:\Program Files\Zabbix Agent 2"
zabbix_agent2.exe -t system.run["C:\Program^ Files\Zabbix^ Agent^ 2\scripts\test.bat debug"]
zabbix_agent2.exe -t vfs.file.size["C:\ProgramData\MyApp\config.ini"]
zabbix_agent2.exe -t vfs.file.contents["C:\Windows\System32\drivers\etc\hosts"]
zabbix_agent2.exe -t system.cpu.load
zabbix_agent2.exe -t system.cpu.load[all,avg1]
```

[comment]: # ({/abfd7422-1965a7d7})

[comment]: # ({23f78b84-16bccaff})
##### Exemplos de padrões

A tabela a seguir mostra como os padrões de chave de item são correspondidos:

-   Uma chave corresponde ao padrão apenas se atender a **todas** as condições na coluna *Corresponde*.
-   Os parâmetros devem estar totalmente entre colchetes (por exemplo, `vfs.file.contents[*` e `vfs.file.contents*utf8]` são padrões inválidos).

|Padrão|Corresponde|Exemplos|
|--|----|----|
|`*`|Qualquer chave com ou sem parâmetros| |
|`vfs.file.*`|A chave começa com `vfs.file.`<br>Sem parâmetros|Corresponde:<br>`vfs.file.size`<br>`vfs.file.contents`<br><br>Não corresponde:<br>`vfs.file.contents[]`<br>`vfs.file.size[/var/log/app.log]`|
|`vfs.*.contents`|A chave começa com `vfs.`<br>A chave termina com `.contents`<br>Sem parâmetros|Corresponde: <br>`vfs..contents`<br>`vfs.mount.point.file.contents`<br><br>Não corresponde:<br>`vfs.contents`<br>`vfs.file.contents[]`|
|`vfs.file.*[*]`|A chave começa com `vfs.file.`<br>Qualquer parâmetro ou vazio|Corresponde<br>`vfs.file.get.custom[]`<br>`vfs.file.size[/var/log/app.log, utf8]`<br><br>Não corresponde:<br>`vfs.file.get.custom`|
|`vfs.file.contents`|A chave é `vfs.file.contents`<br>Sem parâmetros|Corresponde:<br>`vfs.file.contents`<br><br>Não corresponde:<br>`vfs.file.contents[/etc/passwd]`|
|`vfs.file.contents[]`|A chave é `vfs.file.contents[]`<br>Parâmetros vazios|Corresponde:<br>`vfs.file.contents[]`<br><br>Não corresponde:<br>`vfs.file.contents`|
|`vfs.file.contents[*]`|A chave é `vfs.file.contents`<br>Qualquer parâmetro ou vazio|Corresponde:<br>`vfs.file.contents[/path/to/file]`<br><br>Não corresponde:<br>`vfs.file.contents`|
|`vfs.file.contents[/etc/passwd,*]`|A chave é `vfs.file.contents`<br>O primeiro parâmetro é `/etc/passwd`<br>Qualquer segundo parâmetro ou vazio|Corresponde:<br>`vfs.file.contents[/etc/passwd,]`<br>`vfs.file.contents[/etc/passwd,utf8]`<br><br>Não corresponde:<br>`vfs.file.contents[]`<br>`vfs.file.contents[/etc/passwd]`|
|`vfs.file.contents[*passwd*]`|A chave é `vfs.file.contents`<br>O primeiro parâmetro inclui `passwd`<br>Sem segundo parâmetro|Corresponde:<br>`vfs.file.contents[/etc/passwd]`<br><br>Não corresponde:<br>`vfs.file.contents[/etc/passwd,]`<br>`vfs.file.contents[/etc/passwd,utf8]`|
|`vfs.file.contents[*passwd*,*]`|A chave é `vfs.file.contents`<br>O primeiro parâmetro inclui `passwd`<br>Qualquer segundo parâmetro ou vazio|Corresponde:<br>`vfs.file.contents[/etc/passwd,]`<br>`vfs.file.contents[/etc/passwd,utf8]`<br><br>Não corresponde:<br>`vfs.file.contents[/etc/passwd]`<br>`vfs.file.contents[/tmp/test]`|
|`vfs.file.contents[/etc/passwd,utf8]`|A chave é `vfs.file.contents`<br>O primeiro parâmetro é `/etc/passwd`<br>O segundo parâmetro é `utf8`|Corresponde:<br>`vfs.file.contents[/etc/passwd,utf8]`<br><br>Não corresponde:<br>`vfs.file.contents[/etc/passwd,]`<br>`vfs.file.contents[/etc/passwd,utf16]`|

[comment]: # ({/23f78b84-16bccaff})
