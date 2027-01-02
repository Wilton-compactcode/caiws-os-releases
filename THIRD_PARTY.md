# Avisos de Componentes de Terceiros
## Caiws OS — Versão 1.0
### Caiws Solution — Novembro de 2026

O Caiws OS incorpora os seguintes componentes de código aberto e recursos de
terceiros. Seus respectivos avisos de copyright e termos de licença são
reproduzidos abaixo conforme exigido por cada licença.

---

## 1. Limine Bootloader

**Uso:** Carregador de boot UEFI/BIOS-legado que inicializa o kernel Caiws OS.  
**Versão:** Limine 5.x  
**Repositório:** https://github.com/limine-bootloader/limine

```
Copyright (C) 2019-2023 mintsuki and contributors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

---

## 2. Fonte Spleen 8×16

**Uso:** Fonte de bitmap usada para renderização de texto no terminal, tela de
pânico e interface gráfica (`kernel/gfx/font.h`).  
**Origem:** https://github.com/fcambus/spleen, versão 2.3.0, com o arquivo original em `kernel/gfx/spleen`.  
**Licença:** BSD 2-Clause

`scripts/gera_fonte.py` põe as letras na ordem que o sistema usa. Três desenhos que a
Spleen não tem (`►`, `◄` e `∟`) são do Caiws OS.

```
Copyright (c) 2018-2026, Frederic Cambus
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

  * Redistributions of source code must retain the above copyright
    notice, this list of conditions and the following disclaimer.

  * Redistributions in binary form must reproduce the above copyright
    notice, this list of conditions and the following disclaimer in the
    documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS
BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

---

## 3. Imagens de Plano de Fundo (Wallpapers)

**Uso:** Imagens decorativas exibidas na área de trabalho do Caiws OS.  
**Arquivos:** `coast.rgb565`, `forest_light.rgb565`, `alpine_lake.rgb565`,
`misty_mountains.rgb565`

As imagens utilizadas são obras originais de Caiws Solution ou imagens licenciadas
sob Creative Commons CC0 (Domínio Público Universal). Nenhuma restrição de uso
se aplica. Atribuição voluntária:

- **Costa rochosa minimalista** — obra original Caiws Solution, 2026.
- **Floresta com raios de luz** — obra original Caiws Solution, 2026.
- **Lago alpino sereno** — obra original Caiws Solution, 2026.
- **Montanhas com névoa** — obra original Caiws Solution, 2026.

---

## 4. Compilador e Ferramentas de Construção

O Caiws OS é compilado com as seguintes ferramentas de código aberto. Essas
ferramentas **não são redistribuídas** com o Software; apenas os binários
resultantes da compilação são distribuídos.

| Ferramenta | Licença | Observação |
|-----------|---------|-----------|
| GCC / x86_64-elf-gcc | GPLv3 | Apenas ferramenta de build |
| GNU Binutils (ld, nasm) | GPLv3 / LGPL | Apenas ferramenta de build |
| Python 3 (scripts) | PSF License | Apenas ferramenta de build |
| GNU Make | GPLv3 | Apenas ferramenta de build |

As ferramentas de build são distribuídas separadamente sob suas próprias licenças
e não afetam a licença do Software resultante.

---

## 5. Padrões e Especificações Implementados

O Caiws OS implementa os seguintes padrões públicos sem incorporar código
protegido:

| Padrão | Referência | Observação |
|--------|-----------|-----------|
| SHA-256 | FIPS 180-4 (NIST) | Implementação própria, sem código copiado |
| FAT32 | Microsoft FAT Specification | Formato público, implementação própria |
| AHCI | Intel AHCI 1.3.1 Spec | Especificação pública, implementação própria |
| PCIe / PCI | PCI-SIG Specifications | Especificação pública, implementação própria |
| xHCI (USB) | Intel xHCI Spec 1.2 | Especificação pública, implementação própria |
| RTL8139 | Realtek Datasheet | Especificação pública, implementação própria |
| ELF | System V ABI | Formato público, implementação própria |
| x86-64 ABI | AMD64 ABI Draft | Especificação pública, implementação própria |

---

## 6. GridCraft, WordCraft, PDFCraft, DeckCraft, PhotoCraft (ArtCraft)

**Uso:** Apps instalados como pacotes separados, no lugar do Caiws Office.  
**Versões:** GridCraft 0.20.0, WordCraft 0.22.0, PDFCraft 0.23.1, DeckCraft 0.20.0 e PhotoCraft 0.24.6, com a camada de janela do Caiws (`packages/artcraft`).  
**Repositórios:** https://github.com/storytold/gridcraft, `/wordcraft`, `/pdfcraft`, `/deckcraft` e `/photocraft`; traduções e dados de idioma de https://github.com/storytold/craft-i18n  
**Licença:** MIT ou Apache-2.0, à escolha.

Copyright (c) 2026 ArtCraft Team and the GridCraft, WordCraft, PDFCraft,
DeckCraft and PhotoCraft contributors. Os programas incluem bibliotecas Rust, fontes e
dicionários de terceiros, cujos avisos estão nos arquivos `NOTICE` e
`ATTRIBUTION.md` dos repositórios acima. Cada pacote leva os textos das licenças
em `LICENSE.txt`.

---

## 7. Bloco de Notas

**Uso:** App instalado como pacote separado (`packages/bloco`).  
**Inspiração:** funções e aparência do Bloco de Notas de Matheus Abib, https://github.com/MatheusAbib/Bloco-de-Notas. Reescrito em Rust, sem código nem imagens do original.  
**Bibliotecas:** egui (MIT ou Apache-2.0) e outras bibliotecas Rust.  
**Fontes:** Inter, Source Serif 4, JetBrains Mono e Noto Emoji (OFL 1.1), Ubuntu (UFL 1.0), Hack e emoji-icon-font (MIT). Os textos das licenças estão em `packages/bloco/app/fontes` e no pacote, em `LICENSE.txt`. A Inter também desenha a App Store, dentro do kernel (`kernel/gfx/letras.h`, feito por `scripts/gera_letras.py`), e a tela de login (`scripts/gera_login.py`).

---

## 8. RustDesk Server

**Uso:** app da App Store, instalado como pacote separado (`packages/rustdesk-server`). O `hbbs` e o `hbbr` são os originais, sem mudanças, compilados para o Caiws OS; o painel que os liga e desliga é do Caiws.  
**Versão:** 1.1.16  
**Repositório:** https://github.com/rustdesk/rustdesk-server  
**Licença:** GNU Affero General Public License, versão 3. O texto vai no pacote, em `LICENSE-rustdesk-server.txt`.  
**Código-fonte:** https://github.com/rustdesk/rustdesk-server/tree/1.1.16 e o `hbb_common` que ele aponta. `scripts/build_rustdesk.sh` baixa os dois nas revisões usadas e refaz os programas.  
**Bibliotecas:** libsodium (ISC), SQLite (domínio público) e outras bibliotecas Rust sob MIT, Apache-2.0 e licenças parecidas.

---

## 9. Compartilhar Tela e cloudflared

**Uso:** app da App Store, instalado como pacote separado (`packages/compartilhar-tela`). O `cloudflared` é o original, sem mudanças, baixado e conferido por `scripts/baixa_cloudflared.sh`; o app que o liga é do Caiws.  
**Versão:** cloudflared 2026.12.2  
**Repositório:** https://github.com/cloudflare/cloudflared  
**Licença:** Apache License 2.0. O texto vai no pacote, em `LICENSE-cloudflared.txt`.  
**Serviço:** o endereço público é um Quick Tunnel da Cloudflare, sem conta e sem garantia de disponibilidade, sujeito aos termos dela.  
**Bibliotecas:** jpeg-encoder, aes-gcm, egui e outras bibliotecas Rust sob MIT, Apache-2.0 e licenças parecidas; a lista de autoridades certificadoras é da Mozilla (CDLA-Permissive-2.0).

---

## 10. Caiws Player e mpv

**Uso:** app da App Store, instalado como pacote separado (`packages/caiws-player`). É o mpv com janela própria para o Caiws OS (`vo_stitch.c`), textos em português (`player.patch`) e tela inicial (`conf/`), num executável estático.  
**Versão:** mpv 0.42.0  
**Repositório:** https://github.com/mpv-player/mpv  
**Licença:** GNU General Public License, versão 2 ou posterior; vale para o app inteiro. Os textos vão no pacote, em `LICENSE.txt`.  
**Código-fonte:** https://github.com/mpv-player/mpv/tree/v0.42.0 e as mudanças em `packages/caiws-player`. `scripts/build_player.sh` baixa tudo nas versões usadas, confere e refaz o programa.  
**Bibliotecas:** FFmpeg 8.1.4 (LGPL-2.1+), libplacebo 7.387.0 (LGPL-2.1+), alsa-lib 1.2.16.1 (LGPL-2.1+), FriBidi 1.0.18 (LGPL-2.1+), libass 0.17.5 (ISC), FreeType 2.15.0 (FTL), HarfBuzz 15.2.0 (MIT), dav1d 1.6.0 (BSD-2-Clause), Lua 5.2.4 (MIT) e zlib 1.4 (Zlib). A fonte Inter é OFL-1.1.

---

## 11. NetSurf e bibliotecas do Debian

**Uso:** navegador que vinha na ISO até a versão 0.7.9, como pacote separado. Programa e bibliotecas são os binários do Debian 12, sem mudanças; só a biblioteca de janela (libSDL) é do Caiws.
**Licenças:** NetSurf sob GPL versão 2; as bibliotecas (glibc, GnuTLS, OpenSSL, curl, FreeType e outras) sob GPL, LGPL, MIT, Apache-2.0 e outras licenças livres.
**Código-fonte:** o arquivo `netsurf-fontes.tar`, na página de download da versão 0.7.9, traz o código-fonte de todos os pacotes do Debian usados, com a licença de cada um em `debian/copyright`. A lista está em `FONTES.txt`, dentro dele.

---

## 12. Navegador Caiws OS (feito a partir do Firefox)

**Uso:** navegador do sistema, que vem na ISO como pacote separado. O WhatsApp também abre com ele: o pacote do WhatsApp só tem configuração e ícone, e mostra o site `web.whatsapp.com`.  
**Origem:** Firefox ESR 153.9.0, do pacote `firefox-esr` do Debian 12, com as bibliotecas alsa-lib, libevent, libvpx, libX11 e NSPR, também do Debian.  
**Mudanças:** nome, ícones, desenhos, textos da tela "Sobre" e preferências. O programa compilado é o do Debian, sem mudanças. Os arquivos trocados vão no próprio pacote, em formato aberto (texto e imagens).  
**Licenças:** Firefox e NSPR sob a Mozilla Public License 2.0 (https://www.mozilla.org/MPL/2.0/), com partes de terceiros sob outras licenças livres; alsa-lib sob LGPL versão 2.1 ou posterior; libevent e libvpx sob BSD; libX11 sob MIT.  
**Código-fonte:** o arquivo `navegador-stitch-fontes.tar`, na mesma página de download da ISO.

O Navegador Caiws OS não é um produto da Mozilla nem tem o apoio dela. Firefox e
Mozilla são marcas da Fundação Mozilla. WhatsApp é marca da Meta e Telegram, do Telegram FZ-LLC; o pacote do Telegram só tem configuração e o ícone do projeto Telegram Web A (GPL-3.0). A Meta e o Telegram não fizeram nem
apoiam este pacote.

---

## 13. Base dos programas Linux (linux-base)

**Uso:** pacote separado, na ISO, com as bibliotecas que o Navegador Caiws OS e outros programas Linux com janela dividem.  
**Origem:** 78 pacotes-fonte do Debian 12, com os programas e bibliotecas sem mudanças. Entre eles: glibc, GTK 3, GLib, Pango, Cairo, FreeType, Fontconfig, HarfBuzz, GnuTLS, D-Bus, systemd, o servidor X (xorg-server) e as fontes DejaVu. A ponte entre o servidor X e as janelas do sistema é do Caiws.  
**Licenças:** GPL, LGPL, MIT, BSD e outras licenças livres, conforme o pacote.  
**Código-fonte:** o arquivo `linux-base-fontes.tar`, na mesma página de download da ISO.

Nos dois casos, a lista de pacotes e versões está em `FONTES.txt`, dentro do arquivo de
código-fonte, e a licença de cada um em `debian/copyright`. O pacote instalado leva os
mesmos avisos em `/usr/share/doc`.

---

## 14. Miniaturas das fotos

**Uso:** o programa `packages/miniaturas`, embutido no kernel, reduz as fotos para o Arquivos.  
**Bibliotecas:** image, png, gif, image-webp e as de que elas precisam (MIT ou Apache-2.0); zune-jpeg e zlib-rs (Zlib); moxcms e pxfm (BSD-3-Clause ou Apache-2.0).

---

## 15. Caxin e Guelê

**Uso:** jogo instalado como pacote separado (`packages/caxin`).  
**Bibliotecas:** QuickJS (MIT), pela rquickjs (MIT), que roda as regras do jogo; tiny-skia (BSD-3-Clause); ttf-parser (MIT ou Apache-2.0); para o jogo online, tungstenite (MIT ou Apache-2.0), rustls (MIT, Apache-2.0 ou ISC), ring (Apache-2.0 e ISC) e webpki-roots (CDLA-Permissive-2.0); e as de que elas precisam.  
**Fontes:** Inter e Source Serif 4 (OFL 1.1), as mesmas do Bloco de Notas.

---

## 16. Ausência de Outros Componentes de Terceiros

Salvo os listados acima, o Caiws OS **não incorpora** código de terceiros,
bibliotecas externas (libc, OpenSSL, etc.) ou dependências em tempo de execução.
Todo o kernel, drivers, sistema de arquivos, gerenciador de memória, interface
gráfica e aplicativos integrados são implementações originais de Caiws Solution.

---

*Para reportar violações de licença ou solicitar informações adicionais:*  
**Caiws Solution** — compactcodebrasil@gmail.com

*Última atualização: Dezembro de 2026*
