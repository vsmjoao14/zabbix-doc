[comment]: # ({18b1e10f-18b1e10f})
# 9 Modo de depuração

[comment]: # ({/18b1e10f-18b1e10f})

[comment]: # ({17174fc3-17174fc3})
#### Visão geral

O modo de depuração pode ser usado para diagnosticar problemas de desempenho com páginas frontend.

[comment]: # ({/17174fc3-17174fc3})

[comment]: # ({5a1baa05-0cf216e8})
#### Configuração

O modo de depuração pode ser ativado para usuários individuais que pertencem a um grupo de usuários:

-   ao configurar um [grupo de usuários](/manual/config/users_and_usergroups/usergroup#configuration);
-   ao visualizar [grupos de usuários](//manual/web_interface/frontend_sections/users/user_groups) configurados.

Quando o *Modo de depuração* está ativado para um grupo de usuários, seus usuários verão um botão *Depurar* no canto inferior direito da janela do navegador:

![](../../../assets/en/manual/web_interface/debug_button.png)

Clicar no botão *Depurar* abre uma nova janela abaixo do conteúdo da página, que contém as estatísticas SQL da página, juntamente com uma lista de chamadas de API e instruções SQL individuais:

![](../../../assets/en/manual/web_interface/debug_mode.png){width="600"}

Em caso de problemas de desempenho com a página, esta janela pode ser usada para pesquisar a causa raiz do problema.

::: notewarning
O *Modo de depuração* ativado afeta negativamente o desempenho do frontend.
:::

[comment]: # ({/5a1baa05-0cf216e8})
