[comment]: # ({9d1ee56d-f6de9b10})
# 4 Gravidade do trigger

A gravidade do trigger representa o nível de importância de um trigger.

![](../../../../assets/en/manual/config/triggers/trigger_severities.png)

O Zabbix suporta as seguintes gravidades de trigger por padrão.

|Gravidade|Cor|Descrição|
|-|-|--------|
|Não classificado|Cinza|Pode ser usada quando o nível de gravidade de um evento é desconhecido, não foi determinado, não faz parte do escopo regular de monitoramento, etc., por exemplo, durante a configuração inicial, como um espaço reservado para avaliação futura ou como parte de um processo de integração.|
|Informação|Azul claro|Pode ser usada para eventos informativos que não requerem atenção imediata, mas que ainda podem fornecer informações valiosas.|
|Aviso|Amarelo|Pode ser usada para indicar um possível problema que pode exigir investigação ou ação, mas que não é crítico.|
|Média|Laranja|Pode ser usada para indicar um problema significativo que deve ser resolvido relativamente em breve para evitar problemas adicionais.|
|Alta|Vermelho claro|Pode ser usada para indicar problemas críticos que precisam de atenção imediata para evitar interrupções significativas.|
|Desastre|Vermelho|Pode ser usada para indicar um incidente grave que requer ação imediata para evitar, por exemplo, paralisações do sistema ou perda de dados.|

::: noteclassic
Os nomes e cores das gravidades dos triggers podem ser [personalizados](/manual/config/triggers/customseverities).
:::

As gravidades dos triggers são usadas para:

- representação visual dos triggers - cores diferentes para diferentes gravidades;
- áudio em alarmes globais - áudios diferentes para diferentes gravidades;
- mídia do usuário - diferentes mídias (canal de notificação) para diferentes gravidades (por exemplo, SMS para triggers de gravidade *Alta* e *Desastre*, e E-mail para triggers de outras gravidades);
- limitar ações por condições baseadas nas gravidades dos triggers.

[comment]: # ({/9d1ee56d-f6de9b10})
