# Design: Caneca Amarela

Registro do sistema visual como ficou construído. Para outro nicho, não reutilize: cada site tem identidade própria.

## Ideia

A página é a vitrine de vidro do balcão: o que está pronto hoje, com preço, em prateleiras. Abertura com foto macro do café sendo passado, título alto e centrado.

## Cores (`:root`)

| Nome | Valor | Papel |
|---|---|---|
| `--torra` | `#1e1510` | fundo escuro, texto principal |
| `--porcelana` | `#f4f3ef` | fundo claro |
| `--caneca` | `#f3c623` | vitrine, comparador, destaques de "hoje" |
| `--esmalte` | `#1d5c4c` | botões do WhatsApp, seção de encomendas |
| `--c-*` | vários | camadas das bebidas no comparador |

Estratégia: cor comprometida. O amarelo ocupa regiões inteiras; o verde marca a ação.

## Tipo

Bricolage Grotesque em todos os tamanhos. Títulos 700, largura 80 a 88%, tracking -0.02 a -0.03em. Texto 400 com eixo óptico automático. Preços em algarismos tabulares.

## Componentes

- Botão pílula (verde; amarelo sobre fundo escuro; contorno). `:active` com `scale(.97)`.
- Plaquinha de preço: fundo torra, número amarelo.
- Prateleira: aresta de vidro clara com sombra curta sob os itens.
- Selo aberto/fechado com ponto de cor (verde, amarelo perto de fechar, vermelho fechado).
- Comparador: chips com mini-copo desenhado; copo com camadas proporcionais às medidas.
- Linha do dia das fornadas: trilho, fornadas que já saíram, próxima destacada, marca de "agora".

## Movimento

Um momento principal: os copos do comparador enchem (altura, 420 ms, ease-out forte). Menu do celular entra em 200 ms a partir do botão. Barra fixa do WhatsApp no celular sobe depois da abertura. Com `prefers-reduced-motion`, tudo vai direto ao estado final.
