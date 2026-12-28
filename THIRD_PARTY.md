# Avisos de Componentes de Terceiros
## Stitch — Versão 1.0
### Caiws Solution — Novembro de 2026

O Stitch incorpora os seguintes componentes de código aberto e recursos de
terceiros. Seus respectivos avisos de copyright e termos de licença são
reproduzidos abaixo conforme exigido por cada licença.

---

## 1. Limine Bootloader

**Uso:** Carregador de boot UEFI/BIOS-legado que inicializa o kernel Stitch.  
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

## 2. Fonte IBM PC VGA 8×16

**Uso:** Fonte de bitmap usada para renderização de texto no terminal, tela de
pânico e interface gráfica.  
**Origem:** IBM PC VGA BIOS ROM Character Set — domínio público.

A fonte de 8×16 pixels derivada do IBM PC VGA BIOS é considerada de domínio
público, pois a IBM não registrou copyright sobre os glifos ASCII básicos da
ROM VGA. Nenhuma restrição de uso se aplica.

---

## 3. Imagens de Plano de Fundo (Wallpapers)

**Uso:** Imagens decorativas exibidas na área de trabalho do Stitch.  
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

O Stitch é compilado com as seguintes ferramentas de código aberto. Essas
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

O Stitch implementa os seguintes padrões públicos sem incorporar código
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

**Uso:** Apps instalados como pacotes separados, no lugar do Stitch Office.  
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
**Fontes:** Inter, Source Serif 4, JetBrains Mono e Noto Emoji (OFL 1.1), Ubuntu (UFL 1.0), Hack e emoji-icon-font (MIT). Os textos das licenças estão em `packages/bloco/app/fontes` e no pacote, em `LICENSE.txt`.

---

## 8. NetSurf e bibliotecas do Debian

**Uso:** navegador que vem na ISO, como pacote separado. Programa e bibliotecas são os binários do Debian 12, sem mudanças; só a biblioteca de janela (libSDL) é do Caiws.
**Licenças:** NetSurf sob GPL versão 2; as bibliotecas (glibc, GnuTLS, OpenSSL, curl, FreeType e outras) sob GPL, LGPL, MIT, Apache-2.0 e outras licenças livres.
**Código-fonte:** o arquivo `netsurf-fontes.tar`, na mesma página de download da ISO, traz o código-fonte de todos os pacotes do Debian usados, com a licença de cada um em `debian/copyright`. A lista está em `FONTES.txt`, dentro dele.

---

## 9. Ausência de Outros Componentes de Terceiros

Salvo os listados acima, o Stitch **não incorpora** código de terceiros,
bibliotecas externas (libc, OpenSSL, etc.) ou dependências em tempo de execução.
Todo o kernel, drivers, sistema de arquivos, gerenciador de memória, interface
gráfica e aplicativos integrados são implementações originais de Caiws Solution.

---

*Para reportar violações de licença ou solicitar informações adicionais:*  
**Caiws Solution** — compactcodebrasil@gmail.com

*Última atualização: Novembro de 2026*
