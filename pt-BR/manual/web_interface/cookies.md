[comment]: # ({faf2deb0-faf2deb0})
# 10 Cookies usados pelo Zabbix

[comment]: # ({/faf2deb0-faf2deb0})

[comment]: # ({e5ec0eea-50a6addc})
#### Visão geral

Esta página fornece uma lista de cookies usados pelo Zabbix.

|Nome|Descrição|Valores|Expira/Max-Age|HttpOnly^[1](#footnotes)^|Secure^[2](#footnotes)^|
|--|------|--|------|--|--|
|ZBX\_SESSION\_NAME|Dados de sessão do frontend do Zabbix, armazenados como JSON codificado em Base64| |Sessão (expira quando a sessão de navegação termina)|\+|\+ (somente se HTTPS estiver habilitado no servidor web)|
|tab|Número da aba ativa; este cookie é usado apenas em páginas com várias abas (por exemplo, página de configuração de *Host*, *Trigger* ou *Ação*) e é criado quando um usuário navega de uma aba primária para outra aba (como a aba *Tags* ou *Dependências*).<br><br>0 é usado para a aba primária.|Exemplo: 1|Sessão (expira quando a sessão de navegação termina)|\-|\-|
|browserwarning\_ignore|Indica se um aviso sobre o uso de um navegador desatualizado deve ser ignorado.|yes|Sessão (expira quando a sessão de navegação termina)|\-|\-|
|system-message-ok|Uma mensagem para mostrar assim que a página for recarregada.|Mensagem em texto simples|Sessão (expira quando a sessão de navegação termina) ou assim que a página for recarregada|\+|\-|
|system-message-error|Uma mensagem de erro para mostrar assim que a página for recarregada.|Mensagem em texto simples|Sessão (expira quando a sessão de navegação termina) ou assim que a página for recarregada|\+|\-|

::: noteclassic
 Forçar o flag 'HttpOnly' nos cookies do Zabbix por uma diretiva do servidor web não é suportado.
:::

#### Notas de rodapé

^**1**^ Quando `HttpOnly` é 'true', o cookie será acessível apenas pelo protocolo HTTP. Isso significa que o cookie não estará acessível por linguagens de script, como JavaScript. Esta configuração pode ajudar efetivamente a reduzir o roubo de identidade por meio de ataques XSS (embora não seja suportada por todos os navegadores).

^**2**^ `Secure` indica que o cookie deve ser transmitido apenas por uma conexão HTTPS segura a partir do cliente. Quando definido como 'true', o cookie só será definido se existir uma conexão segura.

[comment]: # ({/e5ec0eea-50a6addc})
