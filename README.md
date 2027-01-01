<div align="center">

<img src="imagens/introducao.webp" width="100%" alt="The eclipse opens onto the ECLIPSE home screen">

**Your game library on Linux, with the soul of a console.**

[![Version](https://img.shields.io/github/v/release/fonsecadinis700-max/ECLIPSE?label=version&color=8D42FF)](https://github.com/fonsecadinis700-max/ECLIPSE/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/fonsecadinis700-max/ECLIPSE/total?label=downloads&color=5B2BB8)](https://github.com/fonsecadinis700-max/ECLIPSE/releases)
![Linux](https://img.shields.io/badge/Linux-x86__64%20%C2%B7%20ARM64-2C2546)

### [⬇ Regular PC (Intel / AMD)](https://github.com/fonsecadinis700-max/ECLIPSE/releases/latest/download/ECLIPSE-x86_64.AppImage)  ·  [⬇ ARM64 PC](https://github.com/fonsecadinis700-max/ECLIPSE/releases/latest/download/ECLIPSE-aarch64.AppImage)

[English](#what-it-does) · [Português (Portugal)](#português-portugal) · [Português (Brasil)](#português-brasil)

</div>

## What it does

| | |
|---|---|
| 🎮 **Everything with a controller** | Opens in full screen and is fully usable with just the controller, like a console |
| 📚 **One single library** | Steam, Heroic (Epic, GOG, Amazon), Lutris, programs, and ROMs with RetroArch |
| 🧩 **RetroArch in one button** | Pick your consoles and ECLIPSE installs the emulator, without a terminal or a password |
| 📥 **Old games by themselves** | Drop your games in one folder and they join the library, each under its console |
| 🗄️ **A shelf of games** | Cases that open, cartridges, and laptops that play the trailer of your PC games, or a plain list of covers |
| 🖼️ **Automatic covers** | Finds covers for Steam, PC and console games, and draws one for the rest |
| 🎲 **What shall I play?** | Say how much time you have, and it suggests three of your games |
| 📝 **Status and note** | In progress, finished or for later, with a note for when you come back |
| ⏯️ **Pause on top of the game** | Save and load states, capture, sound, brightness and close |
| 💾 **Safe saves** | RetroArch saves are backed up automatically at the end of each session |
| 👥 **Play with a friend** | RetroArch rooms on the same network, or over the internet with a code |
| 🏆 **Trophies and statistics** | 18 trophies, hours played and a capture gallery |
| 🕹️ **RetroAchievements** | Your achievements on the page of each console game (needs a free account there) |
| 📅 **Your year in games** | Hours, trophies and most played games in one picture to share |
| 🎨 **Make it yours** | 7 themes with their own sounds, 10 moving scenes, your own background, your own music on a vinyl record and several accounts |
| 🔎 **Search from anywhere** | Press the right stick or F3 |
| 🎬 **Last 30 seconds** | Saves a video of what just happened (with `gpu-screen-recorder`) |
| 🔴 **Streamer mode** | Hides your name, notices and room codes while you are live |
| 🧒 **Child accounts** | Daily time limit (Steam games included), chosen games and a PIN |
| 📦 **Change PC** | Take your account and saves in a single file |
| 🌍 **5 languages** | English, Portuguese (Portugal and Brazil), Spanish and French |
| 🔄 **Updates itself** | Tells you, downloads and installs without losing anything |

<table>
<tr><td><img src="imagens/biblioteca.png" alt="Library"></td><td><img src="imagens/portatil.png" alt="A PC game opened as a laptop"></td></tr>
<tr><td><img src="imagens/escolher.png" alt="Suggestions of what to play"></td><td><img src="imagens/centro.png" alt="Control centre"></td></tr>
<tr><td><img src="imagens/temas.png" alt="Themes"></td><td><img src="imagens/trofeus.png" alt="Trophies"></td></tr>
<tr><td><img src="imagens/jogo.png" alt="A game's page"></td><td><img src="imagens/colecoes.png" alt="Collections as folders"></td></tr>
<tr><td><img src="imagens/definicoes.png" alt="Settings with tabs"></td><td><img src="imagens/comandos.png" alt="Controllers page"></td></tr>
<tr><td><img src="imagens/ano.png" alt="Your year in games"></td><td><img src="imagens/idioma.png" alt="Language choice with flags"></td></tr>
<tr><td><img src="imagens/atualizar.png" alt="Update"></td><td></td></tr>
</table>

<sub>The games in the pictures are made up. ECLIPSE does not include games, ROMs or BIOS files.</sub>

## Install

1. Download the file for your PC with the buttons at the top. If you are not sure which one, it is **x86_64**.
2. Give it permission: right-click → Properties → *allow executing file as program*.
3. Double-click it, choose your language and create your account. From then on it is in your applications menu.

Or in a terminal, in the folder where the file is:

```bash
chmod +x ECLIPSE-x86_64.AppImage
./ECLIPSE-x86_64.AppImage
```

> [!TIP]
> Keep the file in a folder where it can stay. If you move it, open it once with a double click and the menu entry is fixed.

**Arch, Manjaro, CachyOS, Omarchy:** you can also install it as a package. New versions are then installed by repeating the commands, not inside ECLIPSE:

```bash
mkdir eclipse && cd eclipse
curl -LO https://raw.githubusercontent.com/fonsecadinis700-max/ECLIPSE/main/arch/PKGBUILD
makepkg -si
```

**Good to have:** Steam (Steam games), RetroArch (ROMs; ECLIPSE can install it), ffmpeg (trailers and moving scenes) and Quickshell (pause menu on top of games; without it, pause opens in a simple window).

## Update

ECLIPSE tells you when there is a new version. Choose **Update now** and it restarts already updated. Only the AppImage is replaced: accounts, games, play time and settings stay in `~/.local/share/eclipse-appimage`.

Every update is signed and checked before it is installed. If the new version does not open, it goes back to the previous one by itself.

Coming from **1.8**? That one could not update itself yet: download this one once. Your account is still there.

## Privacy

No sign-up, online accounts, ads or data collection. The internet is only used to:

- ask GitHub whether there is a new version;
- get covers, descriptions and trailers from Steam, by the number of the game or by its name when it did not come from Steam, and covers from the libretro collection;
- get missing album covers for your own music from Deezer, by artist and title only. Your files never leave your computer;
- see your achievements, if you connect a RetroAchievements account. Your key stays on your computer and is only sent there;
- play with a friend, if you create or look for a room;
- download RetroArch and its consoles from the RetroArch project, if you ask ECLIPSE to install them.

The first three can be turned off in Settings.

On Linux, if the Discord app is open on the same PC, ECLIPSE tells it that you are on ECLIPSE and which game you are playing, so that it shows on your profile. This can be turned off in Settings too.

## Problems?

In ECLIPSE: **Settings → Report a problem**. It makes a file without names or personal folders, which you can add to a [new issue](https://github.com/fonsecadinis700-max/ECLIPSE/issues/new/choose).

<details><summary><b>"No application to open this file"</b></summary>

Your file manager does not open AppImages. Use the two terminal commands under Install once; after that, open it from the applications menu.
</details>
<details><summary><b>Remove everything</b></summary>

Delete the AppImage and, in `~/.local/share`, the folder `eclipse-appimage`, the file `applications/eclipse-appimage.desktop` and `icons/hicolor/scalable/apps/eclipse-appimage.svg`.
</details>

[What's new in each version](CHANGELOG.md) · [License](LICENSE.md) · [Third-party licenses](THIRD-PARTY-LICENSES.md)

---

## Português (Portugal)

**A tua biblioteca de jogos no Linux, com alma de consola.**

### O que faz

| | |
|---|---|
| 🎮 **Tudo com o comando** | Abre em ecrã inteiro e navega-se só com o comando, como numa consola |
| 📚 **Uma só biblioteca** | Steam, Heroic (Epic, GOG, Amazon), Lutris, programas e ROMs com RetroArch |
| 🧩 **RetroArch com um botão** | Escolhes as consolas e o ECLIPSE instala o emulador, sem terminal nem palavra-passe |
| 📥 **Jogos antigos sozinhos** | Põe os jogos numa pasta e entram na biblioteca, cada um na sua consola |
| 🗄️ **Uma estante de jogos** | Caixas que abrem, cartuchos, e portáteis que passam o trailer dos jogos de PC, ou só a lista das capas |
| 🖼️ **Capas automáticas** | Procura a capa dos jogos da Steam, de PC e de consola, e desenha uma para os outros |
| 🎲 **O que jogo hoje?** | Diz quanto tempo tens, e ele sugere três jogos teus |
| 📝 **Estado e nota** | A meio, acabado ou para depois, com uma nota para quando voltares |
| ⏯️ **Pausa por cima do jogo** | Guardar e carregar estado, capturar, som, brilho e fechar |
| 💾 **Gravações seguras** | Cópia automática das gravações do RetroArch no fim de cada sessão |
| 👥 **Jogar com um amigo** | Salas do RetroArch na mesma rede ou com um código pela internet |
| 🏆 **Troféus e estatísticas** | 18 troféus, horas de jogo e galeria de capturas |
| 🕹️ **RetroAchievements** | As tuas conquistas na página de cada jogo de consola (precisa de uma conta gratuita lá) |
| 📅 **O teu ano em jogos** | Horas, troféus e os mais jogados numa imagem para partilhares |
| 🎨 **Ao teu gosto** | 7 temas com sons próprios, 10 cenários animados, o teu fundo, as tuas músicas num vinil e várias contas |
| 🔎 **Pesquisa em qualquer lado** | Carrega no analógico direito ou em F3 |
| 🎬 **Últimos 30 segundos** | Guarda o vídeo do que acabou de acontecer (com o `gpu-screen-recorder`) |
| 🔴 **Modo streamer** | Esconde o teu nome, os avisos e o código das salas quando estás em direto |
| 🧒 **Contas de criança** | Tempo por dia (também nos jogos da Steam), jogos escolhidos e PIN |
| 📦 **Muda de PC** | Leva a conta e as gravações num só ficheiro |
| 🌍 **5 línguas** | Português de Portugal e do Brasil, inglês, espanhol e francês |
| 🔄 **Atualiza-se sozinho** | Avisa, transfere e instala sem perderes nada |

<sub>Os jogos das imagens são inventados. O ECLIPSE não inclui jogos, ROMs nem BIOS.</sub>

### Instalar

1. Transfere o ficheiro do teu PC nos botões do topo da página. Se não sabes qual é, é o **x86_64**.
2. Dá-lhe permissão: botão direito → Propriedades → *permitir executar como programa*.
3. Abre-o com duplo clique e cria a tua conta. A partir daí aparece no menu de aplicações.

Ou num terminal, na pasta do ficheiro:

```bash
chmod +x ECLIPSE-x86_64.AppImage
./ECLIPSE-x86_64.AppImage
```

> [!TIP]
> Guarda o ficheiro numa pasta onde vá ficar. Se o mudares de sítio, abre-o uma vez com duplo clique e o menu fica certo outra vez.

**Arch, Manjaro, CachyOS, Omarchy:** também o podes instalar como pacote. Assim, as versões novas instalam-se repetindo os comandos, e não dentro do ECLIPSE:

```bash
mkdir eclipse && cd eclipse
curl -LO https://raw.githubusercontent.com/fonsecadinis700-max/ECLIPSE/main/arch/PKGBUILD
makepkg -si
```

**Ajuda ter:** Steam (jogos da Steam), RetroArch (ROMs; o ECLIPSE pode instalá-lo), ffmpeg (trailers e cenários animados) e Quickshell (menu de pausa por cima dos jogos; sem ele, a pausa abre numa janela simples).

### Atualizar

O ECLIPSE avisa quando há uma versão nova. Carregas em **Atualizar agora** e ele reinicia já atualizado. Só o AppImage é trocado: contas, jogos, tempo de jogo e definições ficam em `~/.local/share/eclipse-appimage`.

Cada atualização vem assinada e é conferida antes de ser instalada. Se a versão nova não abrir, volta sozinho à anterior.

Vens da **1.8**? Essa ainda não se atualizava: transfere esta uma vez. A tua conta continua lá.

### Privacidade

Não há registo, contas online, publicidade nem recolha de dados. A internet só é usada para:

- perguntar ao GitHub se há uma versão nova;
- pedir capas, descrições e trailers à Steam, pelo número do jogo ou pelo nome quando não veio da Steam, e capas à coleção do libretro;
- pedir ao Deezer as capas de álbum que faltam nas tuas músicas, só com o artista e o título. Os ficheiros nunca saem do teu computador;
- ver as tuas conquistas, se ligares uma conta do RetroAchievements. A tua chave fica no teu computador e só é enviada para lá;
- jogar com um amigo, se criares ou procurares uma sala;
- descarregar o RetroArch e as consolas do projeto RetroArch, se pedires ao ECLIPSE para os instalar.

As três primeiras desligam-se nas Definições.

No Linux, se a app do Discord estiver aberta no mesmo PC, o ECLIPSE diz-lhe que estás no ECLIPSE e que jogo tens aberto, para aparecer no teu perfil. Também se desliga nas Definições.

### Problemas?

No ECLIPSE: **Definições → Reportar um problema**. Fica um ficheiro sem nomes nem pastas pessoais, que podes juntar a um [novo pedido](https://github.com/fonsecadinis700-max/ECLIPSE/issues/new/choose).

<details><summary><b>"Nenhuma aplicação para abrir"</b></summary>

O teu gestor de ficheiros não abre AppImage. Usa uma vez os dois comandos do terminal que estão em Instalar; depois abre pelo menu de aplicações.
</details>
<details><summary><b>Apagar tudo</b></summary>

Apaga o AppImage e, em `~/.local/share`, a pasta `eclipse-appimage`, o ficheiro `applications/eclipse-appimage.desktop` e `icons/hicolor/scalable/apps/eclipse-appimage.svg`.
</details>

[Novidades de cada versão](CHANGELOG.md) · [Licença](LICENSE.md) · [Licenças de terceiros](THIRD-PARTY-LICENSES.md)

---

## Português (Brasil)

Launcher de jogos para Linux com cara de console: Steam, Heroic, Lutris e ROMs em um só lugar, tudo com o controle.

1. Baixe o arquivo do seu PC nos botões lá em cima (na dúvida, **x86_64**).
2. Botão direito → Propriedades → permitir executar como programa.
3. Abra com duplo clique e crie a sua conta. Ele passa a aparecer no menu de aplicativos.

O idioma muda em **Configurações → Idioma**. As próximas versões chegam pelo próprio ECLIPSE, sem perder nada.
