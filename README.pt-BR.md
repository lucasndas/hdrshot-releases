<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">Trailshot</h1>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <b>Português</b>
</p>

<p align="center">
  Prints e gravação de tela para Windows, para você e para os seus agentes de IA.<br>
  Print instantâneo com anotações, GIF e vídeo com as cores certas no HDR, e um servidor MCP para agentes como o Claude Code capturarem a tela e conferirem o próprio trabalho.<br>
  <sub>Antes se chamava hdrshot.</sub>
</p>

<p align="center">
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest"><b>Baixar para Windows</b></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/lucasndas/trailshot-releases/releases">Todas as versões</a>
</p>

<p align="center">
  <img src="docs/img/demo.gif" width="860" alt="Print Screen congela a tela, a região é selecionada, uma seta é desenhada e a imagem é copiada">
</p>

<p align="center">
  <b>Novidade:</b> agentes de IA como o Claude Code agora tiram prints e gravam pelo Trailshot. <a href="#novidade-agentes-de-ia-usando-o-trailshot-mcp">Veja como funciona</a>
</p>

## Aperte Print Screen e cole

A tela congela, você arrasta para escolher a região e, ao soltar, a imagem já está na área de transferência. O Ctrl+V funciona na hora, sem esperar o programa salvar nada.

Passe o mouse sobre uma janela, um painel ou até um botão dentro do navegador e clique: o Trailshot seleciona o elemento inteiro. A roda do mouse sobe e desce entre os níveis (botão, painel, janela).

<p align="center">
  <img src="docs/img/print.png" width="860" alt="Seleção sobre um gráfico com seta, retângulo e texto em vermelho e a barra de ferramentas ao lado">
</p>

Depois de selecionar, dá para ajustar as bordas e anotar: lápis, linha, seta, retângulo, marca-texto e texto, em oito cores, com desfazer. Copiar continua sendo um Enter.

## Cores certas com HDR

Com o HDR ligado, muitas ferramentas de captura entregam prints lavados, porque leem a tela no formato antigo do Windows. O Trailshot captura a imagem completa do HDR e a converte para o print usando o nível de branco do seu monitor. O resultado fica igual ao que você vê, inclusive por cima de jogos em tela cheia.

## Vídeo e GIF

<p align="center">
  <img src="docs/img/gravando.png" width="860" alt="Região marcada em vermelho com a barra de gravação: tempo, som do computador, microfone, pausar e parar">
</p>

- **Vídeo MP4** (H.264 ou HEVC) com o encoder de hardware da placa de vídeo, com o som do computador e o microfone. Os dois ligam e desligam durante a gravação.
- **Escolha o microfone** nas Configurações, no menu do ícone ou clicando com o botão direito no microfone da barra de gravação. Dá para trocar no meio da gravação.
- **GIF** com as cores escolhidas quadro a quadro; em cada quadro só entra o que mudou, então os arquivos ficam pequenos.
- Grave uma região, uma janela (ela é seguida se você movê-la) ou a tela inteira. A gravação atravessa monitores e pausa sozinha se a janela gravada for minimizada.

## Novidade: agentes de IA usando o Trailshot (MCP)

Agentes de IA como o **Claude Code** agora tiram prints e gravam a tela pelo Trailshot, com as mesmas cores certas no HDR. Peça algo como *"documente com prints o fluxo de cadastro"*: o agente navega pelo programa com as ferramentas dele, captura cada passo com o Trailshot, olha cada imagem para conferir se mostra o que você pediu, refaz o que não ficou bom e salva o conjunto, numerado, numa pasta.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-agentes-claro.png">
    <img src="docs/img/config-agentes-escuro.png" width="720" alt="Configurações, página Agentes de IA: permitir agentes, copiar a configuração, token de acesso, o que fazer a cada uso, mudanças pedidas pelo agente, limite de gravação, tamanho da imagem e espera após token errado">
  </picture>
</p>

**Você continua no controle**

- **Vem desligado.** Ligado, o Trailshot só atende o seu próprio usuário do Windows, não abre nenhuma porta de rede e todo pedido precisa do token de acesso. Gerar um token novo cancela o antigo na hora.
- **A cada uso:** não fazer nada, mostrar um aviso ou perguntar antes. Os pedidos aparecem como avisos do Trailshot no canto da tela, sem tirar o foco do seu jogo.
- **Os seus limites:** o tempo máximo de gravação (ou nenhuma gravação) e o tamanho das imagens enviadas ao agente.
- **Mudar configurações:** o agente pode pedir uma gravação mais longa ou imagens maiores, e você escolhe se isso é recusado, perguntado ou permitido. Ligar o acesso, o token e os avisos nunca ficam por conta do agente.
- Os avisos do Trailshot nunca aparecem nos seus prints nem nas gravações.

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-pedido-claro.png"><img src="docs/img/aviso-pedido-escuro.png" alt="Um agente de IA pede permissão para gravar vídeo da janela do Chrome por 30 s, com os botões Negar e Permitir"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-mudanca-claro.png"><img src="docs/img/aviso-mudanca-escuro.png" alt="Um agente de IA pede para aumentar o limite de gravação de 1 para 2 minutos e explica o motivo"></picture> |
| **Perguntar antes:** nada é capturado até você clicar em Permitir. | **Mudar um limite:** o agente diz o que precisa e por quê. |

**O que o agente pode fazer**

| Ferramenta | O que faz |
|---|---|
| `capture` | Print de um monitor, de uma região ou de uma janela (mesmo coberta por outras). Pode salvar com nome, numa subpasta. |
| `record` | MP4 ou GIF de um monitor, de uma região ou de uma janela, até o seu limite. Você vê a barra de gravação e pode parar. |
| `list_monitors`, `list_windows` | Encontrar o que capturar. |
| `get_settings` | Saber os seus limites antes de começar. |
| `request_settings_change` | Pedir outra configuração, como explicado acima. |

**Conectar um agente**

1. No Trailshot, abra Configurações → **Agentes de IA** e ligue **Permitir agentes de IA**.
2. Clique em **Copiar** ao lado de *Configuração do agente* e cole na configuração do seu cliente MCP.

No Claude Code, o mesmo num comando só (pegue o token em **Copiar**, ao lado de *Token de acesso*):

```powershell
claude mcp add --scope user trailshot --env TRAILSHOT_TOKEN=SEU_TOKEN -- "$env:LOCALAPPDATA\Programs\Trailshot\trailshot.exe" --mcp
```

O Trailshot precisa estar aberto, na bandeja, enquanto o agente usa.

## Configurações

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-atalhos-claro.png">
    <img src="docs/img/config-atalhos-escuro.png" width="720" alt="Configurações do Trailshot, página de atalhos">
  </picture>
</p>

Tudo vale na hora, sem botão de salvar. Os atalhos são configuráveis e o Trailshot avisa quando um deles já está em uso por outro programa. A janela segue o tema claro ou escuro do Windows, e o programa inteiro fala português e inglês (no modo Automático, segue o idioma do Windows).

| Atalho padrão | O que faz |
|---|---|
| Print Screen | Print de uma região |
| Shift+Print Screen | Gravar vídeo |
| Ctrl+Shift+Print Screen | Gravar GIF |
| Ctrl+Shift+F9 / F10 | Pausar / parar a gravação |
| Ctrl+Shift+F7 / F8 | Som do computador / microfone |

## Instalação

1. Baixe o **trailshot-setup-*versão*.exe** da [última versão](https://github.com/lucasndas/trailshot-releases/releases/latest).
2. Abra o instalador. Ele instala só para o seu usuário, sem pedir senha de administrador.
3. O Trailshot fica no ícone da bandeja, ao lado do relógio. Clique com o botão direito para abrir as Configurações.

Prefere sem instalar? Baixe o **trailshot.exe** da mesma página e abra direto.

**"O Windows protegeu o computador"**: o instalador ainda não tem assinatura digital, então o Windows mostra esse aviso na primeira vez. Clique em *Mais informações* e depois em *Executar assim mesmo*.

**O Print Screen abre a Ferramenta de Captura?** Na página Geral das Configurações, o Trailshot mostra o aviso e corrige com um clique.

## Atualizações

O Trailshot instalado procura versões novas sozinho e avisa com uma notificação; um clique atualiza e reabre. Depois de atualizar, outra notificação mostra o que mudou, e a página Novidades das Configurações guarda o histórico de todas as versões. Dá para desligar a procura em Configurações → Geral.

## Requisitos

Windows 10 ou 11, 64 bits. Nas edições "N" do Windows, a gravação de vídeo precisa do Media Feature Pack.

## Licenças

O Trailshot usa a fonte [IBM Plex Sans](https://github.com/IBM/plex) (SIL Open Font License).
