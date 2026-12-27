# Clínica Araucária: decisões de design

Ideia: a porta da clínica de bairro. A fachada é a foto, o nome sobe pelo "batente" e a "soleira" escura leva os links e o horário.

## Cores (`:root`)
- Gelo `#e9f1f1`: abertura e faixas. Branco no resto. Tinta `#16242a`.
- Petróleo `#0b5d63`: botões, links, nome e dia de hoje. Vermelho `#b3261e` só na urgência.
- Roxo foi testado e descartado: a Impeccable marca como paleta típica de IA.

## Tipo
- Red Hat Display: nome vertical, títulos. Red Hat Text: texto.

## Peças
- Abertura "porta": nome vertical à esquerda, frase da oferta, botão, foto da fachada; soleira com links e "aberta agora". No celular, o nome fica na horizontal em cima.
- "O que levar": tipo de consulta (rádio) + convênio + primeira vez (caixas) montam a lista; cada item pode ser marcado e o contador mostra quantos já foram separados; a mensagem do WhatsApp muda junto.
- Especialidades com campos tracejados para nome, CRM e RQE; diretor técnico no rodapé.

## Regras de saúde
- Sem promessa, diagnóstico, preço ou antes/depois. Nenhum médico inventado.
- Urgência: a clínica não tem pronto atendimento; sinais graves levam ao SAMU (192) e ao pronto-socorro.

## Movimento
- `cubic-bezier(0.23, 1, 0.32, 1)`; botão encolhe para .97 ao apertar; hover só com mouse.
- Itens novos da lista entram em 260 ms; barra fixa 280 ms. `prefers-reduced-motion`: tudo instantâneo.
