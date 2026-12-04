# DigitaHinos Clarinete

Visualizador MIDI com digitação de clarinete (E3–Dó7). Biblioteca de 480 hinos, compositor, partitura com digitação, PDF, MIDI.

## Instrumentos (seletor no canto do desenho)
| Instrumento | Escrito em relação ao som | Desenho |
|---|---|---|
| Clarinete em Si♭ / Lá / Dó, Requinta em Mi♭ | +2 / +3 / 0 / −3 semitons | clarinete reto |
| Clarone alto em Mi♭ | +9 (6ª maior acima) | pescoço curvo e campana voltada para cima, como o sax alto |
| Clarone baixo em Si♭ | +14 (9ª maior acima) | pescoço em "pescoço de ganso" e campana grande, como o sax tenor |
| Clarone contrabaixo em Si♭ | +26 (2 oitavas + 2ª maior) | igual ao baixo, em proporção maior (laço alto, tubo grosso, madeira avermelhada); soa uma oitava abaixo do baixo |

A digitação é a mesma em toda a família (muda só a nota escrita). A opção "+1 oitava" das vozes fica desativada nos clarones (não alcançam a altura do clarinete). Ao trocar de instrumento, a nota que soa, a digitação, a armadura e a partitura/PDF são recalculadas; notas fora do alcance do instrumento sobem/descem de oitava (alto e baixo: até Sol6 escrito; contrabaixo: até Sol6 escrito; mais grave: Mi3 escrito).

## Partitura com digitação
A partitura (ao vivo, janela de partitura e PDF) mostra, sob cada nota, o desenho das chaves do clarinete, igual ao do app (vermelho = mão esquerda, verde = mão direita; colorido = apertado).

## Repetições e casas 1ª/2ª/3ª
A ordem de execução respeita os sinais de repetição e as casas (1.2. e 3.), inclusive a última nota antes do coro (ex.: hino 61).

## Publicar o site (GitHub Pages)
Envie tudo para a raiz do repositório e ative Pages (HTTPS). A cada versão nova, mude o número em `CACHE_NAME` no `sw.js`.

## Celulares fracos (modo leve) e sons locais
- **Modo leve (⚡ no topo):** liga sozinho em celulares. Sem reverb, sem brilhos no desenho, animação a ~30 quadros/s e canvas em resolução menor. O áudio usa buffer maior e as notas são entregues ao relógio do áudio com antecedência, para não picotar. O botão força ligado/desligado.
- **Diagnóstico de áudio:** segure o ⚡ por ~1 s.
- **Sons dentro do app:** Actions → **"Baixar sons do clarinete (rodar 1 vez)"** → Run workflow. Grava `samples/` e `vendor/` (Tone.js) no repositório. Depois mude o `CACHE_NAME` do `sw.js`. Créditos: tonejs-instruments, CC-BY 3.0.
- No APK, Tone.js e a fonte Inter já entram locais (pelo `npm install`), sem depender da internet.

## Gerar o AAB (Google Play) ou o APK
Actions → **Gerar APK e AAB (Clarinete)** → Run workflow:
- **canal `play`** → `.aab` (Google Play Billing + anúncio premiado, sem Pix).
- **canal `apkpure`** → `.apk` com Pix (e rascunho de Release com o arquivo).
- Exige os secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD` e `KEY_ALIAS`.
- `anuncios_teste` marcado = anúncios de TESTE. Desmarque só no build de produção (o workflow recusa se os IDs do AdMob ainda forem os de teste).
- **Versão:** `version.txt` (nome e código-base). O `versionCode` final = código-base + número da execução, então sobe sozinho a cada build (a Play exige).

### Antes de publicar na Play (uma vez)
1. AdMob: crie o app **Clarinete** e um bloco **premiado**. Troque `ADMOB_APP_ID` em `.github/workflows/build-apk.yml` e `adRewardedId` em `pro-config.js`.
2. Play Console: crie o produto in-app `pro_desbloqueio` (igual ao `produtoId`).
3. Use sempre a mesma chave de assinatura.

## Ícones
Web/PWA na raiz (`icon-*.png`, `icon-maskable-*.png`); Android adaptativo gerado no build a partir de `icon-512x512.png`, `icon-foreground.png` e `icon-background.png`; ficha da Play em `design/icone-playstore-512.png`.

## Estilo Normal × Floreado
Botão **🎼 Normal / 💃 Floreado** no Hinário e na barra de vozes.
- **Normal**: 4 vozes, pasta `hinos/`, clarinetes e clarones.
- **Floreado**: pasta `hinos-floreado/` (mesmos nomes `001.mxl`…`480.mxl`; o índice dos hinos é o mesmo). Só aparece o **soprano** (tela, partitura e digitação) e só os **clarinetes** ficam disponíveis. O **baixo** toca sozinho, de fundo, com **som de tuba** (`samples/tuba/`); o botão **🎺 Tuba** liga/desliga o fundo.
  Voltando ao Normal, o instrumento que o músico tinha escolhido (inclusive clarone) é restaurado.
