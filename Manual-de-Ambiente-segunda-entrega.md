## Manual de Ambiente 

### 1. Propósito do Sistema

A **RaijMobi** é uma plataforma completa de mobilidade urbana que conecta passageiros e motoristas, permitindo a solicitação de corridas, acompanhamento em tempo real, comunicação via chat, notificações push e monitoramento da saúde de todo o ecossistema. A arquitetura é baseada em **microsserviços** orquestrados por um **API Gateway** (Kong), garantindo escalabilidade, segurança e observabilidade.

### 2. Repositórios do Projeto

Cada microsserviço possui seu próprio repositório e deve ser clonado e buildado individualmente:

| Serviço/Componente | Repositório |
|-------------------|-------------|
| Front-end (Next.js) | [RAIJMOBI-FRONT](https://github.com/raijmobi-system/RAIJMOBI-FRONT) |
| API Gateway (Kong) | [RaijMobi-Kong-Api-Gateway](https://github.com/raijmobi-system/RaijMobi-Kong-Api-Gateway) |
| Ride Service      | [RaijMobi-Ride-Service](https://github.com/raijmobi-system/RaijMobi-Ride-Service) |
| User Service      | [RaijMobi-User-Service](https://github.com/raijmobi-system/RaijMobi-User-Service) |
| Chat Service      | [RaijMobi-Chat-Service](https://github.com/raijmobi-system/RaijMobi-Chat-Service) |
| Notification Service | [RaijMobi-Notifications-Service](https://github.com/raijmobi-system/RaijMobi-Notifications-Service) |
| Ollama Service    | [RaijMobi-Ollama](https://github.com/raijmobi-system/RaijMobi-Ollama) |
| Observabilidade (Grafana) | [Raijimobi-observabilidade-grafana](https://github.com/raijmobi-system/Raijimobi-observabilidade-grafana) |

---

### 3. Detalhes de Tecnologias (Geral)

- **Front-end**: Next.js.
- **API Gateway**: Kong (com plugins de autenticação JWT, rate limiting, logging, CORS).
- **Comunicação**: REST e WebSocket.
- **Autenticação**: JWT (JSON Web Tokens) emitido pelo **User Service** + Google Auth.
- **Observabilidade**: Grafana + Prometheus + Loki.
- **Mensageria**: Kafka (comunicação assíncrona).
- **Banco de Dados**: PostgreSQL (cada serviço com seu próprio banco/schema).

---

### 4. Pré-requisitos para Deploy

Antes de iniciar o deploy de qualquer microsserviço, certifique-se de que o ambiente possui:

- **Docker** (versão 20.10+) e **Docker Compose** (versão 2.0+) instalados.
- **Git** para clonar os repositórios.
- Portas disponíveis no host (mapeamento padronizado):
  - `8000-8004` para os microsserviços (ex: Ride em `8004`, User em `8001`, etc.)
  - `5432` para PostgreSQL (ou outras portas, se configurado)
  - `9092` para Kafka
  - `8001` para Kong Admin API, `8000` para Kong Proxy
  - `3000` para o Frontend Next.js
  - `3001` para Grafana
  - `11434` para Ollama

---

### 5. Passo a Passo para Deploy (Build por Microsserviço)

O deploy é realizado **entrando em cada diretório do microsserviço** e executando o build da imagem Docker, seguido pela inicialização dos containers.

#### 5.1. Criar a Rede Compartilhada (Obrigatório)

Todos os microsserviços devem estar na mesma rede Docker para se comunicarem. Crie-a manualmente antes de qualquer deploy:

```bash
docker network create raijmobi-network
```

#### 5.2. Deploy da Infraestrutura Base (PostgreSQL, Kafka, Redis)

Alguns serviços (como o **Ride Service** e **User Service**) possuem dependências de infraestrutura (banco de dados, message broker). Essas dependências estão definidas no `docker-compose.yml` de cada serviço.

**Exemplo – Deploy do Ride Service (inclui Postgres e Kafka):**

```bash
# 1. Clone o repositório
git clone https://github.com/raijmobi-system/RaijMobi-Ride-Service.git
cd RaijMobi-Ride-Service

# 2. Configure as variáveis de ambiente (crie um arquivo .env)
nano .env
# Edite o .env com as credenciais desejadas (STRIPE_SECRET_KEY, DB_PASSWORD, etc.)

# 3. Build e inicie todos os containers definidos no docker-compose.yml
docker-compose up --build -d
```


#### 5.3. Deploy dos Demais Microsserviços

Repita o processo para cada serviço, na ordem recomendada:

1. **User Service** (gerencia autenticação e perfis):
   ```bash
   git clone https://github.com/raijmobi-system/RaijMobi-User-Service.git
   cd RaijMobi-User-Service
   nano .env
   docker-compose up --build -d
   ```

2. **Ollama Service** (IA generativa – dependência do Ride):
   ```bash
   git clone https://github.com/raijmobi-system/RaijMobi-Ollama.git
   cd RaijMobi-Ollama
   docker build -t raijmobi-ollama .
   docker run -d --name ollama-service --network raijmobi-network -p 11434:11434 raijmobi-ollama
   ```
   *(Se o Ollama possuir docker-compose, use-o; caso contrário, faça o build e run manual)*

3. **Chat Service** (WebSocket e histórico):
   ```bash
   git clone https://github.com/raijmobi-system/RaijMobi-Chat-Service.git
   cd RaijMobi-Chat-Service
   docker-compose up --build -d
   ```

4. **Notification Service**:
   ```bash
   git clone https://github.com/raijmobi-system/RaijMobi-Notifications-Service.git
   cd RaijMobi-Notifications-Service
   docker-compose up --build -d
   ```

5. **Kong API Gateway** (deve ser o último, pois depende dos serviços estarem rodando para configurar as rotas):
   ```bash
   git clone https://github.com/raijmobi-system/RaijMobi-Kong-Api-Gateway.git
   cd RaijMobi-Kong-Api-Gateway
   docker-compose up --build -d
   ```

6. **Frontend (Next.js)**:
   ```bash
   git clone https://github.com/raijmobi-system/RAIJMOBI-FRONT.git
   cd RAIJMOBI-FRONT
   docker build -t raijmobi-frontend .
   docker run -d --name frontend-app --network raijmobi-network -p 3000:3000 raijmobi-frontend
   ```
