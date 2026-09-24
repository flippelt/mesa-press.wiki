# Uso

Você escreve um Markdown, põe o template e o título no topo, e o mesa-press desenha o papel. O caminho mais curto está na [Home](Home). Esta página cobre o CLI, os campos, o corpo do texto e o uso como biblioteca.

## Gerar o PDF

Depois de `npm ci` e `npm run build`:

```bash
node dist/cli.js render <entrada.md...> --out <arquivo.pdf | diretório/>
```

| Forma | Resultado |
| --- | --- |
| `render a.md --out a.pdf` | grava exatamente nesse arquivo |
| `render a.md --out pdfs/` | grava `pdfs/a.pdf` (slug do nome do arquivo) |
| `render examples/*.md --out pdfs/` | um PDF por entrada; vários arquivos exigem diretório |

- `-o` é atalho de `--out`; `--out=caminho` também funciona.
- Globs são expandidos pelo próprio CLI, então funcionam também sem shell.
- O caminho de cada PDF gerado sai no stdout; avisos saem no stderr.
- Sai com código **1** em qualquer erro: arquivo inexistente, frontmatter ausente ou inválido, falta de `template`/`title`, valor desconhecido em `template`, `size`, `seal` ou `theme`.

Por enquanto, rode o CLI com `node dist/cli.js`. Chamado por symlink (`npx mesa-press`, `npm link`) ele termina sem gerar nada.

Para gerar todos os exemplos de uma vez:

```bash
npm run render:examples
```

## Frontmatter

O bloco YAML no topo do arquivo é o que escolhe o papel:

```yaml
---
template: letter      # obrigatório
title: Título do prop # obrigatório
size: a5              # a5 | a6
from: Remetente
to: Destinatário
date: Inverno do 12º ano
seal: crimson         # crimson | gold | green | charcoal | none
qr: https://exemplo.com
eyebrow: CONFIDENCIAL
theme: vellum         # depende do template, ver Templates
---
```

| Campo | Obrigatório | Padrão | O que faz |
| --- | --- | --- | --- |
| `template` | sim | — | Um dos [templates](Templates) |
| `title` | sim | — | Título do prop (e `Title` nos metadados do PDF) |
| `size` | não | `a5` | `a5` ou `a6`, sempre retrato |
| `from` | não | — | Remetente / origem / assinatura |
| `to` | não | — | Destinatário |
| `date` | não | — | Texto livre, não precisa ser ISO |
| `seal` | não | `none` | Selo de cera: só em `letter` e `edict` |
| `qr` | não | — | URL ou texto; vira um QR no prop |
| `eyebrow` | não | — | Tarja, carimbo ou seção, conforme o template |
| `theme` | não | por template | Variação visual — tabela em [Templates](Templates) |

O `eyebrow` muda de papel para papel: tarja no cartaz, classificação no dataslate, carimbo no dossiê, valor no cheque, listras de correio aéreo no envelope. A lista completa está em [Templates](Templates).

## Corpo em Markdown

Suportado: parágrafos, headings `#` a `###`, listas (com e sem número), citações `>`, linha horizontal `---`, **negrito**, *itálico* e `código` (monoespaçado).

- Links viram só o texto (papel não tem clique; use `qr` para isso).
- Imagens são ignoradas com aviso no stderr; o texto alternativo fica em itálico.
- Texto longo continua em páginas extras com a mesma moldura, exceto em `envelope` e `check`, que são peça única.

## Tamanhos

| Formato | Milímetros | Uso típico |
| --- | --- | --- |
| A5 | 148 × 210 | carta, cartaz, dataslate na mesa |
| A6 | 105 × 148 | bilhete, passagem, postal, ficha de bolso |

Tudo é retrato. O dataslate desenha a moldura dentro da página, sem girar para paisagem. Passagem, postal e placa ficam especialmente bem em A6.

## Uso como biblioteca

O build também exporta as funções do CLI (ESM). A partir do clone:

```ts
import { writeFile } from 'node:fs/promises'
import { parsePropSource, renderToBuffer } from './dist/index.js'

const prop = parsePropSource(markdownComFrontmatter)
await writeFile('prop.pdf', await renderToBuffer(prop))
```

Também exporta `renderFile(caminho)`, `parseMarkdown`, `slugFromFilename`, `MesaPressError` e os tipos (`Frontmatter`, `TemplateName` etc.).

## Fontes

Empacotadas em [`fonts/`](https://github.com/flippelt/mesa-press/tree/main/fonts):

| Família | Uso | Licença |
| --- | --- | --- |
| Liberation Serif/Sans/Mono | corpo geral | SIL OFL |
| Old Standard | jornal | SIL OFL |
| Crimson Text | carta e postal | SIL OFL |
| Special Elite | telegrama e relatório | Apache 2.0 |
| Pinyon Script | assinatura | SIL OFL |

Metadados do PDF: `Title` = título do prop, `Author` = Felipe Lippelt, `Creator` = mesa-press.

## Desenvolvimento

```bash
npm test                 # vitest
npm run build            # tsc → dist/
npm run render:examples  # todos os exemplos → dist/pdfs/ (gitignored)
```

A CI roda `npm test` e `npm run build` no Node 22 a cada push e PR.
