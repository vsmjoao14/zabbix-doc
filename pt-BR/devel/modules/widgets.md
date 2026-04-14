[comment]: # translation:outdated

[comment]: # aside:3

[comment]: # ({e0e7fbad-7d26eea5})
# Widgets

Os widgets são módulos de front-end do Zabbix usados para os painéis.
Salvo indicação em contrário, todas as diretrizes do módulo também se aplicam aos widgets.

Entretanto, um widget é notavelmente diferente de um módulo. Para criar um widget:

- especifique o tipo "widget" no [arquivo manifest.json] (/devel/modules/file_structure/manifest) ("type": "widget");
- inclua pelo menos duas exibições: uma para o [modo de apresentação do widget](/devel/modules/widgets/presentation#widget-view) e uma para o [modo de configuração do widget](/devel/modules/widgets/configuration#widget-configuration-view) (example.widget.view.php e example.widget.edit.php);
- e um [controlador](/devel/modules/widgets/presentation#widget-actions) para apresentação do widget (WidgetView.php);
- usar e estender [classes de widget] padrão (/devel/modules/widgets/configuration).

[comment]: # ({/e0e7fbad-7d26eea5})
