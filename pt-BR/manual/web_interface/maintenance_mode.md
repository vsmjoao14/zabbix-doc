[comment]: # ({8fc97588-8fc97588})
# 5 Modo de manutenção de front-end

[comment]: # ({/8fc97588-8fc97588})

[comment]: # ({46514efb-fca7c17f})
#### Visão geral

É possível desabilitar temporariamente o frontend do Zabbix para restringir o acesso. Isso é útil para proteger o banco de dados do Zabbix contra alterações iniciadas por usuários, preservando sua integridade.

Enquanto o frontend do Zabbix estiver em modo de manutenção, você pode parar o banco de dados com segurança e realizar tarefas de manutenção.

Usuários de endereços IP definidos poderão interagir normalmente com o frontend durante o modo de manutenção.

[comment]: # ({/46514efb-fca7c17f})

[comment]: # ({6a118718-dcfd8b13})
#### Configuração

Para habilitar o modo de manutenção, abra o arquivo `maintenance.inc.php` (localizado em `/conf` do diretório de documentos HTML do Zabbix 
no servidor web) e descomente as seguintes linhas:

    // Modo de manutenção.
    define('ZBX_DENY_GUI_ACCESS', 1);

    // Array de endereços IP, que têm permissão para se conectar ao frontend (opcional).
    $ZBX_GUI_ACCESS_IP_RANGE = array('127.0.0.1');

    // Mensagem exibida na tela de aviso (opcional).
    $ZBX_GUI_ACCESS_MESSAGE = 'Estamos atualizando o banco de dados MySQL até às 15:00. Aguarde...';

[comment]: # ({/6a118718-dcfd8b13})

[comment]: # ({728cf2a7-ae331777})
::: notetip
Na maioria dos casos, o arquivo `maintenance.inc.php` está localizado em `/conf` do diretório de documentos HTML do Zabbix no servidor web.
No entanto, alguns sistemas operacionais e servidores web podem usar um local diferente.

Por exemplo, o local para:

- SUSE e RedHat é `/etc/zabbix/web/maintenance.inc.php`.
- Sistemas baseados em Debian é `/usr/share/zabbix/conf/`.

Veja também [Copiando arquivos PHP](/manual/installation/install#copying-php-files).
:::

| Parâmetro | Detalhes |
|--|--------|
| **ZBX\_DENY\_GUI\_ACCESS** | Se definido com qualquer valor, o modo de manutenção será ativado. <br>Para desativar o modo de manutenção, comente ou exclua. |
| **ZBX\_GUI\_ACCESS\_IP\_RANGE** | Array de endereços IP que têm permissão para se conectar ao frontend (opcional).<br>Por exemplo:<br>`array('192.168.1.1', '192.168.1.2')` |
| **ZBX\_GUI\_ACCESS\_MESSAGE** | Uma mensagem para informar os usuários sobre a manutenção (opcional). <br>Se não for definida, a mensagem padrão *'Zabbix está em manutenção'* será usada. |

[comment]: # ({/728cf2a7-ae331777})

[comment]: # ({ca8463c2-987fdc44})
#### Exibição

Os usuários verão a seguinte tela ao tentar acessar o frontend do Zabbix enquanto estiver no modo de manutenção. A tela é atualizada a cada 30 segundos para retornar ao estado normal sem intervenção do usuário quando a manutenção terminar.

![](../../../assets/en/manual/web_interface/frontend_maintenance.png)

Os endereços IP definidos em *ZBX\_GUI\_ACCESS\_IP\_RANGE* poderão acessar o frontend normalmente.

[comment]: # ({/ca8463c2-987fdc44})
