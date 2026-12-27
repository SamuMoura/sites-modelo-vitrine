# Pente Fino: decisões de design

Ideia: a bancada do barbeiro. A navalha deitada no título e a comanda de papel que soma o atendimento.

## Cores (`:root`)
- Aço `#dcdfe0`: fundo claro. Capa `#121314`: faixas escuras e texto.
- Âmbar `#c8741e` (cabo da navalha): botões, totais, faixa do plano. Sobre fundo claro, texto em `#8a4a0c`.
- Papel `#fbfaf6`: só a comanda.

## Tipo
- Anybody 760–820, largura 62–72%: títulos, preços, marca.
- Familjen Grotesk 400–700: texto.

## Peças
- Abertura em frase: título com objeto (navalha recortada) no meio, foto no centro, contexto à esquerda e botão à direita; no celular tudo em coluna e a foto embaixo.
- Comanda: rádio/checkbox à esquerda, papel com borda serrilhada à direita (fixa ao rolar), barra de tempo por etapa, "cabe hoje?" pelo horário, mensagem do WhatsApp com serviços, tempo, preço e dia.
- Mosaico de cortes, barba em 3 etapas com tempo, salão em foto larga, regras de atraso em lista, planos em cartões escuros sobre âmbar.

## Movimento
- `cubic-bezier(0.23, 1, 0.32, 1)`; botões `scale(.97)` ao apertar; hover só com mouse.
- Menu do celular abre em 200 ms a partir do canto. Barra fixa do WhatsApp sobe em 280 ms.
- `prefers-reduced-motion`: tudo instantâneo.
