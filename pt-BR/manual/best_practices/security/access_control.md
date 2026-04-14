[comment]: # ({c16c09cf-cebf8306})
# 1 Controle de acesso

[comment]: # ({/c16c09cf-cebf8306})

[comment]: # ({88806b0c-c4f0ac9a})
#### Visão geral

Esta seção contém as melhores práticas para configurar o controle de acesso de forma segura.

[comment]: # ({/88806b0c-c4f0ac9a})

[comment]: # ({2acc8f22-dc572a02})
#### Princípio do menor privilégio

As contas de usuário, em todos os momentos, devem operar com o menor número de privilégios possível.
Isso significa que as contas de usuário no frontend do Zabbix, usuários do banco de dados ou o usuário para os processos do Zabbix server/proxy/agent devem ter apenas os privilégios essenciais para executar as funções pretendidas.

::: noteimportant
Conceder privilégios extras ao usuário 'zabbix' permitirá que ele acesse arquivos de configuração e execute operações que podem comprometer a segurança da infraestrutura.
:::

Ao configurar privilégios de contas de usuário, os [tipos de usuário do frontend](/manual/config/users_and_usergroups/permissions) do Zabbix devem ser considerados.
Observe que, embora o tipo de usuário *Admin* tenha menos privilégios do que o tipo de usuário *Super Admin*, ele ainda pode gerenciar configurações e executar scripts personalizados.

::: noteclassic
Algumas informações estão disponíveis mesmo para usuários sem privilégios.
Por exemplo, enquanto *Alertas* → *Scripts* está disponível apenas para usuários *Super Admin*, os scripts também podem ser recuperados por meio da API do Zabbix.
Nesse caso, limitar as permissões de script e excluir informações confidenciais dos scripts (por exemplo, credenciais de acesso) pode ajudar a evitar a exposição de informações confidenciais disponíveis em scripts globais.
:::

[comment]: # ({/2acc8f22-dc572a02})

[comment]: # ({883c2138-1631be73})
#### Usuário seguro para o Zabbix agent

Por padrão, os processos do Zabbix server, proxy e agent (ou agent 2) compartilham um usuário `zabbix`.
Para evitar que o Zabbix agent/agent 2 (executando na mesma máquina que o server/proxy) acesse detalhes confidenciais na configuração do server/proxy (por exemplo, credenciais do banco de dados), o agent deve ser executado sob um usuário diferente:

Para o Zabbix agent:

1. Crie um [grupo e usuário](/manual/installation/install#create-user-account) seguro (por exemplo, `zabbix-agent`).
2. Defina este usuário no parâmetro [User](/manual/appendix/config/zabbix_agentd#user) do arquivo de configuração do agent.
3. [Reinicie o agent](/manual/concepts/agent#if-installed-as-package) para que as permissões sejam atribuídas ao novo usuário.

Para o Zabbix agent 2, a configuração deve ser aplicada no nível do [serviço](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html), pois o [arquivo de configuração do agent 2](/manual/appendix/config/zabbix_agent2) não suporta o parâmetro `User`.
Para um exemplo, consulte [ZBX-26442](https://support.zabbix.com/browse/ZBX-26442).

[comment]: # ({/883c2138-1631be73})

[comment]: # ({582edb84-c02c850f})
#### Revogue o acesso de gravação à configuração SSL (Windows)

Se você compilou o agent do Zabbix no Windows, com o OpenSSL localizado em um diretório não protegido (por exemplo, `C:\zabbix`, `c:\openssl-64bit`, `C:\OpenSSL-Win64-111-static` ou `C:\dev\openssl`), certifique-se de revogar o acesso de gravação de usuários não administradores a esse diretório.
Caso contrário, o agent carrega as configurações SSL de um caminho que pode ser modificado por usuários sem privilégios, resultando em uma potencial vulnerabilidade de segurança.

[comment]: # ({/582edb84-c02c850f})

[comment]: # ({a28aff05-0f084225})
#### Reforçando a segurança dos componentes do Zabbix

Algumas funcionalidades podem ser desativadas para reforçar a segurança dos componentes do Zabbix:

-    a execução de scripts globais no Zabbix server pode ser desativada definindo EnableGlobalScripts=0 na configuração do server;
-    a execução de scripts globais no Zabbix proxy está desativada por padrão (pode ser ativada definindo EnableRemoteCommands=1 na configuração do proxy);
-    a execução de scripts globais nos agentes Zabbix está desativada por padrão (pode ser ativada adicionando um parâmetro AllowKey=system.run[<command>,\*] para cada comando permitido na configuração do agent);
-    a autenticação HTTP do usuário pode ser desativada definindo `$ALLOW_HTTP_AUTH=false` no arquivo de configuração do frontend (zabbix.conf.php). Observe que reinstalar o frontend (executando setup.php) removerá este parâmetro.

[comment]: # ({/a28aff05-0f084225})

[comment]: # ({11a9a375-95fd0cfc})
#### Acesso ao caminho UNC no Windows pelo agent do Zabbix

Agents do Zabbix no Windows seguem caminhos UNC (compartilhamentos SMB como `\\server\share\file.txt`) em items como `vfs.file.*`, `vfs.dir.*`, `modbus.get` e `perf_counter*`. Isso pode ser um risco de segurança em alguns contextos.

Quando o Windows é solicitado a acessar um caminho UNC, ele tenta se autenticar nesse servidor. Isso significa que uma solicitação maliciosa ao agent do Zabbix pode expor o hash NTLM ao servidor do solicitante. Os usuários podem mitigar isso com os parâmetros de configuração [AllowKey](/manual/appendix/config/zabbix_agentd_win#allowkey) e [DenyKey](/manual/appendix/config/zabbix_agentd_win#denykey), se necessário.

[comment]: # ({/11a9a375-95fd0cfc})
