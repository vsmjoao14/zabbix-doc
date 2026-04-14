[comment]: # ({7905d51a-7905d51a})
# 2 Novo host

[comment]: # ({/7905d51a-7905d51a})

[comment]: # ({b1060785-b1060785})
#### Visão geral

Nesta seção você aprenderá a como configurar um novo host.

Um host no Zabbix é uma entidade de rede (física, virtual) que você deseja
monitorar. A definição do que pode ser um "host" no Zabbix é bastante flexível.
Ele pode ser um servidor físico, um switch de rede, uma máquina virtual ou
alguma aplicação.

[comment]: # ({/b1060785-b1060785})

[comment]: # ({8f9b8bda-9c1b7280})
#### Adicionando host

As informações sobre hosts configurados no Zabbix estão disponíveis em *Coleta de dados → Hosts* assim como em *Monitoramento* → *Hosts*.
Já existe um host pré-definido, chamado "Zabbix server", mas queremos aprender a adicionar outro.

Para adicionar um novo host, clique em *Criar host*.
Isso apresentará um formulário de configuração de host.

![](../../../assets/en/manual/quickstart/new_host.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

O mínimo necessário para preencher aqui é:

***Nome do host***

-   Insira um nome para o host. São permitidos caracteres alfanuméricos, espaços, pontos, traços e
    sublinhados.

***Grupos de hosts***

-   Selecione um ou vários grupos existentes clicando no botão *Selecionar* ou
    insira o nome de um grupo inexistente para criar um novo grupo.

::: noteclassic
Todas as permissões de acesso são atribuídas a grupos de hosts, não a
hosts individuais. Por isso, um host deve pertencer a pelo menos um
grupo.
:::

***Interfaces: Endereço IP***

-   Embora tecnicamente não seja um campo obrigatório, uma interface de host é necessária para coletar certas métricas.
Para usar verificações passivas do agent Zabbix, especifique o IP ou DNS do agent neste campo.
Observe que você também deve especificar o IP ou DNS do Zabbix server na diretiva 'Server' do arquivo de configuração do agent Zabbix.
Se o agent Zabbix e o Zabbix server estiverem instalados na mesma máquina, você deve especificar o mesmo IP/DNS em ambos os lugares.

[Outras opções](/manual/config/hosts/host#configuration) servirão para nós
com seus valores padrão por enquanto.

Quando terminar, clique em *Adicionar*. Seu novo host deve estar visível na lista de hosts.

![](../../../assets/en/manual/quickstart/host_list.png){width="600"}

A coluna Disponibilidade contém indicadores de disponibilidade do host para
cada interface. Definimos uma interface de agent Zabbix, então podemos usar
o ícone de disponibilidade do agent (com 'ZBX' nele) para entender a disponibilidade do host:

-   ![icon\_zbx\_gray.png](../../../assets/en/manual/quickstart/icon_zbx_gray.png) -
    o status do host não foi estabelecido; nenhuma verificação de métrica foi realizada
    ainda
-   ![icon\_zbx\_green.png](../../../assets/en/manual/quickstart/icon_zbx_green.png) -
    o host está disponível, uma verificação de métrica foi bem-sucedida
-   ![icon\_zbx\_red.png](../../../assets/en/manual/quickstart/icon_zbx_red.png) -
    o host está indisponível, uma verificação de métrica falhou (mova o cursor do mouse
    sobre o ícone para ver a mensagem de erro). Pode haver algum
    erro de comunicação, possivelmente causado por credenciais de interface incorretas. Verifique se o Zabbix server está em execução e tente atualizar
    a página mais tarde também.

[comment]: # ({/8f9b8bda-9c1b7280})
