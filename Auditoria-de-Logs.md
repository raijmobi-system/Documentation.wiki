---

**Documento de Planejamento de Implementação**  
**Logs de Auditoria para Operações de Banco de Dados – Projeto `microsserviços`**  
*Baseado em `django-easy-audit` – Auditoria Automática e Customizada por Microsserviço*

---

### 1. Contexto e Objetivo

Os microsserviços do projeto necessitam de um sistema de auditoria confiável para rastrear operações relevantes sobre as bases de dados, incluindo:

- Operações CRUD (criação, atualização e exclusão) de entidades de negócio — por exemplo, salas e mensagens;
- Eventos de requisição HTTP (quando aplicável);
- Eventos de autenticação (logins, logouts e falhas).

A solução adotada utiliza o pacote `django-easy-audit`, que **audita automaticamente** as ações realizadas no Django, persistindo os registros em três modelos centrais:

- **`CRUDEvent`**: registra **todas** as operações de criação, alteração e exclusão de qualquer objeto do projeto.
- **`LoginEvent`**: registra logins, logouts e falhas de autenticação (útil para uma futura autenticação interna).
- **`RequestEvent`**: registra detalhes de cada requisição HTTP (URL, método, endereço IP, usuário, etc.).

Cada microsserviço pode possuir seu próprio banco de dados ou um esquema separado. Em cada um deles, as tabelas de auditoria residem no mesmo banco de dados do serviço. Para permitir consultas simples e segmentadas dos logs, foram criados **modelos proxy por módulo**, que filtram o `CRUDEvent` com base no tipo de objeto monitorado. Dessa forma, é possível visualizar no Django Admin, de forma isolada, os eventos de cada modelo de negócio, sem duplicar tabelas.

---

### 2. Funcionamento Automático da Auditoria

Com a configuração adotada, **qualquer** operação de escrita nos modelos monitorizados — seja via Django ORM, Django REST Framework ou Admin — dispara os sinais `post_save`/`post_delete`, gerando automaticamente um registro em `CRUDEvent`. O middleware do `django-easy-audit` garante que, quando a operação ocorre no contexto de uma requisição HTTP, os campos `request_url`, `request_method`, `remote_ip` e `user` (se autenticado via `auth.User`) sejam preenchidos.

Os modelos proxy (ex.: `ChatRoomAuditEvent`, `MessageAuditEvent`) **não criam novas tabelas** – eles herdam toda a estrutura e os dados da tabela `easyaudit_crudevent`. Sua utilidade reside em:

- Exibir apenas os eventos relacionados a um modelo de negócio específico;
- Adicionar colunas, filtros e ações personalizadas no Admin;
- Facilitar a auditoria separada por contexto funcional.

De forma análoga, podem ser criados proxies para `RequestEvent`, permitindo isolar, por exemplo, as requisições às APIs de um módulo daquelas feitas ao painel administrativo.

---

### 3. Estado Atual da Implementação nos Microsserviços

#### 3.1 Modelos de Auditoria Registrados no Admin (`admin.py`)

Os modelos proxy referentes à auditoria (como `ChatRoomAuditEvent` e `MessageAuditEvent`, em um serviço de chat) estão registrados no Django Admin, com filtros por tipo de evento, data e outros campos herdados de `CRUDEvent`. Os modelos de negócio mantêm suas interfaces de administração habituais — incluindo inlines e contagens — sem qualquer lógica de auditoria explícita, uma vez que essa responsabilidade é integralmente delegada ao `django-easy-audit`.

#### 3.2 Cobertura das Operações Auditadas

Atualmente, as operações abrangidas incluem:

- Criação de instâncias dos modelos registrados;
- Atualização de campos desses modelos;
- Exclusão de instâncias.

---

### 4. Vantagens da Abordagem com `django-easy-audit`

- **Zero código extra para registro de eventos** – a biblioteca captura automaticamente as operações por meio de sinais.
- **Centralização com isolamento lógico** – os dados residem em uma única tabela (`CRUDEvent`), mas os modelos proxy no Admin fornecem visões filtradas por módulo, simplificando consultas e análises.
- **Baixo acoplamento** – os modelos de negócio permanecem limpos, sem lógica de auditoria intrusiva.
- **Flexibilidade** – é possível desativar a auditoria para modelos específicos (`EASY_AUDIT_CRUD_EVENTS = False`) e optar apenas por eventos de requisição ou autenticação.
- **Facilidade de consulta** – o Django Admin, aliado aos proxies, oferece filtros por intervalo de datas, tipo de evento, usuário e outros critérios, agilizando auditorias e investigações.

---