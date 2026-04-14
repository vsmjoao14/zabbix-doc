[comment]: # ({9e60926e-9e60926e})
# 10 Verificações Telnet

[comment]: # ({/9e60926e-9e60926e})

[comment]: # ({2cd46777-2cd46777})
#### Visão geral

As verificações Telnet são realizadas como monitoramento sem agent. O agent Zabbix não é necessário para verificações Telnet.

[comment]: # ({/2cd46777-2cd46777})

[comment]: # ({3c6b8f1a-3db6c676})
#### Campos configuráveis

O(s) comando(s) real(is) a ser(em) executado(s) devem ser colocados no campo **Script executado** na configuração do item.<br>
Vários comandos podem ser executados um após o outro, colocando-os em uma nova linha.
Neste caso, o valor retornado também será formatado como multilinhas.

Caracteres suportados com os quais o prompt do shell pode terminar:

-   $
-   \#
-   \>
-   %

::: noteclassic
Uma linha de prompt do telnet que termina com um desses
caracteres será removida do valor retornado, mas apenas para o
primeiro comando na lista de comandos, ou seja, apenas no início da sessão telnet.
:::

|Chave|Descrição|
|--|------|
|**telnet.run\[<descrição curta única>,<ip>,<porta>,<codificação>\]**|Executa um comando em um dispositivo remoto usando conexão telnet| |

::: noteimportant
Se uma verificação telnet retornar um valor com caracteres não-ASCII
e em codificação diferente de UTF8, então o parâmetro *<codificação>*
da chave deve ser especificado corretamente. Veja a página [codificação dos valores retornados](/manual/appendix/items/encoding_of_values) para mais detalhes.
:::

[comment]: # ({/3c6b8f1a-3db6c676})
