[comment]: # ({3334863e-a0dd37ac})
# 2 Protótipos de trigger

Criamos protótipos de trigger de forma semelhante aos protótipos de item:

![](../../../../assets/en/manual/discovery/low_level_discovery/trigger_prototype_fs.png){width="600"}

Atributos específicos para protótipos de trigger:

|Parâmetro|Descrição|
|--|--------|
|*Criar habilitado*|Se marcado, o trigger será adicionado em estado habilitado.<br>Se desmarcado, o trigger será adicionado a uma entidade descoberta, mas em estado desabilitado.|
|*Descobrir*|Se marcado (padrão), o trigger será adicionado a uma entidade descoberta.<br>Se desmarcado, o trigger não será adicionado a uma entidade descoberta, a menos que esta configuração seja [substituída](/manual/discovery/low_level_discovery#override) na regra de descoberta.|

Quando triggers reais são criados a partir dos protótipos, pode ser necessário
ser flexível quanto à constante ('20' em nosso exemplo) usada para
comparação na expressão. Veja como [macros de usuário com
contexto](/manual/config/macros/user_macros_context#use-cases)
podem ser úteis para alcançar tal flexibilidade.

Você pode definir [dependências](/manual/config/triggers/dependencies)
entre protótipos de trigger. Para isso, vá até a aba *Dependências*.
Um protótipo de trigger pode depender de
outro protótipo de trigger da mesma regra de descoberta de baixo nível (LLD)
ou de um trigger regular. Um protótipo de trigger não pode depender de um protótipo de trigger
de uma regra LLD diferente ou de um trigger criado a partir de um protótipo de trigger. O protótipo de trigger de host não pode depender de um trigger de um
template.

![](../../../../assets/en/manual/discovery/low_level_discovery/trigger_prototypes_fs.png)

[comment]: # ({/3334863e-a0dd37ac})
