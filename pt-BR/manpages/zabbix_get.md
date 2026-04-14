[comment]: # ({99eb2b94-dabb0bd5})
# zabbix\_get

Seção: Comandos do Usuário (1)\
Atualizado: 2022-01-06\
[Índice](#index) [Retornar ao Conteúdo Principal](/manpages)

------------------------------------------------------------------------

[ ]{#lbAB}

[comment]: # ({/99eb2b94-dabb0bd5})

[comment]: # ({0ba1ce53-0ba1ce53})
## NOME

zabbix\_get - utilitário Zabbix get. [ ]{#lbAC}

[comment]: # ({/0ba1ce53-0ba1ce53})

[comment]: # ({60e7e93b-60e7e93b})
## SINOPSE

**zabbix\_get -s** *nome-host-ou-IP* \[**-p** *porta*\] \[**-I** *Endereço-IP*\] \[**-t** *timeout*\] **-k** *chave-item*\
**zabbix\_get -s** *nome-host-ou-IP* \[**-p** *porta*\] \[**-I** *Endereço-IP*\] \[**-t** *timeout*\] **--tls-connect** **cert** **--tls-ca-file** *arquivo-CA* \[**--tls-crl-file** *arquivo-CRL*\] \[**--tls-agent-cert-issuer** *cert-issuer*\]
\[**--tls-agent-cert-subject** *cert-subject*\] **--tls-cert-file** *arquivo-cert* **--tls-key-file** *arquivo-key* \[**--tls-cipher13** *cipher-string*\] \[**--tls-cipher** *cipher-string*\] **-k** *chave-item*\
**zabbix\_get -s** *nome-host-ou-IP* \[**-p** *porta*\] \[**-I** *Endereço-IP*\] \[**-t** *timeout*\] **--tls-connect** **psk** **--tls-psk-identity** *PSK-identity* **--tls-psk-file** *arquivo-PSK* \[**--tls-cipher13** *cipher-string*\] \[**--tls-cipher** *cipher-string*\] **-k** *chave-item*\
**zabbix\_get -h**\
**zabbix\_get -V** [ ]{#lbAD}

[comment]: # ({/60e7e93b-60e7e93b})

[comment]: # ({f97ac881-da08bc1a})
## DESCRIÇÃO

**zabbix\_get** é uma ferramenta de linha de comando para obter dados do agent Zabbix. [ ]{#lbAE}

[comment]: # ({/f97ac881-da08bc1a})

[comment]: # ({165d2d4d-4ab1a759})
## OPÇÕES

**-s**, **--host** *nome-do-host-ou-IP*  
Especifica o nome do host ou o endereço IP de um host.

**-p**, **--port** *número-da-porta*  
Especifica o número da porta do agent em execução no host.
O padrão é 10050.

**-I**, **--source-address** *endereço-IP*  
Especifica o endereço IP de origem.

**-t**, **--timeout** *segundos*  
Especifica o tempo limite.
Intervalo válido: 1-600 segundos (padrão: 30)

**-k**, **--key** *item-key*  
Especifica a chave do item para recuperar o valor.

**-P**, **--protocol** *valor*  
Protocolo usado para se comunicar com o agent.
Valores:

**auto**
conectar usando o protocolo JSON, retornar e tentar novamente com o protocolo de texto simples (padrão)

**json**
conectar usando o protocolo JSON

**plaintext**
conectar usando o protocolo de texto simples, onde apenas a chave do item é enviada (versões 6.4.x e anteriores)

**--tls-connect** *valor*  
Como conectar ao agent.
Valores:

[ ]{#lbAF}

[comment]: # ({/165d2d4d-4ab1a759})

[comment]: # ({37fb34ce-465bc4c8})
### 

**unencrypted**  
conectar sem criptografia (padrão)

```{=html}
<!-- -->
```
  
**psk**  
conectar usando TLS e uma chave pré-compartilhada

```{=html}
<!-- -->
```
  
**cert**  
conectar usando TLS e um certificado

```{=html}
<!-- -->
```
**--tls-ca-file** *CA-file*  
Caminho completo para um arquivo contendo o(s) certificado(s) da(s) CA(s) de nível superior para verificação do certificado do par.

**--tls-crl-file** *CRL-file*  
Caminho completo para um arquivo contendo certificados revogados.

**--tls-agent-cert-issuer** *cert-issuer*  
Emissor do certificado do agent permitido.

**--tls-agent-cert-subject** *cert-subject*  
Sujeito do certificado do agent permitido.

**--tls-cert-file** *cert-file*  
Caminho completo para um arquivo contendo o certificado ou cadeia de certificados.

**--tls-key-file** *key-file*  
Caminho completo para um arquivo contendo a chave privada.

**--tls-psk-identity** *PSK-identity*  
String de identidade da PSK.

**--tls-psk-file** *PSK-file*  
Caminho completo para um arquivo contendo a chave pré-compartilhada.

**--tls-cipher13** *cipher-string*  
String de cifra para OpenSSL 1.1.1 ou mais recente para TLS 1.3.
Substitui os critérios padrão de seleção do ciphersuite.
Esta opção não está disponível se a versão do OpenSSL for menor que 1.1.1.

**--tls-cipher** *cipher-string*  
String de prioridade do GnuTLS (para TLS 1.2 e superior) ou string de cifra do OpenSSL
(apenas para TLS 1.2).
Substitui os critérios padrão de seleção do ciphersuite.

**-h**, **--help**  
Exibe esta ajuda e sai.

**-V**, **--version**  
Exibe informações da versão e sai.

[ ]{#lbAG}

[comment]: # ({/37fb34ce-465bc4c8})

[comment]: # ({c5e4d00b-c5e4d00b})
## EXEMPLOS

**zabbix\_get -s 127.0.0.1 -p 10050 -k "system.cpu.load\[all,avg1\]"**\
**zabbix\_get -s 127.0.0.1 -p 10050 -k "system.cpu.load\[all,avg1\]"
--tls-connect cert --tls-ca-file /home/zabbix/zabbix\_ca\_file
--tls-agent-cert-issuer "CN=Signing CA,OU=Departamento de TI,O=Exemplo
Corp,DC=exemplo,DC=com" --tls-agent-cert-subject "CN=Servidor1,OU=Departamento de TI,O=Exemplo Corp,DC=exemplo,DC=com" --tls-cert-file
/home/zabbix/zabbix\_get.crt --tls-key-file
/home/zabbix/zabbix\_get.key\
zabbix\_get -s 127.0.0.1 -p 10050 -k "system.cpu.load\[all,avg1\]"
--tls-connect psk --tls-psk-identity "PSK ID Zabbix agentd"
--tls-psk-file /home/zabbix/zabbix\_agentd.psk** [ ]{#lbAH}

[comment]: # ({/c5e4d00b-c5e4d00b})

[comment]: # ({0ed7cca7-0ed7cca7})
## VEJA TAMBÉM

Documentação <https://www.zabbix.com/manuals>

**[zabbix\_agentd](zabbix_agentd)**(8),
**[zabbix\_proxy](zabbix_proxy)**(8),
**[zabbix\_sender](zabbix_sender)**(1),
**[zabbix\_server](zabbix_server)**(8), **[zabbix\_js](zabbix_js)**(1),
**[zabbix\_agent2](zabbix_agent2)**(8),
**[zabbix\_web\_service](zabbix_web_service)**(8) [ ]{#lbAI}

[comment]: # ({/0ed7cca7-0ed7cca7})

[comment]: # ({75d3dd42-bdb17437})
## Índice

[NOME](#lbAB)

[SINOPSE](#lbAC)

[DESCRIÇÃO](#lbAD)

[OPÇÕES](#lbAE)

[](#lbAF)

[EXEMPLOS](#lbAG)

[VEJA TAMBÉM](#lbAH)

[AUTOR](#lbAI)

------------------------------------------------------------------------

Este documento foi criado em: 08:42:29 GMT, 11 de junho de 2021

[comment]: # ({/75d3dd42-bdb17437})
