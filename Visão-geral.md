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
* histórico completo de viagens;
* **mecanismo transversal de auditoria automatizada**, garantindo rastreabilidade completa e imutabilidade do histórico de transações de dados do sistema.

---

## 3 OBJETIVOS DO SISTEMA
O sistema possui os seguintes objetivos:
* facilitar o compartilhamento de caronas;
* reduzir custos de transporte;
* melhorar a mobilidade dos usuários;
* promover comunicação eficiente entre motoristas e passageiros;
* fornecer uma plataforma moderna, segura, auditável e escalável baseada em microserviços.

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

### 5.5 Segurança, Auditoria e Rastreabilidade
* Interceptação e registro automático de operações críticas na base de dados (criação, modificação e exclusão de entidades).
* Monitoramento de segurança com auditoria de inclusão de tokens de autenticação revogados em listas de restrição (*blacklist*).
* Módulo administrativo especializado capaz de exibir visões isoladas do histórico de alterações de cada entidade de negócio.

---

## 6 Diagramas

### 6.0.1 - Diagrama c4 - nível 2

[![](https://img.plantuml.biz/plantuml/svg/pLVTRjf85BxtKvoDL1Ma16vo5Qsgaf2_RG8Ko6PNJOMExG6cs3FMp3W4hVPfUj4dw1FanVRCs83jc2xPYsgH0lRud3FVzysPRvptsg0oQHnvlt0HH6d8O6vCea_QRONBreoRUUgdcgb02iE4QGKoRYSH2fjpf4qOSRzzTdmqi4DtjpVj6BLXYeOcPvI1N33LIcnzRtJLlvyCpeUZVcyow0_7myxrkD7qRZf_zk_6a_lhyTNavlpolDUbGSzm4p4uEuPD5UXod2cCuGY6oB_4qkUUznOwHYgclG5JMef6WbepCMFg40u6w-i3klcK1Nn-40-YotIWU6Au522daBWdhOFckaYe-AEhq7KNUwSJcXiUSyCWb33Yf4ECtcXbVoUdCXKXgbL3vTYfw9h6GHF-ye0-xeie9H4FyFdRytUcWS68gKV-_4rgztYZHsEgt9A4LEd2NiAv22tMJSG9iDQi1R_X8uuSuaFeiIS3p0Gj6tZFVFYTqET4RkNZQ8wA4PFoH9ZmoGmDM-AAiZg3QyZlAhDzwFSk6nUqH6mfrSAMx5rUz_vesh1R53XZG3qcOovcO1HEfpm08X63Ot94L03fBnLMGanjkv4EJkTf99UK358mI2GN9WTPGMeRTQAjNW6ZIU_eCfClO1MitIyePXA6J1lOGBOnD998eRbFxJUL2WXlJ8Xo73upIyO4s8bqLQYkdm48VTjzKfiPTMPbtdnuzF76FgYqagPUjYgPLS8Ws3I-aX5hFmYrHiOZRbQjUWKK3rb1WI7TGgPzJ7A-LenyrRIC6P0BKBJMeDA8-X9zcHgmqzNfu63ihyERuBWWnPjwQi4SJO7Q6Ts2_fcBwm3y_CLzktK0iAl9XAOwYYCqFk1qWKrI8K658JqdGXA4X33pIWIf-8mBZCfaFgOiPOs5pPvGmDpOjQQrjNN15TtHASvGEWa6SvR57MxSf48tpihPjgcbN4-u5g4lZP7n_m7YtzRZXonQcxELF3k0mAu0IDWuiKTXnUEeuDOTlN16To4ZQsl3V0_PXFNHKuZkJwS4Q1r4yrz4wPEqdN0ci-ObC5_boNPg-FNe7LYRlinisbNULgpOEO6nMs5azpZj3vcgW3s8JzdHGMTr-sey7dpEyPLo2o27p5ZaiAJtXSmkhWLLZTt6ggts0o85w8vAqSPVegXu_fgFI-gYmPrSoebbLOXFgZ8dW71NaLTGsE73BzbK_7j_DkN4MZO_Bl8ADivwTrAe-FJ-5Cg9_ur22JcGrAhm0WKDXpnVZxf9A_BVueAsTe1Hf7TDs0d8HIGWLJz5Uhjn7jrrPjoWWGK5s8Ywbjk-B1G2QvTpUvo-Z2mJs9vHvKWhpPmEX10tLfMxAPmgkI1LiyE4kfrUj1NZ1kiWLuwCVv7d9RpNvUyFcWQGFydTKsxFa3qmbyL_PG7lFLaY_SFp3m00)](https://editor.plantuml.com/uml/pLVTRjf85BxtKvoDL1Ma16vo5Qsgaf2_RG8Ko6PNJOMExG6cs3FMp3W4hVPfUj4dw1FanVRCs83jc2xPYsgH0lRud3FVzysPRvptsg0oQHnvlt0HH6d8O6vCea_QRONBreoRUUgdcgb02iE4QGKoRYSH2fjpf4qOSRzzTdmqi4DtjpVj6BLXYeOcPvI1N33LIcnzRtJLlvyCpeUZVcyow0_7myxrkD7qRZf_zk_6a_lhyTNavlpolDUbGSzm4p4uEuPD5UXod2cCuGY6oB_4qkUUznOwHYgclG5JMef6WbepCMFg40u6w-i3klcK1Nn-40-YotIWU6Au522daBWdhOFckaYe-AEhq7KNUwSJcXiUSyCWb33Yf4ECtcXbVoUdCXKXgbL3vTYfw9h6GHF-ye0-xeie9H4FyFdRytUcWS68gKV-_4rgztYZHsEgt9A4LEd2NiAv22tMJSG9iDQi1R_X8uuSuaFeiIS3p0Gj6tZFVFYTqET4RkNZQ8wA4PFoH9ZmoGmDM-AAiZg3QyZlAhDzwFSk6nUqH6mfrSAMx5rUz_vesh1R53XZG3qcOovcO1HEfpm08X63Ot94L03fBnLMGanjkv4EJkTf99UK358mI2GN9WTPGMeRTQAjNW6ZIU_eCfClO1MitIyePXA6J1lOGBOnD998eRbFxJUL2WXlJ8Xo73upIyO4s8bqLQYkdm48VTjzKfiPTMPbtdnuzF76FgYqagPUjYgPLS8Ws3I-aX5hFmYrHiOZRbQjUWKK3rb1WI7TGgPzJ7A-LenyrRIC6P0BKBJMeDA8-X9zcHgmqzNfu63ihyERuBWWnPjwQi4SJO7Q6Ts2_fcBwm3y_CLzktK0iAl9XAOwYYCqFk1qWKrI8K658JqdGXA4X33pIWIf-8mBZCfaFgOiPOs5pPvGmDpOjQQrjNN15TtHASvGEWa6SvR57MxSf48tpihPjgcbN4-u5g4lZP7n_m7YtzRZXonQcxELF3k0mAu0IDWuiKTXnUEeuDOTlN16To4ZQsl3V0_PXFNHKuZkJwS4Q1r4yrz4wPEqdN0ci-ObC5_boNPg-FNe7LYRlinisbNULgpOEO6nMs5azpZj3vcgW3s8JzdHGMTr-sey7dpEyPLo2o27p5ZaiAJtXSmkhWLLZTt6ggts0o85w8vAqSPVegXu_fgFI-gYmPrSoebbLOXFgZ8dW71NaLTGsE73BzbK_7j_DkN4MZO_Bl8ADivwTrAe-FJ-5Cg9_ur22JcGrAhm0WKDXpnVZxf9A_BVueAsTe1Hf7TDs0d8HIGWLJz5Uhjn7jrrPjoWWGK5s8Ywbjk-B1G2QvTpUvo-Z2mJs9vHvKWhpPmEX10tLfMxAPmgkI1LiyE4kfrUj1NZ1kiWLuwCVv7d9RpNvUyFcWQGFydTKsxFa3qmbyL_PG7lFLaY_SFp3m00)

### 6.1 - Diagrama Entidade-Relacionamento
![Diagrama ER](http://www.plantuml.com/plantuml/svg/XLIzRjj03Dxr58INf0KyPEYIAO7ReKE2846w6imTPHEzEmhtOo28-p15Xpv1dy0lLahM6R8T88j4yVXz7ybFqatA67Fnhhc0XOIMLoNYxk_k7oNOS2h82Qo0PLn5zDYisH8OZiPHatvow53Ju3XGVkq89EQrJ0wYb62Dn40HlZIgyPLQ3gm2VvGK4tmBcIrQLIEupP5VIfRKa6RpAyoUjO78CeEt1k0pa4Ts6itdUhaNJtfxafT8eOz_DGVS0yMMtHwswDeA-TuhwJsJerP27xQIfSzm9ykoLzD7i_IQZwpBcTB-83R57TfvS6YmShFjjIJgzKuikPxcDYM5wZmJZaTA53TOEGROGA1QkIGDS4GjnPGExJ5yWL72EsXjTaLU0rrbvZ0CiQOLMbmEQQCRCcESANeEmyEKUOtvb7ToV4SXeKgSIni9cOhj9IDvoeeOp3WnMn8yacwCjNy_3AYMwpXMMt7xTw0P_ORjTZxVRc5l8roheP9IORYykhxwD3igapSOLtfSTtzUDzhtOLqTzRomgHHZvTwDeKw_8ZRSOIqTZyP9-kMUpp5aFnQzW6UFLQlJbwjt43Qxtv4nrUaJTBM5q7-mkkff3oThEdIhP5NcXeBL7y5_)


### 6.2 - Diagrama Relacional:
![Diagrama Relacional](http://www.plantuml.com/plantuml/svg/rLV1Rjim3BtxAuHSrWuDiCikGrSqSzpLQ58NTjDheDgCezMMF4aELZJzddt1lg0_DafD0YUHisO81imND-GZ9PAFf7kkD9MwBWll7V45dx2yblJbvyilK6J6L4sP8XMLbFGPpIKjAGbYRyeo82cJQG6UUc3S04fIC0xwiG8Yf9wAXeAB31HKvEE7Xb1I_h0Guj6VtGzgHaaG9sGOzKU3O0Umeka3pO5qHWga8aEHrGLqo9D7y06kcNv47VfQoippdh2CV29rZQ_JqvkhixELgjjT_Sbf2OXIMZAUhwHGKbQin6W-QffdLCFucy2Cc0FCByrAMAcP6jDKivdnUoz40PGtTLYJoQH5LLSWQunnG_tihKLw4qSNuI3OFrZZUjm4NboTaBNGqchI6dOr5ToHA-lKKcDBbTAogbMB4jrfiIt6D4Xau7OAddTJoO_YOC4aSXI7_I0vVWkZV25XGIWqmuFLiOjOOtyG1jUt7K8LCIQ6Y7x1478WnhM4RRCe0IcMZQbsiQskiXRj1clkWilGFn1h6i0I-xzmb5uKGZgANk0DjyKA8rGePbmtCuAUGTicErHEchRtZoqXBSsTW8si6gRjdz8PJ1dEr_Qi2ibonhSJXVpKZ5FDX4C9Fof8RTnIiXajNC7RZJ0s8fSMUDQgepESYVGUR-sg5lhLjN8KNBBKkeEKbRJutweROE_VzMx3w7h_8fj-RgzmHPK2dkzgBGdVQwmttdMVZBznN5xsRlTOlFuKizs-TzV68qB_vNXqrSr4DuwZQ7Y0ggtlnvtCRDly6xSR1adI-_eNOqCAKRRJPVUSJWNNfXwEsSkrStlyWK7zQDWBhqaS36n_99VXJRB305MzMazD3b8xlpn373AVTxlpELbyqk0bEbEgEWRTfvgI6AfYWIS3aREK7DaN3ZS9XPMVu2Ueja6bcbnS7NkU_Th5jVwbLlYDffItiR7DcUA9B1QYELD2ph3H99xinZO6mIlUTYR2bqwME5m71e3VSHCXImHOIPkN590ih-7Q3aj0pd1UUjwAm4lJ1MUCcQaaPTpSTRtLjg5OsyouFySt_Xlm6m00)

### 6.3 - Diagrama Físico:
![Diagrama Físico](http://www.plantuml.com/plantuml/svg/rLVDRjf04Bxp52ikWIf8ITIqKfL6CSP9hF0J6PFsXZRs0jkONNTtJHk5F4zFFVO9ycATDPWk3eOG8LNnmR9slXtFVFlDZ7qc5HOg6KUbFMHpDg33HE2dNqz_Y4GJAXDC9Ognm8YZ5Wz9nD7vqsz90ruQqP2WW8eW8YLvHvb6ZL546L7tCK5Sg14t30nsInAZ3mV6ei3iJYz-D1U324k97ae8hZeExeQ29ooqUSG5-ZAYYimiN8H4p5Rh4S3ILKi8_iDSV2n1OfzNNs1fMBvLjxhE9zJhEbuNDUfhu25M-1PBWigD-HDiaqJ8yZnQmXHLzwYiVMLh-dg7Q8W0stCRwEJa-khqT66grHQF38y9e6uipxwqlChHyN5rOIDZJAES4LprJ5SG7kb_ut00-cM-stAwljMwNjYfxED0qOb-IRtJQJfMsxI140Q30bCI4v50fZapa6kcVUrrpjscittcsdNV19vVxQEbt89uO6H_-FvPyl68ioNs3ghBxbDH_hCV6_O0Z-D4haE0TyMBpWO82WNG-fmTVKzlUyWZKLPMBbD4C2nHRQOUBJeDqgf1qscjDfsYEPNWiNm8jyFoouLiTpm7NAAAvpQSRdLBFTjS4DWAjIshgsJTjvkkq_RB2EBNM9s17L60x5JlmAc06FAKfgSb20Wzx6ErKkL971QPStAzSIvTUqToDO1ZtIPDiHwOKajRKu788WXyMS9vbKj8NGB4RVlEXUCjIP14HAMLlpl2pDstzmNvPljN0dAKQqbkp_U4Z2XCcMBAkQ13oegq159Mb655UI64_8n9a98We99nj9A9T5Bs5KrL-znCM5Xin1Fet_WMaYWwGl2k4baa3K43xRZXs6xBQeAcze-gR-_q7MWWDvRlTjhRYq2tWs85nF39GDXmNLqAyZq19K2ihpg2_q0osiWoUkcWITlwVCxashQUEFm1pRjXDd7QvJLOuo0NU5HPd45rjZVpc6s2sizvJvVM-DncwbrQ_lPVR_O8gurJ3Z1lUCffOlfUfzFQGSdrbaIv8SIYpyrSVB2jQrsyOYe8piV5rRv-HWSSIeEbSJjVVMEyChMQqiq51YfP55X6UQRjUOxvsbeMLW4MLI2gC2sgnz8PFCA_sby0)


### 6.4 = Diagrama de sequencia
#### 6.4.1 - Manter conta:
[![](https://img.plantuml.biz/plantuml/svg/ZLFBRjj03BplLn0-sO03fKLFFXInBIKnu3Q2BUVEIeonWAnLTrVfutTwAD1hFy4_rbaz7BijYkf0FJXB3cUe6-VP-kPGAiwziJHAsJdUYxQ68dfdy4q3CY9sj7DYLGsupdNDbQVHhJMLbwfeq-tBPNwUhkYElNpYBosaVxu4XRAEjcAVTIwdHauLxFa3EnaGyQ9DnWkbmWUwUjkrf1bjJObodecFtu_V35LCEJ9CuqUnKrfQpRWb1I3X_Zal6sqdgZkEEZqlLBhFifJ6TqasfVHX6-8kX7csl9zIdAoJB9bGnBMEca0gggrvqgMeeGAATMndj35UD9ELZurskYMcWihw6TX-nWvxTkYHIrrWZWQoGg9-7a6LlSNmXL0b--FFN8TQfISmfV5QC0pXEfMB5q4Lq5rcGGm8AILJkdcuNQsJ5Wh4rJbPWTD05bmOj35KYyLWIaeO49J0Da2A48CMD6urnUlSDw3ybV_AOFL-csp2eLqQpxFa_wWiJVMaxO431OVbE_weSiqTayu16fyi_BDd3p4DwOg3s9s46Adl6Ur0wf-D9LHtmI_ijXfCkjYJGQ-jPz-uG6X6hw-lfmYlGdWpWMbn45CLyflfByjoji8RSRN1dzPkuB2PFJca1vanb8Spd0is_82rS4tfqGR6aO5WtRJg1iJnK_y2)](https://editor.plantuml.com/uml/ZLFBRjj03BplLn0-sO03fKLFFXInBIKnu3Q2BUVEIeonWAnLTrVfutTwAD1hFy4_rbaz7BijYkf0FJXB3cUe6-VP-kPGAiwziJHAsJdUYxQ68dfdy4q3CY9sj7DYLGsupdNDbQVHhJMLbwfeq-tBPNwUhkYElNpYBosaVxu4XRAEjcAVTIwdHauLxFa3EnaGyQ9DnWkbmWUwUjkrf1bjJObodecFtu_V35LCEJ9CuqUnKrfQpRWb1I3X_Zal6sqdgZkEEZqlLBhFifJ6TqasfVHX6-8kX7csl9zIdAoJB9bGnBMEca0gggrvqgMeeGAATMndj35UD9ELZurskYMcWihw6TX-nWvxTkYHIrrWZWQoGg9-7a6LlSNmXL0b--FFN8TQfISmfV5QC0pXEfMB5q4Lq5rcGGm8AILJkdcuNQsJ5Wh4rJbPWTD05bmOj35KYyLWIaeO49J0Da2A48CMD6urnUlSDw3ybV_AOFL-csp2eLqQpxFa_wWiJVMaxO431OVbE_weSiqTayu16fyi_BDd3p4DwOg3s9s46Adl6Ur0wf-D9LHtmI_ijXfCkjYJGQ-jPz-uG6X6hw-lfmYlGdWpWMbn45CLyflfByjoji8RSRN1dzPkuB2PFJca1vanb8Spd0is_82rS4tfqGR6aO5WtRJg1iJnK_y2)

#### 6.4.2 - Manter veículo:
[![](https://img.plantuml.biz/plantuml/svg/bLHDZzCm4BtxLupsb4fPTK6SAe6sJSAsqW9Lc-qLpSP3rv8R5zifB7-70n8IfxrnpHzZxAHVm05wcDRsyyoyzyQzTXwjRpPQOEMDXJU6e-9DiULzLQajrXukNbjJUwhb1Q23k3W_7yzdS8EUFk5ZXFI_pq6PiGHBiZjL4IGB9SaD8ZeS28aUxz5HZyidyIYV277e2IvVTSLX14kZEJ7lhSbINIcqiAFsHzLeuo1PaKqXixoRGY4P5hu_LxfHTY2w59ohxvApJSjo3ibDKQOmVxSCyIw4SPbDKyYBsw8i1Z34hHhkw45LcfpON-OyiU4HB8mdXM3fOwESQh-rNuq8igeTGpkI4NcyiKAj908sh2thXF4EI7DYWq3jWHk3v3QiBGmX9u_w0Pa9y6UVCfy4LRZLh8GQWSKaZR0gfhFijeX8HboUT4jSWe4wAciQa34jXV9x9GLfDYGemcLPaX239f14RNavzWrp-F9xC-VyjlYe3Kf8vXehXFPdpLnJg72pPRFClLLhzEsJLSRzXTFixR9OXD9tytnS5lz4BZFr1sKtN9giOuBjzp0Y7PtEJaWEy_17nRwGSkybQV8auILusz3_bQQGtmL3TVkqPiQ27v3eH-1i-lPMB3twneNEHl3ywYhby2o45mFWjb4Q9oIT3zHn34_Une8S2ykkXh7UZpkV7n_Iw61Sv_-mDz-n--xa8GN2J5TSS-ly9_4B)](https://editor.plantuml.com/uml/bLHDZzCm4BtxLupsb4fPTK6SAe6sJSAsqW9Lc-qLpSP3rv8R5zifB7-70n8IfxrnpHzZxAHVm05wcDRsyyoyzyQzTXwjRpPQOEMDXJU6e-9DiULzLQajrXukNbjJUwhb1Q23k3W_7yzdS8EUFk5ZXFI_pq6PiGHBiZjL4IGB9SaD8ZeS28aUxz5HZyidyIYV277e2IvVTSLX14kZEJ7lhSbINIcqiAFsHzLeuo1PaKqXixoRGY4P5hu_LxfHTY2w59ohxvApJSjo3ibDKQOmVxSCyIw4SPbDKyYBsw8i1Z34hHhkw45LcfpON-OyiU4HB8mdXM3fOwESQh-rNuq8igeTGpkI4NcyiKAj908sh2thXF4EI7DYWq3jWHk3v3QiBGmX9u_w0Pa9y6UVCfy4LRZLh8GQWSKaZR0gfhFijeX8HboUT4jSWe4wAciQa34jXV9x9GLfDYGemcLPaX239f14RNavzWrp-F9xC-VyjlYe3Kf8vXehXFPdpLnJg72pPRFClLLhzEsJLSRzXTFixR9OXD9tytnS5lz4BZFr1sKtN9giOuBjzp0Y7PtEJaWEy_17nRwGSkybQV8auILusz3_bQQGtmL3TVkqPiQ27v3eH-1i-lPMB3twneNEHl3ywYhby2o45mFWjb4Q9oIT3zHn34_Une8S2ykkXh7UZpkV7n_Iw61Sv_-mDz-n--xa8GN2J5TSS-ly9_4B)

#### 6.4.3 - Manter Carona
[![](https://img.plantuml.biz/plantuml/svg/bLHDZzCm4BtxLupsb4fPTK6SAe6sJSAsqW9Lc-qLpSP3rv8R5zifB7-70n8IfxrnpHzZxAHVm05wcDRsyyoyzyQzTXwjRpPQOEMDXJU6e-9DiULzLQajrXukNbjJUwhb1Q23k3W_7yzdS8EUFk5ZXFI_pq6PiGHBiZjL4IGB9SaD8ZeS28aUxz5HZyidyIYV277e2IvVTSLX14kZEJ7lhSbINIcqiAFsHzLeuo1PaKqXixoRGY4P5hu_LxfHTY2w59ohxvApJSjo3ibDKQOmVxSCyIw4SPbDKyYBsw8i1Z34hHhkw45LcfpON-OyiU4HB8mdXM3fOwESQh-rNuq8igeTGpkI4NcyiKAj908sh2thXF4EI7DYWq3jWHk3v3QiBGmX9u_w0Pa9y6UVCfy4LRZLh8GQWSKaZR0gfhFijeX8HboUT4jSWe4wAciQa34jXV9x9GLfDYGemcLPaX239f14RNavzWrp-F9xC-VyjlYe3Kf8vXehXFPdpLnJg72pPRFClLLhzEsJLSRzXTFixR9OXD9tytnS5lz4BZFr1sKtN9giOuBjzp0Y7PtEJaWEy_17nRwGSkybQV8auILusz3_bQQGtmL3TVkqPiQ27v3eH-1i-lPMB3twneNEHl3ywYhby2o45mFWjb4Q9oIT3zHn34_Une8S2ykkXh7UZpkV7n_Iw61Sv_-mDz-n--xa8GN2J5TSS-ly9_4B)](https://editor.plantuml.com/uml/bLHDZzCm4BtxLupsb4fPTK6SAe6sJSAsqW9Lc-qLpSP3rv8R5zifB7-70n8IfxrnpHzZxAHVm05wcDRsyyoyzyQzTXwjRpPQOEMDXJU6e-9DiULzLQajrXukNbjJUwhb1Q23k3W_7yzdS8EUFk5ZXFI_pq6PiGHBiZjL4IGB9SaD8ZeS28aUxz5HZyidyIYV277e2IvVTSLX14kZEJ7lhSbINIcqiAFsHzLeuo1PaKqXixoRGY4P5hu_LxfHTY2w59ohxvApJSjo3ibDKQOmVxSCyIw4SPbDKyYBsw8i1Z34hHhkw45LcfpON-OyiU4HB8mdXM3fOwESQh-rNuq8igeTGpkI4NcyiKAj908sh2thXF4EI7DYWq3jWHk3v3QiBGmX9u_w0Pa9y6UVCfy4LRZLh8GQWSKaZR0gfhFijeX8HboUT4jSWe4wAciQa34jXV9x9GLfDYGemcLPaX239f14RNavzWrp-F9xC-VyjlYe3Kf8vXehXFPdpLnJg72pPRFClLLhzEsJLSRzXTFixR9OXD9tytnS5lz4BZFr1sKtN9giOuBjzp0Y7PtEJaWEy_17nRwGSkybQV8auILusz3_bQQGtmL3TVkqPiQ27v3eH-1i-lPMB3twneNEHl3ywYhby2o45mFWjb4Q9oIT3zHn34_Une8S2ykkXh7UZpkV7n_Iw61Sv_-mDz-n--xa8GN2J5TSS-ly9_4B)

#### 6.4.4 - Pedir Carona
[![](https://img.plantuml.biz/plantuml/svg/XLF1Rjim3BthAuXUcXoAPiDE0LgqYRNMm9eOZj4T2yPY2mAEvKbAsdxF3ZljA_9ZesK7iK_pnPBv-FZuID_vW2xiTvN2CbW76NgFRyJEgaO2N7A3TO2BxyxMWMfp0UWXNiRn-oo51mpqZfyHqf_7eALr11jo1ou99ZaRyjE8RWFAOC0jUkfnoIA6aeLIPr5mTTjLXxaGLLIohH5ATEsBmDjAYWM40xwXwe2IqOkHd6ozAU0Q6xvsv4K81Y7mwWGGRAmzXzm6OWH7l_Ri-VZd-DkgrYAM5EhqHgHa98jMZFwXbmNW0Rd2RKKldZ28K_dw2V8qqV3pKUSQsC0DE6dyXSsPJdeKagj1TP9Pr5qR7WpxnjR7lmTYhmmDqnHM0PuZwlOcgYKVo7JL5SWpKfckDZelG9Z5QgeGSYqVdk-BTBs2YQn2s7iHU9dfLPAk7YwdaM9OiBsFjIvj_Sfk9rDmZD4eCArnqTw87qi-YnfDvjHoWiRwbY7l662owMHzdNsPAgfaFxf-qzhlNsNQ97lf_yUgdUoE8QXuno93Jfsr9_9livcGrsPeRnpoUJK6coVI6YjkmMDHPASra_XWJ-UWFtXBKFRkzCPOQCYmiUfEYibVzmy0)](https://editor.plantuml.com/uml/XLF1Rjim3BthAuXUcXoAPiDE0LgqYRNMm9eOZj4T2yPY2mAEvKbAsdxF3ZljA_9ZesK7iK_pnPBv-FZuID_vW2xiTvN2CbW76NgFRyJEgaO2N7A3TO2BxyxMWMfp0UWXNiRn-oo51mpqZfyHqf_7eALr11jo1ou99ZaRyjE8RWFAOC0jUkfnoIA6aeLIPr5mTTjLXxaGLLIohH5ATEsBmDjAYWM40xwXwe2IqOkHd6ozAU0Q6xvsv4K81Y7mwWGGRAmzXzm6OWH7l_Ri-VZd-DkgrYAM5EhqHgHa98jMZFwXbmNW0Rd2RKKldZ28K_dw2V8qqV3pKUSQsC0DE6dyXSsPJdeKagj1TP9Pr5qR7WpxnjR7lmTYhmmDqnHM0PuZwlOcgYKVo7JL5SWpKfckDZelG9Z5QgeGSYqVdk-BTBs2YQn2s7iHU9dfLPAk7YwdaM9OiBsFjIvj_Sfk9rDmZD4eCArnqTw87qi-YnfDvjHoWiRwbY7l662owMHzdNsPAgfaFxf-qzhlNsNQ97lf_yUgdUoE8QXuno93Jfsr9_9livcGrsPeRnpoUJK6coVI6YjkmMDHPASra_XWJ-UWFtXBKFRkzCPOQCYmiUfEYibVzmy0)

#### 6.4.5 - Confirmar carona(passageiro)
[![](https://img.plantuml.biz/plantuml/svg/ZPDBRjim48RtFCKW6zk03GLT6aWHss9g0qqiI6gx3CRYr20WYmf9ENsWf-cY1-WHVB6ENewLTj6D87B-cVduStZhF5fV7NA1cJSM8dGEzwIj4IK7TAPBB3nStLbJU2hK5Q23PZ6CBw8Dl4DFp_YraNJ_Gz7AM8A4x55d1EDOAtAJHbq7X4AFEtJKwS9b4mgNGhn0mUnjsntcd5HyrlQ0a27lO4277TgdYaGhO6K7mTfeaQxM462f0qkE2T1hKxZWkrO_Wgmj97evPpO4SuYD9urWwQdIJfz-dNuQKHkbEPzQwaR96U6IzObyBrSfiAU-SbEmVC97hQPD0NAUrACZz6nWlBs7M2Oo_hX8Dzi7-BIMiGIju0Pg9C7LPXSOn5TJ82XKnl4NkZE8OVSFKRX8vQ1k8diQhZnQRH_kDl6z34TJg4hscu7GSwGmp-F9gwPdUpaRS_qDk-EF66Tl6OQWeFtfTwRDd1UENUHHgg_iY7jiCDkBWTBgeXw1_D-ucr0sd7X4dUCkfywacxzsPg-D_2_achH5AdgathZ1ZFGknwsvvsfya77IUlZc-deY50qdu6LkBeQJYvI6dOTrcaRzH7ByOfJd8B_e7VNtmvITNzcviRZb9yUFymy0)](https://editor.plantuml.com/uml/ZPDBRjim48RtFCKW6zk03GLT6aWHss9g0qqiI6gx3CRYr20WYmf9ENsWf-cY1-WHVB6ENewLTj6D87B-cVduStZhF5fV7NA1cJSM8dGEzwIj4IK7TAPBB3nStLbJU2hK5Q23PZ6CBw8Dl4DFp_YraNJ_Gz7AM8A4x55d1EDOAtAJHbq7X4AFEtJKwS9b4mgNGhn0mUnjsntcd5HyrlQ0a27lO4277TgdYaGhO6K7mTfeaQxM462f0qkE2T1hKxZWkrO_Wgmj97evPpO4SuYD9urWwQdIJfz-dNuQKHkbEPzQwaR96U6IzObyBrSfiAU-SbEmVC97hQPD0NAUrACZz6nWlBs7M2Oo_hX8Dzi7-BIMiGIju0Pg9C7LPXSOn5TJ82XKnl4NkZE8OVSFKRX8vQ1k8diQhZnQRH_kDl6z34TJg4hscu7GSwGmp-F9gwPdUpaRS_qDk-EF66Tl6OQWeFtfTwRDd1UENUHHgg_iY7jiCDkBWTBgeXw1_D-ucr0sd7X4dUCkfywacxzsPg-D_2_achH5AdgathZ1ZFGknwsvvsfya77IUlZc-deY50qdu6LkBeQJYvI6dOTrcaRzH7ByOfJd8B_e7VNtmvITNzcviRZb9yUFymy0)

#### 6.4.6 - Sair da vaga de carona(passageiro)
[![](https://img.plantuml.biz/plantuml/svg/RPFDRjf04CVl-nIZN9AeYK1HJqYj0dXfa0WWsssFQEATH2EPNRgxfcghFaqFFUKfUB6EFr0mgkM3xVdOt_pdx_iGqSTgMoeielEmnX3mXTWxjPC05xn36-5YvfsDPCq5O83cfHyVh-Vm2IDznnzDIlVSJvewJv2HttD1S9MoeN3TPDS1PJ3Y4mRgyf994qecIhr1mUt7zdGOGUPAwHmH2hG5bRWb6nqC8E3XrI38lSSNL6swr7L8KfdeXSur37370qz1W32ois7mYyrlTSoJaWPa1AcBn0YUlbKS-F3tyCUfMY-MEchXcqofI2OrcVIVvY3InYhSD7KK8fbD88pr1vbymmPcwUeHKftfzCiudw-MyFL1fneayW4Q5EbsUu91iY5RJsPSgEVhs5N_zC_hP2pJdVRDT0uSDePA4Wpf7dr5DnsWl5vEnykfNYnqSdbsvjJPP_RRliWoV1bbaSS6ibpoBEuXZz9hjPpDqyUw5yZrNxPveXiet2EN-5HIAusWd7zvTovVq_HS606fVBjmKOR3pjd3wvuuWAtHnGAenBr7fNfkECgQLGM5uE0gQwUw6mx5JNV3zzVAK7_RRnuvyQDGx9o0m4EUhu-sa_Y9UqSmZXMM_1E1QysUKNw4efFO6WVOkLVT2wtybVy0)](https://editor.plantuml.com/uml/RPFDRjf04CVl-nIZN9AeYK1HJqYj0dXfa0WWsssFQEATH2EPNRgxfcghFaqFFUKfUB6EFr0mgkM3xVdOt_pdx_iGqSTgMoeielEmnX3mXTWxjPC05xn36-5YvfsDPCq5O83cfHyVh-Vm2IDznnzDIlVSJvewJv2HttD1S9MoeN3TPDS1PJ3Y4mRgyf994qecIhr1mUt7zdGOGUPAwHmH2hG5bRWb6nqC8E3XrI38lSSNL6swr7L8KfdeXSur37370qz1W32ois7mYyrlTSoJaWPa1AcBn0YUlbKS-F3tyCUfMY-MEchXcqofI2OrcVIVvY3InYhSD7KK8fbD88pr1vbymmPcwUeHKftfzCiudw-MyFL1fneayW4Q5EbsUu91iY5RJsPSgEVhs5N_zC_hP2pJdVRDT0uSDePA4Wpf7dr5DnsWl5vEnykfNYnqSdbsvjJPP_RRliWoV1bbaSS6ibpoBEuXZz9hjPpDqyUw5yZrNxPveXiet2EN-5HIAusWd7zvTovVq_HS606fVBjmKOR3pjd3wvuuWAtHnGAenBr7fNfkECgQLGM5uE0gQwUw6mx5JNV3zzVAK7_RRnuvyQDGx9o0m4EUhu-sa_Y9UqSmZXMM_1E1QysUKNw4efFO6WVOkLVT2wtybVy0)

#### 6.4.7 - Enviar Mensagens(passageiro)
[![](https://img.plantuml.biz/plantuml/svg/XLJBZjCm5DtxAwwwePKwIe6kHW9D7vbf9Kgh96YMrMroPyOYiOFjb1aXleO5Wj_eZt7jjBHXGnU9Qvzp7-SUvyOwDAwfIe6vqmPw6xGM7qaQ3H6iDEz9XlG0BNooP4JDS9dB6fM3tgtHof4gmd7uqpsVR9PmXuw-uak07DTTqEm97QHazZAdWF8Rea27ExHqF9zFmz5yAeGl0wxUj_dW6kRoKJe40b9xYL2HyWrKe3JadbeWvCXO52s3gSSwcBnPfnb4MCl8OoEZTMMZR_wrbSNtgAAWXXKd1fD3FTUGQ4USpj2NHbfv-7dueOKNKUuPslOGaCoOJncVnX_YMGRIRWE8u3PPhs2sc6JRPCsh-qMSn20BU0T_ymjcNbsa91w7Gk21kCRwnYoMo5bB5f1NCF7P1V2lathvCOsJ39Z9cXBZLd6QJkvYw3Ui9ISQGXu6wOPW-Rb5DmXHkkbdMZr8Ko7KP2oxul1RvR9D5nwlO5tdaeKkho6keAd0ewZo8c4v16Ibk89gT_XLmHFkoR1-Z2gaPKDeyDExfrsgyy_aebKxHu_XKmHjGJVEy4iT-xxiyppHk9Ailz9EFiWSmroWy1lx2s_q9_P5vODpxMsSJg2JsgiJQSQriERzj9N_pUZrG5395WtQBnLwzVdMB1Kz-yPPqV_5ZWttVGeu7hrbzdWqvh2g40LrtNJsu8Nv4xArPZ_08iis9uFpURWaBCQpt17WFzrx8tWR5EqD4JUSZZy1Vm00)](https://editor.plantuml.com/uml/XLJBZjCm5DtxAwwwePKwIe6kHW9D7vbf9Kgh96YMrMroPyOYiOFjb1aXleO5Wj_eZt7jjBHXGnU9Qvzp7-SUvyOwDAwfIe6vqmPw6xGM7qaQ3H6iDEz9XlG0BNooP4JDS9dB6fM3tgtHof4gmd7uqpsVR9PmXuw-uak07DTTqEm97QHazZAdWF8Rea27ExHqF9zFmz5yAeGl0wxUj_dW6kRoKJe40b9xYL2HyWrKe3JadbeWvCXO52s3gSSwcBnPfnb4MCl8OoEZTMMZR_wrbSNtgAAWXXKd1fD3FTUGQ4USpj2NHbfv-7dueOKNKUuPslOGaCoOJncVnX_YMGRIRWE8u3PPhs2sc6JRPCsh-qMSn20BU0T_ymjcNbsa91w7Gk21kCRwnYoMo5bB5f1NCF7P1V2lathvCOsJ39Z9cXBZLd6QJkvYw3Ui9ISQGXu6wOPW-Rb5DmXHkkbdMZr8Ko7KP2oxul1RvR9D5nwlO5tdaeKkho6keAd0ewZo8c4v16Ibk89gT_XLmHFkoR1-Z2gaPKDeyDExfrsgyy_aebKxHu_XKmHjGJVEy4iT-xxiyppHk9Ailz9EFiWSmroWy1lx2s_q9_P5vODpxMsSJg2JsgiJQSQriERzj9N_pUZrG5395WtQBnLwzVdMB1Kz-yPPqV_5ZWttVGeu7hrbzdWqvh2g40LrtNJsu8Nv4xArPZ_08iis9uFpURWaBCQpt17WFzrx8tWR5EqD4JUSZZy1Vm00)

### 6.5 - Casos de uso
[![](https://img.plantuml.biz/plantuml/svg/TLBBJiCm4BpxA_P6U-WleDA2n85ALH58IBsid4rOrV5MjbCa7b_3eUB0aI_8Zx5k2ureo26nTcPdnxCPnuGXDRKpZie4II1mzPYWu40siNXZpc0glkIg2TXkstS1MLi5q451O2N06WD2oHPtHx9SYDPhGE0QAwfDNB7Ff1gQI1OZmOi1VIPeLrMGnXTJSIfqaqS_a7FojCSb51JssCGfsRnbEvTKikUzbq8YN2G950rQ_S8SOzIX7EHGc8c-MQ-PMnVa3fTGxzSKqBTRXC4l1zeFQEgEoD0SiT7hULS-1uDHvwlKNSnMkkZn2ACH3EuvDkZu6SFIBoJXy2zXJXgv2WPDzWISeKyKyXvwEczH6mk43LQuz7ad_IAxBOOwE_XdJDUabyHvfvhM5yKJwfNVSARDoEUoLqPF7iViEoaUx_DZj0zS-WsrdxPnkW8p9b_eF_eD)](https://editor.plantuml.com/uml/TLBBJiCm4BpxA_P6U-WleDA2n85ALH58IBsid4rOrV5MjbCa7b_3eUB0aI_8Zx5k2ureo26nTcPdnxCPnuGXDRKpZie4II1mzPYWu40siNXZpc0glkIg2TXkstS1MLi5q451O2N06WD2oHPtHx9SYDPhGE0QAwfDNB7Ff1gQI1OZmOi1VIPeLrMGnXTJSIfqaqS_a7FojCSb51JssCGfsRnbEvTKikUzbq8YN2G950rQ_S8SOzIX7EHGc8c-MQ-PMnVa3fTGxzSKqBTRXC4l1zeFQEgEoD0SiT7hULS-1uDHvwlKNSnMkkZn2ACH3EuvDkZu6SFIBoJXy2zXJXgv2WPDzWISeKyKyXvwEczH6mk43LQuz7ad_IAxBOOwE_XdJDUabyHvfvhM5yKJwfNVSARDoEUoLqPF7iViEoaUx_DZj0zS-WsrdxPnkW8p9b_eF_eD)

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
| **RF15** | Interceptar e registrar automaticamente em log eventos CRUD nas entidades monitoradas. | Obrigatório |
| **RF16** | Registrar eventos de inclusão de tokens de autenticação inválidos na lista de revogação. | Obrigatório |
| **RF17** | Disponibilizar consulta paginada e filtrada de logs de auditoria por entidade no painel administrativo. | Importante |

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
* O processo de gravação de logs em banco de dados deve adicionar latência mínima à transação de negócio original.

### 8.4 Segurança e Compatibilidade
* Proteção de dados via autenticação OAuth 2.0.
* Design Responsivo (Mobile, Tablet, Desktop).
* **Imutabilidade e Restrição de Histórico:** Dados da tabela de eventos de auditoria são geridos exclusivamente pelo sistema, não possuindo interfaces de alteração ou exclusão de dados. O acesso à visualização dessas informações deve ser estritamente restrito a usuários administradores autorizados devido à presença de dados sensíveis em formato JSON.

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
* **RN11:** **Consistência Transacional de Auditoria:** O evento de log (`CRUDEvent`) deve ser salvo obrigatoriamente dentro da mesma transação de banco de dados da operação original. Caso a operação falhe, o log não deve ser salvo; caso o log falhe, a operação original sofre *rollback*.

---

## 10 ARQUITETURA DO SISTEMA
* **Frontend:** Next.js (React).
* **Backend:** Django REST Framework + Django Channels.
* **Mensageria:** Kafka (Comunicação assíncrona e notificações).
* **Banco de Dados:** PostgreSQL.
* **Infraestrutura:** Docker + Google Cloud Platform.

### 10.1 Arquitetura de Auditoria e Histórico de Transações
A auditoria é implementada como uma camada transversal que intercepta operações de banco de dados e requisições HTTP, armazenando os eventos em tabelas específicas no mesmo banco de dados da aplicação. Os principais componentes são:

* **Middleware de auditoria**: captura informações da requisição (usuário autenticado, IP, URL etc.) e as associa aos eventos de auditoria.
* **Backend de Logging**: persiste cada evento como uma instância de um modelo de eventos (CRUDEvent), fornecido pelo componente de auditoria.
* **Modelos de visualização especializados (proxy)**: permitem consultas filtradas por tipo de entidade auditada, facilitando a navegação no módulo administrativo.
* **Configurações de auditoria**: definem quais modelos são rastreados e o comportamento do mecanismo.

### 10.2 Modelo de Dados da Auditoria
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

**10.2.1 Modelos de Visualização Especializados**
Para facilitar a consulta no módulo administrativo, são criados modelos **proxy** que filtram automaticamente os eventos por tipo de entidade alvo. Por exemplo:
* **Auditoria da Entidade B** – exibe apenas eventos do modelo B.
Esses proxies são registrados no admin com filtros e ordenação específicos, permitindo que os administradores visualizem separadamente o histórico de cada entidade de negócio.

**10.2.2 Auditoria de Tokens Revogados**
O sistema também audita a inclusão de tokens de autenticação em listas de revogação (blacklist). Toda vez que um token é invalidado (por exemplo, durante logout ou rotação de tokens), um evento de auditoria é gerado, reforçando a rastreabilidade das sessões.

### 10.3 Funcionamento da Auditoria
1. **Captura de eventos:** A cada operação de banco de dados nas entidades monitoradas, o mecanismo de auditoria dispara sinais internos que criam um registro de evento contendo o tipo do evento, representação JSON completa, campos modificados e metadados da requisição.
2. **Persistência:** O backend de logging salva imediatamente o evento na tabela de auditoria, dentro da mesma transação da operação original. Isso assegura consistência: ou a alteração e o log são confirmados juntos, ou nenhum dos dois persiste.
3. **Imutabilidade:** A tabela de eventos é gerida exclusivamente pelo sistema. Nenhuma lógica de negócio ou interface permite a modificação ou exclusão desses registros, preservando um histórico confiável.
4. **Escopo:** São auditadas as principais entidades de negócio e os tokens de autenticação revogados, garantindo cobertura sobre os processos críticos do sistema.

### 10.4 Acesso aos Logs de Auditoria
* **Módulo Administrativo:** O principal meio de consulta é o módulo administrativo do sistema, onde são disponibilizadas visões separadas por entidade (utilizando os modelos proxy). Cada visão oferece lista paginada, filtros por tipo de evento, usuário e data, além do detalhamento do objeto JSON e dos campos alterados.
* **Consultas Programáticas:** Os eventos podem ser acessados via ORM ou API de consulta do sistema, permitindo a geração de relatórios customizados ou integração com ferramentas de monitoramento.

---

## 11 PROCESSO DE DESENVOLVIMENTO

### 11.1 Metodologia Scrum
O projeto Raijmobi adota o framework Scrum com **sprints de 1 semana** (ciclos iterativos curtos) para entregar incrementos funcionais da plataforma de caronas compartilhadas, priorizando funcionalidades de maior valor (obrigatórias, importantes e desejáveis).

O Scrum é utilizado principalmente para:
* **Dividir responsabilidades** entre os membros da equipe, definindo papéis claros (Product Owner, Scrum Master, Time de Desenvolvimento).
* **Discutir sobre o projeto** de forma contínua, por meio das cerimônias (planejamento, daily, revisão e retrospectiva), garantindo alinhamento e transparência.
* **Organizar trabalhos e entregas** em sprints semanais, com planejamento definido e metas claras, permitindo acompanhamento do progresso e adaptação rápida a mudanças.

### 11.2 Kanban
Além do framework Scrum, o projeto Raijmobi utilizará o **Kanban** como método complementar para organizar, visualizar e gerenciar o fluxo de atividades diárias. Enquanto o Scrum organiza o trabalho em sprints semanais com papéis e cerimônias definidas, o Kanban oferece uma visão contínua e transparente do andamento das tarefas, permitindo identificar gargalos e otimizar a produtividade da equipe.

#### 11.2.1 Objetivos do Kanban no Projeto
* **Visualizar o trabalho:** Representar todas as atividades (histórias de usuário, tarefas técnicas, correções de bugs) em um quadro compartilhado.
* **Limitar o trabalho em progresso (WIP):** Evitar sobrecarga da equipe, definindo quantas tarefas podem estar simultaneamente em cada etapa.
* **Gerenciar o fluxo:** Identificar rapidamente tarefas paradas ou com impedimentos, priorizando a conclusão antes de iniciar novas.
* **Melhoria contínua:** Usar métricas como tempo de ciclo e lead time para ajustar processos.

#### 11.2.2 Estrutura do Quadro Kanban
O quadro será composto pelas seguintes colunas, adaptadas à realidade do Raijmobi:
1. **Backlog (a fazer):** Itens priorizados pelo Product Owner, ainda não iniciados.
2. **Em análise / Especificação:** Tarefas que exigem refinamento ou definição de critérios de aceite.
3. **Em desenvolvimento:** Tarefas sendo implementadas pelo time de desenvolvimento.
4. **Em teste / Revisão:** Funcionalidades prontas aguardando testes (unitários, integração, aceitação).
5. **Concluído / Pronto para produção:** Tarefas finalizadas, testadas e aprovadas, prontas para implantação.

#### 11.2.3 Vantagens para o Projeto Raijmobi
* **Transparência total:** Qualquer membro sabe o que está sendo feito, por quem e há quanto tempo.
* **Redução de retrabalho:** Tarefas bloqueadas são identificadas cedo.
* **Foco na conclusão:** Limitar WIP força a equipe a terminar antes de puxar novas tarefas.
* **Adaptabilidade:** Mudanças de prioridade (ex.: nova regra de negócio urgente) são facilmente refletidas no quadro.

### 11.3 Histórias de Usuário (Backlog do Produto)

| Descrição Resumida | Prioridade | Story Points | Status | Responsável |
| :--- | :---: | :---: | :---: | :---: |
| Autenticação e cadastro via Google ou e-mail (aplica RN01) | Obrigatório | 3 | A Fazer | - |
| Edição de perfil pessoal (nome, contato, foto) | Obrigatório | 2 | A Fazer | - |
| Cadastro de veículo (modelo, placa, cor, capacidade) | Obrigatório | 5 | A Fazer | - |
| Publicar carona com origem, destino, data/hora, vagas, valor e veículo (aplica RN02) | Obrigatório | 8 | A Fazer | - |
| Gerenciar solicitações: aceitar/recusar passageiros (aplica RN03) | Obrigatório | 5 | A Fazer | - |
| Desativar oferta de carona (aplica RN04) | Importante | 3 | A Fazer | - |
| Bloqueio automático de solicitações no horário de saída (aplica RN05) | Obrigatório | 3 | A Fazer | - |
| Definição e alteração de preço da carona (aplica RN08) | Importante | 2 | A Fazer | - |
| Buscar caronas com filtros (horário, localização, preço) | Importante | 8 | A Fazer | - |
| Solicitar vaga em uma carona disponível | Obrigatório | 3 | A Fazer | - |
| Cancelamento de reserva (passageiro/motorista) antes da saída (aplica RN06) | Importante | 5 | A Fazer | - |
| Visualização de histórico de viagens (agendadas, concluídas, canceladas) | Desejável | 5 | A Fazer | - |
| Chat grupal para participantes confirmados (aplica RN07) | Desejável | 13 | A Fazer | - |
| Penalidade para motorista/passageiro que cancela recorrentemente (aplica RN09 e RN10) | Desejável | 8 | A Fazer | - |

### 11.4 Requisitos Funcionais (Detalhamento Técnico)

| Descrição | Importância | Story Points | Status | Responsável |
| :--- | :---: | :---: | :---: | :---: |
| Permitir edição de dados pessoais (nome, contato, foto) | Obrigatório | 2 | A Fazer | - |
| Permitir registro de informações do veículo (modelo, placa, cor, capacidade) | Obrigatório | 3 | A Fazer | - |
| Permitir publicação de caronas com origem, destino, data/hora, vagas e detalhes do veículo | Obrigatório | 5 | A Fazer | - |
| Fornecer filtros avançados de pesquisa (horário, proximidade, etc.) | Importante | 8 | A Fazer | - |
| Permitir que o motorista desative uma carona | Importante | 2 | A Fazer | - |
| Permitir que passageiros solicitem reservas em caronas disponíveis | Obrigatório | 3 | A Fazer | - |
| Notificar motoristas sobre novas solicitações de reserva | Importante | 5 | A Fazer | - |
| Permitir que motoristas aceitem ou recusem solicitações | Obrigatório | 3 | A Fazer | - |
| Permitir cancelamento de reservas antes da hora da viagem | Importante | 3 | A Fazer | - |
| Bloquear novas solicitações ao atingir o horário de saída | Obrigatório | 2 | A Fazer | - |
| Fornecer chat grupal para participantes de carona confirmada | Desejável | 13 | A Fazer | - |
| Manter histórico completo de caronas realizadas e programadas | Desejável | 5 | A Fazer | - |
| Penalizar motorista que cancelar corrida no meio do período estipulado | Desejável | 8 | A Fazer | - |
| Penalizar usuário (motorista/passageiro) por cancelamentos recorrentes com aviso no perfil | Desejável | 8 | A Fazer | - |

### 11.5 Regras de Negócio (Transversais)

| Descrição | Story Points | Status | Responsável |
| :--- | :---: | :---: | :---: |
| No primeiro acesso, usuário deve obrigatoriamente definir perfil "Motorista" ou "Passageiro". | 2 | A Fazer | - |
| Impedir cadastro de oferta de carona com dados incompletos. | 1 | A Fazer | - |
| Trava sistêmica que impede aceitar mais passageiros do que a capacidade do veículo. | 3 | A Fazer | - |
| Ao desativar carona com confirmações, pagamentos antecipados são estornados. | 5 | A Fazer | - |
| Ao atingir horário agendado, status muda para "Em viagem" e bloqueia novos pedidos. | 2 | A Fazer | - |
| Cancelamento de reserva antes da viagem libera a vaga imediatamente. | 2 | A Fazer | - |
| Chat do grupo só é liberado após confirmação formal da vaga pelo motorista. | 3 | A Fazer | - |
| Preço definido pelo motorista só pode ser alterado até a confirmação da corrida. | 2 | A Fazer | - |
| Desistências constantes resultam em advertência visível no perfil do usuário. | 5 | A Fazer | - |
| Após advertências, usuário é suspenso por período determinado. | 3 | A Fazer | - |
| Viagens só podem ser agendadas com até 3 meses de antecedência. | 1 | A Fazer | - |
| Motorista não vê localização em tempo real do passageiro, apenas ponto de destino. | 1 | A Fazer | - |
---

## 12 PENDÊNCIAS E DEFINIÇÕES FUTURAS
* Definir o mecanismo técnico de recorrência de caronas.
* Refinar o fluxo de aceite e transações financeiras (se aplicável).
* **Desempenho da Auditoria:** Cada operação auditada gera uma inserção adicional no banco de dados, acrescentando uma pequena latência. Em ambientes de alta carga, recomenda-se avaliar alternativas como backends assíncronos (por exemplo, filas de mensagens utilizando o Kafka).
* **Privacidade dos Logs:** O registro completo do objeto inclui campos sensíveis. O acesso às visões de auditoria deve ser restrito a usuários autorizados.
* **Retenção de Eventos:** Não há política automática de expurgo. É recomendável definir uma estratégia de arquivamento periódico para evitar crescimento ilimitado da tabela de eventos no banco de dados.
* **Extensibilidade:** Para auditar novas entidades, basta adicioná-las à configuração de modelos monitorados e, se desejado, criar proxies administrativos seguindo o padrão existente.

---

## 13 CONCLUSÃO
O RajiMobi consolida tecnologias de ponta para resolver problemas de mobilidade urbana. Com uma arquitetura robusta baseada em microserviços, mecanismo dedicado para rastreabilidade completa e imutabilidade dos registros (logs de auditoria) e regras de negócio claras focadas na segurança e compromisso dos usuários, a plataforma está preparada para escala e evolução contínua.