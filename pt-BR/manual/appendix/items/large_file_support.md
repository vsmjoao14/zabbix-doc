[comment]: # ({d529a53c-6f5dcc8c})
# 5 Suporte a arquivos grandes

O suporte a arquivos grandes, frequentemente abreviado como LFS, é o termo aplicado à
capacidade de trabalhar com arquivos maiores que 2 GB em sistemas operacionais de 32 bits.
O suporte a arquivos grandes afeta pelo menos o [monitoramento de arquivos de log](/manual/config/items/itemtypes/log_items) e todos os
[itens vfs.file.\*](/manual/config/items/itemtypes/zabbix_agent#supported-item-keys).
O suporte a arquivos grandes depende das capacidades do sistema no momento da compilação do Zabbix, mas é completamente desabilitado em um Solaris de 32 bits devido à sua incompatibilidade com procfs e swapctl.

[comment]: # ({/d529a53c-6f5dcc8c})
