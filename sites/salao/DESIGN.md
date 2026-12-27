# Dona Cereja: decisões de design

Ideia: a cartela de esmaltes do salão. Você aponta a cor, vê na unha e manda pro WhatsApp.

## Cores (`:root`)
- Rosa-lilás `#f6e3ee` (fundo da foto dos frascos): fundo. Porcelana `#fffafc`: cartela, cartões e seção do gel.
- Vinho `#3a0d22`: texto, lombada e faixas escuras. Cereja `#b3123a`: botões e destaques; sobre vinho, `#ff8aa6`.

## Tipo
- DynaPuff 600, largura 85%: títulos, preços, nomes de cor (arredondada, como gota de esmalte).
- Hanken Grotesk: texto.

## Peças
- Abertura em catálogo: lombada vinho com o nome na vertical, título e foto no meio, cartela de 8 cores à direita. A cartela leva ao simulador com a cor marcada. No celular a lombada vira faixa no topo e a cartela fica embaixo da foto.
- Simulador: mão desenhada em SVG com 5 dedos; a unha muda de formato (quadrada, redonda, amendoada, bailarina), de cor e ganha ponta branca na francesinha. Preço e tempo somam serviço + esmalte; a mensagem do WhatsApp leva tudo.
- Tabela de preços em lista, comparativo comum x gel em tabela (vira blocos no celular), higiene em 3 passos numerados, pé e sobrancelha em duas colunas desencontradas.

## Movimento
- `cubic-bezier(0.23, 1, 0.32, 1)`; botões `scale(.97)` ao apertar; hover só com mouse.
- Unha troca cor em 260 ms e formato em 320 ms. Menu do celular 200 ms; barra fixa 280 ms.
- `prefers-reduced-motion`: tudo instantâneo.
