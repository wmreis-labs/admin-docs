# Design: caixa no admin com extrato, painel por grupo, revisão e conexão

**Status:** vigente
**Data:** 2026-12-10
**ADR:** [caixa recebe o histórico do v7 e se mantém pela Pluggy](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-10-caixa-pela-pluggy/)
**Design do serviço:** [caixa pela Pluggy](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-10-caixa-pluggy-cashbook/)
**Feature:** [airtestto #543](https://github.com/wmreis-labs/airtestto/issues/543)

## Objetivo

Com o histórico do v7 e a coleta da Pluggy no `cashbook`, o módulo de caixa passa a responder três perguntas: o que entrou e saiu (extrato), para onde foi o dinheiro (painel por grupo) e o que falta classificar (revisão). As contas mostram saldo e o estado da conexão. A tela mostra o número que a API devolve e não recalcula nada.

## Fora deste desenho

Regras de classificação, casamento de duplicatas e a coleta ficam no serviço. Menu, login e cliente HTTP continuam como em [Caixa](2026-09-27-caixa-admin.md) e [Casca](2026-10-18-casca-do-admin.md). Contas a vencer continua em [Lembrete](2026-10-17-lembrete-admin.md). O aviso de consentimento a vencer no sino é corte posterior.

## Telas

| Tela | Rota | O que muda |
| --- | --- | --- |
| Extrato | `/financeiro/extrato` | Deixa de ser só o upload. Vira a lista dos lançamentos. O envio de arquivo vai para a seção Importar arquivo, no fim da página |
| Painel | `/financeiro/painel` | Ganha o bloco Para onde foi o dinheiro, por grupo e categoria |
| Revisão | `/financeiro/revisao` | Mostra evidência, sugestão e motivo; confirma em lote |
| Contas | `/financeiro/contas` | Cada cartão mostra saldo e conexão; registra uma conexão da Pluggy |

### Extrato

- Colunas: data, conta, descrição, favorecido, grupo, categoria, valor e situação. Parcela aparece junto da descrição (3 de 10).
- Filtros: livro (o filtro que já existe), conta, período, tipo, grupo, categoria, texto e faixa de valor. O filtro vai para a URL, para o painel abrir o extrato já filtrado.
- Totais do filtro no topo: entradas, saídas e saldo do período, vindos da API.
- Paginação por cursor, com Carregar mais.
- Lançamento fora do resultado (fatura aberta, próximo ciclo, agendado) aparece em cinza, com a situação escrita. Duplicata não aparece.
- Importar arquivo continua aceitando OFX, CSV, PDF e XLSX, e é a porta da fatura do cartão Inter da WMREIS.

### Painel: Para onde foi o dinheiro

- Barras por grupo no mês escolhido, da maior saída para a menor. Abrir um grupo mostra as categorias.
- Ao lado de cada grupo, a diferença para o mês anterior.
- A classificar, Pix para pessoas e Entradas sem origem ficam em destaque, separados dos grupos, com atalho para a revisão.
- Clicar num grupo ou numa categoria abre o extrato com livro, mês e grupo ou categoria já no filtro.
- Os indicadores que já existem (receita, despesa, resultado, série de 12 meses e Fora do resultado) continuam.

### Revisão

- Cada linha: data, conta, descrição, valor, evidência (estabelecimento, CNPJ, MCC ou contraparte do Pix), sugestão e motivo.
- A pessoa escolhe tipo, grupo, categoria e favorecido. Confirmar grava a regra.
- Aplicar aos iguais confirma de uma vez as linhas com o mesmo padrão de descrição ou a mesma contraparte. Antes de confirmar, a tela diz quantas linhas vão junto.
- O total de linhas da fila cai depois da confirmação.

### Contas

- No cartão de cada conta: saldo e hora da última leitura. No cartão de crédito: limite e fatura aberta.
- Selo da conexão da Pluggy: Conectada, Reconectar (erro de login ou consentimento expirado) ou Expira em N dias (a partir de 30 dias).
- Reler agora relê a conexão e avisa que o Meu Pluggy atualiza os bancos uma vez por dia.
- Drawer Registrar conexão, em dois passos:
    1. Livro e identificador da conexão (`itemId`). Depois de gravado, o identificador aparece mascarado.
    2. Vincular contas: uma linha por conta que a Pluggy devolveu, com banco, tipo e final do número (por exemplo, Itaú · cartão · final 1234). Ao lado, a escolha: uma conta do caixa que já existe, Criar conta nova ou Ignorar. A conta sugerida vem marcada como sugestão, e nada é gravado sem Confirmar. Conta do caixa já ligada a outra conta da Pluggy não aparece na lista.
- No cartão da conexão, conta da Pluggy ainda sem decisão aparece como Sem vínculo, com o atalho Vincular, que abre o segundo passo.
- Conta do caixa ligada à Pluggy mostra o selo da conexão. Desvincular pede confirmação e avisa que os movimentos já gravados ficam.
- A conta Inter da WMREIS aparece no livro WMREIS com o selo Coleta automática (Inter), o saldo e a hora da última coleta. Se a última coleta falhou, o selo vira Coleta com erro e mostra o motivo, sem dado pessoal. Essa conta só existe no admin; o Hostto não a mostra.

## Estados

- **Sem dado.** Conta sem saldo mostra traço, não zero. Extrato sem lançamento no filtro diz que nada bate com o filtro.
- **Carregando.** Esqueleto na lista e nos cartões; os filtros continuam usáveis.
- **Erro.** Mostra o erro da resposta e mantém a última lista, os últimos totais e o último saldo. A tela não completa número em falta.
- **Conexão com erro.** O selo Reconectar explica o motivo sem dado pessoal e aponta para o Meu Pluggy, onde a conexão é renovada.

## Riscos

O painel e o extrato dependem dos totais da API. Somar na tela quebra este desenho. Mostrar `itemId`, CPF, CNPJ ou número de conta inteiro na tela também quebra.
