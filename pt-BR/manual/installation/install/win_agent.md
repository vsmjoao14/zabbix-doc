[comment]: # ({4c20bb5c-1f267b18})
# 1 Compilando o agent do Zabbix no Windows

[comment]: # ({/4c20bb5c-1f267b18})

[comment]: # ({d0acbc76-2cee80d5})
#### Visão geral

Esta página demonstra como compilar o agent do Zabbix a partir do código-fonte no Windows 10 (64 bits).

Essas instruções se aplicam às versões do Windows que suportam o Visual Studio 2022.

A compilação do agent do Zabbix requer:

- Compilador C (incluído nas Build Tools do Visual Studio 2022)
- OpenSSL (para recursos de [criptografia](/manual/encryption) no Zabbix)
- PCRE2 (Expressões Regulares Compatíveis com Perl; para recursos de correspondência de padrões de expressões regulares no Zabbix)

Você pode compilar o agent do Zabbix usando um dos seguintes métodos:

- [Usando vcpkg](#building-zabbix-agent-with-vcpkg)—uma abordagem automatizada que simplifica o gerenciamento de dependências usando um gerenciador de pacotes C++.
- [Compilação manual](#building-zabbix-agent-manually)—uma abordagem manual que requer a instalação de todas as dependências antes de compilar o agent.

Dependendo das suas necessidades de monitoramento, bibliotecas adicionais podem ser necessárias. Para mais informações, consulte [Requisitos](/manual/installation/requirements#agent).

::: noteimportant
Antes de iniciar o processo de compilação, por favor, tenha em mente:<br><br>

- Para executar comandos, use o Prompt de Comando x64 Native Tools (incluído nas Build Tools do Visual Studio 2022), iniciado por um usuário com permissões suficientes para gravar em pastas protegidas.
- Recomenda-se criar um diretório de trabalho em `C:\Zabbix` para todos os arquivos-fonte e pastas de compilação. No entanto, os componentes compilados devem ser instalados em `C:\Program Files\Zabbix\x64`.

:::

[comment]: # ({/d0acbc76-2cee80d5})

[comment]: # ({a4b61281-64b89bd5})
#### Compilando o agent do Zabbix com vcpkg

Esta seção contém instruções para compilar o agent do Zabbix com o [vcpkg](https://learn.microsoft.com/en-us/vcpkg/get_started/overview), um gerenciador de pacotes que simplifica o gerenciamento de dependências e a integração com projetos C++.

1\. Baixe e instale o [Build Tools for Visual Studio 2022](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022).
Durante a instalação, certifique-se de selecionar a carga de trabalho *Desenvolvimento para desktop com C++*, que inclui as ferramentas necessárias para compilar o agent com o vcpkg:

- Compilador C (Microsoft Visual C++)
- Ferramenta de linha de comando NMake
- Gerenciador de pacotes vcpkg
- Prompt de comando de ferramentas nativas x64

2\. Inicialize o vcpkg e instale as dependências necessárias para compilar o agent do Zabbix (observe que isso pode levar algum tempo):

```bash
cd C:\Zabbix
vcpkg new --application
vcpkg add port pcre2
vcpkg add port openssl
vcpkg install --triplet x64-windows-static --x-install-root="C:\Program Files\Zabbix\x64"
```

3\. Baixe o [arquivo fonte do Zabbix](https://www.zabbix.com/download_sources#70LTS) e extraia-o para `C:\Zabbix\zabbix-7.0.0`.

4\. Navegue até o diretório de build do Zabbix (`C:\Zabbix\zabbix-7.0.0\build\win32\project`) e crie o seguinte script `build.bat`;
certifique-se de especificar corretamente os diretórios onde o OpenSSL e o PCRE2 estão instalados:

```bash
:: Defina o caminho de instalação do vcpkg:
set vcpkg=C:\Program Files\Zabbix\x64\x64-windows-static

:: Execute o processo de build:
nmake -f Makefile CPU=AMD64 ^
    PCRE2INCDIR="%vcpkg%\include" ^
    PCRE2LIBDIR="%vcpkg%\lib" ^
    TLS=openssl ^
    TLSINCDIR="%vcpkg%\include" ^
    TLSLIBDIR="%vcpkg%\lib" ^
    LIBS="$(LIBS) Crypt32.lib" ^
    all
```

5\. Compile o agent do Zabbix executando o script:

```bash
build.bat
```

Após a compilação, os binários dos componentes do Zabbix estarão localizados em `C:\Zabbix\zabbix-7.0.0\bin\win64`.
O arquivo de configuração do agent do Zabbix está localizado em `C:\Zabbix\zabbix-7.0.0\conf`.

Para executar o agent, copie o `zabbix_agent.exe` e seu arquivo de configuração para uma pasta dedicada (por exemplo, `C:\Zabbix\agent`) e, em seguida, execute o agent:

```bash
mkdir C:\Zabbix\agent
copy C:\Zabbix\zabbix-7.0.0\bin\win64\zabbix_agent.exe C:\Zabbix\agent\
copy C:\Zabbix\zabbix-7.0.0\conf\zabbix_agent.win.conf C:\Zabbix\agent\

C:\Zabbix\agent\zabbix_agent.exe -c C:\Zabbix\agent\zabbix_agent.win.conf
```

[comment]: # ({/a4b61281-64b89bd5})

[comment]: # ({1d8e6850-38b2a0ed})
#### Compilando o agent Zabbix manualmente

::: noteimportant
Este método de compilação do agent Zabbix é adequado para usuários que precisam de controle total sobre o ambiente de compilação ou estão em um ambiente restrito onde [usar o vcpkg](#building-zabbix-agent-with-vcpkg) não é possível.
:::

Esta seção contém instruções para compilar o agent Zabbix manualmente, o que inclui instalar as ferramentas de compilação e dependências necessárias (Perl, OpenSSL, PCRE2) e, em seguida, compilar o agent.

[comment]: # ({/1d8e6850-38b2a0ed})

[comment]: # ({d142cc7d-d16ab3c3})
##### Instalando ferramentas de compilação

1\. Baixe e instale o [Build Tools for Visual Studio 2022](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022).
Durante a instalação, certifique-se de selecionar a carga de trabalho *Desenvolvimento de área de trabalho com C++*, que inclui as ferramentas necessárias para compilar o agent manualmente:

- Compilador C (Microsoft Visual C++)
- Ferramenta de linha de comando NMake
- Prompt de comando de ferramentas nativas x64

[comment]: # ({/d142cc7d-d16ab3c3})

[comment]: # ({06ed3e73-0109493f})
##### Instalando o OpenSSL

::: noteclassic
Para compilar o agent do Zabbix sem suporte a TLS, vá para a seção [Instalando o PCRE2](#installing-pcre2).
:::

1\. Baixe e instale o [Strawberry Perl](https://strawberryperl.com/) (disponível como instalador MSI).
Durante a instalação, certifique-se de especificar `C:\Zabbix\Strawberry` como a pasta de instalação.

2\. Instale o módulo Perl `Text::Template`:

```bash
cpanm Text::Template
```

3\. Verifique se o Netwide Assembler (NASM; necessário para compilar o OpenSSL) foi compilado durante a instalação do Strawberry Perl:

```bash
nasm -v
# NASM version 2.16.01 compiled on May  3 2024
```

Se o NASM não estiver compilado, instale-o manualmente. Para mais informações, consulte a [documentação do NASM](https://www.nasm.us/docs.php).

4\. Baixe o [arquivo de origem do OpenSSL](https://openssl-library.org/source/) e extraia-o para `C:\Zabbix\openssl-3.5.0`.

5\. Navegue até o diretório extraído e configure o OpenSSL, por exemplo:

```bash
cd C:\Zabbix\openssl-3.5.0
perl Configure VC-WIN64A no-shared no-capieng no-winstore no-srp no-gost no-dgram no-dtls1-method no-dtls1_2-method --api=1.1.0 --prefix="C:\Program Files\Zabbix\x64\OpenSSL" --openssldir="C:\Program Files\Zabbix\x64\OpenSSL"
```

::: noteimportant
Se você escolher um diretório personalizado para o OpenSSL ao compilar o agent do Zabbix no Windows (por exemplo, `C:\zabbix` ou `C:\openssl-64bit`), certifique-se de revogar o acesso de gravação de usuários não administradores a esse diretório.
Caso contrário, o agent carregará as configurações SSL de um caminho que pode ser modificado por usuários sem privilégios, resultando em uma potencial vulnerabilidade de segurança.
:::

- A opção `no-shared` faz com que as bibliotecas estáticas libcrypto.lib e libssl.lib do OpenSSL sejam autossuficientes, de modo que os binários do Zabbix incluam o OpenSSL sem precisar de DLLs externas.
  Isso significa que os binários do Zabbix podem ser copiados para outras máquinas Windows sem as bibliotecas OpenSSL; no entanto, quando uma nova versão de correção de bugs do OpenSSL for lançada, o agent do Zabbix precisará ser recompilado.
- Sem a opção `no-shared`, o Zabbix depende das DLLs do OpenSSL em tempo de execução.
  Isso significa que as atualizações do OpenSSL podem não exigir a recompilação do agent do Zabbix; no entanto, ao copiá-lo para outras máquinas, as DLLs do OpenSSL também devem ser copiadas.

Para mais informações sobre outras opções de configuração do OpenSSL, consulte a [documentação do OpenSSL](https://github.com/openssl/openssl/blob/master/INSTALL.md#configuration-options).

6\. Compile o OpenSSL e execute os testes (observe que isso pode levar algum tempo):

::: noteimportant
Execute os testes sem privilégios administrativos; caso contrário, isso pode levar a resultados inesperados ou riscos de segurança.
Se alguns testes falharem, consulte a [documentação do OpenSSL](https://github.com/openssl/openssl/blob/master/test/README.md) para solução de problemas.
:::

```bash
nmake
nmake test
...
All tests successful.
Files=325, Tests=3101, 822 wallclock secs ( 4.81 usr +  0.81 sys =  5.62 CPU)
Result: PASS
```

7\. Instale o OpenSSL:

```bash
nmake install
```

Para instalar apenas os componentes de software (bibliotecas, arquivos de cabeçalho, mas sem documentação), você pode usar `nmake install_sw`.

[comment]: # ({/06ed3e73-0109493f})

[comment]: # ({f9626701-22b944ad})
##### Instalando o PCRE2

1\. Baixe e instale o [CMake](https://cmake.org/download/) (disponível como instalador MSI).
Durante a instalação, certifique-se de especificar `C:\Zabbix\CMake` como a pasta de instalação e selecione a opção *Add CMake to the PATH environment variable*.

2\. Baixe o [arquivo de origem do PCRE2](https://github.com/PCRE2Project/pcre2/releases/latest) e extraia-o para `C:\Zabbix\pcre2-10.45`.

3\. Crie um diretório `build` no diretório extraído do PCRE2 e navegue até ele:

```bash
mkdir C:\Zabbix\pcre2-10.45\build
cd C:\Zabbix\pcre2-10.45\build
```

4\. Configure o PCRE2:

```bash
cmake -G "NMake Makefiles" -DPCRE_SUPPORT_UNICODE_PROPERTIES=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="C:\Program Files\Zabbix\x64\PCRE2" "C:\Zabbix\pcre2-10.45"
```

::: noteclassic
Se ocorrerem erros, recomenda-se excluir o cache do CMake antes de tentar repetir o processo de build do CMake.
O cache (`CMakeCachecache.txt`) pode ser localizado no diretório build do diretório extraído do PCRE2.
:::

5\. Compile o PCRE2 usando o NMake:

```bash
nmake
```

6\. Instale o PCRE2:

```bash
cmake --install .
```

[comment]: # ({/f9626701-22b944ad})

[comment]: # ({5c7d77b2-30b6b8b5})
##### Compilando o agent do Zabbix

1\. Baixe o [arquivo fonte do Zabbix](https://www.zabbix.com/download_sources#70LTS) e extraia-o para `C:\Zabbix\zabbix-7.0.0`.

Se você precisar gerar um arquivo fonte a partir do repositório de código-fonte bruto (por exemplo, para aplicar patches personalizados ou compilar a partir do código-fonte mais recente), execute os seguintes comandos em uma máquina **Linux**:

```bash
git clone https://git.zabbix.com/scm/zbx/zabbix.git
cd zabbix
./bootstrap.sh
./configure --enable-agent --enable-ipv6 --prefix=`pwd`
make dist
```

Isso criará um arquivo fonte, que pode então ser copiado para uma máquina Windows.

2\. Navegue até o diretório de compilação do Zabbix e compile o agent do Zabbix (ou outros componentes);
certifique-se de especificar corretamente os diretórios onde o OpenSSL e o PCRE2 estão instalados:

```bash
cd C:\Zabbix\zabbix-7.0.0\build\win32\project

# Com suporte a TLS:
nmake /K -f Makefile_agent PCRE2INCDIR="C:\Program Files\Zabbix\x64\PCRE2\include" PCRE2LIBDIR="C:\Program Files\Zabbix\x64\PCRE2\lib" TLS=openssl TLSINCDIR="C:\Program Files\Zabbix\x64\OpenSSL\include" TLSLIBDIR="C:\Program Files\Zabbix\x64\OpenSSL\lib"
nmake /K -f Makefile_get PCRE2INCDIR="C:\Program Files\Zabbix\x64\PCRE2\include" PCRE2LIBDIR="C:\Program Files\Zabbix\x64\PCRE2\lib" TLS=openssl TLSINCDIR="C:\Program Files\Zabbix\x64\OpenSSL\include" TLSLIBDIR="C:\Program Files\Zabbix\x64\OpenSSL\lib"
nmake /K -f Makefile_sender PCRE2INCDIR="C:\Program Files\Zabbix\x64\PCRE2\include" PCRE2LIBDIR="C:\Program Files\Zabbix\x64\PCRE2\lib" TLS=openssl TLSINCDIR="C:\Program Files\Zabbix\x64\OpenSSL\include" TLSLIBDIR="C:\Program Files\Zabbix\x64\OpenSSL\lib"

# Sem suporte a TLS:
nmake /K -f Makefile_agent PCRE2INCDIR="C:\Program Files\Zabbix\x64\PCRE2\include" PCRE2LIBDIR="C:\Program Files\Zabbix\x64\PCRE2\lib"
nmake /K -f Makefile_get PCRE2INCDIR="C:\Program Files\Zabbix\x64\PCRE2\include" PCRE2LIBDIR="C:\Program Files\Zabbix\x64\PCRE2\lib"
nmake /K -f Makefile_sender PCRE2INCDIR="C:\Program Files\Zabbix\x64\PCRE2\include" PCRE2LIBDIR="C:\Program Files\Zabbix\x64\PCRE2\lib"
```

Após a compilação, os binários dos componentes do Zabbix estarão localizados em `C:\Zabbix\zabbix-7.0.0\bin\win64`.
O arquivo de configuração do agent do Zabbix está localizado em `C:\Zabbix\zabbix-7.0.0\conf`.

Para executar o agent, copie `zabbix_agent.exe` e seu arquivo de configuração para uma pasta dedicada (por exemplo, `C:\Zabbix\agent`) e, em seguida, execute o agent:

```bash
mkdir C:\Zabbix\agent
copy C:\Zabbix\zabbix-7.0.0\bin\win64\zabbix_agentd.exe C:\Zabbix\agent\
copy C:\Zabbix\zabbix-7.0.0\conf\zabbix_agentd.win.conf C:\Zabbix\agent\

C:\Zabbix\agent\zabbix_agentd.exe -c C:\Zabbix\agent\zabbix_agentd.win.conf -f
```

[comment]: # ({/5c7d77b2-30b6b8b5})
