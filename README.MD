<!--
DOX-OS — projeto acadêmico de código fechado.
  Copyright © 2026 — Titular do projeto DOX-OS. Todos os direitos reservados.
  SPDX-License-Identifier: LicenseRef-DOX-OS-Academic-Restrictive-1.0
  Uso permitido somente para fins acadêmicos e de estudo, sem finalidade comercial, conforme LICENSE.md.
  É proibido, sem autorização prévia, específica e por escrito do titular: uso comercial, distribuição,
  modificação, obras derivadas, engenharia reversa, uso em produção e acesso ou divulgação do código-fonte.
  Componentes de terceiros permanecem sujeitos às respectivas licenças.
-->

# DOX-OS 1.0

**Sistema operacional acadêmico de código fechado para x86-64.**

O DOX-OS é um sistema operacional experimental criado para estudo,
ensino e pesquisa acadêmica. Ele combina um núcleo próprio, um
ambiente gráfico VGA inspirado no Windows 3.11, processos protegidos
por memória, uma camada ampla de compatibilidade POSIX, programação
em C e C++, Lua 5.4.9, um compilador C/C++ executado dentro do
próprio sistema e uma consola de recuperação em estilo DOS.

Este é o documento público unificado do projeto. Ele descreve o
comportamento do sistema, suas interfaces públicas, comandos,
limitações e condições de uso. **O código-fonte do DOX-OS não faz
parte da distribuição pública e não é exposto neste documento.**
Somente declarações de API, constantes, estruturas públicas, comandos
e comportamentos observáveis são documentados. Ele ainda apresenta limitação gráfica.

> **Aviso importante:** o DOX-OS é software proprietário, de código
> fechado, destinado exclusivamente a fins acadêmicos e de estudo.
> Qualquer uso comercial é proibido sem autorização prévia, expressa
> e por escrito do titular do projeto. Consulte a
> [Licença Acadêmica Restritiva do DOX-OS](LICENSE.md), também
> reproduzida no final deste documento. Em caso de divergência,
> prevalece o arquivo `LICENSE.md`.

## Sumário

- [Visão geral](#visão-geral)
- [Estado do projeto e acesso ao código-fonte](#estado-do-projeto-e-acesso-ao-código-fonte)
- [Requisitos e compatibilidade](#requisitos-e-compatibilidade)
- [Inicialização e mídias](#inicialização-e-mídias)
- [Ambiente gráfico](#ambiente-gráfico)
- [Prompt POSIX](#prompt-posix)
- [Consola de recuperação estilo DOS](#consola-de-recuperação-estilo-dos)
- [Arquitetura e comportamento do sistema](#arquitetura-e-comportamento-do-sistema)
- [Sistema de arquivos e caminhos](#sistema-de-arquivos-e-caminhos)
- [Programação em C e C++](#programação-em-c-e-c)
- [API nativa em C](#api-nativa-em-c)
- [API de janelas e desenho](#api-de-janelas-e-desenho)
- [API em C++](#api-em-c)
- [Contrato de chamadas de sistema](#contrato-de-chamadas-de-sistema)
- [Compatibilidade POSIX](#compatibilidade-posix)
- [Lua](#lua)
- [Compilador interno](#compilador-interno)
- [Programas e exemplos incluídos](#programas-e-exemplos-incluídos)
- [Limitações conhecidas](#limitações-conhecidas)
- [Segurança e responsabilidade no uso](#segurança-e-responsabilidade-no-uso)
- [Componentes de terceiros](#componentes-de-terceiros)
- [Licença Acadêmica Restritiva do DOX-OS](#licença-acadêmica-restritiva-do-dox-os)

## Visão geral

O DOX-OS foi concebido como um sistema completo para experimentação
acadêmica em sistemas operacionais, interfaces gráficas, linguagens
de programação e compatibilidade de software.

Suas principais características são:

- núcleo próprio para computadores e máquinas virtuais x86-64;
- inicialização por mídia óptica, máquina virtual ou pendrive USB;
- ambiente gráfico VGA de **640×480 pixels e 16 cores**;
- Gerenciador de Programas em estilo Windows 3.11;
- servidor gráfico executado como processo separado e protegido;
- aplicações executadas em processos isolados, cada uma com seu
  próprio espaço de endereçamento;
- escalonamento preemptivo, de modo que um programa em laço infinito
  não monopoliza o processador;
- isolamento de falhas: um acesso inválido de memória encerra, em
  regra, somente o processo responsável;
- API gráfica em C e C++ com nomes em português brasileiro;
- camada ampla de compatibilidade POSIX para programas em C;
- interpretador e compilador de bytecode do Lua 5.4.9;
- módulo gráfico `dox` para programas Lua;
- compilador C/C++ que pode ser executado dentro do DOX-OS;
- sistema de arquivos FAT32 gravável;
- persistência opcional em pendrive USB, de até **4 GiB**;
- prompt de comandos com comportamento inspirado em sistemas POSIX;
- consola de texto em estilo DOS para recuperação e administração;
- documentação e mensagens do sistema predominantemente em pt-BR.

O DOX-OS não é Windows, não é Linux e não executa nativamente
programas binários desses sistemas. A compatibilidade oferecida é
principalmente de **código-fonte e comportamento de API**: programas
em C, C++, POSIX e Lua precisam ser compilados ou preparados para o
DOX-OS.

## Estado do projeto e acesso ao código-fonte

O DOX-OS é um **projeto acadêmico de código fechado**.

Isso significa que:

1. o código-fonte não é público;
2. o recebimento de uma imagem executável, de cabeçalhos de API, de
   documentação ou de qualquer outro material não concede acesso ao
   código-fonte;
3. nenhuma parte deste README deve ser interpretada como liberação do
   código-fonte;
4. o acesso ao código, quando houver, depende de análise prévia e de
   autorização específica, expressa e por escrito;
5. uma autorização de acesso ao código não implica autorização de
   uso comercial, redistribuição, publicação ou criação de obras
   derivadas.

### Solicitação de análise para acesso ao código

Instituições de ensino, pesquisadores e estudantes podem solicitar
análise para eventual acesso acadêmico ao código-fonte pelo canal
oficial indicado pelo titular na distribuição autorizada do projeto.

A solicitação deve informar, no mínimo:

- nome completo do solicitante;
- instituição de ensino ou pesquisa, quando aplicável;
- vínculo acadêmico do solicitante;
- finalidade acadêmica detalhada;
- partes do sistema que se pretende estudar;
- período pretendido de acesso;
- pessoas que teriam acesso ao material;
- forma de armazenamento e proteção do material;
- resultados acadêmicos esperados;
- declaração de que não haverá uso comercial.

O titular pode aprovar, recusar, limitar ou condicionar o acesso,
sem obrigação de justificar a decisão. Se o acesso for concedido,
ele será pessoal, temporário, intransferível e limitado à finalidade
aprovada. O material deverá ser mantido sob confidencialidade e
deverá ser devolvido ou apagado ao término da autorização, conforme
as condições estabelecidas.

## Requisitos e compatibilidade

### Plataforma suportada

O DOX-OS 1.0 foi projetado para:

- processador ou máquina virtual **x86-64**;
- inicialização **BIOS** ou **UEFI em modo CSM/legado**;
- vídeo VGA compatível com o modo gráfico 640×480×16;
- teclado PS/2 ou teclado USB compatível com o controlador UHCI;
- rato PS/2;
- armazenamento ATA compatível ou armazenamento USB por UHCI;
- pelo menos **256 MiB de RAM** recomendados para uso confortável
  do ambiente gráfico e das aplicações.

### Plataformas e recursos não suportados

A versão 1.0 não oferece suporte a:

- UEFI puro, sem CSM ou modo legado;
- Secure Boot;
- ARM, RISC-V ou outras arquiteturas;
- controladores USB OHCI, EHCI ou xHCI;
- concentradores USB;
- NVMe ou AHCI;
- rede cabeada ou sem fio;
- sockets de rede;
- aceleração gráfica;
- resoluções diferentes de 640×480 no ambiente gráfico;
- programas DOS de 16 bits nos formatos `.COM` e `.EXE`;
- programas binários de Windows ou Linux;
- carregamento dinâmico de bibliotecas compartilhadas.

Em computadores somente com USB 3/xHCI, o firmware pode conseguir
carregar a etapa inicial de boot, mas o DOX-OS pode não reconhecer o
teclado ou o armazenamento USB depois de assumir o controle da
máquina.

## Inicialização e mídias

### ISO única

O DOX-OS é distribuído em uma única imagem ISO híbrida, capaz de
inicializar:

- a partir de CD ou DVD;
- em uma máquina virtual;
- gravada diretamente em um pendrive USB;
- por meio do instalador acadêmico autorizado, quando a persistência
  for desejada.

A ISO contém o núcleo, o ambiente gráfico e os programas do sistema.
Não é necessário anexar um disco de dados separado para que o sistema
inicie.

Exemplo de execução em máquina virtual:

```sh
qemu-system-x86_64 -cdrom dox-os.iso -boot d -m 256M
```

### Comportamento sem persistência

Quando a ISO é executada sozinha, sem um volume persistente
apropriado, o sistema embutido é apresentado como unidade **C: em
memória**.

Nesse modo:

- os programas incluídos ficam disponíveis;
- arquivos podem ser criados e alterados durante a sessão;
- as alterações desaparecem ao desligar ou reiniciar;
- o modo é adequado para demonstração, estudo e testes rápidos.

### Persistência em pendrive USB

O instalador autorizado prepara um pendrive com duas partições:

| Partição | Finalidade |
|---|---|
| 1 | Imagem inicializável do DOX-OS |
| 2 | Persistência FAT32 identificada como `DOXOS`, de até 4 GiB |

Quando o sistema é iniciado por esse pendrive, a partição de
persistência é montada como unidade **C:**. Programas, scripts e
arquivos gravados nela permanecem disponíveis nos próximos boots.

Se o pendrive tiver menos espaço livre, a persistência será menor
que 4 GiB. O espaço restante do dispositivo, quando houver, não é
utilizado pelo DOX-OS.

### Instalador USB

O instalador é escrito em Python e utiliza somente a biblioteca
padrão do Python 3. Ele foi projetado para aceitar **somente unidades
USB removíveis**.

Por segurança, o instalador:

- lista as unidades USB removíveis reconhecidas;
- recusa discos internos;
- recusa o disco do sistema;
- recusa partições soltas como destino;
- mostra o dispositivo selecionado antes da gravação;
- exige a digitação de `APAGAR` para confirmar a operação;
- limita a persistência a 4096 MiB;
- verifica o resultado básico da instalação ao final.

> **Atenção:** a instalação apaga o conteúdo do pendrive selecionado.
> Faça cópia de segurança antes de continuar e confira cuidadosamente
> o dispositivo escolhido.

Exemplos de uso, supondo que a ISO e o instalador estejam na mesma
pasta:

```sh
# Linux: listar dispositivos aceitos
python3 instalar_no_usb.py --listar

# Linux: instalar em /dev/sdb
sudo python3 instalar_no_usb.py --dispositivo /dev/sdb
```

```bat
:: Windows, em terminal executado como administrador
py instalar_no_usb.py --listar
py instalar_no_usb.py --dispositivo 2
```

```sh
# macOS: listar dispositivos aceitos
python3 instalar_no_usb.py --listar

# macOS: instalar em /dev/disk2
sudo python3 instalar_no_usb.py --dispositivo /dev/disk2
```

Opções públicas do instalador:

| Opção | Comportamento |
|---|---|
| `--iso caminho` | Informa explicitamente o caminho da ISO |
| `--listar` | Lista somente as unidades USB removíveis aceitas |
| `--dispositivo destino` | Seleciona o pendrive de destino |
| `--persistencia-mib N` | Define a persistência entre 64 e 4096 MiB |
| `--manter-persistencia` | Regrava a parte inicializável e preserva uma persistência `DOXOS` existente |
| `--simular` | Valida o destino e mostra o leiaute sem gravar |
| `--confirmar-apagar` | Dispensa a pergunta interativa de confirmação |
| `--imagem arquivo` | Cria um arquivo de imagem para teste em máquina virtual |
| `--tamanho-total-mib N` | Define o tamanho total do arquivo criado por `--imagem` |

A opção `--confirmar-apagar` deve ser usada somente quando o destino
já tiver sido conferido. Ela não transforma um disco interno em um
destino aceito.

### Menu de inicialização

O menu de boot oferece, em regra:

1. inicialização normal, com ambiente gráfico;
2. inicialização de recuperação, somente com a consola de texto.

A entrada de recuperação é útil quando o modo gráfico não responde
adequadamente em determinado equipamento ou máquina virtual.

## Ambiente gráfico

Após a inicialização normal, o DOX-OS abre um ambiente gráfico em
VGA 640×480 com 16 cores, inspirado no Windows 3.11. Ele possui área
de trabalho, Gerenciador de Programas, janelas móveis, ícones,
menus, terminais gráficos, gerenciador de arquivos, visualizador de
texto e relógio.

O ambiente gráfico não é parte interna inseparável do núcleo. Ele é
executado como um processo protegido separado. As aplicações também
são processos separados e não possuem acesso direto à memória ou às
portas da placa VGA.

### Programas do Gerenciador de Programas

| Item | Comportamento |
|---|---|
| Lua | Abre o interpretador Lua em um terminal gráfico |
| Lua Janela | Executa a demonstração gráfica em Lua |
| Prompt | Abre o prompt de comandos POSIX |
| Compilador | Abre um terminal preparado para o compilador interno |
| Arquivos | Navega pelos volumes, abre textos e executa programas |
| Desenho | Demonstração gráfica em C |
| Janela C++ | Demonstração gráfica em C++ |
| Sobre | Mostra informações sobre o DOX-OS |
| Sair | Encerra o ambiente gráfico e retorna à consola de texto |

### Interação com janelas e ícones

- Um clique seleciona um ícone.
- Um duplo clique ou a tecla Enter abre o item selecionado.
- As setas do teclado navegam pelos ícones.
- Janelas podem ser movidas pela barra de título.
- Janelas podem ser minimizadas, maximizadas e restauradas.
- Um duplo clique na barra de título alterna a maximização.
- O menu da janela oferece operações de restauração, movimento,
  tamanho, minimização, maximização e fechamento.
- `Alt+Tab` alterna entre janelas.
- `Alt+F4` solicita o fechamento da janela ativa.
- `Ctrl+Esc` traz o Gerenciador de Programas para a frente.
- `Esc` fecha menus abertos.
- Janelas minimizadas são representadas na parte inferior da área de
  trabalho.

Os menus do Gerenciador de Programas permitem abrir itens, organizar
janelas em cascata ou lado a lado, minimizar ou restaurar janelas,
consultar ajuda e sair do ambiente.

### Terminais gráficos

Programas de linha de comando podem ser executados em janelas de
terminal. Os terminais oferecem:

- rolagem do histórico exibido;
- cursor piscante;
- entrada por teclado;
- `Ctrl+C` para interromper o processo em primeiro plano;
- `Ctrl+Z` para suspender o processo em primeiro plano;
- fechamento da janela com sinalização apropriada ao processo;
- permanência da janela após o término do programa, mostrando seu
  código de saída.

### Gerenciador de arquivos e textos

O gerenciador de arquivos permite navegar pela unidade principal,
abrir pastas, executar programas `.ELF`, executar scripts `.LUA` e
visualizar arquivos de texto.

Limites atuais da interface:

- até 160 entradas exibidas por pasta;
- visualização de textos de até 256 KiB;
- sem seleção e cópia de texto nos terminais;
- sem suporte à roda do rato;
- sem arrastar ícones para reorganizar o grupo.

## Prompt POSIX

O Prompt é o interpretador de comandos usado nos terminais gráficos.
Ele oferece comportamento inspirado em shells POSIX, dentro dos
limites do DOX-OS.

Comandos internos disponíveis:

| Comando | Comportamento |
|---|---|
| `cd [diretório]` | Muda o diretório atual |
| `pwd` | Mostra o diretório atual |
| `ls [caminho]` ou `dir [caminho]` | Lista arquivos e diretórios |
| `cat arquivo` ou `type arquivo` | Mostra o conteúdo de um arquivo |
| `echo texto` | Escreve texto; `-n` omite a nova linha |
| `set [NOME=valor]` | Lista ou define variáveis |
| `export NOME=valor` | Define variável para processos filhos |
| `unset NOME` | Remove uma variável |
| `kill [-sinal] pid` | Envia um sinal a um processo |
| `ps` | Lista processos |
| `clear` ou `limpar` | Limpa o terminal |
| `ajuda` ou `help` | Mostra a ajuda |
| `exit [n]` ou `sair [n]` | Sai do prompt |

O Prompt também aceita:

- execução de programas pelo nome;
- execução de scripts `.lua`;
- redirecionamento de entrada com `<`;
- redirecionamento de saída com `>` e `>>`;
- canalização entre comandos com `|`;
- execução em segundo plano com `&`;
- aspas;
- expansão de variáveis com `$VAR`;
- expansão do último estado com `$?`.

## Consola de recuperação estilo DOS

Ao sair do ambiente gráfico, ou ao escolher a entrada de recuperação
no menu de boot, o DOX-OS apresenta uma consola de texto em estilo
DOS. Ela é a principal via de recuperação quando o ambiente gráfico
não está disponível.

O comando `GUI` abre novamente o ambiente gráfico. Os nomes
`AMBIENTE` e `WIN` também podem ser usados para essa finalidade.

Comandos e comportamentos disponíveis incluem:

| Área | Comandos |
|---|---|
| Ajuda e sistema | `AJUDA`, `SOBRE`, `MEMORIA`, `DATA`, `HORA`, `REINICIAR`, `DESLIGAR`, `LIMPAR` |
| Arquivos | `DIR`, `CD`, `MD`, `RD`, `DEL`, `COPY`, `REN`, `TIPO`, `MOSTRAR`, `ARVORE`, `PROCURAR`, `COMPARAR`, `ATRIB` |
| Volumes | `VOL`, `ROTULO`, `VERIFICAR`, `FORMATAR` |
| Ambiente | `ECO`, `DEFINIR`, `CAMINHO`, `CONVITE` |
| Processos e tarefas | `PROCESSOS`, `TAREFAS`, `TRAVAR`, `SUSPENDER`, `RETOMAR` |
| Hardware | `USB`, `PCI`, `DISCO` |
| Ambiente gráfico | `GUI`, `AMBIENTE`, `WIN` |

Também são aceitos diversos apelidos clássicos do DOS, como `CLS`,
`VER`, `TYPE`, `ECHO`, `MEM`, `DATE`, `TIME`, `CHDIR`, `MKDIR`,
`RMDIR`, `ERASE`, `RENAME`, `ATTRIB`, `TREE`, `FIND`, `FC`, `CHKDSK`,
`FORMAT`, `SET`, `PATH`, `PROMPT`, `PAUSE` e `EXIT`.

A consola aceita:

- redirecionamento com `>` e `>>`;
- canalização para comandos de filtro e paginação;
- arquivos de lote `.BAT`;
- parâmetros de lote, como `%1`;
- comandos de lote como `GOTO` e `IF EXIST`;
- execução de programas `.ELF` pelo nome;
- execução de scripts `.LUA` pelo nome;
- inicialização por `AUTOEXEC.BAT`, quando presente.

Comandos destrutivos, como formatação e exclusão, devem ser usados
com cautela. A consola pode apagar ou alterar arquivos dos volumes
montados.

## Arquitetura e comportamento do sistema

Esta seção descreve somente o comportamento arquitetural público do
DOX-OS. Ela não documenta sua implementação interna.

### Separação entre núcleo, ambiente e aplicações

O sistema é organizado em três níveis de execução:

1. **Núcleo:** responsável por escalonamento, memória, arquivos,
   dispositivos, processos, sinais, terminais, janelas e chamadas de
   sistema.
2. **Servidor gráfico:** processo protegido responsável por compor a
   área de trabalho e apresentar o quadro final na VGA.
3. **Aplicações:** processos protegidos que utilizam APIs públicas,
   sem acesso direto ao núcleo ou ao hardware gráfico.

Somente o servidor gráfico registrado pode solicitar o modo gráfico,
acessar a abertura VGA e utilizar as portas VGA autorizadas pelo
núcleo. Aplicações comuns que tentem utilizar essas operações são
recusadas.

Se o servidor gráfico terminar ou falhar, o núcleo restaura o modo de
texto e devolve o controle à consola de recuperação.

### Proteção de memória

Cada processo possui seu próprio espaço de endereçamento. Um processo
não pode, por meio das interfaces normais:

- ler a memória de outro processo;
- escrever na memória de outro processo;
- acessar diretamente a memória do núcleo;
- desenhar na janela de outro processo;
- acessar diretamente a VGA;
- executar instruções privilegiadas;
- acessar portas de entrada e saída.

Páginas podem ser alocadas sob demanda. No `fork`, pai e filho
compartilham inicialmente páginas por cópia sob demanda
(copy-on-write): uma página só é duplicada quando um dos processos
precisa alterá-la.

Superfícies de janela são uma exceção controlada: a mesma superfície
é visível somente para o processo dono da janela e para o servidor
gráfico.

### Escalonamento

O escalonamento é **preemptivo** e orientado por temporizador. Um
programa que entra em laço infinito perde o processador para outras
tarefas e pode ser encerrado por sinal.

O comportamento geral inclui:

- prioridades fixas;
- rodízio entre tarefas de mesma prioridade;
- bloqueio de tarefas que aguardam arquivo, canal, terminal, evento
  ou outro recurso;
- preservação do estado de ponto flutuante e vetorial entre trocas de
  contexto;
- até 64 tarefas ou fios no sistema.

O DOX-OS não deve ser tratado como um sistema operacional de tempo
real certificado. Políticas POSIX de tempo real podem ser consultadas
por compatibilidade, mas não oferecem garantias rígidas de latência.

### Processos, fios e comunicação

O sistema oferece:

- criação de processos;
- substituição da imagem de um processo;
- espera pelo término de processos filhos;
- grupos de processos e sessões básicas;
- fios de execução;
- mutexes, variáveis de condição, travas giratórias e semáforos sem
  nome;
- canais de comunicação entre processos;
- sinais;
- mensagens internas para janelas, terminais e eventos;
- superfícies gráficas compartilhadas de forma controlada;
- arquivos como meio de troca de dados.

Não há memória compartilhada POSIX genérica nem semáforos POSIX com
nome.

### Terminais e sinais de controle

Terminais gráficos e a consola de texto são apresentados aos
programas como descritores comuns. O comportamento inclui modo
canônico, modo bruto, eco, edição básica de linha e sinais de
controle.

Exemplos:

- `Ctrl+C` envia `SIGINT` ao grupo em primeiro plano;
- `Ctrl+Z` envia `SIGTSTP`;
- `Ctrl+D` pode indicar fim de entrada no modo canônico;
- fechar um terminal envia `SIGHUP` ao processo associado.

### Falhas de aplicações

Quando uma aplicação acessa memória inválida, executa uma instrução
inválida ou realiza uma operação aritmética inválida, o sistema pode
converter a falha no sinal correspondente, como `SIGSEGV`, `SIGILL`
ou `SIGFPE`.

Se não houver tratador instalado, somente o processo faltoso é
encerrado. Seus descritores, janelas, terminais e recursos de memória
são liberados, e o processo pai pode obter seu estado de término.

### Limites operacionais principais

| Recurso | Limite atual |
|---|---:|
| Processos | 32 |
| Fios/tarefas | 64 |
| Descritores por processo | 64 |
| Canais | 32 |
| Terminais | 16 |
| Janelas | 32 |
| Região de programa por processo | 64 MiB |
| Pilha de usuário por processo | 4 MiB |
| Tela gráfica | 640×480, 16 cores |
| Persistência USB | até 4 GiB |

## Sistema de arquivos e caminhos

Os volumes de dados utilizam FAT32 gravável e nomes no formato
clássico **8.3**: até oito caracteres no nome, um ponto e até três
caracteres na extensão.

### Unidades

O comportamento geral de montagem é:

- um volume ATA FAT32, quando presente, é montado como **C:**;
- um volume USB pode ser montado como **D:** quando já existe C:;
- quando não há volume ATA e existe uma persistência USB válida, ela
  é montada como **C:**;
- quando nenhum volume persistente apropriado está disponível, a ISO
  pode fornecer C: em memória;
- os programas do sistema ficam normalmente em `\PROGRAMA`;
- componentes do ambiente ficam normalmente em `\DOX`.

### Caminhos POSIX

| Caminho | Significado |
|---|---|
| `/c/...` | Unidade C: |
| `/d/...` | Unidade D:, quando presente |
| `/...` | Raiz da unidade atual do processo |
| `arquivo.txt` | Arquivo relativo ao diretório atual |
| `pasta/arquivo.txt` | Caminho relativo |
| `C:\PROGRAMA\LUA.ELF` | Caminho em estilo DOS |
| `/dev/null` | Dispositivo nulo |
| `/dev/zero` | Dispositivo de zeros |
| `/dev/tty` | Terminal associado |
| `/dev/console` | Consola do sistema |

### Regras de nomes

- Cada componente precisa caber no formato 8.3.
- Nomes longos demais são recusados; eles não são truncados em
  silêncio.
- O disco armazena nomes em maiúsculas.
- A busca ignora diferenças entre maiúsculas e minúsculas.
- Listagens POSIX apresentam os nomes em minúsculas.
- Não há links simbólicos nem links duros.
- Não há permissões multiusuário completas.
- O atributo de somente leitura do FAT32 é reconhecido.

Exemplos de nomes válidos:

```text
OLA.ELF
JANELA.C
JANELA.LUA
TESTE.TXT
PROGRAMA
```


## Programação em C e C++

Programas do DOX-OS são executáveis ELF64 de 64 bits, executados como
processos protegidos. Eles não chamam funções internas do núcleo:
toda comunicação com o sistema ocorre por APIs públicas e chamadas
de sistema.

Há duas formas principais de produzir programas:

1. **Compilação externa autorizada:** em um computador de
   desenvolvimento, usando as ferramentas e cabeçalhos fornecidos
   para estudo acadêmico.
2. **Compilação interna:** dentro do próprio DOX-OS, usando o
   compilador incluído no sistema.

O acesso a cabeçalhos, bibliotecas e ferramentas de desenvolvimento
não concede acesso ao código-fonte do DOX-OS nem autorização de uso
comercial.

### Português e inglês nas APIs

A mistura de idiomas é intencional:

| Elemento | Idioma | Exemplos |
|---|---|---|
| API nativa do DOX-OS | pt-BR | `principal`, `escrever_texto`, `janela_criar`, `COR_PRATA`, `doxos::Janela` |
| Linguagens C e C++ | inglês | `int`, `if`, `while`, `return`, `class`, `template` |
| Biblioteca padrão C | inglês | `printf`, `malloc`, `fopen`, `strlen` |
| Biblioteca padrão C++ | inglês | `std::string`, `std::vector`, `std::cout` |
| POSIX | inglês | `open`, `read`, `fork`, `pthread_create` |
| Lua | inglês | `print`, `string.format`, `io.open` |
| Módulo gráfico do Lua | pt-BR | `dox.janela`, `janela:apresentar`, `dox.COR_AZUL` |

Os identificadores nativos em pt-BR não usam acentos. Textos
exibidos, mensagens e documentação podem usar acentuação normal.

### Pontos de entrada

Programas nativos podem usar `principal`. Programas portáveis podem
usar `main`. Se ambos forem definidos, `principal` tem prioridade;
portanto, um programa não deve definir os dois.

Declarações públicas:

```c
int principal(int quantidade_de_argumentos, char **argumentos);
int main(int argc, char **argv, char **envp);
```

Nos dois casos:

- o primeiro argumento é o nome do programa;
- os argumentos seguintes vêm da linha de comando;
- o valor retornado é o código de saída do processo.

### Cabeçalhos públicos

Cabeçalhos nativos:

| Cabeçalho | Conteúdo público |
|---|---|
| `<doxos.h>` | Entrada nativa, texto, tempo, arquivos simples, informações e processos |
| `<doxos/janela.h>` | Janelas, eventos, cores e desenho |
| `<doxos/vga.h>` | Interface reservada ao servidor gráfico |
| `<doxos/chamadas.h>` | Contrato público de chamadas de sistema e estruturas associadas |
| `<doxos.hpp>` | Interface nativa em C++ |
| `<gabrieldos.h>` | Compatibilidade com o nome antigo do projeto |
| `<gabrieldos.hpp>` | Compatibilidade C++ com o nome antigo do projeto |

Cabeçalhos da biblioteca C incluem, entre outros:

```text
stdio.h      stdlib.h     string.h     ctype.h
math.h       time.h       errno.h      limits.h
float.h      stdint.h     stddef.h     stdbool.h
stdarg.h     assert.h     setjmp.h     locale.h
inttypes.h
```

Cabeçalhos POSIX incluem, entre outros:

```text
unistd.h     fcntl.h      dirent.h     signal.h
pthread.h    poll.h       semaphore.h  spawn.h
sched.h      termios.h    pwd.h        grp.h
dlfcn.h      utime.h
sys/types.h  sys/stat.h   sys/wait.h   sys/mman.h
sys/select.h sys/time.h   sys/resource.h
sys/ioctl.h  sys/utsname.h
```

Cabeçalhos C++ incluem um subconjunto próprio com:

```text
string       vector       iostream     algorithm
memory       utility      new          cstdio
cstdlib      cstring      cctype       cmath
```

A biblioteca C++ não é a biblioteca padrão completa de um sistema
convencional. Não se deve presumir a existência de recursos como
`std::map`, `std::thread`, fluxos de arquivo C++ completos, exceções
e RTTI em programas compilados externamente.

### Contrato de compilação externa

Programas externos são ligados estaticamente como executáveis ELF64
autossuficientes. Não há bibliotecas compartilhadas carregadas em
tempo de execução.

O ambiente de compilação autorizado define os macros públicos:

```c
#define DOXOS 1
#define __DOXOS__ 1
```

Esses macros permitem que código portável reconheça que está sendo
compilado para o DOX-OS.

## API nativa em C

A API nativa é declarada em `<doxos.h>`. As declarações públicas são:

```c
#define DOXOS_VERSAO_MAIOR 1
#define DOXOS_VERSAO_MENOR 0

int principal(int quantidade_de_argumentos, char **argumentos);
int main(int argc, char **argv, char **envp);

void escrever_caractere(char caractere);
void escrever_texto(const char *texto);
int ler_tecla(void);

void dormir_milissegundos(uint64_t milissegundos);
void ceder_processador(void);
uint64_t milissegundos_desde_a_inicializacao(void);

int64_t ler_arquivo(const char *caminho, void *destino,
                    size_t capacidade);
int escrever_arquivo(const char *caminho, const void *dados,
                     size_t tamanho, int anexar);
int arquivo_existe(const char *caminho);

void sair_do_programa(int codigo);

int obter_informacoes_do_sistema(
    struct InformacoesDoSistema *destino);
int listar_processos(struct InformacoesDoProcesso *destino,
                     int capacidade);
int gerar_processo(const char *caminho,
                   char *const argumentos[],
                   char *const ambiente[],
                   int terminal);
int esperar_processo(int pid, int *estado);
```

### Comportamento da API nativa

| Função | Comportamento |
|---|---|
| `escrever_caractere` | Escreve um caractere na saída padrão |
| `escrever_texto` | Escreve uma cadeia terminada em zero |
| `ler_tecla` | Lê um byte da entrada padrão |
| `dormir_milissegundos` | Suspende o processo pelo tempo solicitado |
| `ceder_processador` | Cede voluntariamente o processador |
| `milissegundos_desde_a_inicializacao` | Informa o tempo decorrido desde o boot |
| `ler_arquivo` | Lê até a capacidade informada e devolve a quantidade lida ou erro |
| `escrever_arquivo` | Cria, substitui ou anexa dados, conforme o parâmetro `anexar` |
| `arquivo_existe` | Indica se o caminho pode ser acessado |
| `sair_do_programa` | Encerra o processo com o código informado |
| `obter_informacoes_do_sistema` | Preenche informações gerais do sistema |
| `listar_processos` | Lista processos até a capacidade do vetor fornecido |
| `gerar_processo` | Cria um processo a partir de um executável |
| `esperar_processo` | Aguarda o término de um processo filho |

No terminal gráfico, a entrada é canônica por padrão: uma linha
normalmente só é entregue ao programa depois de Enter. Programas que
precisam de leitura imediata devem configurar o terminal pelo
contrato POSIX `termios`.

As funções simples de arquivo são mantidas por compatibilidade. Para
programas novos, as interfaces `open`/`read`/`write` ou
`fopen`/`fread`/`fwrite` oferecem controle mais completo.

### Estruturas de informações

```c
struct InformacoesDoSistema {
    uint64_t memoria_total;
    uint64_t memoria_livre;
    uint64_t milissegundos_desde_a_inicializacao;
    int quantidade_de_processos;
    int quantidade_de_janelas;
    int largura_da_tela;
    int altura_da_tela;
    int modo_grafico;
    char nome[16];
    char versao[16];
};

struct InformacoesDoProcesso {
    int pid;
    int pid_do_pai;
    int estado;
    int terminal;
    uint64_t tempo_de_cpu_em_milissegundos;
    char nome[32];
};
```

## API de janelas e desenho

A API gráfica pública é declarada em `<doxos/janela.h>`.

Cada janela possui uma superfície de pixels indexados. Cada pixel é
um byte com valor de 0 a 15, correspondente a uma cor da paleta do
ambiente. A aplicação desenha nessa superfície e chama uma função de
apresentação quando o quadro estiver pronto.

Nada é exibido apenas por escrever na superfície: é necessário
apresentar o quadro.

### Cores

```c
enum CorDaJanela {
    COR_PRETO = 0,
    COR_MARROM = 1,
    COR_VERDE = 2,
    COR_OLIVA = 3,
    COR_AZUL_MARINHO = 4,
    COR_ROXO = 5,
    COR_VERDE_AZULADO = 6,
    COR_PRATA = 7,
    COR_CINZA = 8,
    COR_VERMELHO = 9,
    COR_VERDE_LIMAO = 10,
    COR_AMARELO = 11,
    COR_AZUL = 12,
    COR_FUCSIA = 13,
    COR_CIANO = 14,
    COR_BRANCO = 15
};
```

### Estruturas públicas de janela

```c
struct DescricaoDaJanela {
    char titulo[64];
    int x;
    int y;
    int largura;
    int altura;
    int tipo;
    int reservado;
};

struct InformacoesDaJanela {
    int identificador;
    int processo;
    int x;
    int y;
    int largura;
    int altura;
    int passo;
    int reservado;
    unsigned char *superficie;
};

struct EventoDaJanela {
    int tipo;
    int janela;
    int x;
    int y;
    int botao;
    int tecla;
    int modificadores;
    int reservado;
};
```

O campo `tipo` de `DescricaoDaJanela` aceita:

| Valor | Significado |
|---:|---|
| 0 | Janela normal, com moldura do servidor |
| 1 | Janela sem moldura do servidor |

O campo `passo` informa quantos bytes existem entre o início de uma
linha da superfície e o início da linha seguinte. Ele pode ser maior
que a largura da janela. A posição de um pixel segue a relação:

```text
superficie[y * passo + x]
```

### Funções de janela

```c
int janela_criar(const char *titulo, int x, int y,
                 int largura, int altura);

int janela_criar_descricao(
    const struct DescricaoDaJanela *descricao,
    struct InformacoesDaJanela *informacoes);

int janela_informacoes(
    int janela,
    struct InformacoesDaJanela *informacoes);

unsigned char *janela_superficie(int janela);
int janela_largura(int janela);
int janela_altura(int janela);
int janela_passo(int janela);

int janela_apresentar(int janela);
int janela_apresentar_trecho(int janela, int x, int y,
                             int largura, int altura);

int janela_destruir(int janela);

int janela_evento(struct EventoDaJanela *evento,
                  int tempo_limite_em_milissegundos);
```

Comportamento:

- `janela_criar` devolve o identificador da janela ou `-1` em erro;
- `janela_criar_descricao` é a forma completa de criação;
- `janela_informacoes` atualiza posição, dimensões, passo e
  superfície;
- `janela_apresentar` apresenta a janela inteira;
- `janela_apresentar_trecho` apresenta somente um retângulo;
- `janela_destruir` libera a janela e sua superfície;
- fechar uma janela pela interface não encerra automaticamente a
  aplicação: ela recebe um evento de fechamento e decide como sair;
- sem ambiente gráfico em execução, a criação de janelas falha.

### Eventos de janela

```c
enum TipoDeEventoDaJanela {
    EVENTO_NENHUM = 0,
    EVENTO_FECHAR = 1,
    EVENTO_TECLA = 2,
    EVENTO_RATO_MOVER = 3,
    EVENTO_RATO_PRESSIONAR = 4,
    EVENTO_RATO_SOLTAR = 5,
    EVENTO_FOCO = 6,
    EVENTO_PERDER_FOCO = 7,
    EVENTO_REDIMENSIONAR = 8,
    EVENTO_MINIMIZAR = 9,
    EVENTO_RESTAURAR = 10
};
```

`janela_evento` interpreta o tempo limite assim:

| Valor | Comportamento |
|---:|---|
| `-1` | Espera indefinidamente |
| `0` | Consulta a fila sem esperar |
| positivo | Espera no máximo o número de milissegundos informado |

Retornos:

| Retorno | Significado |
|---:|---|
| `1` | Um evento foi recebido |
| `0` | O tempo limite terminou sem evento |
| `-1` | Erro |

Campos do evento:

| Campo | Significado |
|---|---|
| `tipo` | Tipo do evento |
| `janela` | Janela à qual o evento pertence |
| `x`, `y` | Posição do rato dentro da janela |
| `botao` | 1 para esquerdo, 2 para direito, 4 para o botão do meio |
| `tecla` | Código da tecla em eventos de teclado |
| `modificadores` | Máscara de Shift, Ctrl, Alt e Caps Lock |

Valores de modificadores:

| Valor | Modificador |
|---:|---|
| 1 | Shift |
| 2 | Ctrl |
| 4 | Alt |
| 8 | Caps Lock |

Caracteres comuns são entregues com seus códigos usuais. Escape é
27, Enter é representado como nova linha e Backspace como 127.
Teclas especiais usam códigos acima de 1000, definidos na seção de
chamadas de sistema.

Ao redimensionar a moldura, a superfície da aplicação não muda de
tamanho. O conteúdo pode ser recortado ou centralizado, e a aplicação
recebe `EVENTO_REDIMENSIONAR`.

### Funções de desenho

```c
void desenhar_pixel(unsigned char *superficie, int passo,
                    int largura, int altura,
                    int x, int y, int cor);

void desenhar_retangulo(unsigned char *superficie, int passo,
                        int largura, int altura,
                        int x, int y,
                        int largura_do_retangulo,
                        int altura_do_retangulo,
                        int cor);

void desenhar_moldura(unsigned char *superficie, int passo,
                      int largura, int altura,
                      int x, int y,
                      int largura_do_retangulo,
                      int altura_do_retangulo,
                      int cor);

void desenhar_linha(unsigned char *superficie, int passo,
                    int largura, int altura,
                    int x_inicial, int y_inicial,
                    int x_final, int y_final,
                    int cor);

void desenhar_circulo(unsigned char *superficie, int passo,
                      int largura, int altura,
                      int centro_x, int centro_y,
                      int raio, int cor, int preenchido);

void desenhar_texto(unsigned char *superficie, int passo,
                    int largura, int altura,
                    int x, int y,
                    const char *texto, int cor);

int largura_do_texto(const char *texto);
```

As funções de desenho:

- operam sobre uma superfície indexada;
- recortam coordenadas para os limites informados;
- ignoram com segurança desenhos totalmente fora da superfície;
- usam fonte de 8×16 pixels para texto;
- aceitam texto em Latin-1, incluindo acentos representáveis;
- não apresentam o quadro automaticamente.

### Interface VGA reservada

A interface declarada em `<doxos/vga.h>` é reservada ao servidor
gráfico. Aplicações comuns não devem utilizá-la.

Declarações públicas:

```c
#define VGA_LARGURA 640
#define VGA_ALTURA 480
#define VGA_BYTES_POR_LINHA_PLANAR 80

int vga_registrar_servidor_grafico(void);
int vga_definir_modo_grafico(void);
int vga_definir_modo_texto(void);
volatile unsigned char *vga_memoria(void);
int vga_escrever_porta(uint16_t porta, uint8_t valor);
int vga_ler_porta(uint16_t porta);
void vga_selecionar_plano_de_escrita(int plano);
void vga_definir_cor_da_paleta(int indice, int vermelho,
                               int verde, int azul);
void vga_esperar_retraco_vertical(void);
void vga_apresentar_quadro(const unsigned char *quadro);
```

Somente o processo registrado como servidor gráfico pode obter os
privilégios associados a essa interface. O núcleo recusa operações
VGA solicitadas por aplicações comuns.

## API em C++

A interface nativa em C++ é declarada em `<doxos.hpp>` e fica no
espaço de nomes `doxos`.

Funções públicas:

```cpp
namespace doxos {

void escrever_texto(const char *texto);
void escrever_texto(const std::string &texto);
int ler_tecla();
void dormir_milissegundos(unsigned long long milissegundos);
void ceder_processador();

}
```

O objeto `doxos::saida` aceita inserção com `<<` para:

- cadeias C;
- `std::string`;
- caracteres;
- inteiros com e sem sinal;
- valores de ponto flutuante.

### Classe `doxos::Janela`

A classe `doxos::Janela` representa uma janela gráfica e fecha a
janela automaticamente em seu destrutor. Ela não pode ser copiada.

Interface pública:

```cpp
namespace doxos {

class Janela {
  public:
    Janela();
    Janela(const char *titulo, int x, int y,
           int largura, int altura);
    ~Janela();

    Janela(const Janela &) = delete;
    Janela &operator=(const Janela &) = delete;

    bool criar(const char *titulo, int x, int y,
               int largura, int altura);
    void fechar();

    bool valida() const;
    int identificador() const;
    int largura() const;
    int altura() const;
    unsigned char *superficie();

    void limpar(int cor);
    void pixel(int x, int y, int cor);
    void retangulo(int x, int y,
                   int largura_do_retangulo,
                   int altura_do_retangulo,
                   int cor);
    void moldura(int x, int y,
                 int largura_do_retangulo,
                 int altura_do_retangulo,
                 int cor);
    void linha(int x_inicial, int y_inicial,
               int x_final, int y_final,
               int cor);
    void circulo(int centro_x, int centro_y, int raio,
                 int cor, bool preenchido = true);
    void texto(int x, int y, const char *texto, int cor);
    void texto(int x, int y, const std::string &texto,
               int cor);

    int apresentar();
    int evento(EventoDaJanela *evento,
               int tempo_limite = -1);
};

}
```

## Contrato de chamadas de sistema

Programas comuns devem preferir a API nativa, a biblioteca C/C++ ou
a camada POSIX. A interface de chamadas de sistema é documentada
porque faz parte do contrato binário público do DOX-OS.

### Convenção de chamada

- Instrução de entrada: `int 0x80`.
- Número da chamada: registrador `rax`.
- Argumentos, nesta ordem: `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`.
- Retorno: registrador `rax`.
- Um retorno negativo representa o negativo de um código `errno`.
- Ponteiros fornecidos pelo processo são validados e copiados pelo
  núcleo.
- Um ponteiro inválido produz erro; ele não concede acesso à memória
  do núcleo.

Declaração pública da função auxiliar:

```c
long chamada_de_sistema(long numero, long a, long b, long c,
                        long d, long e, long f);
```

### Números públicos das chamadas

| Número | Nome |
|---:|---|
| 0 | `CHAMADA_SAIR` |
| 1 | `CHAMADA_LER` |
| 2 | `CHAMADA_ESCREVER` |
| 3 | `CHAMADA_ABRIR` |
| 4 | `CHAMADA_FECHAR` |
| 5 | `CHAMADA_BUSCAR` |
| 6 | `CHAMADA_ESTATISTICA` |
| 7 | `CHAMADA_ESTATISTICA_DO_DESCRITOR` |
| 8 | `CHAMADA_DUPLICAR` |
| 9 | `CHAMADA_DUPLICAR_PARA` |
| 10 | `CHAMADA_CANAL` |
| 11 | `CHAMADA_OBTER_PID` |
| 12 | `CHAMADA_OBTER_PID_DO_PAI` |
| 13 | `CHAMADA_GERAR_PROCESSO` |
| 14 | `CHAMADA_ESPERAR_PROCESSO` |
| 15 | `CHAMADA_BIFURCAR` |
| 16 | `CHAMADA_EXECUTAR_IMAGEM` |
| 17 | `CHAMADA_ENVIAR_SINAL` |
| 18 | `CHAMADA_DORMIR_NANOSEGUNDOS` |
| 19 | `CHAMADA_RELOGIO` |
| 20 | `CHAMADA_OBTER_DIRETORIO` |
| 21 | `CHAMADA_MUDAR_DIRETORIO` |
| 22 | `CHAMADA_CRIAR_DIRETORIO` |
| 23 | `CHAMADA_REMOVER_DIRETORIO` |
| 24 | `CHAMADA_APAGAR` |
| 25 | `CHAMADA_RENOMEAR` |
| 26 | `CHAMADA_LER_DIRETORIO` |
| 27 | `CHAMADA_ACESSO` |
| 28 | `CHAMADA_TRUNCAR` |
| 29 | `CHAMADA_TRUNCAR_DESCRITOR` |
| 30 | `CHAMADA_SINCRONIZAR` |
| 31 | `CHAMADA_MAPEAR_MEMORIA` |
| 32 | `CHAMADA_DESMAPEAR_MEMORIA` |
| 33 | `CHAMADA_PROTEGER_MEMORIA` |
| 34 | `CHAMADA_CEDER_PROCESSADOR` |
| 35 | `CHAMADA_DEFINIR_SINAL` |
| 36 | `CHAMADA_MASCARA_DE_SINAIS` |
| 37 | `CHAMADA_PAUSAR` |
| 38 | `CHAMADA_CONTROLE_DE_DISPOSITIVO` |
| 39 | `CHAMADA_CONTROLE_DE_DESCRITOR` |
| 40 | `CHAMADA_INFORMACOES_DO_SISTEMA` |
| 41 | `CHAMADA_CRIAR_FIO` |
| 42 | `CHAMADA_SAIR_DO_FIO` |
| 43 | `CHAMADA_ESPERAR_FIO` |
| 44 | `CHAMADA_ESPERAR_ENDERECO` |
| 45 | `CHAMADA_ACORDAR_ENDERECO` |
| 46 | `CHAMADA_JANELA_CRIAR` |
| 47 | `CHAMADA_JANELA_DESTRUIR` |
| 48 | `CHAMADA_JANELA_APRESENTAR` |
| 49 | `CHAMADA_JANELA_DEFINIR_ESTADO` |
| 50 | `CHAMADA_ENVIAR_EVENTO_DA_JANELA` |
| 51 | `CHAMADA_REGISTRAR_SERVIDOR_GRAFICO` |
| 52 | `CHAMADA_MENSAGEM_ENVIAR` |
| 53 | `CHAMADA_MENSAGEM_RECEBER` |
| 54 | `CHAMADA_TERMINAL_CRIAR` |
| 55 | `CHAMADA_TERMINAL_ENTRADA` |
| 56 | `CHAMADA_TERMINAL_SINAL` |
| 57 | `CHAMADA_VGA_DEFINIR_MODO` |
| 58 | `CHAMADA_VGA_ESCREVER_PORTA` |
| 59 | `CHAMADA_VGA_LER_PORTA` |
| 60 | `CHAMADA_EVENTO_BRUTO` |
| 61 | `CHAMADA_RETORNAR_DO_SINAL` |
| 62 | `CHAMADA_REGISTRAR_TRAMPOLIM_DE_SINAL` |
| 63 | `CHAMADA_OBTER_FIO` |
| 64 | `CHAMADA_DEFINIR_NOME_DO_PROCESSO` |
| 65 | `CHAMADA_LISTAR_PROCESSOS` |
| 66 | `CHAMADA_JANELA_INFORMACOES` |
| 67 | `CHAMADA_TERMINAL_FECHAR` |
| 68 | `CHAMADA_MUDAR_PERMISSOES` |
| 69 | `CHAMADA_MUDAR_DONO` |
| 70 | `CHAMADA_LIGACAO_SIMBOLICA` |
| 71 | `CHAMADA_LER_LIGACAO` |
| 72 | `CHAMADA_CRIAR_ARQUIVO_ESPECIAL` |
| 73 | `CHAMADA_TEMPO_DO_ARQUIVO` |

Algumas chamadas são reservadas ao servidor gráfico ou existem para
que a camada POSIX possa devolver erros apropriados para operações
não suportadas. A presença de um número de chamada não significa que
toda operação correspondente seja implementada sem restrições.

### Estruturas públicas associadas

```c
struct OpcoesDeGeracaoDeProcesso {
    int terminal;
    int manter_descritores;
    int novo_grupo;
    int reservado;
};

struct MensagemDoSistema {
    int tipo;
    int remetente;
    int janela;
    int a;
    int b;
    int c;
    int d;
    char texto[48];
};

struct EventoBruto {
    int tipo;
    int tecla;
    int liberada;
    int modificadores;
    int deslocamento_x;
    int deslocamento_y;
    int botoes;
    int reservado;
};
```

Tipos públicos de mensagem:

```c
enum TipoDeMensagem {
    MENSAGEM_JANELA_CRIADA = 1,
    MENSAGEM_JANELA_DESTRUIDA = 2,
    MENSAGEM_JANELA_APRESENTAR = 3,
    MENSAGEM_EVENTO_DA_JANELA = 4,
    MENSAGEM_SAIDA_DO_TERMINAL = 5,
    MENSAGEM_PROCESSO_TERMINOU = 6,
    MENSAGEM_JANELA_ESTADO = 7,
    MENSAGEM_GERAL = 100
};
```

Teclas especiais:

```c
enum TeclaEspecial {
    TECLA_NENHUMA = 0,
    TECLA_ESCAPE_ESPECIAL = 27,
    TECLA_CIMA = 1001,
    TECLA_BAIXO = 1002,
    TECLA_ESQUERDA = 1003,
    TECLA_DIREITA = 1004,
    TECLA_INICIO = 1005,
    TECLA_FIM = 1006,
    TECLA_PAGINA_CIMA = 1007,
    TECLA_PAGINA_BAIXO = 1008,
    TECLA_INSERIR = 1009,
    TECLA_APAGAR_ESPECIAL = 1010,
    TECLA_F1 = 1101,
    TECLA_F2 = 1102,
    TECLA_F3 = 1103,
    TECLA_F4 = 1104,
    TECLA_F5 = 1105,
    TECLA_F6 = 1106,
    TECLA_F7 = 1107,
    TECLA_F8 = 1108,
    TECLA_F9 = 1109,
    TECLA_F10 = 1110,
    TECLA_F11 = 1111,
    TECLA_F12 = 1112
};
```

Modificadores:

```c
enum ModificadorDeTecla {
    MODIFICADOR_DESLOCAMENTO = 1,
    MODIFICADOR_CONTROLE = 2,
    MODIFICADOR_ALTERNATIVA = 4,
    MODIFICADOR_MAIUSCULAS = 8
};
```


## Compatibilidade POSIX

O DOX-OS oferece uma camada ampla de compatibilidade POSIX sobre suas
chamadas de sistema. Ela permite que muitos programas portáveis em C
sejam compilados para o DOX-OS e executados como processos
protegidos.

**O DOX-OS não é um sistema POSIX certificado e não deve ser
descrito como “100% POSIX”.** As áreas implementadas e os desvios
conhecidos são documentados abaixo. Operações impossíveis ou não
suportadas devem devolver erro, como `ENOSYS`, `EPERM` ou `EINVAL`,
em vez de fingir sucesso, salvo os desvios expressamente indicados.

Os nomes POSIX permanecem em inglês porque fazem parte do contrato
de portabilidade.

### Arquivos e diretórios

Recursos disponíveis incluem:

- `open`, `openat` e `creat`;
- modos `O_CREAT`, `O_EXCL`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`,
  `O_CLOEXEC` e `O_DIRECTORY`;
- `close`, `read`, `write`, `pread`, `pwrite` e `lseek`;
- `dup`, `dup2`, `fcntl`, `pipe` e `pipe2`;
- `stat`, `lstat`, `fstat` e `fstatat`;
- `access` e `faccessat`;
- `unlink`, `unlinkat`, `mkdir`, `mkdirat` e `rmdir`;
- `rename` e `renameat`;
- `truncate` e `ftruncate`;
- `chmod` e `fchmod`, limitados ao atributo de somente leitura;
- `chown` e funções relacionadas, limitadas ao usuário existente;
- `umask`;
- `sync`, `fsync` e `fdatasync`;
- `opendir`, `fdopendir`, `readdir`, `readdir_r`, `closedir`,
  `rewinddir`, `telldir`, `seekdir`, `dirfd`, `scandir` e
  `alphasort`;
- entradas de diretório `.` e `..`;
- `mkstemp`, `mkostemp` e `mkdtemp`, sujeitos aos nomes 8.3;
- `realpath`, `getcwd`, `chdir` e `fchdir`.

A biblioteca C oferece `FILE *` sobre descritores, incluindo
`fopen`, `freopen`, `fdopen`, `fclose`, `fflush`, `setbuf`,
`setvbuf`, `fread`, `fwrite`, `fgetc`, `getc`, `fgets`, `fputc`,
`putc`, `fputs`, `ungetc`, `fseek`, `fseeko`, `ftell`, `ftello`,
`fgetpos`, `fsetpos`, `feof`, `ferror`, `clearerr`, `rewind`,
`fileno`, `perror`, `remove`, `tmpnam`, `tmpfile`, `getline`,
`getdelim` e as famílias `printf` e `scanf`.

Canais criados por `pipe` possuem buffer de 8 KiB, comportamento de
bloqueio e não bloqueio, fim de arquivo quando o último escritor é
fechado e `SIGPIPE`/`EPIPE` ao escrever sem leitor.

### Processos

Recursos disponíveis incluem:

- `fork` com cópia sob demanda de páginas;
- herança de descritores com contagem de referências;
- `execve`, `execv`, `execvp`, `execl` e `execlp`;
- fechamento de descritores marcados com `O_CLOEXEC` no `exec`;
- destruição de janelas e fios antigos no `exec`;
- restauração de tratadores de sinal capturados no `exec`;
- busca de programas no `PATH`, com tentativa de acrescentar `.elf`;
- `wait` e `waitpid`;
- macros `WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED` e `WTERMSIG`;
- `getpid` e `getppid`;
- `posix_spawn` e `posix_spawnp`, com ações básicas de arquivo;
- `system`, `popen` e `pclose`;
- grupos de processos e sessões básicas;
- `getpgrp`, `getpgid`, `setpgid`, `setsid` e `getsid`;
- grupo em primeiro plano de terminal por `tcgetpgrp` e
  `tcsetpgrp`;
- variáveis de ambiente por `getenv`, `setenv`, `unsetenv`,
  `putenv`, `clearenv` e `environ`;
- `uname`, `gethostname`, `sysconf` e `pathconf`.

O ambiente gráfico normalmente fornece variáveis como `PATH`,
`HOME`, `TERM`, `SHELL`, `LANG=pt_BR.UTF-8` e `DOXOS=1.0`.

Existe um único usuário, correspondente ao root, com UID e GID zero.
Consultas de usuário e grupo conhecem somente esse usuário.

### Sinais

Recursos disponíveis incluem:

- `signal` e `sigaction`;
- `kill`, `killpg` e `raise`;
- conjuntos de sinais;
- `sigprocmask`, `sigpending` e `sigsuspend`;
- `alarm` e `pause`;
- `psignal` e `strsignal`;
- `SIGCHLD` para aviso ao processo pai;
- sinais de terminal, como `SIGINT`, `SIGTSTP` e `SIGHUP`;
- conversão de falhas do processo em `SIGSEGV`, `SIGILL` ou
  `SIGFPE`, conforme o caso.

`SIGKILL` e `SIGSTOP` não podem ser capturados. `SIGCONT` retoma um
processo parado.

### Fios e sincronização

Recursos disponíveis incluem:

- `pthread_create`, `pthread_join`, `pthread_detach`,
  `pthread_self`, `pthread_equal` e `pthread_exit`;
- atributos básicos de fios, incluindo estado de separação e tamanho
  de pilha;
- `pthread_once`;
- chaves específicas de fio;
- `pthread_kill` e `pthread_sigmask`;
- mutexes POSIX;
- variáveis de condição;
- travas giratórias;
- semáforos sem nome;
- `sched_yield`.

Consultas de política e prioridade de escalonamento podem devolver
valores fixos razoáveis. Elas não transformam o DOX-OS em um sistema
de tempo real certificado.

### Terminais e multiplexação de entrada e saída

Recursos disponíveis incluem:

- `isatty` e `ttyname`;
- `tcgetattr` e `tcsetattr`;
- modo canônico e modo bruto;
- eco e edição básica de linha;
- `cfmakeraw`;
- `tcdrain`, `tcflush` e `tcflow`;
- `poll`, `select` e `pselect` sobre arquivos, canais e terminais.

### Tempo e localização

Recursos disponíveis incluem:

- `clock_gettime` e `clock_getres`;
- relógio de parede baseado no relógio do equipamento;
- relógio monotônico desde a inicialização;
- `gettimeofday` e `time`;
- `nanosleep`, `sleep` e `usleep`;
- conversões e formatação de data e hora;
- nomes de meses e dias em pt-BR nas funções de formatação
  suportadas;
- localização fixa `pt_BR.UTF-8`, além da localização `C`.

### Memória

Recursos disponíveis incluem:

- `malloc`, `calloc`, `realloc` e `free`;
- uso da alocação dinâmica por vários fios com sincronização;
- `mmap` anônimo;
- `mmap` de arquivo por cópia;
- `munmap` e `mprotect`;
- `msync`;
- `mlock` e `munlock` aceitos por compatibilidade;
- `sbrk` e `brk` sobre o mecanismo de mapeamento;
- alocação física sob demanda para páginas ainda não tocadas.

### Biblioteca C e C++

Além das áreas POSIX, a biblioteca oferece recursos usuais de C,
incluindo cadeias, classificação de caracteres, matemática,
conversões, ordenação, busca, saída de processo, asserções,
`setjmp`/`longjmp`, suporte básico a UTF-8 multibyte e mensagens de
`strerror` em pt-BR.

A parte C++ é um subconjunto próprio. Classes, herança, funções
virtuais, sobrecarga, modelos, construtores, destrutores, `new`,
`delete`, `std::string`, `std::vector`, `std::cout` e `std::cin`
fazem parte do comportamento esperado, dentro dos limites da
biblioteca fornecida.

### Desvios e ausências POSIX

Os principais desvios são:

- **Sem rede:** não há pilha de rede, sockets nem cabeçalhos de rede
  funcionais.
- **Sem carregamento dinâmico:** `dlopen`, `dlsym` e `dlclose`
  devolvem erro. Bibliotecas precisam ser ligadas ao executável.
- **Um único usuário:** não há contas, senhas ou permissões
  multiusuário reais.
- **Nomes 8.3:** não há nomes longos de arquivo.
- **Sem links:** links simbólicos e duros não são suportados.
- **Sem arquivos especiais POSIX:** `mknod` e `mkfifo` não criam
  dispositivos ou canais nomeados.
- **Sem semáforos com nome:** `sem_open` não é suportado.
- **`lstat` equivale a `stat`**, porque não há links para distinguir.
- **`mmap` de arquivo é uma cópia:** alterações no mapeamento não
  são gravadas de volta no arquivo, mesmo com `msync`.
- **Tempos de arquivo por `utime` e `utimensat`** podem ser aceitos
  sem produzir o efeito completo esperado.
- **`sync`, `fsync` e `fdatasync`** podem ser aceitos sem trabalho
  adicional, porque as escritas são dirigidas ao volume FAT32.
- **`pthread_cancel`** não é suportado.
- Recursos de fios separados podem ser recolhidos somente no término
  do processo.
- `sigwait` possui semântica aproximada.
- Sinais aninhados possuem limitação de quadro salvo; tratadores
  complexos devem ser evitados.
- Não há `/proc`.
- Não há uma hierarquia Unix completa com `/usr`, `/etc` e diretórios
  equivalentes.
- Caminhos temporários continuam sujeitos às regras dos volumes
  FAT32 e aos nomes 8.3.
- Políticas POSIX de tempo real não oferecem garantias rígidas.

## Lua

O DOX-OS inclui o **Lua 5.4.9 oficial**, executado como programa
comum protegido do sistema. Também é incluído o compilador de
bytecode correspondente.

A linguagem Lua e suas bibliotecas padrão mantêm os nomes oficiais
em inglês. A integração gráfica do DOX-OS é oferecida pelo módulo
global `dox`, com nomes em pt-BR. Não é necessário carregar esse
módulo com `require`.

### Execução de scripts

Comportamentos públicos:

```text
lua
lua ola.lua
lua /c/programa/ola.lua Gabriel
lua -e "print(dox.versao)"
luac -o ola.luac ola.lua
lua ola.luac
```

- `lua` sem argumentos abre o modo interativo.
- O modo interativo pode ser encerrado com `Ctrl+D` ou `os.exit()`.
- Argumentos do script ficam disponíveis na tabela `arg`.
- Scripts podem ser executados pelo nome quando estão na pasta de
  programas.
- Bytecode gerado pela versão incluída pode ser executado pelo
  interpretador incluído.
- Scripts em texto são recomendados para estudo e portabilidade.

### Caminho de módulos Lua

O caminho padrão de busca de módulos Lua é:

```text
/c/programa/?.lua;./?.lua
```

Portanto, `require` procura primeiro na pasta de programas e depois
na pasta atual. As variáveis `LUA_PATH_5_4` e `LUA_PATH` podem
alterar esse comportamento, conforme as regras usuais do Lua.

Não há carregamento dinâmico de módulos C. O caminho de módulos C é
vazio, e `require` carrega arquivos Lua e módulos já ligados ao
interpretador.

### Módulo `dox`

| Nome | Comportamento |
|---|---|
| `dox.versao` | Versão do DOX-OS como texto |
| `dox.versao_lua` | Versão do Lua como texto |
| `dox.dormir(milissegundos)` | Pausa o programa sem travar o sistema |
| `dox.tempo_ms()` | Milissegundos desde a inicialização |
| `dox.janela(titulo, largura, altura [, x, y])` | Cria uma janela gráfica |
| `dox.COR_*` | Constantes das 16 cores do ambiente |

Os valores padrão de `x` e `y` em `dox.janela` são 40 e 40. Criar
uma janela sem o ambiente gráfico em execução produz erro.

### Janelas em Lua

Métodos públicos do objeto de janela:

| Método | Comportamento |
|---|---|
| `janela:limpar(cor)` | Preenche a janela com uma cor |
| `janela:retangulo(x, y, largura, altura, cor)` | Desenha retângulo preenchido |
| `janela:moldura(x, y, largura, altura, cor)` | Desenha somente o contorno |
| `janela:linha(x1, y1, x2, y2, cor)` | Desenha uma linha |
| `janela:circulo(centro_x, centro_y, raio, cor [, preenchido])` | Desenha círculo preenchido ou contorno |
| `janela:texto(x, y, texto, cor)` | Escreve texto na janela |
| `janela:apresentar()` | Apresenta o quadro desenhado |
| `janela:evento([tempo_limite_ms])` | Aguarda ou consulta um evento |
| `janela:fechar()` | Fecha e destrói a janela |
| `janela.largura` | Largura atual da janela |
| `janela.altura` | Altura atual da janela |

Fechar uma janela já fechada não produz erro. Se o objeto for
coletado pelo Lua, a janela é fechada automaticamente.

`janela:evento` aceita:

- nenhum argumento ou `-1`, para esperar indefinidamente;
- `0`, para somente consultar;
- um valor positivo, para esperar no máximo esse número de
  milissegundos.

Quando nenhum evento ocorre dentro do prazo, o retorno é `nil`.
Quando ocorre, é devolvida uma tabela com os campos:

| Campo | Conteúdo |
|---|---|
| `tipo` | Nome textual do tipo de evento |
| `x`, `y` | Posição do rato dentro da janela |
| `botao` | Botão do rato |
| `tecla` | Código da tecla, quando aplicável |
| `janela` | Identificador da janela do evento |
| `modificadores` | Máscara de modificadores |

Tipos textuais de evento:

```text
fechar
tecla
rato_mover
rato_pressionar
rato_soltar
foco
perder_foco
redimensionar
minimizar
restaurar
```

### Cores em Lua

| Constante | Valor | Constante | Valor |
|---|---:|---|---:|
| `dox.COR_PRETO` | 0 | `dox.COR_CINZA` | 8 |
| `dox.COR_MARROM` | 1 | `dox.COR_VERMELHO` | 9 |
| `dox.COR_VERDE` | 2 | `dox.COR_VERDE_LIMAO` | 10 |
| `dox.COR_OLIVA` | 3 | `dox.COR_AMARELO` | 11 |
| `dox.COR_AZUL_MARINHO` | 4 | `dox.COR_AZUL` | 12 |
| `dox.COR_ROXO` | 5 | `dox.COR_FUCSIA` | 13 |
| `dox.COR_VERDE_AZULADO` | 6 | `dox.COR_CIANO` | 14 |
| `dox.COR_PRATA` | 7 | `dox.COR_BRANCO` | 15 |

### Limitações do Lua no DOX-OS

- Sem módulos C dinâmicos.
- Bytecode depende da versão e da arquitetura do interpretador.
- Nomes de arquivos no disco seguem o formato 8.3.
- Funções que dependem de processos externos usam os mecanismos
  POSIX disponíveis no DOX-OS.
- Cada processo Lua usa uma única linha de execução.
- Para animação, o tempo limite de `janela:evento` e
  `dox.dormir` devem ser usados em vez de laços ocupados.

## Compilador interno

O DOX-OS inclui um compilador C/C++ executado dentro do próprio
sistema. Ele permite estudar o ciclo completo de escrever, compilar
e executar um programa sem sair do ambiente.

Forma pública de uso:

```text
COMPILAR fonte.C
COMPILAR fonte.CPP
COMPILAR fonte.C saida.ELF
```

Quando o nome de saída é omitido, ele é derivado do nome do fonte,
com extensão `.ELF`.

Erros são apresentados em português, com indicação do arquivo e da
linha, em formato semelhante a:

```text
fonte:linha: erro: mensagem
```

### Capacidades esperadas

Dentro de seus limites, o compilador interno reconhece a API nativa,
a API de janelas, cores, eventos e funções comuns das bibliotecas C,
C++ e POSIX. Ele oferece suporte amplo, para um compilador acadêmico,
a recursos como:

- macros e compilação condicional;
- classes e herança simples;
- funções virtuais;
- sobrecarga;
- modelos de função e de classe;
- exceções;
- lambdas com captura;
- `auto` e `nullptr`;
- partes de `std::string`, `std::vector` e `std::cout`.

### Limites do compilador interno

- Compila um arquivo-fonte por vez.
- Não liga vários arquivos-fonte do usuário em uma única operação.
- Diretivas `#include` são ignoradas; as declarações conhecidas já
  estão incorporadas ao compilador.
- Cabeçalhos próprios do usuário não podem ser incluídos.
- A avaliação de expressões condicionais do pré-processador é
  simplificada.
- Herança múltipla não é suportada.
- A dedução de modelos é limitada.
- Capturas de lambda possuem comportamento simplificado.
- Destrutores podem não ser executados durante o desenrolar de uma
  exceção.
- Retornos de estruturas possuem limitação em chamadas aninhadas ou
  recursivas.
- Nomes de arquivos seguem o formato 8.3.
- Fontes muito grandes podem exceder a memória disponível ao
  processo.

Para projetos grandes ou com vários arquivos, deve ser usada a
compilação externa autorizada.

## Programas e exemplos incluídos

A distribuição acadêmica pode incluir, entre outros:

| Programa ou exemplo | Finalidade |
|---|---|
| Ambiente gráfico | Área de trabalho e Gerenciador de Programas |
| Prompt | Interpretador de comandos POSIX |
| Lua | Interpretador Lua 5.4.9 |
| LuaC | Compilador de bytecode Lua |
| Compilador | Compilador C/C++ interno |
| Arquivos | Gerenciador de arquivos |
| Desenho | Demonstração gráfica em C |
| Janela C++ | Demonstração gráfica em C++ |
| OLA | Exemplo básico em C |
| OLACPP | Exemplo básico em C++ |
| JANELA | Exemplo de janela compilável no sistema |
| POSIX | Exemplo de programa portável |
| TESTEPOS | Testes das áreas POSIX implementadas |
| FALHA | Demonstração de falha isolada de processo |
| OLA.LUA | Exemplo introdutório em Lua |
| JANELA.LUA | Exemplo gráfico em Lua |
| ARQUIV.LUA | Exemplo de arquivos em Lua |

A presença de exemplos não concede direitos sobre o código-fonte do
sistema. Programas e scripts escritos pelo usuário continuam sujeitos
à licença quando utilizarem, incorporarem ou forem distribuídos com
componentes do DOX-OS.

## Limitações conhecidas

Além dos desvios POSIX já descritos, a versão 1.0 possui estas
limitações:

- somente x86-64;
- somente boot BIOS ou UEFI com CSM/legado;
- sem Secure Boot;
- vídeo gráfico fixo em 640×480×16;
- sem aceleração gráfica;
- USB somente por UHCI e sem concentradores;
- disco ATA em modo compatível com a implementação atual;
- FAT32 somente com nomes 8.3;
- um único usuário;
- sem rede ou sockets;
- sem bibliotecas dinâmicas;
- sem programas DOS de 16 bits;
- sem compatibilidade binária com Windows ou Linux;
- superfície de janela com tamanho fixo após a criação;
- gerenciador de arquivos e visualizador de texto com limites de
  exibição;
- biblioteca C++ parcial;
- compilador interno limitado a um fonte por compilação;
- limites fixos de processos, fios, descritores, canais, terminais e
  janelas;
- ausência de garantias de tempo real;
- comportamento em hardware real pode variar conforme firmware,
  controladores e dispositivos.

O DOX-OS é um sistema experimental para estudo. Ele não deve ser
usado como substituto de um sistema operacional de produção.

## Segurança e responsabilidade no uso

O usuário acadêmico deve:

- executar o sistema preferencialmente em máquina virtual ou
  equipamento destinado a testes;
- manter cópias de segurança de arquivos importantes;
- conferir cuidadosamente o pendrive antes de usar o instalador;
- não usar o sistema em atividades críticas, médicas, industriais,
  financeiras, de segurança ou de infraestrutura;
- não presumir que dados gravados estejam protegidos contra falha,
  remoção incorreta da mídia ou desligamento abrupto;
- respeitar a licença e as condições de acesso a qualquer material
  não público.

O isolamento de processos reduz o impacto de programas defeituosos,
mas não constitui garantia absoluta de segurança. O DOX-OS não foi
certificado para uso em produção nem para proteção de dados
sensíveis.

## Componentes de terceiros

O DOX-OS pode ser distribuído com componentes de terceiros ou
depender deles durante a inicialização e a execução.

Entre esses componentes está o Lua, criado por R. Ierusalimschy,
L. H. de Figueiredo e W. Celes, na PUC-Rio, e distribuído sob a
licença MIT. Os avisos de direitos autorais e a licença do Lua devem
ser preservados nas cópias autorizadas.

Outros componentes de terceiros, quando incluídos em uma distribuição
autorizada, permanecem sujeitos às suas próprias licenças e avisos.
A licença restritiva do DOX-OS aplica-se aos componentes originais do
projeto e não pretende retirar direitos concedidos diretamente pelas
licenças de terceiros sobre esses componentes de terceiros.

Nenhuma licença de terceiro concede, por si só, direitos sobre o
código-fonte fechado, os binários, a documentação ou os demais
componentes originais do DOX-OS.


## Licença Acadêmica Restritiva do DOX-OS

**Versão 1.0**

Copyright © 2026 — Titular do projeto DOX-OS.  
Todos os direitos reservados.

Esta licença regula o acesso e o uso do DOX-OS e de seus materiais
associados. Ao baixar, receber, instalar, copiar, executar, estudar
ou de qualquer forma utilizar o Software, o usuário declara que leu,
compreendeu e aceita integralmente esta licença. Se não concordar
com qualquer condição, não utilize o Software e apague todas as
cópias em seu poder.

### 1. Definições

Para os fins desta licença:

1. **“Software”** significa o DOX-OS, em qualquer versão, incluindo
   imagens executáveis, ISO, instalador, núcleo, ambiente gráfico,
   bibliotecas, cabeçalhos, ferramentas, exemplos, documentação,
   textos, imagens, sons, marcas, nomes, interfaces, arquivos de
   configuração e quaisquer outros materiais originais do projeto,
   em formato executável, legível ou qualquer outra forma.

2. **“Código-Fonte”** significa qualquer forma legível, editável,
   reconstruível ou intermediária do Software, incluindo código,
   comentários, scripts de construção, arquivos de projeto, testes,
   notas internas e materiais que revelem sua implementação.

3. **“Titular”** significa a pessoa ou entidade detentora dos
   direitos sobre o projeto DOX-OS, bem como seus sucessores ou
   cessionários autorizados.

4. **“Usuário”** significa qualquer pessoa física ou jurídica que
   receba, acesse ou utilize o Software.

5. **“Uso Acadêmico”** significa uso direto, pessoal e não comercial
   exclusivamente para estudo, ensino, aprendizagem, pesquisa
   acadêmica sem finalidade comercial, demonstração educacional ou
   elaboração de trabalho acadêmico, observadas todas as restrições
   desta licença.

6. **“Uso Comercial”** significa qualquer uso que produza, direta ou
   indiretamente, vantagem econômica, financeira, comercial,
   profissional, empresarial, institucional não acadêmica ou
   competitiva para o Usuário ou para terceiros. Inclui, sem
   limitação:
   - venda, aluguel, arrendamento, assinatura ou licenciamento;
   - oferta como produto, serviço, plataforma ou hospedagem;
   - uso interno em empresa ou atividade profissional;
   - desenvolvimento, teste ou suporte de produto comercial;
   - prestação de serviços a clientes;
   - consultoria, treinamento ou suporte remunerado;
   - publicidade, patrocínio ou monetização de conteúdo;
   - coleta ou exploração econômica de dados;
   - pesquisa financiada, encomendada ou explorada comercialmente;
   - incorporação em equipamento, sistema, curso comercial, livro,
     mídia ou outro bem oferecido mediante pagamento;
   - uso para obter vantagem competitiva;
   - qualquer uso por entidade com finalidade lucrativa, ainda que
     interno e sem cobrança direta de terceiros.

7. **“Distribuição”** significa qualquer forma de disponibilização a
   terceiros, gratuita ou onerosa, incluindo cópia, envio, publicação,
   hospedagem, compartilhamento, empréstimo, locação, transmissão,
   inclusão em repositório, imagem, pacote, curso, mídia ou serviço.

### 2. Natureza fechada e reserva de direitos

O DOX-OS é software proprietário e de código fechado. Todos os
direitos não expressamente concedidos nesta licença permanecem
reservados ao Titular.

Nenhum direito é concedido por implicação, silêncio, acesso técnico,
posse de uma cópia, participação acadêmica, contribuição eventual ou
conhecimento obtido pelo estudo do comportamento público do sistema.

Esta licença não transfere propriedade intelectual, não concede
direitos de patente e não autoriza o uso do nome, da identidade
visual ou de marcas do DOX-OS, exceto para referência factual e
acadêmica permitida nesta licença.

### 3. Concessão limitada para fins acadêmicos

Observadas todas as condições desta licença, o Titular concede ao
Usuário uma licença:

- limitada;
- não exclusiva;
- pessoal;
- intransferível;
- não sublicenciável;
- revogável nos termos desta licença;
- restrita ao Uso Acadêmico.

Dentro desse limite, o Usuário pode:

1. executar o Software em equipamento ou máquina virtual sob seu
   controle, exclusivamente para estudo, ensino ou pesquisa
   acadêmica não comercial;
2. estudar seu comportamento público e suas APIs documentadas;
3. utilizar o Software em aulas e atividades educacionais não
   comerciais;
4. escrever programas e scripts próprios para execução no DOX-OS,
   exclusivamente para fins acadêmicos;
5. fazer as cópias tecnicamente indispensáveis para instalação,
   execução e cópia de segurança pessoal;
6. citar o DOX-OS em trabalhos acadêmicos, com atribuição adequada;
7. publicar resultados acadêmicos factuais obtidos com o uso
   permitido, desde que não revelem Código-Fonte, material
   confidencial ou informações não públicas e não haja exploração
   comercial.

Nenhuma outra utilização é autorizada.

### 4. Proibição absoluta de uso comercial

É **expressamente proibido** qualquer Uso Comercial do Software, no
todo ou em parte, direta ou indiretamente, com ou sem cobrança
imediata, salvo autorização prévia, específica e por escrito do
Titular.

Sem limitar a proibição geral, o Usuário não pode:

1. vender, alugar, arrendar, licenciar ou sublicenciar o Software;
2. cobrar pelo acesso ao Software ou a qualquer derivado;
3. oferecer o Software como serviço, hospedagem, plataforma,
   demonstração comercial ou ambiente de terceiros;
4. usar o Software em empresa, escritório, atividade profissional,
   órgão não acadêmico ou operação produtiva;
5. usar o Software para desenvolver, testar, validar, demonstrar ou
   suportar produto ou serviço comercial;
6. incorporar o Software, no todo ou em parte, a produto,
   equipamento, sistema embarcado, curso, publicação, mídia ou
   serviço comercial;
7. usar o Software em pesquisa patrocinada por empresa ou destinada
   à exploração comercial;
8. transferir resultados, conhecimento ou materiais obtidos do
   Software para finalidade comercial;
9. monetizar vídeos, textos, cursos, transmissões, eventos ou outros
   conteúdos cuja produção dependa substancialmente do Software,
   sem autorização escrita;
10. utilizar o Software para publicidade, captação de clientes,
    demonstração de capacidade técnica ou vantagem competitiva.

O fato de uma instituição cobrar mensalidade geral de ensino não
transforma, por si só, o uso em sala de aula em Uso Comercial, desde
que o Software não seja vendido, licenciado separadamente, anunciado
como produto ou utilizado fora da finalidade educacional permitida.
Qualquer dúvida deve ser resolvida previamente com o Titular.

### 5. Proibição de distribuição

Salvo autorização prévia e por escrito do Titular, é proibido
distribuir o Software, no todo ou em parte, ainda que gratuitamente
e ainda que para fins acadêmicos.

A proibição inclui:

- publicar a ISO ou qualquer imagem executável;
- enviar cópias a terceiros;
- disponibilizar o Software em repositório público ou privado;
- hospedar arquivos para download;
- compartilhar credenciais ou meios de acesso;
- incluir o Software em pacote, mídia, curso ou material de aula
  distribuído a terceiros;
- espelhar, republicar ou retransmitir o Software;
- distribuir cabeçalhos, bibliotecas, ferramentas ou documentação
  fora do âmbito autorizado;
- distribuir versões modificadas ou obras derivadas.

Uma instituição de ensino somente pode instalar ou disponibilizar o
Software a seus alunos se essa forma de uso tiver sido autorizada
pelo Titular ou se cada cópia tiver sido obtida legitimamente pelos
respectivos usuários sob esta licença. A autorização para uso em
aula não implica autorização para redistribuição.

### 6. Código-fonte e confidencialidade

O Código-Fonte é confidencial e não é licenciado por este documento.

É proibido, salvo autorização específica e por escrito:

1. acessar, copiar, publicar ou divulgar Código-Fonte;
2. solicitar, receber ou utilizar Código-Fonte obtido sem
   autorização;
3. reconstruir o Código-Fonte a partir de binários ou materiais
   internos;
4. divulgar trechos, estrutura interna, algoritmos não públicos,
   comentários, testes internos ou notas de desenvolvimento;
5. remover ou ocultar avisos de confidencialidade;
6. permitir que terceiros acessem material não público.

As declarações de API e os comportamentos descritos neste README são
públicos somente para os fins permitidos por esta licença. Sua
publicação não libera o Código-Fonte nem autoriza sua reprodução
fora do Uso Acadêmico permitido.

O acesso eventual ao Código-Fonte, após análise e autorização, será
regido também pelas condições específicas impostas pelo Titular.
Essas condições podem incluir confidencialidade, limitação de
pessoas, prazo, finalidade, proibição de cópia, registro de acesso,
devolução e apagamento do material.

### 7. Modificações e obras derivadas

Salvo autorização prévia e por escrito, é proibido:

1. modificar, adaptar, traduzir ou transformar o Software;
2. criar obra derivada do Software;
3. corrigir, ampliar ou portar o Software para outra plataforma;
4. combinar o Software com outro sistema para distribuição;
5. remover, alterar ou ocultar avisos de direitos autorais, licença
   ou atribuição;
6. apresentar versão modificada como se fosse o DOX-OS original;
7. usar o nome DOX-OS em produto, serviço, projeto derivado ou
   distribuição não autorizada.

Escrever um programa ou script original do Usuário para executar no
DOX-OS, usando somente as APIs públicas e para Uso Acadêmico, não é
considerado modificação do Software. Entretanto, esse programa não
pode incorporar, copiar ou redistribuir componentes do DOX-OS sem
autorização, nem ser explorado comercialmente em violação a esta
licença.

### 8. Engenharia reversa e contorno de proteções

Na máxima extensão permitida pela legislação aplicável, é proibido:

1. descompilar, desmontar ou realizar engenharia reversa do
   Software;
2. tentar obter Código-Fonte, chaves, credenciais ou mecanismos
   internos não públicos;
3. contornar proteções técnicas, verificações de licença, controles
   de acesso ou limitações de uso;
4. remover ou neutralizar avisos, identificadores ou mecanismos de
   controle;
5. usar o Software para violar direitos de terceiros ou a legislação
   aplicável.

Nada nesta cláusula limita direitos que não possam ser afastados por
contrato segundo a legislação obrigatoriamente aplicável. Qualquer
atividade permitida por lei deve ser limitada ao mínimo necessário e
não autoriza uso comercial, distribuição ou divulgação do
Código-Fonte.

### 9. Uso em produção e atividades críticas

O Software é experimental e acadêmico. É proibido utilizá-lo:

- em produção;
- em infraestrutura crítica;
- em equipamentos médicos ou de segurança;
- em controle industrial;
- em sistemas financeiros;
- em transporte, energia, telecomunicações ou serviços essenciais;
- como único meio de armazenamento de dados importantes;
- em qualquer situação em que uma falha possa causar dano pessoal,
  material, financeiro ou institucional relevante.

### 10. Programas, scripts e trabalhos do usuário

Os direitos sobre código original criado independentemente pelo
Usuário pertencem ao Usuário ou a quem a legislação atribuir esses
direitos, desde que esse código não contenha material do DOX-OS.

Entretanto:

1. o Usuário não adquire direitos sobre APIs, cabeçalhos,
   bibliotecas, binários, documentação ou outros componentes do
   DOX-OS;
2. programas do Usuário não podem ser distribuídos junto com
   componentes do DOX-OS sem autorização;
3. programas do Usuário não podem ser usados para contornar esta
   licença;
4. qualquer exploração comercial de programa cuja utilização dependa
   do DOX-OS exige autorização escrita do Titular, salvo se o
   programa for totalmente independente e não utilizar material,
   marca ou componentes do DOX-OS;
5. trabalhos acadêmicos devem atribuir o DOX-OS de forma clara e
   não podem sugerir endosso do Titular.

Se o Usuário enviar voluntariamente sugestões, correções, relatórios
ou contribuições ao Titular, sem acordo escrito em contrário, concede
ao Titular o direito de utilizá-los sem remuneração e sem obrigação
de incorporá-los ao projeto. O envio não concede ao Usuário qualquer
direito adicional sobre o Software.

### 11. Citação e publicação acadêmica

É permitida a citação factual do DOX-OS em trabalhos acadêmicos não
comerciais, com atribuição ao projeto e indicação de que se trata de
software acadêmico de código fechado.

A publicação acadêmica não pode:

- revelar Código-Fonte ou material confidencial;
- reproduzir documentação além do necessário para citação acadêmica
  legítima;
- sugerir aprovação, parceria ou endosso do Titular;
- ser explorada comercialmente sem autorização;
- distribuir o Software junto com o trabalho.

A divulgação de resultados obtidos a partir de acesso autorizado ao
Código-Fonte depende das condições específicas desse acesso e pode
exigir aprovação prévia do Titular.

### 12. Autorizações especiais e licença comercial

Qualquer uso fora do Uso Acadêmico permitido, incluindo Uso
Comercial, distribuição, modificação, acesso ao Código-Fonte ou
criação de obra derivada, exige autorização prévia, específica e por
escrito do Titular.

Uma solicitação de autorização ou de análise não concede direito
algum enquanto não for expressamente aprovada por escrito. O
silêncio do Titular não significa consentimento.

Autorizações são interpretadas restritivamente e limitam-se às
pessoas, finalidades, materiais, território, prazo e condições nelas
indicados.

### 13. Componentes de terceiros

Componentes de terceiros incluídos ou utilizados com o Software
permanecem sujeitos às respectivas licenças. Esta licença não reduz
direitos concedidos diretamente por essas licenças sobre os
componentes de terceiros.

O Usuário deve preservar os avisos de direitos autorais e licenças
de terceiros. Nenhuma licença de terceiro autoriza uso comercial,
distribuição ou acesso ao Código-Fonte dos componentes originais do
DOX-OS.

### 14. Ausência de garantia

O SOFTWARE É FORNECIDO **“NO ESTADO EM QUE SE ENCONTRA”** E
**“CONFORME DISPONÍVEL”**, sem garantias de qualquer natureza,
expressas ou implícitas.

Na máxima extensão permitida pela legislação aplicável, o Titular
não garante:

- funcionamento ininterrupto ou livre de erros;
- adequação a qualquer finalidade;
- compatibilidade com determinado equipamento;
- preservação, integridade ou recuperação de dados;
- segurança contra acesso não autorizado;
- ausência de violação de direitos de terceiros;
- suporte, manutenção, atualização ou correção de defeitos.

O Usuário assume integralmente os riscos de instalação e uso,
incluindo apagamento de mídias, perda de dados e incompatibilidade
de hardware.

### 15. Limitação de responsabilidade

Na máxima extensão permitida pela legislação aplicável, o Titular
não será responsável por danos diretos, indiretos, incidentais,
especiais, consequenciais ou punitivos, nem por perda de dados,
lucros, receita, oportunidade, reputação ou interrupção de
atividades, decorrentes do uso ou da impossibilidade de uso do
Software, ainda que tenha sido avisado da possibilidade de tais
danos.

Nada nesta licença exclui responsabilidade que não possa ser
excluída ou limitada segundo a legislação obrigatoriamente
aplicável.

### 16. Fiscalização e comprovação de uso

O Usuário deve manter registros razoáveis que demonstrem que seu uso
permanece dentro do Uso Acadêmico permitido. Mediante solicitação
razoável do Titular, o Usuário deverá informar a finalidade,
instituição, pessoas e equipamentos envolvidos no uso.

O Titular pode suspender ou revogar autorizações quando houver
suspeita fundamentada de violação, uso comercial, distribuição não
autorizada ou risco ao Código-Fonte.

### 17. Violação e término

Qualquer violação desta licença encerra automaticamente todos os
direitos concedidos ao Usuário, sem necessidade de aviso prévio.

Com o término, o Usuário deve imediatamente:

1. cessar todo uso do Software;
2. apagar ou devolver todas as cópias em seu poder;
3. apagar material confidencial e Código-Fonte eventualmente
   recebido;
4. impedir o acesso de terceiros sob seu controle;
5. confirmar o cumprimento dessas obrigações, se solicitado.

O término não elimina responsabilidade por violações anteriores nem
obrigações de confidencialidade, atribuição, limitação de
responsabilidade e proteção de direitos do Titular.

O Titular pode, a seu critério, permitir a regularização de uma
violação. Nenhuma tolerância anterior constitui renúncia ou
autorização para violações futuras.

### 18. Transferência

O Usuário não pode ceder, transferir, sublicenciar, alugar, emprestar
ou de qualquer forma transmitir direitos ou cópias do Software, total
ou parcialmente, sem autorização prévia e por escrito do Titular.

Qualquer tentativa de transferência em violação a esta cláusula é
nula em relação ao Titular.

### 19. Alterações da licença

O Titular pode publicar novas versões desta licença para versões
futuras do Software. Uma nova versão não amplia automaticamente os
direitos sobre cópias anteriormente recebidas, salvo declaração
expressa em contrário.

Nenhuma alteração verbal, mensagem informal ou conduta das partes
modifica esta licença. Autorizações especiais devem ser escritas e
identificar expressamente o uso permitido.

### 20. Disposições gerais

Se qualquer disposição desta licença for considerada inválida ou
inexequível, as demais permanecerão em vigor, e a disposição afetada
deverá ser interpretada da forma mais restritiva possível para
preservar a finalidade acadêmica e não comercial do projeto.

Esta licença constitui o acordo integral sobre o uso acadêmico do
Software, sem prejuízo de autorizações escritas específicas e das
licenças de componentes de terceiros.

A interpretação desta licença deve favorecer a proteção do caráter
fechado, acadêmico e não comercial do DOX-OS. Em caso de dúvida sobre
se determinado uso é permitido, o Usuário deve presumir que ele não
é permitido e solicitar autorização prévia ao Titular.

Salvo disposição obrigatória em contrário, esta licença é regida
pelas leis da República Federativa do Brasil.

### 21. Repositório público e plataforma GitHub

A disponibilização deste arquivo, da documentação ou de qualquer
material autorizado em repositório público, inclusive no GitHub, não
transforma o DOX-OS em software livre ou de código aberto e não
concede direitos além dos expressamente previstos nesta licença.

O repositório público pode conter somente documentação, avisos,
imagens, binários autorizados ou outros materiais escolhidos pelo
Titular. A ausência do Código-Fonte é intencional. Nenhum usuário
adquire direito de exigir, acessar, reconstruir ou divulgar o
Código-Fonte pelo fato de o projeto estar hospedado em plataforma
pública.

Visualização, download ou fork realizados por meio das funções
técnicas do GitHub permanecem sujeitos aos Termos de Serviço do
GitHub e a esta licença. Um fork técnico dentro da plataforma não
autoriza uso comercial, modificação, distribuição fora das funções
da plataforma, remoção de avisos, publicação em outro local ou
qualquer utilização fora do Uso Acadêmico permitido. Cópias e forks
continuam integralmente sujeitos a esta licença.

É proibido remover ou alterar este arquivo de licença, avisos de
direitos autorais ou referências ao caráter fechado e acadêmico do
projeto em qualquer cópia ou fork autorizado. Também é proibido usar
recursos automatizados da plataforma, incluindo integração contínua,
hospedagem, pacotes ou automações, para finalidade comercial ou para
contornar esta licença.

Issues, comentários, sugestões, pull requests ou outras interações no
repositório não concedem ao participante qualquer direito sobre o
Software e não obrigam o Titular a aceitar contribuições, liberar
Código-Fonte ou conceder autorizações. Contribuições de código só
devem ser enviadas mediante acordo prévio e por escrito com o
Titular.

---

**DOX-OS — projeto acadêmico de código fechado.**  
Uso comercial, distribuição, modificação e acesso ao código-fonte
somente mediante autorização prévia, específica e por escrito do
titular do projeto.
