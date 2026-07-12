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
   - Elaboração de **histórias de usuário**, **requisitos funcionais/não funcionais** e **regras de negócio**.  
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

## Experiências e Lições Aprendidas 

- **Benefícios do Kanban**: a visualização contínua e o limite de WIP ajudaram a evitar sobrecarga e a identificar rapidamente tarefas bloqueadas, melhorando a fluidez do desenvolvimento.
- **Adaptabilidade**: mudanças de prioridade (ex: novas regras de negócio) são facilmente refletidas no quadro Kanban, enquanto o Scrum oferece estrutura para entregas regulares.
- **Tecnologias escolhidas**: a combinação de Django REST Framework + Next.js + Kong + Kafka mostrou-se adequada para escalabilidade, mas exige integração cuidadosa entre os serviços.
- **Desafios futuros**: pendências como a definição de recorrência de caronas e fluxo financeiro indicam que o sistema ainda está em evolução, e a equipe prevê iterações contínuas.

---