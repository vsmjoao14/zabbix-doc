[comment]: # ({0429da2a-0429da2a})
# 2 Som nos navegadores

[comment]: # ({/0429da2a-0429da2a})

[comment]: # ({484fdf2f-ca9dfcae})
#### Visão geral

O som é usado em [notificações globais](/manual/web_interface/user_profile/global_notifications).

Para que os sons sejam reproduzidos no frontend do Zabbix, as *Notificações do frontend* devem estar habilitadas na guia *Notificações do frontend* do perfil do usuário, com todas as gravidades de trigger marcadas.
Além disso, os sons devem ser ativados na janela pop-up de notificação global.

Se, por algum motivo, o áudio não puder ser reproduzido no dispositivo, o botão ![](../../../../assets/en/manual/config/mute_icon.png) na janela pop-up de notificação global permanecerá permanentemente no estado "mudo", acompanhado da mensagem "Não é possível suportar áudio de notificação para este dispositivo" ao passar o mouse sobre o botão ![](../../../../assets/en/manual/config/mute_icon.png).

Os sons, incluindo os clipes de áudio padrão, são suportados apenas no formato MP3.

Os sons do frontend do Zabbix foram testados com sucesso nos navegadores Firefox e Opera mais recentes no Linux, e nos navegadores Chrome, Firefox, Microsoft Edge e Opera no Windows.

::: noteimportant
A reprodução automática de sons pode estar desativada (por padrão) nas versões mais recentes dos navegadores.
Nesses casos, você precisa ativar essa configuração manualmente.
:::

[comment]: # ({/484fdf2f-ca9dfcae})
