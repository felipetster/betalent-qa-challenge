# Plano de Testes — API Testing (Restful-Booker)

**API:** Restful-Booker — https://restful-booker.herokuapp.com  
**Autor:** Felipe Castro  
**Data:** Maio 2025  
**Versao:** 1.0

---

## 1. Objetivo

Validar os endpoints da API Restful-Booker cobrindo autenticacao, operacoes CRUD de reservas, filtros de busca e validacao de campos obrigatorios. O foco e garantir que a API se comporta conforme a documentacao e que casos de erro retornam respostas adequadas.

---

## 2. Escopo

### Endpoints testados

| Metodo | Endpoint | Descricao |
|---|---|---|
| POST | /auth | Geracao de token de autenticacao |
| GET | /booking | Listagem de IDs de reservas |
| GET | /booking/:id | Busca de reserva por ID |
| POST | /booking | Criacao de reserva |
| PUT | /booking/:id | Atualizacao completa de reserva |
| PATCH | /booking/:id | Atualizacao parcial de reserva |
| DELETE | /booking/:id | Exclusao de reserva |
| GET | /ping | Health check da API |

### Fora do escopo

- Testes de performance e carga (Nivel 2)
- Testes de seguranca aprofundados (Nivel 2)
- Formatos XML e URLencoded (a API suporta, mas o foco e JSON)

---

## 3. Ambiente

**Base URL:** https://restful-booker.herokuapp.com  
**Ferramenta:** Postman  
**Credenciais de autenticacao:**

| Campo | Valor |
|---|---|
| username | admin |
| password | password123 |

**Variáveis de ambiente utilizadas:**

| Variavel | Descricao |
|---|---|
| base_url | https://restful-booker.herokuapp.com |
| token | Gerado automaticamente apos POST /auth |
| booking_id | Gerado apos POST /booking e reutilizado nos testes seguintes |

---

## 4. Premissas

- A API reseta os dados periodicamente (a cada ~10 minutos). Os testes criam os proprios dados antes de manipula-los, evitando dependencia de IDs pre-existentes.
- O token gerado em POST /auth e salvo como variavel de ambiente e reutilizado nos requests que exigem autenticacao (PUT, PATCH, DELETE).
- Datas seguem o formato CCYY-MM-DD conforme documentacao (ex: 2025-01-15).
- O campo `additionalneeds` e opcional em todos os endpoints.
- A API retorna HTTP 200 na criacao de recursos (POST /booking), divergindo do padrao REST que seria 201. Esse comportamento foi documentado como observacao, nao como bug, por ser comportamento consistente e documentado.

---

## 5. Criterios de severidade de bugs

| Severidade | Criterio |
|---|---|
| Critico | Endpoint indisponivel ou retorna dados corrompidos |
| Alto | Comportamento diverge da documentacao de forma que impacta integracao |
| Medio | Validacao ausente ou resposta de erro sem mensagem informativa |
| Baixo | Inconsistencia menor que nao afeta o funcionamento |

---

## 6. Estrategia

Os casos de teste seguem a ordem natural de dependencia:

1. Health check (verificar que a API esta no ar)
2. Autenticacao (obter token)
3. Criacao de reserva (obter ID para os testes seguintes)
4. Leitura (GET por ID e listagem)
5. Atualizacao completa (PUT)
6. Atualizacao parcial (PATCH)
7. Filtros (GET com query params)
8. Exclusao (DELETE)
9. Validacoes de erro (campos ausentes, IDs invalidos, sem autenticacao)

Essa ordem garante que o `booking_id` criado no passo 3 esteja disponivel para todos os testes subsequentes.
