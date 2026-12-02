<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">hdrshot</h1>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <b>Português</b>
</p>

<p align="center">
  Captura de tela para Windows com as cores certas no HDR.<br>
  Print instantâneo com anotações, GIF e vídeo, num programa leve que fica na bandeja.
</p>

<p align="center">
  <a href="https://github.com/lucasndas/hdrshot-releases/releases/latest"><b>Baixar para Windows</b></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/lucasndas/hdrshot-releases/releases">Todas as versões</a>
</p>

<p align="center">
  <img src="docs/img/demo.gif" width="860" alt="Print Screen congela a tela, a região é selecionada, uma seta é desenhada e a imagem é copiada">
</p>

## Aperte Print Screen e cole

A tela congela, você arrasta para escolher a região e, ao soltar, a imagem já está na área de transferência. O Ctrl+V funciona na hora, sem esperar o programa salvar nada.

Passe o mouse sobre uma janela, um painel ou até um botão dentro do navegador e clique: o hdrshot seleciona o elemento inteiro. A roda do mouse sobe e desce entre os níveis (botão, painel, janela).

<p align="center">
  <img src="docs/img/print.png" width="860" alt="Seleção sobre um gráfico com seta, retângulo e texto em vermelho e a barra de ferramentas ao lado">
</p>

Depois de selecionar, dá para ajustar as bordas e anotar: lápis, linha, seta, retângulo, marca-texto e texto, em oito cores, com desfazer. Copiar continua sendo um Enter.

## Cores certas com HDR

Com o HDR ligado, muitas ferramentas de captura entregam prints lavados, porque leem a tela no formato antigo do Windows. O hdrshot captura a imagem completa do HDR e a converte para o print usando o nível de branco do seu monitor. O resultado fica igual ao que você vê, inclusive por cima de jogos em tela cheia.

## Vídeo e GIF

<p align="center">
  <img src="docs/img/gravando.png" width="860" alt="Região marcada em vermelho com a barra de gravação: tempo, som do computador, microfone, pausar e parar">
</p>

- **Vídeo MP4** (H.264 ou HEVC) com o encoder de hardware da placa de vídeo, com o som do computador e o microfone. Os dois ligam e desligam durante a gravação.
- **Escolha o microfone** nas Configurações, no menu do ícone ou clicando com o botão direito no microfone da barra de gravação. Dá para trocar no meio da gravação.
- **GIF** com as cores escolhidas quadro a quadro; em cada quadro só entra o que mudou, então os arquivos ficam pequenos.
- Grave uma região, uma janela (ela é seguida se você movê-la) ou a tela inteira. A gravação atravessa monitores e pausa sozinha se a janela gravada for minimizada.

## Configurações

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-atalhos-claro.png">
    <img src="docs/img/config-atalhos-escuro.png" width="720" alt="Configurações do hdrshot, página de atalhos">
  </picture>
</p>

Tudo vale na hora, sem botão de salvar. Os atalhos são configuráveis e o hdrshot avisa quando um deles já está em uso por outro programa. A janela segue o tema claro ou escuro do Windows, e o programa inteiro fala português e inglês (no modo Automático, segue o idioma do Windows).

| Atalho padrão | O que faz |
|---|---|
| Print Screen | Print de uma região |
| Shift+Print Screen | Gravar vídeo |
| Ctrl+Shift+Print Screen | Gravar GIF |
| Ctrl+Shift+F9 / F10 | Pausar / parar a gravação |
| Ctrl+Shift+F7 / F8 | Som do computador / microfone |

## Instalação

1. Baixe o **hdrshot-setup-*versão*.exe** da [última versão](https://github.com/lucasndas/hdrshot-releases/releases/latest).
2. Abra o instalador. Ele instala só para o seu usuário, sem pedir senha de administrador.
3. O hdrshot fica no ícone da bandeja, ao lado do relógio. Clique com o botão direito para abrir as Configurações.

Prefere sem instalar? Baixe o **hdrshot.exe** da mesma página e abra direto.

**"O Windows protegeu o computador"**: o instalador ainda não tem assinatura digital, então o Windows mostra esse aviso na primeira vez. Clique em *Mais informações* e depois em *Executar assim mesmo*.

**O Print Screen abre a Ferramenta de Captura?** Na página Geral das Configurações, o hdrshot mostra o aviso e corrige com um clique.

## Atualizações

O hdrshot instalado procura versões novas sozinho e avisa com uma notificação; um clique atualiza e reabre. Depois de atualizar, outra notificação mostra o que mudou, e a página Novidades das Configurações guarda o histórico de todas as versões. Dá para desligar a procura em Configurações → Geral.

## Requisitos

Windows 10 ou 11, 64 bits. Nas edições "N" do Windows, a gravação de vídeo precisa do Media Feature Pack.

## Licenças

O hdrshot usa a fonte [IBM Plex Sans](https://github.com/IBM/plex) (SIL Open Font License).
