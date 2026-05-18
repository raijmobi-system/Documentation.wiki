# Documento de Sistema: Armazenamento de Logs de Auditoria e Histórico de Transações

---

## 1. Introdução

Este documento descreve a estrutura dedicada ao armazenamento e gerenciamento de logs de auditoria e histórico de transações implementada no sistema. A solução baseia-se em um mecanismo que registra automaticamente eventos de criação, atualização e exclusão sobre as entidades monitoradas, garantindo rastreabilidade completa e imutabilidade dos registros históricos. O mecanismo atende a requisitos de conformidade, segurança e depuração, permitindo reconstituir qualquer alteração relevante ocorrida na base de dados.

---

## 2. Arquitetura de Auditoria

A auditoria é implementada como uma camada transversal que intercepta operações de banco de dados e requisições HTTP, armazenando os eventos em tabelas específicas no mesmo banco de dados da aplicação. Os principais componentes são:

- **Middleware de auditoria**: captura informações da requisição (usuário autenticado, IP, URL etc.) e as associa aos eventos de auditoria.
- **Backend de Logging**: persiste cada evento como uma instância de um modelo de eventos (CRUDEvent), fornecido pelo componente de auditoria.
- **Modelos de visualização especializados (proxy)**: permitem consultas filtradas por tipo de entidade auditada, facilitando a navegação no módulo administrativo.
- **Configurações de auditoria**: definem quais modelos são rastreados e o comportamento do mecanismo.

---

## 3. Modelo de Dados da Auditoria

O núcleo do armazenamento é uma tabela central de eventos de auditoria, que contém os seguintes campos principais:

| Campo | Descrição |
|-------|-----------|
| Identificador | Identificador único do evento |
| Tipo de evento | Indica se foi uma criação, atualização ou exclusão |
| ID do objeto | Chave primária do objeto afetado |
| Representação textual | Descrição legível do objeto no momento do evento |
| Representação JSON | Retrato completo do estado do objeto após a operação |
| Campos alterados | Lista dos campos modificados e seus valores anteriores (apenas para atualizações) |
| Tipo de conteúdo | Referência ao tipo de entidade auditada |
| Usuário | Usuário autenticado que realizou a ação (ou nulo se anônimo) |
| Identificador do usuário | Chave primária do usuário |
| Data/hora | Timestamp preciso do evento (UTC) |
| URL da requisição | Endpoint que originou a mudança |
| Endereço IP | IP do cliente |

### 3.1 Modelos de Visualização Especializados

Para facilitar a consulta no módulo administrativo, são criados modelos **proxy** que filtram automaticamente os eventos por tipo de entidade alvo. Por exemplo:

- **Auditoria da Entidade B** – exibe apenas eventos do modelo B.

Esses proxies são registrados no admin com filtros e ordenação específicos, permitindo que os administradores visualizem separadamente o histórico de cada entidade de negócio.

### 3.2 Auditoria de Tokens Revogados

O sistema também audita a inclusão de tokens de autenticação em listas de revogação (blacklist). Toda vez que um token é invalidado (por exemplo, durante logout ou rotação de tokens), um evento de auditoria é gerado, reforçando a rastreabilidade das sessões.

---

## 4. Funcionamento

1. **Captura de eventos**  
   A cada operação de banco de dados nas entidades monitoradas, o mecanismo de auditoria dispara sinais internos que criam um registro de evento contendo:
   - Tipo do evento (criação, atualização, exclusão)
   - Representação JSON completa do objeto
   - Relação de campos modificados e seus valores anteriores (no caso de atualizações)
   - Metadados da requisição fornecidos pelo middleware

2. **Persistência**  
   O backend de logging salva imediatamente o evento na tabela de auditoria, dentro da mesma transação da operação original. Isso assegura consistência: ou a alteração e o log são confirmados juntos, ou nenhum dos dois persiste.

3. **Imutabilidade**  
   A tabela de eventos é gerida exclusivamente pelo sistema. Nenhuma lógica de negócio ou interface permite a modificação ou exclusão desses registros, preservando um histórico confiável.

4. **Escopo**  
   São auditadas as principais entidades de negócio e os tokens de autenticação revogados, garantindo cobertura sobre os processos críticos do sistema.

---

## 5. Acesso aos Logs de Auditoria

### 5.1 Módulo Administrativo

O principal meio de consulta é o módulo administrativo do sistema, onde são disponibilizadas visões separadas por entidade (utilizando os modelos proxy). Cada visão oferece lista paginada, filtros por tipo de evento, usuário e data, além do detalhamento do objeto JSON e dos campos alterados.

### 5.2 Consultas Programáticas

Os eventos podem ser acessados via ORM ou API de consulta do sistema, permitindo a geração de relatórios customizados ou integração com ferramentas de monitoramento.

---

## 6. Considerações Finais

- **Desempenho**  
  Cada operação auditada gera uma inserção adicional no banco de dados, acrescentando uma pequena latência. Em ambientes de alta carga, recomenda-se avaliar alternativas como backends assíncronos (por exemplo, filas de mensagens).

- **Privacidade**  
  O registro completo do objeto inclui campos sensíveis. O acesso às visões de auditoria deve ser restrito a usuários autorizados.

- **Retenção**  
  Não há política automática de expurgo. É recomendável definir uma estratégia de arquivamento periódico para evitar crescimento ilimitado da tabela de eventos.

- **Extensibilidade**  
  Para auditar novas entidades, basta adicioná-las à configuração de modelos monitorados e, se desejado, criar proxies administrativos seguindo o padrão existente.