<p align="center">
  <img src="docs/hero.png" alt="MecDrive: pastas do Google Drive, exatamente como estão" width="100%">
</p>

# MecDrive

[English](README.md) · **Português**

App de Windows para baixar pastas e arquivos do Google Drive **exatamente como estão**: mesmos nomes, mesmas subpastas, sem zip e sem a divisão em partes que o Drive faz em downloads grandes. Quem faz as transferências é o [rclone](https://rclone.org).

**[Baixar a versão mais recente](https://github.com/mechugo/MecDrive/releases/latest)** · Windows 10/11, 64 bits

## Instalar

| Arquivo | O que é |
| --- | --- |
| `MecDrive_x.y.z_x64-setup.exe` | Instalador. Instala só para o seu usuário, sem pedir administrador. Os dados ficam em `%APPDATA%\MecDrive`. |
| `MecDrive_x.y.z_portable.zip` | Portátil. Extraia em qualquer pasta e abra `MecDrive.exe`. Os dados ficam na pasta `data` ao lado dele. |

- O app ainda não é assinado digitalmente, então o Windows pode mostrar "O Windows protegeu o computador" na primeira vez. Clique em **Mais informações › Executar assim mesmo**.
- Precisa do WebView2, que já vem no Windows 10 e 11.
- No primeiro uso, o MecDrive pede login no Google pelo seu navegador. O acesso é **somente leitura** e é necessário mesmo para pastas públicas.
- Quando sai uma versão nova, aparece o botão **Atualizar** no topo do app: um clique baixa, outro reinicia já atualizado.

## O que faz

**Baixar sem surpresa**
- Cole um ou vários links (pastas ou arquivos). Você vê a árvore inteira com os tamanhos e marca só o que quer.
- **Nunca sobrescreve nem apaga nada** no destino. Arquivo que já existe com o mesmo tamanho é pulado; com tamanho diferente é avisado e não é tocado.
- Continua de onde parou se o app fechar ou a conexão cair, e reabre com a mesma lista, marcações, nomes e opções.
- Recomeça um vídeo do zero com um clique. Um arquivo parado por 3 minutos é retomado sozinho.
- Mostra o espaço livre do disco de destino antes de começar, o progresso por arquivo e geral, pausar, cancelar e histórico.

**Organizar antes de baixar**
- Quatro jeitos de ver: árvore, lista, grade ou navegar pasta por pasta como no Drive.
- Vários links de uma vez, cada um com sua cor e número, para saber de onde vem cada arquivo.
- Renomear pastas e arquivos na própria lista (muda só o nome no disco, nunca o Drive).
- Criar pastas e arrastar vídeos e pastas (as do Drive também) para onde quiser, como no Windows. Menu do botão direito e <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> para desfazer e refazer.
- Locais de salvamento com nome e os recentes, para trocar o destino com um clique.
- Subpasta, prefixo e sufixo nos nomes, cada link na pasta dele (ligado por padrão), downloads simultâneos.
- Troca caracteres que o Windows não aceita (uma pasta `11/22/26` vira `11-22-26`).
- Abrir qualquer pasta ou vídeo no Google Drive, ou copiar o link, direto da lista.

**Funciona com o [Mec Encoder](https://github.com/mechugo/Mec-Encoder)** (opcional): cada vídeo vai para o Mec Encoder assim que termina de baixar, só na fila ou já convertendo, com a predefinição de cada um.

A interface vem em 10 idiomas: inglês, português, espanhol, francês, alemão, italiano, japonês, coreano, russo e chinês. Ela abre no idioma do Windows, ou em inglês se o seu não estiver na lista, e dá para trocar em **Configurações**.

## Pelo terminal

O `mecdrive-cli.exe` vem junto (ao lado do `MecDrive.exe`) e usa o mesmo login e as mesmas regras do app.

```
mecdrive-cli status
mecdrive-cli list "https://drive.google.com/drive/folders/ID"
mecdrive-cli download "https://drive.google.com/drive/folders/ID" --dest "D:\Videos\RAW"
mecdrive-cli download "LINK" --dest "D:\Videos\RAW" --only Camera --dry-run
mecdrive-cli help
```

Opções: `--subfolder`, `--prefix`, `--suffix`, `--keep-root`, `--only` (pode repetir), `--transfers`, `--dry-run`.
Com `--json`, cada evento sai em uma linha JSON (`plan`, `progress`, `file`, `done`), o que facilita o uso por scripts e por agentes como o Claude Code. O repositório traz um [CLAUDE.md](CLAUDE.md), um [AGENTS.md](AGENTS.md) e uma skill em [.claude/skills/mecdrive](.claude/skills/mecdrive/SKILL.md).

## Montar a partir do código

Veja a seção [Build from source](README.md#build-from-source) do README em inglês.

## Privacidade

- O acesso ao Google é somente leitura (`drive.readonly`). O token do login fica no seu PC, no `rclone.conf` da pasta de dados, e não vai para nenhum outro lugar.
- O MecDrive só conversa com o Google (para listar e baixar) e com o GitHub (para ver se há atualização). Sem rastreamento e sem conta nossa.
- A atualização vem das releases deste repositório e é conferida com o SHA256 publicado pelo GitHub antes de instalar.

## Créditos

Feito por [@hugoeditor_](https://www.instagram.com/hugoeditor_). As transferências são feitas pelo [rclone](https://github.com/rclone/rclone) (licença MIT), distribuído sem modificações. Veja [THIRD-PARTY.md](THIRD-PARTY.md).
