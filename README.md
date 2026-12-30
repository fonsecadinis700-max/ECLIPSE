<div align="center">

<img src="imagens/introducao.webp" width="100%" alt="O eclipse abre-se para o ecrã inicial do ECLIPSE">

**A tua biblioteca de jogos no Linux, com alma de consola.**

[![Versão](https://img.shields.io/github/v/release/fonsecadinis700-max/ECLIPSE?label=vers%C3%A3o&color=8D42FF)](https://github.com/fonsecadinis700-max/ECLIPSE/releases/latest)
[![Transferências](https://img.shields.io/github/downloads/fonsecadinis700-max/ECLIPSE/total?label=transfer%C3%AAncias&color=5B2BB8)](https://github.com/fonsecadinis700-max/ECLIPSE/releases)
![Linux](https://img.shields.io/badge/Linux-x86__64%20%C2%B7%20ARM64-2C2546)

### [⬇ PC normal (Intel / AMD)](https://github.com/fonsecadinis700-max/ECLIPSE/releases/latest/download/ECLIPSE-x86_64.AppImage)  ·  [⬇ PC ARM64](https://github.com/fonsecadinis700-max/ECLIPSE/releases/latest/download/ECLIPSE-aarch64.AppImage)

[🪟 Windows 10/11 (beta)](https://github.com/fonsecadinis700-max/ECLIPSE/releases/download/windows-beta/ECLIPSE-windows-x86_64.exe)

[Português](#instalar) · [Português (Brasil)](#português-brasil) · [English](#english)

<img src="imagens/inicio.png" alt="Ecrã inicial do ECLIPSE">

</div>

## O que faz

| | |
|---|---|
| 🎮 **Tudo com o comando** | Abre em ecrã inteiro e navega-se só com o comando, como numa consola |
| 📚 **Uma só biblioteca** | Steam, Heroic (Epic, GOG, Amazon), Lutris, programas e ROMs com RetroArch |
| 🖼️ **Capas automáticas** | Procura a capa dos jogos da Steam e dos jogos de consola |
| ⏯️ **Pausa por cima do jogo** | Guardar e carregar estado, capturar, som, brilho e fechar |
| 💾 **Gravações seguras** | Cópia automática das gravações do RetroArch no fim de cada sessão |
| 👥 **Jogar com um amigo** | Salas do RetroArch na mesma rede ou com um código pela internet |
| 🏆 **Troféus e estatísticas** | 18 troféus, horas de jogo e galeria de capturas |
| 📅 **O teu ano em jogos** | Horas, troféus e os mais jogados numa imagem para partilhares |
| 🎨 **Ao teu gosto** | 7 temas, a tua cor, o teu fundo, música ambiente e várias contas |
| 🔎 **Pesquisa em qualquer lado** | Carrega no analógico direito ou em F3 |
| 🎬 **Últimos 30 segundos** | Guarda o vídeo do que acabou de acontecer (com o `gpu-screen-recorder`) |
| 🔴 **Modo streamer** | Esconde o teu nome, os avisos e o código das salas quando estás em direto |
| 🧒 **Contas de criança** | Tempo por dia (também nos jogos da Steam), jogos escolhidos e PIN |
| 📦 **Muda de PC** | Leva a conta e as gravações num só ficheiro |
| 🌍 **5 línguas** | Português de Portugal e do Brasil, inglês, espanhol e francês |
| 🔄 **Atualiza-se sozinho** | Avisa, transfere e instala sem perderes nada |

<table>
<tr><td><img src="imagens/centro.png" alt="Centro de controlo"></td><td><img src="imagens/temas.png" alt="Temas"></td></tr>
<tr><td><img src="imagens/trofeus.png" alt="Troféus"></td><td><img src="imagens/atualizar.png" alt="Atualização"></td></tr>
<tr><td><img src="imagens/jogo.png" alt="Página de um jogo"></td><td><img src="imagens/colecoes.png" alt="Coleções em pastas"></td></tr>
<tr><td><img src="imagens/definicoes.png" alt="Definições com separadores"></td><td><img src="imagens/comandos.png" alt="Página dos comandos"></td></tr>
<tr><td><img src="imagens/ano.png" alt="O teu ano em jogos"></td><td><img src="imagens/idioma.png" alt="Escolha do idioma com bandeiras"></td></tr>
</table>

<sub>Os jogos das imagens são inventados. O ECLIPSE não inclui jogos, ROMs nem BIOS.</sub>

## Instalar

1. Transfere o ficheiro do teu PC nos botões lá de cima. Se não sabes qual é, é o **x86_64**.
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

**Ajuda ter:** Steam (jogos da Steam), RetroArch (ROMs) e Quickshell (menu de pausa por cima dos jogos; sem ele, a pausa abre numa janela simples).

### Windows (beta)

Transfere o [ECLIPSE para Windows](https://github.com/fonsecadinis700-max/ECLIPSE/releases/tag/windows-beta), põe-no numa pasta onde vá ficar e abre-o. Se aparecer "O Windows protegeu o seu PC", carrega em **Mais informações → Executar mesmo assim**. É a mesma app, mas ainda em testes: a versão estável é a de Linux.

## Atualizar

O ECLIPSE avisa quando há uma versão nova. Carregas em **Atualizar agora** e ele reinicia já atualizado. Só o AppImage é trocado: contas, jogos, tempo de jogo e definições ficam em `~/.local/share/eclipse-appimage`.

Cada atualização vem assinada e é conferida antes de ser instalada. Se a versão nova não abrir, volta sozinho à anterior.

Vens da **1.8**? Essa ainda não se atualizava: transfere esta uma vez. A tua conta continua lá.

## Privacidade

Não há registo, contas online, publicidade nem recolha de dados. A internet só é usada para:

- perguntar ao GitHub se há uma versão nova;
- pedir capas e descrições à Steam e capas à coleção do libretro;
- jogar com um amigo, se criares ou procurares uma sala.

As duas primeiras desligam-se nas Definições.

## Problemas?

No ECLIPSE: **Definições → Reportar um problema**. Fica um ficheiro sem nomes nem pastas pessoais, que podes juntar a um [novo pedido](https://github.com/fonsecadinis700-max/ECLIPSE/issues/new/choose).

<details><summary><b>"Nenhuma aplicação para abrir"</b></summary>

O teu gestor de ficheiros não abre AppImage. Usa uma vez os dois comandos do terminal lá de cima; depois abre pelo menu de aplicações.
</details>
<details><summary><b>Apagar tudo</b></summary>

Apaga o AppImage e, em `~/.local/share`, a pasta `eclipse-appimage`, o ficheiro `applications/eclipse-appimage.desktop` e `icons/hicolor/scalable/apps/eclipse-appimage.svg`.
</details>

[Novidades de cada versão](NOVIDADES.md) · [Licença](LICENSE.md) · [Licenças de terceiros](LICENCAS-DE-TERCEIROS.md)

---

## Português (Brasil)

Launcher de jogos para Linux com cara de console: Steam, Heroic, Lutris e ROMs em um só lugar, tudo com o controle.

1. Baixe o arquivo do seu PC nos botões lá em cima (na dúvida, **x86_64**).
2. Botão direito → Propriedades → permitir executar como programa.
3. Abra com duplo clique e crie a sua conta. Ele passa a aparecer no menu de aplicativos.

O idioma muda em **Configurações → Idioma**. As próximas versões chegam pelo próprio ECLIPSE, sem perder nada.

## English

A console-style game launcher for Linux: Steam, Heroic, Lutris and ROMs in one place, fully usable with a controller.

1. Download the file for your PC from the buttons above (if unsure, **x86_64**).
2. Right-click → Properties → allow executing as a program.
3. Double-click it and create your local account. It then shows up in your applications menu.

Available in English, Portuguese, Spanish and French: you choose on the first start, or later in **Settings → Language**. New versions arrive inside ECLIPSE and keep all your data. No sign-up, no ads, no tracking. No games, ROMs or BIOS are included.
