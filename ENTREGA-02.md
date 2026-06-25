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
