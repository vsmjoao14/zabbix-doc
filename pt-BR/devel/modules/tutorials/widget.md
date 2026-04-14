[comment]: # aside:2

[comment]: # ({04e47dfc-fa26c138})
# Criar um widget (tutorial)

[comment]: # ({/04e47dfc-fa26c138})

[comment]: # ({14b8f451-386f5763})
Aqui está um tutorial passo a passo que mostra como criar um widget de dashboard simples.
Você pode baixar todos os arquivos deste widget como um arquivo ZIP: [lesson_gauge_chart.zip]
(../../../../assets/en/devel/modules/examples/lesson_gauge_chart.zip).

[comment]: # ({/14b8f451-386f5763})

[comment]: # ({6bed8352-dead8e1e})
## O que você vai construir

Durante este tutorial, você construirá primeiro um widget [básico](#part-i---hello-world) "Olá, mundo!" e, em seguida, o converterá em um widget [mais avançado](#part-ii---gauge-chart) que exibe o valor de um item como um gráfico de medidor.
Veja como o widget final ficará:

![](../../../../assets/en/devel/modules/tutorials/widget/widget_view_finished.png){width="600"}

[comment]: # ({/6bed8352-dead8e1e})

[comment]: # ({156649db-03fc601d})
## Parte I - "Olá, mundo!" 

Nesta seção você aprenderá como criar os elementos mínimos necessários do widget e adicionar um novo widget ao frontend do Zabbix.

[comment]: # ({/156649db-03fc601d})

[comment]: # ({deec5ed3-ac51379a})
### Adicionar um widget em branco ao frontend do Zabbix

1. Crie um diretório *lesson_gauge_chart* no diretório *modules* da instalação do frontend do Zabbix (por exemplo, *zabbix/ui/modules*).

::: noteclassic
Todos os widgets personalizados são tratados como módulos externos e devem ser adicionados ao diretório *modules* da instalação do frontend do Zabbix (por exemplo, *zabbix/ui/modules*).
O diretório *zabbix/ui/widgets* é reservado para widgets nativos do Zabbix e é atualizado junto com a interface do Zabbix.
:::

2. Crie um arquivo *manifest.json* com os metadados básicos do widget (veja a descrição dos [parâmetros](../file_structure/manifest) suportados).

**ui/modules/lesson_gauge_chart/manifest.json**

```json
{
    "manifest_version": 2.0,
    "id": "lesson_gauge_chart",
    "type": "widget",
    "name": "Gauge chart",
    "namespace": "LessonGaugeChart",
    "version": "1.1",
    "author": "Zabbix"
}
```

3. No frontend do Zabbix, vá para a seção *Administração → Geral → Módulos* e clique no botão *Procurar diretório*.

![](../../../../assets/en/devel/modules/tutorials/widget/scan_dir.png)

4. Localize o novo módulo *Gauge chart* na lista e clique no hiperlink "Desabilitado" para alterar o status do módulo de "Desabilitado" para "Habilitado" (se o módulo não estiver listado, consulte a seção de [solução de problemas](/manual/extensions/frontendmodules#installation)).

![](../../../../assets/en/devel/modules/tutorials/widget/widget_register.png){width="600"}

5. Abra um dashboard, alterne para o modo de edição e adicione um novo widget.
No campo *Tipo*, selecione "Gauge chart".

![](../../../../assets/en/devel/modules/tutorials/widget/widget_add.png){width="600"}

6. Neste ponto, a configuração do widget *Gauge chart* contém apenas os campos comuns do widget *Nome* e *Intervalo de atualização*.
Clique em *Adicionar* para adicionar o widget ao dashboard.

![](../../../../assets/en/devel/modules/tutorials/widget/widget_conf_b.png){width="600"}

7. Um widget em branco deve aparecer no dashboard.
Clique em *Salvar alterações* no canto superior direito para salvar o dashboard.

![](../../../../assets/en/devel/modules/tutorials/widget/widget_blank_b.png){width="600"}

[comment]: # ({/deec5ed3-ac51379a})

[comment]: # ({6ca1b1e7-a953cd01})
### Adicionar uma visualização de widget

:::noteclassic
O arquivo **view** do widget deve estar localizado no diretório *views* (para este tutorial, *ui/modules/lesson_gauge_chart/views/*).
Se o arquivo tiver o nome padrão *widget.view.php*, você não precisa registrá-lo no arquivo *manifest.json*.
Se o arquivo tiver um nome diferente, especifique-o na seção *actions/widget.lesson_gauge_chart.view* do arquivo [manifest.json](/devel/modules/file_structure/manifest).
:::

1. Crie um diretório *views* no diretório *lesson_gauge_chart*.

2. Crie um arquivo *widget.view.php* no diretório *views*.

**ui/modules/lesson_gauge_chart/views/widget.view.php**

```php
<?php

/**
 * Visualização do widget de gráfico de gauge.
 *
 * @var CView $this
 * @var array $data
 */

(new CWidgetView($data))
    ->addItem(
        new CTag('h1', true, 'Hello, world!')
    )
    ->show();
```

3. Atualize o dashboard.
O widget *Gauge chart* agora exibe "Hello, world!".

![](../../../../assets/en/devel/modules/tutorials/widget/widget_hello_world.png){width="600"}

[comment]: # ({/6ca1b1e7-a953cd01})

[comment]: # ({f5b50cf9-b89998cf})
## Parte II - Gráfico de medidor

[comment]: # ({/f5b50cf9-b89998cf})

[comment]: # ({05a33fe2-b23d5e39})
### Adicione configurações a uma visualização de configuração e use-as em uma visualização de widget

Nesta seção, você aprenderá como adicionar um campo de configuração de widget e mostrar o valor inserido na visualização do widget como texto.

A configuração do widget consiste em um formulário (*Zabbix\\Widgets\\CWidgetForm*) e uma visualização de formulário de widget (*widget.edit.php*).
Para adicionar campos (*Zabbix\\Widgets\\CWidgetField*), você precisa criar uma classe *WidgetForm*, que irá estender *Zabbix\\Widgets\\CWidgetForm*.

O formulário contém o conjunto de campos (*Zabbix\\Widgets\\CWidgetField*) de vários tipos, que são usados para validar os valores inseridos pelo usuário.
O campo do formulário (*Zabbix\\Widgets\\CWidgetField*) para cada tipo de elemento de entrada converte o valor em um único formato para armazená-lo no banco de dados.

:::noteclassic
O arquivo **form** do widget deve estar localizado no diretório *includes* (para este tutorial, *ui/modules/lesson_gauge_chart/includes/*).
Se o arquivo tiver o nome padrão *WidgetForm.php*, você não precisa registrá-lo no arquivo *manifest.json*.
Se o arquivo tiver um nome diferente, especifique-o na seção *widget/form_class* do arquivo [manifest.json](/devel/modules/file_structure/manifest).
:::

1. Crie um novo diretório *includes* no diretório *lesson_gauge_chart*.

2. Crie um arquivo *WidgetForm.php* no diretório *includes*.

**ui/modules/lesson_gauge_chart/includes/WidgetForm.php**

```php
<?php

namespace Modules\LessonGaugeChart\Includes;

use Zabbix\Widgets\CWidgetForm;

class WidgetForm extends CWidgetForm {
}
```

3. Adicione um campo *Description* ao formulário de configuração do widget.
Este é um campo de texto comum, onde o usuário pode inserir qualquer conjunto de caracteres.
Você pode usar a classe *CWidgetFieldTextBox* para isso.

**ui/modules/lesson_gauge_chart/includes/WidgetForm.php**

```php
<?php

namespace Modules\LessonGaugeChart\Includes;

use Zabbix\Widgets\CWidgetForm;

use Zabbix\Widgets\Fields\CWidgetFieldTextBox;

class WidgetForm extends CWidgetForm {

    public function addFields(): self {
        return $this
            ->addField(
               new CWidgetFieldTextBox('description', _('Description'))
            );
   }
}
```

4. No diretório *views*, crie um arquivo de visualização de configuração de widget *widget.edit.php* e adicione uma visualização para o novo campo *Description*.
Para a classe de campo *CWidgetFieldTextBox*, a visualização é *CWidgetFieldTextBoxView.*

**ui/modules/lesson_gauge_chart/views/widget.edit.php**

```php
<?php

/**
 * Gauge chart widget form view.
 *
 * @var CView $this
 * @var array $data
 */

(new CWidgetFormView($data))
    ->addField(
        new CWidgetFieldTextBoxView($data['fields']['description'])
    )
    ->show();
```

5. Vá para o dashboard e clique no ícone de engrenagem no widget para abrir o formulário de configuração do widget.

6. O formulário de configuração do widget agora contém um novo campo de texto *Description*.
Digite qualquer valor, por exemplo, *Gauge chart description*.

![](../../../../assets/en/devel/modules/tutorials/widget/widget_conf_descr.png){width="600"}

7. Clique em *Apply* no formulário de configuração do widget.
Em seguida, clique em *Save changes* no canto superior direito para salvar o dashboard.
Observe que a nova descrição não está visível em nenhum lugar, e o widget ainda exibe "Hello, world!".

Para que a nova descrição apareça no widget, o valor do campo *Description* precisa ser recuperado do banco de dados e passado para a visualização do widget.
Para isso, você precisa criar uma classe de ação.

8. Crie um novo diretório *actions* no diretório *lesson_gauge_chart*.

9. Crie um arquivo *WidgetView.php* no diretório *actions*.
A classe de ação *WidgetView* irá estender a classe *CControllerDashboardWidgetView*.

Os valores dos campos de configuração do widget são armazenados na propriedade **$fields_values** da classe de ação.

**ui/modules/lesson_gauge_chart/actions/WidgetView.php**

```php
<?php

namespace Modules\LessonGaugeChart\Actions;

use CControllerDashboardWidgetView,
    CControllerResponseData;

class WidgetView extends CControllerDashboardWidgetView {

    protected function doAction(): void {
        $this->setResponse(new CControllerResponseData([
            'name' => $this->getInput('name', $this->widget->getName()),
            'description' => $this->fields_values['description'],
            'user' => [
                'debug_mode' => $this->getDebugMode()
            ]
        ]));
    }
}
```

10. Abra o *manifest.json* e registre *WidgetView* como uma classe de ação na seção *actions/widget.lesson_gauge_chart.view*.

**ui/modules/lesson_gauge_chart/manifest.json**

```json
{
    "manifest_version": 2.0,
    "id": "lesson_gauge_chart",
    "type": "widget",
    "name": "Gauge chart",
    "namespace": "LessonGaugeChart",
    "version": "1.0",
    "author": "Zabbix",
    "actions": {
        "widget.lesson_gauge_chart.view": {
            "class": "WidgetView"
        }
    }
}
```

11. Agora você pode usar o valor do campo de descrição, contido em *$data['description']*, na visualização do widget.
Abra *views/widget.view.php* e substitua o texto estático "Hello, world!" por *$data['description']*.

**ui/modules/lesson_gauge_chart/views/widget.view.php**

```php
<?php

/**
 * Gauge chart widget view.
 *
 * @var CView $this
 * @var array $data
 */

(new CWidgetView($data))
    ->addItem(
        new CTag('h1', true, $data['description'])
    )
    ->show();
```

12. Atualize a página do dashboard.
Agora você deve ver o texto da descrição do widget em vez de "Hello, world!".

![](../../../../assets/en/devel/modules/tutorials/widget/widget_view_descr.png){width="600"}

[comment]: # ({/05a33fe2-b23d5e39})

[comment]: # ({25dcaffc-3f0e28b2})
### Recuperar o valor de um item via API

O widget deve mostrar o último valor de um item à escolha do usuário.
Para isso, é necessário adicionar a capacidade de selecionar items na configuração do widget.

Nesta seção, você aprenderá como adicionar um campo de seleção de item ao formulário do widget e como adicionar a parte visual desse campo à visualização de configuração.
Em seguida, o controlador do widget poderá recuperar os dados do item e seu valor por meio de uma solicitação de API.
Uma vez recebido, o valor pode ser exibido na visualização do widget.

1. Abra *includes/WidgetForm.php* e adicione o campo *CWidgetFieldMultiSelectItem*.
Isso permitirá selecionar um item no formulário de configuração.

**ui/modules/lesson_gauge_chart/includes/WidgetForm.php**

```php
<?php

namespace Modules\LessonGaugeChart\Includes;

use Zabbix\Widgets\{
    CWidgetField,
    CWidgetForm
};

use Zabbix\Widgets\Fields\{
    CWidgetFieldMultiSelectItem,
    CWidgetFieldTextBox
};

/**
 * Gauge chart widget form.
 */
class WidgetForm extends CWidgetForm {
    
    public function addFields(): self {
        return $this
            ->addField(
                (new CWidgetFieldMultiSelectItem('itemid', _('Item')))
                    ->setFlags(CWidgetField::FLAG_NOT_EMPTY | CWidgetField::FLAG_LABEL_ASTERISK)
                    ->setMultiple(false)
            )
            ->addField(
                new CWidgetFieldTextBox('description', _('Description'))
            );
    }
}
```

2. Abra *views/widget.edit.php* e adicione o componente visual do campo à visualização de configuração.

**ui/modules/lesson_gauge_chart/views/widget.edit.php**

```php
<?php

/**
 * Gauge chart widget form view.
 *
 * @var CView $this
 * @var array $data
 */

(new CWidgetFormView($data))
    ->addField(
        new CWidgetFieldMultiSelectItemView($data['fields']['itemid'])
    )
    ->addField(
        new CWidgetFieldTextBoxView($data['fields']['description'])
    )
    ->show();
```

3. Volte ao dashboard e clique no ícone de engrenagem no widget para abrir o formulário de configuração do widget.

4. O formulário de configuração do widget agora contém um novo campo de entrada *Item*.
Selecione o host "Zabbix server" e o item "Load average (1m avg)".

![](../../../../assets/en/devel/modules/tutorials/widget/widget_conf_item.png){width=600}

5. Clique em *Aplicar* no formulário de configuração do widget.
Em seguida, clique em *Salvar alterações* no canto superior direito para salvar o dashboard.

6. Abra e modifique *actions/WidgetView.php*.

A partir de agora, o ID do item estará disponível no controlador do widget em *$this->fields\_values\['itemid'\]*.
O método do controlador *doAction()* coleta os dados do item (nome, tipo de valor, unidades) usando o método da API *[item.get](/manual/api/reference/item/get)* e o último valor do item usando o método da API *[history.get](/manual/api/reference/history/get)*.

**ui/modules/lesson_gauge_chart/actions/WidgetView.php**

```php
<?php

namespace Modules\LessonGaugeChart\Actions;

use API,
    CControllerDashboardWidgetView,
    CControllerResponseData;

class WidgetView extends CControllerDashboardWidgetView {

    protected function doAction(): void {
        $db_items = API::Item()->get([
            'output' => ['itemid', 'value_type', 'name', 'units'],
            'itemids' => $this->fields_values['itemid'],
            'webitems' => true,
            'filter' => [
                'value_type' => [ITEM_VALUE_TYPE_UINT64, ITEM_VALUE_TYPE_FLOAT]
            ]
        ]);

        $value = null;

        if ($db_items) {
            $item = $db_items[0];

            $history = API::History()->get([
                'output' => API_OUTPUT_EXTEND,
                'itemids' => $item['itemid'],
                'history' => $item['value_type'],
                'sortfield' => 'clock',
                'sortorder' => ZBX_SORT_DOWN,
                'limit' => 1
            ]);

            if ($history) {
                $value = convertUnitsRaw([
                    'value' => $history[0]['value'],
                    'units' => $item['units']
                ]);
            }
        }

        $this->setResponse(new CControllerResponseData([
            'name' => $this->getInput('name', $this->widget->getName()),
            'value' => $value,
            'description' => $this->fields_values['description'],
            'user' => [
                'debug_mode' => $this->getDebugMode()
            ]
        ]));
    }
}
```

7. Abra *views/widget.view.php* e adicione o valor do item à visualização do widget.

**ui/modules/lesson_gauge_chart/views/widget.view.php**

```php
<?php

/**
 * Gauge chart widget view.
 *
 * @var CView $this
 * @var array $data
 */

(new CWidgetView($data))
    ->addItem([
        new CTag('h1', true, $data['description']),
        new CDiv($data['value'] !== null ? $data['value']['value'] : _('No data'))
    ])
    ->show();
```

8. Atualize a página do dashboard.
O widget exibirá o valor mais recente do item.

![](../../../../assets/en/devel/modules/tutorials/widget/widget_view_item.png){width="600"}

[comment]: # ({/25dcaffc-3f0e28b2})

[comment]: # ({aa1b47ba-8f001ece})
### Adicionar configurações avançados à view de configuração

Nesta seção, você aprenderá a como adicionar uma seção de *Configurações avançadas* expansível com parâmetros opcionais, tais como cor, valores mínimos e máximos, unidades e o campo *Descrição* criado anteriormente.

1. Crie um arquivo *Widget.php* no diretório principal do widget *lesson_gauge_chart* para criar uma nova classe *Widget*.

A classe *Widget* estenderá a classe base *CWidget* para adicionar/sobrepor as configurações padrão do widget (neste caso - traduções). @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
JavaScript, provided below, displays the string "No data" in case of missing data.
The "No data" string is present in the Zabbix UI translation files.

If there are any widget constants, it is recommended to also specify them in the *Widget* class.

**ui/modules/lesson_gauge_chart/Widget.php**

```php
<?php

namespace Modules\LessonGaugeChart;

use Zabbix\Core\CWidget;

class Widget extends CWidget {

    public const UNIT_AUTO = 0;
    public const UNIT_STATIC = 1;

    public function getTranslationStrings(): array {
        return [
            'class.widget.js' => [
                'No data' => _('No data')
            ]
        ];
    }
}
```

2. Abra o arquivo *includes/WidgetForm.php* e adicione os novos campos *Cor* (color picker), *Min* (numeric field), *Max* (numeric field), e *Unidades* (select), e defina a paleta de cor padrão para o seletor de cor, de modo que possa ser usado nos próximos passos.

**ui/modules/lesson_gauge_chart/includes/WidgetForm.php**

```php
<?php

namespace Modules\LessonGaugeChart\Includes;

use Modules\LessonGaugeChart\Widget;

use Zabbix\Widgets\{
    CWidgetField,
    CWidgetForm
};

use Zabbix\Widgets\Fields\{
    CWidgetFieldColor,
    CWidgetFieldMultiSelectItem,
    CWidgetFieldNumericBox,
    CWidgetFieldSelect,
    CWidgetFieldTextBox
};

/**
 * Formulário do widget de gráfico de medidor.
 */
class WidgetForm extends CWidgetForm {

    public const DEFAULT_COLOR_PALETTE = [
        'FF465C', 'B0AF07', '0EC9AC', '524BBC', 'ED1248', 'D1E754', '2AB5FF', '385CC7', 'EC1594', 'BAE37D',
        '6AC8FF', 'EE2B29', '3CA20D', '6F4BBC', '00A1FF', 'F3601B', '1CAE59', '45CFDB', '894BBC', '6D6D6D'
    ];

    public function addFields(): self {
        return $this
            ->addField(
                (new CWidgetFieldMultiSelectItem('itemid', _('Item')))
                    ->setFlags(CWidgetField::FLAG_NOT_EMPTY | CWidgetField::FLAG_LABEL_ASTERISK)
                    ->setMultiple(false)
            )
            ->addField(
                (new CWidgetFieldColor('chart_color', _('Cor')))->setDefault('FF0000')
            )
            ->addField(
                (new CWidgetFieldNumericBox('value_min', _('Min')))
                    ->setDefault(0)
                    ->setFlags(CWidgetField::FLAG_NOT_EMPTY | CWidgetField::FLAG_LABEL_ASTERISK)
            )
            ->addField(
                (new CWidgetFieldNumericBox('value_max', _('Max')))
                    ->setDefault(100)
                    ->setFlags(CWidgetField::FLAG_NOT_EMPTY | CWidgetField::FLAG_LABEL_ASTERISK)
            )
            ->addField(
                (new CWidgetFieldSelect('value_units', _('Unidades'), [
                    Widget::UNIT_AUTO => _x('Auto', 'seleção por histórico'),
                    Widget::UNIT_STATIC => _x('Static', 'seleção por histórico')
                ]))->setDefault(Widget::UNIT_AUTO)
            )
            ->addField(
                (new CWidgetFieldTextBox('value_static_units'))
            )
            ->addField(
                new CWidgetFieldTextBox('description', _('Descrição'))
            );
    }
}
```

3. Abra o arquivo *views/widget.edit.php* e adicione os componentes de campo visual à view de configuração.

**ui/modules/lesson_gauge_chart/views/widget.edit.php**

```php
<?php

/**
 * View de formulário do widget de gráfico de medidor.
 *
 * @var CView $this
 * @var array $data
 */

$lefty_units = new CWidgetFieldSelectView($data['fields']['value_units']);
$lefty_static_units = (new CWidgetFieldTextBoxView($data['fields']['value_static_units']))
    ->setPlaceholder(_('value'))
    ->setWidth(ZBX_TEXTAREA_TINY_WIDTH);

(new CWidgetFormView($data))
    ->addField(
        (new CWidgetFieldMultiSelectItemView($data['fields']['itemid']))
            ->setPopupParameter('numeric', true)
    )
    ->addFieldset(
        (new CWidgetFormFieldsetCollapsibleView(_('Configuração avançada')))
            ->addField(
                new CWidgetFieldColorView($data['fields']['chart_color'])
            )
            ->addField(
                new CWidgetFieldNumericBoxView($data['fields']['value_min'])
            )
            ->addField(
                new CWidgetFieldNumericBoxView($data['fields']['value_max'])
            )
            ->addItem([
                $lefty_units->getLabel(),
                (new CFormField([
                    $lefty_units->getView()->addClass(ZBX_STYLE_FORM_INPUT_MARGIN),
                    $lefty_static_units->getView()
                ]))
            ])
            ->addField(
                new CWidgetFieldTextBoxView($data['fields']['description'])
            )
    )
    ->show();
```

::: noteclassic
O método *addField()* da classe *CWidgetFormView* recebe uma classe CSS de string como segundo parâmetro.
:::

4. Retorne ao painel, altere para o modo de edição e clique no ícone de engrenagem do widget para abrir o formulário de configuração.
O formulário de configuração do widget agora contém uma nova seção expansível de *Configuração avançada*.

![](../../../../assets/en/devel/modules/tutorials/widget/widget_conf_advanced.png){width="600"}

5. Expanda a seção *Configuração avançada* para ver os campos adicionais de configuração do widget.
Note que o campo *Cor* ainda não tem seletor de cor.
Isso ocorre porque o seletor de cor deve ser iniciado com JavaScript, o que será adicionado no próximo passo - [*Adicionar JavaScript ao widget*](#add-javascript-to-the-widget).

![](../../../../assets/en/devel/modules/tutorials/widget/widget_conf_advanced_a.png){width="600"}

[comment]: # ({/aa1b47ba-8f001ece})

[comment]: # ({91129a2b-c573cc71})
### Adicionar JavaScript ao widget

Nesta seção, você aprenderá como adicionar um gráfico de gauge - feito usando JavaScript - que mostra se o valor mais recente está normal ou muito alto/baixo.

1. Crie um arquivo *widget.edit.js.php* no diretório *views*.

O JavaScript será responsável por inicializar o seletor de cores na visualização de configuração.

**ui/modules/lesson_gauge_chart/views/widget.edit.js.php**

```php
<?php

use Modules\LessonGaugeChart\Widget;

?>

window.widget_lesson_gauge_chart_form = new class {

    init({color_palette}) {
        this._unit_select = document.getElementById('value_units');
        this._unit_value = document.getElementById('value_static_units');

        this._unit_select.addEventListener('change', () => this.updateForm());

        colorPalette.setThemeColors(color_palette);

        for (const colorpicker of jQuery('.<?= ZBX_STYLE_COLOR_PICKER ?> input')) {
            jQuery(colorpicker).colorpicker();
        }

        const overlay = overlays_stack.getById('widget_properties');

        for (const event of ['overlay.reload', 'overlay.close']) {
            overlay.$dialogue[0].addEventListener(event, () => { jQuery.colorpicker('hide'); });
        }

        this.updateForm();
    }

    updateForm() {
        this._unit_value.disabled = this._unit_select.value == <?= Widget::UNIT_AUTO ?>;
    }
};
```

2. Abra *views/widget.edit.php* e adicione o arquivo *widget.edit.js.php* com o JavaScript à visualização de configuração.
Para isso, use o método *includeJsFile()*.
Para adicionar JavaScript inline, use o método *addJavaScript()*.

**ui/modules/lesson_gauge_chart/views/widget.edit.php**

```php
<?php

/**
 * Gauge chart widget form view.
 *
 * @var CView $this
 * @var array $data
 */

use Modules\LessonGaugeChart\Includes\WidgetForm;

$lefty_units = new CWidgetFieldSelectView($data['fields']['value_units']);
$lefty_static_units = (new CWidgetFieldTextBoxView($data['fields']['value_static_units']))
    ->setPlaceholder(_('value'))
    ->setWidth(ZBX_TEXTAREA_TINY_WIDTH);

(new CWidgetFormView($data))
    ->addField(
        (new CWidgetFieldMultiSelectItemView($data['fields']['itemid']))
            ->setPopupParameter('numeric', true)
    )
    ->addFieldset(
        (new CWidgetFormFieldsetCollapsibleView(_('Advanced configuration')))
            ->addField(
                new CWidgetFieldColorView($data['fields']['chart_color'])
            )
            ->addField(
                new CWidgetFieldNumericBoxView($data['fields']['value_min'])
            )
            ->addField(
                new CWidgetFieldNumericBoxView($data['fields']['value_max'])
            )
            ->addItem([
                $lefty_units->getLabel(),
                (new CFormField([
                    $lefty_units->getView()->addClass(ZBX_STYLE_FORM_INPUT_MARGIN),
                    $lefty_static_units->getView()
                ]))
            ])
            ->addField(
                new CWidgetFieldTextBoxView($data['fields']['description'])
            )
    )
    ->includeJsFile('widget.edit.js.php')
    ->addJavaScript('widget_lesson_gauge_chart_form.init('.json_encode([
        'color_palette' => WidgetForm::DEFAULT_COLOR_PALETTE
    ], JSON_THROW_ON_ERROR).');')
    ->show();
```

3. Volte ao dashboard, clique no ícone de engrenagem no widget para abrir o formulário de configuração do widget.
Agora, expanda a seção *Advanced configuration* para ver o seletor de cores inicializado.
Preencha os campos com valores e selecione uma cor para o gráfico de gauge.

![](../../../../assets/en/devel/modules/tutorials/widget/widget_conf_advanced_b.png){width="600"}

4. Clique em *Apply* no formulário de configuração do widget.
Depois clique em *Save changes* no canto superior direito para salvar o dashboard.

5. Abra *actions/WidgetView.php* e atualize o controller.

A propriedade **$this->fields_values** agora contém os valores de todos os campos de *Advanced configuration*.
Finalize o controller para permitir passar a configuração e o valor do item selecionado para a visualização do widget.

**ui/modules/lesson_gauge_chart/actions/WidgetView.php**

```php
<?php

namespace Modules\LessonGaugeChart\Actions;

use API,
    CControllerDashboardWidgetView,
    CControllerResponseData;

class WidgetView extends CControllerDashboardWidgetView {

    protected function doAction(): void {
        $db_items = API::Item()->get([
            'output' => ['itemid', 'value_type', 'name', 'units'],
            'itemids' => $this->fields_values['itemid'],
            'webitems' => true,
            'filter' => [
                'value_type' => [ITEM_VALUE_TYPE_UINT64, ITEM_VALUE_TYPE_FLOAT]
            ]
        ]);

        $history_value = null;

        if ($db_items) {
            $item = $db_items[0];

            $history = API::History()->get([
                'output' => API_OUTPUT_EXTEND,
                'itemids' => $item['itemid'],
                'history' => $item['value_type'],
                'sortfield' => 'clock',
                'sortorder' => ZBX_SORT_DOWN,
                'limit' => 1
            ]);

            if ($history) {
                $history_value = convertUnitsRaw([
                    'value' => $history[0]['value'],
                    'units' => $item['units']
                ]);
            }
        }

        $this->setResponse(new CControllerResponseData([
            'name' => $this->getInput('name', $this->widget->getName()),
            'history' => $history_value,
            'fields_values' => $this->fields_values,
            'user' => [
                'debug_mode' => $this->getDebugMode()
            ]
        ]));
    }
}
```

6. Abra e modifique *views/widget.view.php*.

Você precisa criar um container para o gráfico de gauge, que será desenhado nos próximos passos, e um container para a descrição.

Para passar valores para o JavaScript como um objeto JSON, use o método *setVar()*.

**ui/modules/lesson_gauge_chart/views/widget.view.php**

```php
<?php

/**
 * Gauge chart widget view.
 *
 * @var CView $this
 * @var array $data
 */

(new CWidgetView($data))
    ->addItem([
        (new CDiv())->addClass('chart'),
        $data['fields_values']['description']
            ? (new CDiv($data['fields_values']['description']))->addClass('description')
            : null
    ])
    ->setVar('history', $data['history'])
    ->setVar('fields_values', $data['fields_values'])
    ->show();
```

7. Crie um novo diretório *assets* no diretório *lesson_gauge_chart*.
Este diretório será usado para armazenar JavaScript, CSS e, potencialmente, quaisquer outros assets, como fontes ou imagens.

8. Para o JavaScript da visualização do widget, crie um diretório *js* no diretório *assets*.

9. Crie um arquivo *class.widget.js* no diretório *assets/js*.

Esta classe JavaScript do widget irá estender a classe base JavaScript de todos os widgets do dashboard - *CWidget*.

O dashboard depende de uma implementação correta de um widget e comunica qualquer informação relevante ao widget por meio da chamada dos respectivos métodos JavaScript.
O dashboard também espera que o widget gere eventos quando alguma interação ocorrer.
Assim, a classe *CWidget* contém um conjunto de métodos com a implementação padrão do comportamento do widget, que pode ser customizado estendendo a classe.

Neste caso, alguma customização é necessária, portanto, a lógica customizada será implementada para o seguinte comportamento do widget:

-   inicialização do widget, que é responsável por definir o estado inicial do widget (veja o método *onInitialize()*);
-   exibição do conteúdo do widget (ou seja, desenhar o gráfico de gauge) se o processo de atualização do widget foi bem-sucedido e sem erros (veja o método *processUpdateResponse(response)* e os métodos relacionados *\_resizeChart()* e *\_updatedChart()* )
-   redimensionamento do widget (veja o método *onResize()* e o método relacionado *\_resizeChart()* )

Para outros aspectos do widget de gráfico de gauge, será usada a implementação padrão do comportamento do widget.
Para saber mais sobre os métodos JavaScript da classe *CWidget*, veja: [JavaScript](/devel/modules/widgets/presentation/javascript).

Como este JavaScript é necessário para a visualização do widget, ele deve ser carregado junto com a página do dashboard.
Para habilitar o carregamento do JavaScript, você precisará atualizar os parâmetros *assets/js* e *js_class* no arquivo ***manifest.json*** conforme mostrado no passo 10.

**ui/modules/lesson_gauge_chart/assets/js/class.widget.js**

```js
class WidgetLessonGaugeChart extends CWidget {

    static UNIT_AUTO = 0;
    static UNIT_STATIC = 1;

    onInitialize() {
        super.onInitialize();

        this._refresh_frame = null;
        this._chart_container = null;
        this._canvas = null;
        this._chart_color = null;
        this._min = null;
        this._max = null;
        this._value = null;
        this._last_value = null;
        this._units = '';
    }

    processUpdateResponse(response) {
        if (response.history === null) {
            this._value = null;
            this._units = '';
        }
        else {
            this._value = Number(response.history.value);
            this._units = response.fields_values.value_units == WidgetLessonGaugeChart.UNIT_AUTO
                ? response.history.units
                : response.fields_values.value_static_units;
        }

        this._chart_color = response.fields_values.chart_color;
        this._min = Number(response.fields_values.value_min);
        this._max = Number(response.fields_values.value_max);

        super.processUpdateResponse(response);
    }

    setContents(response) {
        if (this._canvas === null) {
            super.setContents(response);

            this._chart_container = this._body.querySelector('.chart');
            this._chart_container.style.height =
                `${this._getContentsSize().height - this._body.querySelector('.description').clientHeight}px`;
            this._canvas = document.createElement('canvas');

            this._chart_container.appendChild(this._canvas);

            this._resizeChart();
        }

        this._updatedChart();
    }

    onResize() {
        super.onResize();

        if (this._state === WIDGET_STATE_ACTIVE) {
            this._resizeChart();
        }
    }

    _resizeChart() {
        const ctx = this._canvas.getContext('2d');
        const dpr = window.devicePixelRatio;

        this._canvas.style.display = 'none';
        const size = Math.min(this._chart_container.offsetWidth, this._chart_container.offsetHeight);
        this._canvas.style.display = '';

        this._canvas.width = size * dpr;
        this._canvas.height = size * dpr;

        ctx.scale(dpr, dpr);

        this._canvas.style.width = `${size}px`;
        this._canvas.style.height = `${size}px`;

        this._refresh_frame = null;

        this._updatedChart();
    }

    _updatedChart() {
        if (this._last_value === null) {
            this._last_value = this._min;
        }

        const start_time = Date.now();
        const end_time = start_time + 400;

        const animate = () => {
            const time = Date.now();

            if (time <= end_time) {
                const progress = (time - start_time) / (end_time - start_time);
                const smooth_progress = 0.5 + Math.sin(Math.PI * (progress - 0.5)) / 2;
                let value = this._value !== null ? this._value : this._min;
                value = (this._last_value + (value - this._last_value) * smooth_progress - this._min) / (this._max - this._min);

                const ctx = this._canvas.getContext('2d');
                const size = this._canvas.width;
                const char_weight = size / 12;
                const char_shadow = 3;
                const char_x = size / 2;
                const char_y = size / 2;
                const char_radius = (size - char_weight) / 2 - char_shadow;

                const font_ratio = 32 / 100;

                ctx.clearRect(0, 0, size, size);

                ctx.beginPath();
                ctx.shadowBlur = char_shadow;
                ctx.shadowColor = '#bbb';
                ctx.strokeStyle = '#eee';
                ctx.lineWidth = char_weight;
                ctx.lineCap = 'round';
                ctx.arc(char_x, char_y, char_radius, Math.PI * 0.749, Math.PI * 2.251, false);
                ctx.stroke();

                ctx.beginPath();
                ctx.strokeStyle = `#${this._chart_color}`;
                ctx.lineWidth = char_weight - 2;
                ctx.lineCap = 'round';
                ctx.arc(char_x, char_y, char_radius, Math.PI * 0.75,
                    Math.PI * (0.75 + (1.5 * Math.min(1, Math.max(0, value)))), false
                    );
                ctx.stroke();

                ctx.shadowBlur = 2;
                ctx.fillStyle = '#1f2c33';
                ctx.font = `${(char_radius * font_ratio)|0}px Arial`;
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(`${this._value !== null ? this._value : t('No data')}${this._units}`,
                    char_x, char_y, size - char_shadow * 4 - char_weight * 2
                );

                ctx.fillStyle = '#768d99';
                ctx.font = `${(char_radius * font_ratio * .5)|0}px Arial`;
                ctx.textBaseline = 'top';

                ctx.textAlign = 'left';
                ctx.fillText(`${this._min}${this._min != '' ? this._units : ''}`,
                    char_weight * .75, size - char_weight * 1.25, size / 2 - char_weight
                );

                ctx.textAlign = 'right';
                ctx.fillText(`${this._max}${this._max != '' ? this._units : ''}`,
                    size - char_weight * .75, size - char_weight * 1.25, size / 2 - char_weight
                );

                requestAnimationFrame(animate);
            }
            else {
                this._last_value = this._value;
            }
        };

        requestAnimationFrame(animate);
    }
}
```

10. Abra *manifest.json* e adicione:

- o nome do arquivo (*class.widget.js*) ao array na seção *assets/js*;
- o nome da classe (*WidgetLessonGaugeChart*) ao parâmetro *js_class* na seção *widget*.

A classe *WidgetLessonGaugeChart* agora será carregada automaticamente com o dashboard.

**ui/modules/lesson_gauge_chart/manifest.json**

```json
{
    "manifest_version": 2.0,
    "id": "lesson_gauge_chart",
    "type": "widget",
    "name": "Gauge chart",
    "namespace": "LessonGaugeChart",
    "version": "1.0",
    "author": "Zabbix",
    "actions": {
        "widget.lesson_gauge_chart.view": {
            "class": "WidgetView"
        }
    },
    "widget": {
        "js_class": "WidgetLessonGaugeChart"
    },
    "assets": {
        "js": ["class.widget.js"]
    }
}
```

[comment]: # ({/91129a2b-c573cc71})

[comment]: # ({6ea664c3-71184963})
### Adicionar estilos CSS ao widget

Nesta seção, você aprenderá a adicionar estilos CSS personalizados para tornar o widget mais atraente.

1. Para estilos de widget, crie um novo diretório *css* dentro de *assets*.

2. Crie um arquivo *widget.css* no diretório *assets/css*.
Para estilizar os elementos do widget, use o seletor *div.dashboard-widget-{widget id}*.
Para configurar o CSS para todo o widget, use o seletor *form.dashboard-widget-{widget id}*

**ui/modules/lesson_gauge_chart/assets/css/widget.css**

```css
div.dashboard-widget-lesson_gauge_chart {
    display: grid;
    grid-template-rows: 1fr;
    padding: 0; 
}

div.dashboard-widget-lesson_gauge_chart .chart {
    display: grid;
    align-items: center;
    justify-items: center; 
}

div.dashboard-widget-lesson_gauge_chart .chart canvas {
    background: white; 
}

div.dashboard-widget-lesson_gauge_chart .description {
    padding-bottom: 8px;
    font-size: 1.750em;
    line-height: 1,2;
    text-align: center; 
}

.dashboard-grid-widget-hidden-header div.dashboard-widget-lesson_gauge_chart .chart {
    margin-top: 8px; 
}
```

3.  Abra o arquivo *manifest.json* e adicione o nome do arquivo CSS (*widget.css*) à lista na seção *assets/css*.
Isso permitirá que os estilos CSS definidos em *widget.css* sejam carregados com a página do painel.

**ui/modules/lesson_gauge_chart/manifest.json**

```json
{
    "manifest_version": 2.0,
    "id": "lesson_gauge_chart",
    "type": "widget",
    "name": "Gráfico de medidor",
    "namespace": "LessonGaugeChart",
    "version": "1.0",
    "author": "Zabbix SIA",
    "actions": {
        "widget.lesson_gauge_chart.view": {
            "class": "WidgetView"
        }
    },
    "widget": {
        "js_class": "WidgetLessonGaugeChart"
    },
    "assets": {
        "css": ["widget.css"],
        "js": ["class.widget.js"]
    }
}
```

4. Atualize a página do painel para ver a versão finalizada do widget.

![](../../../../../assets/en/devel/modules/tutorials/widget/widget_view_finished.png){width="600"}

[comment]: # ({/6ea664c3-71184963})

