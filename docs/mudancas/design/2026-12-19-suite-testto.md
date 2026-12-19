# Design: suíte Testto no admin

**Status:** em revisão
**Data:** 2026-12-19
**História:** [admin #134](https://github.com/wmreis-labs/admin/issues/134)
**ADR:** [Suíte Testto: produto instalável, pontes e portal com conta Testto](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-19-suite-testto-produtos-e-portal/)
**Design do serviço:** [Suíte Testto](https://wmreis-labs.github.io/airtestto-docs/mudancas/design/2026-12-19-suite-testto/)

## Objetivo

O operador escolhe os produtos de cada empresa e vê se as pontes entre eles estão ligadas. Na Identidade, liga a pessoa de um produto à conta Testto dela, para que ela entre pelo portal. A tela mostra o que a API devolver e não liga ponte à mão.

## Onde entra

| Rota | Quem entra | O que mostra |
| --- | --- | --- |
| `/tenants/:tenantId/suite` | `OperadorPlataforma`, `Identidade` e `Administracao` | Os produtos e as pontes da empresa |
| `/identidade` | Como hoje | A ação Conta Testto na linha da pessoa ativa |

O menu da linha em `/tenants` ganha Produtos e pontes, que abre `/tenants/:tenantId/suite`. A lista de tenants não muda.

## Produtos

A tela lê `GET /admin/tenants/{tenantId}/suite`. Cada produto do catálogo vira uma linha, na ordem da resposta:

- **Produto:** o nome e, embaixo, menor, a descrição de `GET /admin/products`.
- **Situação:** Ativo, Suspenso ou Não instalado, de `status`.
- **Desde:** a data de `since` e quem fez a mudança, quando houver.
- **Ação:** Instalar quando não instalado; Suspender quando ativo; Reativar e Remover quando suspenso.

Instalar e Reativar chamam `PUT /admin/tenants/{tenantId}/products/{productId}` com `active`. Suspender chama a mesma rota com `suspended`. Remover chama `DELETE`. Suspender e Remover pedem confirmação, e o diálogo lista as pontes ativas que vão desligar. Remover explica que os dados do produto continuam guardados.

A resposta substitui produtos e pontes de uma vez. `Identidade` vê a tela sem os botões de ação.

## Pontes

Abaixo dos produtos, uma linha por ponte:

- **Ponte:** o nome e os dois produtos de `needs`.
- **Situação:** Ligada (`active`), Pendente (`pending`), Desligada (`inactive`) ou Falhou (`failed`).
- **Motivo**, quando houver:
  - `produto-ausente`: Falta instalar ou reativar o outro produto.
  - `conta-do-provedor`: Falta a conta do PagBank da empresa.
  - `emitente`: Falta o emitente ativo no Emitto.
  - `erro-ao-provisionar`: Não foi possível ligar; tente conferir de novo.

O botão Conferir de novo, no título da seção, chama `POST /admin/tenants/{tenantId}/suite/reconcile`. O texto da seção diz que a ponte liga sozinha quando a empresa tem os dois produtos e que a conferência também roda a cada hora. `Identidade` não vê o botão.

## Conta Testto na Identidade

Na lista de ativos, a linha da pessoa mostra a marca Conta Testto quando `GET /admin/systems/{appId}/users/{username}/account` devolve uma conta. O pool dos operadores não tem a ação.

A ação Conta Testto abre um diálogo:

1. **Sem vínculo.** O campo E-mail vem preenchido com o e-mail da pessoa. Buscar chama `GET /admin/accounts?email=`.
2. **Conta encontrada.** Mostra nome e e-mail. Ligar chama `PUT /admin/systems/{appId}/users/{username}/account` com o `sub`.
3. **Conta não encontrada.** Convidar chama `POST /admin/accounts` com o e-mail e o nome da pessoa e, na volta, liga.
4. **Com vínculo.** Mostra a conta e o botão Desligar, que pede confirmação e chama `DELETE` na mesma rota.

O diálogo explica que a pessoa continua entrando no produto com o usuário e a senha de hoje, e que a conta Testto acrescenta a entrada pelo portal.

## Estados

- **Carregando.** Esqueleto das duas seções.
- **Empresa sem produto.** Diz que nenhum produto foi instalado e que as APIs dos produtos recusam a empresa enquanto isso.
- **Erro.** A mensagem de `error.message` fica na tela, com o botão Tentar de novo.
- **Erro na ação.** A mensagem aparece no diálogo ou numa faixa acima da tabela, e a linha não muda.
- **Conta já ligada a outra pessoa (409).** O diálogo diz que essa conta Testto já entra por outra pessoa do mesmo produto.
- **Sucesso.** Snackbar com o que a ação fez, como Hostto instalado na Miralis.

## Fora deste desenho

Criar produto ou ponte pela tela, mudar o plano do ATO e cobrar a empresa. O portal e a entrada pela conta Testto nos produtos, que ficam no site do portal. Convite, aprovação e papéis, que continuam como estão na Identidade.
