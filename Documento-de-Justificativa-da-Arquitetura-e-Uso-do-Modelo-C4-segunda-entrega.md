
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
System_Boundary(raijmobi, "Sistema RaijMobi") {
Container(frontend, "Frontend", "Next.js", "Interface web responsiva para usuários finais (PWA)")
Container(gateway, "API Gateway", "Kong", "Ponto único de entrada: roteamento, autenticação JWT, rate limiting, logging")
Container(user_service, "User Service", "Django", "Cadastro, autenticação, perfis, documentos e veículos")
Container(ride_service, "Ride Service", "Django", "Ciclo de vida das corridas, cálculo de tarifas, matching")
Container(chat_service, "Chat Service", "Django + Channels", "Mensagens em tempo real (WebSocket)  e  histórico  por  corrida")
Container(notification_service, "Notification Service", "Django", "Envio de notificações push e e-mail")
Container(ollama_service, "Ollama Service", "Python (Flask/FastAPI)", "Integração  com  IA  generativa  (Llama3)  para  respostas  automáticas")
Container(grafana, "Grafana", "Grafana", "Dashboards de monitoramento e alertas")
ContainerDb(postgres, "PostgreSQL", "Banco de dados relacional", "Persistência principal (cada serviço com seu próprio esquema)")
ContainerDb(redis, "Redis", "Cache", "Sessões, cache de tokens e mensagens temporárias")
ContainerDb(kafka, "Kafka", "Message Broker", "Comunicação assíncrona entre serviços (ex: notificações)")
Container(prometheus, "Prometheus", "Prometheus", "Coleta de métricas e logs (Loki)")
}
System_Ext(ollama, "Ollama API", "Modelo Llama3 para geração de texto")
System_Ext(email, "Serviço de E-mail", "SMTP / SendGrid")
Rel(usuario, frontend, "Acessa via navegador", "HTTPS")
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
  title Diagrama de Componentes - Todos os Microsserviços (Nível 3)

  Container_Boundary(user_service, "User Service") {
    Component(user_controller, "UserController", "Django REST", "Endpoints para cadastro, autenticação, perfis, documentos e veículos")
    Component(user_service_logic, "UserService", "Python", "Lógica de negócio: validações, hash de senha, geração de JWT, gerenciamento de documentos e veículos")
    Component(user_repository, "UserRepository", "Django ORM", "Acesso ao PostgreSQL para usuários, veículos, documentos")
    Component(auth_service, "AuthService", "Python", "Autenticação via JWT, refresh tokens, revogação")
    Component(user_event_publisher, "UserEventPublisher", "Kafka Producer", "Publica eventos (usuário criado, documento verificado, veículo adicionado)")
    Component(redis_cache, "RedisCache", "Cache", "Armazena tokens revogados e sessões")
  }

  Container_Boundary(ride_service, "Ride Service") {
    Component(ride_controller, "RideController", "Django REST", "Endpoints para criação, atualização, listagem e detalhes de corridas")
    Component(ride_service_logic, "RideService", "Python", "Lógica de negócio: cálculo de tarifa, matching, validações de status")
    Component(ride_repository, "RideRepository", "Django ORM", "Acesso ao PostgreSQL para corridas e histórico")
    Component(ride_event_publisher, "RideEventPublisher", "Kafka Producer", "Publica eventos (corrida criada, status alterado, motorista atribuído)")
    Component(geo_client, "GeolocationClient", "HTTP Client", "Integração com API de mapas para calcular distância e duração")
  }

  Container_Boundary(chat_service, "Chat Service") {
    Component(chat_controller, "ChatController", "Django REST + Channels", "Endpoints REST para histórico e WebSocket para mensagens em tempo real")
    Component(chat_service_logic, "ChatService", "Python", "Gerencia salas, persistência de mensagens, notificações de nova mensagem")
    Component(chat_repository, "ChatRepository", "Django ORM", "Acesso ao PostgreSQL para histórico de mensagens")
    Component(room_manager, "RoomManager", "Redis/In-Memory", "Gerencia salas ativas e participantes (WebSocket)")
    Component(websocket_handler, "WebSocketHandler", "Django Channels", "Lida com conexões WebSocket, recebimento/envio de mensagens")
    Component(chat_event_consumer, "ChatEventConsumer", "Kafka Consumer", "Consome eventos de corrida para criar salas automaticamente")
  }

  Container_Boundary(notification_service, "Notification Service") {
    Component(notif_controller, "NotificationController", "Django REST", "Endpoints para consultar notificações e preferências")
    Component(notif_service_logic, "NotificationService", "Python", "Lógica de envio: formatação, template, decisão de canal")
    Component(notif_repository, "NotificationRepository", "Django ORM", "Acesso ao PostgreSQL para logs de notificações")
    Component(email_sender, "EmailSender", "SMTP/SendGrid", "Envia e-mails transacionais")
    Component(push_sender, "PushSender", "FCM/APNS", "Envia notificações push para dispositivos móveis")
    Component(notif_event_consumer, "NotificationEventConsumer", "Kafka Consumer", "Consome eventos (corrida, usuário) e dispara notificações")
  }

  Container_Boundary(ollama_service, "Ollama Service") {
    Component(ollama_controller, "OllamaController", "Flask/FastAPI REST", "Endpoints para enviar prompts e receber respostas da IA")
    Component(ollama_service_logic, "OllamaService", "Python", "Prepara prompts, gerencia contexto, valida respostas")
    Component(prompt_builder, "PromptBuilder", "Python", "Constrói prompts com base no contexto da corrida/usuário")
    Component(response_parser, "ResponseParser", "Python", "Interpreta a resposta da IA para extrair informações úteis")
    Component(ollama_http_client, "OllamaHttpClient", "HTTP Client", "Comunicação com a Ollama API (Llama3)")
    Component(ollama_repository, "OllamaRepository", "Django ORM", "Armazena prompts e respostas (opcional para auditoria)")
  }

  ContainerDb(postgres, "PostgreSQL", "Banco de dados relacional", "Persistência principal (cada serviço com seu próprio esquema)")
  ContainerDb(redis, "Redis", "Cache/In-Memory", "Sessões, cache de tokens, salas de chat ativas")
  ContainerDb(kafka, "Kafka", "Message Broker", "Barramento de eventos assíncronos")

  %% Conexões internas de cada serviço
  Rel(user_controller, user_service_logic, "Chama", "Síncrono")
  Rel(user_service_logic, user_repository, "Persiste/consulta", "ORM")
  Rel(user_service_logic, auth_service, "Delega autenticação", "Síncrono")
  Rel(user_service_logic, user_event_publisher, "Publica eventos", "Kafka")
  Rel(user_service_logic, redis_cache, "Armazena/revoga tokens", "Cache")
  Rel(user_repository, postgres, "Leitura/escrita", "JDBC")
  Rel(user_event_publisher, kafka, "Envia mensagens", "Kafka")

  Rel(ride_controller, ride_service_logic, "Chama", "Síncrono")
  Rel(ride_service_logic, ride_repository, "Persiste/consulta", "ORM")
  Rel(ride_service_logic, ride_event_publisher, "Publica eventos", "Kafka")
  Rel(ride_service_logic, geo_client, "Consulta distância/duração", "HTTP")
  Rel(ride_repository, postgres, "Leitura/escrita", "JDBC")
  Rel(ride_event_publisher, kafka, "Envia mensagens", "Kafka")

  Rel(chat_controller, chat_service_logic, "Chama", "Síncrono")
  Rel(chat_service_logic, chat_repository, "Persiste/consulta", "ORM")
  Rel(chat_service_logic, room_manager, "Gerencia salas", "Redis/In-Memory")
  Rel(websocket_handler, room_manager, "Atualiza participantes", "Redis/In-Memory")
  Rel(websocket_handler, chat_service_logic, "Persiste mensagens", "Síncrono")
  Rel(chat_event_consumer, kafka, "Consome mensagens", "Kafka")
  Rel(chat_event_consumer, chat_service_logic, "Cria salas automaticamente", "Síncrono")
  Rel(chat_repository, postgres, "Leitura/escrita", "JDBC")

  Rel(notif_controller, notif_service_logic, "Chama", "Síncrono")
  Rel(notif_service_logic, notif_repository, "Persiste/consulta", "ORM")
  Rel(notif_service_logic, email_sender, "Envia e-mail", "SMTP")
  Rel(notif_service_logic, push_sender, "Envia push", "HTTP")
  Rel(notif_event_consumer, kafka, "Consome mensagens", "Kafka")
  Rel(notif_event_consumer, notif_service_logic, "Dispara notificações", "Síncrono")
  Rel(notif_repository, postgres, "Leitura/escrita", "JDBC")

  Rel(ollama_controller, ollama_service_logic, "Chama", "Síncrono")
  Rel(ollama_service_logic, prompt_builder, "Obtém prompt", "Síncrono")
  Rel(ollama_service_logic, ollama_http_client, "Envia requisição", "HTTP")
  Rel(ollama_http_client, ollama_api, "Chama modelo Llama3", "HTTP")
  Rel(ollama_service_logic, response_parser, "Processa resposta", "Síncrono")
  Rel(ollama_service_logic, ollama_repository, "Armazena (opcional)", "ORM")
  Rel(ollama_repository, postgres, "Leitura/escrita", "JDBC")

  %% Conexões entre serviços (via eventos)
  Rel(ride_event_publisher, kafka, "Publica eventos de corrida", "Kafka")
  Rel(chat_event_consumer, kafka, "Consome eventos de corrida", "Kafka")
  Rel(notif_event_consumer, kafka, "Consome eventos de corrida e usuário", "Kafka")
  Rel(user_event_publisher, kafka, "Publica eventos de usuário", "Kafka")

  %% Sistemas externos
  System_Ext(ollama_api, "Ollama API", "Modelo Llama3 para geração de texto")
  Rel(ollama_http_client, ollama_api, "Envia prompts e recebe respostas", "HTTP")

  %% Estilos (opcionais)
  UpdateRelStyle(ride_event_publisher, kafka, $offsetX="0", $offsetY="20")
  UpdateRelStyle(chat_event_consumer, kafka, $offsetX="0", $offsetY="-20")
  UpdateRelStyle(notif_event_consumer, kafka, $offsetX="0", $offsetY="-40")
```

**Justificativa**: Esse nível é fundamental para desenvolvedores que precisam entender o fluxo interno de cada serviço, facilitar a manutenção e o teste unitário. Ele também ajuda a identificar dependências e possíveis pontos de melhoria. No RaijMobi, a modelagem de componentes foi usada para guiar a implementação, garantindo que cada serviço siga o padrão de camadas (Controller-Service-Repository) e que a comunicação assíncrona seja bem definida.
