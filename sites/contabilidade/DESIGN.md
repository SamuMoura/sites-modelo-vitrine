# Prumo Contabilidade: decisões de design

Ideia: duas tintas, como um cartaz. Amarelo de marca-texto e preto sobre papel branco. Direto, sem juridiquês.

## Cores (`:root`)
- Marca-texto `#ffe14d`: abertura, rodapé, seleção, item marcado, dia de hoje.
- Tinta `#121212`: texto e botões. Cinza `#f3f3ef` nas faixas. Verde `#1f7a45` só no "aberto".
- Grifo: `.grifo` sublinha palavras com faixa de marca-texto (branca sobre o amarelo da abertura). Usar pouco.

## Tipo
- IBM Plex Sans (largura 85–88% nos títulos), IBM Plex Mono em números, valores e horários.

## Peças
- Abertura "broadside": campo amarelo com a oferta grande; foto da mesa no pé do campo.
- "Que documentos separar?": tipo de empresa (rádio) + funcionário + troca de contador (caixas) montam a lista marcável; contador "x/y separados"; a mensagem do WhatsApp muda junto. "Trocando de contador" fica desativado para quem ainda vai abrir a empresa.
- Porte da empresa: só ME e EPP com valor, com link para a LC 123/2006 no planalto.gov.br; MEI leva ao Portal do Empreendedor, sem valor escrito.
- CRC do contador e da organização contábil em caixa tracejada no rodapé.

## Movimento
- `cubic-bezier(0.23, 1, 0.32, 1)`; botão encolhe para .97 ao apertar; hover só com mouse.
- Itens novos da lista entram em 260 ms; barra fixa 280 ms. `prefers-reduced-motion`: tudo instantâneo.
