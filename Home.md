![Carta em velino com selo de cera](images/letter.jpg)

# mesa-press

Sabe aquele papel que o mestre quer entregar na mesa — a carta lacrada, o cartaz de procurado, o recorte de jornal? O mesa-press pega um Markdown com um bloco YAML no topo e vira **PDF para imprimir**, em A5 ou A6.

São 13 templates, cada um com moldura, tipografia e textura próprias. As fontes vêm no pacote, então funciona offline. Acentos do português saem certos.

É o irmão impresso do [rpg-prop-kit](https://github.com/flippelt/rpg-prop-kit).

> **Status:** `v0.2.0`. A API ainda pode mudar. Não está no npm; use a partir do clone.

## Por onde começar

- [Uso](Uso) mostra como gerar o PDF, o que vai no frontmatter e como chamar o mesa-press de outro programa.
- [Templates](Templates) mostra cada peça com foto — inclusive temas, selos de cera e o envelope aéreo.

Os exemplos das fotos estão em [`examples/`](https://github.com/flippelt/mesa-press/tree/main/examples). São só fixtures do motor.

## Começo rápido

Requer [Node.js 22](https://nodejs.org/) ou superior.

```bash
git clone https://github.com/flippelt/mesa-press.git
cd mesa-press
npm ci
npm run build
```

Escreva um arquivo, por exemplo `bilhete.md`:

```markdown
---
template: letter
size: a6
title: Um aviso
from: Um amigo
seal: crimson
---

Não confie no estalajadeiro. **Saia antes do amanhecer.**
```

E gere o PDF:

```bash
node dist/cli.js render bilhete.md --out bilhete.pdf
```

Para ver todos os templates de uma vez:

```bash
npm run render:examples
```

Os PDFs saem em `dist/pdfs/`.

## Família

| Projeto | Papel |
| --- | --- |
| [rpg-prop-kit](https://www.npmjs.com/package/rpg-prop-kit) | as mesmas linguagens visuais, na tela |
| [session-kit](https://github.com/flippelt/session-kit) | YAML de sessão → Markdown destes templates |
| [Campaign Codex](https://github.com/flippelt/campaign-codex) | destino do QR: o códice da campanha |
| [Immersive Terminal](https://github.com/flippelt/Immersive-Terminal-for-RPGs) | outro destino do QR: terminal na tela |

O código e a licença estão no [README](https://github.com/flippelt/mesa-press).
