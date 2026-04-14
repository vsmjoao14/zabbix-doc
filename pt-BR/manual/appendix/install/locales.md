[comment]: # ({3b43ce4d-2dc59dbb})
# 17 Idiomas adicionais do frontend

[comment]: # ({/3b43ce4d-2dc59dbb})

[comment]: # ({50c452f4-50c452f4})
#### Visão geral

Para usar qualquer outro idioma que não o inglês na interface web do Zabbix,
sua localidade deve ser instalada no servidor web. Além disso, o PHP
A extensão gettext é necessária para que as traduções funcionem.

[comment]: # ({/50c452f4-50c452f4})

[comment]: # ({bb6c0b89-bb6c0b89})
#### Instalando localidades

Para listar todos os idiomas instalados, execute:

    localidade -a

Se alguns idiomas necessários não estiverem listados, abra o
*/etc/locale.gen* e descomente os códigos de idioma necessários. Desde o Zabbix
usa a codificação UTF-8, você precisa selecionar localidades com o conjunto de caracteres UTF-8.

Agora, execute:

    locale-gen

Reinicie o servidor web.

As localidades agora devem ser instaladas. Pode ser necessário recarregar o Zabbix
página de frontend no navegador usando Ctrl + F5 para que novos idiomas apareçam.

[comment]: # ({/bb6c0b89-bb6c0b89})

[comment]: # ({b0831966-b0831966})
#### Instalando o Zabbix

Se instalar o Zabbix diretamente do [Zabbix git
repositório](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse),
arquivos de tradução devem ser gerados manualmente. Para gerar a tradução
arquivos, execute:

    fazer gettext
    locale/make_mo.sh

Este passo não é necessário ao instalar o Zabbix a partir de pacotes ou fontes
arquivos tar.gz.

[comment]: # ({/b0831966-b0831966})

[comment]: # ({522d8569-5dccdfbc})
#### Selecionando um idioma

Existem várias maneiras de selecionar um idioma na interface web do Zabbix:

-   Ao instalar a interface web - no [assistente de instalação](/manual/installation/frontend#welcome_screen) do frontend. O idioma selecionado será definido como padrão do sistema.
-   Após a instalação, o idioma padrão do sistema pode ser alterado na seção de menu *Administração→Geral→GUI* ([menu section](/manual/web_interface/frontend_sections/administration/general#gui)).
-   O idioma para um usuário específico pode ser alterado no [perfil do usuário](/manual/web_interface/user_profile#user_profile).

Se um locale para um idioma não estiver instalado na máquina, esse idioma ficará desabilitado no seletor de idiomas do Zabbix.
Um ícone laranja é exibido ao lado do seletor de idiomas se pelo menos um locale estiver ausente.
Ao pressionar este ícone, a seguinte mensagem será exibida:
"Você não pode escolher alguns dos idiomas porque os locales para eles não estão instalados no servidor web."

![locale\_warning.png](../../../../assets/en/manual/appendix/install/locale_warning.png){width="600"}

[comment]: # ({/522d8569-5dccdfbc})
