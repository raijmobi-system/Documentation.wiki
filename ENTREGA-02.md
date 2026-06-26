# Descrição Detalhada dos Serviços

---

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

**Entrada (JSON):**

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

**Entrada (GET):** nenhum corpo.  
**Entrada (PATCH – JSON):**

```json
{
  "telefone": "+5511988888888",
  "foto": "base64_ou_multipart"   // opcional
}
```

**Saída (200 OK) – GET/PATCH:**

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

**Entrada (JSON):**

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

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content` (sem corpo).

---

### 2.2 Recomendações com IA

`GET /api/ride/rides/ai-recommendations/?user_id={uuid}&top_n=5`  
**Permissão:** Autenticado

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
**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto do veículo.

#### 2.4.4 Atualizar Veículo

`PATCH /api/ride/vehicles/{id}/`  
**Permissão:** Motorista dono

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

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---

### 2.5 Reservas

#### 2.5.1 Listar Reservas

`GET /api/ride/reservations/`  
**Permissão:** Autenticado  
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
**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto da reserva.

#### 2.5.4 Atualizar Reserva (status)

`PATCH /api/ride/reservations/{id}/`  
**Permissão:** Motorista/passageiro conforme regra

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

**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---

### 2.6 Avaliações

#### 2.6.1 Listar Avaliações

`GET /api/ride/ratings/`  
**Permissão:** Autenticado  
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
**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto da avaliação.

#### 2.6.4 Atualizar Avaliação

`PATCH /api/ride/ratings/{id}/`  
**Permissão:** Apenas se permitido (não implementado na prática)

**Entrada (parcial):**

```json
{
  "score": 4
}
```

**Saída (200 OK):** objeto atualizado.

#### 2.6.5 Deletar Avaliação

`DELETE /api/ride/ratings/{id}/`  
**Permissão:** Administrador ou criador  
**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---

### 2.7 Usuários Locais (sincronizados via Kafka)

#### 2.7.1 Listar Usuários Locais

`GET /api/ride/users/`  
**Permissão:** Autenticado  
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
**Entrada:** nenhum corpo.  
**Saída:** `204 No Content`.

---

## 3. Chat Service

**Descrição:**  
Gerencia salas de chat associadas a caronas (identificadas por `carona_id`, que é o UUID da carona). Oferece endpoints REST para histórico e envio de mensagens, além de WebSocket para tempo real. As salas são criadas automaticamente quando a carona é confirmada (via Kafka) ou manualmente via endpoint.

---

### 3.1 Criar Sala de Chat

`POST /api/chat/rooms/`  
**Permissão:** Autenticado (motorista ou passageiro)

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

**Entrada:** nenhum corpo.  
**Saída (200 OK):** objeto da sala (igual ao criado).

---

### 3.3 Listar Mensagens

`GET /api/chat/rooms/{carona_id}/messages/`  
**Permissão:** Autenticado (participante)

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
**Permissão:** Autenticado via query string `?usuario_id=<uuid>` (o token de autenticação não é validado neste middleware, apenas repassado para identificação).  
**Recomendação:** O Kong deve validar o JWT antes de encaminhar.

**Formato das mensagens (JSON):**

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
**Permissão:** Autenticado (JWT) – retorna apenas as do usuário logado.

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

## 6. Frontend Next.js

**Descrição:**  
Aplicação front-end desenvolvida em Next.js que serve como interface principal para os usuários finais (motoristas e passageiros). Ela consome as APIs expostas pelo Kong API Gateway, fornecendo uma experiência rica e interativa para solicitação de caronas, acompanhamento em tempo real, gestão de perfil e histórico.

**Entrada (Input):**
- Requisições HTTP (GET, POST, PUT, DELETE) para as rotas da aplicação, realizadas pelo navegador do usuário.
- Dados de formulários (ex: login, cadastro, solicitação de carona).
- Parâmetros de URL (ex: `?page=1&limit=10` para listagem de histórico).
- Headers de autenticação (tokens JWT) para requisições autenticadas.
- WebSocket para comunicação em tempo real (ex: chat).

**Saída (Output):**
- Páginas HTML renderizadas (SSR/SSG) ou conteúdo JSON para chamadas de API internas (Next.js API Routes).
- Arquivos estáticos (CSS, JavaScript, imagens).
- Redirecionamentos (3xx) para rotas internas.
- Notificações em tempo real via WebSocket.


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
```

---




# Manual de Ambiente (A editar)



## 1. Propósito do Sistema

A **RaijMobi** é uma plataforma completa de mobilidade urbana que conecta passageiros e motoristas, permitindo a solicitação de corridas, acompanhamento em tempo real, comunicação via chat, notificações push e monitoramento da saúde de todo o ecossistema. A arquitetura é baseada em **microsserviços** orquestrados por um **API Gateway** (Kong), garantindo escalabilidade, segurança e observabilidade.

### Repositórios do Projeto

| Serviço/Componente | Repositório |
|-------------------|-------------|
| Front-end (PWA)   | [RAIJMOBI-PWA](https://github.com/raijmobi-system/RAIJMOBI-PWA) |
| Front-end (Next.js) | [RAIJMOBI-FRONT](https://github.com/raijmobi-system/RAIJMOBI-FRONT) |
| API Gateway (Kong) | [RaijMobi-Kong-Api-Gateway](https://github.com/raijmobi-system/RaijMobi-Kong-Api-Gateway) |
| Ride Service      | [RaijMobi-Ride-Service](https://github.com/raijmobi-system/RaijMobi-Ride-Service) |
| User Service      | [RaijMobi-User-Service](https://github.com/raijmobi-system/RaijMobi-User-Service) |
| Chat Service      | [RaijMobi-Chat-Service](https://github.com/raijmobi-system/RaijMobi-Chat-Service) |
| Notification Service | [RaijMobi-Notifications-Service](https://github.com/raijmobi-system/RaijMobi-Notifications-Service) |
| Ollama Service    | [RaijMobi-Ollama](https://github.com/raijmobi-system/RaijMobi-Ollama) |
| Observabilidade (Grafana) | [Raijimobi-observabilidade-grafana](https://github.com/raijmobi-system/Raijimobi-observabilidade-grafana) |

---

## 2. Detalhes de Tecnologias

### Arquitetura Geral

- **Front-end**: Next.js.
- **API Gateway**: Kong (com plugins de autenticação JWT, rate limiting, logging, CORS).
- **Comunicação**: REST e WebSocket (chat em tempo real e atualização de localização).
- **Autenticação**: JWT (JSON Web Tokens) emitido pelo **User Service**.
- **Observabilidade**: Grafana + Prometheus (métricas) + Loki (logs) + Tempo (tracing distribuído).
- **Mensageria**: Kafka (comunicação assíncrona entre serviços).
- **Loggin**: Django easy-audit.

### Microsserviços e Responsabilidades

| Serviço | Responsabilidades | Tecnologias |
|---------|-------------------|-------------|
| **Ride Service** | Ciclo de vida das corridas, cálculo de tarifas, matching motorista-passageiro, geolocalização. | Django|
| **User Service** | Cadastro, login, perfis de usuário, documentos e veículos, emissão de JWT. | Django, Google Auth |
| **Chat Service** | Mensagens em tempo real durante a corrida, salas por corrida, histórico de mensagens. | Django, Kafka|
| **Notification Service** | Envio de notificações | Django |
| **Ollama Service** | Interface com modelos de IA generativa (Llama3) para respostas automáticas e suporte. | Ollama API |
| **Grafana Service** | Dashboards de monitoramento e alertas (pré-configurados). | Grafana, Prometheus |

### Infraestrutura e Ferramentas de Apoio

- **Containerização**: Docker / Docker Compose
- **Banco de Dados**: PostgreSQL (armazenamento principal)
- **Message Broker**: Kafka
- **CI/CD**: GitHub Actions 
- **Hospedagem/Cloud**: Qualquer provedor com suporte a containers (AWS ECS, GCP Cloud Run, Azure Container Instances, etc.)

---

## 3. Instalação

### Pré-requisitos

- **Docker** e **Docker Compose** (versão 2.0+)
- **Node.js 18+** (para desenvolvimento local do front-end, caso não use containers)
- **Git**
- Portas disponíveis: `3000`, `3001`, `8000`, `8001`, `5432`, `6379`, `15672`, `9090`, `3001` (Grafana).

### Passo a Passo para Ambiente Local

1. **Clone o repositório principal** (ou todos os repositórios, conforme sua organização).  
   Recomenda-se um monorepo com submódulos ou um repositório que agrupe todos os serviços via `docker-compose`. Exemplo:

   ```bash
   git clone https://github.com/raijmobi-system/raijmobi-monorepo.git
   cd raijmobi-monorepo
   ```

2. **Configure as variáveis de ambiente**  
   Copie o arquivo de exemplo e ajuste:

   ```bash
   cp .env.example .env
   ```

   Edite `.env` com os seguintes valores obrigatórios:

   ```ini
   # Segredos e chaves
   JWT_SECRET=your_super_secret_key
   FCM_SERVER_KEY=your_firebase_server_key

   # Banco de dados (Padrão)
   DB_USER=postgres
   DB_PASSWORD=postgres
   DB_NAME=mobilidade
   DB_HOST=postgres
   DB_PORT=5432

   # Redis
   REDIS_HOST=redis
   REDIS_PORT=6379

   # RabbitMQ
   RABBITMQ_HOST=rabbitmq
   RABBITMQ_PORT=5672

   # Ollama
   OLLAMA_BASE_URL=http://ollama:11434

   # Kong
   KONG_DATABASE=postgres
   KONG_PG_HOST=postgres
   KONG_PG_USER=postgres
   KONG_PG_PASSWORD=postgres
   KONG_PG_DATABASE=kong

   # Grafana
   GRAFANA_PORT=3001   # Evita conflito com front-end
   ```

3. **Suba toda a infraestrutura com Docker Compose**

   ```bash
   docker-compose up -d
   ```

4. **Acesse a aplicação e ferramentas**:

   - **Front-end**: http://localhost:3000
   - **Kong Admin API**: http://localhost:8001
   - **Grafana**: http://localhost:3001 (credenciais: `admin`/`admin`)
   - **Prometheus**: http://localhost:9090






## 4. Estrutura de Diretórios (Monorepo)

```plaintext
raijmobi-monorepo/
├── frontend/                      # Aplicação Next.js (web app)
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
├── mobile/                        # PWA (React Native / Next.js PWA) – opcional
├── services/
│   ├── user-service/
│   │   ├── src/
│   │   ├── migrations/
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── ...
│   ├── ride-service/
│   │   ├── src/
│   │   ├── migrations/
│   │   ├── Dockerfile
│   │   └── ...
│   ├── chat-service/
│   │   ├── src/
│   │   ├── Dockerfile
│   │   └── ...
│   ├── notification-service/
│   │   ├── src/
│   │   ├── Dockerfile
│   │   └── ...
│   ├── ollama-service/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   └── Dockerfile
│   └── grafana/                   # Configuração e dashboards provisionados
│       ├── provisioning/
│       └── dashboards/
├── kong/
│   ├── scripts/
│   │   └── configure-kong.sh
│   └── plugins/                   # (se houver plugins customizados)
├── docker-compose.yml
├── .env.example
└── README.md
```

---
# Relatório de Processo de Software 


## 1. Introdução

### 1.1 Objetivo do Documento
Este relatório documenta o processo de software adotado no desenvolvimento do sistema **RaijMobi**, uma plataforma de compartilhamento de caronas que conecta motoristas e passageiros de maneira prática, segura e eficiente. O documento descreve as etapas, metodologias, práticas e experiências da equipe ao longo do desenvolvimento, servindo como registro para futuras iterações e referência para novos membros.

### 1.2 Visão do Sistema
O RaijMobi é uma plataforma de mobilidade colaborativa que permite o gerenciamento de ofertas e solicitações de caronas, promovendo otimização do transporte entre usuários autenticados. O sistema foi projetado para resolver problemas de deslocamento diário, como altos custos de transporte, dificuldade em encontrar caronas confiáveis e ausência de comunicação eficiente entre usuários.

### 1.3 Contexto do Projeto
O projeto foi desenvolvido por uma equipe de **três desenvolvedores** (Pablo Murilo, Alan David e Fabricio Guilherme) como parte da disciplina de Projeto Integrador DSD. O sistema é baseado em uma arquitetura de microsserviços, com foco em escalabilidade e auditoria completa das operações.

---

## 2. Processo de Software Adotado

A equipe adotou um **processo híbrido**, combinando elementos do framework **Scrum** com práticas de **Kanban** e **DevOps**, adaptado à natureza distribuída do sistema e às necessidades do projeto acadêmico.

### 2.1 Metodologia Scrum

O projeto adotou o framework **Scrum** com as seguintes características:

- **Sprints de uma semana**: Ciclos iterativos curtos para entregar incrementos funcionais da plataforma, priorizando funcionalidades de maior valor (obrigatórias, importantes e desejáveis).


### 2.2 Kanban como Método Complementar

Além do Scrum, a equipe utilizou o **Kanban** para organizar, visualizar e gerenciar o fluxo de atividades diárias, oferecendo uma visão contínua e transparente do andamento das tarefas.

#### 2.2.1 Objetivos do Kanban no Projeto

- **Visualizar o trabalho**: Representar todas as atividades (histórias de usuário, tarefas técnicas, correções de bugs) em um quadro compartilhado.
- **Limitar o trabalho em progresso (WIP)**: Evitar sobrecarga da equipe, definindo quantas tarefas podem estar simultaneamente em cada etapa.
- **Gerenciar o fluxo**: Identificar rapidamente tarefas paradas ou com impedimentos, priorizando a conclusão antes de iniciar novas.


---

## 3. Etapas do Processo de Desenvolvimento

### 3.1 Levantamento de Requisitos e Definição da Arquitetura

A primeira etapa envolveu a identificação das funcionalidades principais e a definição da arquitetura do sistema.

#### 3.1.1 Problema Identificado
Muitos usuários enfrentam dificuldades relacionadas ao transporte diário, como:
- Altos custos de deslocamento
- Dificuldade em encontrar transporte compartilhado confiável
- Ausência de comunicação eficiente 
#### 3.1.2 Solução Proposta
O RaijMobi oferece uma plataforma que permite:
- Cadastro seguro de usuários via OAuth
- Publicação e busca de caronas com filtros avançados
- Gerenciamento de solicitações e controle de vagas
- Chat grupal restrito a usuários confirmados
- Histórico completo de viagens
- Mecanismo transversal de auditoria automatizada


---

## Etapas do Processo de Desenvolvimento

1. **Levantamento de Requisitos e Definição da Arquitetura**  
   - **Problema identificado**: altos custos de transporte, dificuldade em encontrar caronas confiáveis e ausência de comunicação eficiente.  
   - **Solução proposta**: plataforma web com cadastro seguro (OAuth), oferta/busca de caronas com filtros, chat grupal, histórico de viagens e **mecanismo de auditoria automatizada** para rastreabilidade total.

2. **Definição da Arquitetura de Microsserviços**  
   - Separação em serviços especializados: *Ride Service*, *User Service*, *Chat Service*, *Notification Service*, *Ollama Service* (IA), *Grafana Service* (observabilidade).  
   - Uso de **Kong API Gateway** como ponto único de entrada, com plugins de autenticação JWT, rate limiting e logging.  
   - Comunicação síncrona (REST) e assíncrona (Kafka para mensageria).  
   - Banco de dados PostgreSQL e containerização com Docker.

3. **Planejamento do Processo de Software (Híbrido – Scrum + Kanban)**  
   - **Scrum**: sprints de **1 semana**, com papéis definidos (Product Owner, Scrum Master, Time) e cerimônias (planejamento, daily, revisão, retrospectiva).  
   - **Kanban complementar**: quadro com colunas (Backlog, Em análise, Em desenvolvimento, Em teste, Concluído) para visualizar fluxo, limitar WIP e identificar gargalos.

4. **Detalhamento de Funcionalidades e Backlog**  
   - Elaboração de **histórias de usuário**, **requisitos funcionais/não funcionais** e **regras de negócio** (ex: RN01 – definição de perfil no primeiro acesso; RN11 – consistência transacional entre operação e log de auditoria).  
   - Priorização em níveis: *Obrigatório*, *Importante*, *Desejável*.

5. **Modelagem de Dados e Diagramas**  
   - Criação de diagramas ER, relacional, físico, de sequência (para manter conta, veículo, carona, pedir carona, etc.) e casos de uso.

6. **Implementação da Camada de Auditoria e Rastreabilidade**  
   - Interceptação de operações CRUD com registro automático em tabela de eventos (imutável), contendo JSON do objeto, campos alterados, metadados da requisição (usuário, IP, URL).  
   - Criação de modelos *proxy* no admin para consultas filtradas por entidade.  
   - Auditoria também para tokens revogados (blacklist).

7. **Configuração de Infraestrutura e Observabilidade**  
   - Uso de **Grafana + Prometheus** para métricas e **Loki** para logs, com dashboards pré-configurados.  
   - Definição de variáveis de ambiente e orquestração com Docker Compose.

---

## Experiências e Lições Aprendidas (mencionadas ou implícitas)

- **Importância da consistência transacional**: a RN11 exige que o log de auditoria seja salvo na **mesma transação** da operação original, garantindo que ou ambas persistem ou nenhuma. Isso impõe desafios de performance e require cuidado com rollbacks.
- **Privacidade e segurança**: os logs contêm dados sensíveis em JSON, portanto o acesso deve ser restrito a administradores.
- **Desempenho da auditoria**: cada operação auditada gera uma inserção extra, o que pode adicionar latência – sugeriu-se avaliar filas assíncronas (Kafka) em alta carga.
- **Retenção de dados**: não há política automática de expurgo, sendo recomendado arquivamento periódico para evitar crescimento ilimitado da tabela de eventos.
- **Benefícios do Kanban**: a visualização contínua e o limite de WIP ajudaram a evitar sobrecarga e a identificar rapidamente tarefas bloqueadas, melhorando a fluidez do desenvolvimento.
- **Adaptabilidade**: mudanças de prioridade (ex: novas regras de negócio) são facilmente refletidas no quadro Kanban, enquanto o Scrum oferece estrutura para entregas regulares.
- **Tecnologias escolhidas**: a combinação de Django REST Framework + Next.js + Kong + Kafka mostrou-se adequada para escalabilidade, mas exige integração cuidadosa entre os serviços.
- **Desafios futuros**: pendências como a definição de recorrência de caronas e fluxo financeiro indicam que o sistema ainda está em evolução, e a equipe prevê iterações contínuas.

---




# Documento de Justificativa da Arquitetura e Uso do Modelo C4

## 1. Introdução

Este documento tem como objetivo apresentar e justificar a arquitetura adotada no desenvolvimento do sistema **RaijMobi**, uma plataforma de compartilhamento de caronas que conecta motoristas e passageiros. A escolha arquitetural é fundamentada nos requisitos funcionais, não funcionais e nas regras de negócio definidas, priorizando escalabilidade, manutenibilidade, segurança e observabilidade. Além disso, detalhamos a aplicação do **Modelo C4** como ferramenta de modelagem e documentação, evidenciando seus níveis de abstração – Contexto, Container e Componentes – e como eles auxiliam na compreensão e evolução do sistema.

## 2. Justificativa da Arquitetura Adotada

A arquitetura do RaijMobi foi projetada com base em **microsserviços**, orquestrados por um **API Gateway** (Kong), com comunicação síncrona (REST/WebSocket) e assíncrona (Kafka), além de uma camada robusta de observabilidade (Grafana, Prometheus, Loki). As principais razões para essa escolha são:

### 2.1. Escalabilidade e Independência
- Cada microsserviço (User, Ride, Chat, Notification, Ollama) possui responsabilidades bem definidas e pode ser escalado horizontalmente de forma independente, conforme a demanda de cada domínio.
- O uso de **Kafka** como barramento de eventos desacopla os serviços, permitindo que notificações e atualizações de status sejam processadas de forma assíncrona, sem impactar a latência das operações principais.

### 2.2. Segurança e Controle de Acesso
- O **Kong API Gateway** centraliza a autenticação via JWT, rate limiting, logging e CORS, garantindo um ponto único de controle de segurança e reduzindo a complexidade de implementação em cada serviço.
- A auditoria transversal, com registro imutável de operações críticas, é implementada como uma camada que intercepta eventos nos serviços, garantindo rastreabilidade e conformidade.

### 2.3. Manutenibilidade e Evolução
- A separação em domínios de negócio facilita a manutenção, testes e evolução independente. Por exemplo, o **Chat Service** pode ser atualizado sem afetar o **Ride Service**, desde que as interfaces (contratos) sejam respeitadas.
- A utilização de tecnologias consolidadas (Django, Next.js, PostgreSQL) acelera o desenvolvimento e oferece vasto ecossistema de suporte.

### 2.4. Observabilidade e Monitoramento
- A integração com **Prometheus** e **Grafana** permite coletar métricas de todos os serviços, monitorar a saúde do sistema, identificar gargalos e gerar alertas proativos, essenciais para um ambiente de produção com alta disponibilidade (99% mensal).

### 2.5. Suporte a Comunicação em Tempo Real
- O **Chat Service** utiliza WebSockets (via Django Channels) para mensagens instantâneas, enquanto o **Ride Service** pode publicar atualizações de localização e status via Kafka, garantindo baixa latência e experiência fluida para usuários.



## 3. Aplicação do Modelo C4

O **Modelo C4** (Contexto, Containers, Componentes e Código) é uma abordagem de modelagem que oferece diferentes níveis de abstração para descrever a arquitetura de software. No projeto RaijMobi, utilizamos os três primeiros níveis para documentar e comunicar a estrutura do sistema, conforme justificado a seguir.

---

### 3.1. Nível 1: Contexto do Sistema

Neste nível, o sistema é visto como uma caixa preta que interage com atores externos e outros sistemas. O diagrama de contexto mostra:

- **Atores**: Usuário (passageiro/motorista) e Administrador.
- **Sistemas externos**: Ollama API (modelo de IA), Serviço de E-mail (SMTP).
- **Sistema RaijMobi**: representado como uma única entidade que oferece funcionalidades de mobilidade.

**Diagrama de Contexto (C4):**

```mermaid
C4Context
  title Diagrama de Contexto - Sistema RaijMobi

  Person(usuario, "Usuário", "Passageiro ou Motorista")
  Person(admin, "Administrador", "Gerencia o sistema e visualiza auditoria")

  System(raijmobi, "Sistema RaijMobi", "Plataforma de compartilhamento de caronas que conecta motoristas e passageiros")

  System_Ext(ollama, "Ollama API", "Modelo Llama3 para geração de texto")
  System_Ext(email, "Serviço de E-mail", "SMTP / SendGrid")

  Rel(usuario, raijmobi, "Acessa e utiliza", "HTTPS")
  Rel(admin, raijmobi, "Acessa para monitoramento e administração", "HTTPS")
  Rel(raijmobi, ollama, "Envia prompts e recebe respostas", "HTTP")
  Rel(raijmobi, email, "Envia e-mails transacionais", "SMTP")
```

**Justificativa**: Este nível é essencial para comunicar com stakeholders não técnicos, definindo claramente quem usa o sistema e quais integrações externas existem. Ele estabelece o escopo e os limites do projeto.

---

### 3.2. Nível 2: Containers

O diagrama de containers detalha os principais executáveis/processos que compõem o sistema:

- **Frontend (Next.js)**: aplicação web que renderiza páginas e consome APIs.
- **Kong API Gateway**: roteador e aplicador de políticas.
- **Microsserviços**: User, Ride, Chat, Notification, Ollama (cada um com seu próprio banco de dados ou esquema).
- **Bancos de dados e infraestrutura**: PostgreSQL, Redis, Kafka, Prometheus, Grafana.

**Diagrama de Containers (C4):**

```mermaid
C4Container
  title Diagrama de Containers - Sistema RaijMobi

  Person(usuario, "Usuário", "Passageiro ou Motorista")
  Person(admin, "Administrador", "Gerencia o sistema e visualiza auditoria")

  System_Boundary(raijmobi, "Sistema RaijMobi") {
    Container(frontend, "Frontend", "Next.js", "Interface web responsiva para usuários finais (PWA)")
    Container(gateway, "API Gateway", "Kong", "Ponto único de entrada: roteamento, autenticação JWT, rate limiting, logging")
    Container(user_service, "User Service", "Django", "Cadastro, autenticação, perfis, documentos e veículos")
    Container(ride_service, "Ride Service", "Django", "Ciclo de vida das corridas, cálculo de tarifas, matching")
    Container(chat_service, "Chat Service", "Django + Channels", "Mensagens em tempo real (WebSocket) e histórico por corrida")
    Container(notification_service, "Notification Service", "Django", "Envio de notificações push e e-mail")
    Container(ollama_service, "Ollama Service", "Python (Flask/FastAPI)", "Integração com IA generativa (Llama3) para respostas automáticas")
    Container(grafana, "Grafana", "Grafana", "Dashboards de monitoramento e alertas")
    ContainerDb(postgres, "PostgreSQL", "Banco de dados relacional", "Persistência principal (cada serviço com seu próprio esquema)")
    ContainerDb(redis, "Redis", "Cache", "Sessões, cache de tokens e mensagens temporárias")
    ContainerDb(kafka, "Kafka", "Message Broker", "Comunicação assíncrona entre serviços (ex: notificações)")
    Container(prometheus, "Prometheus", "Prometheus", "Coleta de métricas e logs (Loki)")
  }

  System_Ext(ollama, "Ollama API", "Modelo Llama3 para geração de texto")
  System_Ext(email, "Serviço de E-mail", "SMTP / SendGrid")

  Rel(usuario, frontend, "Acessa via navegador", "HTTPS")
  Rel(admin, grafana, "Acessa dashboards", "HTTPS")
  Rel(admin, gateway, "Gerencia rotas e plugins", "HTTPS (Admin API)")

  Rel(frontend, gateway, "Consome APIs", "HTTPS/REST + WebSocket (chat)")
  Rel(gateway, user_service, "Roteia /api/v1/users/*", "REST")
  Rel(gateway, ride_service, "Roteia /api/v1/rides/*", "REST")
  Rel(gateway, chat_service, "Roteia /api/v1/chat/* e /ws/chat/*", "REST/WebSocket")
  Rel(gateway, notification_service, "Roteia /api/v1/notifications/*", "REST")
  Rel(gateway, ollama_service, "Roteia /api/v1/ollama/*", "REST")

  Rel(user_service, postgres, "Persiste dados de usuários e veículos", "JDBC")
  Rel(ride_service, postgres, "Persiste corridas e histórico", "JDBC")
  Rel(chat_service, postgres, "Persiste histórico de mensagens", "JDBC")
  Rel(notification_service, postgres, "Persiste log de notificações", "JDBC")
  Rel(ollama_service, postgres, "Armazena prompts e respostas (opcional)", "JDBC")

  Rel(user_service, redis, "Armazena tokens revogados e sessões", "Cache")
  Rel(chat_service, redis, "Gerencia salas e mensagens temporárias", "Cache")

  Rel(ride_service, kafka, "Publica eventos (corrida criada, status alterado, etc.)", "Kafka")
  Rel(notification_service, kafka, "Consome eventos para disparar notificações", "Kafka")
  Rel(chat_service, kafka, "Consome eventos para criar salas automaticamente", "Kafka")

  Rel(ollama_service, ollama, "Envia prompts e recebe respostas", "HTTP")
  Rel(notification_service, email, "Envia e-mails transacionais", "SMTP")

  Rel(user_service, prometheus, "Expõe métricas /metrics", "HTTP")
  Rel(ride_service, prometheus, "Expõe métricas /metrics", "HTTP")
  Rel(chat_service, prometheus, "Expõe métricas /metrics", "HTTP")
  Rel(notification_service, prometheus, "Expõe métricas /metrics", "HTTP")
  Rel(ollama_service, prometheus, "Expõe métricas /metrics", "HTTP")
  Rel(gateway, prometheus, "Expõe métricas (plugin)", "HTTP")
  Rel(prometheus, grafana, "Fornece dados para dashboards", "HTTP")
```

**Justificativa**: Este nível é crucial para arquitetos e desenvolvedores, pois mostra como o sistema é decomposto em partes executáveis, quais tecnologias são usadas e como se comunicam. Ele evidencia a separação de responsabilidades e a infraestrutura necessária para implantação. No projeto, o diagrama de containers facilitou a definição dos contratos de API, a configuração do Kong e a estruturação dos docker-compose.

---

### 3.3. Nível 3: Componentes

O nível de componentes aprofunda cada container, mostrando seus módulos internos e como eles interagem. Embora não tenhamos gerado um diagrama completo para todos os serviços, exemplificamos com o **Ride Service**, que é o núcleo da lógica de corridas. Os componentes internos incluem:

- *RideController*: endpoints REST (criação, atualização de status, listagem).
- *RideService*: lógica de negócio (cálculo de tarifa, matching, validações).
- *RideRepository*: acesso ao PostgreSQL.
- *EventPublisher*: publica eventos no Kafka (corrida criada, status alterado).
- *GeolocationClient*: integração com API de mapas para distância/durante (se aplicável).

**Diagrama de Componentes do Ride Service (C4):**

```mermaid
C4Component
  title Diagrama de Componentes - Ride Service

  Container_Boundary(ride_service, "Ride Service") {
    Component(controller, "RideController", "Django REST", "Endpoints para criação, atualização, listagem e detalhes de corridas")
    Component(service, "RideService", "Python", "Lógica de negócio: cálculo de tarifa, matching, validações de status")
    Component(repository, "RideRepository", "Django ORM", "Acesso ao banco de dados PostgreSQL")
    Component(event_publisher, "EventPublisher", "Kafka Producer", "Publica eventos (corrida criada, status alterado)")
    Component(geo_client, "GeolocationClient", "HTTP Client", "Integração com API de mapas para calcular distância e duração")
  }

  ContainerDb(postgres, "PostgreSQL", "Banco de dados", "Armazena corridas e histórico")
  ContainerDb(kafka, "Kafka", "Message Broker", "Barramento de eventos assíncronos")

  Rel(controller, service, "Chama", "Síncrono")
  Rel(service, repository, "Persiste e consulta", "ORM")
  Rel(service, event_publisher, "Publica eventos", "Kafka")
  Rel(service, geo_client, "Consulta distância e tempo", "HTTP")
  Rel(repository, postgres, "Leitura/escrita", "JDBC")
  Rel(event_publisher, kafka, "Envia mensagens", "Kafka")

  UpdateRelStyle(controller, service, $offsetX="-20", $offsetY="0")
  UpdateRelStyle(service, repository, $offsetX="0", $offsetY="-20")
  UpdateRelStyle(service, event_publisher, $offsetX="30", $offsetY="0")
  UpdateRelStyle(service, geo_client, $offsetX="0", $offsetY="30")
```

**Justificativa**: Esse nível é fundamental para desenvolvedores que precisam entender o fluxo interno de cada serviço, facilitar a manutenção e o teste unitário. Ele também ajuda a identificar dependências e possíveis pontos de melhoria. No RaijMobi, a modelagem de componentes foi usada para guiar a implementação, garantindo que cada serviço siga o padrão de camadas (Controller-Service-Repository) e que a comunicação assíncrona seja bem definida.

---

### 3.4. Benefícios do Uso do Modelo C4 no Projeto

- **Comunicação eficiente**: cada nível atende a diferentes audiências (stakeholders, arquitetos, desenvolvedores), evitando ruídos e garantindo que todos compartilhem a mesma visão.
- **Documentação viva**: os diagramas podem ser atualizados à medida que o sistema evolui, servindo como fonte única de verdade.
- **Rastreabilidade**: os níveis superiores (Contexto e Containers) fornecem uma visão macro, enquanto os inferiores (Componentes e Código) permitem análise detalhada, facilitando a localização de defeitos e a análise de impacto.
- **Suporte à governança**: a estrutura clara facilita a definição de padrões de desenvolvimento, políticas de segurança e diretrizes de implantação.










Com base em toda a documentação gerada anteriormente (diagramas C4, descrição de serviços, justificativas e regras de negócio), apresento a seguir as **Visões Arquiteturais** do sistema RaijMobi, seguindo o modelo de **4+1 Views** (ou similar), com foco específico nas visões **Funcional** e **de Desenvolvimento**.

---




# Visões arquiteturais: funcionais e desenvolvimento.
---

## Introdução
Este documento consolida as visões arquiteturais (funcional e de desenvolvimento) e todos os diagramas de fluxo do sistema **RaijMobi**, uma plataforma de compartilhamento de caronas baseada em microsserviços. O material foi gerado a partir da documentação existente, incluindo descrições de serviços, regras de negócio, diagramas C4 e justificativas arquiteturais.

---

## 1. Visão Funcional (Functional View)

### 1.1. Objetivo
A visão funcional descreve como o sistema atende aos requisitos de negócio do ponto de vista dos usuários (passageiros, motoristas e administradores), evidenciando os fluxos de trabalho e a colaboração entre microsserviços.

### 1.2. Atores do Sistema
- **Usuário Genérico (não autenticado)**: Cadastro e login.
- **Passageiro**: Busca caronas, solicita vagas, acompanha status, participa de chats, visualiza histórico.
- **Motorista**: Oferece caronas, gerencia solicitações, define preços, gerencia veículos.
- **Administrador**: Acessa logs de auditoria e monitora métricas no Grafana.

### 1.3. Diagrama de Casos de Uso (Macro)
```mermaid
flowchart TD
    subgraph "Sistema RaijMobi"
        A[Usuário não autenticado] -->|Cadastro/Login| B((Autenticação))
        B -->|Define perfil| C{Passageiro ou Motorista?}
        C -->|Passageiro| D[Buscar Caronas com Filtros]
        D --> E[Solicitar Vaga]
        E --> F[Aguardar Confirmação do Motorista]
        F --> G[Vaga Confirmada]
        G --> H[Participar do Chat da Corrida]
        G --> I[Visualizar Histórico de Viagens]
        C -->|Motorista| J[Cadastrar Veículo]
        J --> K[Publicar Carona]
        K --> L[Gerenciar Solicitações]
        L --> M[Aceitar/Recusar Passageiros]
        M --> N[Iniciar Corrida]
        N --> O[Finalizar Corrida]
        P[Administrador] --> Q[Acessar Logs de Auditoria]
        P --> R[Monitorar Métricas no Grafana]
    end
```

### 1.4. Fluxo Funcional Detalhado (Solicitação de Carona)
```mermaid
sequenceDiagram
    actor Passageiro
    participant Frontend as Frontend (Next.js)
    participant Kong as API Gateway (Kong)
    participant Ride as Ride Service
    participant User as User Service
    participant Kafka as Kafka
    participant Notif as Notification Service

    Passageiro->>Frontend: 1. Busca caronas disponíveis
    Frontend->>Kong: 2. GET /api/v1/rides?status=available
    Kong->>Ride: 3. Roteia requisição
    Ride->>Ride: 4. Consulta PostgreSQL
    Ride-->>Kong: 5. Retorna lista de caronas
    Kong-->>Frontend: 6. Exibe opções

    Passageiro->>Frontend: 7. Seleciona carona e solicita vaga
    Frontend->>Kong: 8. POST /api/v1/rides/{id}/request (com JWT)
    Kong->>Ride: 9. Valida JWT e roteia
    Ride->>User: 10. GET /api/v1/users/{passenger_id} (valida perfil)
    User-->>Ride: 11. Passageiro ativo e válido
    Ride->>Ride: 12. Cria solicitação e atualiza status para "pending"
    Ride->>Kafka: 13. Publica evento "ride_requested"
    Ride-->>Kong: 14. 201 Created
    Kong-->>Frontend: 15. Sucesso na solicitação

    Kafka->>Notif: 16. Consome evento "ride_requested"
    Notif->>Notif: 17. Envia notificação push para o Motorista
    Notif-->>Kafka: 18. Confirmação de envio
```
> **Observação:** O **Chat Service** também consome eventos do Kafka para criar automaticamente uma sala de chat após a confirmação do motorista.

### 1.5. Matriz de Funcionalidades x Serviços
| Funcionalidade | Serviço | Ações |
| :--- | :--- | :--- |
| Cadastro/Login | User Service | Validação, emissão JWT, registro |
| Gerenciamento de Perfil | User Service | CRUD de dados pessoais, veículos |
| Oferta de Carona | Ride Service | Criação, atualização, desativação |
| Busca/Solicitação | Ride Service | Filtros, status pending/accepted/rejected |
| Cálculo de Tarifa | Ride Service | Geolocalização e distância |
| Chat em Tempo Real | Chat Service | Salas, WebSocket, histórico |
| Notificações | Notification Service | Push e e-mail |
| IA (respostas automáticas) | Ollama Service | Geração de texto via Llama3 |
| Auditoria e Logs | Todos (camada transversal) | Registro imutável de CRUD e tokens |
| Monitoramento | Prometheus + Grafana | Métricas e dashboards |

---

## 2. Visão de Desenvolvimento (Development View)

### 2.1. Objetivo
Descreve a organização do código, estrutura de diretórios, padrões de projeto e práticas de build/deploy.

### 2.2. Estrutura de Diretórios (Monorepo)
```
raijmobi-monorepo/
├── .github/                         # CI/CD (GitHub Actions)
├── docker-compose.yml
├── .env.example
├── frontend/                        # Next.js (PWA)
│   ├── public/
│   ├── src/app/                     # App Router, API routes, dashboards, auth
│   ├── src/components/
│   ├── src/services/                # Clientes HTTP para consumir APIs via Kong
│   └── package.json
├── services/
│   ├── user-service/                # Django (accounts, auth, audit)
│   ├── ride-service/                # Django (rides, matching, geolocation)
│   ├── chat-service/                # Django + Channels (chat, consumers)
│   ├── notification-service/        # Django (notifications, Kafka consumers)
│   ├── ollama-service/              # Python/Flask (integração com Ollama)
│   └── grafana/                     # Provisionamento de dashboards
└── kong/                            # Configuração do Kong (scripts, plugins, kong.yml)
```

### 2.3. Organização de Camadas (por Serviço)
- **Apresentação**: Views/ViewSets (REST) e WebSocket consumers.
- **Negócio**: Lógica de validações, regras de negócio, orquestração.
- **Persistência**: Models, ORM Django, repositórios (padrão Repository).
- **Integração**: Kafka producers/consumers, HTTP clients (geolocalização, etc.).

### 2.4. Padrões de Projeto Utilizados
| Padrão | Aplicação |
| :--- | :--- |
| API Gateway | Kong centraliza autenticação, rate limiting, roteamento |
| Microsserviços (DDD) | Cada serviço com seu domínio e banco separado |
| Event-Driven Architecture | Kafka para comunicação assíncrona |
| Repository Pattern | Abstração do acesso a dados |
| Observer/Signals | Django signals para auditoria e eventos |
| Auditoria Transversal | Middleware e mixins para logs imutáveis |
| Containerização | Docker e Docker Compose |

### 2.5. Gerenciamento de Dependências e Build
- Python: `requirements.txt` por serviço.
- Node.js: `package.json` no frontend.
- CI/CD: GitHub Actions com testes, build de imagens e deploy automático.

### 2.6. Boas Práticas
- Testes unitários e de integração (pytest).
- Versionamento de API (`/api/v1/`).
- Documentação Swagger/OpenAPI gerada automaticamente.
- Logs estruturados em JSON para Loki/Grafana.

### 2.7. Diagrama de Camadas de um Microsserviço (ex: Ride Service)
```mermaid
flowchart TB
    subgraph "Microsserviço (ex: Ride Service)"
        direction TB
        A["Camada de Apresentação (REST Controllers / WebSocket Consumers)"]
        B["Camada de Negócio (Service Layer, Validações, Regras de Negócio)"]
        C["Camada de Persistência (Repositories, Django ORM, Models)"]
        D["Camada de Integração (Kafka Producers/Consumers, HTTP Clients)"]
        A -->|Chama| B
        B -->|Persiste e Consulta| C
        B -->|Publica/Consome Eventos e Chama APIs Externas| D
        C -->|Leitura/Escrita| E[(PostgreSQL)]
        D -->|Produz/Consome| F[Kafka]
        D -->|Requisições HTTP| G["APIs Externas (ex: Geolocalização)"]
    end
    subgraph "Infraestrutura Compartilhada"
        H["API Gateway (Kong)"]
        I["Redis (Cache/Sessões)"]
        J["Prometheus + Grafana"]
    end
    A -->|Recebe requisições via| H
    B -->|Armazena cache| I
    B -.->|Expõe métricas| J
    D -.->|Expõe métricas| J
    C -.->|Expõe métricas| J
```

---

## 3. Diagramas de Fluxo Complementares (Corrigidos)

### 3.1. Fluxo de Dados Geral (Nível Macro)
```mermaid
flowchart LR
    subgraph "Atores"
        U["Usuário (Passageiro/Motorista)"]
        ADM["Administrador"]
    end
    subgraph "Frontend"
        FW["Frontend Next.js"]
    end
    subgraph "Gateway"
        K["API Gateway Kong"]
    end
    subgraph "Microsserviços"
        US["User Service"]
        RS["Ride Service"]
        CS["Chat Service"]
        NS["Notification Service"]
        OS["Ollama Service"]
    end
    subgraph "Infra"
        PG[("PostgreSQL")]
        RD[("Redis")]
        KF["Kafka"]
        PR["Prometheus"]
        GF["Grafana"]
    end
    subgraph "Externos"
        OLL["Ollama API"]
        EMAIL["Serviço de Email"]
    end
    U -->|HTTPS| FW
    ADM -->|HTTPS| GF
    ADM -->|HTTPS Admin API| K
    FW -->|Requisições API + WebSocket| K
    K -->|Roteia /api/v1/users| US
    K -->|Roteia /api/v1/rides| RS
    K -->|Roteia /api/v1/chat /ws/chat| CS
    K -->|Roteia /api/v1/notifications| NS
    K -->|Roteia /api/v1/ollama| OS
    US -->|Persiste| PG
    RS -->|Persiste| PG
    CS -->|Persiste| PG
    NS -->|Persiste| PG
    OS -->|Persiste| PG
    US -->|Cache tokens| RD
    CS -->|Cache salas| RD
    RS -->|Publica eventos| KF
    NS -->|Consome eventos| KF
    CS -->|Consome eventos| KF
    OS -->|HTTP| OLL
    NS -->|SMTP| EMAIL
    US -.->|Métricas| PR
    RS -.->|Métricas| PR
    CS -.->|Métricas| PR
    NS -.->|Métricas| PR
    OS -.->|Métricas| PR
    K -.->|Métricas| PR
    PR -->|Feed| GF
```

### 3.2. Fluxos de Sequência (Cenários)

#### Cadastro e Login
```mermaid
sequenceDiagram
    actor Usuario
    participant Front as Frontend
    participant Kong as API Gateway
    participant User as User Service
    participant DB as PostgreSQL
    participant Kafka as Kafka
    participant Notif as Notification Service

    Usuario->>Front: 1. Acessa página de cadastro
    Front->>Usuario: 2. Exibe formulário
    Usuario->>Front: 3. Preenche dados (nome, email, senha, role)
    Front->>Kong: 4. POST /api/v1/users/register
    Kong->>User: 5. Roteia requisição
    User->>User: 6. Valida dados (RN01)
    User->>DB: 7. Insere novo usuário
    DB-->>User: 8. Usuário criado
    User->>Kafka: 9. Publica evento "user_registered"
    User-->>Kong: 10. 201 Created (dados do usuário)
    Kong-->>Front: 11. Resposta de sucesso
    Front->>Usuario: 12. Redireciona para login

    Kafka->>Notif: 13. Consome evento "user_registered"
    Notif->>Notif: 14. Envia e-mail de boas-vindas
    Notif-->>Kafka: 15. Confirmação
```

#### Oferta de Carona (Motorista)
```mermaid
sequenceDiagram
    actor Motorista
    participant Front
    participant Kong
    participant Ride as Ride Service
    participant User as User Service
    participant DB
    participant Kafka

    Motorista->>Front: 1. Acessa "Oferecer Carona"
    Front->>Kong: 2. GET /api/v1/users/me/vehicles (valida veículos)
    Kong->>User: 3. Roteia
    User-->>Front: 4. Lista veículos do motorista
    Motorista->>Front: 5. Seleciona veículo, preenche origem, destino, data/hora, vagas, valor
    Front->>Kong: 6. POST /api/v1/rides (com JWT)
    Kong->>Ride: 7. Roteia e valida JWT
    Ride->>User: 8. GET /api/v1/users/{driver_id} (valida perfil)
    User-->>Ride: 9. Motorista ativo
    Ride->>Ride: 10. Aplica RN02, RN03, RN08, RN10
    Ride->>DB: 11. Cria oferta de carona
    DB-->>Ride: 12. Oferta criada
    Ride->>Kafka: 13. Publica evento "ride_created"
    Ride-->>Front: 14. 201 Created
    Front->>Motorista: 15. Exibe confirmação
```

#### Solicitação de Vaga (Passageiro)
```mermaid
sequenceDiagram
    actor Passageiro
    participant Front
    participant Kong
    participant Ride as Ride Service
    participant User as User Service
    participant Kafka
    participant Notif as Notification Service

    Passageiro->>Front: 1. Busca caronas disponíveis
    Front->>Kong: 2. GET /api/v1/rides?status=available
    Kong->>Ride: 3. Roteia
    Ride->>DB: 4. Consulta
    Ride-->>Front: 5. Lista de caronas
    Passageiro->>Front: 6. Seleciona carona e solicita vaga
    Front->>Kong: 7. POST /api/v1/rides/{id}/request (JWT)
    Kong->>Ride: 8. Roteia e valida JWT
    Ride->>User: 9. GET /api/v1/users/{passenger_id}
    User-->>Ride: 10. Passageiro válido
    Ride->>Ride: 11. Valida capacidade (RN03)
    Ride->>DB: 12. Cria solicitação status "pending"
    Ride->>Kafka: 13. Publica evento "ride_requested"
    Ride-->>Front: 14. 201 Created
    Front->>Passageiro: 15. Solicitação enviada

    Kafka->>Notif: 16. Consome evento
    Notif->>Notif: 17. Envia push para motorista
    Notif-->>Kafka: 18. Confirmação
```

#### Aceite/Recusa de Solicitação pelo Motorista
```mermaid
sequenceDiagram
    actor Motorista
    participant Front
    participant Kong
    participant Ride
    participant DB
    participant Kafka
    participant Notif
    participant Chat as Chat Service

    Motorista->>Front: 1. Visualiza solicitações pendentes
    Front->>Kong: 2. GET /api/v1/rides/{id}/requests
    Kong->>Ride: 3. Roteia
    Ride-->>Front: 4. Lista de passageiros
    Motorista->>Front: 5. Aceita solicitação
    Front->>Kong: 6. PUT /api/v1/rides/{ride_id}/status (status=accepted)
    Kong->>Ride: 7. Roteia
    Ride->>Ride: 8. Valida RN03 (capacidade)
    Ride->>DB: 9. Atualiza status para "accepted"
    Ride->>Kafka: 10. Publica evento "ride_accepted"
    Ride-->>Front: 11. 200 OK
    Front->>Motorista: 12. Confirmação

    Kafka->>Notif: 13. Consome evento
    Notif->>Notif: 14. Notifica passageiro
    Notif-->>Kafka: 15. OK

    Kafka->>Chat: 16. Consome evento "ride_accepted"
    Chat->>Chat: 17. Cria sala de chat (RN07)
    Chat-->>Kafka: 18. OK
```

#### Envio de Mensagem no Chat (em tempo real)
```mermaid
sequenceDiagram
    actor Usuario
    participant Front
    participant Kong
    participant Chat as Chat Service
    participant Redis
    participant DB

    Usuario->>Front: 1. Digita mensagem no chat
    Front->>Kong: 2. WebSocket /ws/chat/{ride_id} (ou POST /api/v1/chat/...)
    Kong->>Chat: 3. Estabelece conexão WebSocket
    Chat->>Chat: 4. Valida participante (RN07)
    Chat->>Redis: 5. Armazena mensagem temporária
    Chat->>DB: 6. Persiste mensagem
    Chat-->>Kong: 7. Envia mensagem para todos na sala
    Kong-->>Front: 8. Entrega mensagem em tempo real
    Front->>Usuario: 9. Exibe mensagem
```

### 3.3. Fluxos de Atividade (Regras de Negócio)

#### Cancelamento de Reserva (RN06)
```mermaid
flowchart TD
    A["Passageiro solicita cancelamento"] --> B{"Ride está confirmada?"}
    B -->|Sim| C["Verificar horário de saída"]
    B -->|Não| D["Cancelamento imediato"]
    C --> E{"Antes do horário de saída?"}
    E -->|Sim| F["Liberar vaga"]
    E -->|Não| G["Cancelamento tardio: aplicar advertência"]
    F --> H["Atualizar status para 'canceled'"]
    G --> H
    H --> I["Publicar evento ride_canceled"]
    I --> J["Notificar motorista"]
```

#### Bloqueio Automático no Horário de Saída (RN05)
```mermaid
flowchart TD
    A["Agendamento da carona"] --> B["Verificar horário de saída"]
    B --> C{"Horário atual >= horário de saída?"}
    C -->|Não| D["Permitir novas solicitações"]
    C -->|Sim| E["Bloquear novas solicitações"]
    E --> F["Alterar status para 'em viagem'"]
    F --> G["Publicar evento ride_started"]
    G --> H["Notificar passageiros"]
```

#### Auditoria Transacional (RN11)
```mermaid
flowchart TD
    A["Operação CRUD em entidade monitorada"] --> B["Disparar sinal de auditoria"]
    B --> C["Capturar metadados: usuário, IP, URL"]
    C --> D["Criar registro de evento (JSON, campos alterados)"]
    D --> E["Iniciar transação de banco de dados"]
    E --> F["Salvar entidade original"]
    F --> G["Salvar evento de auditoria"]
    G --> H{"Ambos salvos com sucesso?"}
    H -->|Sim| I["Commit na transação"]
    H -->|Não| J["Rollback da transação"]
    I --> K["Registro imutável persistido"]
    J --> L["Operação cancelada, sem logs"]
```

### 3.4. Fluxo de Colaboração Kafka
```mermaid
flowchart LR
    subgraph "Publicadores"
        RS["Ride Service"]
        US["User Service"]
    end
    subgraph "Kafka Tópicos"
        T1["ride_created"]
        T2["ride_requested"]
        T3["ride_accepted"]
        T4["ride_started"]
        T5["ride_completed"]
        T6["ride_canceled"]
        T7["user_registered"]
    end
    subgraph "Consumidores"
        NS["Notification Service"]
        CS["Chat Service"]
        AS["Audit Service"]
    end
    RS -->|publica| T1
    RS -->|publica| T2
    RS -->|publica| T3
    RS -->|publica| T4
    RS -->|publica| T5
    RS -->|publica| T6
    US -->|publica| T7

    T1 -->|consome| NS
    T2 -->|consome| NS
    T3 -->|consome| NS
    T4 -->|consome| NS
    T5 -->|consome| NS
    T6 -->|consome| NS

    T3 -->|consome e cria sala| CS
    T4 -->|consome e ativa sala| CS
    T5 -->|consome e arquiva sala| CS

    T1 -->|consome| AS
    T2 -->|consome| AS
    T3 -->|consome| AS
    T4 -->|consome| AS
    T5 -->|consome| AS
    T6 -->|consome| AS
    T7 -->|consome| AS
```

### 3.5. Auditoria de Operações CRUD
```mermaid
flowchart TD
    A["Requisição HTTP"] --> B["Middleware de Auditoria"]
    B --> C["Extrair token JWT, IP, URL"]
    C --> D["Associar ao usuário autenticado"]
    D --> E["Operação no banco (CRUD)"]
    E --> F["Disparar signal pós-salvar"]
    F --> G["Criar CRUDEvent"]
    G --> H["Salvar na tabela de auditoria"]
    H --> I["Registro imutável persistido"]
```

### 3.6. Monitoramento de Métricas e Alertas
```mermaid
flowchart LR
    subgraph "Serviços"
        S1["User Service"]
        S2["Ride Service"]
        S3["Chat Service"]
        S4["Notification Service"]
        S5["Ollama Service"]
        S6["Kong Gateway"]
    end
    subgraph "Coleta"
        P["Prometheus"]
        L["Loki (logs)"]
    end
    subgraph "Visualização"
        G["Grafana"]
    end
    subgraph "Alertas"
        A["Alertmanager"]
        SL["Slack/Email"]
    end
    S1 -->|/metrics| P
    S2 -->|/metrics| P
    S3 -->|/metrics| P
    S4 -->|/metrics| P
    S5 -->|/metrics| P
    S6 -->|/metrics| P

    S1 -->|logs JSON| L
    S2 -->|logs JSON| L
    S3 -->|logs JSON| L
    S4 -->|logs JSON| L
    S5 -->|logs JSON| L
    S6 -->|logs JSON| L

    P -->|consultas| G
    L -->|consultas| G
    P -->|regras de alerta| A
    A -->|notificações| SL
```

### 3.7. Integração com IA (Ollama Service)
```mermaid
sequenceDiagram
    actor Usuario
    participant Front
    participant Kong
    participant Ollama as Ollama Service
    participant OLL as Ollama API

    Usuario->>Front: 1. Solicita mensagem automática
    Front->>Kong: 2. POST /api/v1/ollama/generate (com contexto)
    Kong->>Ollama: 3. Roteia
    Ollama->>Ollama: 4. Monta prompt com contexto
    Ollama->>OLL: 5. POST /generate (model: llama3)
    OLL-->>Ollama: 6. Resposta gerada
    Ollama->>Ollama: 7. (Opcional) Persiste log
    Ollama-->>Kong: 8. 200 OK (texto)
    Kong-->>Front: 9. Resposta
    Front->>Usuario: 10. Exibe mensagem sugerida
```

### 3.8. Notificações (Push e Email)
```mermaid
flowchart TD
    A["Evento no sistema (ex: ride_accepted)"] --> B["Kafka consome evento"]
    B --> C["Notification Service processa"]
    C --> D{"Tipo de notificação"}
    D -->|Push| E["Enviar notificação push via FCM"]
    D -->|Email| F["Enviar e-mail via SMTP"]
    E --> G["Registrar status de envio"]
    F --> G
    G --> H["Atualizar tabela de notificações"]
    H --> I["Retornar confirmação"]
```

---

## 4. Conclusão
Este documento consolida as visões arquiteturais (funcional e de desenvolvimento) e os diagramas de fluxo do sistema RaijMobi. Ele serve como referência completa para desenvolvedores, arquitetos e stakeholders, garantindo alinhamento sobre como o sistema opera e como está estruturado. Os diagramas Mermaid estão corrigidos para renderização em plataformas como GitHub e GitLab.

---

**Autor:** Equipe RaijMobi  
**Data:** Junho de 2026