# Templates

Estas são as 13 peças que o mesa-press sabe desenhar. As fotos vêm dos arquivos em [`examples/`](https://github.com/flippelt/mesa-press/tree/main/examples). Você não precisa usar todos os campos: o obrigatório é `template` e `title`. O resto só entra se fizer sentido naquele papel.

O `eyebrow` e o QR mudam de lugar conforme o template. Temas, selos e o envelope aéreo estão no fim de cada peça que os leva.

## Carta (`letter`)

Carta em velino, borda dupla, bloco De/Para/Data, assinatura e selo de cera opcional. O QR fica no canto inferior esquerdo. O `eyebrow` não aparece.

Exemplo: [`carta-vigia.md`](https://github.com/flippelt/mesa-press/blob/main/examples/carta-vigia.md).

![Carta em velino com selo carmesim](images/letter.jpg)

O selo (`seal`) vale também no [decreto](#decreto-edict). Cores: `crimson` (padrão da foto acima), `gold`, `green`, `charcoal`. Sem selo, use `none` ou omita o campo.

<img src="images/letter-seal-gold.jpg" width="280" alt="Selo dourado"> <img src="images/letter-seal-green.jpg" width="280" alt="Selo verde"> <img src="images/letter-seal-charcoal.jpg" width="280" alt="Selo carvão">

## Cartaz (`poster`)

Aviso ou procurado: moldura grossa, título tipo xilogravura, manchas nos cantos. O `eyebrow` vira a tarja acima do título. O QR fica no centro inferior.

Exemplo: [`cartaz-fenda.md`](https://github.com/flippelt/mesa-press/blob/main/examples/cartaz-fenda.md).

![Cartaz de aviso](images/poster.jpg)

## Dataslate (`dataslate`)

Tablet sci-fi: página escura, bezel, texto monoespaçado. O `eyebrow` é a classificação. O QR fica no centro inferior, na cor do fósforo.

Temas: `imperial` (fósforo verde, o padrão) e `amber` (âmbar).

Exemplo: [`dataslate-union.md`](https://github.com/flippelt/mesa-press/blob/main/examples/dataslate-union.md).

![Dataslate em fósforo verde](images/dataslate.jpg)

![Dataslate em âmbar](images/dataslate-amber.jpg)

## Placa (`plate`)

Placa de metal com rebites e degradê: aviso de setor ou de porta. O `eyebrow` vira a tarja. O QR fica no centro inferior. Fica bem em A6.

Temas: `iron` (o padrão), `brass` e `gunmetal`.

Exemplo: [`placa-setor.md`](https://github.com/flippelt/mesa-press/blob/main/examples/placa-setor.md).

<img src="images/plate.jpg" width="280" alt="Placa ferro"> <img src="images/plate-brass.jpg" width="280" alt="Placa latão"> <img src="images/plate-gunmetal.jpg" width="280" alt="Placa gunmetal">

## Telegrama (`telegram`)

Ficha de telégrafo, DE/PARA, corpo em linhas datilografadas. O `eyebrow` vira a classe e o carimbo (padrão: TELEGRAMA). O QR fica no canto inferior direito da ficha.

Exemplo: [`telegrama-vigia.md`](https://github.com/flippelt/mesa-press/blob/main/examples/telegrama-vigia.md).

![Ficha de telegrama](images/telegram.jpg)

## Dossiê (`dossier`)

Pasta manila com aba e ficha ORIGEM/DESTINO/DATA. O `eyebrow` vira o carimbo diagonal. O QR fica no canto inferior direito.

Exemplo: [`dossie-corvo.md`](https://github.com/flippelt/mesa-press/blob/main/examples/dossie-corvo.md).

![Pasta de dossiê](images/dossier.jpg)

## Decreto (`edict`)

Decreto com moldura dourada e selo de cera opcional (as mesmas cores da [carta](#carta-letter)). O `eyebrow` é a linha acima do título (padrão: POR DECRETO). O QR fica no canto inferior esquerdo.

Exemplo: [`edito-fenda.md`](https://github.com/flippelt/mesa-press/blob/main/examples/edito-fenda.md).

![Decreto com selo](images/edict.jpg)

## Jornal (`newspaper`)

Recorte de jornal em papel cinza, borda irregular. O `eyebrow` é a seção. O QR fica no centro do rodapé.

Temas:

| Tema | O que é | Padrão? |
| --- | --- | --- |
| `clipping` | recorte com vizinhos e anúncios | sim |
| `column` | uma coluna | |
| `headline` | manchete | |
| `vellum` | página limpa | |

Exemplo: [`jornal-fenda.md`](https://github.com/flippelt/mesa-press/blob/main/examples/jornal-fenda.md) (`clipping`).

![Recorte de jornal com vizinhos](images/newspaper.jpg)

![Jornal em uma coluna](images/newspaper-column.jpg)

![Jornal em manchete](images/newspaper-headline.jpg)

![Jornal em página limpa](images/newspaper-vellum.jpg)

## Passagem (`ticket`)

Passagem com talão perfurado. `from`/`to` viram DE/PARA. O `eyebrow` é o rótulo (padrão: PASSAGEM). O QR fica no talão. Fica bem em A6.

Exemplo: [`passagem-valdoran.md`](https://github.com/flippelt/mesa-press/blob/main/examples/passagem-valdoran.md).

![Passagem com talão](images/ticket.jpg)

## Envelope (`envelope`)

Envelope com aba, remetente, destinatário e selo postal. Se o `eyebrow` for `aéreo`, `airmail` ou `par avion`, desenha as listras. O QR fica no selo. Peça única: texto longo não ganha segunda página.

Exemplo: [`envelope-aereo.md`](https://github.com/flippelt/mesa-press/blob/main/examples/envelope-aereo.md).

![Envelope aéreo](images/envelope.jpg)

![Envelope sem listras](images/envelope-plain.jpg)

## Postal (`postcard`)

Cartão postal: recado à esquerda, endereço e selo à direita. O `eyebrow` é o texto do selo. O QR fica no lado do endereço. Fica bem em A6.

Exemplo: [`cartao-postal.md`](https://github.com/flippelt/mesa-press/blob/main/examples/cartao-postal.md).

![Cartão postal](images/postcard.jpg)

## Cheque (`check`)

Cheque: `title` é o banco, `to` o beneficiário, `from` assina, o corpo é a quantia por extenso. O `eyebrow` é o valor. O QR fica no canto inferior esquerdo. Peça única.

Exemplo: [`cheque-praca.md`](https://github.com/flippelt/mesa-press/blob/main/examples/cheque-praca.md).

![Cheque](images/check.jpg)

## Relatório (`report`)

Ficha datilografada. O `eyebrow` vira o carimbo (CONFIDENCIAL etc.). O QR fica no canto inferior direito.

Exemplo: [`relatorio.md`](https://github.com/flippelt/mesa-press/blob/main/examples/relatorio.md).

![Relatório datilografado](images/report.jpg)

## Resumo

| Template | O que é | `eyebrow` vira | Onde fica o QR |
| --- | --- | --- | --- |
| `letter` | carta em velino | — | canto inferior esquerdo |
| `poster` | aviso / procurado | tarja acima do título | centro inferior |
| `dataslate` | tablet sci-fi | classificação | centro inferior, em fósforo |
| `plate` | placa de metal | tarja | centro inferior |
| `telegram` | ficha de telégrafo | classe e carimbo | canto inferior direito da ficha |
| `dossier` | pasta manila | carimbo diagonal | canto inferior direito |
| `edict` | decreto | linha acima do título | canto inferior esquerdo |
| `newspaper` | recorte de jornal | seção | centro do rodapé |
| `ticket` | passagem com talão | rótulo | no talão |
| `envelope` | envelope | `aéreo` desenha as listras | no selo |
| `postcard` | cartão postal | texto do selo | lado do endereço |
| `check` | cheque | valor | canto inferior esquerdo |
| `report` | ficha datilografada | carimbo | canto inferior direito |
