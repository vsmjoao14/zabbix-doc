[comment]: # ({7c2530df-61d493ca})
# 13 Reconhecimento do Problema

[comment]: # ({/7c2530df-61d493ca})

[comment]: # ({e92e2cd0-79474bd8})
#### Visão geral 

Os eventos problemáticos no Zabbix podem ser reconhecidos pelos usuários. 
Se um usuário é notificado sobre um evento problemático, ele pode acessar o frontend Zabbix, abrir a janela de atualização do problema desse evento usando uma das formas listadas abaixo e reconhecer o problema. 

Ao reconhecer o problema, ele pode inserir comentários, dizendo que está trabalhando nele ou qualquer outra coisa que deseje escrever a respeito.

Dessa forma, se outro usuário do sistema identificar o mesmo problema, ele imediatamente verá se esse problema já foi reconhecimento e comentado. 

Desta forma, o workflow para resolver problemas com mais de um usuário do sistema pode ocorrer de forma coordenada.

O Status de reconhecimento também é utilizado ao definir operações de ação [action
operations](/manual/config/notifications/action/operation). 
You can
define, for example, that a notification is sent to a higher level
manager only if an event is not acknowledged for some time. 
Por exemplo, você pode definir que uma notificação seja enviada para um gerente de nível superior somente se um evento não for reconhecido por algum tempo. 

Para reconhecer eventos e fazer comentários, o usuário deve ter ao menos permissões de leitura correspondentes aos triggers. Para alterar a severidade ou fechar o problema, o usuário deve ter permissões de leitura-escrita correspondentes aos triggers. 

Há ** diversas** formas de acessar a janela de atualização do problema, que permitem reconhecer o problema. 
There are **several** ways to access the problem update popup window,
which allows acknowledging a problem.

-   Você pode selecionar problemas em *Monitoramento* → *Problemas* e então clicar em *Atualização em massa* abaixo da lista
-   Você pode clicar em *Atualizar* na coluna de  *Atualizar* o problema em:
    -   *Painel de controles* (*Problemas* e *Problemas por severidade*  widgets)
    -   *Monitoramento → Problemas*
    -   *Monitoramento → Problemas → Detalhes do evento*
-   Você pode clicar em um problema não resolvido em:
    -   *Painel de controles* (*Visão geral do Trigger* widget)

O menu popup contem uma opção de *Atualização* que levará você até a janela de atualização do problema.

[comment]: # ({/e92e2cd0-79474bd8})

[comment]: # ({94991470-fa7fdaab})
#### Atualizando problemas

O pop-up de atualização de problemas permite:

-   comentar sobre o problema
-   visualizar comentários e ações até o momento
-   alterar a severidade do problema
-   suprimir/retirar a supressão do problema
-   reconhecer/remover o reconhecimento do problema
-   alterar o problema sintoma para problema causa
-   fechar o problema manualmente

![](../../assets/en/manual/acknowledges/update_problem.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

|Parâmetro|Descrição|
|--|--------|
|*Problema*|Se apenas um problema for selecionado, o nome do problema será exibido.<br>Se vários problemas forem selecionados, será exibido *N problemas selecionados*.|
|*Mensagem*|Digite um texto para comentar sobre o problema (máximo de 2048 caracteres).|
|*Histórico*|As atividades e comentários anteriores sobre o problema são listados, juntamente com o horário e detalhes do usuário.<br>Para o significado dos ícones usados para denotar ações do usuário, consulte a página de [detalhes do evento](/manual/web_interface/frontend_sections/monitoring/problems#viewing_details).<br>Observe que o histórico é exibido apenas se um problema for selecionado para atualização.|
|*Escopo*|Defina o escopo de ações como alteração de severidade, reconhecimento ou fechamento manual de problemas:<br>**Apenas o problema selecionado** - afetará apenas este evento<br>**Problemas selecionados e todos os outros problemas dos triggers relacionados** - no caso de reconhecimento/fechamento do problema, afetará este evento e todos os outros problemas que ainda não foram reconhecidos/fechados. Se o escopo contiver problemas já reconhecidos ou fechados, esses problemas não serão reconhecidos/fechados novamente. Por outro lado, o número de operações de mensagem e alteração de severidade não é limitado.|
|*Alterar severidade*|Marque a caixa de seleção e clique no botão de severidade para atualizar a severidade do problema.<br>A caixa de seleção para alterar a severidade estará disponível se houver permissões de leitura e gravação para pelo menos um dos problemas selecionados. Somente esses problemas que possuem permissão de leitura e gravação serão atualizados ao clicar em *Atualizar*.<br>Se não houver permissões de leitura e gravação para nenhum dos triggers selecionados, a caixa de seleção estará desabilitada.|
|*Suprimir*|Marque a caixa de seleção para suprimir o problema:<br>**Indefinidamente** - suprimir indefinidamente<br>**Até** - suprimir até um determinado horário. Ambos os formatos de tempo [absoluto e relativo](/manual/web_interface/time_period_selector) são suportados, por exemplo:<br>`now+1d` - por um dia a partir de agora (padrão)<br>`now/w` - até o final da semana atual<br>`2022-05-28 12:00:00` - até a data/hora absoluta<br>Observe que um período simples (por exemplo, `1d`, `1w`) não é suportado.<br>A disponibilidade desta opção depende das configurações de função de usuário "Suprimir problemas".<br>Veja também: [Supressão de problemas](/manual/acknowledgment/suppression)|
|*Retirar supressão*|Marque a caixa de seleção para retirar a supressão do problema. Esta caixa de seleção está ativa apenas se pelo menos um dos problemas selecionados estiver suprimido.<br>A disponibilidade desta opção depende das configurações de função de usuário "Suprimir problemas".|
|*Reconhecer*|Marque a caixa de seleção para reconhecer o problema.<br>Esta caixa de seleção está disponível se houver pelo menos um problema não reconhecido entre os selecionados.<br>Não é possível adicionar outro reconhecimento para um problema já reconhecido (é possível adicionar outro comentário, no entanto).|
|*Remover reconhecimento*|Marque a caixa de seleção para remover o reconhecimento do problema.<br>Esta caixa de seleção está disponível se houver pelo menos um problema reconhecido entre os selecionados.|
|*Converter para causa*|Marque a caixa de seleção para converter o(s) problema(s) sintoma(s) em problema(s) causa(s).|
|*Fechar problema*|Marque a caixa de seleção para fechar manualmente o(s) problema(s) selecionado(s).<br>A caixa de seleção para fechar um problema estará disponível se a opção *Permitir fechamento manual* estiver marcada na [configuração do trigger](/manual/config/triggers/trigger) para pelo menos um dos problemas selecionados. Somente esses problemas serão fechados ao clicar em *Atualizar*.<br>Se nenhum problema puder ser fechado manualmente, a caixa de seleção estará desabilitada.<br>Problemas já fechados não serão fechados novamente.|

[comment]: # ({/94991470-fa7fdaab})

[comment]: # ({fb0593e2-36ba3858})
#### Exibição

Com base nas informações de reconhecimento, é possível configurar como o contador de problemas será exibido no painel ou mapas. Para fazer isso, você precisa fazer seleções na opção *Exibição de problema*, disponível tanto na configuração do mapa [map
configuration](/manual/config/visualization/maps/map#creating_a_map) quanto no widget *Problemas por gravidade * [dashboard
widget](/manual/web_interface/frontend_sections/dashboards##adding_widgets).
É possível exibir o total de problemas, o contador de problemas não reconhecidos separados do total ou apenas o contador de problemas não reconhecidos.
Com base nas informações de atualização de problemas (reconhecimento, etc.), é possível configurar operações de atualização - enviar uma mensagem ou executar comandos remotos.

[comment]: # ({/fb0593e2-36ba3858})
