# BeTalent QA Challenge — Felipe Castro

**Vaga:** Software Quality Assurance Tester  
**Candidato:** Felipe Castro  

---

## Aplicacoes testadas

| Aplicacao | URL |
|---|---|
| Swag Labs (UI) | https://www.saucedemo.com |
| Restful-Booker (API) | https://restful-booker.herokuapp.com |

---

## Estrutura do repositorio

```
betalent-qa-challenge/
├── README.md
├── ui-testing/
│   ├── plano-de-testes.md
│   ├── casos-de-teste.md
│   ├── relatorio-de-bugs.md
│   └── riscos-e-melhorias.md
├── api-testing/
│   ├── plano-de-testes.md
│   ├── casos-de-teste.md
│   ├── relatorio-de-bugs.md
│   ├── RestfulBooker_Collection.json
│   └── RestfulBooker_Environment.json
└── evidencias/
    ├── ui-01-login.mp4
    ├── ui-02-produtos.mp4
    ├── ui-03-carrinho.mp4
    ├── ui-04-checkout.mp4
    ├── ui-05-navegacao.mp4
    ├── ui-06-logout.mp4
    └── api-collection-runner.mp4
```

---

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Google Chrome / Firefox | Execucao dos testes de UI |
| Postman | Execucao e documentacao dos testes de API |

---

## UI Testing — Swag Labs

### Usuarios de teste

| Usuario | Senha | Comportamento |
|---|---|---|
| standard_user | secret_sauce | Acesso completo e funcional |
| locked_out_user | secret_sauce | Bloqueado — nao consegue logar |
| problem_user | secret_sauce | Defeitos visuais e funcionais intencionais |
| performance_glitch_user | secret_sauce | Login com delay proposital |
| error_user | secret_sauce | Erros em acoes especificas |
| visual_user | secret_sauce | Anomalias visuais intencionais |

### Como executar

Abrir https://www.saucedemo.com e seguir os passos descritos em `ui-testing/casos-de-teste.md`. Os casos estao organizados em 6 modulos e podem ser executados em sequencia ou de forma isolada.

### Resultados

| Modulo | Total | Passou | Falhou |
|---|---|---|---|
| Login | 9 | 9 | 0 |
| Ordenacao e produtos | 6 | 6 | 0 |
| Carrinho | 5 | 5 | 0 |
| Checkout | 6 | 5 | 1 |
| Navegacao | 4 | 4 | 0 |
| Logout | 2 | 2 | 0 |
| **Total** | **32** | **31** | **1** |

Bugs encontrados: 7 — detalhados em `ui-testing/relatorio-de-bugs.md`.

---

## API Testing — Restful-Booker

### Como executar

1. Abrir o Postman
2. Clicar em **Import**
3. Importar `api-testing/RestfulBooker_Collection.json`
4. Importar `api-testing/RestfulBooker_Environment.json`
5. Selecionar o environment **Restful-Booker ENV** no canto superior direito
6. Abrir o **Collection Runner**, selecionar a collection e executar na ordem dos folders (01 ao 07)

As variaveis `token` e `booking_id` sao preenchidas automaticamente pelos scripts dos requests TC-API-002 e TC-API-005. Nao e necessario configurar nada manualmente antes de rodar.

### Resultados

| Modulo | Total | Passou | Falhou | Parcial |
|---|---|---|---|---|
| Health Check | 1 | 1 | 0 | 0 |
| Autenticacao | 3 | 2 | 0 | 1 |
| Criacao (POST) | 4 | 2 | 2 | 0 |
| Leitura (GET) | 6 | 6 | 0 | 0 |
| Atualizacao completa (PUT) | 4 | 3 | 1 | 0 |
| Atualizacao parcial (PATCH) | 3 | 3 | 0 | 0 |
| Exclusao (DELETE) | 4 | 3 | 1 | 0 |
| **Total** | **25** | **20** | **4** | **1** |

Bugs encontrados: 5 — detalhados em `api-testing/relatorio-de-bugs.md`.

---

## Premissas

- Os testes de UI foram executados com a aplicacao em estado padrao, sem dados pre-configurados.
- O usuario `standard_user` foi usado como referencia para todos os fluxos principais. Os demais usuarios foram testados nos cenarios onde seu comportamento e relevante.
- A API Restful-Booker reseta os dados periodicamente. Os testes foram desenhados para criar os proprios dados antes de manipula-los, sem depender de IDs pre-existentes.
- Datas enviadas para a API seguem o formato CCYY-MM-DD conforme documentacao (ex: 2025-06-01).
- O campo `additionalneeds` e opcional. Sua ausencia foi testada e nao causa erro.
- A API retorna HTTP 200 na criacao de reservas e HTTP 201 em exclusoes e no health check. Esses comportamentos divergem do padrao REST e estao documentados como bugs no relatorio de API.
