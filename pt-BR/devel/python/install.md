[comment]: # aside:1

[comment]: # ({ca70b125-0c913b4c})
# Instalação

[zabbix\_utils](https://github.com/zabbix/python-zabbix-utils/blob/main/README.md) pode ser instalado usando qualquer um dos métodos descritos abaixo.

Requisitos:

-   Zabbix 6.0 ou posterior (testado em 6.0, 7.0, 7.2, 7.4)
-   Python 3.8 ou posterior (testado em 3.8–3.13)
-   [aiohttp](https://github.com/aio-libs/aiohttp) framework HTTP assíncrono (necessário apenas para modo assíncrono)

[comment]: # ({/ca70b125-0c913b4c})

[comment]: # ({e3ecc87b-b67633af})
#### Python Package Index (PyPI)

Este é o método mais comum para a maioria dos ambientes:

```bash
pip install zabbix_utils
pip install zabbix_utils[async] # Apenas para suporte assíncrono
```

[comment]: # ({/e3ecc87b-b67633af})

[comment]: # ({e8f181f1-658f941c})
#### Repositório Zabbix

Use este método se preferir gerenciar dependências através do gerenciador de pacotes do seu sistema.

Baixe os [pacotes Zabbix](https://www.zabbix.com/download) para sua distribuição Linux e execute os seguintes comandos.

No RHEL e derivados:

```bash
dnf install python3-zabbix-utils
dnf install epel-release # Apenas para suporte assíncrono
dnf install python3-aiohttp # Apenas para suporte assíncrono
```

No Debian/Ubuntu e derivados:

```bash
apt install python3-zabbix-utils
apt install python3-aiohttp # Apenas para suporte assíncrono
```

[comment]: # ({/e8f181f1-658f941c})

[comment]: # ({1602cf1e-c2e1f29a})
#### Fonte (GitHub)

Use este método se você preferir a versão de desenvolvimento mais recente:

```bash
git clone https://github.com/zabbix/python-zabbix-utils
cd python-zabbix-utils/
pip install -r requirements.txt # Apenas para suporte assíncrono
python3 setup.py install
```

Para instalar as dependências necessárias para o modo assíncrono, você também pode usar um dos métodos descritos acima.

[comment]: # ({/1602cf1e-c2e1f29a})
