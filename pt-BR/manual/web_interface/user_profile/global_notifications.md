[comment]: # ({4cdbbfea-4cdbbfea})
# 1 Notificações globais

[comment]: # ({/4cdbbfea-4cdbbfea})

[comment]: # ({3a9b5a33-5c281f24})
#### Visão geral

As notificações globais fornecem uma maneira de exibir problemas em tempo real diretamente na tela atual dentro do frontend do Zabbix.

Sem as notificações globais, ao trabalhar fora das seções *Problemas* ou *Dashboard*, você não receberia nenhuma informação sobre os problemas atuais.
As notificações globais garantem que essas informações sejam exibidas, independentemente da sua localização atual dentro do frontend do Zabbix.

As notificações globais incluem tanto a [exibição de uma mensagem](#global-messages-displayed) quanto a [reprodução de um som](sound).

::: noteimportant
A reprodução automática de sons pode estar desabilitada (por padrão) em versões recentes dos navegadores.
Nesses casos, você precisa habilitar essa configuração manualmente.
:::

[comment]: # ({/3a9b5a33-5c281f24})

[comment]: # ({81b90260-35c1ef59})
#### Configuração

As notificações globais podem ser ativadas por usuário na aba **Notificações do frontend** da [configuração do perfil](/manual/web_interface/user_profile).

![profile\_c.png](../../../../assets/pt/manual/web_interface/profile_c.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Notificações do frontend*|Marque a caixa de seleção para ativar as notificações globais.|
|*Tempo limite da mensagem*|Defina a duração pela qual a mensagem será exibida. Por padrão, as mensagens permanecem na tela por 60 segundos.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo: 30s, 5m, 2h, 1d.|
|*Reproduzir som*|Defina a duração pela qual o som será reproduzido.<br>**Uma vez** - o som é reproduzido uma vez e completamente;<br>**10 segundos** - o som é repetido por 10 segundos;<br>**Tempo limite da mensagem** - o som é repetido enquanto a mensagem estiver visível.|
|*Gravidade do trigger*|Defina as gravidades dos triggers para as quais as notificações globais e os sons serão ativados. Você também pode selecionar sons apropriados para várias gravidades.<br>Se nenhuma gravidade for marcada, nenhuma mensagem será exibida.<br>Além disso, mensagens de recuperação só serão exibidas para gravidades marcadas. Por exemplo, se *Recuperação* e *Desastre* estiverem marcadas, notificações globais serão exibidas para problemas e recuperações de triggers de gravidade *Desastre*.|
|*Mostrar problemas suprimidos*|Marque a caixa de seleção para exibir notificações para problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host.|

[comment]: # ({/81b90260-35c1ef59})

[comment]: # ({2d37800c-933467f7})
##### Mensagens globais exibidas

À medida que as mensagens chegam, elas são exibidas em uma seção flutuante no lado direito.
Você pode reposicionar livremente esta seção arrastando o cabeçalho da seção.

![global\_messages.png](../../../../assets/en/manual/web_interface/global_messages.png)

Para esta seção, vários controles estão disponíveis:

-   ![](../../../../assets/en/manual/about/message_button_snooze.png) O botão **Adiar** silencia o som de alarme atualmente ativo;
-   ![](../../../../assets/en/manual/about/message_button_mute.png) O botão **Silenciar/Ativar som** alterna entre reproduzir e não reproduzir os sons de alarme.

[comment]: # ({/2d37800c-933467f7})
