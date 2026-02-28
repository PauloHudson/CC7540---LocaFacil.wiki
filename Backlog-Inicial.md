# Histórias de Usuário - LocaFácil

## Lista de Histórias

1) HU1 -  Como visitante, quero me cadastrar informando meus dados, para criar uma conta e poder acessar a plataforma.

2) HU2 - Como visitante, quero fazer login com minhas credenciais, para entrar na plataforma e utilizar as funcionalidades de locação.

3) HU3 - Como usuário autenticado, quero visualizar a listagem de veículos e eletrônicos disponíveis, para escolher um veículo para locação.

4) HU4 - Como usuário autenticado, quero iniciar uma locação a partir de um item selecionado, para prosseguir com o processo de reserva do veículo ou eletrônico.

5) HU5 - Como usuário autenticado, quero selecionar uma opção de seguro ao locar um veículo, para reduzir riscos e aumentar minha segurança durante o uso.

6)  HU6 -Como usuário autenticado, quero realizar o pagamento de uma locação escolhendo um método de pagamento, para finalizar a contratação e validar a locação.

7)  HU7 -Como usuário autenticado, quero ver o tempo restante da minha locação, para me organizar para devolução e evitar problemas com atraso.

8)  HU8 -Como administrador, quero acessar um painel administrativo, para gerenciar os recursos do sistema de forma centralizada.

9)  HU9 -Como administrador, quero cadastrar um veículo ou eletrônico com suas informações, para disponibilizá-lo para locação na plataforma.

10)  HU10 - Como administrador, quero listar os veículos e eletrônicos cadastrados, para auditar e controlar o catálogo disponível.

11)  HU11 - Como administrador, quero listar usuários cadastrados, para acompanhar a base de clientes e administrar permissões.

12)  HU12 - Como administrador, quero tornar um usuário administrador, para delegar tarefas de gestão do sistema.

13) HU13 - Como administrador, quero desativar um usuário, para impedir o uso indevido do sistema e manter a segurança operacional.

---

## Análise das Histórias de Usuário

### Conformidade com INVEST

| ID | História | Independente | Negociável | Valiosa | Estimável | Pequena | Testável |
|----|----------|--------------|------------|---------|-----------|---------|----------|
| 1  | Cadastro de visitante | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2  | Login | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 3  | Listar itens disponíveis | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 4  | Iniciar locação | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 5  | Selecionar seguro | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 6  | Realizar pagamento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 7  | Ver tempo restante | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 8  | Acessar painel admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 9  | Cadastrar item | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 10 | Listar itens (admin) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 11 | Listar usuários | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 12 | Tornar admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 13 | Desativar usuário | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

**Observação (para manter INVEST):**  
As histórias **4, 5, 6 e 7** dependem de existir uma **locação criada com datas**. Como a lista não possui uma história explícita de “definir datas” e “confirmar criação”, isso deve ser tratado como **critério de aceite** dentro da História 4 (iniciar locação), garantindo que ela permaneça estimável e testável.

---

# Priorização MoSCoW das Histórias de Usuário

## Must Have (M) — Essencial para o produto funcionar (MVP)

| ID | História | Justificativa |
|----|----------|---------------|
| 1  | Cadastro de usuário | Sem conta não há identificação do cliente nem como associar locações/pagamentos |
| 2  | Login | Requisito básico para acesso seguro às funcionalidades |
| 3  | Listar veículos e eletrônicos disponíveis | Sem catálogo não existe jornada de escolha/locação |
| 4  | Iniciar locação | É o início do processo principal; deve incluir seleção de datas e confirmação da reserva |
| 6  | Realizar pagamento | Sem pagamento a locação não se concretiza (valor para o negócio) |
| 8  | Acessar painel admin | Sem isso não há como operar o sistema e manter catálogo/usuários |
| 9  | Cadastrar veículo/eletrônico | Necessário para existir oferta no catálogo |
| 10 | Listar itens cadastrados (admin) | Controle operacional mínimo do catálogo |
| 11 | Listar usuários (admin) | Administração e suporte básico (visão e controle da base) |

**Justificativa geral:** Compõem o fluxo mínimo "entrar → escolher item → iniciar locação (com datas) → pagar" e o mínimo para o admin operar (manter itens e usuários).

---

## Should Have (S) — Muito importante, mas não impede o MVP

| ID | História | Justificativa |
|----|----------|---------------|
| 5  | Selecionar seguro | Agrega valor e reduz risco, mas pode ser opcional no MVP |
| 7  | Ver tempo restante | Melhora experiência do usuário e reduz atrasos, mas locação funciona sem isso |

---

## Could Have (C) — Desejável, mas opcional no curto prazo

| ID | História | Justificativa |
|----|----------|---------------|
| 12 | Tornar um usuário administrador | Facilita operação, mas pode ser resolvido manualmente inicialmente |
| 13 | Desativar um usuário | Importante para moderação, mas pode ser postergado para reduzir complexidade |

---

## Won't Have (W) — Fora do escopo desta entrega

Nenhuma das histórias listadas foi classificada como "Won't Have" nesta entrega.

---

# Critérios de Aceite Funcional e Não Funcional (Gherkin)

## HISTÓRIA 1 – CADASTRO

### Cenário 1: Cadastro com sucesso (pessoa física)

```gherkin
Given que sou um visitante não autenticado
And estou na página de cadastro
When preencho os campos "nome completo", "CPF", "e-mail", "telefone" e "senha"
And clico no botão "Cadastrar"
Then devo ver a mensagem "Cadastro realizado com sucesso"
And devo ser redirecionado para a página de login
And devo receber um e-mail de confirmação
```

### Cenário 2: Cadastro com CPF já existente

```gherkin
Given que sou um visitante não autenticado
And já existe um usuário cadastrado com CPF "123.456.789-00"
When tento me cadastrar com o CPF "123.456.789-00"
Then devo ver a mensagem de erro "CPF já cadastrado"
And devo permanecer na página de cadastro
```

### Cenário 3: Cadastro com e-mail inválido

```gherkin
Given que sou um visitante não autenticado
When preencho o campo e-mail com "email_invalido"
And clico no botão "Cadastrar"
Then devo ver a mensagem de erro "E-mail inválido"
```

### Critérios Não Funcionais

- RNF-01: Cadastro em até 3 segundos  
- RNF-02: Senha com hash bcrypt  
- RNF-03: Responsivo mobile  
- RNF-04: Validação frontend e backend  

---

## HISTÓRIA 2 – LOGIN

### Cenário 1: Login válido

```gherkin
Given que sou um usuário cadastrado com e-mail "user@example.com" e senha "senha123"
And estou na página de login
When preencho o campo e-mail com "user@example.com"
And preencho o campo senha com "senha123"
And clico no botão "Entrar"
Then devo ser autenticado com sucesso
And devo ser redirecionado para a página de listagem de veículos
And devo ver meu nome no cabeçalho da aplicação
```

### Cenário 2: Senha incorreta

```gherkin
Given que sou um usuário cadastrado com e-mail "user@example.com"
When preencho o campo e-mail com "user@example.com"
And preencho o campo senha com "senha_errada"
And clico no botão "Entrar"
Then devo ver a mensagem de erro "E-mail ou senha incorretos"
And devo permanecer na página de login
```

### Cenário 3: Usuário inexistente

```gherkin
Given que não existe um usuário com e-mail "naoexiste@example.com"
When tento fazer login com esse e-mail
Then devo ver a mensagem de erro "E-mail ou senha incorretos"
```

### Critérios Não Funcionais

- RNF-01: Login em até 2 segundos  
- RNF-05: JWT expira em 24h  
- RNF-06: 5 tentativas em 15min  

---

## HISTÓRIA 3 – LISTAR ITENS

### Cenário 1: Listar veículos

```gherkin
Given que sou um usuário autenticado
And existem 10 veículos disponíveis no sistema
When acesso a página "Veículos"
Then devo ver a lista com os 10 veículos
And cada veículo deve exibir "foto", "nome", "marca", "modelo" e "preço por dia"
And devo ver apenas veículos com status "disponível"
```

### Cenário 2: Listar eletrônicos

```gherkin
Given que sou um usuário autenticado
And existem 5 eletrônicos disponíveis no sistema
When acesso a página "Eletrônicos"
Then devo ver a lista com os 5 eletrônicos
And cada eletrônico deve exibir "foto", "nome", "especificações" e "preço por dia"
```

### Cenário 3: Nenhum item disponível

```gherkin
Given que sou um usuário autenticado
And não existem veículos disponíveis no sistema
When acesso a página "Veículos"
Then devo ver a mensagem "Nenhum veículo disponível no momento"
```

### Critérios Não Funcionais

- RNF-01: Carregamento até 3s  
- RNF-07: 20 itens por página  
- RNF-08: Imagens WebP  

---

## HISTÓRIA 4 – INICIAR LOCAÇÃO

> Nota: Como não existe uma história separada de “definir datas” e “confirmar locação” na lista, estes comportamentos são tratados como parte desta história para garantir que o fluxo seja implementável e testável.

### Cenário 1: Iniciar locação de veículo com datas válidas

```gherkin
Given que sou um usuário autenticado
And estou visualizando a listagem de veículos
When clico no botão "Alugar" de um veículo disponível
Then devo ser redirecionado para a página de detalhes da locação
And devo ver as informações completas do veículo selecionado
And devo ver os campos "data de início" e "data de término"
```

### Cenário 2: Tentar confirmar locação sem preencher datas

```gherkin
Given que estou na página de detalhes da locação
When clico no botão "Confirmar Locação" sem preencher as datas
Then devo ver a mensagem de erro "Por favor, preencha as datas"
And devo permanecer na página de detalhes da locação
```

### Cenário 3: Data final anterior à data inicial

```gherkin
Given que estou na página de detalhes da locação
When seleciono a data de início como "2026-03-10"
And seleciono a data de término como "2026-03-05"
Then devo ver a mensagem de erro "A data de término deve ser posterior à data de início"
```

### Cenário 4: Item indisponível no período

```gherkin
Given que estou na página de detalhes da locação do veículo "Fiat Uno"
And o veículo já está reservado de "2026-03-05" a "2026-03-10"
When seleciono datas de "2026-03-08" a "2026-03-12"
And clico em "Confirmar Locação"
Then devo ver a mensagem "Este item não está disponível para o período selecionado"
And não devo criar a locação
```

### Critérios Não Funcionais

- RNF-01: Navegação < 1s e confirmação em até 2s  
- RNF-04: Validação frontend e backend  
- RNF-10: Datas em ISO 8601  
- RNF-11: Bloqueio de datas reservadas  
- RNF-13: Validação de disponibilidade em tempo real  
- RNF-14: Integridade transacional ao criar locação  

---

## HISTÓRIA 5 – SEGURO

### Cenário 1: Seguro básico para veículo

```gherkin
Given que estou criando uma locação de veículo
And existem opções de seguro disponíveis
When seleciono o seguro "Básico - R$ 20,00/dia"
Then o valor do seguro deve ser adicionado ao total
```

### Cenário 2: Locação de veículo sem seguro

```gherkin
Given que estou criando uma locação de veículo
When não seleciono nenhum seguro
Then devo ver um aviso "Você optou por não contratar seguro"
And devo poder prosseguir com a locação
```

### Cenário 3: Eletrônico sem seguro

```gherkin
Given que estou criando uma locação de eletrônico
Then não devo ver a opção de contratar seguro
```

### Critérios Não Funcionais

- RNF-12: Opções de seguro configuráveis  
- RNF-01: Cálculo atualizado em tempo real  

---

## HISTÓRIA 6 – PAGAMENTO

### Cenário 1: Cartão aprovado

```gherkin
Given que tenho uma locação com status "Pendente de Pagamento"
And estou na página de pagamento
When seleciono a forma de pagamento "Cartão de Crédito"
And realizo o pagamento com sucesso
Then devo ver a mensagem "Pagamento aprovado com sucesso"
And a locação deve mudar o status para "Ativa"
```

### Cenário 2: Pagamento recusado

```gherkin
Given que tenho uma locação com status "Pendente de Pagamento"
When tento realizar o pagamento e ele é recusado
Then devo ver a mensagem "Pagamento recusado"
And a locação deve permanecer "Pendente de Pagamento"
```

### Cenário 3: PIX

```gherkin
Given que tenho uma locação com status "Pendente de Pagamento"
When seleciono a forma de pagamento "PIX"
Then devo ver um QR Code para pagamento
And a locação deve ficar com status "Aguardando Pagamento"
```

### Critérios Não Funcionais

- RNF-15: Timeout 30s  
- RNF-16: Retry automático  
- RNF-17: Idempotência  
- RNF-02: HTTPS/TLS para dados sensíveis  

---

## HISTÓRIA 7 – TEMPO RESTANTE

### Cenário 1: Mostrar dias restantes

```gherkin
Given que tenho uma locação ativa com data final "2026-03-10"
And a data atual é "2026-03-05"
When acesso a tela de "Minhas Locações"
Then devo ver "5 dias restantes"
```

### Cenário 2: Próxima do vencimento

```gherkin
Given que tenho uma locação ativa
And faltam 2 dias para o término
When acesso a tela de "Minhas Locações"
Then devo ver um alerta de vencimento
```

### Cenário 3: Vencida

```gherkin
Given que tenho uma locação ativa
And a data de término foi ultrapassada
When acesso a tela de "Minhas Locações"
Then devo ver a locação como "Vencida"
```

### Critérios Não Funcionais

- RNF-18: Precisão temporal  
- RNF-19: Notificações proativas (opcional)  

---

## HISTÓRIA 8 – PAINEL ADMIN

### Cenário 1: Admin acessa painel

```gherkin
Given que sou um usuário com perfil "Administrador"
And estou autenticado
When acesso "/admin/dashboard"
Then devo ver o painel administrativo
```

### Cenário 2: Usuário comum bloqueado

```gherkin
Given que sou um usuário autenticado sem perfil de administrador
When acesso "/admin/dashboard"
Then devo ser bloqueado por permissão
```

### Critérios Não Funcionais

- RNF-22: RBAC no backend  
- RNF-20: Auditoria de acesso  
- RNF-01: Carregar em até 2s  

---

## HISTÓRIA 9 – CADASTRAR ITEM

### Cenário 1: Cadastrar veículo

```gherkin
Given que sou administrador autenticado
When cadastro um novo veículo com placa única
Then o item deve ser salvo
And o status deve ser "Disponível"
```

### Cenário 2: Placa duplicada

```gherkin
Given que já existe um veículo com placa "ABC-1234"
When tento cadastrar um novo veículo com placa "ABC-1234"
Then devo ver erro "Placa já cadastrada"
And o cadastro não deve ser concluído
```

### Critérios Não Funcionais

- RNF-23: Upload 5MB  
- RNF-24: Resize automático  
- RNF-22: RBAC  
- RNF-01: Resposta em até 3s  

---

## HISTÓRIA 10 – LISTAR ITENS ADMIN

### Cenário 1: Listar itens

```gherkin
Given que sou administrador autenticado
When acesso "Admin - Veículos"
Then devo ver a lista de veículos cadastrados
```

### Critérios Não Funcionais

- RNF-07: Paginação  
- RNF-25: Filtros sem reload (se implementado)  
- RNF-01: Carregar em até 2s  

---

## HISTÓRIA 11 – LISTAR USUÁRIOS

### Cenário 1: Listar usuários

```gherkin
Given que sou administrador autenticado
When acesso "Admin - Usuários"
Then devo ver a lista paginada de usuários
```

### Critérios Não Funcionais

- RNF-26: LGPD (mascaramento)  
- RNF-22: RBAC  
- RNF-01: Carregar em até 2s  

---

## HISTÓRIA 12 – PROMOVER USUÁRIO (TORNAR ADMIN)

### Cenário 1: Promover usuário

```gherkin
Given que sou administrador autenticado
And existe um usuário "João" com perfil "Cliente"
When clico em "Tornar Admin"
Then o perfil de "João" deve mudar para "Administrador"
```

### Critérios Não Funcionais

- RNF-20: Auditoria  
- RNF-27: Hierarquia de permissões (se aplicável)  
- RNF-22: RBAC  

---

## HISTÓRIA 13 – DESATIVAR USUÁRIO

### Cenário 1: Desativar usuário sem locação ativa

```gherkin
Given que sou administrador autenticado
And existe um usuário "Carlos" ativo
And "Carlos" não possui locações em andamento
When desativo o usuário
Then o status deve mudar para "Inativo"
And o usuário não deve conseguir fazer login
```

### Cenário 2: Bloquear desativação com locação ativa

```gherkin
Given que existe um usuário com locação em andamento
When tento desativar o usuário
Then devo ver erro "Não é possível desativar usuário com locações ativas"
```

### Critérios Não Funcionais

- RNF-28: Soft delete  
- RNF-29: Notificação de status  
- RNF-20: Auditoria  
- RNF-22: RBAC  

---

## TABELA COMPLETA DE RNFs

| ID | Descrição | Categoria | Prioridade |
|----|----------|----------|------------|
| RNF-01 | Performance | Performance | Must |
| RNF-02 | Segurança dados | Segurança | Must |
| RNF-03 | Responsividade | Usabilidade | Must |
| RNF-04 | Validação dupla | Confiabilidade | Must |
| RNF-05 | Sessão JWT | Segurança | Must |
| RNF-06 | Anti brute force | Segurança | Should |
| RNF-07 | Paginação | Usabilidade | Should |
| RNF-08 | WebP | Performance | Should |
| RNF-09 | Persistência estado | Usabilidade | Could |
| RNF-10 | ISO 8601 | Padronização | Must |
| RNF-11 | Bloqueio datas | Confiabilidade | Must |
| RNF-12 | Regras configuráveis | Manutenibilidade | Should |
| RNF-13 | Validação disponibilidade | Confiabilidade | Must |
| RNF-14 | ACID | Integridade | Must |
| RNF-15 | Timeout 30s | Confiabilidade | Must |
| RNF-16 | Retry automático | Confiabilidade | Should |
| RNF-17 | Idempotência | Confiabilidade | Must |
| RNF-18 | Precisão temporal | Precisão | Should |
| RNF-19 | Notificação prévia | Usabilidade | Could |
| RNF-20 | Auditoria | Rastreabilidade | Must |
| RNF-21 | Regras configuráveis cancelamento | Manutenibilidade | Could |
| RNF-22 | RBAC | Segurança | Must |
| RNF-23 | Upload 5MB | Usabilidade | Should |
| RNF-24 | Resize automático | Performance | Should |
| RNF-25 | Filtro sem reload | Usabilidade | Could |
| RNF-26 | LGPD | Segurança | Must |
| RNF-27 | Hierarquia permissões | Segurança | Could |
| RNF-28 | Soft delete | Integridade | Should |
| RNF-29 | Notificação status | Transparência | Should |
| RNF-30 | Uptime 99.5% | Disponibilidade | Must |
| RNF-31 | Backup diário | Recuperação | Must |
| RNF-32 | Escalabilidade | Escalabilidade | Should |