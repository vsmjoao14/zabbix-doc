[comment]: # ({6d5b9456-fe9e2978})
# 2 Melhores práticas de configuração

[comment]: # ({/6d5b9456-fe9e2978})

[comment]: # ({663732c3-28bc317f})
### Visão geral

Esta seção descreve as melhores práticas para configurar o Zabbix a fim de obter o melhor desempenho e facilidade de uso.
As recomendações são baseadas nos conselhos dos desenvolvedores do Zabbix e na experiência prática de instrutores e engenheiros de suporte do Zabbix.

Cada instalação do Zabbix é única e algumas dessas diretrizes podem não ser adequadas para sua configuração específica.
No entanto, recomenda-se tentar seguir essas diretrizes tanto quanto possível para evitar problemas potenciais comuns.

:::notetip
Se você acredita que esta página pode ser melhorada, adoraríamos ouvir sua opinião! Por favor, destaque o texto em questão e pressione **ctrl+Enter** para relatar um erro ou compartilhar seu feedback.
:::

[comment]: # ({/663732c3-28bc317f})

[comment]: # ({5cfb221c-072ed520})
### Hosts e items

[comment]: # ({/5cfb221c-072ed520})

[comment]: # ({f17bceb0-330dd01f})
#### Definindo um host

Um host no Zabbix não é uma máquina ou dispositivo físico, mas uma entidade lógica.
Para fins de monitoramento, você pode criar hosts separados para um banco de dados ou, por exemplo, uma máquina virtual.
Alternativamente, você pode criar um host genérico *Notebook do João* e monitorar todas as métricas sob esse host.

A melhor prática é criar um host separado para cada instância independente, como uma máquina virtual, um banco de dados, um container ou um switch de rede. Ao utilizar essa abordagem, você irá:

1. Evitar confusão nos dados de monitoramento, tendo itens, triggers e notificações de alerta separados para cada host.

2. Ajustar os níveis de acesso dos usuários.
Você pode configurar [funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para conceder acesso à visualização e/ou configuração de apenas hosts específicos.
Veja também [o princípio do menor privilégio](/manual/best_practices/security/access_control#principle-of-least-privilege).

[comment]: # ({/f17bceb0-330dd01f})

[comment]: # ({e32f8a5d-8db12f37})
#### Hosts com itens duplicados

Se você tiver vários hosts semelhantes, como *Network switch 1* e *Network switch 2*, o Zabbix oferece várias maneiras de recriar rapidamente o host.
Você pode simplesmente clonar um host com todas as suas métricas pressionando o botão Clonar, mas, nesse caso, para atualizar um item posteriormente, será necessário fazê-lo manualmente em cada host.

A melhor prática é criar um template com todas as métricas necessárias, por exemplo, *Network switch template*.
Em seguida, agrupe os hosts semelhantes em um grupo de hosts, para o exemplo acima, poderia ser *Network switches*.
Agora, na seção *Coleta de dados -> Hosts*, você pode filtrar todos os hosts por grupo de hosts e usar o botão *Atualização em massa* para vincular o template a todos os seus switches de rede.

[comment]: # ({/e32f8a5d-8db12f37})

[comment]: # ({657d4bfb-1a8f9462})
#### Items dependentes

Para minimizar o número de solicitações à entidade de destino, o Zabbix permite a criação de items mestre e dependentes.
Neste caso, o item mestre coleta um grande conjunto de informações em uma única solicitação.
Em seguida, os items dependentes podem ser configurados para extrair partes específicas desses dados por meio de pré-processamento e armazená-las como métricas individuais.

Por exemplo, o item mestre pode coletar uma resposta JSON ou XML contendo várias métricas ou executar uma consulta de banco de dados que retorna várias colunas de dados (por exemplo, número de conexões abertas, conexões abortadas, número máximo de conexões simultâneas permitidas e total acumulado de conexões desde a inicialização), e os items dependentes irão analisar e armazenar cada valor necessário separadamente.

A melhor prática para essa configuração é descartar o histórico do item mestre logo após a coleta e manter apenas os dados dos items dependentes.

[comment]: # ({/657d4bfb-1a8f9462})

[comment]: # ({5372cab0-773f6eb4})
### Servidores e proxies

Se todos os hosts estiverem na mesma rede local que o Zabbix server e não houver preocupações com escalabilidade ou desempenho, talvez você não precise de um proxy.
Em ambientes maiores ou mais complexos, monitorar hosts diretamente com o Zabbix server pode não ser suficiente.
Adicionar um proxy e atribuir parte dos hosts a esse proxy permite uma distribuição de carga mais equilibrada.

A melhor prática é adicionar um Zabbix proxy quando:

1. Você está monitorando vários hosts usando vários métodos de coleta de métricas atrás de um firewall.
O proxy coletará dados dos hosts e os encaminhará para o Zabbix server, reduzindo a necessidade de abrir várias portas no firewall.

2. Você está monitorando locais remotos, filiais e/ou redes.
Em caso de uma interrupção de rede entre o Zabbix server e seus locais remotos, os Zabbix proxies implantados nos locais remotos continuarão a coleta de dados e enviarão os dados coletados de volta ao Zabbix server sempre que a conexão de rede for restabelecida.

3. Você possui uma implantação em larga escala e deseja reduzir a carga no Zabbix server e melhorar o desempenho.
A definição de uma implantação em larga escala é muito ampla e depende não apenas do número de hosts, mas também do número de valores coletados por segundo.

[comment]: # ({/5372cab0-773f6eb4})
