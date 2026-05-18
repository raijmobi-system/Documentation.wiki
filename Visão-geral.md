# DOCUMENTO DE VISÃO GERAL
## SISTEMA RAJIMOBI
**Aluno(s):** Pablo Murilo, Alan David, Fabricio Guilherme | **Disciplina:** Projeto Integrador DSD | Pau dos Ferros – RN, 2026

---

## 1 INTRODUÇÃO

### 1.1 Objetivo do Documento
Este documento apresenta uma visão geral do sistema RajiMobi, descrevendo seus objetivos, funcionalidades principais, arquitetura, requisitos e processo de desenvolvimento. O objetivo é fornecer uma compreensão clara do sistema para desenvolvedores, professores, clientes e demais interessados no projeto.

### 1.2 Visão do Sistema
O RajiMobi é uma plataforma de compartilhamento de caronas desenvolvida para conectar motoristas e passageiros de maneira prática, segura e eficiente. O sistema permite o gerenciamento de ofertas e solicitações de caronas, promovendo mobilidade colaborativa e otimização do transporte entre usuários autenticados.

---

## 2 PROBLEMA E SOLUÇÃO

### 2.1 Problema
Muitos usuários enfrentam dificuldades relacionadas ao transporte diário, como altos custos de deslocamento, dificuldades em encontrar transporte compartilhado confiável e ausência de comunicação eficiente entre usuários.

### 2.2 Solução Proposta
O RajiMobi oferece uma plataforma web que permite:
* cadastro seguro de usuários via OAuth;
* publicação e busca de caronas com filtros avançados;
* gerenciamento de solicitações e controle de vagas;
* definição de valores de viagem e estornos automáticos em cancelamentos;
* sistema de advertências e suspensões para garantir o comprometimento;
* chat grupal restrito a usuários confirmados;
* histórico completo de viagens.

---

## 3 OBJETIVOS DO SISTEMA
O sistema possui os seguintes objetivos:
* facilitar o compartilhamento de caronas;
* reduzir custos de transporte;
* melhorar a mobilidade dos usuários;
* promover comunicação eficiente entre motoristas e passageiros;
* fornecer uma plataforma moderna, segura e escalável baseada em microserviços.

---

## 4 PERFIS DE USUÁRIO

### 4.1 Usuário Genérico
Possui acesso às funcionalidades básicas de autenticação (Google/Email). No primeiro acesso, deve obrigatoriamente definir seu perfil inicial.

### 4.2 Motorista
Responsável por oferecer caronas. Suas funcionalidades incluem:
* cadastro de veículos (placa, cor, capacidade);
* publicação de caronas com definição de preço;
* gerenciamento de solicitações (aceite/recusa);
* visualização do destino do passageiro (sem acesso à localização em tempo real).

### 4.3 Passageiro
Utiliza o sistema para buscar e solicitar vagas. Suas funcionalidades incluem:
* pesquisa de caronas com filtros de horário e proximidade;
* solicitação de vagas e acompanhamento de status;
* cancelamento de reservas;
* recebimento de estornos em caso de desativação da carona pelo motorista.

---

## 5 PRINCIPAIS FUNCIONALIDADES

### 5.1 Gestão de Conta e Perfil
* Autenticação via Google OAuth ou E-mail.
* Edição de dados pessoais (nome, contato, foto).
* Registro de veículos associados ao perfil do motorista.

### 5.2 Oferta de Caronas (Motorista)
* Criação de ofertas (origem, destino, data, vagas, valor).
* Gerenciamento de solicitações com trava de capacidade do veículo.
* Definição e alteração de preço (até a confirmação).
* Encerramento automático de novas solicitações ao atingir o horário de saída.

### 5.3 Busca e Solicitação (Passageiro)
* Busca com filtros (preço, horário, localização).
* Solicitação de reserva e notificações de status.
* Liberação imediata de vaga em caso de cancelamento.

### 5.4 Interação e Controle
* Chat grupal liberado apenas após confirmação da vaga.
* Histórico de viagens (Agendadas, Concluídas, Canceladas).
* Sistema de penalidades: Advertências visíveis no perfil e suspensões por desistências constantes.

---

## 6 Diagramas

### 6.1 - Diagrama Entidade-Relacionamento
![Diagrama ER](http://www.plantuml.com/plantuml/svg/XLIzRjj03Dxr58INf0KyPEYIAO7ReKE2846w6imTPHEzEmhtOo28-p15Xpv1dy0lLahM6R8T88j4yVXz7ybFqatA67Fnhhc0XOIMLoNYxk_k7oNOS2h82Qo0PLn5zDYisH8OZiPHatvow53Ju3XGVkq89EQrJ0wYb62Dn40HlZIgyPLQ3gm2VvGK4tmBcIrQLIEupP5VIfRKa6RpAyoUjO78CeEt1k0pa4Ts6itdUhaNJtfxafT8eOz_DGVS0yMMtHwswDeA-TuhwJsJerP27xQIfSzm9ykoLzD7i_IQZwpBcTB-83R57TfvS6YmShFjjIJgzKuikPxcDYM5wZmJZaTA53TOEGROGA1QkIGDS4GjnPGExJ5yWL72EsXjTaLU0rrbvZ0CiQOLMbmEQQCRCcESANeEmyEKUOtvb7ToV4SXeKgSIni9cOhj9IDvoeeOp3WnMn8yacwCjNy_3AYMwpXMMt7xTw0P_ORjTZxVRc5l8roheP9IORYykhxwD3igapSOLtfSTtzUDzhtOLqTzRomgHHZvTwDeKw_8ZRSOIqTZyP9-kMUpp5aFnQzW6UFLQlJbwjt43Qxtv4nrUaJTBM5q7-mkkff3oThEdIhP5NcXeBL7y5_)


### 6.2 - Diagrama Relacional:
![Diagrama Relacional](http://www.plantuml.com/plantuml/svg/rLV1Rjim3BtxAuHSrWuDiCikGrSqSzpLQ58NTjDheDgCezMMF4aELZJzddt1lg0_DafD0YUHisO81imND-GZ9PAFf7kkD9MwBWll7V45dx2yblJbvyilK6J6L4sP8XMLbFGPpIKjAGbYRyeo82cJQG6UUc3S04fIC0xwiG8Yf9wAXeAB31HKvEE7Xb1I_h0Guj6VtGzgHaaG9sGOzKU3O0Umeka3pO5qHWga8aEHrGLqo9D7y06kcNv47VfQoippdh2CV29rZQ_JqvkhixELgjjT_Sbf2OXIMZAUhwHGKbQin6W-QffdLCFucy2Cc0FCByrAMAcP6jDKivdnUoz40PGtTLYJoQH5LLSWQunnG_tihKLw4qSNuI3OFrZZUjm4NboTaBNGqchI6dOr5ToHA-lKKcDBbTAogbMB4jrfiIt6D4Xau7OAddTJoO_YOC4aSXI7_I0vVWkZV25XGIWqmuFLiOjOOtyG1jUt7K8LCIQ6Y7x1478WnhM4RRCe0IcMZQbsiQskiXRj1clkWilGFn1h6i0I-xzmb5uKGZgANk0DjyKA8rGePbmtCuAUGTicErHEchRtZoqXBSsTW8si6gRjdz8PJ1dEr_Qi2ibonhSJXVpKZ5FDX4C9Fof8RTnIiXajNC7RZJ0s8fSMUDQgepESYVGUR-sg5lhLjN8KNBBKkeEKbRJutweROE_VzMx3w7h_8fj-RgzmHPK2dkzgBGdVQwmttdMVZBznN5xsRlTOlFuKizs-TzV68qB_vNXqrSr4DuwZQ7Y0ggtlnvtCRDly6xSR1adI-_eNOqCAKRRJPVUSJWNNfXwEsSkrStlyWK7zQDWBhqaS36n_99VXJRB305MzMazD3b8xlpn373AVTxlpELbyqk0bEbEgEWRTfvgI6AfYWIS3aREK7DaN3ZS9XPMVu2Ueja6bcbnS7NkU_Th5jVwbLlYDffItiR7DcUA9B1QYELD2ph3H99xinZO6mIlUTYR2bqwME5m71e3VSHCXImHOIPkN590ih-7Q3aj0pd1UUjwAm4lJ1MUCcQaaPTpSTRtLjg5OsyouFySt_Xlm6m00)

### 6.3.1 - Diagrama Físico -> Ride service:
![Diagrama Físico](http://www.plantuml.com/plantuml/svg/rLVDRjf04Bxp52ikWIf8ITIqKfL6CSP9hF0J6PFsXZRs0jkONNTtJHk5F4zFFVO9ycATDPWk3eOG8LNnmR9slXtFVFlDZ7qc5HOg6KUbFMHpDg33HE2dNqz_Y4GJAXDC9Ognm8YZ5Wz9nD7vqsz90ruQqP2WW8eW8YLvHvb6ZL546L7tCK5Sg14t30nsInAZ3mV6ei3iJYz-D1U324k97ae8hZeExeQ29ooqUSG5-ZAYYimiN8H4p5Rh4S3ILKi8_iDSV2n1OfzNNs1fMBvLjxhE9zJhEbuNDUfhu25M-1PBWigD-HDiaqJ8yZnQmXHLzwYiVMLh-dg7Q8W0stCRwEJa-khqT66grHQF38y9e6uipxwqlChHyN5rOIDZJAES4LprJ5SG7kb_ut00-cM-stAwljMwNjYfxED0qOb-IRtJQJfMsxI140Q30bCI4v50fZapa6kcVUrrpjscittcsdNV19vVxQEbt89uO6H_-FvPyl68ioNs3ghBxbDH_hCV6_O0Z-D4haE0TyMBpWO82WNG-fmTVKzlUyWZKLPMBbD4C2nHRQOUBJeDqgf1qscjDfsYEPNWiNm8jyFoouLiTpm7NAAAvpQSRdLBFTjS4DWAjIshgsJTjvkkq_RB2EBNM9s17L60x5JlmAc06FAKfgSb20Wzx6ErKkL971QPStAzSIvTUqToDO1ZtIPDiHwOKajRKu788WXyMS9vbKj8NGB4RVlEXUCjIP14HAMLlpl2pDstzmNvPljN0dAKQqbkp_U4Z2XCcMBAkQ13oegq159Mb655UI64_8n9a98We99nj9A9T5Bs5KrL-znCM5Xin1Fet_WMaYWwGl2k4baa3K43xRZXs6xBQeAcze-gR-_q7MWWDvRlTjhRYq2tWs85nF39GDXmNLqAyZq19K2ihpg2_q0osiWoUkcWITlwVCxashQUEFm1pRjXDd7QvJLOuo0NU5HPd45rjZVpc6s2sizvJvVM-DncwbrQ_lPVR_O8gurJ3Z1lUCffOlfUfzFQGSdrbaIv8SIYpyrSVB2jQrsyOYe8piV5rRv-HWSSIeEbSJjVVMEyChMQqiq51YfP55X6UQRjUOxvsbeMLW4MLI2gC2sgnz8PFCA_sby0)
---





## 7 REQUISITOS FUNCIONAIS

| ID | Descrição | Importância |
| :--- | :--- | :--- |
| **RF01** | Permitir edição de dados pessoais (nome, contato, foto). | Obrigatório |
| **RF02** | Registro de informações do veículo (modelo, placa, cor, capacidade). | Obrigatório |
| **RF03** | Publicação de caronas (origem, destino, data/hora, vagas, veículo). | Obrigatório |
| **RF04** | Filtros avançados de pesquisa (horário, proximidade, preço). | Importante |
| **RF05** | Desativação de oferta de carona pelo motorista. | Importante |
| **RF06** | Solicitação de reservas em caronas disponíveis pelo passageiro. | Obrigatório |
| **RF07** | Notificações para motoristas sobre novas solicitações. | Importante |
| **RF08** | Aceite ou recusa de solicitações pelo motorista. | Obrigatório |
| **RF09** | Cancelamento de reservas antes do horário da viagem. | Importante |
| **RF10** | Bloqueio de novas solicitações ao atingir o horário de saída. | Obrigatório |
| **RF11** | Chat grupal para participantes de caronas confirmadas. | Desejável |
| **RF12** | Histórico completo de caronas (realizadas e programadas). | Desejável |
| **RF13** | Penalização do motorista em cancelamentos tardios. | Desejável |
| **RF14** | Sistema de avisos de má índole para desistências constantes. | Desejável |

---

## 8 REQUISITOS NÃO FUNCIONAIS

### 8.1 Usabilidade
* **Aprendizado:** Interface intuitiva para permitir a primeira reserva em menos de 5 minutos.
* **Eficiência:** Busca de caronas deve ser concluída em menos de 1 minuto por usuários frequentes.
* **Consistência:** Adoção de Guia de Estilo (Design System) em todas as telas.

### 8.2 Confiabilidade e Disponibilidade
* O sistema deve possuir disponibilidade de 99% do tempo mensal.

### 8.3 Desempenho
* O sistema deve apresentar baixo tempo de resposta no carregamento de páginas e processamento de buscas.

### 8.4 Segurança e Compatibilidade
* Proteção de dados via autenticação OAuth 2.0.
* Design Responsivo (Mobile, Tablet, Desktop).

---

## 9 REGRAS DE NEGÓCIO (RN)
* **RN01:** Obrigatoriedade de definir perfil (Motorista/Passageiro) no primeiro acesso.
* **RN02:** Impedimento de cadastros de carona com dados incompletos.
* **RN03:** Trava sistêmica para não exceder a capacidade de assentos do veículo.
* **RN04:** Estorno automático de pagamentos em caso de desativação de carona confirmada.
* **RN05:** Mudança automática de status para "Em viagem" no horário agendado.
* **RN06:** Liberação imediata de vaga em caso de cancelamento pelo passageiro.
* **RN07:** Acesso ao chat restrito a usuários com vaga formalmente confirmada.
* **RN08:** Preço da corrida só pode ser alterado até a confirmação da mesma.
* **RN09:** Ocultação da localização em tempo real do usuário (apenas pontos de origem/destino).
* **RN10:** Agendamento limitado a no máximo 3 meses de antecedência.

---

## 10 ARQUITETURA DO SISTEMA
* **Frontend:** Next.js (React).
* **Backend:** Django REST Framework + Django Channels.
* **Mensageria:** Kafka (Comunicação assíncrona e notificações).
* **Banco de Dados:** PostgreSQL.
* **Infraestrutura:** Docker + Google Cloud Platform.

---

## 11 PROCESSO DE DESENVOLVIMENTO
* **Metodologia:** Scrum (Sprints de Iniciação, Planejamento, Execução e Encerramento).
* **Ferramentas:** Git/GitHub, Jira/Trello, Docker, Postman.

---

## 12 PENDÊNCIAS E DEFINIÇÕES FUTURAS
* Definir o mecanismo técnico de recorrência de caronas.
* Refinar o fluxo de aceite e transações financeiras (se aplicável).

---

## 13 CONCLUSÃO
O RajiMobi consolida tecnologias de ponta para resolver problemas de mobilidade urbana. Com uma arquitetura robusta e regras de negócio claras focadas na segurança e compromisso dos usuários, a plataforma está preparada para escala e evolução contínua.