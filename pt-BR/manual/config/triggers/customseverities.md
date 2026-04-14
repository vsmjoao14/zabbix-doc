[comment]: # ({81dd14e7-81dd14e7})
# 5 Personalizando as severidades dos triggers

Os nomes e cores das severidades dos triggers para elementos relacionados à severidade na interface gráfica podem ser configurados em *Administração → Geral → Opções de exibição de triggers*. As cores são compartilhadas entre todos os temas da interface.

[comment]: # ({/81dd14e7-81dd14e7})

[comment]: # ({78725316-78725316})
#### Traduzindo nomes personalizados de severidade

::: noteimportant
Se as traduções do frontend do Zabbix forem usadas, os nomes personalizados de severidade substituirão os nomes traduzidos por padrão.
:::
Os nomes padrão de severidade de trigger estão disponíveis para tradução em todos os idiomas.
Se um nome de severidade for alterado, um nome personalizado será usado em todos os idiomas e uma tradução manual adicional será necessária.

Procedimento para tradução de nomes personalizados de severidade:

-   defina o nome personalizado de severidade necessário, por exemplo, 'Importante'
-   edite
    <frontend\_dir>/locale/<required\_locale>/LC\_MESSAGES/frontend.po
-   adicione 2 linhas:

```{=html}
<!-- -->
```
    msgid "Importante"
    msgstr "<string de tradução>"

e salve o arquivo.

-   crie os arquivos .mo conforme descrito em <frontend\_dir>/locale/README

Aqui **msgid** deve corresponder ao novo nome personalizado de severidade e **msgstr** deve ser a tradução para ele no idioma específico.

Este procedimento deve ser realizado após cada alteração no nome da severidade.

[comment]: # ({/78725316-78725316})
