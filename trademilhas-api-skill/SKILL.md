---
name: trademilhas-api
description: Use esta skill para consultar e operar a API do TradeMilhas com X-API-Key, incluindo programas, ticker de preços, ofertas e trades.
version: 1.0.0
tags:
  - api
  - trademilhas
  - milhas
  - ofertas
  - trades
---

# TradeMilhas API

## Objetivo

Consumir a API do TradeMilhas de forma segura e consistente usando API Key no header `X-API-Key`.

Esta skill cobre:

- Consultar programas de milhagem.
- Consultar ticker de preço atual, preço médio e histórico.
- Listar, criar, editar, cancelar e negociar ofertas.
- Listar, aceitar e cancelar trades.

Base URL:

```text
https://auth.trademilhas.app/functions/v1
```

## Quando Utilizar

Use esta skill quando o usuário pedir para:

- Listar programas, ofertas ou trades do TradeMilhas.
- Consultar preço atual, preço médio ou histórico de preço de um programa de milhagens.
- Criar, editar, cancelar ou negociar ofertas.
- Aceitar ou cancelar trades.
- Diagnosticar erros de requisições para a API do TradeMilhas.

## Regras

- Envie a API Key somente no header `X-API-Key`.
- Nunca use `Authorization: Bearer` para rotas cobertas por esta skill.
- Leia a chave do ambiente local quando disponível, por exemplo `.env` com `API_KEY=tm_...`.
- Não exponha a API Key em respostas ao usuário.
- Use `Content-Type: application/json` em todo `POST` ou `PATCH` com body.
- Use UUIDs como string.
- Trate datas como ISO-8601 UTC.
- Trate valores monetários como number em reais por 1k milhas.
- Em listagens, espere `{ "items": [], "total": number, "hasMore": boolean }`.
- Paginação usa `offset` e `page_size`; `page_size` padrão é 10 e máximo é 100.
- Para listar trades com API Key, use `mine=true` salvo se houver instrução explícita diferente.
- Para preço atual, preço médio ou histórico de preço, sempre use o ticker do programa; não derive valores a partir de ofertas ou trades individuais.

## Workflow

1. Identifique a intenção do usuário: programa, ticker, oferta ou trade.
2. Carregue a API Key do ambiente local e monte o header `X-API-Key`.
3. Se a tarefa depender de programa por nome, consulte `GET /programs` e encontre o `id` correspondente.
4. Para preço atual ou médio, consulte `GET /programs/{id}/ticker?period=<period>`.
5. Para listagens, use paginação até `hasMore=false` quando o usuário pedir todos os registros.
6. Para mutações, envie apenas os campos necessários e confirme o status retornado.
7. Se houver erro, reporte HTTP, `code` e mensagem, sem revelar credenciais.

## Endpoints

### Programas

`GET /programs`

Lista todos os programas de milhagem disponíveis. Use o `id` retornado para criar ofertas ou consultar ticker.

```bash
curl -H "X-API-Key: tm_..." \
  "https://auth.trademilhas.app/functions/v1/programs"
```

Resposta esperada:

```json
{
  "items": [
    {
      "id": "8d465b8a-1234-4f00-9abc-000000000001",
      "nome": "Smiles",
      "cia_aerea": "Gol",
      "created_at": "2025-03-10T12:00:00.000Z"
    }
  ]
}
```

`GET /programs/{id}`

Obtém um programa por ID. Retorna `404` se o ID não existir.

### Ticker Do Programa

`GET /programs/{id}/ticker`

Série temporal agregada, em VWAP, das negociações finalizadas.

Use este endpoint sempre que precisar consultar preço atual, preço médio ou histórico de preço de um programa de milhagens. Use o último ponto de `points` como preço atual e calcule médias históricas a partir da série retornada no período desejado.

Query params:

| Parâmetro | Default | Valores |
|---|---|---|
| `period` | `1M` | `1D`, `5D`, `7D`, `1M`, `6M`, `YTD`, `1A` |

```bash
curl -H "X-API-Key: tm_..." \
  "https://auth.trademilhas.app/functions/v1/programs/8d465b8a-1234-4f00-9abc-000000000001/ticker?period=1M"
```

Resposta esperada:

```json
{
  "program": {
    "id": "8d465b8a-1234-4f00-9abc-000000000001",
    "nome": "Smiles",
    "cia_aerea": "Gol"
  },
  "period": "1M",
  "bucket_ms": 3600000,
  "from": "2026-04-11T00:00:00.000Z",
  "to": "2026-05-11T03:08:37.701Z",
  "points": [
    {
      "ts": "2026-05-09T08:00:00.000Z",
      "price_per_1k": 15,
      "volume": 116000,
      "trades": 1
    }
  ]
}
```

Notas:

- `points` pode vir vazio quando não há negociações no período.
- `400 INVALID_PERIOD` indica período inválido.
- Para média de preço, prefira VWAP ponderado por `volume`: `sum(price_per_1k * volume) / sum(volume)`.

### Ofertas

`GET /offers`

Lista ofertas. Sem filtros, retorna ofertas ativas mais as próprias ofertas do usuário autenticado.

Filtros:

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `id` | uuid | Retorna uma oferta específica |
| `mine` | boolean | `true` para apenas suas ofertas |
| `tipo` / `type` | string | `compra` ou `venda` |
| `status` | string | `ativa`, `negociando`, `finalizada`, `cancelada`, `expirada` |
| `statuses` | csv | Múltiplos status |
| `programa` | uuid ou nome | Filtro por programa |
| `programas` | csv | Múltiplos programas |
| `cpfs`, `min_cpfs`, `max_cpfs` | number | Filtros de CPFs |
| `min_milhas`, `max_milhas` | number | Filtros de milhas |
| `min_preco`, `max_preco` | number | Preço por 1k |
| `usernames` | csv | Usernames exatos |
| `username` | string | Busca parcial |
| `verified` | boolean | Apenas usuários verificados |
| `sort` | string | `recent`, `price_asc`, `price_desc`, `milhas_desc`, `expiring` |
| `offset` | number | Default 0 |
| `page_size` | number | Default 10, máximo 100 |

Resposta esperada:

```json
{
  "items": [
    {
      "id": "4b70be49-0bc9-4117-86c2-9032ad3e4a30",
      "user_id": "80296959-cc42-40be-a5e8-0e8ae3aa86fa",
      "tipo": "compra",
      "programa": "Tudo Azul",
      "milhas": 120000,
      "cpfs": 1,
      "preco_por_1k": 15,
      "status": "ativa",
      "expires_at": null,
      "history": [
        {
          "status": "ativa",
          "timestamp": "2026-04-22T15:05:10.974Z"
        }
      ],
      "created_at": "2026-04-22T15:05:10.974+00:00",
      "username": "rubinaldo",
      "nome": "Rubinaldo Medeiros",
      "verified": false,
      "phone": "84999197655",
      "avg_rating": null,
      "ratings_count": 0,
      "finished_trades_count": 492
    }
  ],
  "total": 24,
  "hasMore": false
}
```

`POST /offers`

Cria uma oferta.

Body:

```json
{
  "tipo": "compra",
  "programa": "8d465b8a-1234-4f00-9abc-000000000001",
  "milhas": 100000,
  "cpfs": 1,
  "preco_por_1k": 22.5
}
```

Campos obrigatórios:

| Campo | Tipo |
|---|---|
| `tipo` | `compra` ou `venda` |
| `programa` | UUID do programa |
| `milhas` | Inteiro positivo |
| `cpfs` | Inteiro positivo |
| `preco_por_1k` | Number múltiplo de `0.10` |

`PATCH /offers/{id}`

Edita uma oferta própria. Envie apenas os campos a alterar.

```json
{
  "milhas": 120000,
  "preco_por_1k": 23.0
}
```

`PATCH /offers/{id}/cancel`

Cancela uma oferta própria. Não envie body.

`POST /offers/{id}/trade`

Inicia negociação sobre uma oferta de outro usuário.

Body opcional:

```json
{
  "milhas": 50000
}
```

Quando `milhas` for omitido, negocia o lote inteiro.

Resposta esperada:

```json
{
  "offer": { "...": "oferta atualizada" },
  "trade": {
    "id": "trade-uuid",
    "buy_offer_id": "...",
    "sell_offer_id": "...",
    "programa": "Smiles",
    "milhas": 50000,
    "cpfs": 2,
    "preco_por_1k_executado": 25.0,
    "status": "negociando",
    "created_at": "2026-05-11T14:00:00.000Z",
    "expires_at": "2026-05-11T16:00:00.000Z",
    "buyer_username": "joao123",
    "seller_username": "maria456"
  }
}
```

### Trades

`GET /trades`

Lista negociações em que o usuário autenticado participa como comprador ou vendedor.

Filtros:

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `id` | uuid | Retorna uma trade específica |
| `mine` | boolean | Recomendado `true` para API Key |
| `status` | string | `pendente`, `aceita`, `finalizada`, `cancelada`, `expirada`, `negociando` |
| `statuses` | csv | Múltiplos status |
| `programa` / `programas` | string | Filtro por programa |
| `cpfs`, `min_cpfs`, `max_cpfs` | number | Filtros de CPFs |
| `min_milhas`, `max_milhas` | number | Filtros de milhas |
| `min_preco`, `max_preco` | number | Preço executado |
| `usernames`, `username` | string | Filtro por usuário |
| `sort` | string | `recent`, `price_asc`, `price_desc`, `milhas_desc`, `expiring` |
| `offset`, `page_size` | number | Paginação |

Resposta esperada:

```json
{
  "items": [
    {
      "id": "c0b4f9d4-eda6-4fae-9305-8ec721fecf18",
      "buy_offer_id": "b65652e7-6500-40c9-87ab-35b192f54706",
      "sell_offer_id": "9946a291-8a55-4118-9ecf-da320fe63f5a",
      "programa": "Smiles",
      "milhas": 45000,
      "cpfs": 1,
      "preco_por_1k_executado": 15.9,
      "status": "finalizada",
      "buyer_id": "c9ecf23d-ef1a-4b7e-ab0a-6b37ccae2595",
      "seller_id": "2c05f039-8a40-4c93-afc1-4e7759cd6b07",
      "buyer_accepted": true,
      "seller_accepted": true,
      "expires_at": "2026-04-19T22:57:37.969+00:00",
      "history": [
        {
          "status": "negociando",
          "timestamp": "2026-04-19T21:57:37.969Z"
        },
        {
          "status": "finalizada",
          "timestamp": "2026-04-19T22:40:03.051Z"
        }
      ],
      "created_at": "2026-04-19T21:57:37.969+00:00",
      "buyer_username": "agil.capital",
      "buyer_nome": "Agil Capital",
      "buyer_verified": false,
      "buyer_phone": "5595981021111",
      "buyer_email": "grupoagilcapital@gmail.com",
      "buyer_finished_trades_count": 588,
      "seller_username": "leodantasrr",
      "seller_nome": "Leonardo Dias",
      "seller_verified": false,
      "seller_phone": "5595981021111",
      "seller_email": "leodantasrr@gmail.com",
      "seller_finished_trades_count": 0
    }
  ],
  "total": 16,
  "hasMore": false
}
```

`PATCH /trades/{id}/accept`

Aceita uma trade. Não envie body. Quando comprador e vendedor aceitam, a trade passa para `finalizada`.

`PATCH /trades/{id}/cancel`

Cancela uma trade. Não envie body.

## Exemplos

### Buscar Preço Atual E Médio Do Smiles

1. Chame `GET /programs`.
2. Encontre o programa com `nome = "Smiles"`.
3. Chame `GET /programs/{id}/ticker?period=1M`.
4. Use o último item de `points`, ordenado por `ts`, como preço atual.
5. Calcule a média VWAP: `sum(price_per_1k * volume) / sum(volume)`.

### Listar Todas As Ofertas Ativas

1. Chame `GET /offers?page_size=100&offset=0`.
2. Acumule `items`.
3. Enquanto `hasMore=true`, incremente `offset` em 100.
4. Retorne os campos relevantes: `id`, `tipo`, `programa`, `milhas`, `cpfs`, `preco_por_1k`, `status`, `username`, `verified`.

### Listar Trades Finalizadas Do Usuário

1. Chame `GET /trades?mine=true&status=finalizada&page_size=100&offset=0`.
2. Continue paginando até `hasMore=false`.
3. Ordene por `created_at` ou pelo timestamp de `history` conforme a pergunta do usuário.

## Erros Comuns

| HTTP | Code | Quando ocorre |
|---|---|---|
| 400 | `INVALID_PERIOD` | `period` inválido em `/programs/{id}/ticker` |
| 401 | | `X-API-Key` ausente ou inválida |
| 403 | `FORBIDDEN_SCOPE` | Rota fora do escopo da API Key |
| 403 | `PLAN_LIMIT_OFFERS` | Limite de ofertas ativas atingido |
| 403 | `PLAN_LIMIT_TRADES` | Limite de trades ativas atingido |
| 404 | | Recurso inexistente ou fora do escopo |
| 409 | `OFFER_INACTIVE` | Oferta alvo não está `ativa` |
| 409 | `SELF_TRADE` | Tentativa de negociar a própria oferta |
| 409 | `TRADE_ALREADY_EXISTS` | Já existe trade pendente para essa oferta |
| 409 | `TRADE_EXPIRED` | Trade expirou |
| 422 | | Body inválido ou campos obrigatórios ausentes |
| 500 | | Erro interno |

## Escopo Da API Key

| Endpoint | API Key |
|---|:---:|
| `GET /programs` | sim |
| `GET /programs/{id}` | sim |
| `GET /programs/{id}/ticker` | sim |
| `GET /offers` | sim |
| `POST /offers` | sim |
| `PATCH /offers/{id}` | sim |
| `PATCH /offers/{id}/cancel` | sim |
| `POST /offers/{id}/trade` | sim |
| `GET /trades` | sim |
| `PATCH /trades/{id}/accept` | sim |
| `PATCH /trades/{id}/cancel` | sim |
| Perfil, avaliações, admin, uploads, assinatura, gerenciamento de API Key | não, requer JWT |

Cada uso bem-sucedido atualiza o `last_used_at` da chave, visível na página de Perfil.
