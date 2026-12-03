<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">Trailshot</h1>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <b>Português</b>
</p>

<p align="center">
  A ferramenta de print e gravação de tela para Windows que o seu agente de IA consegue usar.<br>
  Agentes como o Claude Code capturam qualquer programa pelo servidor MCP, conferem cada imagem contra o seu pedido e deixam uma trilha de prints para você.<br>
  Para você também: Print Screen instantâneo, cores certas no HDR, vídeo e GIF.
</p>

<p align="center">
  <a href="https://trailshot.app/pt/"><b>trailshot.app</b></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe">Baixar para Windows</a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/lucasndas/trailshot-releases/releases">Todas as versões</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/trilha-claro.png">
    <img src="docs/img/trilha-escuro.png" width="560" alt="Exemplo: pedido para documentar como deixar o Trailshot em inglês, o agente salva 01-abrir-configuracoes.png e 02-pagina-geral.png, refaz 03-escolher-ingles.png porque uma dica cobria a opção, confere cada imagem e salva o conjunto com um README">
  </picture>
</p>

## Feito para agentes de IA

Peça ao seu agente para documentar um fluxo, conferir uma mudança na interface ou gravar um bug. Ele usa o programa (com as ferramentas dele, ou pelo próprio Trailshot, se você deixar o agente agir) e usa o Trailshot para ver o resultado: captura cada passo, olha cada imagem para conferir se mostra o que você pediu, refaz o que não ficou bom e salva o conjunto, numerado, numa pasta.

Muitas ferramentas de print para agentes só enxergam páginas da web. O Trailshot captura o que estiver na tela do Windows: programas, jogos, vários monitores, HDR.

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/img/agente-claro.gif">
  <img src="docs/img/agente.gif" width="800" alt="Um agente de IA recebe o pedido de documentar como deixar o Trailshot em inglês, captura cada passo pelo Trailshot, confere as imagens, refaz um print em que uma dica cobria a opção e entrega a trilha de prints com um README">
  </picture>
</p>

| Ferramenta | O que faz |
|---|---|
| `capture` | Print de um monitor, de uma região ou de uma janela (mesmo coberta por outras), com as cores certas no HDR. Pode salvar com nome, numa pasta, para o fluxo documentado ficar em ordem, desenhar setas, retângulos, marca-texto e texto, borrar dados pessoais e copiar para a área de transferência se você deixar. |
| `annotate` | Anota um print salvo com as mesmas ferramentas que você usa (seta, retângulo, marca-texto, linha, texto, borrar). Anotar de novo troca as marcas anteriores, então o agente corrige uma marca que caiu no lugar errado. |
| `record` | MP4 ou GIF de um monitor, de uma região ou de uma janela, até o seu limite. Você vê a barra de gravação e pode parar. |
| `list_monitors`, `list_windows` | Encontrar o que capturar. |
| `find_elements` | Os botões, campos e links de uma janela, pelo nome, com a posição exata. As anotações podem apontar para um elemento pelo nome em vez de pixels. |
| `get_settings` | Saber os seus limites antes de começar. |
| `request_settings_change` | Pedir uma gravação mais longa ou imagens maiores, se você deixar. |
| `desktop_*` | Usar os programas: ler o que está na janela, clicar, preencher campos, escolher opções, rolar, apertar teclas e abrir programas. Vem do [agent-desktop](https://github.com/vercel-labs/agent-desktop), da Vercel, que vai junto com o Trailshot. Age pela acessibilidade do Windows, por trás: os programas que ele abre ficam atrás das suas janelas, o seu mouse fica com você, e um segundo cursor, só dele, mostra onde está agindo (ou um aviso, quando o programa está coberto). Só se você permitir. |

### Você continua no controle

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-agentes-claro.png">
    <img src="docs/img/config-agentes-escuro.png" width="720" alt="Configurações, página Agentes de IA: permitir agentes, copiar a configuração, token de acesso, o que fazer a cada uso, mudanças pedidas pelo agente, limite de gravação, tamanho da imagem e espera após token errado">
  </picture>
</p>

- **Desligado até você ligar.** Ligado, o Trailshot só atende o seu próprio usuário do Windows, não abre porta de rede e todo pedido precisa do seu token de acesso. Gerar um token novo cancela o antigo na hora.
- **A cada uso:** não fazer nada, mostrar um aviso ou perguntar antes. Os pedidos aparecem no canto da tela sem tirar o foco do seu jogo.
- **Os seus limites:** o tempo máximo de gravação (ou nenhuma gravação) e o tamanho das imagens enviadas ao agente.
- **Agir no seu computador é com você:** em Configurações → Ações do agente, não permitir (o padrão), perguntar antes de cada clique ou permitir com um aviso. O agente nunca digita em campos de senha, e Ctrl+Shift+F12 para tudo na hora.
- **Mudar configurações é com você:** o agente pode pedir; você escolhe se é recusado, perguntado ou permitido. O acesso e o token nunca ficam por conta do agente.
- Os avisos do Trailshot nunca aparecem nos seus prints nem nas gravações.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-acoes-claro.png">
    <img src="docs/img/config-acoes-escuro.png" width="720" alt="Configurações, página Ações do agente: clicar, digitar e abrir programas (não permitir, perguntar ou permitir), mouse e teclado de verdade, atalho para parar o agente e o componente agent-desktop">
  </picture>
</p>

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-pedido-claro.png"><img src="docs/img/aviso-pedido-escuro.png" alt="Um agente de IA pede permissão para gravar vídeo da janela do Chrome por 30 s, com os botões Negar e Permitir"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-mudanca-claro.png"><img src="docs/img/aviso-mudanca-escuro.png" alt="Um agente de IA pede para aumentar o limite de gravação de 1 para 2 minutos e explica o motivo"></picture> |
| **Perguntar antes:** nada é capturado até você clicar em Permitir. | **Mudar um limite:** o agente diz o que precisa e por quê. |

### Conectar o seu agente

1. [Instale o Trailshot](#instalação). Ele fica na bandeja, perto do relógio.
2. Abra Configurações → **Agentes de IA** e ligue **Permitir agentes de IA**.
3. Clique em **Copiar** ao lado de *Configuração do agente* e cole na configuração do seu cliente MCP.

No Claude Code, o mesmo num comando só (pegue o token em **Copiar**, ao lado de *Token de acesso*):

```powershell
claude mcp add --scope user trailshot --env TRAILSHOT_TOKEN=SEU_TOKEN -- "$env:LOCALAPPDATA\Programs\Trailshot\trailshot.exe" --mcp
```

O Trailshot precisa estar aberto enquanto o agente usa.

## E para você: aperte Print Screen e cole

<p align="center">
  <img src="docs/img/demo.gif" width="800" alt="Print Screen congela a tela, a região é selecionada, uma seta é desenhada e a imagem é copiada">
</p>

A tela congela, você arrasta para escolher a região e, ao soltar, a imagem já está na área de transferência. O Ctrl+V funciona na hora, sem esperar o programa salvar nada.

Passe o mouse sobre uma janela, um painel ou até um botão dentro do navegador e clique: o Trailshot seleciona o elemento inteiro. A roda do mouse sobe e desce entre os níveis (botão, painel, janela). Depois dá para ajustar as bordas e anotar com lápis, linha, seta, retângulo, marca-texto, texto e borrar, em oito cores, com desfazer. Copiar continua sendo um Enter.

### Esconda nomes, e-mails e telefones

<p align="center">
  <img src="docs/img/borrar.gif" width="800" alt="Print Screen numa lista de clientes, a ferramenta Borrar passa por cima das colunas de e-mail e telefone, que viram um mosaico, e a imagem é copiada">
</p>

Escolha a gota na barra e arraste por cima do que não pode aparecer: vira um mosaico que não dá para ler, antes de o print sair da sua tela. O agente também borra: num fluxo documentado, ele esconde os dados pessoais antes de entregar a trilha.

## Vídeo e GIF

<p align="center">
  <img src="docs/img/gravando.png" width="800" alt="Região marcada em vermelho com a barra de gravação: tempo, som do computador, microfone, pausa e parar">
</p>

- **Vídeo MP4** (H.264 ou HEVC) com o encoder de hardware da placa de vídeo, com o som do computador e o microfone que você escolher. Dá para ligar, desligar ou trocar o microfone no meio da gravação.
- **GIF** com as cores escolhidas quadro a quadro; em cada quadro só entra o que mudou, então os arquivos ficam pequenos.
- Grave uma região, uma janela (ela é seguida se você movê-la) ou a tela inteira. A gravação atravessa monitores e pausa sozinha se a janela gravada for minimizada.

## Cores certas com HDR

Com o HDR ligado, muitas ferramentas de captura entregam prints lavados, porque leem a tela no formato antigo do Windows. O Trailshot captura a imagem completa do HDR e a converte usando o nível de branco do seu monitor. O resultado fica igual ao que você vê, inclusive por cima de jogos em tela cheia, e o seu agente recebe as mesmas cores certas.

## Configurações

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-atalhos-claro.png">
    <img src="docs/img/config-atalhos-escuro.png" width="720" alt="Configurações do Trailshot, página de atalhos">
  </picture>
</p>

Toda mudança vale na hora, sem botão de salvar. Os atalhos são configuráveis e o Trailshot avisa quando um já está ocupado por outro programa. A janela segue o tema claro ou escuro do Windows, e o programa inteiro fala português e inglês (Automático segue o idioma do Windows).

| Atalho padrão | O que faz |
|---|---|
| Print Screen | Print de uma região |
| Shift+Print Screen | Gravar vídeo |
| Ctrl+Shift+Print Screen | Gravar GIF |
| Ctrl+Shift+F9 / F10 | Pausar / parar a gravação |
| Ctrl+Shift+F7 / F8 | Som do computador / microfone |

## Instalação

1. Baixe o **[trailshot-setup.exe](https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe)** (sempre a última versão).
2. Abra o instalador. Ele instala só para o seu usuário, sem pedir senha de administrador.
3. O Trailshot fica na bandeja, perto do relógio. Clique com o botão direito para abrir as Configurações.

Prefere não instalar? Baixe o **trailshot.exe** na [última versão](https://github.com/lucasndas/trailshot-releases/releases/latest) e abra direto.

**"O Windows protegeu o computador"**: o instalador ainda não tem assinatura digital, então o Windows mostra esse aviso na primeira vez. Clique em *Mais informações* e depois em *Executar assim mesmo*.

**O Print Screen abre a Ferramenta de Captura?** Na página Geral das Configurações, o Trailshot mostra um aviso e corrige com um clique.

## Atualizações

O Trailshot procura versões novas sozinho e avisa com uma notificação; um clique atualiza e abre de novo. Depois de atualizar, outra notificação mostra o que mudou, e a página Novidades nas Configurações guarda o histórico de todas as versões. Dá para desligar a procura em Configurações → Geral.

## Requisitos

Windows 10 ou 11, 64 bits. Nas edições "N" do Windows, a gravação de vídeo precisa do Media Feature Pack.

## Licenças

O Trailshot usa a fonte [IBM Plex Sans](https://github.com/IBM/plex) (SIL Open Font License) e, nas ações do agente, o [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0). A lista completa está em [trailshot.app/pt/licencas](https://trailshot.app/pt/licencas/) e no arquivo THIRD-PARTY-NOTICES.txt da pasta de instalação.
