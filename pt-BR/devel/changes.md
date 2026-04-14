[comment]: # translation:outdated

[comment]: # aside:4

[comment]: # ({a8ae085f-0288c9d9})
# Mudanças no desenvolvimento de extensões

Essa página lista todas as mudanças no desenvolvimento de extensões personalizadas do Zabbix.

[comment]: # ({/a8ae085f-0288c9d9})

[comment]: # ({f5740493-ac597f9b})
### Mudanças da 6.4 para 7.0

[comment]: # ({/f5740493-ac597f9b})

[comment]: # ({a450d340-b89e6d52})
[ZBXNEXT-8086](https://support.zabbix.com/browse/ZBXNEXT-8086) A chave de objeto `template_support` não é mais suportada para o parâmetro `manifest.json` [`widget`](/devel/modules/file_structure/manifest#widget).
Não é mais necessário determinar se um widget deve estar disponível em dashboards de template, pois, desde o Zabbix 7.0, dashboards de template suportam todos os widgets.
Para mais informações, consulte [O que há de novo no Zabbix 7.0.0](/manual/introduction/whatsnew700#expanded-widget-availability-on-template-dashboards).

[comment]: # ({/a450d340-b89e6d52})

[comment]: # ({87255d8d-046078fa})
[ZBXNEXT-8683](https://support.zabbix.com/browse/ZBXNEXT-8683) Uma nova classe de campo de formulário [CWidgetFieldMultiSelectItemPattern](/devel/modules/widgets/configuration#cwidgetfield) foi criada.
Esta classe permite a adição de um campo de seleção múltipla projetado especificamente para selecionar padrões de item.

[comment]: # ({/87255d8d-046078fa})
