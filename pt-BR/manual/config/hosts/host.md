[comment]: # ({1da35dcd-1da35dcd})
# 1 Configurando um host

[comment]: # ({/1da35dcd-1da35dcd})

[comment]: # ({9cad8c6c-0ee38f7e})
#### Visão geral

Para configurar um host no frontend do Zabbix, faça o seguinte:

-   Vá para: *Coleta de dados > Hosts* ou *Monitoramento > Hosts*
-   Clique em *Criar host* no canto superior direito da tela (ou no nome do host para editar um
    host existente)
-   Insira os parâmetros do host no formulário

Você também pode usar o botão *Clonar* no formulário de configuração de um host existente para criar um novo host.
Esse host terá todas as propriedades do host existente, incluindo templates vinculados, entidades (items, triggers, etc.) desses templates, bem como as entidades diretamente vinculadas ao host existente.

Observe que, quando um host é clonado, ele manterá todas as entidades do template
conforme estão originalmente no template. Quaisquer alterações nessas entidades feitas
no nível do host existente (como alteração do intervalo do item, modificação
da expressão regular ou adição de protótipos à regra de descoberta de baixo nível)
não serão clonadas para o novo host; em vez disso, elas serão como estão no
template.

[comment]: # ({/9cad8c6c-0ee38f7e})

[comment]: # ({d7f4130d-e2f56cfc})
#### Configuração

A aba **Host** contém os atributos gerais do host:

![](../../../../assets/en/manual/config/host_a.png)

Todos os campos obrigatórios são marcados com um asterisco vermelho.

|Parâmetro|<|Descrição|
|-|----------|----------------------------------------|
|*Nome do host*|<|Digite um nome de host exclusivo. Alfanuméricos, espaços, pontos, traços e sublinhados são permitidos. No entanto, espaços à esquerda e à direita não são permitidos.<br>*Nota:* Com o agent Zabbix em execução no host que você está configurando, o parâmetro *Hostname* no [arquivo de configuração](/manual/appendix/config/zabbix_agentd) do agent deve ter o mesmo valor que o nome do host inserido aqui. O nome no parâmetro é necessário no processamento de [checagens ativas](/manual/appendix/items/activepassive).|
|*Nome visível*|<|Digite um nome visível exclusivo para o host. Se você definir esse nome, ele será o visível em listas, mapas, etc., em vez do nome técnico do host. Esse atributo tem suporte a UTF-8.|
|*Templates*|<|Vincule [templates](/manual/config/templates) ao host. Todas as entidades (items, triggers, [etc.](/manual/config/templates/linking)) serão herdadas do template.<br>Para vincular um novo template, comece a digitar o nome do template no campo de texto. Uma lista de templates correspondentes aparecerá; role para baixo para selecionar. Alternativamente, você pode clicar em *Selecionar* ao lado do campo e selecionar templates da lista em uma janela pop-up. Todos os templates selecionados serão vinculados ao host quando o formulário de configuração do host for salvo ou atualizado.<br>Para desvincular um template, use uma das duas opções no bloco *Templates vinculados*:<br>*Desvincular* - desvincula o template, mas preserva suas entidades (items, triggers, [etc.](/manual/config/templates/linking));<br>*Desvincular e limpar* - desvincula o template e remove todas as suas entidades (items, triggers, [etc.](/manual/config/templates/linking)).<br>Os nomes dos templates listados são links clicáveis que levam ao formulário de configuração do template.|
|*Grupos de hosts*|<|Selecione os [grupos de hosts](/manual/config/hosts/host_groups) aos quais o host pertence. Um host deve pertencer a pelo menos um grupo de hosts. Um novo grupo pode ser criado e vinculado ao host adicionando um nome de grupo inexistente.|
|*Interfaces*|<|Vários tipos de interface de host são suportados para um host: *Agent*, *SNMP*, *JMX* e *IPMI*.<br>Nenhuma interface é definida por padrão. Para adicionar uma nova interface, clique em *Adicionar* no bloco *Interfaces*, selecione o tipo de interface e insira as informações de *IP/DNS*, *Conectar a* e *Porta*.<br>*Nota:* Interfaces que são usadas em qualquer item não podem ser removidas e o link *Remover* fica desabilitado para elas.<br>O "IP" ou "DNS" de uma interface SNMP também é usado para [SNMP traps](/manual/config/items/itemtypes/snmptrap).<br>Durante a correspondência, apenas o "IP" ou "DNS" selecionado na interface do host é usado.<br>Veja [Configurando monitoramento SNMP](/manual/config/items/itemtypes/snmp#configuring_snmp_monitoring) para detalhes adicionais sobre a configuração de uma interface SNMP (v1, v2 e v3).|
| |*Endereço IP*|Endereço IP do host (opcional).|
|^|*Nome DNS*|Nome DNS do host (opcional).|
|^|*Conectar a*|Clicar no respectivo botão informará ao Zabbix server o que usar para recuperar dados dos agents:<br>**IP** - Conectar ao endereço IP do host (recomendado)<br>**DNS** - Conectar ao nome DNS do host|
|^|*Porta*|Número da porta TCP/UDP. Os valores padrão são: 10050 para agent Zabbix, 161 para agent SNMP, 12345 para JMX e 623 para IPMI.|
|^|*Padrão*|Marque o botão de opção para definir a interface padrão.|
|*Descrição*|<|Digite a descrição do host.|
|*Monitorado por*|<|Selecione se o host é monitorado por:<br>**Server** - o host é monitorado pelo Zabbix server;<br>**Proxy** - o host é monitorado por um proxy independente;<br>**Grupo de proxy** - o host é monitorado por um grupo de proxy.|
|*Proxy*|<|O nome do proxy atribuído é exibido (somente se o Zabbix server tiver atribuído um do grupo de proxy selecionado).<br>Este campo é exibido apenas se o host for monitorado por um grupo de proxy.|
|*Habilitado*|<|Quando a caixa de seleção está marcada, o host está habilitado - pronto para monitoramento.<br><br>Quando a caixa de seleção está desmarcada, o host está desabilitado - não monitorado:<br>Para solicitações de dados passivos iniciadas pelo Zabbix server/proxy (por exemplo, [Zabbix agent](/manual/appendix/items/activepassive#passive-checks), [SNMP agent](/manual/config/items/itemtypes/snmp), [checagens simples](/manual/config/items/itemtypes/simple_checks)), o monitoramento é desabilitado após a sincronização da configuração. Triggers e ações vinculadas ao host também são desabilitadas somente após o recarregamento da configuração.<br>Para [checagens ativas](/manual/appendix/items/activepassive#active-checks) do agent Zabbix, o monitoramento para dentro do intervalo de tempo (aprox. 5 segundos) em que o agent Zabbix recebe informações sobre o host ter sido desabilitado. Durante esse breve intervalo, o host continuará a coletar dados localmente para as checagens ativas e tentará enviá-los ao server/proxy; no entanto, como o host está marcado como *Desabilitado*, o server/proxy rejeitará os dados.|

A aba **IPMI** contém atributos de gerenciamento IPMI.

|Parâmetro|Descrição|
|--|--------|
|*Algoritmo de autenticação*|Selecione o algoritmo de autenticação.|
|*Nível de privilégio*|Selecione o nível de privilégio.|
|*Nome de usuário*|Nome de usuário para autenticação. Macros de usuário podem ser usadas.|
|*Senha*|Senha para autenticação. Macros de usuário podem ser usadas.|

A aba **Tags** permite definir [tags](/manual/config/tagging) em nível de host. Todos os problemas deste host serão marcados com os valores inseridos aqui.

![](../../../../assets/en/manual/config/host_d.png)

Macros de usuário, macros {INVENTORY.\*}, {HOST.HOST}, {HOST.NAME}, {HOST.CONN}, {HOST.DNS}, {HOST.IP}, {HOST.PORT} e {HOST.ID} são suportadas em tags.

A aba **Macros** permite definir [macros de usuário](/manual/config/macros/user_macros) em nível de host como pares nome-valor. Observe que os valores das macros podem ser mantidos como texto simples, texto secreto ou segredo do Vault. Adicionar uma descrição também é suportado.

![](../../../../assets/en/manual/config/host_e.png)

Você também pode visualizar aqui macros de usuário em nível de template e globais se selecionar a opção *Macros herdadas e do host*. É aqui que todas as macros de usuário definidas para o host são exibidas com o valor ao qual elas se resolvem, bem como sua origem.

![](../../../../assets/en/manual/config/host_e2.png){width="600"}

Para maior comodidade, são fornecidos links para os respectivos templates e configuração de macro global. Também é possível editar uma macro de template/global no nível do host, criando efetivamente uma cópia da macro no host.

A aba **Inventário** permite inserir manualmente informações de [inventário](inventory) para o host. Você também pode selecionar para habilitar o preenchimento *Automático* do inventário ou desabilitar o preenchimento do inventário para este host.

![](../../../../assets/en/manual/config/host_f.png)

Se o inventário estiver habilitado (manual ou automático), um ponto verde é exibido com o nome da aba.

[comment]: # ({/d7f4130d-e2f56cfc})

[comment]: # ({d6974ece-6875b717})
##### Criptografia

A aba **Criptografia** permite exigir
[conexões criptografadas](/manual/encryption) com o host.

|Parâmetro|Descrição|
|--|--------|
|*Conexões para o host*|Como o Zabbix server ou proxy se conecta ao Zabbix agent em um host: sem criptografia (padrão), usando PSK (chave pré-compartilhada) ou certificado.|
|*Conexões do host*|Selecione que tipo de conexões são permitidas a partir do host (ou seja, do Zabbix agent e Zabbix sender). Vários tipos de conexão podem ser selecionados ao mesmo tempo (útil para testes e troca para outro tipo de conexão). O padrão é "Sem criptografia".|
|*Emissor*|Emissor permitido do certificado. O certificado é primeiro validado com a CA (autoridade certificadora). Se for válido, assinado pela CA, então o campo *Emissor* pode ser usado para restringir ainda mais a CA permitida. Este campo deve ser usado se sua instalação do Zabbix usar certificados de várias CAs. Se este campo estiver vazio, qualquer CA será aceita.|
|*Sujeito*|Sujeito permitido do certificado. O certificado é primeiro validado com a CA. Se for válido, assinado pela CA, então o campo *Sujeito* pode ser usado para permitir apenas um valor da string *Sujeito*. Se este campo estiver vazio, qualquer certificado válido assinado pela CA configurada será aceito.|
|*Identidade PSK*|String de identidade da chave pré-compartilhada.<br>Não coloque informações sensíveis na identidade PSK, ela é transmitida sem criptografia pela rede para informar ao receptor qual PSK usar.|
|*PSK*|Chave pré-compartilhada (hex-string). Comprimento máximo: 512 dígitos hexadecimais (PSK de 256 bytes) se o Zabbix usar a biblioteca GnuTLS ou OpenSSL, 64 dígitos hexadecimais (PSK de 32 bytes) se o Zabbix usar a biblioteca mbed TLS (PolarSSL). Exemplo: 1f87b595725ac58dd977beef14b97461a7c1045b9a1c963065002c5473194952|

[comment]: # ({/d6974ece-6875b717})

[comment]: # ({513311ca-513311ca})
##### Mapeamento de valores

A aba **Mapeamento de valores** permite configurar uma representação amigável dos dados do item em [mapeamentos de valores](/manual/config/items/mapping).

[comment]: # ({/513311ca-513311ca})



