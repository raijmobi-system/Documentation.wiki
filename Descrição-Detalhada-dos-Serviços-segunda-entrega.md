

# Descrição Detalhada dos Serviços


## Visão Geral da Autenticação

Todos os endpoints (exceto login, registro, Google login e reset de senha) exigem um token JWT no cabeçalho `Authorization: Bearer <token>`.  
O token é obtido via **User Service** (`/api/login/`) e deve ser renovado com `/api/token/refresh/`.  
O **Kong API Gateway** também aplica políticas de rate‑limiting e validação adicional.

---

## 1. User Service

**Descrição:**  
Gerencia cadastro, autenticação, perfis de usuários (motorista/passageiro), redefinição de senha e integração com Google OAuth. Publica eventos de criação/atualização de usuário no Kafka (`user-events`) para sincronização com outros serviços.

---

### 1.1 Registro de Usuário

`POST /api/register/`  
**Permissão:** Público
**Origem**: Usuario
**Formato**: JSON

**Entrada:**

```json
{
  "email": "joao@email.com",
  "nome": "João Silva",
  "password": "senhaSegura123",
  "cpf": "123.456.789-00",
  "telefone": "+5511999999999",
  "tipo_usuario": "Motorista",   // ou "Passageiro"
  "foto": null                   // opcional (multipart/form-data)
}
```

**Saída (201 Created):**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "joao@email.com",
  "nome": "João Silva"
}
```

**Erros comuns:**  
- `400` – validação de CPF, email já existente, campos obrigatórios  
- `500` – erro interno

---

### 1.2 Login

`POST /api/login/`  
**Permissão:** Público  
**Origem**: Usuario
**Formato**: JSON

**Entrada:**

```json
{
  "email": "joao@email.com",
  "password": "senhaSegura123"
}
```

**Saída (200 OK):**

```json
{
  "access": "eyJhbGciOiJIUzI1NiIs...",
  "refresh": "eyJhbGciOiJIUzI1NiIs..."
}
```

---

### 1.3 Logout

`POST /api/logout/`  
**Permissão:** Autenticado
**Origem**: Usuario
**Formato**: JSON

**Entrada:**

```json
{
  "refresh": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Saída (205 Reset Content):**

```json
{
  "detail": "Logout realizado com sucesso."
}
```

---

### 1.4 Refresh Token

`POST /api/token/refresh/`  
**Permissão:** Público
**Origem**: Usuario
**Formato**: JSON

**Entrada:**

```json
{
  "refresh": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Saída (200 OK):**

```json
{
  "access": "eyJhbGciOiJIUzI1NiIs...",
  "refresh": "eyJhbGciOiJIUzI1NiIs..."   // se ROTATE_REFRESH_TOKENS = True
}
```

---

### 1.5 Perfil do Usuário

`GET /api/profile/` – obter perfil  
`PATCH /api/profile/` – atualizar perfil (parcial)  
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: PATCH – JSON

**Entrada**

```json
{
  "telefone": "+5511988888888",
  "foto": "base64_ou_multipart"   // opcional
}
```

**Saída (200 OK)**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "nome": "João Silva",
  "email": "joao@email.com",
  "cpf": "123.456.789-00",
  "telefone": "+5511988888888",
  "tipo_usuario": "Motorista",
  "is_motorista": true,
  "foto": "/media/fotos_perfil/joao.jpg"   // ou null
}
```

---

### 1.6 Login com Google

`POST /api/auth/google/`  
**Permissão:** Público
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "token": "token_oauth_google"
}
```

**Saída (200 OK):**

```json
{
  "access": "eyJhbGciOiJIUzI1NiIs...",
  "refresh": "eyJhbGciOiJIUzI1NiIs..."
}
```

---

### 1.7 Solicitar Redefinição de Senha

`POST /api/reset-password`  
**Permissão:** Público
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "email": "joao@email.com"
}
```

**Saída (201 Created):**

```json
{
  "detail": "Solicitação de redefinição de senha enviada."
}
```

---

### 1.8 Verificar Token de Redefinição

`GET /api/reset-password?token=<token>`  
**Permissão:** Público
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada (query param):** `token` (obrigatório)  
**Saída (200 OK) – token válido:**

```json
{
  "message": "Token válido. Prossiga para a alteração de senha."
}
```

**Erros:** `400` (token inválido/expirado) ou `404` (não encontrado).

---

### 1.9 Redefinir Senha

`POST /api/reset-password?token=<token>`  
**Permissão:** Público
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "nova_senha": "novaSenha123"
}
```

**Saída (200 OK):**

```json
{
  "success": "Senha alterada com sucesso!"
}
```

---

## 2. Ride Service

**Descrição:**  
Gerencia caronas, veículos, reservas e avaliações. Integra com IA (Ollama) para recomendações e filtros inteligentes. Publica eventos no Kafka (`ride-events`) para criar salas de chat automaticamente.

**Nota:** Todos os identificadores (`id`) são UUIDs (string no formato `550e8400-e29b-41d4-a716-446655440000`).

---

### 2.1 Caronas (Rides)

#### 2.1.1 Listar Caronas

`GET /api/ride/rides/`  
**Permissão:** Autenticado  
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Saída (200 OK):**

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "vehicle": "660e8400-e29b-41d4-a716-446655440001",
    "origin": "Terminal Central",
    "destination": "Aeroporto",
    "start_time": "2026-06-25T10:00:00Z",
    "expected_arrival": "2026-06-25T11:00:00Z",
    "available_seats": 3,
    "status": "pendente",
    "price": "45.00"
  }
]
```

#### 2.1.2 Criar Carona

`POST /api/ride/rides/`  
**Permissão:** Motorista autenticado
**Origem**: Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "vehicle": "660e8400-e29b-41d4-a716-446655440001",
  "origin": "Terminal Central",
  "destination": "Aeroporto",
  "start_time": "2026-06-25T10:00:00Z",
  "expected_arrival": "2026-06-25T11:00:00Z",
  "available_seats": 3,
  "status": "pendente",
  "price": "45.00"
}
```

**Saída (201 Created):** mesmo objeto da listagem, com `id` preenchido.

#### 2.1.3 Detalhe de Carona

`GET /api/ride/rides/{id}/`  
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto da carona (mesmo formato da listagem).

#### 2.1.4 Atualizar Carona

`PATCH /api/ride/rides/{id}/`  
**Permissão:** Motorista dono da carona

**Entrada (parcial):**

```json
{
  "status": "confirmada",
  "available_seats": 2
}
```

**Saída (200 OK):** objeto da carona atualizado.

#### 2.1.5 Deletar Carona

`DELETE /api/ride/rides/{id}/`  
**Permissão:** Motorista dono
**Origem**: Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content` (sem corpo).

---
## 2.1.6 Filtros Disponíveis (Sem IA) – Listagem de Caronas

O endpoint `GET /api/ride/rides/` suporta um conjunto rico de filtros via **query parameters**, permitindo refinar a listagem de caronas sem a necessidade de IA. Esses filtros são aplicados automaticamente pelo `RideFilter` e complementam as opções de busca e ordenação.

---
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

### Parâmetros de Filtro

A tabela abaixo lista todos os parâmetros aceitos, seus tipos, operadores de comparação e exemplos.

| Parâmetro              | Tipo            | Operador (lookup) | Descrição                                                                 | Exemplo de uso                          |
|------------------------|-----------------|-------------------|---------------------------------------------------------------------------|------------------------------------------|
| `origin`               | string          | `icontains`       | Busca no campo `origin` (cidade, estado ou descrição).                    | `?origin=Centro`                         |
| `destination`          | string          | `icontains`       | Busca no campo `destination` (cidade, estado ou descrição).               | `?destination=Aeroporto`                 |
| `origin_city`          | string          | `icontains`       | Filtra especificamente pelo campo `origin__city`.                         | `?origin_city=São Paulo`                 |
| `destination_city`     | string          | `icontains`       | Filtra especificamente pelo campo `destination__city`.                    | `?destination_city=Campinas`             |
| `origin_state`         | string          | `iexact`          | Filtra pelo estado (UF) de origem (exato, insensível a maiúsculas).       | `?origin_state=SP`                       |
| `destination_state`    | string          | `iexact`          | Filtra pelo estado (UF) de destino (exato, insensível).                   | `?destination_state=RJ`                  |
| `status`               | string (choice) | `exact`           | Filtra pelo status da carona (pendente, confirmada, etc.).                | `?status=pendente`                       |
| `driver`               | UUID            | `exact`           | Filtra caronas de um motorista específico (pelo ID do usuário).           | `?driver=550e8400-...`                   |
| `price_min`            | decimal         | `gte`             | Preço mínimo (inclusive).                                                 | `?price_min=10.00`                       |
| `price_max`            | decimal         | `lte`             | Preço máximo (inclusive).                                                 | `?price_max=50.00`                       |
| `available_seats_min`  | integer         | `gte`             | Vagas disponíveis mínimas (inclusive).                                    | `?available_seats_min=2`                 |
| `available_seats_max`  | integer         | `lte`             | Vagas disponíveis máximas (inclusive).                                    | `?available_seats_max=4`                 |
| `start_time_after`     | datetime (ISO)  | `gte`             | Caronas com horário de saída **após** esta data/hora.                     | `?start_time_after=2026-07-10T08:00:00Z` |
| `start_time_before`    | datetime (ISO)  | `lte`             | Caronas com horário de saída **antes** desta data/hora.                   | `?start_time_before=2026-07-10T12:00:00Z` |
| `vehicle_type`         | string (choice) | `exact`           | Tipo de veículo (`carro` ou `moto`).                                      | `?vehicle_type=carro`                    |
| `vehicle_model`        | string          | `icontains`       | Modelo do veículo (busca parcial, insensível a maiúsculas).               | `?vehicle_model=Corolla`                 |
| `vehicle_seats_min`    | integer         | `gte`             | Número mínimo de assentos do veículo.                                     | `?vehicle_seats_min=4`                   |



---

### Filtros de Pesquisa e Ordenação

Além dos filtros acima, o endpoint também suporta:

- **Busca textual** (`?search=`):  
  Pesquisa nos campos `origin`, `destination` e `vehicle__model` (via `SearchFilter`).  
  Exemplo: `?search=Terminal` retorna caronas cuja origem, destino ou modelo do veículo contenham a palavra "Terminal".

- **Ordenação** (`?ordering=`):  
  Permite ordenar por `price`, `start_time` ou `available_seats`. Para ordem decrescente, prefixe com `-`.  
  Exemplos:  
  - `?ordering=price` (menor preço primeiro)  
  - `?ordering=-start_time` (mais recentes primeiro)  
  - `?ordering=start_time,price` (ordenação múltipla)

---

### Exemplos de Uso Combinado

1. **Caronas de São Paulo para Campinas, a partir de R$ 20, com pelo menos 2 vagas, apenas carros:**

```
GET /api/ride/rides/?origin_state=SP&destination_city=Campinas&price_min=20&available_seats_min=2&vehicle_type=carro
```

2. **Caronas que saem após 10/07/2026, status confirmada, ordenadas por preço crescente:**

```
GET /api/ride/rides/?status=confirmada&start_time_after=2026-07-10T00:00:00Z&ordering=price
```

3. **Busca por "Aeroporto" na origem ou destino, e que tenham até 30 reais:**

```
GET /api/ride/rides/?search=Aeroporto&price_max=30
```



---

### Observações Finais

- Todos os filtros são opcionais e podem ser combinados livremente.
- Os filtros com IA (`ai-filter`) descritos na seção 2.3 **não substituem** estes parâmetros; eles geram automaticamente uma combinação de filtros a partir de linguagem natural, mas o resultado final é aplicado sobre o mesmo conjunto de filtros listados acima.


### 2.2 Recomendações com IA

`GET /api/ride/rides/ai-recommendations/?user_id={uuid}&top_n=5`  
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada (query params):** `user_id` (obrigatório), `top_n` (opcional, padrão 5).  
**Saída (200 OK):** array de caronas com campo extra `ai_reason`:

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "origin": "Terminal Central",
    "destination": "Aeroporto",
    "price": "45.00",
    "ai_reason": "Rota similar ao seu histórico e motorista bem avaliado."
  }
]
```

---

### 2.3 Filtro Inteligente com IA

`POST /api/ride/rides/ai-filter/`  
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "text": "Terminal Central para Shopping até 40 reais"
}
```

**Saída (200 OK):**

```json
{
  "filters_applied": {
    "origin": "Terminal Central",
    "destination": "Shopping",
    "price_max": 40
  },
  "count": 3,
  "results": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "origin": "Terminal Central",
      "destination": "Shopping",
      "price": "35.00"
    }
  ]
}
```

---

### 2.4 Veículos

#### 2.4.1 Listar Veículos

`GET /api/ride/vehicles/`  
**Permissão:** Autenticado  
**Origem**:Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):**

```json
[
  {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "user": "550e8400-e29b-41d4-a716-446655440000",
    "model": "Toyota Corolla",
    "type_vehicle": "carro",
    "color": "prata",
    "plate": "ABC-1234",
    "seats": 5
  }
]
```

#### 2.4.2 Criar Veículo

`POST /api/ride/vehicles/`  
**Permissão:** Motorista autenticado
**Origem**:Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "user": "550e8400-e29b-41d4-a716-446655440000",
  "model": "Toyota Corolla",
  "type_vehicle": "carro",
  "color": "prata",
  "plate": "ABC-1234",
  "seats": 5
}
```

**Saída (201 Created):** mesmo objeto do veículo com `id` preenchido.

#### 2.4.3 Detalhe de Veículo

`GET /api/ride/vehicles/{id}/`  
**Permissão:** Autenticado  
**Origem**: Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto do veículo.

#### 2.4.4 Atualizar Veículo

`PATCH /api/ride/vehicles/{id}/`  
**Permissão:** Motorista dono
**Origem**: Motorista
**Formato**: JSON

**Entrada (parcial):**

```json
{
  "color": "azul"
}
```

**Saída (200 OK):** objeto do veículo atualizado.

#### 2.4.5 Deletar Veículo

`DELETE /api/ride/vehicles/{id}/`  
**Permissão:** Motorista dono
**Origem**: Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---

### 2.5 Reservas

#### 2.5.1 Listar Reservas

`GET /api/ride/reservations/`  
**Permissão:** Autenticado 
**Origem**: Motorista
**Formato**: JSON 

**Entrada:** nenhum corpo (pode ter filtros por query, mas não documentado).  
**Saída (200 OK):**

```json
[
  {
    "id": "770e8400-e29b-41d4-a716-446655440002",
    "ride": "550e8400-e29b-41d4-a716-446655440000",
    "passenger": "880e8400-e29b-41d4-a716-446655440003",
    "requested_seats": 2,
    "status": "pendente"
  }
]
```

#### 2.5.2 Criar Reserva

`POST /api/ride/reservations/`  
**Permissão:** Passageiro autenticado
**Origem**: Passageiro
**Formato**: JSON

**Entrada:**

```json
{
  "ride": "550e8400-e29b-41d4-a716-446655440000",
  "passenger": "880e8400-e29b-41d4-a716-446655440003",
  "requested_seats": 2,
  "status": "pendente"
}
```

**Saída (201 Created):** objeto da reserva com `id`.

#### 2.5.3 Detalhe de Reserva

`GET /api/ride/reservations/{id}/`  
**Permissão:** Autenticado  
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto da reserva.

#### 2.5.4 Atualizar Reserva (status)

`PATCH /api/ride/reservations/{id}/`  
**Permissão:** Motorista/passageiro conforme regra
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada (parcial):**

```json
{
  "status": "confirmada"
}
```

**Saída (200 OK):** objeto da reserva atualizado.

#### 2.5.5 Deletar (Cancelar) Reserva

`DELETE /api/ride/reservations/{id}/`  
**Permissão:** Passageiro ou motorista
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---

### 2.6 Avaliações

#### 2.6.1 Listar Avaliações

`GET /api/ride/ratings/`  
**Permissão:** Autenticado  
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):**

```json
[
  {
    "id": "990e8400-e29b-41d4-a716-446655440004",
    "reservation": "770e8400-e29b-41d4-a716-446655440002",
    "evaluator": "880e8400-e29b-41d4-a716-446655440003",
    "evaluator_name": "João",
    "evaluated": "550e8400-e29b-41d4-a716-446655440000",
    "evaluated_name": "Maria",
    "score": 5
  }
]
```

#### 2.6.2 Criar Avaliação

`POST /api/ride/ratings/`  
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "reservation": "770e8400-e29b-41d4-a716-446655440002",
  "evaluator": "880e8400-e29b-41d4-a716-446655440003",
  "evaluated": "550e8400-e29b-41d4-a716-446655440000",
  "score": 5
}
```

**Saída (201 Created):** objeto da avaliação.

#### 2.6.3 Detalhe de Avaliação

`GET /api/ride/ratings/{id}/`  
**Permissão:** Autenticado  
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto da avaliação.


#### 2.6.4 Deletar Avaliação

`DELETE /api/ride/ratings/{id}/`  
**Permissão:** Passageiro ou Motorista  
**Origem**: Passageiro/Motorista

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---

### 2.7 Usuários Locais (sincronizados via Kafka)

#### 2.7.1 Listar Usuários Locais

`GET /api/ride/users/`  
**Permissão:** Autenticado  
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):**

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "João Silva",
    "is_driver": true,
    "average_rating": "4.5",
    "warning_count": 0,
    "suspension_until": null,
    "is_suspended": false
  }
]
```


#### 2.7.2 Detalhe de Usuário Local

`GET /api/ride/users/{id}/`  
**Permissão:** Autenticado  
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto do usuário.

#### 2.7.3 Atualizar Usuário Local

`PATCH /api/ride/users/{id}/`  
**Permissão:** Administrador

**Entrada (parcial):**

```json
{
  "name": "João da Silva"
}
```

**Saída (200 OK):** objeto atualizado.

#### 2.7.4 Deletar Usuário Local

`DELETE /api/ride/users/{id}/`  
**Permissão:** Administrador  
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---


### 2.8 Pagamentos e Devoluções

**Descrição:**  
Gerencia o fluxo de pagamento das reservas utilizando **Stripe** como provedor. Os passageiros podem pagar pelas vagas solicitadas, e o sistema oferece reembolso automático em caso de cancelamento.

---

#### 2.8.1 Criar Payment Intent

`POST /api/ride/payment/create-sheet/`  
**Permissão:** Autenticado (passageiro)
**Origem**: Passageiro
**Formato**: JSON

**Entrada (JSON):**

```json
{
  "reservation_id": "770e8400-e29b-41d4-a716-446655440002"
}
```

**Saída (200 OK):**

```json
{
  "paymentIntent": "pi_...",
  "ephemeralKey": "ek_...",
  "customer": "cus_...",
  "publishableKey": "pk_test_..."
}
```

Esses parâmetros devem ser utilizados no frontend com o **Stripe PaymentSheet** para finalizar o pagamento.

---

#### 2.8.2 Fluxo de Pagamento

1. O passageiro cria uma reserva (status `pendente`).
2. O passageiro solicita os parâmetros de pagamento via endpoint `/create-sheet/`.
3. O frontend utiliza o **Stripe PaymentSheet** para capturar os dados de pagamento e confirmar o intent.
4. Após a confirmação bem‑sucedida, o frontend **deve atualizar o status da reserva para `confirmada`** (via `PATCH /api/ride/reservations/{id}/` com `{"status": "confirmada"}`).  


---

#### 2.8.3 Devolução (Reembolso)

O reembolso é acionado **automaticamente** nos seguintes cenários:

- **Cancelamento de uma carona (`Ride`)**: quando uma carona com reservas confirmadas é cancelada (status alterado para `cancelada`), todas as reservas confirmadas associadas têm seu `stripe_payment_intent_id` utilizado para solicitar o reembolso via Stripe.
- **Cancelamento de uma reserva confirmada**: se o passageiro ou motorista cancelar uma reserva que já estava `confirmada`, o reembolso também é solicitado.

O sistema utiliza o método `StripePaymentService.refund_payment(payment_intent_id)` para realizar o estorno. O `payment_intent_id` é **armazenado na reserva** no momento da criação do PaymentIntent (campo a ser adicionado ao modelo `Reservation`).


---


## 3. Chat Service

**Descrição:**  
Gerencia salas de chat associadas a caronas (identificadas por `carona_id`, que é o UUID da carona). Oferece endpoints REST para histórico e envio de mensagens, além de WebSocket para tempo real. As salas são criadas automaticamente quando a carona é confirmada (via Kafka) ou manualmente via endpoint.

---

### 3.1 Criar Sala de Chat

`POST /api/chat/rooms/`  
**Permissão:** Autenticado (motorista ou passageiro)
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "carona_id": "550e8400-e29b-41d4-a716-446655440000",
  "driver_id": "550e8400-e29b-41d4-a716-446655440000",
  "passenger_ids": ["880e8400-e29b-41d4-a716-446655440003", "aa0e8400-e29b-41d4-a716-446655440005"]
}
```

**Saída (201 Created):**

```json
{
  "id": "bb0e8400-e29b-41d4-a716-446655440006",
  "carona_id": "550e8400-e29b-41d4-a716-446655440000",
  "ativo": true,
  "criado_em": "2026-06-25T10:00:00Z"
}
```

---

### 3.2 Obter Detalhe da Sala

`GET /api/chat/rooms/{carona_id}/`  
**Permissão:** Autenticado (participante da carona)
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto da sala (igual ao criado).

---

### 3.3 Listar Mensagens

`GET /api/chat/rooms/{carona_id}/messages/`  
**Permissão:** Autenticado (participante)
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):**

```json
[
  {
    "id": "cc0e8400-e29b-41d4-a716-446655440007",
    "usuario_id": "550e8400-e29b-41d4-a716-446655440000",
    "usuario_nome": "João Silva",
    "conteudo": "Olá, estou chegando!",
    "data_envio": "2026-06-25T10:05:00Z"
  }
]
```

---

### 3.4 Enviar Mensagem (REST)

`POST /api/chat/rooms/{carona_id}/messages/`  
**Permissão:** Autenticado (participante)
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:**

```json
{
  "usuario_id": "550e8400-e29b-41d4-a716-446655440000",
  "conteudo": "Olá, estou chegando!"
}
```

**Saída (201 Created):** mesmo objeto da mensagem (com `id` e `data_envio`).

---

### 3.5 WebSocket – Chat em Tempo Real

`ws://<host>/ws/chat/{carona_id}/`  
**Permissão:** Passageiro/Motorista.  
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Enviar (cliente → servidor):**

```json
{
  "message": "Olá, tudo bem?"
}
```

**Receber (servidor → cliente):**

```json
{
  "message": "Olá, tudo bem?",
  "usuario_id": "550e8400-e29b-41d4-a716-446655440000",
  "is_me": true/false,
  "data_envio": "2026-06-25T10:06:00Z"
}
```

**Códigos de fechamento:**  
- `403` – não autorizado (permissão negada)

---

## 4. Notification Service

**Descrição:**  
Gerencia notificações dos usuários. As notificações são criadas internamente por consumidores Kafka que escutam tópicos de outros serviços (`ride_notifications`, `chat_notifications`, `user_notifications`, `user-events`). Os endpoints REST permitem listar e marcar como lidas.

---

### 4.1 Listar Notificações

`GET /api/notifications/`  
**Permissão:** Autenticado
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** nenhum corpo.  
**Saída (200 OK):**

```json
[
  {
    "id": 1,
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "message": "Nova mensagem de João no chat da carona X",
    "service_origin": "chat",
    "read": false,
    "created_at": "2026-06-25T10:10:00Z"
  }
]
```

---

### 4.2 Marcar Notificação como Lida

`PATCH /api/notifications/{id}/read/`  
**Permissão:** Autenticado (dono da notificação)
**Origem**: Passageiro/Motorista
**Formato**: JSON

**Entrada:** (sem corpo)  
**Saída (200 OK):**

```json
{
  "id": 1,
  "user_id": "550e8400-e29b-41d4-a716-446655440000",
  "message": "Nova mensagem de João no chat da carona X",
  "service_origin": "chat",
  "read": true,
  "created_at": "2026-06-25T10:10:00Z"
}
```

---

## 5. Kong API Gateway

**Descrição:**  
Gateway de API baseado no Kong, responsável por rotear todas as requisições externas para os microsserviços internos. Ele atua como um ponto único de entrada, fornecendo funcionalidades de autenticação, rate limiting, logging, transformação de requisições/respostas e cache.

**Entrada (Input):**
- Requisições HTTP/HTTPS externas para endpoints específicos (ex: `/api/ride/rides`, `/api/users`, `/api/chat`).
- Headers de autenticação (JWT) para validação de acesso.
- Corpo da requisição em JSON ou Form-Data.
- Parâmetros de query string para filtros e paginação.

**Saída (Output):**
- Encaminhamento da requisição para o microsserviço de destino.
- Aplicação de plugins (ex: autenticação JWT, rate limiting) antes ou depois do roteamento.
- Resposta do microsserviço de volta ao cliente, com possíveis transformações (headers, corpo).

**Formato de Saída:**
- A saída final para o cliente é a resposta do microsserviço, geralmente em `application/json`.

**Exemplo de Configuração (Rota):**

```yaml
- name: rides-service
  uris:
    - /api/ride
  upstream_url: http://ride-service:8080
  plugins:
    - name: jwt
      config:
        secret_is_base64: false
    - name: rate-limiting
      config:
        minute: 100
        hour: 1000
```

**Roteamento típico:**

| Prefixo            | Serviço de Destino         |
|--------------------|----------------------------|
| `/api/register/`, `/api/login/`, `/api/profile/`, etc. | User Service |
| `/api/ride/`       | Ride Service               |
| `/api/chat/`       | Chat Service               |
| `/api/notifications/` | Notification Service  |
| `/ws/chat/`        | Chat Service (WebSocket)   |

**Plugins aplicados:**  
- `jwt` – validação de tokens  
- `rate-limiting` – limites por minuto/hora  
- `cors` – para requisições cross‑origin  
- `request-transformer` – se necessário  

---


## 6. Aplicação Frontend (Next.js)

**Descrição:**  
A aplicação front-end é desenvolvida em **Next.js** e serve como a interface principal para os usuários (passageiros e motoristas). Ela consome as APIs expostas pelo **Kong API Gateway**, gerencia a autenticação, mantém o estado da aplicação e oferece uma experiência interativa, com suporte a WebSocket para chat em tempo real e notificações em tela. **Atualmente, o projeto encontra-se em fase inicial de desenvolvimento**, com as funcionalidades básicas implementadas e outras planejadas para versões futuras.

---

### 6.1 Arquitetura e Padrões (Estado Atual e Planejado)

- **Renderização Híbrida (SSR/SSG/CSR):** O projeto utiliza componentes de servidor e cliente conforme a necessidade. Páginas como a inicial e perfil são renderizadas no cliente (CSR), enquanto futuramente páginas de listagem poderão usar SSR para SEO.
- **Comunicação com Backend:** O frontend consome as APIs diretamente do **Kong API Gateway** por meio de chamadas `fetch` no lado do cliente. **Não há, no momento, uma camada BFF (Backend for Frontend) com Next.js API Routes**; essa camada está planejada para abstrair chamadas a múltiplos microsserviços e agregar dados.
- **Gerenciamento de Estado:** Atualmente, o estado é gerenciado com **React Context API** e hooks nativos (`useState`, `useReducer`). Bibliotecas como React Query ou Zustand **não estão implementadas**; sua adoção será avaliada futuramente para otimizar caching e sincronização.
- **Armazenamento de Tokens:** Os tokens JWT (`access`, `refresh`) são armazenados em **memória** (estado da aplicação) e/ou **localStorage** para persistência entre recarregamentos. O uso de cookies HttpOnly para maior segurança está em estudo para versões futuras.
- **Comunicação em Tempo Real:** A aplicação se conecta ao **Chat Service** via WebSocket (`wss://<host>/ws/chat/{ride_id}/`) para mensagens instantâneas. Um hook customizado gerencia a conexão, reconexão automática e status de digitação.

---

### 6.2 Principais Rotas e Funcionalidades (Estado Atual)


| Rota (URL)          | Página/Funcionalidade                           | Requer Autenticação |
|---------------------|-------------------------------------------------|---------------------|
| `/`                 | Página inicial com busca rápida de caronas      | Não                 |
| `/chat`             | Lista ou entrada para salas de chat             | Sim                 |
| `/history`          | Histórico de viagens do usuário                 | Sim                 |
| `/my_location`      | Visualização e atualização de localização       | Sim                 |
| `/profile`          | Perfil do usuário (visualização/edição básica)  | Sim                 |

**Rotas planejadas (em desenvolvimento ou futuras):**  
`/login`, `/register`, `/reset-password`, `/dashboard`, `/rides`, `/rides/[id]`, `/rides/create`, `/profile/vehicles`, `/reservations`, `/notifications`, `/admin/audit-logs`. Essas funcionalidades ainda não estão disponíveis na versão atual.

---

### 6.3 API Routes Internas (Backend for Frontend – Planejado)

Atualmente, **não existem API Routes** no Next.js atuando como proxy. O frontend chama diretamente o Kong Gateway para todos os endpoints. Futuramente, a camada BFF poderá ser implementada para:

- Centralizar chamadas a múltiplos serviços (ex: agregar dados do User Service e Ride Service).
- Adicionar camadas de segurança, transformação de dados e tratamento de erros.
- Gerenciar renovação de tokens e cookies de forma mais segura.

---

### 6.4 Fluxo de Autenticação e Sessão (Atual)

1. **Login:** O usuário submete credenciais para o endpoint do Kong (`/api/login/`). O frontend recebe os tokens (`access`, `refresh`) e os armazena em `localStorage` ou em estado global.
2. **Requisições Autenticadas:** O token de acesso é incluído no cabeçalho `Authorization: Bearer <token>` em todas as chamadas à API.
3. **Renovação de Token:** Quando o token expira (resposta 401), o frontend tenta renová-lo usando o refresh token via `/api/token/refresh/`. Em caso de falha, o usuário é redirecionado para a tela de login.
4. **Middleware de Proteção:** Rotas sensíveis são protegidas por um middleware que verifica a existência do token e redireciona para `/login` se ausente.

---

### 6.5 Componentes e Hooks (Implementados e Planejados)

O projeto organiza seus componentes e hooks customizados nas pastas `components/` e `services/`. Exemplos incluem:

- Hooks para autenticação (`useAuth`), chamadas à API, gerenciamento de WebSocket e notificações (ainda em desenvolvimento).
- Componentes reutilizáveis para formulários, listagens, chat, etc.



---

### 6.6 Integração com WebSocket (Chat em Tempo Real)

1. **Conexão:** O frontend estabelece conexão WebSocket com `wss://<domain>/ws/chat/{ride_id}/?usuario_id={uuid}` (o parâmetro identifica o usuário; o JWT é validado pelo Kong/Gateway).
2. **Histórico:** Após conectar, é feita uma requisição REST para obter as últimas mensagens via `/api/chat/rooms/{carona_id}/messages/`.
3. **Reconexão:** O hook de chat implementa retry com backoff exponencial para manter a conexão ativa.

---

### 6.7 PWA 

Tornar a aplicação um PWA, permitindo instalação no dispositivo, funcionamento offline parcial e notificações push nativas. Essa configuração será implementada em versões posteriores.

---

### 6.8 Notificações (Push e em Tela)

- **Notificações em Tela:** O sistema exibe toasts/alertas quando o usuário está com a aplicação aberta (ex: nova mensagem, confirmação de carona).
- **Notificações Push Nativas:** **Não estão implementadas** atualmente, pois dependem de um Service Worker. Essa funcionalidade está no roadmap para quando o PWA for configurado.

---

### 6.9 Tratamento de Erros e Feedback

- **Camada de API:** As chamadas `fetch` são encapsuladas em um cliente HTTP que trata erros de rede, timeout e códigos HTTP (401, 403, 404, 500), exibindo mensagens amigáveis ao usuário.
- **Feedback Visual:** Utiliza-se componentes de toast (ex: `react-hot-toast`) para feedback instantâneo.
- **Modo Offline:** Atualmente, não há suporte a cache offline além do que o navegador oferece nativamente. O planejamento futuro com PWA incluirá estratégias de cache para dados essenciais.

---

### 6.10 Fluxo de Solicitação de Carona (Exemplo – Funcionalidade Planejada)

Embora o fluxo completo ainda não esteja implementado, o comportamento esperado é:

1. Usuário acessa lista de caronas (futura rota `/rides`).
2. Aplica filtros e seleciona uma carona.
3. Clica em "Solicitar Vaga" → chama `POST /api/reservations/`.
4. Em caso de sucesso, é redirecionado para o checkout (pagamento via Stripe) – integração com backend.
5. Após pagamento confirmado, a reserva é atualizada para `confirmada`.
6. O Chat Service cria automaticamente a sala de chat.
7. Usuário acessa `/chat/{ride_id}` para conversar.



---


## 7. Ollama Service

**Descrição:**  
Microsserviço que integra com o Ollama para fornecer capacidades de IA generativa. Utilizado pelo Ride Service para gerar recomendações personalizadas e extrair filtros inteligentes a partir de linguagem natural.

**Entrada (Input):**
- **POST /ollama/generate:** Enviar um prompt para o modelo de IA.
  ```json
  {
    "model": "llama3.2:3b",
    "prompt": "Gere uma mensagem automática para um passageiro informando que estou a 5 minutos de distância.",
    "context": { "driver_name": "João", "eta": 5 }
  }
  ```
- **POST /ollama/chat:** Enviar uma mensagem para um modelo conversacional (com histórico).
  ```json
  {
    "model": "llama3.2:3b",
    "messages": [
      { "role": "system", "content": "Você é um assistente de suporte." },
      { "role": "user", "content": "Meu motorista está demorando." }
    ]
  }
  ```

**Saída (Output):**
- **Resposta Gerada:** Texto gerado pelo modelo de IA.
- **Tokens:** Metadados sobre o consumo de tokens.

**Formato de Saída:**

`POST /ollama/generate` → 200 OK

```json
{
  "response": "Olá! Estou a apenas 5 minutos de distância. Por favor, aguarde.",
  "model": "llama3.2:3b",
  "created_at": "2026-06-23T10:20:00Z"
}
```

`POST /ollama/chat` → 200 OK

```json
{
  "message": {
    "role": "assistant",
    "content": "Entendo sua preocupação. O motorista pode estar enfrentando trânsito. Recomendo aguardar mais alguns minutos."
  },
  "model": "llama3.2:3b",
  "created_at": "2026-06-23T10:21:00Z"
}
```

---

## 8. Grafana Service

**Descrição:**  
Serviço de monitoramento e observabilidade, baseado no Grafana, que consome métricas, logs e traces dos microsserviços (via Prometheus). Fornece dashboards interativos para monitoramento da saúde do sistema e performance.

**Entrada (Input):**
- **Coleta Automática:** Métricas (Prometheus) e Logs (Loki) são enviados pelos microsserviços.
- **Consultas:** Requisições HTTP (GET) para endpoints da API do Grafana (para dashboards embutidos, se necessário).

**Saída (Output):**
- **Dashboards:** Painéis interativos com gráficos, alertas e logs.
- **Alertas:** Notificações enviadas para canais configurados (ex: Slack, e-mail) quando métricas ultrapassam limites.
- **Dados Brutos:** Respostas JSON das consultas às fontes de dados.

**Formato de Saída (API):**

`GET /api/dashboards/uid/rides-dashboard` → 200 OK

```json
{
  "dashboard": {
    "title": "Ride Service Metrics",
    "uid": "rides-dashboard",
    "panels": [
      {
        "id": 1,
        "title": "Total de Caronas",
        "type": "stat",
        "targets": [ { "expr": "rides_total" } ]
      }
    ],
    "tags": ["rides", "microservices"]
  },
  "meta": { "url": "/d/rides-dashboard" }
}