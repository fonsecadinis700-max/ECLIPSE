# What's new

## 1.12.23
- **Your music, on a vinyl record.** The songs on your PC play on Home in place of the background music, each with the cover of its album. On a regular PC, choose the folder in Settings → Sound and controller → Your music; nothing plays from your files until you do. On ARM64 it is your Music folder. Your files are only read, and `ffmpeg` is needed.
- **Control centre on the Share button.** A tap on Share (Select, Create) opens sound, brightness and shortcuts. Holding it still takes a picture. The centre button no longer opens it; with a game open, it pauses as before.
- **Jump from letter to letter.** With many games, L2 and R2 take you straight to the letter you want.
- **Year, genre and players** on console games, and repeated versions of the same game in one card.
- **Covers.** One missing cover no longer stops the others, misspelled names are found too, games without a cover get a drawn one, and you can change a cover with the controller.
- **Smoother and lighter.** Moving around Home no longer reads the RetroArch settings again at every step, the shelf is prepared ahead of time, and a controller shows up as soon as you connect it.
- **Safer.** A new account no longer gets your notes, a child doesn't see the games you hid, hours aren't lost when the disk is full, and a download that stops or arrives damaged is noticed. If RetroArch fails on start, ECLIPSE opens the game again.

**Português**

- **As tuas músicas, num vinil.** As músicas do teu PC tocam no Início em vez da música ambiente, cada uma com a capa do seu álbum. Num PC normal, escolhe a pasta em Definições → Som e comando → As tuas músicas; até lá, nenhum ficheiro teu toca. Em ARM64 é a pasta Música. Os ficheiros são só lidos, e é preciso o `ffmpeg`.
- **Centro de controlo no botão Share.** Um toque no Share (Select, Create) abre o som, o brilho e os atalhos. Segurar continua a tirar uma fotografia. O botão central deixa de o abrir; com um jogo aberto, faz pausa como antes.
- **Salta de letra em letra.** Com muitos jogos, L2 e R2 levam-te logo à letra que queres.
- **Ano, género e jogadores** nos jogos de consola, e versões repetidas do mesmo jogo num só cartão.
- **Capas.** Uma capa em falta já não para as outras, nomes com erros também são encontrados, quem não tem capa ganha uma desenhada, e podes mudar a capa com o comando.
- **Mais suave e mais leve.** Andar pelo Início já não volta a ler as definições do RetroArch a cada passo, a estante é preparada com antecedência, e o comando aparece logo que o ligas.
- **Mais seguro.** Uma conta nova já não recebe as tuas notas, a criança não vê os jogos que escondeste, as horas não se perdem com o disco cheio, e uma transferência que pare ou venha estragada é detetada. Se o RetroArch falhar ao arrancar, o ECLIPSE volta a abrir o jogo.

## 1.12.22
- **Cartridge and disc, always in sight.** They now go into the console when you play from Home as well, not only from the shelf, and the game opens once the animation has ended.
- **Closing a game, with nothing on top.** On desktops other than Hyprland and the like, the animation now waits for the game to leave the screen, and it also appears when you close the game from the emulator.
- **Safer updates.** ECLIPSE only offers a version once its file is complete online, always takes the one that is published at that moment, stops if it was withdrawn, and checks the file again right before installing it.

**Português**

- **Cartucho e disco, sempre à vista.** Entram agora na consola também quando jogas pelo Início, e não só pela estante, e o jogo abre quando a animação acaba.
- **Fechar um jogo, sem nada por cima.** Fora do Hyprland e semelhantes, a animação espera agora que o jogo saia do ecrã, e aparece também quando o fechas pelo emulador.
- **Atualizações mais seguras.** O ECLIPSE só propõe uma versão quando o ficheiro está completo na internet, vai sempre buscar a que está publicada nesse momento, desiste se ela tiver sido retirada, e volta a conferir o ficheiro mesmo antes de o instalar.

## 1.12.21
- **The cartridge always clicks in.** When you play from the Library, the game now waits a little over a second for the cartridge or the disc to go into the console. Before, a game that opened quickly could cover the animation.
- **Closing a game is always animated.** Closing it from the pause menu shrinks the game away and brings ECLIPSE back, now also on computers without Quickshell.

**Português**

- **O cartucho encaixa sempre.** Ao jogar pela Biblioteca, o jogo espera agora pouco mais de um segundo que o cartucho ou o disco entre na consola. Antes, um jogo que abrisse depressa podia tapar a animação.
- **Fechar um jogo tem sempre animação.** Ao fechá-lo no menu de pausa, o jogo encolhe e o ECLIPSE volta, agora também nos computadores sem o Quickshell.

## 1.12.20
- **See what changed.** After each update ECLIPSE opens a page with what is new, once. It stays in Settings → Help → What changed, with the previous versions too, and works without a connection.

**Português**

- **Vê o que mudou.** Depois de cada atualização o ECLIPSE abre uma página com as novidades, uma só vez. Fica em Definições → Ajuda → O que mudou, também com as versões anteriores, e funciona sem ligação.

## 1.12.19
RetroArch installs from inside ECLIPSE, old games come in by themselves, and themes can move.

- **RetroArch, without leaving ECLIPSE.** Choose Add game, then Console. If RetroArch is missing, a page asks which consoles you want, with those of your games already ticked, and installs everything with one button. No terminal, no password and no store.
- **It shows up when you need it.** A game whose console is missing offers to install it, and opens when it is done. It is also in Settings → Games and in the search. If you already have RetroArch, yours stays in charge and you can add the consoles you lack.
- **Official and separate.** The files come from the RetroArch project's own server and are checked before use. They go into ECLIPSE's folder: your RetroArch settings are not touched, and it can be uninstalled from the same page. Games and BIOS are not included. ECLIPSE tells you when a console needs its BIOS.
- **Old games come in by themselves.** Put them in the ROMs folder (`Games/roms`, or another one you choose) and they show up in the library, each under its console. They are only read, never moved or changed. A game you remove from the library stays out, and a child account does not get them. It is in Settings → Games, where it can be turned off.
- **Moving scenes.** Ten moving backgrounds, each with its own colours, inside the themes page. Nothing changes until you choose one. They rest when you are not on Home, and need `ffmpeg` to move; without it they stay still.

**Português**

O RetroArch instala-se dentro do ECLIPSE, os jogos antigos entram sozinhos, e os temas podem mexer-se.

- **O RetroArch, sem sair do ECLIPSE.** Escolhe Adicionar jogo e depois Consola. Se faltar o RetroArch, uma página pergunta que consolas queres, com as dos teus jogos já marcadas, e instala tudo com um botão. Sem terminal, sem palavra-passe e sem loja.
- **Aparece quando faz falta.** Um jogo de uma consola que falta oferece instalá-la, e abre no fim. Também está em Definições → Jogos e na pesquisa. Se já tens o RetroArch, o teu continua a mandar e podes juntar as consolas que faltam.
- **Oficial e à parte.** Os ficheiros vêm do servidor do próprio projeto RetroArch e são verificados antes de serem usados. Ficam na pasta do ECLIPSE: as tuas definições do RetroArch não são tocadas, e desinstala-se na mesma página. Não traz jogos nem BIOS. O ECLIPSE avisa quando uma consola precisa da BIOS.
- **Os jogos antigos entram sozinhos.** Põe-nos na pasta de ROMs (`Games/roms`, ou outra que escolhas) e aparecem na biblioteca, cada um na sua consola. Só são lidos, nunca movidos nem alterados. Um jogo que tires da biblioteca não volta, e uma conta de criança não os recebe. Está em Definições → Jogos, onde se pode desligar.
- **Cenários animados.** Dez fundos que se mexem, cada um com as suas cores, dentro da página dos temas. Nada muda até escolheres um. Descansam quando não estás no Início, e precisam do `ffmpeg` para se mexerem; sem ele ficam parados.

## 1.12.18
Steam and PC games are now laptops.

- **Laptops on the shelf.** They stand on their side like the other games, dark for Steam and silver for Lutris, Heroic and the rest, with a light in the colour of each game. Pick one and it comes off the shelf, shows the game's cover on its lid, lies down and opens, and the keyboard lights up.
- **The trailer on the screen.** The laptop plays the trailer the game has on Steam, with sound. Games that did not come from Steam are looked up by name, and only when the name is the same. Pressing Play goes into the screen, and never delays the game.
- **It stays light.** Each trailer is kept, so the next time it starts at once, up to 400 MB in all. Without a trailer, without a connection or without `ffmpeg`, the screen shows a picture of the game.
- **You are in charge.** Trailers follow the Steam option in Settings → Internet and the volume of the ambient music, and are silent in streamer mode. With reduced motion they do not play.
- Discs and cartridges stay as they were.

**Português**

Os jogos da Steam e de PC são agora portáteis.

- **Portáteis na estante.** Ficam de lado como os outros jogos, escuros para a Steam e prateados para o Lutris, o Heroic e o resto, com uma luz da cor de cada jogo. Escolhes um e ele sai da estante, mostra a capa do jogo na tampa, deita-se e abre, e o teclado acende-se.
- **O trailer no ecrã.** O portátil passa o trailer que o jogo tem na Steam, com som. Os jogos que não vieram da Steam são procurados pelo nome, e só quando o nome é igual. Carregar em Jogar entra pelo ecrã, e nunca atrasa o jogo.
- **Continua leve.** Cada trailer fica guardado, para da próxima vez começar logo, até 400 MB no total. Sem trailer, sem ligação ou sem `ffmpeg`, o ecrã mostra uma imagem do jogo.
- **Mandas tu.** Os trailers seguem a opção da Steam em Definições → Internet e o volume da música ambiente, e não têm som no modo streamer. Com menos movimento, não passam.
- Os discos e os cartuchos ficam como estavam.

## 1.12.17
- **A simpler themes page.** "Your colour" and its row of colours are gone: the page now has only the ready-made themes and the background. If you were already using a colour of your own, it stays until you choose a theme.

**Português**

- **Página de temas mais simples.** Saíram "A tua cor" e a fila de cores: a página ficou só com os temas prontos e o fundo. Se já usavas uma cor tua, ela continua até escolheres um tema.

## 1.12.16
Same looks, much lighter to move around in.

- **Moving between games on Home answers at once.** ECLIPSE opened the covers and logos from the disk at every step, which held the screen for about 40 ms, and 100 ms when the row turned. They now stay in memory, with a limit, and the games next to you are prepared in advance: about 4 ms.
- **Going back to Home** no longer stops for a moment either.
- **The library opens in about half the time** the first time. The shelf is drawn little by little while you rest on Home, and never while you are moving.
- **Pages open sooner the first time.** Part of the work that was done when opening each page is now done when the app is built. The download grows by about 5 MB.

**Português**

O mesmo aspeto, muito mais leve a navegar.

- **Passar de um jogo para outro no Início responde logo.** O ECLIPSE abria as capas e os logótipos do disco a cada passo, o que prendia o ecrã cerca de 40 ms, e 100 ms quando a fila virava. Agora ficam em memória, com um limite, e os jogos do lado são preparados antes: cerca de 4 ms.
- **Voltar ao Início** também já não para por um instante.
- **A biblioteca abre em cerca de metade do tempo** da primeira vez. A estante vai sendo desenhada enquanto estás parado no Início, e nunca enquanto te mexes.
- **As páginas abrem mais cedo da primeira vez.** Parte do trabalho que era feito ao abrir cada página passou a ser feita quando a app é criada. O ficheiro cresce uns 5 MB.

## 1.12.15
A version about keeping your things safe. Nothing changes in how ECLIPSE looks.

- **Safer saves.** Restoring an old RetroArch save always keeps the current one first, whatever its size. If that copy can't be made, nothing is replaced and ECLIPSE says so. When a game's saves are over 200 MB, its page now tells you they aren't copied after each session.
- **Your library is never replaced.** If the settings file is missing but there are games or accounts, ECLIPSE no longer treats the computer as new, and an account brought from another PC comes in beside them.
- **The adults' PIN holds.** Settings are kept twice, so one damaged file no longer loses them. If both copies are damaged, whatever the PIN protects stays closed, and ECLIPSE explains how to fix it.
- **Updates that can go back.** If a new version opens no window within 90 seconds, ECLIPSE closes it and returns to the previous one by itself.
- Fixed: the time spent copying saves counted as play time.

**Português**

- **Gravações mais seguras.** Repor uma gravação antiga do RetroArch guarda sempre primeiro a atual, seja qual for o tamanho. Se essa cópia não puder ser feita, nada é substituído e o ECLIPSE avisa. Quando as gravações de um jogo passam dos 200 MB, a página dele diz que não são copiadas no fim de cada sessão.
- **A tua biblioteca nunca é substituída.** Se faltar o ficheiro das definições mas houver jogos ou contas, o ECLIPSE já não trata o computador como novo, e uma conta trazida de outro PC entra ao lado das que existem.
- **O PIN dos adultos aguenta-se.** As definições ficam guardadas duas vezes, por isso um ficheiro danificado já não as perde. Se as duas cópias se estragarem, o que o PIN protege fica fechado e o ECLIPSE explica como resolver.
- **Atualizações que voltam atrás.** Se uma versão nova não abrir nenhuma janela em 90 segundos, o ECLIPSE fecha-a e volta sozinho à anterior.
- Corrigido: o tempo a copiar as gravações contava como tempo de jogo.

## 1.12.14
- **The library is now a shelf.** Every game stands side on, in its own shape: disc cases, cartridges and books for Steam and PC games, grouped by console. Pick one and it comes off the shelf, with the time played, the last session, your note and Play next to it.
- **Cases open.** Disc games open like a book, with the disc turning inside, printed with the game's picture. Cartridges turn once and show their front and back.
- **New sounds.** The case or the book opening, the disc going in and the cartridge clicking into place when you press Play. They follow the sound setting and never delay the game.
- **Steam books carry the game's cover.** When Steam has not kept it on this PC, ECLIPSE asks Steam for the current one. This follows the same setting as before, in Settings → Internet.
- **The shelf changes with the theme:** warm wood, glass or the colour you picked.
- **Covers are still there.** The Covers button in the library brings back the usual list, and each account remembers its choice.
- **A new search field** in the library: it lights up in the colour of your theme and has a cross to clear it.
- Fixed: with the keyboard, the arrows got stuck in the library's search field.

**Português**

- **A biblioteca agora é uma estante.** Os jogos estão todos de lado, cada um no seu formato: caixas de disco, cartuchos e livros para os jogos da Steam e de PC, arrumados por consola. Escolhes um e ele sai da prateleira, com o tempo jogado, a última sessão, a tua nota e Jogar ao lado.
- **As caixas abrem.** Os jogos de disco abrem como um livro, com o disco a girar lá dentro com a arte do jogo. Os cartuchos dão uma volta e mostram a frente e as costas.
- **Sons novos.** A caixa ou o livro a abrir, o disco a entrar e o cartucho a encaixar quando carregas em Jogar. Seguem a opção dos sons e nunca atrasam o jogo.
- **Os livros da Steam levam a capa do jogo.** Quando a Steam não a tem guardada neste PC, o ECLIPSE pede-lhe a atual. Segue a mesma opção de antes, em Definições → Internet.
- **A estante muda com o tema:** madeira quente, vidro ou a cor que escolheste.
- **As capas continuam lá.** O botão Capas, na biblioteca, volta à lista de sempre, e cada conta lembra-se da sua escolha.
- **Pesquisa nova** na biblioteca: acende com a cor do teu tema e tem uma cruz para limpar.
- Corrigido: com o teclado, as setas ficavam presas na pesquisa da biblioteca.

## 1.12.13
- **The library scrolls.** No more pages: go down to the last game, and in collections too. Only the pictures near the screen stay in memory.
- **Add game, all new.** Three steps: say where the game is from (this PC, a console, Steam, Heroic or Lutris), pick it from the games ECLIPSE found, and see its cover before you save, or save and play. No typing, and everything works with a controller. The full form is still there under More options.
- **L1 and R1 go all the way.** They pass over Settings without opening it and reach the bell, power and profile. Inside Settings they move between tabs.
- **Only games in the library.** Steam runtimes, Proton and SteamVR stay hidden unless you ask for them in Settings, wherever they were imported from.
- Each option in Settings has its own icon.
- Fixed: the circles were off-centre when choosing a theme in the first setup.
- Fixed: ECLIPSE could appear twice in the applications menu when installed with Gear Lever.
- Fixed: with a controller, going down in Add game skipped the text fields.

**Português**

- **A biblioteca desliza.** Acabaram as páginas: desce até ao último jogo, e nas coleções também. Só ficam em memória as imagens perto do ecrã.
- **Adicionar jogo, feito de novo.** Três passos: dizes de onde vem o jogo (este PC, consola, Steam, Heroic ou Lutris), escolhes entre os que o ECLIPSE encontrou e vês a capa antes de guardar, ou guardas e jogas. Sem escrever nada, e tudo com o comando. O formulário completo continua em Mais opções.
- **L1 e R1 vão até ao fim.** Passam pelas Definições sem as abrir e chegam ao sino, à energia e ao perfil. Dentro das Definições mudam de separador.
- **Só jogos na biblioteca.** Os runtimes da Steam, o Proton e o SteamVR ficam escondidos, a não ser que os peças nas Definições, venham de onde vierem.
- Cada opção das Definições tem o seu ícone.
- Corrigido: os círculos estavam descentrados na escolha do tema, na primeira configuração.
- Corrigido: o ECLIPSE podia aparecer duas vezes no menu de aplicações quando instalado com o Gear Lever.
- Corrigido: com o comando, descer em Adicionar jogo saltava os campos de texto.

## 1.12.12
- **What shall I play?** replaces "Surprise me" in the library: say how much time you have and what you feel like, and ECLIPSE suggests three of your games. It uses the length of your own past sessions.
- **Real covers for PC games.** Local, Heroic and Lutris games without a picture look for one on Steam by name, with the description. Only when the name is the same, and never replacing a picture you have. This sends the name of those games to Steam; you can turn it off in Settings → Internet.
- **Status and note.** Mark a game as in progress, finished or for later, and leave yourself a note. It shows on the home and when you open the game, and the library can be filtered by status.
- **RetroAchievements.** Connect your account in Settings → Internet to see your achievements on the page of each console game. The key is kept in its own file and is never part of backups or reports.
- **Each theme has its own sounds.** The ECLIPSE theme sounds as before.
- Fixed: in other languages, some library buttons stayed in Portuguese until the library was opened.

**Português**

- **O que jogo hoje?** substitui o "Sortear" na biblioteca: dizes quanto tempo tens e o que te apetece, e o ECLIPSE sugere três jogos teus. Usa a duração das tuas sessões anteriores.
- **Capas verdadeiras nos jogos de PC.** Os jogos locais, do Heroic e do Lutris sem imagem procuram uma na Steam pelo nome, com a descrição. Só quando o nome é o mesmo, e nunca troca uma imagem tua. Para isso, o nome desses jogos é enviado à Steam; desliga-se em Definições → Internet.
- **Estado e nota.** Marca um jogo como a meio, acabado ou para depois, e deixa uma nota. Aparece no Início e quando abres o jogo, e a biblioteca filtra-se por estado.
- **RetroAchievements.** Liga a tua conta em Definições → Internet para veres as conquistas na página de cada jogo de consola. A chave fica num ficheiro próprio e nunca vai nas cópias nem nos relatórios.
- **Cada tema tem os seus sons.** O tema ECLIPSE soa como antes.
- Corrigido: noutros idiomas, alguns botões da biblioteca ficavam em português até a abrires.

## 1.12.11
- The Play button and the wave on the home slowly take the colour of the chosen game.
- When you play, the game's cover grows from its place until it fills the screen.
- Games without a cover get one drawn by ECLIPSE. Each game always keeps the same picture and colour.
- The page of a game shows more of its picture, and your screenshots are larger.
- Settings use large switches in the colour of the theme instead of small boxes.
- Small fixes: the letter J is no longer cut off, nor is the glow of the first game; clearer icons; play history in hours and minutes.

**Português**

- O botão Jogar e a onda do Início ganham devagar a cor do jogo escolhido.
- Ao jogar, a capa cresce a partir do seu lugar até encher o ecrã.
- Os jogos sem capa têm uma desenhada pelo ECLIPSE. Cada jogo fica sempre com o mesmo desenho e a mesma cor.
- A página do jogo mostra mais da imagem, e as tuas capturas são maiores.
- As Definições têm interruptores grandes na cor do tema, em vez de caixinhas.
- Acertos: a letra J já não aparece cortada, nem o brilho do primeiro jogo; ícones mais claros; histórico em horas e minutos.

## 1.12.10
- Discord: your profile now shows that you are on ECLIPSE and the game you are playing. It needs the Discord app open on the same PC; it does not work with Discord in the browser.
- It is on by default. Turn it off in Settings > Internet. Streamer mode hides the game's name, hidden games are not named, and child accounts show nothing.

**Português**

- Discord: o teu perfil já mostra que estás no ECLIPSE e o jogo que tens aberto. Precisa da app do Discord aberta no mesmo PC; com o Discord no navegador não funciona.
- Vem ligado. Desliga-se em Definições > Internet. O modo streamer esconde o nome do jogo, os jogos escondidos não são nomeados e as contas de criança não mostram nada.

## 1.12.9
- KDE and GNOME: the pause menu, going back to the game and returning to ECLIPSE now work there too. Until now they only worked fully on Hyprland and Sway. On GNOME, games that run as native Wayland windows still cannot be brought to the front by ECLIPSE; Steam and Proton games are not affected.
- The screen no longer turns off or locks while you play or use ECLIPSE with a controller. Paused or idle, your PC's normal settings apply.
- Screenshots now work on systems without a capture tool, such as recent GNOME. The first time, the system may ask for permission.
- Games from Steam installed through Snap are found.
- An unexpected error on a screen no longer closes the whole app.

**Português**

- KDE e GNOME: o menu de pausa, voltar ao jogo e voltar ao ECLIPSE já funcionam lá também. Até aqui só funcionavam por completo em Hyprland e Sway. No GNOME, o ECLIPSE ainda não consegue trazer para a frente jogos que correm como janelas Wayland nativas; os da Steam e do Proton não são afetados.
- O ecrã já não se apaga nem bloqueia enquanto jogas ou usas o ECLIPSE com o comando. Em pausa ou parado, valem as definições normais do teu PC.
- As capturas de ecrã já funcionam em sistemas sem ferramenta de captura, como o GNOME recente. Da primeira vez, o sistema pode pedir autorização.
- Os jogos da Steam instalada por Snap são encontrados.
- Um erro inesperado num ecrã já não fecha a app inteira.

## 1.12.8
- New accounts see a photosensitivity warning before the home screen. It is in all five languages, and existing accounts do not see it.

**Português**

- Quem cria uma conta vê um aviso de fotossensibilidade antes de entrar no ecrã inicial. Está nos cinco idiomas, e quem já tem conta não o vê.

## 1.12.7
- When creating an account, the glow around the colours is now round. It used to be cut into a square.

**Português**

- Ao criar a conta, o brilho à volta das cores já é redondo. Antes ficava cortado em quadrado.

## 1.12.6
- When the app opens, its window now starts dark and at full screen size. On some systems the desktop showed for a moment and ECLIPSE appeared small in a corner.

**Português**

- Ao abrir a app, a janela já nasce escura e do tamanho do ecrã. Antes, em alguns sistemas, via-se o ambiente de trabalho por um instante e o ECLIPSE aparecia pequeno num canto.

## 1.12.5
- Buttons no longer turn grey when you hover over them or press them: they take the theme's colour and keep their border.

**Português**

- Os botões já não ficam cinzentos quando passas o rato por cima ou carregas neles: ficam com a cor do tema e mantêm a borda.

## 1.12.4
- Steam games: if Steam is closed, it now opens hidden, without its window covering ECLIPSE. Steam still shows its small "starting" window, and any question that needs an answer.
- The "Starting" screen stays until the game appears. Press B/○ to leave it.
- When you close the game, ECLIPSE comes straight back in full screen, without shrinking, at any resolution.
- Pressing Play twice no longer asks Steam for the game twice.

**Português**

- Jogos da Steam: se a Steam estiver fechada, abre escondida, sem a janela dela tapar o ECLIPSE. A Steam ainda mostra a sua janelinha "a iniciar", e as perguntas que precisem de resposta.
- O ecrã "A iniciar" fica até o jogo aparecer. Para sair dele, carrega em B/○.
- Quando fechas o jogo, o ECLIPSE volta logo em ecrã inteiro, sem encolher, em qualquer resolução.
- Carregar duas vezes em Jogar já não pede o jogo duas vezes à Steam.

## 1.12.3
- The on-screen keyboard appears and disappears with a simple animation: it slides up when opening and down when closing.
- With the keyboard open, pressing the left stick (L3) turns Caps Lock on and off.

**Português**

- O teclado do ecrã aparece e desaparece com uma animação simples: sobe ao abrir e desce ao fechar.
- Com o teclado aberto, carregar no analógico esquerdo (L3) liga e desliga o Caps Lock.

## 1.12.2
- New sleep screen: the clock sits inside the eclipse, with a light that goes round once a minute. Pictures of your latest games pass in the background, with their name and when you played them. It also shows the date and the batteries.
- After one minute the screen dims and drawing uses less power. On waking, the eclipse opens and shows Home.

**Português**

- Novo ecrã de suspensão: o relógio fica dentro do eclipse, com uma luz que dá a volta a cada minuto. Ao fundo passam as imagens dos últimos jogos, com o nome e quando os jogaste. Mostra também a data e as baterias.
- Ao fim de um minuto o ecrã escurece e o desenho gasta menos. Ao acordar, o eclipse abre-se e mostra o Início.

## 1.12.1
- Fix for a rare red patch that showed for a moment around the picture on the accounts page. ECLIPSE may now use more graphics memory (up to 128 MB).

**Português**

- Correção para uma mancha vermelha rara, por um instante, à volta da foto na página das contas. O ECLIPSE passa a poder usar mais memória gráfica (até 128 MB).

## 1.12.0
- **Streamer mode**: hides your name, your picture, ECLIPSE's notices, the Wi-Fi network and room codes. Turn it on in the Control centre or in Settings, Captures and video. Notices from other programs, such as Discord, are silenced in the system.
- **Your year in games**: hours, trophies and most played games in one picture to share. It is in Settings, Account and backups.
- **Child accounts**: time in Steam games that are in the library now counts towards the daily limit. Heroic and Lutris games do not count yet.
- **Recover a deleted account** from the accounts page.
- **Tips at the right moment**, each shown only once. Turn them off in Settings, Help.
- **Spanish and French**, with their flags in the language choice.

**Português**

- **Modo streamer**: esconde o teu nome, a tua foto, os avisos do ECLIPSE, a rede Wi-Fi e o código das salas. Liga-se no Centro de controlo ou em Definições, Capturas e vídeo. Os avisos de outros programas, como o Discord, silenciam-se no sistema.
- **O teu ano em jogos**: horas, troféus e os jogos mais jogados numa imagem para partilhares. Está em Definições, Conta e cópias.
- **Contas de criança**: o tempo dos jogos da Steam que estão na biblioteca já conta para o limite do dia. Os do Heroic e do Lutris ainda não.
- **Recuperar uma conta** eliminada, na página das contas.
- **Dicas na altura certa**, cada uma uma só vez. Desligam-se em Definições, Ajuda.
- **Espanhol e francês**, com as bandeiras na escolha do idioma.

## 1.11.1
- Fixed: at the end of the introduction, the picture was small in the middle of the eclipse. It now fills the whole sphere.

**Português**

- Corrigido: no fim da introdução, a foto ficava pequena no meio do eclipse. Agora enche a esfera toda.

## 1.11.0
- **New introduction** for new users: the controller answers when you press a button, the screen changes at once as you choose the colour, Steam games are found automatically and, at the end, the eclipse opens onto the home screen.
- **Your controller on screen**: the buttons shown at the bottom are now those of the controller you are using.

**Português**

- **Introdução nova** para quem começa do zero: o comando responde quando carregas num botão, escolhes a cor com o ecrã a mudar logo, os jogos da Steam são encontrados sozinhos e, no fim, o eclipse abre-se para o ecrã inicial.
- **O teu comando no ecrã**: os botões mostrados em baixo passam a ser os do comando que estás a usar.

## 1.10.3
- **Delete an account** directly from the accounts page. The main account always stays, and the deleted account's data is kept in a separate folder.
- **Take to another PC** is also on the accounts page, with a button that opens the folder where the file was saved.
- **Child accounts**: turning off, restarting or suspending ECLIPSE now asks for the PIN.

**Português**

- **Eliminar uma conta** diretamente na página das contas. A conta principal fica sempre, e os dados da eliminada ficam guardados numa pasta à parte.
- **Levar para outro PC** também na página das contas, com um botão para abrir a pasta onde ficou o ficheiro.
- **Contas de criança**: desligar, reiniciar ou suspender o ECLIPSE passa a pedir o PIN.

## 1.10.2
- Fixed: the large cover and the "Continue playing" row changed abruptly when moving between games, and buttons turned grey for a moment when opening a menu. Everything now changes smoothly.

**Português**

- Corrigido: a capa grande e a fila "Continuar a jogar" mudavam de repente ao trocar de jogo, e os botões ficavam cinzentos por um instante ao abrir um menu. Agora muda tudo com suavidade.

## 1.10.1
- Fixed: at the end of an update, the desktop showed for a moment before ECLIPSE came back. The screen now stays covered (on Wayland, with Quickshell installed).

**Português**

- Corrigido: no fim de uma atualização, o ambiente de trabalho aparecia por uns instantes antes de o ECLIPSE voltar. Agora o ecrã fica sempre cheio (em Wayland, com o Quickshell instalado).

## 1.10.0
- **Full-screen page for each game**: hours, goals, captures, videos and save points.
- **Settings with tabs** on the left, and **collections as folders** with the games' covers.
- **Search from anywhere**: press the right stick or F3.
- **Child accounts**: under "Add account", with daily time, chosen games and a PIN. Time in games opened through Steam does not count towards the limit.
- **Video of the last 30 seconds**: Select/Create + R1 during a game. Turn it on in Settings; it needs the `gpu-screen-recorder` program. It does not work in games opened through Steam.
- **Controllers page**: battery, Bluetooth, vibration and button test.
- **Take everything to another PC**: your account and saves in a single file. Games are not included.
- Trophy notices moved to the corner, and "Continue playing" no longer repeats the selected game.

**Português**

- **Página de cada jogo em ecrã inteiro**: horas, metas, capturas, vídeos e pontos guardados.
- **Definições com separadores** à esquerda e **coleções em pastas** com as capas dos jogos.
- **Pesquisa em qualquer lado**: carrega no analógico direito ou em F3.
- **Contas de criança**: em "Adicionar conta", com tempo por dia, jogos escolhidos e PIN. O tempo dos jogos abertos pela Steam não conta para o limite.
- **Vídeo dos últimos 30 segundos**: Select/Create + R1 durante o jogo. Liga-se nas Definições e precisa do programa `gpu-screen-recorder`. Não funciona nos jogos abertos pela Steam.
- **Página dos comandos**: bateria, Bluetooth, vibração e teste dos botões.
- **Levar tudo para outro PC**: a tua conta e as gravações num só ficheiro. Os jogos não vão incluídos.
- Os avisos dos troféus passam para o canto e "Continuar a jogar" já não repete o jogo escolhido.

## 1.9.2
- Animated flags in the language choice: Portugal, Brazil and the United Kingdom.

**Português**

- Bandeiras animadas na escolha do idioma: Portugal, Brasil e Reino Unido.

## 1.9.1
- Language choice before the accounts: Portuguese, Brazilian Portuguese or English. It only asks once.

**Português**

- Escolha do idioma antes das contas: português, português do Brasil ou inglês. Só pergunta uma vez.

## 1.9.0
- **Updates inside ECLIPSE**: it tells you, downloads, checks and installs without losing anything.
- **A living home screen**: animated background that follows the game, ambient music and the "Continue playing" row.
- **7 themes**, your own colour and your own background.
- **Automatic covers** for console games.
- **Control centre** on the controller's centre button: sound, brightness, Wi-Fi, Bluetooth, battery and shortcuts.
- **18 trophies** and a capture gallery (hold Select/Create for one second in a game).
- **Play with a friend** through RetroArch, on the same network or with a code.
- **Save points with a picture** and automatic backups of your saves.
- Controller **vibration**, "Report a problem" and the "About ECLIPSE" page.
- **Three languages**: Portuguese, Brazilian Portuguese and English.

**Português**

- **Atualizações dentro do ECLIPSE**: avisa, transfere, confere e instala sem perder nada.
- **Início vivo**: fundo animado que acompanha o jogo, música ambiente e a fila "Continuar a jogar".
- **7 temas**, a tua própria cor e o teu fundo.
- **Capas automáticas** para jogos de consola.
- **Centro de controlo** no botão central do comando: som, brilho, Wi-Fi, Bluetooth, bateria e atalhos.
- **18 troféus** e uma galeria de capturas (segura Select/Create durante um segundo num jogo).
- **Jogar com um amigo** pelo RetroArch, na mesma rede ou com um código.
- **Pontos guardados com imagem** e cópias automáticas das gravações.
- **Vibração** do comando, "Reportar um problema" e página "Acerca do ECLIPSE".
- **Três idiomas**: português, português do Brasil e inglês.
