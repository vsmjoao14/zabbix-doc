[comment]: # ({41e392af-06b863a3})
# 1 Problemas de causa e sintoma

[comment]: # ({/41e392af-06b863a3})

[comment]: # ({a46a0e5c-9c4b3959})
#### Visão geral

Por padrão, todos os novos problemas são classificados como problemas de causa. É possível reclassificar manualmente certos problemas como problemas de sintoma do problema de causa.

Por exemplo, uma queda de energia pode ser a verdadeira causa raiz de um host estar inacessível ou de algum serviço estar fora do ar. Nesse caso, os problemas "host está inacessível" e "serviço está fora do ar" devem ser classificados como problemas de sintoma de "queda de energia" - o problema de causa.

A hierarquia causa-sintoma suporta apenas dois níveis. Um problema que já é um sintoma não pode ter problemas de sintoma "subordinados" atribuídos a ele; quaisquer problemas atribuídos como sintomas a um problema de sintoma se tornarão sintomas do mesmo problema de causa.

Apenas problemas de causa são contabilizados nos totais de problemas em mapas, widgets do dashboard como *Problemas por severidade* ou *Hosts com problemas*, etc. No entanto, a classificação de problemas não afeta os serviços.

Um problema de sintoma pode ser vinculado a apenas um problema de causa. Problemas de sintoma não são resolvidos automaticamente se o problema de causa for resolvido ou fechado.

[comment]: # ({/a46a0e5c-9c4b3959})

[comment]: # ({bf0031e3-28035598})
#### Configuração

Para reclassificar um problema como um problema sintoma, primeiro selecione-o na lista de [problemas](/manual/web_interface/frontend_sections/monitoring/problems). Um ou vários problemas podem ser selecionados.

Em seguida, vá para o problema causa e, em seu menu de contexto, clique na opção *Marcar selecionados como sintomas*.

![cause\_symptom\_conf.png](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/cause_symptom_conf.png)

Depois disso, os problemas selecionados serão atualizados pelo server para problemas sintoma do problema causa.

Enquanto o status do problema está sendo atualizado, ele é exibido de uma das duas maneiras:

- Um status "ATUALIZANDO" piscando é exibido na coluna Status;
- Um ícone piscando ![icon\_symptom.png](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_symptom.png) ou 
![icon\_cause.png](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_cause.png) na coluna Info 
(isto ocorre se apenas *Problemas* estiverem selecionados no filtro e, portanto, a coluna Status não for exibida).

[comment]: # ({/bf0031e3-28035598})

[comment]: # ({2bb813de-13ae56a5})
#### Exibição

Os problemas de sintoma são exibidos abaixo do problema de causa e marcados de acordo em *Monitoramento* -> *Problemas* (e no widget de painel *Problemas*) - com um ícone, fonte menor e fundo diferente.

![cause\_symptom\_display2.png](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/cause_symptom_display2.png)

Na visualização recolhida, apenas o problema de causa é visto; a existência de problemas de sintoma é indicada pelo número no início da linha e pelo ícone para expandir a visualização.

![cause\_symptom\_display.png](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/cause_symptom_display.png)

Também é possível exibir adicionalmente os problemas de sintoma em fonte normal e em sua própria linha. Para isso, selecione *Mostrar sintomas* nas configurações do filtro ou na configuração do widget.

[comment]: # ({/2bb813de-13ae56a5})

[comment]: # ({14a73a74-fad06f5a})
#### Reverter para problema de causa

Um problema de sintoma pode ser revertido para um problema de causa. Para isso, faça o seguinte:

* clique na opção *Marcar como causa* no menu de contexto do problema de sintoma;
* marque a opção *Converter para causa* na tela de [atualização de problema](/manual/acknowledgment#updating-problems) e clique em *Atualizar* (esta opção também funcionará se vários problemas forem selecionados).

[comment]: # ({/14a73a74-fad06f5a})
