[comment]: # translation:outdated

[comment]: # aside:5

[comment]: # ({1f370d7c-8ac5649a})
# Registrar um novo módulo

Esta seção explica como adicionar um novo módulo no Zabbix frontend.

[comment]: # ({/1f370d7c-8ac5649a})

[comment]: # ({344a327f-cfc878a8})
## Pré-requisitos

Antes de prosseguir, certifique-se de que:

- O módulo está localizado dentro do diretório *modules* no seu Zabbix frontend (por exemplo, *zabbix/ui/modules*).
- O módulo tem pelo menos uma versão básica do arquivo [manifest.json] (/devel/modules/file_structure/manifest).
- Você tem acesso à seção do menu Administração no Zabbix (requer o tipo de função de usuário Super admin).

:::Dica
O front-end não instalará nem reconhecerá módulos incompatíveis.
:::

[comment]: # ({/344a327f-cfc878a8})

[comment]: # ({5769cecf-65ec7200})
## Adição de um módulo

Abra a página *Administration→General→Modules* e pressione *Scan directory*.

![](../../../../../assets/en/devel/modules/tutorials/widget/scan_dir.png)

Localize seu módulo na lista e ative-o.

Para ativar um módulo, pressione o hiperlink *Disabled* - o estado do módulo mudará para *Enabled*.

Pressione o nome do módulo para exibir informações adicionais sobre o módulo, como autor, versão ou descrição curta (se definida no manifesto).

[comment]: # ({/5769cecf-65ec7200})

[comment]: # ({0eb7d043-b30bf9b8})
## Visualização do widget

Os módulos de widget, uma vez adicionados, tornam-se imediatamente visíveis na lista de widgets do painel.

Você pode abrir um painel, alternar para o modo de edição e adicionar o widget ao painel como de costume.

Quando você fizer algumas alterações no widget, atualize o painel para ver a aparência do widget com as atualizações mais recentes.

[comment]: # ({/0eb7d043-b30bf9b8})
