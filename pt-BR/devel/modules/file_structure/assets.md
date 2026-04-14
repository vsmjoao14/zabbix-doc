[comment]: # translation:outdated

[comment]: # aside:4

[comment]: # ({3c100212-cd954d56})
# Ativos

A pasta *ativos* pode conter quaisquer arquivos ou subpastas que não pertençam a outros diretórios. Você pode usar isso para:

- Estilos JavaScript (deve estar dentro de *[assets/js](#assetsjs)*);
- Estilos CSS (deve estar dentro de *[assets/css](#assetscss)*);
- Imagens;
- Fontes;
- Qualquer outra coisa que você precise incluir.

[comment]: # ({/3c100212-cd954d56})

[comment]: # ({2b4831f8-08585fb9})
### assets/js

A pasta *assets/js*  é reservada e deve conter apenas arquivos JavaScript.
Para ser usada pelo widget, especifique esses arquivos em:  *[manifest.json](/devel/modules/file_structure/manifest)*.

Por exemplo:

```json
"assets": {
"js": ["class.widget.js"]
}
```

[comment]: # ({/2b4831f8-08585fb9})

[comment]: # ({1da3de82-18641225})

### ativos/css

O *assets/css* é reservado e deve conter apenas arquivos de estilo CSS.
Para ser usado pelo widget, especifique esses arquivos no *[manifest.json](/devel/modules/file_structure/manifest)*.

Por exemplo:

```json
"assets": {
    "css": ["mywidget.css"]
}
```

[comment]: # ({/1da3de82-18641225})

[comment]: # ({fcb10dd9-aedbe0c5})

##### Estilos CSS

Os arquivos CSS podem conter um atributo personalizado `theme` para definir um estilo diferente para um tema de front-end específico.

Temas disponíveis e seus valores de atributo:

- **Blue** - [theme='blue-theme']
- **Dark** - [theme='dark-theme']
- **High-contrast light** - [theme='hc-light']
- **High-contrast dark** - [theme='hc-dark']

Exemplo:

```css
.widget {
    background-color: red;
}
 
[theme='dark-theme'] .widget {
    background-color: green;
}
```

[comment]: # ({/fcb10dd9-aedbe0c5})
