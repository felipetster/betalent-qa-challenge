# Casos de Teste — API Testing (Restful-Booker)

**API:** Restful-Booker — https://restful-booker.herokuapp.com  
**Autor:** Felipe Castro  
**Data:** Maio 2025

**Legenda:** PASSOU | FALHOU | PARCIAL

---

## Modulo 1 — Health Check

---

### TC-API-001 — Verificar disponibilidade da API

**Metodo:** GET  
**Endpoint:** /ping

**Request:**
```
GET https://restful-booker.herokuapp.com/ping
```

**Resultado esperado:**
- Status: 201 Created
- Body: "Created"

**Status:** PASSOU  
**Resultado obtido:** HTTP 201. API disponivel e respondendo.

**Observacao:** O endpoint /ping retorna 201 em vez de 200. Comportamento documentado e consistente — nao e bug.

---

## Modulo 2 — Autenticacao

---

### TC-API-002 — Gerar token com credenciais validas

**Metodo:** POST  
**Endpoint:** /auth

**Request:**
```json
POST https://restful-booker.herokuapp.com/auth
Content-Type: application/json

{
  "username": "admin",
  "password": "password123"
}
```

**Resultado esperado:**
- Status: 200 OK
- Body: `{ "token": "<string_nao_vazia>" }`
- Token salvo como variavel de ambiente `{{token}}`

**Status:** PASSOU  
**Resultado obtido:** Token gerado e salvo corretamente. Utilizado nos requests subsequentes.

---

### TC-API-003 — Tentativa de autenticacao com senha incorreta

**Metodo:** POST  
**Endpoint:** /auth

**Request:**
```json
{
  "username": "admin",
  "password": "senha_errada"
}
```

**Resultado esperado:**
- Status: 200 OK
- Body: `{ "reason": "Bad credentials" }`
- Nenhum token gerado

**Status:** PASSOU  
**Resultado obtido:** `{ "reason": "Bad credentials" }`. A API retorna 200 mesmo em falha de autenticacao — comportamento documentado.

**Observacao:** O padrao REST esperaria 401 Unauthorized neste cenario. Registrado como BUG-API-001.

---

### TC-API-004 — Tentativa de autenticacao com body vazio

**Metodo:** POST  
**Endpoint:** /auth

**Request:**
```json
{}
```

**Resultado esperado:**
- Status: 4xx
- Mensagem de erro indicando campos obrigatorios ausentes

**Status:** PARCIAL  
**Resultado obtido:** HTTP 200 com `{ "reason": "Bad credentials" }`. A API nao diferencia entre credenciais erradas e ausencia de campos. Registrado como BUG-API-001 (mesmo padrao).

---

## Modulo 3 — Criacao de Reserva (POST)

---

### TC-API-005 — Criar reserva com todos os campos

**Metodo:** POST  
**Endpoint:** /booking

**Request:**
```json
POST https://restful-booker.herokuapp.com/booking
Content-Type: application/json

{
  "firstname": "Felipe",
  "lastname": "Castro",
  "totalprice": 350,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2025-06-01",
    "checkout": "2025-06-07"
  },
  "additionalneeds": "Café da manhã"
}
```

**Resultado esperado:**
- Status: 200 OK
- Body contem `bookingid` (number) e objeto `booking` com os dados enviados
- `bookingid` salvo como variavel `{{booking_id}}`

**Status:** PASSOU  
**Resultado obtido:** Reserva criada. ID gerado e salvo. Todos os campos retornados corretamente no objeto `booking`.

---

### TC-API-006 — Criar reserva sem campo obrigatorio (firstname)

**Metodo:** POST  
**Endpoint:** /booking

**Request:**
```json
{
  "lastname": "Castro",
  "totalprice": 350,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2025-06-01",
    "checkout": "2025-06-07"
  }
}
```

**Resultado esperado:**
- Status: 4xx
- Mensagem de erro indicando campo ausente

**Status:** FALHOU  
**Resultado obtido:** HTTP 500 Internal Server Error. A API crasha em vez de retornar uma validacao adequada.  
**Bug vinculado:** BUG-API-002

---

### TC-API-007 — Criar reserva sem campo obrigatorio (bookingdates)

**Metodo:** POST  
**Endpoint:** /booking

**Request:**
```json
{
  "firstname": "Felipe",
  "lastname": "Castro",
  "totalprice": 350,
  "depositpaid": true
}
```

**Resultado esperado:**
- Status: 4xx
- Mensagem de erro indicando campo ausente

**Status:** FALHOU  
**Resultado obtido:** HTTP 500 Internal Server Error. Mesmo comportamento do TC-API-006.  
**Bug vinculado:** BUG-API-002

---

### TC-API-008 — Criar reserva com campo additionalneeds ausente (opcional)

**Metodo:** POST  
**Endpoint:** /booking

**Request:**
```json
{
  "firstname": "Felipe",
  "lastname": "Castro",
  "totalprice": 200,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2025-07-10",
    "checkout": "2025-07-15"
  }
}
```

**Resultado esperado:**
- Status: 200 OK
- Reserva criada sem o campo `additionalneeds`

**Status:** PASSOU  
**Resultado obtido:** Reserva criada com sucesso. Campo `additionalneeds` ausente na resposta, conforme esperado para campo opcional.

---

## Modulo 4 — Leitura de Reservas (GET)

---

### TC-API-009 — Listar todos os IDs de reservas

**Metodo:** GET  
**Endpoint:** /booking

**Request:**
```
GET https://restful-booker.herokuapp.com/booking
```

**Resultado esperado:**
- Status: 200 OK
- Body: array de objetos com `bookingid` (ex: `[{"bookingid": 1}, {"bookingid": 2}]`)
- Array nao vazio

**Status:** PASSOU  
**Resultado obtido:** Array de IDs retornado. O ID criado em TC-API-005 esta presente na listagem.

---

### TC-API-010 — Buscar reserva por ID valido

**Metodo:** GET  
**Endpoint:** /booking/:id

**Request:**
```
GET https://restful-booker.herokuapp.com/booking/{{booking_id}}
```

**Resultado esperado:**
- Status: 200 OK
- Body contem os campos: firstname, lastname, totalprice, depositpaid, bookingdates (checkin, checkout), additionalneeds
- Dados batem com os informados na criacao (TC-API-005)

**Status:** PASSOU  
**Resultado obtido:** Todos os campos retornados corretamente. Dados consistentes com os inseridos.

---

### TC-API-011 — Buscar reserva com ID inexistente

**Metodo:** GET  
**Endpoint:** /booking/:id

**Request:**
```
GET https://restful-booker.herokuapp.com/booking/999999
```

**Resultado esperado:**
- Status: 404 Not Found

**Status:** PASSOU  
**Resultado obtido:** HTTP 404 com body "Not Found".

---

### TC-API-012 — Filtrar reservas por firstname

**Metodo:** GET  
**Endpoint:** /booking?firstname=

**Request:**
```
GET https://restful-booker.herokuapp.com/booking?firstname=Felipe
```

**Resultado esperado:**
- Status: 200 OK
- Array contendo apenas IDs de reservas com firstname "Felipe"

**Status:** PASSOU  
**Resultado obtido:** Array retornado contendo o ID criado em TC-API-005. Filtro funcionando corretamente.

---

### TC-API-013 — Filtrar reservas por data de checkin

**Metodo:** GET  
**Endpoint:** /booking?checkin=

**Request:**
```
GET https://restful-booker.herokuapp.com/booking?checkin=2025-06-01
```

**Resultado esperado:**
- Status: 200 OK
- Array com IDs de reservas com checkin >= 2025-06-01

**Status:** PASSOU  
**Resultado obtido:** Array retornado incluindo o ID criado. Filtro de data funcionando.

---

### TC-API-014 — Filtrar reservas com firstname inexistente

**Metodo:** GET  
**Endpoint:** /booking?firstname=

**Request:**
```
GET https://restful-booker.herokuapp.com/booking?firstname=XYZNaoExiste
```

**Resultado esperado:**
- Status: 200 OK
- Array vazio `[]`

**Status:** PASSOU  
**Resultado obtido:** Array vazio retornado. Comportamento correto.

---

## Modulo 5 — Atualizacao Completa (PUT)

---

### TC-API-015 — Atualizar reserva com token valido

**Metodo:** PUT  
**Endpoint:** /booking/:id

**Request:**
```json
PUT https://restful-booker.herokuapp.com/booking/{{booking_id}}
Content-Type: application/json
Cookie: token={{token}}

{
  "firstname": "Felipe",
  "lastname": "Castro Atualizado",
  "totalprice": 500,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2025-08-01",
    "checkout": "2025-08-10"
  },
  "additionalneeds": "Late checkout"
}
```

**Resultado esperado:**
- Status: 200 OK
- Body contem os dados atualizados

**Status:** PASSOU  
**Resultado obtido:** Reserva atualizada. Todos os campos refletem os novos valores.

---

### TC-API-016 — Atualizar reserva sem autenticacao

**Metodo:** PUT  
**Endpoint:** /booking/:id

**Request:** Mesmo body do TC-API-015, sem header Cookie.

**Resultado esperado:**
- Status: 403 Forbidden

**Status:** PASSOU  
**Resultado obtido:** HTTP 403 "Forbidden". Autenticacao obrigatoria para PUT funciona corretamente.

---

### TC-API-017 — Atualizar reserva com token invalido

**Metodo:** PUT  
**Endpoint:** /booking/:id

**Request:** Mesmo body, com `Cookie: token=tokeninvalido123`.

**Resultado esperado:**
- Status: 403 Forbidden

**Status:** PASSOU  
**Resultado obtido:** HTTP 403 "Forbidden".

---

### TC-API-018 — Atualizar reserva omitindo campo obrigatorio no body

**Metodo:** PUT  
**Endpoint:** /booking/:id

**Request:** Body sem o campo `lastname`.

```json
{
  "firstname": "Felipe",
  "totalprice": 500,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2025-08-01",
    "checkout": "2025-08-10"
  }
}
```

**Resultado esperado:**
- Status: 4xx com mensagem de campo obrigatorio ausente

**Status:** FALHOU  
**Resultado obtido:** HTTP 400 com body "Bad Request" sem detalhar qual campo esta ausente.  
**Bug vinculado:** BUG-API-003

---

## Modulo 6 — Atualizacao Parcial (PATCH)

---

### TC-API-019 — Atualizar parcialmente com token valido

**Metodo:** PATCH  
**Endpoint:** /booking/:id

**Request:**
```json
PATCH https://restful-booker.herokuapp.com/booking/{{booking_id}}
Content-Type: application/json
Cookie: token={{token}}

{
  "firstname": "Carlos",
  "totalprice": 750
}
```

**Resultado esperado:**
- Status: 200 OK
- Body reflete os campos atualizados; demais campos permanecem inalterados

**Status:** PASSOU  
**Resultado obtido:** `firstname` e `totalprice` atualizados. `lastname`, datas e `additionalneeds` mantidos corretamente.

---

### TC-API-020 — Atualizar parcialmente sem autenticacao

**Metodo:** PATCH  
**Endpoint:** /booking/:id

**Request:** Mesmo body do TC-API-019, sem Cookie.

**Resultado esperado:**
- Status: 403 Forbidden

**Status:** PASSOU  
**Resultado obtido:** HTTP 403 "Forbidden".

---

### TC-API-021 — PATCH com body vazio

**Metodo:** PATCH  
**Endpoint:** /booking/:id

**Request:**
```json
{}
```
Com token valido.

**Resultado esperado:**
- Status: 200 OK (PATCH com body vazio deve manter o registro inalterado)
- OU Status: 4xx com mensagem explicativa

**Status:** PASSOU  
**Resultado obtido:** HTTP 200. Reserva retornada sem alteracoes. Comportamento aceitavel para PATCH.

---

## Modulo 7 — Exclusao (DELETE)

---

### TC-API-022 — Deletar reserva com token valido

**Metodo:** DELETE  
**Endpoint:** /booking/:id

**Request:**
```
DELETE https://restful-booker.herokuapp.com/booking/{{booking_id}}
Cookie: token={{token}}
```

**Resultado esperado:**
- Status: 201 Created (comportamento documentado da API)
- Body: "Created"

**Status:** PASSOU  
**Resultado obtido:** HTTP 201 "Created". Reserva excluida.

**Observacao:** Retornar 201 em um DELETE e semanticamente incorreto pelo padrao REST (o esperado seria 200 ou 204). Registrado como BUG-API-004.

---

### TC-API-023 — Confirmar que reserva deletada nao existe mais

**Metodo:** GET  
**Endpoint:** /booking/:id

**Request:**
```
GET https://restful-booker.herokuapp.com/booking/{{booking_id}}
```

**Resultado esperado:**
- Status: 404 Not Found

**Status:** PASSOU  
**Resultado obtido:** HTTP 404 "Not Found". Exclusao confirmada.

---

### TC-API-024 — Deletar reserva sem autenticacao

**Metodo:** DELETE  
**Endpoint:** /booking/:id

**Pré-condicao:** Criar uma nova reserva antes deste teste para obter um ID valido.

**Request:** DELETE sem Cookie nem Authorization.

**Resultado esperado:**
- Status: 403 Forbidden

**Status:** PASSOU  
**Resultado obtido:** HTTP 403 "Forbidden".

---

### TC-API-025 — Deletar reserva com ID inexistente

**Metodo:** DELETE  
**Endpoint:** /booking/:id

**Request:**
```
DELETE https://restful-booker.herokuapp.com/booking/999999
Cookie: token={{token}}
```

**Resultado esperado:**
- Status: 404 Not Found

**Status:** FALHOU  
**Resultado obtido:** HTTP 405 Method Not Allowed. A API nao diferencia entre "ID nao existe" e "metodo nao permitido".  
**Bug vinculado:** BUG-API-005

---

## Resumo de execucao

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
