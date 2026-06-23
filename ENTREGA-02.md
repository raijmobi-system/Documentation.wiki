```markdown
# Descrição detalhada dos serviços

## Front NEXT.JS

**Descrição:** Aplicação front-end desenvolvida em Next.js que serve como interface principal para os usuários finais (motoristas e passageiros). Ela consome as APIs expostas pelo Kong API Gateway, fornecendo uma experiência rica e interativa para solicitação de corridas, acompanhamento em tempo real, gestão de perfil e histórico.

**Entrada (Input):**
- Requisições HTTP (GET, POST, PUT, DELETE) para as rotas da aplicação, realizadas pelo navegador do usuário.
- Dados de formulários (ex: login, cadastro, solicitação de corrida).
- Parâmetros de URL (ex: `?page=1&limit=10` para listagem de histórico).
- Headers de autenticação (tokens JWT) para requisições autenticadas.
- WebSocket para comunicação em tempo real (ex: localização do motorista).

**Saída (Output):**
- Páginas HTML renderizadas (SSR/SSG) ou conteúdo JSON para chamadas de API internas (Next.js API Routes).
- Arquivos estáticos (CSS, JavaScript, imagens).
- Redirecionamentos (3xx) para rotas internas.
- Notificações em tempo real via WebSocket.

**Formato de Saída:**
- **Páginas:** `text/html`
- **API Routes:** `application/json`
- **Arquivos Estáticos:** `text/css`, `application/javascript`, `image/*`, etc.

**Exemplo de Requisição/Resposta (API Route interna):**
```json
// GET /api/user/profile
// Headers: { "Authorization": "Bearer <token>" }

// Resposta (200 OK):
{
  "id": "uuid",
  "name": "João Silva",
  "email": "joao@email.com",
  "phone": "+5511999999999",
  "role": "passenger"
}
```

---

## KONG API Gateway

**Descrição:** Gateway de API baseado no Kong, responsável por rotear todas as requisições externas para os microsserviços internos. Ele atua como um ponto único de entrada, fornecendo funcionalidades de autenticação, rate limiting, logging, transformação de requisições/respostas e cache.

**Entrada (Input):**
- Requisições HTTP/HTTPS externas para endpoints específicos (ex: `/api/v1/rides`, `/api/v1/users`, `/api/v1/chat`).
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
# Exemplo de rota Kong (declarativa)
- name: rides-service
  uris:
    - /api/v1/rides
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

---

## Ride Service

**Descrição:** Microsserviço responsável por toda a lógica de negócio relacionada às corridas: criação, atualização de status (solicitada, aceita, em andamento, finalizada, cancelada), cálculo de distância e tarifa, matching entre passageiros e motoristas, e histórico de corridas.

**Entrada (Input):**
- **POST /rides:** Dados para criar uma nova corrida.
  ```json
  {
    "passenger_id": "uuid",
    "pickup_location": {
      "lat": -23.550520,
      "lng": -46.633308
    },
    "dropoff_location": {
      "lat": -23.560720,
      "lng": -46.653310
    },
    "payment_method": "credit_card"
  }
  ```
- **PUT /rides/{ride_id}/status:** Atualizar o status de uma corrida.
  ```json
  { "status": "accepted" }
  ```
- **GET /rides/{ride_id}:** Obter detalhes de uma corrida.
- **GET /rides?passenger_id={id}&status={status}:** Listar corridas com filtros.
- **POST /rides/{ride_id}/rate:** Avaliar uma corrida.
  ```json
  { "rating": 5, "comment": "Excelente viagem!" }
  ```

**Saída (Output):**
- **Objeto Corrida:** Detalhes completos da corrida.
- **Lista de Corridas:** Array de objetos Corrida para listagens.
- **Status HTTP:** 201 (Created), 200 (OK), 400 (Bad Request), 404 (Not Found), etc.

**Formato de Saída:**
```json
// GET /rides/{ride_id} -> 200 OK
{
  "id": "uuid",
  "passenger_id": "uuid",
  "driver_id": "uuid",
  "pickup_location": { "lat": -23.550520, "lng": -46.633308 },
  "dropoff_location": { "lat": -23.560720, "lng": -46.653310 },
  "status": "in_progress",
  "estimated_fare": 25.50,
  "final_fare": 27.30,
  "distance_km": 5.2,
  "duration_min": 15,
  "payment_method": "credit_card",
  "created_at": "2026-06-23T10:00:00Z",
  "updated_at": "2026-06-23T10:15:00Z"
}
```

---

## User Service

**Descrição:** Microsserviço central para gestão de usuários (passageiros e motoristas). Gerencia cadastro, autenticação (via JWT), perfis, documentos (CNH, comprovante de residência), avaliações e preferências.

**Entrada (Input):**
- **POST /users/register:** Cadastro de um novo usuário.
  ```json
  {
    "name": "Maria Oliveira",
    "email": "maria@email.com",
    "password": "senhaSegura123",
    "phone": "+5511988888888",
    "role": "driver",
    "document": "12345678900",
    "vehicle": {
      "model": "Toyota Corolla",
      "plate": "ABC-1234",
      "color": "Prata"
    }
  }
  ```
- **POST /users/login:** Autenticação.
  ```json
  { "email": "maria@email.com", "password": "senhaSegura123" }
  ```
- **GET /users/{user_id}:** Obter perfil público.
- **PUT /users/{user_id}:** Atualizar perfil (dados pessoais, veículo).
- **POST /users/{user_id}/documents:** Upload de documentos.

**Saída (Output):**
- **Dados do Usuário:** Perfil completo (sem senha).
- **Token JWT:** Para autenticação.
- **Status HTTP:** 201 (Created), 200 (OK), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found).

**Formato de Saída:**
```json
// POST /users/login -> 200 OK
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "name": "Maria Oliveira",
    "email": "maria@email.com",
    "role": "driver",
    "phone": "+5511988888888",
    "vehicle": {
      "model": "Toyota Corolla",
      "plate": "ABC-1234",
      "color": "Prata"
    }
  }
}
```

---

## Chat Service

**Descrição:** Microsserviço responsável pela comunicação em tempo real entre passageiros e motoristas durante uma corrida. Gerencia salas de chat (criadas automaticamente com a corrida), envio e recebimento de mensagens e histórico de conversas.

**Entrada (Input):**
- **POST /chat/rides/{ride_id}/messages:** Enviar uma mensagem.
  ```json
  {
    "sender_id": "uuid",
    "message": "Estou chegando, aguarde um minuto."
  }
  ```
- **GET /chat/rides/{ride_id}/messages:** Histórico de mensagens.
  - Parâmetros: `?limit=50&offset=0`
- **WebSocket /ws/chat/{ride_id}:** Conexão WebSocket para mensagens em tempo real (ativa apenas para a corrida em andamento).

**Saída (Output):**
- **Mensagem:** Objeto com dados da mensagem.
- **Lista de Mensagens:** Array de objetos Mensagem.
- **Eventos WebSocket:** Mensagens enviadas em tempo real para todos os participantes da sala.

**Formato de Saída:**
```json
// POST /chat/rides/{ride_id}/messages -> 201 Created
{
  "id": "uuid",
  "ride_id": "uuid",
  "sender_id": "uuid",
  "message": "Estou chegando, aguarde um minuto.",
  "sent_at": "2026-06-23T10:10:00Z"
}
```

---

## Notification Service

**Descrição:** Microsserviço responsável por enviar notificações push (via Firebase Cloud Messaging - FCM) e e-mails para os usuários, com base em eventos do sistema (ex: corrida aceita, motorista chegou, promoção, etc.).

**Entrada (Input):**
- **POST /notifications/rides/{ride_id}/driver-assigned:** Notificar passageiro sobre motorista designado.
  ```json
  {
    "passenger_id": "uuid",
    "driver_name": "Maria Oliveira",
    "driver_phone": "+5511988888888",
    "estimated_arrival": 5
  }
  ```
- **POST /notifications/rides/{ride_id}/status-changed:** Notificar sobre mudança de status.
  ```json
  {
    "user_id": "uuid",
    "status": "arrived",
    "message": "O motorista chegou ao local de embarque."
  }
  ```
- **POST /notifications/promotions:** Enviar promoção para um grupo de usuários.
  ```json
  {
    "user_ids": ["uuid1", "uuid2"],
    "title": "Corrida com 20% de desconto!",
    "body": "Use o cupom DESCONTO20 na sua próxima corrida."
  }
  ```

**Saída (Output):**
- **Confirmação de Envio:** Indicação de sucesso ou falha no envio.
- **Status HTTP:** 202 (Accepted), 400 (Bad Request), 500 (Internal Server Error).

**Formato de Saída:**
```json
// POST /notifications/rides/{ride_id}/driver-assigned -> 202 Accepted
{
  "message": "Notification sent successfully",
  "status": "queued",
  "notification_id": "uuid"
}
```

---

## Ollama Service

**Descrição:** Microsserviço que integra com o Ollama para fornecer capacidades de IA generativa. Pode ser usado para respostas automáticas no chat, análise de sentimentos, recomendações de rotas, ou assistência virtual para motoristas/passageiros.

**Entrada (Input):**
- **POST /ollama/generate:** Enviar um prompt para o modelo de IA.
  ```json
  {
    "model": "llama3",
    "prompt": "Gere uma mensagem automática para um passageiro informando que estou a 5 minutos de distância.",
    "context": { "driver_name": "João", "eta": 5 }
  }
  ```
- **POST /ollama/chat:** Enviar uma mensagem para um modelo conversacional (com histórico).
  ```json
  {
    "model": "llama3",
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
```json
// POST /ollama/generate -> 200 OK
{
  "response": "Olá! Estou a apenas 5 minutos de distância. Por favor, aguarde.",
  "model": "llama3",
  "created_at": "2026-06-23T10:20:00Z"
}
```

---

## Grafana Service

**Descrição:** Serviço de monitoramento e observabilidade, baseado no Grafana, que consome métricas, logs e traces dos microsserviços (via Prometheus, Loki e Tempo, respectivamente). Fornece dashboards interativos para monitoramento da saúde do sistema e performance.

**Entrada (Input):**
- **Coleta Automática:** Métricas (Prometheus) e Logs (Loki) são enviados pelos microsserviços.
- **Consultas:** Requisições HTTP (GET) para endpoints da API do Grafana (para dashboards embutidos, se necessário).
  - Ex: `GET /api/dashboards/uid/{uid}`

**Saída (Output):**
- **Dashboards:** Painéis interativos com gráficos, alertas e logs.
- **Alertas:** Notificações enviadas para canais configurados (ex: Slack, e-mail) quando métricas ultrapassam limites.
- **Dados Brutos:** Respostas JSON das consultas às fontes de dados.

**Formato de Saída (API):**
```json
// GET /api/dashboards/uid/rides-dashboard -> 200 OK
{
  "dashboard": {
    "title": "Ride Service Metrics",
    "uid": "rides-dashboard",
    "panels": [ ... ],
    "tags": ["rides", "microservices"]
  },
  "meta": { "url": "/d/rides-dashboard" }
}
```

**Dashboards Principais:**
1. **Visão Geral do Sistema:** Uso de CPU, memória, requisições por serviço, latência.
2. **Ride Service:** Número de corridas por status, tempo médio de resposta, taxa de erro.
3. **User Service:** Taxa de registro, logins, falhas de autenticação.
4. **Chat Service:** Mensagens por minuto, latência de WebSocket.
5. **Notification Service:** Taxa de sucesso no envio, fila de notificações.
6. **Logs Agregados:** Busca e visualização de logs por serviço, nível de severidade.
7. **Traces:** Rastreamento distribuído de requisições entre serviços.

---