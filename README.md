# Project: Anomaly — repositório de mudanças

Este repositório não tem código. Ele guarda o que o launcher baixa para o
jogador. Toda mudança enviada para a branch `master` vira uma atualização.

## As cinco pastas

| Pasta | O que colocar |
| --- | --- |
| `ForcePack/` | Packs de textura **obrigatórios** (`.zip`). O launcher carrega sozinho ao abrir e o jogador não consegue desligar. |
| `NoMods/` | Mods **proibidos**. Coloque o nome no `list.txt` ou largue o `.jar` na pasta. O jogador não entra no jogo com eles. |
| `Mods/` | Mods que o launcher baixa e instala (`.jar`). Só estes mods ficam no jogo. |
| `NoTextures/` | Texturas **proibidas**. Coloque o nome no `list.txt` ou largue o `.zip` na pasta. O launcher apaga o pack. |
| `Lore/` | A história do jogo. O texto fica em `Lore/texto/`, o índice em `Lore/lore.json` e os capítulos liberados em `Lore/capitulos.txt`. Quem pode editar pelo launcher fica em `Lore/editor/`: `minecraft-original.txt` (conta original) e `minecraft-pirata.txt` (conta pirata). |

Cada pasta tem um `LEIA-ME.md` simples com exemplos. Os arquivos `README.md` e
`LEIA-ME.md` não vão para o jogador.

## Para publicar uma mudança de conteúdo (mod, textura, lista)

1. Coloque ou troque o arquivo na pasta certa.
2. Suba a `version` no `pack.json` (exemplo: `1.4.0` para `1.4.1`).
3. Crie uma tag com a mesma versão (exemplo: `v1.4.1`).

O GitHub confere o pacote e publica a release sozinho. O launcher recebe a
mudança na próxima abertura ou no próximo clique em `atualizar`.

Mudança só em `Lore/` não precisa de tag: o GitHub publica sozinho.

## Baixar o launcher

**https://venombrt.github.io/project-anomaly-releases/**
