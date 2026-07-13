

# Visões Arquiteturais: Funcionais e Desenvolvimento


## Introdução
Este documento consolida as visões arquiteturais (funcional e de desenvolvimento) e todos os diagramas de fluxo do sistema **RaijMobi**, uma plataforma de compartilhamento de caronas baseada em microsserviços. 

---

## 1. Visão Funcional 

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

### 2.2. Organização de Camadas (por Serviço)
- **Apresentação**: Views/ViewSets (REST) e WebSocket consumers.
- **Negócio**: Lógica de validações, regras de negócio, orquestração.
- **Persistência**: Models, ORM Django, repositórios (padrão Repository).
- **Integração**: Kafka producers/consumers, HTTP clients (geolocalização, etc.).

### 2.3. Padrões de Projeto Utilizados
| Padrão | Aplicação |
| :--- | :--- |
| API Gateway | Kong centraliza autenticação, rate limiting, roteamento |
| Event-Driven Architecture | Kafka para comunicação assíncrona |
| Repository Pattern | Abstração do acesso a dados |
| Auditoria Transversal | Middleware e mixins para logs imutáveis |
| Containerização | Docker e Docker Compose |

### 2.4. Gerenciamento de Dependências e Build
- CI: GitHub Actions com testes.

---

## 3. Diagramas de Fluxo Complementares

### 3.1. Jornada Completa do Usuário (Macro)
```mermaid
flowchart TD
    subgraph "Jornada do Usuário"
        A["Usuário não autenticado"] --> B["Cadastro/Login"]
        B --> C["Autenticado"]
        C --> D{"Tipo de Usuário"}
        D -->|Passageiro| E["Buscar caronas"]
        E --> F["Solicitar vaga"]
        F --> G["Aguardar confirmação"]
        G --> H["Carona confirmada"]
        H --> I["Participar do chat"]
        H --> J["Acompanhar viagem"]
        J --> K["Avaliar motorista"]
        D -->|Motorista| L["Cadastrar veículo"]
        L --> M["Oferecer carona"]
        M --> N["Gerenciar solicitações"]
        N --> O["Aceitar passageiro"]
        O --> P["Iniciar viagem"]
        P --> Q["Finalizar viagem"]
        Q --> R["Avaliar passageiros"]
    end
```

### 3.2. Visão Macro dos Serviços e suas Responsabilidades
```mermaid
flowchart LR
    subgraph "Frontend"
        FE["Aplicação Next.js"]
    end

    subgraph "Gateway"
        K["Kong API Gateway"]
    end

    subgraph "Core Services"
        US["User Service\nGestão de Usuários, Autenticação,\nPerfis e Veículos"]
        RS["Ride Service\nCiclo de Vida das Caronas,\nMatching e Cálculo de Tarifas"]
        CS["Chat Service\nComunicação em Tempo Real\ne Histórico de Mensagens"]
        NS["Notification Service\nNotificações Push e E-mail"]
        OS["Ollama Service\nIntegração com IA para\nRecomendações e Filtros"]
    end

    subgraph "Infraestrutura"
        PG[("PostgreSQL")]
        RD[("Redis")]
        KF[("Kafka")]
        PR[("Prometheus")]
        GF[("Grafana")]
    end

    FE -->|Todas as Requisições| K
    K -->|Roteia /api/v1/users| US
    K -->|Roteia /api/v1/rides| RS
    K -->|Roteia /api/v1/chat & /ws/chat| CS
    K -->|Roteia /api/v1/notifications| NS
    K -->|Roteia /api/v1/ollama| OS

    US -->|Persiste| PG
    RS -->|Persiste| PG
    CS -->|Persiste| PG
    NS -->|Persiste| PG
    OS -->|Persiste| PG

    US -->|Cache de Tokens| RD
    CS -->|Cache de Salas| RD

    RS -->|Publica Eventos| KF
    NS -->|Consome Eventos| KF
    CS -->|Consome Eventos| KF

    US & RS & CS & NS & OS & K -.->|Expõe Métricas| PR
    PR -->|Alimenta| GF
```

### 3.3. Fluxo de Dados Geral (Nível Macro)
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

### 3.4. Ciclo de Vida de uma Carona
```mermaid
stateDiagram-v2
    [*] --> Criada: Motorista publica
    Criada --> Aberta: Sistema define como disponível
    Aberta --> Solicitação_Recebida: Passageiro solicita vaga
    Solicitação_Recebida --> Em_Avaliação: Motorista analisa
    Em_Avaliação --> Confirmada: Motorista aceita
    Em_Avaliação --> Rejeitada: Motorista recusa
    Confirmada --> Em_Andamento: Horário de saída atingido
    Em_Andamento --> Finalizada: Motorista finaliza
    Finalizada --> [*]
    Confirmada --> Cancelada: Passageiro ou Motorista cancela
    Rejeitada --> [*]
    Cancelada --> [*]
```

### 3.5. Fluxos de Sequência (Cenários)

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

### 3.6. Fluxos de Atividade (Regras de Negócio)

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

### 3.7. Fluxo de Colaboração Kafka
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

### 3.8. Auditoria de Operações CRUD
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

### 3.9. Monitoramento de Métricas e Alertas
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

### 3.10. Integração com IA (Ollama Service)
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

### 3.11. Notificações (Push e Email)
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

### 3.12. Diagrama de Implantação (Deployment View)
```mermaid
flowchart TD
    subgraph "Host (Máquina Física/VM)"
        subgraph "Docker Engine"
            subgraph "Rede Docker: raijmobi-network (bridge)"
                direction LR
                FE["Container: Frontend (Next.js)\nPorta host: 3000"]
                K["Container: Kong API Gateway\nPorta host: 8000 (Proxy)\nPorta host: 8001 (Admin)"]
                US["Container: User Service\nPorta interna: 8001"]
                RS["Container: Ride Service\nPorta interna: 8002"]
                CS["Container: Chat Service\nPorta interna: 8003"]
                NS["Container: Notification Service\nPorta interna: 8004"]
                OS["Container: Ollama Service\nPorta interna: 8005"]
                PG["Container: PostgreSQL\nPorta host: 5432"]
                RD["Container: Redis\nPorta host: 6379"]
                KF["Container: Kafka\nPorta host: 9092"]
                PR["Container: Prometheus\nPorta host: 9090"]
                GF["Container: Grafana\nPorta host: 3001"]
            end
        end
    end

    subgraph "Externos"
        OLL["Ollama API (externa)"]
        EMAIL["Serviço de Email (SMTP)"]
        USER["Usuário (Navegador)"]
        ADM["Administrador"]
    end

    %% Conexões dos atores
    USER -->|HTTPS: porta 3000| FE
    ADM -->|HTTPS: porta 3001| GF
    ADM -->|HTTPS Admin API: porta 8001| K

    %% Frontend → Kong
    FE -->|Requisições API + WebSocket| K

    %% Kong → microsserviços (via nomes de container)
    K -->|Roteia /api/v1/users| US
    K -->|Roteia /api/v1/rides| RS
    K -->|Roteia /api/v1/chat e /ws/chat| CS
    K -->|Roteia /api/v1/notifications| NS
    K -->|Roteia /api/v1/ollama| OS

    %% Microsserviços → bancos/infra (via nomes de container)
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

    %% Serviços externos
    OS -->|HTTP| OLL
    NS -->|SMTP| EMAIL

    %% Métricas (linhas tracejadas)
    US -.->|/metrics| PR
    RS -.->|/metrics| PR
    CS -.->|/metrics| PR
    NS -.->|/metrics| PR
    OS -.->|/metrics| PR
    K -.->|/metrics| PR
    PR -->|Feed| GF
    ```