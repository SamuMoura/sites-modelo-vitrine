# Jangada Odontologia: decisões de design

Ideia: consultório de bairro, calmo e claro. Página branca; a cor vem da foto da abertura (azul da blusa).

## Cores (`:root`)
- Branco `#ffffff` e névoa `#f1f6f8` nas faixas. Tinta `#12212b`.
- Azul `#2c5d8a`: botões e links. Azul-escuro `#1d4266`: faixa "Atende criança?".
- Hortelã `#dff1ea` com verde `#1d6b52`: só no cronômetro.

## Tipo
- Schibsted Grotesk 700–800: títulos e relógio.
- Atkinson Hyperlegible Next: texto (feita para leitura fácil).

## Peças
- Abertura em retrato: foto sangrando à esquerda, nome da oferta à direita na altura dos olhos. No celular, foto entre o topo e o texto.
- Cronômetro: 2 minutos, 4 partes de 30 s num desenho da boca "como no espelho"; pausar, continuar, recomeçar; anuncia a parte da vez para leitor de tela; no fim, link para marcar revisão.
- Responsável técnico e CRO: caixa tracejada no rodapé com campos vazios até o dono preencher.

## Regras de saúde
- Sem antes/depois, sem promessa, sem preço nem forma de pagamento (publicidade odontológica segue o CFO; conferir o código vigente antes de publicar).
- "Está com dor agora?" não dá diagnóstico nem remédio; manda sinais graves para o pronto-socorro.

## Movimento
- `cubic-bezier(0.23, 1, 0.32, 1)`; botão encolhe para .97 ao apertar; hover só com mouse.
- Menu 200 ms; barra fixa 280 ms; quadrante do cronômetro troca de cor em 240 ms. `prefers-reduced-motion`: tudo instantâneo.
