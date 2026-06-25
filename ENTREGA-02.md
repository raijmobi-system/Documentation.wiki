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

# Visões Arquiteturais do Sistema RaijMobi

## Introdução
Este documento descreve a arquitetura do sistema RaijMobi sob duas perspectivas complementares:

1. **Visão Funcional**: Demonstra como as funcionalidades do sistema são entregues aos usuários, mapeando casos de uso, fluxos de trabalho e a interação entre os microsserviços para atender aos requisitos de negócio.
2. **Visão de Desenvolvimento**: Detalha a organização estática do software, incluindo estrutura de diretórios, camadas, padrões de projeto, gerenciamento de dependências e o ambiente de build/implantação.

Essas visões foram elaboradas com base nos diagramas C4 (Contexto, Containers e Componentes) já modelados, nos requisitos funcionais/não funcionais e nas regras de negócio definidas.

---

## 1. Visão Funcional (Functional View)

### 1.1. Objetivo
A visão funcional tem como objetivo descrever como o sistema RaijMobi atende aos seus requisitos funcionais do ponto de vista do usuário final (passageiros, motoristas e administradores). Ela evidencia o fluxo de trabalho para as principais operações e como os microsserviços colaboram para executá-las.

### 1.2. Atores do Sistema
- **Usuário Genérico (Não Autenticado)**: Realiza cadastro e login.
- **Passageiro**: Busca caronas, solicita vagas, acompanha status, participa de chats e visualiza histórico.
- **Motorista**: Oferece caronas, gerencia solicitações, define preços e gerencia veículos.
- **Administrador**: Acessa o módulo de auditoria (logs) e monitora métricas no Grafana.

### 1.3. Diagrama de Casos de Uso (Macro)
Para ilustrar a interação dos atores com o sistema, utilizamos um fluxograma que agrupa as principais funcionalidades por perfil:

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
e diagrama mostra como os dados fluem entre os atores, o frontend, o API Gateway e os microsserviços, incluindo as interações com bancos e sistemas externos.

Unable to render rich display

Parse error on line 3:
... U[Usuário<br/>(Passageiro/Motorist
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart LR
    subgraph Atores
        U[Usuário<br/>(Passageiro/Motorista)]
        ADM[Administrador]
    end

    subgraph Frontend
        FW[Frontend Next.js]
    end

    subgraph Gateway
        K[API Gateway Kong]
    end

    subgraph Microsserviços
        US[User Service]
        RS[Ride Service]
        CS[Chat Service]
        NS[Notification Service]
        OS[Ollama Service]
    end

    subgraph Infra
        PG[(PostgreSQL)]
        RD[(Redis)]
        KF[Kafka]
        PR[Prometheus]
        GF[Grafana]
    end

    subgraph Externos
        OLL[Ollama API]
        EMAIL[Serviço de Email]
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
2. Fluxos de Sequência por Cenário
2.1. Cadastro e Login de Usuário

2.2. Oferta de Carona (Motorista)

2.3. Solicitação de Vaga (Passageiro) – detalhado (já apresentado, mantido aqui para completude)

2.4. Aceite/Recusa de Solicitação pelo Motorista

2.5. Envio de Mensagem no Chat (em tempo real)

3. Fluxos de Atividade (Regras de Negócio)
3.1. Cancelamento de Reserva pelo Passageiro (RN06)
Unable to render rich display

Parse error on line 8:
...alizar status para "canceled"] G -->
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'STR'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart TD
    A[Passageiro solicita cancelamento] --> B{Ride está confirmada?}
    B -->|Sim| C[Verificar horário de saída]
    B -->|Não| D[Cancelamento imediato]
    C --> E{Antes do horário de saída?}
    E -->|Sim| F[Liberar vaga]
    E -->|Não| G[Cancelamento tardio: aplicar advertência]
    F --> H[Atualizar status para "canceled"]
    G --> H
    H --> I[Publicar evento ride_canceled]
    I --> J[Notificar motorista]
3.2. Bloqueio Automático no Horário de Saída (RN05)
Unable to render rich display

Parse error on line 6:
...lterar status para "em viagem"] F --
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'STR'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart TD
    A[Agendamento da carona] --> B[Verificar horário de saída]
    B --> C{Horário atual >= horário de saída?}
    C -->|Não| D[Permitir novas solicitações]
    C -->|Sim| E[Bloquear novas solicitações]
    E --> F[Alterar status para "em viagem"]
    F --> G[Publicar evento ride_started]
    G --> H[Notificar passageiros]
3.3. Processo de Auditoria Transacional (RN11)
Unable to render rich display

Parse error on line 4:
... registro de evento (JSON, campos altera
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart TD
    A[Operação CRUD em entidade monitorada] --> B[Disparar sinal de auditoria]
    B --> C[Capturar metadados: usuário, IP, URL]
    C --> D[Criar registro de evento (JSON, campos alterados)]
    D --> E[Iniciar transação de banco de dados]
    E --> F[Salvar entidade original]
    F --> G[Salvar evento de auditoria]
    G --> H{Ambos salvos com sucesso?}
    H -->|Sim| I[Commit na transação]
    H -->|Não| J[Rollback da transação]
    I --> K[Registro imutável persistido]
    J --> L[Operação cancelada, sem logs]
4. Fluxo de Colaboração entre Microsserviços (Eventos Kafka)
Este diagrama mostra como os eventos fluem assincronamente e quais serviços reagem a cada um.

Unable to render rich display

Parse error on line 38:
...3 -->|consome| CS "cria sala de chat"
-----------------------^
Expecting 'SEMI', 'NEWLINE', 'SPACE', 'EOF', 'AMP', 'COLON', 'START_LINK', 'LINK', 'LINK_ID', 'DOWN', 'DEFAULT', 'NUM', 'COMMA', 'NODE_STRING', 'BRKT', 'MINUS', 'MULT', 'UNICODE_TEXT', got 'STR'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart LR
    subgraph "Publicadores"
        RS[Ride Service]
        US[User Service]
    end

    subgraph "Kafka Tópicos"
        T1[ride_created]
        T2[ride_requested]
        T3[ride_accepted]
        T4[ride_started]
        T5[ride_completed]
        T6[ride_canceled]
        T7[user_registered]
    end

    subgraph "Consumidores"
        NS[Notification Service]
        CS[Chat Service]
        AS[Audit Service]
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

    T3 -->|consome| CS  "cria sala de chat"
    T4 -->|consome| CS  "ativa sala"
    T5 -->|consome| CS  "arquiva sala"

    T1 -->|consome| AS
    T2 -->|consome| AS
    T3 -->|consome| AS
    T4 -->|consome| AS
    T5 -->|consome| AS
    T6 -->|consome| AS
    T7 -->|consome| AS
5. Fluxo de Auditoria e Monitoramento
5.1. Auditoria de Operações CRUD
Unable to render rich display

Parse error on line 5:
...E[Operação no banco (CRUD)] E --> F[
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart TD
    A[Requisição HTTP] --> B[Middleware de Auditoria]
    B --> C[Extrair token JWT, IP, URL]
    C --> D[Associar ao usuário autenticado]
    D --> E[Operação no banco (CRUD)]
    E --> F[Disparar signal pós-salvar]
    F --> G[Criar CRUDEvent]
    G --> H[Salvar na tabela de auditoria]
    H --> I[Registro imutável persistido]
5.2. Monitoramento de Métricas e Alertas
Unable to render rich display

Parse error on line 13:
...eus] L[Loki (logs)] end
----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart LR
    subgraph "Serviços"
        S1[User Service]
        S2[Ride Service]
        S3[Chat Service]
        S4[Notification Service]
        S5[Ollama Service]
        S6[Kong Gateway]
    end

    subgraph "Coleta"
        P[Prometheus]
        L[Loki (logs)]
    end

    subgraph "Visualização"
        G[Grafana]
    end

    subgraph "Alertas"
        A[Alertmanager]
        SL[Slack/Email]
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
6. Fluxo de Integração com IA (Ollama Service)

7. Fluxo de Notificações (Push e Email)
Unable to render rich display

Parse error on line 2:
...ento no sistema<br/>(ex: ride_accepted)]
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart TD
    A[Evento no sistema<br/>(ex: ride_accepted)] --> B[Kafka consome evento]
    B --> C[Notification Service processa]
    C --> D{Tipo de notificação}
    D -->|Push| E[Enviar notificação push via FCM]
    D -->|Email| F[Enviar e-mail via SMTP]
    E --> G[Registrar status de envio]
    F --> G
    G --> H[Atualizar tabela de notificações]
    H --> I[Retornar confirmação]
8. Resumo dos Diagramas
Diagrama	Propósito
Fluxo de Dados Geral	Visão macro de todo o ecossistema, mostrando interações entre atores, serviços e infraestrutura.
Sequência: Cadastro/Login	Detalha o processo de registro e autenticação.
Sequência: Oferta de Carona	Mostra como o motorista publica uma carona, com validações de veículo e regras de negócio.
Sequência: Solicitação de Vaga	Fluxo completo desde a busca até a solicitação, com notificação assíncrona ao motorista.
Sequência: Aceite/Recusa	Motorista gerencia solicitações; após aceite, dispara criação de chat e notificação.
Sequência: Chat	Comunicação em tempo real via WebSocket, com persistência em Redis e PostgreSQL.
Atividade: Cancelamento	Aplica a RN06 (liberação de vaga) e RN09 (advertências).
Atividade: Bloqueio de Solicitações	Aplica a RN05 ao atingir o horário de saída.
Atividade: Auditoria Transacional	Demonstra a consistência (RN11) – commit ou rollback da operação + log.
Colaboração Kafka	Mostra quais eventos são publicados e quais serviços consomem, evidenciando o desacoplamento.
Auditoria e Monitoramento	Fluxo de captura de logs, métricas e alertas para observabilidade.
Integração com IA	Como o Ollama Service se comunica com a API externa e retorna respostas.
Notificações	Processamento de push e email a partir de eventos do Kafka.
Observação: O Chat Service também consome eventos do Kafka para criar automaticamente uma sala de chat assim que a solicitação for confirmada pelo motorista.

1.5. Matriz de Funcionalidades x Serviços
Funcionalidade Principal	Serviço Responsável	Ações Realizadas
Cadastro e Login	User Service	Validação de credenciais, emissão de JWT, registro de novos usuários.
Gerenciamento de Perfil	User Service	CRUD de dados pessoais, veículos e documentos.
Oferta de Carona	Ride Service	Criação, atualização e desativação de corridas; matching básico.
Busca e Solicitação	Ride Service	Filtros de busca, gerenciamento de solicitações (status: pending, accepted, rejected).
Cálculo de Tarifa	Ride Service	Cálculo baseado em distância e tempo (via GeolocationClient).
Chat em Tempo Real	Chat Service	Criação de salas, envio/recebimento de mensagens via WebSocket.
Notificações	Notification Service	Envio de e-mails e push para motoristas/passageiros.
Respostas Automáticas (IA)	Ollama Service	Geração de mensagens automáticas baseadas em prompts.
Auditoria e Logs	Todos os Serviços (camada transversal)	Registro de eventos CRUD e tokens revogados em tabela central.
Monitoramento	Prometheus + Grafana	Coleta de métricas e exibição de dashboards.
2. Visão de Desenvolvimento (Development View)
2.1. Objetivo
A visão de desenvolvimento descreve a organização do código-fonte, a estrutura de diretórios, os padrões de projeto adotados e as práticas de build e deploy. Ela é essencial para desenvolvedores que precisam dar manutenção, testar ou estender o sistema.

2.2. Estrutura de Diretórios (Monorepo)
O projeto está organizado em um monorepo para facilitar a gestão de múltiplos serviços e o compartilhamento de configurações comuns (ex: docker-compose).

raijmobi-monorepo/
├── .github/                         # Workflows de CI/CD (GitHub Actions)
├── docker-compose.yml               # Orquestração local de todos os containers
├── .env.example                     # Variáveis de ambiente de exemplo
├── README.md
│
├── frontend/                        # Aplicação Next.js (PWA)
│   ├── public/                      # Arquivos estáticos
│   ├── src/
│   │   ├── app/                     # App Router (páginas e layouts)
│   │   │   ├── api/                 # API Routes (Next.js)
│   │   │   ├── dashboard/           # Páginas do usuário
│   │   │   └── auth/                # Páginas de login/cadastro
│   │   ├── components/              # Componentes reutilizáveis (UI)
│   │   ├── services/                # Clientes HTTP para consumir os microsserviços via Kong
│   │   └── utils/                   # Helpers (validações, tokens)
│   ├── Dockerfile
│   └── package.json
│
├── services/
│   ├── user-service/                # Serviço de Usuário (Django)
│   │   ├── src/
│   │   │   ├── core/                # Configurações do projeto Django
│   │   │   ├── apps/
│   │   │   │   ├── accounts/        # Modelos e endpoints de User e Vehicle
│   │   │   │   ├── authentication/  # Lógica de JWT e OAuth
│   │   │   │   └── audit/           # Camada de auditoria (transversal)
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── ride-service/                # Serviço de Corridas (Django)
│   │   ├── src/
│   │   │   ├── apps/
│   │   │   │   ├── rides/           # Modelos e endpoints de Ride
│   │   │   │   ├── matching/        # Lógica de matching motorista-passageiro
│   │   │   │   └── geolocation/     # Client HTTP para API de mapas
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── chat-service/                # Serviço de Chat (Django + Channels)
│   │   ├── src/
│   │   │   ├── apps/
│   │   │   │   ├── chat/            # Models de Message e Room
│   │   │   │   └── consumers/       # WebSocket consumers
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── notification-service/        # Serviço de Notificações (Django)
│   │   ├── src/
│   │   │   ├── apps/
│   │   │   │   ├── notifications/   # Models e lógica de envio (Push, Email)
│   │   │   │   └── consumers/       # Kafka consumers para eventos de Ride
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── ollama-service/              # Serviço de IA (Python / Flask)
│   │   ├── app.py                   # Endpoints REST para geração de texto
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   └── grafana/                     # Configuração do Grafana (provisioning)
│       ├── provisioning/
│       │   ├── datasources/         # Conexão com Prometheus
│       │   └── dashboards/          # Dashboards JSON definidos como código
│       └── Dockerfile
│
└── kong/                            # Configuração do API Gateway
    ├── scripts/
    │   └── configure-kong.sh        # Script para registrar rotas e plugins
    ├── plugins/                     # Plugins customizados (se houver)
    └── kong.yml                     # Declarative config (deck)
2.3. Organização de Camadas (Padrão por Serviço)
Cada microsserviço baseado em Django segue uma arquitetura de camadas bem definida:

Apresentação (Presentation Layer):

Responsabilidade: Endpoints REST (Views/ViewSets no Django REST Framework) e consumidores WebSocket (Django Channels).
Arquivos: views.py, consumers.py, urls.py.
Negócio (Business/Service Layer):

Responsabilidade: Lógica de negócio, validações, orquestração de fluxos.
Arquivos: services.py (ou lógica dentro de models.py e serializers.py conforme estratégia).
Persistência (Data Access Layer):

Responsabilidade: Comunicação com o PostgreSQL (ORM Django) e Cache (Redis).
Arquivos: models.py, repositories.py (se houver abstração).
Integração (Integration Layer):

Responsabilidade: Comunicação com sistemas externos (API de Mapas, Kafka, outros microsserviços via HTTP).
Arquivos: clients/, producers.py, consumers.py.
2.4. Padrões de Projeto Utilizados
Padrão	Aplicação no Projeto
API Gateway	Kong centraliza autenticação, rate limiting e roteamento para os microsserviços.
Microsserviços (Domain-Driven Design)	Cada serviço (User, Ride, Chat, etc.) possui seu próprio domínio e banco de dados (schemas separados).
Event-Driven Architecture	Uso do Kafka para comunicação assíncrona (ex: Ride Service publica eventos; Notification e Chat consomem).
Repository Pattern	Utilizado nos serviços para abstrair o acesso ao PostgreSQL, facilitando testes e mudanças de banco.
Observer / Signals	No Django, usamos signals para disparar auditoria e eventos ao salvar modelos.
Camada de Auditoria Transversal (Cross-Cutting)	Middleware e mixins que interceptam requisições e operações de banco para registrar logs imutáveis.
Containerização	Docker e Docker Compose para padronizar ambientes de desenvolvimento, teste e produção.
2.5. Gerenciamento de Dependências e Build
Python: Cada serviço Django possui seu próprio requirements.txt para isolar dependências. Algumas bibliotecas comuns (ex: django-audit-log, kafka-python) são versionadas centralmente via referência no docker-compose.yml.
Node.js: O frontend Next.js utiliza package.json e package-lock.json.
CI/CD: O GitHub Actions está configurado para:
Rodar testes unitários e de integração em cada PR.
Construir as imagens Docker.
Publicar as imagens no registry (ex: Docker Hub ou GHCR).
Realizar deploy automático (em ambiente de staging) após merge na branch main.
2.6. Considerações de Desenvolvimento (Boas Práticas)
Testes Automatizados: Cada serviço possui testes unitários (pytest) e testes de integração (com banco de dados de memória ou containers).
Versionamento de API: Todas as APIs seguem o padrão /api/v1/ para permitir evolução futura sem quebrar clientes.
Documentação Interativa: O Django REST Framework gera automaticamente a documentação Swagger/OpenAPI para cada serviço, que é agregada pelo Kong (ou acessível via /docs).
Logs Estruturados: Os serviços emitem logs no formato JSON para serem facilmente ingeridos pelo Loki/Grafana.
2.7. Diagrama de Desenvolvimento – Camadas de um Microsserviço
Para exemplificar a organização interna, abaixo está o diagrama das camadas que compõem um microsserviço baseado em Django, como o Ride Service. Cada camada possui responsabilidades bem definidas e se comunica com as demais de forma controlada.

Unable to render rich display

Parse error on line 15:
...G[APIs Externas<br/>(ex: Geolocalização)
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart TB
    subgraph "Microsserviço (ex: Ride Service)"
        direction TB
        A["Camada de Apresentação<br/>(REST Controllers / WebSocket Consumers)"]
        B["Camada de Negócio<br/>(Service Layer, Validações, Regras de Negócio)"]
        C["Camada de Persistência<br/>(Repositories, Django ORM, Models)"]
        D["Camada de Integração<br/>(Kafka Producers/Consumers, HTTP Clients)"]
        
        A -->|Chama| B
        B -->|Persiste e Consulta| C
        B -->|Publica/Consome Eventos e Chama APIs Externas| D
        
        C -->|Leitura/Escrita| E[(PostgreSQL)]
        D -->|Produz/Consome| F[Kafka]
        D -->|Requisições HTTP| G[APIs Externas<br/>(ex: Geolocalização)]
    end
    
    subgraph "Infraestrutura Compartilhada"
        H[API Gateway (Kong)]
        I[Redis (Cache/Sessões)]

### 1.5. Matriz de Funcionalidades x Serviços

| Funcionalidade Principal | Serviço Responsável | Ações Realizadas |
| :--- | :--- | :--- |
| Cadastro e Login | User Service | Validação de credenciais, emissão de JWT, registro de novos usuários. |
| Gerenciamento de Perfil | User Service | CRUD de dados pessoais, veículos e documentos. |
| Oferta de Carona | Ride Service | Criação, atualização e desativação de corridas; matching básico. |
| Busca e Solicitação | Ride Service | Filtros de busca, gerenciamento de solicitações (status: pending, accepted, rejected). |
| Cálculo de Tarifa | Ride Service | Cálculo baseado em distância e tempo (via GeolocationClient). |
| Chat em Tempo Real | Chat Service | Criação de salas, envio/recebimento de mensagens via WebSocket. |
| Notificações | Notification Service | Envio de e-mails e push para motoristas/passageiros. |
| Respostas Automáticas (IA) | Ollama Service | Geração de mensagens automáticas baseadas em prompts. |
| Auditoria e Logs | Todos os Serviços (camada transversal) | Registro de eventos CRUD e tokens revogados em tabela central. |
| Monitoramento | Prometheus + Grafana | Coleta de métricas e exibição de dashboards. |

---

## 2. Visão de Desenvolvimento (Development View)

### 2.1. Objetivo
A visão de desenvolvimento descreve a organização do código-fonte, a estrutura de diretórios, os padrões de projeto adotados e as práticas de build e deploy. Ela é essencial para desenvolvedores que precisam dar manutenção, testar ou estender o sistema.

### 2.2. Estrutura de Diretórios (Monorepo)
O projeto está organizado em um **monorepo** para facilitar a gestão de múltiplos serviços e o compartilhamento de configurações comuns (ex: docker-compose).

```
raijmobi-monorepo/
├── .github/                         # Workflows de CI/CD (GitHub Actions)
├── docker-compose.yml               # Orquestração local de todos os containers
├── .env.example                     # Variáveis de ambiente de exemplo
├── README.md
│
├── frontend/                        # Aplicação Next.js (PWA)
│   ├── public/                      # Arquivos estáticos
│   ├── src/
│   │   ├── app/                     # App Router (páginas e layouts)
│   │   │   ├── api/                 # API Routes (Next.js)
│   │   │   ├── dashboard/           # Páginas do usuário
│   │   │   └── auth/                # Páginas de login/cadastro
│   │   ├── components/              # Componentes reutilizáveis (UI)
│   │   ├── services/                # Clientes HTTP para consumir os microsserviços via Kong
│   │   └── utils/                   # Helpers (validações, tokens)
│   ├── Dockerfile
│   └── package.json
│
├── services/
│   ├── user-service/                # Serviço de Usuário (Django)
│   │   ├── src/
│   │   │   ├── core/                # Configurações do projeto Django
│   │   │   ├── apps/
│   │   │   │   ├── accounts/        # Modelos e endpoints de User e Vehicle
│   │   │   │   ├── authentication/  # Lógica de JWT e OAuth
│   │   │   │   └── audit/           # Camada de auditoria (transversal)
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── ride-service/                # Serviço de Corridas (Django)
│   │   ├── src/
│   │   │   ├── apps/
│   │   │   │   ├── rides/           # Modelos e endpoints de Ride
│   │   │   │   ├── matching/        # Lógica de matching motorista-passageiro
│   │   │   │   └── geolocation/     # Client HTTP para API de mapas
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── chat-service/                # Serviço de Chat (Django + Channels)
│   │   ├── src/
│   │   │   ├── apps/
│   │   │   │   ├── chat/            # Models de Message e Room
│   │   │   │   └── consumers/       # WebSocket consumers
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── notification-service/        # Serviço de Notificações (Django)
│   │   ├── src/
│   │   │   ├── apps/
│   │   │   │   ├── notifications/   # Models e lógica de envio (Push, Email)
│   │   │   │   └── consumers/       # Kafka consumers para eventos de Ride
│   │   │   ├── requirements.txt
│   │   │   └── manage.py
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   ├── ollama-service/              # Serviço de IA (Python / Flask)
│   │   ├── app.py                   # Endpoints REST para geração de texto
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── entrypoint.sh
│   │
│   └── grafana/                     # Configuração do Grafana (provisioning)
│       ├── provisioning/
│       │   ├── datasources/         # Conexão com Prometheus
│       │   └── dashboards/          # Dashboards JSON definidos como código
│       └── Dockerfile
│
└── kong/                            # Configuração do API Gateway
    ├── scripts/
    │   └── configure-kong.sh        # Script para registrar rotas e plugins
    ├── plugins/                     # Plugins customizados (se houver)
    └── kong.yml                     # Declarative config (deck)
```

### 2.3. Organização de Camadas (Padrão por Serviço)
Cada microsserviço baseado em Django segue uma arquitetura de camadas bem definida:

1.  **Apresentação (Presentation Layer)**:
    - *Responsabilidade*: Endpoints REST (Views/ViewSets no Django REST Framework) e consumidores WebSocket (Django Channels).
    - *Arquivos*: `views.py`, `consumers.py`, `urls.py`.

2.  **Negócio (Business/Service Layer)**:
    - *Responsabilidade*: Lógica de negócio, validações, orquestração de fluxos.
    - *Arquivos*: `services.py` (ou lógica dentro de `models.py` e `serializers.py` conforme estratégia).

3.  **Persistência (Data Access Layer)**:
    - *Responsabilidade*: Comunicação com o PostgreSQL (ORM Django) e Cache (Redis).
    - *Arquivos*: `models.py`, `repositories.py` (se houver abstração).

4.  **Integração (Integration Layer)**:
    - *Responsabilidade*: Comunicação com sistemas externos (API de Mapas, Kafka, outros microsserviços via HTTP).
    - *Arquivos*: `clients/`, `producers.py`, `consumers.py`.

### 2.4. Padrões de Projeto Utilizados

| Padrão | Aplicação no Projeto |
| :--- | :--- |
| **API Gateway** | Kong centraliza autenticação, rate limiting e roteamento para os microsserviços. |
| **Microsserviços (Domain-Driven Design)** | Cada serviço (User, Ride, Chat, etc.) possui seu próprio domínio e banco de dados (schemas separados). |
| **Event-Driven Architecture** | Uso do Kafka para comunicação assíncrona (ex: Ride Service publica eventos; Notification e Chat consomem). |
| **Repository Pattern** | Utilizado nos serviços para abstrair o acesso ao PostgreSQL, facilitando testes e mudanças de banco. |
| **Observer / Signals** | No Django, usamos signals para disparar auditoria e eventos ao salvar modelos. |
| **Camada de Auditoria Transversal (Cross-Cutting)** | Middleware e mixins que interceptam requisições e operações de banco para registrar logs imutáveis. |
| **Containerização** | Docker e Docker Compose para padronizar ambientes de desenvolvimento, teste e produção. |

### 2.5. Gerenciamento de Dependências e Build
- **Python**: Cada serviço Django possui seu próprio `requirements.txt` para isolar dependências. Algumas bibliotecas comuns (ex: `django-audit-log`, `kafka-python`) são versionadas centralmente via referência no `docker-compose.yml`.
- **Node.js**: O frontend Next.js utiliza `package.json` e `package-lock.json`.
- **CI/CD**: O GitHub Actions está configurado para:
  - Rodar testes unitários e de integração em cada PR.
  - Construir as imagens Docker.
  - Publicar as imagens no registry (ex: Docker Hub ou GHCR).
  - Realizar deploy automático (em ambiente de staging) após merge na branch `main`.

### 2.6. Considerações de Desenvolvimento (Boas Práticas)
1. **Testes Automatizados**: Cada serviço possui testes unitários (pytest) e testes de integração (com banco de dados de memória ou containers).
2. **Versionamento de API**: Todas as APIs seguem o padrão `/api/v1/` para permitir evolução futura sem quebrar clientes.
3. **Documentação Interativa**: O Django REST Framework gera automaticamente a documentação Swagger/OpenAPI para cada serviço, que é agregada pelo Kong (ou acessível via /docs).
4. **Logs Estruturados**: Os serviços emitem logs no formato JSON para serem facilmente ingeridos pelo Loki/Grafana.

---

## 2.7. Diagrama de Desenvolvimento – Camadas de um Microsserviço

Para exemplificar a organização interna, abaixo está o diagrama das camadas que compõem um microsserviço baseado em Django, como o **Ride Service**. Cada camada possui responsabilidades bem definidas e se comunica com as demais de forma controlada.

```mermaid
flowchart TB
    subgraph "Microsserviço (ex: Ride Service)"
        direction TB
        A["Camada de Apresentação<br/>(REST Controllers / WebSocket Consumers)"]
        B["Camada de Negócio<br/>(Service Layer, Validações, Regras de Negócio)"]
        C["Camada de Persistência<br/>(Repositories, Django ORM, Models)"]
        D["Camada de Integração<br/>(Kafka Producers/Consumers, HTTP Clients)"]
        
        A -->|Chama| B
        B -->|Persiste e Consulta| C
        B -->|Publica/Consome Eventos e Chama APIs Externas| D
        
        C -->|Leitura/Escrita| E[(PostgreSQL)]
        D -->|Produz/Consome| F[Kafka]
        D -->|Requisições HTTP| G[APIs Externas<br/>(ex: Geolocalização)]
    end
    
    subgraph "Infraestrutura Compartilhada"
        H[API Gateway (Kong)]
        I[Redis (Cache/Sessões)]
        J[Prometheus + Grafana]
    end

    A -->|Recebe requisições via| H
    B -->|Armazena cache| I
    B -.->|Expõe métricas| J
    D -.->|Expõe métricas| J
    C -.->|Expõe métricas| J
```

### Descrição do Diagrama:

- **Camada de Apresentação**: Expõe os endpoints REST (via Django REST Framework) e os consumidores WebSocket (Django Channels). Recebe requisições do API Gateway (Kong) e as repassa para a camada de negócio.
- **Camada de Negócio**: Contém a lógica central do serviço, como cálculo de tarifas, matching de motoristas, validações de estado e orquestração de fluxos. Ela depende das camadas de persistência e integração.
- **Camada de Persistência**: Abstrai o acesso ao banco de dados PostgreSQL usando o ORM do Django e, quando necessário, o Redis para cache de sessões e tokens. Segue o padrão Repository para facilitar testes e possíveis migrações.
- **Camada de Integração**: Gerencia a comunicação assíncrona via Kafka (produzindo eventos como `ride_requested` e consumindo eventos de outros serviços) e chamadas síncronas a sistemas externos (como APIs de geolocalização para cálculo de distância).

**Infraestrutura Compartilhada**: todos os microsserviços interagem com o Kong (roteamento e segurança), Redis (cache) e Prometheus/Grafana (observabilidade). Essa separação garante que cada serviço mantenha seu domínio, mas utilize recursos comuns de forma padronizada.

---

## 3. Conclusão

As visões funcional e de desenvolvimento aqui apresentadas, juntamente com os diagramas C4 previamente modelados, oferecem uma compreensão abrangente do sistema RaijMobi.

- A **visão funcional** valida que os requisitos de negócio são atendidos por meio de uma arquitetura de microsserviços colaborativa, onde o Kong orquestra as chamadas síncronas e o Kafka lida com os fluxos assíncronos (notificações e chat).
- A **visão de desenvolvimento** fornece um roteiro claro para a equipe de engenharia, detalhando a estrutura do repositório, as camadas de código e as práticas de DevOps que garantem agilidade e qualidade no ciclo de vida do software.

Essas visões são artefatos vivos e devem ser atualizadas conforme o sistema evolui, servindo como fonte única de verdade para todos os envolvidos no projeto.


