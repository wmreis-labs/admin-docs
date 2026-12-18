# Design: reserva no painel do caixa

**Status:** vigente
**Data:** 2026-12-18
**ADR:** [plano de reserva pelo saldo informado e pelos aportes do extrato](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-18-plano-de-reserva/)
**Design do serviço:** [Plano de reserva](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-18-reserva-cashbook/)
**Feature:** [airtestto #34](https://github.com/wmreis-labs/airtestto/issues/34)

## Objetivo

No painel do caixa, mostrar quanto do resultado do mês pode ir para investimento depois de completar a reserva. A tela mostra os números de `GET /cashbook/reserva` e não recalcula nada.

## Onde aparece

No painel (`/financeiro/painel`), logo abaixo dos números do mês, quando o livro escolhido é Milton ou Todos os livros. Com Todos, o bloco avisa que a reserva é do livro Milton. Com WMREIS, TESTTO ou MIRALIS, o bloco não aparece. O bloco acompanha o mês escolhido no painel.

## Bloco Reserva

| Número | Texto |
| --- | --- |
| Sobra para investir | em destaque; zero quando a reserva ainda não está completa |
| Meta | valor e a regra: "N meses de despesa média (R$ X)" |
| Reserva | valor no fim do mês, com uma barra de reserva sobre meta |
| Falta | o que falta no fim do mês; "Reserva completa" quando é zero |
| Aportes e resgates do mês | os dois valores |

Abaixo, uma linha diz de onde vem a reserva: "Saldo de R$ S em DD/MM/AAAA, mais aportes e menos resgates do extrato. Rendimento entra quando você atualiza o saldo."

O botão **Ajustar plano** abre um formulário lateral com Saldo da reserva, Data do saldo e Meses de despesa. Salvar grava por `PUT /cashbook/reserva` e recarrega o bloco.

## Estados

- **Carregando:** linhas em esqueleto, só no bloco.
- **Sem plano:** o bloco mostra a despesa média e o botão **Definir plano de reserva**, com a explicação do cálculo.
- **Sem histórico:** sem despesa média, a meta aparece como "Sem histórico de despesa".
- **Erro:** aviso no bloco com Tentar de novo. O resto do painel continua.
- **Erro ao salvar:** mensagem no formulário, que continua aberto.
- **Sucesso ao salvar:** aviso "Plano de reserva salvo".

## Formulário

- Saldo: número em reais, zero ou mais.
- Data: até hoje.
- Meses: inteiro de 1 a 24.
- Os limites são os da API; a tela só impede o envio do que a API recusaria.
