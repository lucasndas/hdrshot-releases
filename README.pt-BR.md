<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">Trailshot</h1>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <b>Português</b>
</p>

<p align="center">
  A ferramenta de print e gravação de tela para Windows que o seu agente de IA usa.
</p>

<p align="center">
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe"><b>Baixar para Windows</b></a> (instalador de 4 MB)
  &nbsp;&nbsp;&nbsp;
  <a href="#conectar-o-seu-agente">Conectar o seu agente</a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://trailshot.app/pt/">trailshot.app</a>
</p>

<p align="center">
  <a href="https://github.com/lucasndas/trailshot-releases/releases/latest"><img alt="Versão mais recente" src="https://img.shields.io/github/v/release/lucasndas/trailshot-releases?label=vers%C3%A3o&color=1968c8"></a>
</p>

Agentes como o Claude Code e o Cursor usam o Trailshot pelo servidor MCP dele (o jeito padrão de um agente de IA usar ferramentas). Eles capturam qualquer programa, conferem cada imagem contra o que você pediu, deixam uma trilha de prints e, se você permitir, usam o próprio programa. Para você: Print Screen instantâneo, cores certas no HDR, vídeo e GIF.

**Grátis** para Windows 10 e 11 (64 bits). Sem conta e sem telemetria. Código fechado: este repositório guarda os instaladores e as notas das versões.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/trilha-claro.png">
    <img src="docs/img/trilha-escuro.png" width="560" alt="Exemplo: pedido para documentar como deixar o Trailshot em inglês, o agente salva 01-abrir-configuracoes.png e 02-pagina-geral.png, percebe que uma dica cobria a opção em 03-escolher-ingles.png e refaz, confere cada imagem e salva o conjunto com um README">
  </picture>
</p>

## Feito para agentes de IA

Peça ao seu agente para documentar um fluxo, conferir uma mudança na tela ou gravar um bug. Ele deixa o programa no ponto certo (com as ferramentas dele, ou pelo próprio Trailshot se você deixar ele agir) e usa o Trailshot para ver o resultado: captura cada passo, olha cada imagem para conferir se mostra o que você pediu, refaz o que não saiu certo e salva o conjunto, numerado, numa pasta.

Muitas ferramentas de print para agentes só enxergam páginas da web. O Trailshot captura o que estiver na tela do Windows: programas, jogos, vários monitores, HDR.

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/img/agente-claro.gif">
  <img src="docs/img/agente.gif" width="800" alt="Um agente de IA recebe o pedido de documentar como deixar o Trailshot em inglês, captura cada passo pelo Trailshot, confere as imagens, refaz um print em que uma dica cobria a opção e entrega a trilha de prints com um README">
  </picture>
</p>

<a id="conectar-o-seu-agente"></a>

## Conectar o seu agente

1. [Instale o Trailshot](#instalacao) e deixe ele aberto: ele fica na bandeja, perto do relógio.
2. Abra Configurações → **Agentes de IA** e ligue **Permitir agentes de IA**.
3. Em *Conectar um agente*, clique em **Comando** (Claude Code) ou **JSON** (Cursor, VS Code, Claude Desktop e outros). Os dois já vêm com a sua chave de acesso e o caminho do Trailshot.
4. Claude Code: cole o comando num terminal. Os outros: cole o JSON nas configurações de MCP do programa. Depois, abra uma conversa nova no agente.

O Comando é um servidor MCP via stdio, sem porta de rede (o Trailshot preenche a chave e o caminho):

```powershell
claude mcp add --scope user trailshot --env TRAILSHOT_TOKEN=SUA_CHAVE -- "C:\Users\voce\AppData\Local\Programs\Trailshot\trailshot.exe" --mcp
```

O JSON tem este formato:

```json
{
  "mcpServers": {
    "trailshot": {
      "command": "C:\\Users\\voce\\AppData\\Local\\Programs\\Trailshot\\trailshot.exe",
      "args": ["--mcp"],
      "env": { "TRAILSHOT_TOKEN": "SUA_CHAVE" }
    }
  }
}
```

Cole nas configurações de MCP do seu usuário, não num arquivo de projeto que vai para o git. Se a chave vazar, clique em **Gerar nova** nas Configurações.

<details>
<summary><b>Não conecta?</b></summary>

- **O Trailshot está aberto?** O ícone dele precisa estar perto do relógio enquanto o agente usa.
- **Permitir agentes de IA está ligado?** Desligado, nada fica escutando.
- **Gerou uma chave nova?** Copie o Comando ou o JSON de novo. Uma chave errada espera alguns segundos e mostra um aviso no canto da tela.
- **Usa o `trailshot.exe` sem instalar?** Use o Comando ou o JSON copiado pelo próprio Trailshot: ele tem o caminho certo.
- **O agente roda no WSL, num contêiner ou em outro computador?** O Trailshot só atende programas do seu usuário do Windows no mesmo PC. Rode o agente pelo lado do Windows.
- **O agente ainda não vê o Trailshot?** Abra uma conversa nova. No Claude Code, `claude mcp list` mostra se ele está conectado.

</details>

<details>
<summary><b>Todas as ferramentas que o agente recebe</b></summary>

| Ferramenta | O que faz |
|---|---|
| `capture` | Print de um monitor, de uma região ou de uma janela (mesmo coberta por outras), com as cores certas no HDR. Pode salvar com nome, numa pasta, para o fluxo documentado ficar em ordem, desenhar setas, retângulos, marca-texto e texto, borrar dados pessoais e copiar para a área de transferência se você deixar. |
| `annotate` | Anota um print salvo com as mesmas ferramentas que você usa (seta, retângulo, marca-texto, linha, texto e borrar). Anotar de novo troca as marcas anteriores, então o agente corrige uma que caiu no lugar errado. |
| `record` | MP4 ou GIF de um monitor, de uma região ou de uma janela, até o limite que você definir. Você vê a barra de gravação e pode parar. |
| `list_monitors`, `list_windows` | Os monitores e as janelas abertas, com nome e tamanho. |
| `find_elements` | Os botões, campos e links de uma janela, pelo nome, com a posição exata. As anotações podem apontar para um elemento pelo nome em vez de pixels. |
| `get_settings` | Os limites que você definiu, antes de começar. |
| `request_settings_change` | Pedir uma gravação mais longa ou imagens maiores, se você deixar. |
| `desktop_*` | Usar os programas: ler a janela, clicar, preencher campos, escolher opções, rolar, apertar teclas e abrir programas. **Só se você permitir** (veja abaixo). Umas 55 ferramentas do [agent-desktop](https://github.com/vercel-labs/agent-desktop), de código aberto (Vercel Labs, Apache-2.0), que vai junto com o Trailshot. Elas sempre aparecem na lista; com as Ações do agente desligadas, o Trailshot recusa. |

Toda imagem devolvida diz como os pixels dela correspondem às coordenadas da tela.

</details>

## Você continua no controle

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-agentes-claro.png">
    <img src="docs/img/config-agentes-escuro.png" width="720" alt="Configurações, página Agentes de IA: permitir agentes, conectar um agente (comando ou JSON), chave de acesso, permissões para prints e gravações, mudanças pedidas pelo agente e área de transferência, e os limites de gravação, de tamanho da imagem e a espera após chave errada">
  </picture>
</p>

- **Desligado até você ligar.** Ligado, o Trailshot só atende o seu próprio usuário do Windows, não abre porta de rede e todo pedido precisa da sua chave de acesso. Uma chave nova cancela a antiga na hora.
- **Prints e gravações:** perguntar antes, mostrar um aviso ou sem aviso. Os pedidos aparecem no canto da tela sem tirar o foco do seu jogo.
- **Os seus limites:** o tempo máximo de gravação (ou nenhuma gravação) e o tamanho das imagens enviadas ao agente.
- **Mudar configurações é com você:** o agente pode pedir; você escolhe se é recusado, perguntado ou permitido. O acesso e a chave nunca ficam por conta do agente.
- **Para onde vão os seus prints:** o Trailshot não manda nada para lugar nenhum. As imagens vão só para o agente que você conectou e, dele, para o provedor de IA dele; para telas sensíveis, use borrar, uma imagem menor ou *Perguntar*. A busca por atualizações só fala com o GitHub e pode ser desligada.
- Os avisos do próprio Trailshot nunca aparecem nos seus prints nem nas gravações.

| | |
|---|---|
| <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-pedido-claro.png"><img src="docs/img/aviso-pedido-escuro.png" alt="Um agente de IA pede permissão para gravar vídeo da janela do Chrome por 30 s, com os botões Negar e Permitir e o tempo que falta para negar sozinho"></picture> | <picture><source media="(prefers-color-scheme: light)" srcset="docs/img/aviso-mudanca-claro.png"><img src="docs/img/aviso-mudanca-escuro.png" alt="Um agente de IA pede para aumentar a duração máxima das gravações de 1 para 2 minutos e explica o motivo"></picture> |
| **Perguntar antes:** nada é capturado até você clicar em Permitir. | **Mudar um limite:** o agente diz o que precisa e por quê. |

### Quando o agente usa os seus programas

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-acoes-claro.png">
    <img src="docs/img/config-acoes-escuro.png" width="720" alt="Configurações, página Ações do agente: clicar, digitar e abrir programas (não permitir, perguntar ou permitir), mostrar o cursor do agente, mouse e teclado de verdade, o atalho para parar o agente e como é protegido">
  </picture>
</p>

- **Desligado por padrão.** Em Configurações → Ações do agente: não permitir (o padrão), perguntar antes de cada ação (com *Tudo por 5 min* para não perguntar por um tempo) ou permitir com um aviso.
- **Fora do seu caminho.** Ele age pela acessibilidade do Windows: os programas que ele abre ficam atrás das suas janelas e o seu mouse continua seu. Um segundo cursor, só dele, mostra onde ele age; se o programa estiver coberto, um aviso diz o que ele está fazendo.
- **Nunca digita senhas.** Campos de senha são sempre recusados, mesmo com tudo permitido.
- **Mouse e teclado de verdade** fica desligado a não ser que você ligue, para programas sem controles acessíveis; aí o agente move o seu mouse.
- **Para na hora:** Ctrl+Shift+F12, um clique no ícone perto do relógio (âmbar enquanto o agente age) ou o botão *Parar* do aviso.

Mais em [Como o acesso de agentes é protegido](https://trailshot.app/pt/seguranca/#agentes).

## E para você: aperte Print Screen e cole

<p align="center">
  <img src="docs/img/demo.gif" width="800" alt="Print Screen congela a tela, a região é selecionada, uma seta é desenhada e a imagem é copiada">
</p>

A tela congela, você arrasta para escolher a região e, ao soltar, a imagem já está na área de transferência. O Ctrl+V funciona na hora, sem esperar o programa salvar nada.

Passe o mouse sobre uma janela, um painel ou até um botão dentro do navegador e clique: o Trailshot seleciona o elemento inteiro. A rodinha do mouse troca de nível (botão, painel, janela). Depois é só ajustar as bordas e anotar com lápis, linha, seta, retângulo, marca-texto, texto e borrar, em oito cores, com desfazer. Copiar continua sendo só o Enter.

### Esconda nomes, e-mails e telefones

<p align="center">
  <img src="docs/img/borrar.gif" width="800" alt="Print Screen numa lista de clientes, a ferramenta Borrar passa por cima das colunas de e-mail e telefone, que ficam ilegíveis, e a imagem é copiada">
</p>

Escolha **Borrar** (o ícone de gota) na barra e arraste por cima do que não pode aparecer: fica ilegível antes de o print sair da sua tela. O seu agente também borra: num fluxo documentado, ele esconde os dados pessoais antes de entregar a trilha.

## Vídeo e GIF

<p align="center">
  <img src="docs/img/gravando.png" width="800" alt="Região marcada em vermelho com a barra de gravação: tempo, som do computador, microfone, pausar e parar">
</p>

- **Vídeo MP4** (H.264 ou HEVC) com o encoder de hardware da sua placa de vídeo, com o som do computador e o microfone que você escolher. Dá para ligar e desligar cada um, ou trocar de microfone, durante a gravação.
- **GIF** com as cores escolhidas quadro a quadro; cada quadro guarda só o que mudou, então os arquivos ficam pequenos.
- Grave uma região, uma janela (seguida se você mover) ou a tela inteira. A gravação atravessa monitores e pausa sozinha se a janela gravada for minimizada.

## As cores certas no HDR

Com o HDR ligado, muitas ferramentas de captura entregam prints lavados, porque leem a tela pelo caminho antigo de captura em SDR (GDI). O Trailshot captura a imagem HDR inteira e converte usando o nível de branco do seu monitor. O resultado fica igual ao que você vê, até por cima de jogos em tela cheia, e o seu agente recebe as mesmas cores certas.

## Configurações e atalhos

Toda mudança vale na hora, sem botão de salvar. Os atalhos são configuráveis e o Trailshot avisa quando um deles já é usado por outro programa. A janela segue o tema claro ou escuro do Windows, funciona inteira pelo teclado e com leitores de tela, e o programa todo fala português e inglês (Automático segue o idioma do Windows).

| Atalho padrão | O que faz |
|---|---|
| Print Screen | Print de uma região |
| Shift+Print Screen | Gravar vídeo |
| Ctrl+Shift+Print Screen | Gravar GIF |
| Ctrl+Shift+F9 / F10 | Pausar / parar a gravação |
| Ctrl+Shift+F7 / F8 | Som do computador / microfone |
| Ctrl+Shift+F12 | Parar as ações do agente |

<a id="instalacao"></a>

## Instalação

1. Baixe o **[trailshot-setup.exe](https://github.com/lucasndas/trailshot-releases/releases/latest/download/trailshot-setup.exe)** (sempre a versão mais recente).
2. Abra o instalador. Ele instala só para o seu usuário, sem pedir senha de administrador.
3. O Trailshot fica na bandeja, perto do relógio. Clique com o botão direito para abrir as Configurações.

Depois: [conecte o seu agente](#conectar-o-seu-agente).

Prefere não instalar? Baixe o **trailshot.exe** da [versão mais recente](https://github.com/lucasndas/trailshot-releases/releases/latest) e abra direto (as ações do agente precisam do instalador, que traz o componente agent-desktop).

**"O Windows protegeu o computador"**: o instalador ainda não tem assinatura digital, então o Windows mostra esse aviso na primeira vez. Clique em *Mais informações* e depois em *Executar assim mesmo*. Para conferir o download, compare com o `SHA256SUMS.txt` da [versão](https://github.com/lucasndas/trailshot-releases/releases/latest): `Get-FileHash trailshot-setup.exe` no PowerShell.

**O Print Screen abre a Ferramenta de Captura?** Na página Geral das Configurações, o Trailshot mostra um aviso e corrige com um clique.

**Para desinstalar**, use Configurações do Windows → Aplicativos. O `trailshot.exe` sem instalar deixa só as configurações em `%APPDATA%\Trailshot`.

## Atualizações

O Trailshot procura versões novas sozinho e avisa com uma notificação; um clique atualiza e abre de novo. Depois de atualizar, outra notificação mostra o que mudou, e a página Novidades nas Configurações guarda o histórico de todas as versões. Dá para desligar a busca em Configurações → Geral.

## Requisitos

Windows 10 ou 11, 64 bits. Nas edições "N" do Windows, a gravação de vídeo precisa do Media Feature Pack.

## Suporte, privacidade e termos

- Achou um problema ou tem uma ideia? [Abra uma issue](https://github.com/lucasndas/trailshot-releases/issues).
- Problema de segurança? Veja [como relatar em particular](https://trailshot.app/pt/seguranca/).
- [Política de privacidade](https://trailshot.app/pt/privacidade/) e [termos de uso](https://trailshot.app/pt/termos/).

## Licenças

O Trailshot é gratuito, conforme os [termos de uso](https://trailshot.app/pt/termos/); o código-fonte não é público. Ele usa a fonte [IBM Plex Sans](https://github.com/IBM/plex) (SIL Open Font License) e, nas ações do agente, o [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0). A lista completa está em [trailshot.app/pt/licencas](https://trailshot.app/pt/licencas/) e no THIRD-PARTY-NOTICES.txt da pasta de instalação.
