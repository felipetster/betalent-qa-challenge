# Relatorio de Bugs — API Testing (Restful-Booker)

**API:** Restful-Booker — https://restful-booker.herokuapp.com  
**Autor:** Felipe Castro  
**Data:** Maio 2025

---

## Resumo

| Total | Critico | Alto | Medio | Baixo |
|---|---|---|---|---|
| 5 | 0 | 1 | 2 | 2 |

---

## BUG-API-001 — POST /auth retorna HTTP 200 em falha de autenticacao

| Campo | Detalhe |
|---|---|
| ID | BUG-API-001 |
| Severidade | Baixo |
| Endpoint | POST /auth |
| Casos de teste | TC-API-003, TC-API-004 |

**Descricao:** Ao tentar autenticar com credenciais invalidas ou body vazio, a API retorna HTTP 200 com `{ "reason": "Bad credentials" }` no body, em vez de retornar um status de erro HTTP adequado.

**Request que reproduz:**
```json
POST /auth
{ "username": "admin", "password": "errado" }
```

**Resultado atual:** HTTP 200 — `{ "reason": "Bad credentials" }`  
**Resultado esperado:** HTTP 401 Unauthorized

**Impacto:** Em integrações que verificam apenas o status code para determinar sucesso (padrão REST), a autenticação falhada seria tratada como sucesso. O consumidor da API precisa inspecionar o body para detectar a falha — comportamento nao convencional e propenso a erros de integracao.

---

## BUG-API-002 — POST /booking retorna HTTP 500 ao omitir campos obrigatorios

| Campo | Detalhe |
|---|---|
| ID | BUG-API-002 |
| Severidade | Alto |
| Endpoint | POST /booking |
| Casos de teste | TC-API-006, TC-API-007 |

**Descricao:** Ao criar uma reserva sem informar campos obrigatorios (como `firstname` ou `bookingdates`), a API retorna HTTP 500 Internal Server Error em vez de uma resposta de validacao adequada.

**Request que reproduz:**
```json
POST /booking
{
  "lastname": "Castro",
  "totalprice": 350,
  "depositpaid": true,
  "bookingdates": { "checkin": "2025-06-01", "checkout": "2025-06-07" }
}
```
(sem o campo `firstname`)

**Resultado atual:** HTTP 500 Internal Server Error  
**Resultado esperado:** HTTP 400 Bad Request com mensagem indicando qual campo esta ausente (ex: `{ "error": "firstname is required" }`)

**Impacto:** HTTP 500 expoe que houve uma falha interna no servidor, o que pode revelar informacoes sobre a stack da aplicacao. Dificulta o debug por parte do consumidor da API, que nao consegue identificar qual campo causou o erro. Classificado como Alto porque o comportamento e sistematico para qualquer campo obrigatorio ausente.

---

## BUG-API-003 — PUT /booking retorna HTTP 400 sem detalhar o campo ausente

| Campo | Detalhe |
|---|---|
| ID | BUG-API-003 |
| Severidade | Medio |
| Endpoint | PUT /booking/:id |
| Caso de teste | TC-API-018 |

**Descricao:** Ao fazer um PUT omitindo um campo obrigatorio no body, a API retorna HTTP 400 com body "Bad Request", sem informar qual campo esta faltando.

**Request que reproduz:**
```json
PUT /booking/{{id}}
Cookie: token={{token}}

{
  "firstname": "Felipe",
  "totalprice": 500,
  "depositpaid": false,
  "bookingdates": { "checkin": "2025-08-01", "checkout": "2025-08-10" }
}
```
(sem `lastname`)

**Resultado atual:** HTTP 400 — body: "Bad Request"  
**Resultado esperado:** HTTP 400 com mensagem descritiva: `{ "error": "lastname is required" }`

**Impacto:** O consumidor da API sabe que o request esta errado, mas nao consegue identificar o motivo sem inspecionar manualmente o body enviado campo a campo. Degrada a experiencia de desenvolvimento e aumenta o tempo de debug.

---

## BUG-API-004 — DELETE /booking retorna HTTP 201 em vez de 200 ou 204

| Campo | Detalhe |
|---|---|
| ID | BUG-API-004 |
| Severidade | Baixo |
| Endpoint | DELETE /booking/:id |
| Caso de teste | TC-API-022 |

**Descricao:** Uma operacao de exclusao bem-sucedida retorna HTTP 201 Created, que semanticamente representa a criacao de um recurso. O status correto para exclusao seria 200 OK (com body) ou 204 No Content (sem body).

**Resultado atual:** HTTP 201 Created — body: "Created"  
**Resultado esperado:** HTTP 200 OK ou HTTP 204 No Content

**Impacto:** Em integrações que verificam o status code para confirmar exclusao, isso pode causar confusao ou logica incorreta. O proprio endpoint /ping tambem retorna 201, sugerindo um padrao equivocado na API como um todo.

---

## BUG-API-005 — DELETE /booking com ID inexistente retorna HTTP 405

| Campo | Detalhe |
|---|---|
| ID | BUG-API-005 |
| Severidade | Medio |
| Endpoint | DELETE /booking/:id |
| Caso de teste | TC-API-025 |

**Descricao:** Ao tentar deletar uma reserva com um ID que nao existe, a API retorna HTTP 405 Method Not Allowed em vez de HTTP 404 Not Found.

**Request que reproduz:**
```
DELETE https://restful-booker.herokuapp.com/booking/999999
Cookie: token={{token}}
```

**Resultado atual:** HTTP 405 Method Not Allowed  
**Resultado esperado:** HTTP 404 Not Found

**Impacto:** O status 405 indica que o metodo HTTP nao e suportado naquele endpoint, o que e uma informacao incorreta — o metodo DELETE e suportado, o que nao existe e o recurso. Isso pode levar o consumidor a acreditar que DELETE nao e permitido para aquele endpoint, quando na verdade o ID simplesmente nao existe.
