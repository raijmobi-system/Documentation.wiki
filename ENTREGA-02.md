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

`GET /api/user/profile`  
Headers: `Authorization: Bearer <token>`

```json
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

`GET /rides/{ride_id}` → 200 OK

```json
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

**Descrição:** Microsserviço central para gestão de usuários (passageiros e motoristas). Gerencia cadastro, autenticação (via JWT) e perfis. 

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

`POST /users/login` → 200 OK

```json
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

**Descrição:** Microsserviço responsável pela comunicação em tempo real entre passageiros e motoristas durante uma corrida. Gerencia salas de chat (criadas automaticamente com a corrida apos ser confirmada), envio e recebimento de mensagens e histórico de conversas.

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

`POST /chat/rides/{ride_id}/messages` → 201 Created

```json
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

**Descrição:** Microsserviço responsável por enviar notificações para os usuários, com base em eventos do sistema (ex: corrida aceita).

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

`POST /notifications/rides/{ride_id}/driver-assigned` → 202 Accepted

```json
{
  "message": "Notification sent successfully",
  "status": "queued",
  "notification_id": "uuid"
}
```

---

## Ollama Service

**Descrição:** Microsserviço que integra com o Ollama para fornecer capacidades de IA generativa. 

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

`POST /ollama/generate` → 200 OK

```json
{
  "response": "Olá! Estou a apenas 5 minutos de distância. Por favor, aguarde.",
  "model": "llama3",
  "created_at": "2026-06-23T10:20:00Z"
}
```

---

## Grafana Service

**Descrição:** Serviço de monitoramento e observabilidade, baseado no Grafana, que consome métricas, logs e traces dos microsserviços (via Prometheus). Fornece dashboards interativos para monitoramento da saúde do sistema e performance.

**Entrada (Input):**
- **Coleta Automática:** Métricas (Prometheus) e Logs (Loki) são enviados pelos microsserviços.
- **Consultas:** Requisições HTTP (GET) para endpoints da API do Grafana (para dashboards embutidos, se necessário).
  - Ex: `GET /api/dashboards/uid/{uid}`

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
    "panels": [ ... ],
    "tags": ["rides", "microservices"]
  },
  "meta": { "url": "/d/rides-dashboard" }
}
```








# Relatório de Processo de Software – Projeto RaijMobi (A editar)

---

## Descrição detalhada dos serviços

## Front NEXT.JS

... ---

[![GitHub Repositories](https://img.shields.io/badge/GitHub-RaijMobi_System-181717?logo=github)](https://github.com/raijmobi-system)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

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

- **Front-end**: Next.js (React, SSR/SSG, API Routes internas) – dois frontends: um PWA e um web app.
- **API Gateway**: Kong (com plugins de autenticação JWT, rate limiting, logging, CORS).
- **Comunicação**: REST (JSON) e WebSocket (chat em tempo real e atualização de localização).
- **Autenticação**: JWT (JSON Web Tokens) emitido pelo **User Service**.
- **Observabilidade**: Grafana + Prometheus (métricas) + Loki (logs) + Tempo (tracing distribuído).
- **Mensageria**: RabbitMQ (comunicação assíncrona entre serviços).

### Microsserviços e Responsabilidades

| Serviço | Responsabilidades | Tecnologias |
|---------|-------------------|-------------|
| **Ride Service** | Ciclo de vida das corridas, cálculo de tarifas, matching motorista-passageiro, geolocalização. | Node.js / Go, PostgreSQL, Redis (cache e pub/sub) |
| **User Service** | Cadastro, login, perfis de usuário, documentos e veículos, emissão de JWT. | Node.js / Python, PostgreSQL, bcrypt |
| **Chat Service** | Mensagens em tempo real durante a corrida, salas por corrida, histórico de mensagens. | Node.js, WebSocket, Redis (pub/sub) |
| **Notification Service** | Envio de notificações push (Firebase FCM) e e-mail (SMTP). | Node.js, Firebase Admin SDK, RabbitMQ |
| **Ollama Service** | Interface com modelos de IA generativa (Llama3) para respostas automáticas e suporte. | Python, Ollama API |
| **Grafana Service** | Dashboards de monitoramento e alertas (pré-configurados). | Grafana, Prometheus, Loki, Tempo |

### Infraestrutura e Ferramentas de Apoio

- **Containerização**: Docker / Docker Compose
- **Banco de Dados**: PostgreSQL (armazenamento principal), Redis (cache e pub/sub)
- **Message Broker**: RabbitMQ
- **CI/CD**: GitHub Actions (exemplos disponíveis)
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

   Este comando inicia:
   - PostgreSQL (para microsserviços e Kong)
   - Redis
   - RabbitMQ
   - Kong (API Gateway)
   - Todos os microsserviços (Ride, User, Chat, Notification, Ollama, Grafana)
   - Front-end Next.js (na porta `3000`)

4. **Execute as migrações de banco de dados** para cada serviço:

   ```bash
   docker-compose exec user-service npm run migrate
   docker-compose exec ride-service npm run migrate
   docker-compose exec chat-service npm run migrate
   # ... para outros serviços que precisem
   ```

5. **Configure as rotas e plugins do Kong**  
   O script de inicialização está disponível no container do Kong:

   ```bash
   docker-compose exec kong sh /scripts/configure-kong.sh
   ```

   Esse script cria os serviços e rotas para `/api/v1/users`, `/api/v1/rides`, `/api/v1/chat`, `/api/v1/notifications` e aplica os plugins de JWT e rate limiting.

6. **Acesse a aplicação e ferramentas**:

   - **Front-end**: http://localhost:3000
   - **Kong Admin API**: http://localhost:8001
   - **Grafana**: http://localhost:3001 (credenciais: `admin`/`admin`)
   - **Prometheus**: http://localhost:9090
   - **RabbitMQ Management**: http://localhost:15672 (guest/guest)

### Desenvolvimento Local (sem Docker)

Cada microsserviço possui um `README` com instruções detalhadas. De forma resumida para o **User Service**:

```bash
cd services/user-service
npm install
npm run dev
```

Certifique-se de que os serviços de infraestrutura (PostgreSQL, Redis, RabbitMQ) estejam em execução e acessíveis conforme as variáveis de ambiente.

### Verificação de Saúde

Após subir o ambiente, utilize os endpoints de health check:

| Serviço | Endpoint |
|---------|----------|
| Kong | `GET http://localhost:8001/status` |
| User Service | `GET http://localhost:4001/health` |
| Ride Service | `GET http://localhost:4002/health` |
| Chat Service | `GET http://localhost:4003/health` |
| Notification Service | `GET http://localhost:4004/health` |

---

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

Cada serviço possui sua própria pasta com código-fonte, Dockerfile e configurações específicas.

---

## 5. Observabilidade e Dashboards

O **Grafana** é provisionado automaticamente com datasources do Prometheus e Loki. Os dashboards pré-configurados incluem:

1. **Visão Geral do Sistema** – CPU, memória, latência por serviço.
2. **Ride Service** – corridas por status, erro, tempo de resposta.
3. **User Service** – registros, logins, taxa de falhas.
4. **Chat Service** – mensagens por minuto, latência WebSocket.
5. **Notification Service** – taxa de envio, filas do RabbitMQ.

Acesse `http://localhost:3001` (credenciais: `admin`/`admin`) para explorar.

---

## 6. Troubleshooting

| Problema | Solução |
|----------|---------|
| **Portas em conflito** | Verifique se as portas `3000`, `3001`, `8000`, `8001`, `5432`, `6379`, `15672`, `9090` estão livres. Altere no `.env` ou no `docker-compose.yml` se necessário. |
| **Falha na conexão com banco** | Confirme as credenciais no `.env` e que o container `postgres` está saudável (`docker-compose logs postgres`). |
| **Kong não roteia requisições** | Execute novamente o script de configuração (`docker-compose exec kong sh /scripts/configure-kong.sh`). Verifique os logs com `docker-compose logs kong`. |
| **WebSocket não conecta** | Certifique-se de que o proxy reverso (Kong) está configurado para suportar upgrade de conexão (`websocket`). O script de configuração já inclui essa diretiva. |
| **Grafana não inicia** | Verifique se a porta `3001` não está ocupada. O log `docker-compose logs grafana` pode indicar erro de permissão ou configuração. |
| **Variáveis de ambiente não carregadas** | Reinicie os containers após alterar `.env`: `docker-compose down && docker-compose up -d`. |

---

## 7. Testes e CI/CD

Cada serviço possui sua própria suíte de testes (unitários, integração e e2e). Para executá-los localmente:

```bash
cd services/user-service
npm test
```

O projeto utiliza **GitHub Actions** para CI/CD, com pipelines que:

- Executam testes em cada push.
- Constroem imagens Docker.
- Realizam deploy para ambiente de staging/produção (configurável).

---

## 8. Contribuição

Este projeto segue um fluxo baseado em **branches** e **Pull Requests**:

1. **Fork** o repositório desejado e crie uma **branch** com a funcionalidade ou correção.
   ```bash
   git checkout -b feature/nova-funcionalidade
   ```

2. Siga os padrões de código (ESLint, Prettier, etc.) de cada serviço.
3. Garanta que todos os testes passem e, se possível, adicione novos testes.
4. Envie um **Pull Request** descrevendo claramente as mudanças, incluindo screenshots se for front-end.
5. Aguarde a revisão e aprovação dos mantenedores.

**Diretrizes gerais**:
- Commits semânticos (ex: `feat: add matching algorithm`).
- Documente APIs com Swagger/OpenAPI (cada serviço já contém especificações).
- Mantenha a cobertura de testes acima de 80%.

---

## 9. Licença

Este projeto é licenciado sob a **MIT License** – consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 10. Agradecimentos

Agradecemos a todos os colaboradores e à comunidade open source por tornar este projeto possível.

🚀 **Happy coding!**



---

# Relatório de Processo de Software – Projeto RaijMobi (A editar)

---

## Descrição detalhada dos serviços

## Front NEXT.JS

...
---

## 1. Introdução

O projeto RaijMobi consiste em uma plataforma de mobilidade urbana (caronas) baseada em microsserviços, composta por nove repositórios distintos que abrangem desde a interface com o usuário (front-end Next.js/Expo) até serviços de back-end (Ride, User, Chat, Notifications), gateway de API (Kong), orquestração de IA (Ollama) e observabilidade (Grafana). Este relatório documenta o processo de software adotado ao longo do desenvolvimento, descrevendo as etapas, práticas e experiências da equipe.

---

## 2. Processo de Software Adotado

A equipe optou por um processo **híbrido**, combinando elementos do **Desenvolvimento Ágil (Scrum)** com práticas de **DevOps** e **Arquitetura Orientada a Microsserviços**. A escolha justifica-se pela natureza distribuída do sistema, que exige entregas incrementais, integração contínua e monitoramento constante.

### 2.1. Ciclo de Desenvolvimento

O ciclo foi estruturado em **sprints de duas semanas**, com as seguintes cerimônias:

- **Planejamento da Sprint:** Definição de histórias de usuário e priorização com base no backlog do produto.
- **Daily Stand-ups:** Reuniões diárias de 15 minutos para alinhamento, impedimentos e progresso.
- **Revisão da Sprint:** Demonstração das funcionalidades entregues ao final de cada sprint.
- **Retrospectiva:** Análise do que funcionou bem e o que pode ser melhorado.

### 2.2. Papéis da Equipe

A equipe era composta por **três desenvolvedores** (conforme identificado nos repositórios), com papéis flexíveis:

- **Desenvolvedor Full-Stack:** Responsável por front-end e back-end, com ênfase em um ou mais microsserviços.
- **DevOps:** Responsável pela configuração do ambiente, containers (Docker), orquestração e pipeline de CI/CD.
- **Arquiteto de Soluções:** Definiu a comunicação entre microsserviços, o gateway e a estratégia de observabilidade.

---

## 3. Etapas do Processo

### 3.1. Levantamento de Requisitos e Definição da Arquitetura

A primeira etapa envolveu a identificação das funcionalidades principais da plataforma:

- Cadastro e autenticação de usuários (passageiros e motoristas).
- Solicitação, acompanhamento e finalização de corridas.
- Comunicação em tempo real entre passageiros e motoristas.
- Notificações push e por e-mail.
- Integração com IA para assistência e automação.
- Monitoramento e observabilidade do sistema.

Com base nesses requisitos, definiu-se uma **arquitetura de microsserviços**, onde cada serviço é responsável por um domínio específico e se comunica via API REST e WebSocket, com o Kong atuando como **API Gateway**.

### 3.2. Configuração do Ambiente e Infraestrutura

A equipe configurou o ambiente de desenvolvimento utilizando **Docker** e **Docker Compose** para orquestrar os serviços localmente. Cada repositório contém um `Dockerfile` e, em alguns casos, um `docker-compose.yml`. O Ollama, por exemplo, foi configurado para iniciar automaticamente.

O **Kong API Gateway** foi configurado com plugins de autenticação JWT e rate limiting, além de um arquivo de definição de rotas (`Insomnia_finalizado.yaml`) para teste e documentação.

### 3.3. Desenvolvimento dos Microsserviços

Cada microsserviço foi desenvolvido em **Python** (majoritariamente), com exceção do front-end, que utiliza **TypeScript** e **Next.js**. A comunicação entre serviços foi inicialmente testada via chamadas HTTP síncronas, evoluindo para mensageria assíncrona em funcionalidades como notificações.

#### Principais entregas por serviço:

- **Ride Service:** Implementação da lógica de criação, atualização de status e cálculo de tarifas.
- **User Service:** Cadastro, autenticação e gestão de perfis, com integração de métricas Prometheus.
- **Chat Service:** Comunicação em tempo real via WebSocket.
- **Notification Service:** Envio de notificações push e e-mail.
- **Ollama Service:** Configuração do container para execução de modelos de IA.
- **Front-end (PWA e FRONT):** Duas interfaces: uma PWA em Next.js e um front-end em Expo, ambas consumindo as APIs via Kong.

### 3.4. Integração Contínua e Observabilidade

A equipe adotou práticas de **integração contínua** com testes automatizados (embora não detalhados nos repositórios) e **monitoramento** via Prometheus e Grafana. O serviço de observabilidade (Grafana) foi planejado para consumir métricas, logs e traces de todos os microsserviços, permitindo dashboards customizados.

### 3.5. Testes e Validação

Os testes foram realizados em três níveis:

- **Testes Unitários:** Para validação de regras de negócio em cada serviço.
- **Testes de Integração:** Para verificar a comunicação entre serviços e com o gateway.
- **Testes End-to-End:** Realizados manualmente via interface do usuário e ferramentas como Insomnia.

### 3.6. Deploy e Homologação

O deploy foi planejado para ambientes containerizados, com orquestração via Kubernetes ou Docker Swarm (não explicitado nos repositórios, mas inferido pela estrutura). A equipe realizou deploys incrementais em um ambiente de homologação antes de cada release.

---

## 4. Experiências e Desafios

### 4.1. Pontos Positivos

- **Flexibilidade da Arquitetura:** A divisão em microsserviços permitiu que cada desenvolvedor atuasse em um serviço específico, reduzindo conflitos de código e acelerando o desenvolvimento.
- **Reutilização de Componentes:** O uso de um core compartilhado (`core/` em vários repositórios) facilitou a padronização de configurações e utilitários.
- **Integração com IA:** A adição do Ollama trouxe um diferencial competitivo, permitindo automação de respostas e assistência virtual.
- **Observabilidade desde o Início:** A inclusão de métricas Prometheus no User Service demonstra a preocupação com monitoramento desde as primeiras sprints.

### 4.2. Desafios Enfrentados

- **Complexidade da Comunicação entre Serviços:** Garantir a consistência de dados e a tolerância a falhas em um ambiente distribuído exigiu ajustes constantes, especialmente nas notificações.
- **Gerenciamento de Configurações:** Manter variáveis de ambiente e segredos entre os serviços foi um desafio, resolvido com o uso de arquivos `.env` e Docker secrets.
- **Curva de Aprendizado:** A equipe precisou se familiarizar com ferramentas como Kong, Prometheus e Ollama, o que demandou tempo adicional de estudo.
- **Testes em Ambientes Distribuídos:** Simular a comunicação entre todos os serviços localmente exigiu recursos significativos de máquina e ajustes finos nos containers.

### 4.3. Lições Aprendidas

- **Documentação é Fundamental:** A falta de descrições detalhadas nos repositórios dificultou a onboarding de novos membros. Recomenda-se a criação de um `README.md` abrangente para cada serviço.
- **Automatizar Testes de Integração:** Testes manuais com Insomnia são úteis, mas a automação com ferramentas como Postman/Newman ou Supertest reduziria o retrabalho.
- **Priorizar a Observabilidade:** Dashboards no Grafana devem ser configurados o mais cedo possível para detectar gargalos e falhas em produção.
- **Comunicação Assíncrona:** Para notificações e eventos de longo prazo, a adoção de mensageria (RabbitMQ ou Kafka) poderia melhorar a resiliência.

---

## 5. Conclusão

O processo de software adotado no projeto RaijMobi mostrou-se adequado para o desenvolvimento de um sistema baseado em microsserviços, combinando agilidade nas entregas com práticas de DevOps e observabilidade. A equipe conseguiu entregar um conjunto coeso de serviços, integrados via API Gateway e com suporte a IA, embora tenha enfrentado desafios típicos de arquiteturas distribuídas.

As experiências documentadas neste relatório servem como base para futuras iterações, com ênfase na melhoria da documentação, automação de testes e evolução da infraestrutura para ambientes de produção.

---

**Equipe RaijMobi**  
*Junho de 2026*