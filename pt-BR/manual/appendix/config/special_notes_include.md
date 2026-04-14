[comment]: # ({b03b9977-b03b9977})
# 10 Inclusão

[comment]: # ({/b03b9977-b03b9977})

[comment]: # ({4a53901e-15833d02})
#### Visão geral

Arquivos ou diretórios adicionais podem ser incluídos na configuração do server, proxy, agent e web service usando o parâmetro `Include`.

[comment]: # ({/4a53901e-15833d02})

[comment]: # ({ca77d3b2-c13f85cf})
#### Notas sobre inclusão

Se o parâmetro `Include` for usado para incluir um arquivo, o arquivo deve ser legível.

Se o parâmetro `Include` for usado para incluir um diretório:

- Todos os arquivos no diretório devem ser legíveis.
- Não se deve assumir nenhuma ordem específica de inclusão (por exemplo, os arquivos não são incluídos em ordem alfabética). Portanto, não defina um parâmetro em vários arquivos ''Include'' (por exemplo, para substituir uma configuração geral por uma específica).
- Todos os arquivos no diretório são incluídos na configuração.
- Cuidado com cópias de backup de arquivos criadas automaticamente por alguns editores de texto. Por exemplo, se ao editar o arquivo ''include/my_specific.conf'' for criada uma cópia de backup ''include/my_specific_conf.BAK'', ambos os arquivos serão incluídos. Mova o arquivo ''include/my_specific.conf.BAK'' para fora do diretório "Include". No Linux, o conteúdo do diretório ''Include'' pode ser verificado com o comando ''ls -al'' para arquivos desnecessários.

Se o parâmetro `Include` for usado para incluir arquivos usando um padrão:

- Todos os arquivos que correspondam ao padrão devem ser legíveis.
- Não se deve assumir nenhuma ordem específica de inclusão (por exemplo, os arquivos não são incluídos em ordem alfabética). Portanto, não defina um parâmetro em vários arquivos ''Include'' (por exemplo, para substituir uma configuração geral por uma específica).

[comment]: # ({/ca77d3b2-c13f85cf})
