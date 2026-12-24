# NeverSpotify — Releases

Instaladores do **NeverSpotify**, app desktop para Windows e Linux que baixa músicas do YouTube em MP3, com biblioteca, player, letras sincronizadas, Retrospecto e a Rede Never (P2P).

Este repositório guarda só os **releases**. O app consulta o último release daqui para avisar quando há uma versão nova.

## Instalar no Windows

1. Abra a página de [Releases](../../releases/latest).
2. Baixe `NeverSpotify_x.y.z_x64-setup.exe` (instalador) ou `NeverSpotify.exe` (versão portátil, sem instalação).
3. O executável não tem assinatura digital, então o Windows mostra "O Windows protegeu o computador". Clique em **Mais informações → Executar assim mesmo**.

Requisitos: Windows 10 ou 11 e internet na primeira abertura (o app baixa o yt-dlp sozinho, ~23 MB).

## Instalar no Linux (a partir da 0.8.1)

Na página de [Releases](../../releases/latest), baixe um destes:

- **AppImage** (qualquer distribuição, e é a única que se atualiza sozinha):
  `chmod +x NeverSpotify_x.y.z_amd64.AppImage` e abra o arquivo.
- **.deb** (Ubuntu, Debian, Mint): `sudo apt install ./NeverSpotify_x.y.z_amd64.deb`
- **.rpm** (Fedora): `sudo dnf install ./NeverSpotify-x.y.z-1.x86_64.rpm`

No Linux, as teclas de mídia, a bandeja e o "Iniciar com o sistema" dependem do ambiente de desktop (GNOME, KDE…).
