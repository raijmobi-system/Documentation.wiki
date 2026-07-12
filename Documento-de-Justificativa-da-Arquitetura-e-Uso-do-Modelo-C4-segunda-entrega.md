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

- **Atores**: Usuário (passageiro/motorista).
- **Sistemas externos**: Ollama API (modelo de IA), Serviço de E-mail (SMTP).
- **Sistema RaijMobi**: representado como uma única entidade que oferece funcionalidades de mobilidade.

**Diagrama de Contexto (C4):**

```mermaid
C4Context
  title Diagrama de Contexto - Sistema RaijMobi

  Person(usuario, "Usuário", "Passageiro ou Motorista")

  System(raijmobi, "Sistema RaijMobi", "Plataforma de compartilhamento de caronas que conecta motoristas e passageiros")

  System_Ext(ollama, "Ollama API", "Modelo Llama3 para geração de texto")
  System_Ext(email, "Serviço de E-mail", "SMTP / SendGrid")

  Rel(usuario, raijmobi, "Acessa e utiliza", "HTTPS")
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
