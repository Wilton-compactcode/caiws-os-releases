# Caiws OS: downloads

O Caiws OS é um sistema operacional brasileiro para PCs de 64 bits, com kernel, interface gráfica e instalador próprios. Conheça em [www.caiwsos.com.br](https://www.caiwsos.com.br/).

**[Máquina pronta para o VirtualBox](https://github.com/Wilton-compactcode/caiws-os-releases/releases/latest/download/caiws-os-virtualbox.ova)** · **[ISO para PC e outros emuladores](https://github.com/Wilton-compactcode/caiws-os-releases/releases/latest/download/caiws-os.iso)** · [Todas as versões](https://github.com/Wilton-compactcode/caiws-os-releases/releases)

Não é preciso ter conta no GitHub para baixar.

> **Versão alpha, para testes.** Instalar apaga o disco escolhido inteiro. Use uma máquina virtual, um computador de testes ou um disco separado, e não guarde nele a única cópia de nada.

## Testar no VirtualBox

O jeito mais fácil é a máquina pronta, já configurada:

1. Baixe o arquivo `caiws-os-virtualbox.ova` e abra-o com dois cliques, ou use **Arquivo → Importar Appliance** no VirtualBox.
2. Confirme em **Finalizar** e ligue a máquina **Caiws OS**.
3. Clique em **Experimentar agora**, ou em **Instalar o CAIWS OS** para instalar no disco virtual. Depois de instalar, ela já inicia pelo disco.

Se o mouse ficar preso na janela, aperte o **Ctrl direito**.

### Criar a máquina à mão, com a ISO

O VirtualBox sugere 64 MB de memória para este tipo de sistema, e com isso ele não abre. Confira cada item:

1. Crie uma máquina nova do tipo **Other/Unknown (64-bit)**. O "Other/Unknown", sem o 64-bit, não serve.
2. Memória: **2048 MB**. Processadores: **1**. Deixe a opção **EFI desligada**.
3. Disco: **8 GB**, ligado a uma controladora **SATA**. O instalador não usa discos IDE.
4. Rede: em Avançado, escolha a placa **Intel PRO/1000 MT Desktop (82540EM)**.
5. Mouse: deixe em **Mouse PS/2**.
6. Coloque a `caiws-os.iso` na unidade de CD e inicie.
7. Clique em **Experimentar agora** ou siga com a instalação. Depois de instalar, tire a ISO da unidade.

### Se aparecer um erro ao ligar

- **"This CPU does not support 64-bit mode"**: a máquina foi criada como 32 bits. Troque a versão para Other/Unknown (64-bit).
- **"Out of memory"**: aumente a memória para 2048 MB.
- **O instalador não mostra o disco**: ligue o disco a uma controladora SATA.

## Testar em um PC

Precisa de um processador de 64 bits, 2 GB de memória e um pendrive.

1. Grave a ISO no pendrive com o [balenaEtcher](https://etcher.balena.io) ou com o [Rufus](https://rufus.ie) no modo **DD**. Isso apaga o pendrive.
2. No setup do computador, desligue o **Secure Boot**.
3. Ligue o computador pelo pendrive (geralmente F7, F8, F11 ou F12).
4. Clique em **Experimentar agora**. O que for salvo nesse modo some ao desligar.

Ainda não há Wi-Fi nem aceleração gráfica em PCs e no VirtualBox. A rede é por cabo, com placas Realtek RTL8111/8168, RTL8139 ou Intel 82540.

## Conferir o arquivo

Compare o resultado com o SHA-256 publicado junto da versão. No PowerShell:

```powershell
Get-FileHash caiws-os.iso
```

## Problemas

Conte o que aconteceu em [Issues](https://github.com/Wilton-compactcode/caiws-os-releases/issues) (para escrever ali é preciso ter conta). Uma foto da tela e o modelo do computador ajudam muito.

## Licença

Software proprietário da Caiws Solution, gratuito para avaliação pessoal, estudo e uso não comercial: [LICENSE](LICENSE) e [EULA](EULA.md). Componentes de terceiros têm licenças próprias, em [THIRD_PARTY.md](THIRD_PARTY.md). O código-fonte dos programas do Debian incluídos fica junto de cada versão: `navegador-stitch-fontes.tar` (Navegador Caiws OS, feito a partir do Firefox) e `linux-base-fontes.tar` (bibliotecas dos programas Linux). Até a 0.7.9, a ISO trazia também o NetSurf: o código dele, `netsurf-fontes.tar`, está na página da versão 0.7.9.
