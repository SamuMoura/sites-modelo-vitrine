# Panela de Ferro: decisões de design

Ideia: o quadro do prato do dia na porta. Hoje em destaque, a semana embaixo, preço grande.

## Cores (`:root`)
- Branco-azulejo `#f2f4f0`: fundo. Verde-quadro `#173b2c`: placa, painel, faixas escuras.
- Amarelo-gema `#f2b51c`: nome do prato, preço e dia de hoje sobre o verde. Sobre claro, `#8a5f00`.
- Vermelho-tomate `#c8382a`: botões, com sombra sólida embaixo (botão "de placa").
- Faixa de azulejo xadrez como borda entre abertura e conteúdo, e antes do rodapé.

## Tipo
- Big Shoulders Display 800–900: títulos, nomes de prato, preços (letreiro condensado).
- Public Sans: texto.

## Peças
- Abertura: placa verde "Hoje tem + prato" com os 3 preços e foto do prato do dia; régua dos 6 dias com hoje em amarelo. Depois das 15h e no domingo, mostra o próximo dia ("Amanhã tem").
- Cardápio da semana: abas com teclado (setas, Home, End); o painel troca foto, prato, acompanhamentos e preço; tamanho e quantidade montam a mensagem (marmita ou mesa).
- Preços em tabela, pratos fixos ao lado da foto do strogonoff, passos da marmita, faixa da cozinha com texto sobre a foto (no celular, texto embaixo).

## Movimento
- `cubic-bezier(0.23, 1, 0.32, 1)`; botão afunda 2 px ao apertar; hover só com mouse.
- Menu do celular 200 ms; barra fixa 280 ms. `prefers-reduced-motion`: tudo instantâneo.
