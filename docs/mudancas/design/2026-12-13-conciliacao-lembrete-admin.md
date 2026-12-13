# Design: conciliação das contas a vencer no admin

**Status:** vigente
**Data:** 2026-12-13
**Serviço:** [conciliação no cashbook](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-13-conciliacao-lembrete-cashbook/)
**Feature:** [airtestto #588](https://github.com/wmreis-labs/airtestto/issues/588)

## Objetivo

Mostrar, em Contas a vencer, qual lançamento do extrato pagou cada conta, e deixar a pessoa ligar os dois na baixa. A tela não procura candidatos nem decide a sugestão: lê o que `/cashbook` devolve.

## Fora deste desenho

A regra de candidato, sugestão e baixa automática está no [design do serviço](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-13-conciliacao-lembrete-cashbook/). O resto da tela continua em [Lembrete](2026-10-17-lembrete-admin.md).

## Tela

| Onde | O que muda |
| --- | --- |
| Janela "Dar baixa" | Lista os lançamentos candidatos com data, descrição, conta e valor, com busca. A pessoa escolhe um ou marca "Dar baixa sem lançamento" |
| Janela "Dar baixa" | Se o valor pago for diferente do previsto, "Atualizar o valor previsto para R$ …" vem marcado |
| Linha da conta | "Possível pagamento: descrição · valor · data", com Confirmar e Não é este |
| Linha da conta | "Pago em …" mostra o último pagamento e diz se a baixa foi automática |
| Menu da linha | "Desfazer última baixa" quando a última baixa tem lançamento |
| Extrato | O lançamento vinculado mostra "Pagou: credor · venc. …" |

Confirmar a sugestão grava a mesma baixa da janela, com o lançamento sugerido.

## Estados

- **Sem candidato.** A janela diz que não achou lançamento perto do vencimento e oferece a baixa sem lançamento.
- **Erro.** A falha da rota de candidatos mostra o erro e deixa a baixa sem lançamento.
- **Celular.** A sugestão e o último pagamento aparecem no cartão da conta, abaixo do vencimento.

## Riscos

Se a tela calcular a sugestão ou a janela de datas, ela diverge da baixa automática. Este desenho quebra nesse caso.
