# Histórias de Usuário - LocaFácil

## Lista de Histórias

1) Como visitante, quero me cadastrar informando meus dados, para criar uma conta e poder acessar a plataforma.

2) Como visitante, quero fazer login com minhas credenciais, para entrar na plataforma e utilizar as funcionalidades de locação.

3) Como usuário autenticado, quero visualizar a listagem de veículos e eletrônicos disponíveis, para escolher um veículo para locação.

4) Como usuário autenticado, quero iniciar uma locação a partir de um item selecionado, para prosseguir com o processo de reserva do veículo ou eletrônico.

5) Como usuário autenticado, quero informar a data de início e a data de término da locação, para definir o período de uso e permitir o cálculo do valor.

6) Como usuário autenticado, quero selecionar uma opção de seguro ao locar um veículo, para reduzir riscos e aumentar minha segurança durante o uso.

7) Como usuário autenticado, quero confirmar a criação da locação, para garantir a reserva do item no período selecionado.

8) Como usuário autenticado, quero realizar o pagamento de uma locação escolhendo um método de pagamento, para finalizar a contratação e validar a locação.

9) Como usuário autenticado, quero ver o tempo restante da minha locação, para me organizar para devolução e evitar problemas com atraso.

10) Como usuário autenticado, quero cancelar uma locação quando permitido, para evitar cobranças e liberar o item caso eu não vá utilizá-lo.

11) Como administrador, quero acessar um painel administrativo, para gerenciar os recursos do sistema de forma centralizada.

12) Como administrador, quero cadastrar um veículo ou eletrônico com suas informações, para disponibilizá-lo para locação na plataforma.

13) Como administrador, quero listar os veículos e eletrônicos cadastrados, para auditar e controlar o catálogo disponível.

14) Como administrador, quero listar usuários cadastrados, para acompanhar a base de clientes e administrar permissões.

15) Como administrador, quero tornar um usuário administrador, para delegar tarefas de gestão do sistema.

16) Como administrador, quero desativar um usuário, para impedir o uso indevido do sistema e manter a segurança operacional.

---

## Análise das Histórias de Usuário

### Conformidade com INVEST

| ID | História | Independente | Negociável | Valiosa | Estimável | Pequena | Testável | Observações |
|----|----------|--------------|------------|---------|-----------|-------|----------|-------------|
| 1  | Cadastro de visitante | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | História bem definida e independente |
| 2  | Login | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende logicamente de 1, mas tecnicamente independente |
| 3  | Listar itens disponíveis | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Funcionalidade core, bem delimitada |
| 4  | Iniciar locação | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Integra com histórias 5, 6 e 7 mas é independente |
| 5  | Definir datas | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Fortemente acoplada a 4 e 7 |
| 6  | Selecionar seguro | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Opcional, pode ser implementada separadamente |
| 7  | Confirmar locação | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de 4 e 5, parte do fluxo de locação |
| 8  | Realizar pagamento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Independente mas depende logicamente de 7 |
| 9  | Ver tempo restante | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Feature adicional sobre locação existente |
| 10 | Cancelar locação | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | Estimativa depende de regras de negócio (reembolso, prazo) |
| 11 | Acessar painel admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | História de infraestrutura, bem definida |
| 12 | Cadastrar item | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CRUD básico, independente |
| 13 | Listar itens (admin) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CRUD básico, independente |
| 14 | Listar usuários | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CRUD básico, independente |
| 15 | Tornar admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Funcionalidade atômica |
| 16 | Desativar usuário | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Funcionalidade atômica |

**Legenda:**  
✅ Atende ao critério  
⚠️ Atenção necessária

### Observações Gerais

- As histórias **4, 5 e 7** formam um fluxo coeso de locação. Considerar agrupar em um épico "Processo de Locação" para facilitar planejamento.
- História **10** (cancelar locação) precisa de definição clara de regras de negócio antes da estimativa.
- Todas as histórias são **testáveis** com cenários Gherkin claros.
- Formato **Como/Quero/Para** está consistente em todas.

---

# Priorização MoSCoW das Histórias de Usuário

## Must Have (M) — Essencial para o produto funcionar (MVP)

| ID | História | Justificativa |
|----|----------|---------------|
| 1  | Cadastro de usuário | Sem conta não há identificação do cliente nem como associar locações/pagamentos |
| 2  | Login | Requisito básico para acesso seguro às funcionalidades |
| 3  | Listar veículos e eletrônicos disponíveis | Sem catálogo não existe jornada de escolha/locação |
| 4  | Iniciar locação | Ponto de entrada do processo principal do sistema |
| 5  | Definir datas | Necessário para disponibilidade, cálculo e contrato da locação |
| 7  | Confirmar locação | Transforma intenção em locação registrada (núcleo do negócio) |
| 8  | Realizar pagamento | Sem pagamento a locação não se concretiza (valor para o negócio) |
| 11 | Acessar painel admin | Sem isso não há como operar o sistema e manter catálogo/usuários |
| 12 | Cadastrar veículo/eletrônico | Necessário para existir oferta no catálogo |
| 13 | Listar itens cadastrados (admin) | Controle operacional mínimo do catálogo |
| 14 | Listar usuários (admin) | Administração e suporte básico (visão e controle da base) |

**Justificativa geral:** Compõem o fluxo mínimo "entrar → escolher item → locar → pagar → acompanhar" e o mínimo para o admin operar (manter itens e usuários). Sem esses itens o produto não entrega o valor principal.

---

## Should Have (S) — Muito importante, mas não impede o MVP

| ID | História | Justificativa |
|----|----------|---------------|
| 6  | Selecionar seguro | Agrega valor e reduz risco, porém a locação pode existir sem seguro no MVP (dependendo da regra de negócio) |
| 9  | Ver tempo restante | Melhora experiência do usuário e reduz atrasos, mas locação funciona sem isso |

**Justificativa geral:** Elevam confiança, experiência e completude da solução, mas o sistema ainda cumpre sua função principal sem eles no primeiro release.

---

## Could Have (C) — Desejável, mas opcional no curto prazo

| ID | História | Justificativa |
|----|----------|---------------|
| 10 | Cancelar locação | Agrega flexibilidade e reduz atrito, mas exige regras, estados e impactos financeiros (pode ser postergado para evitar complexidade inicial) |
| 15 | Tornar usuário administrador | Facilita operação, porém no início pode ser feito manualmente no banco/sistema até maturar o produto |
| 16 | Desativar usuário | Importante para moderação, mas pode ser tratado manualmente inicialmente ou em fase posterior com regras claras |

**Justificativa geral:** Aumentam conveniência e governança, mas trazem complexidade de regras e estados; são boas para evolução depois que o core estiver estável.

---

## Won't Have (W) — Fora do escopo desta entrega

Nenhuma das histórias listadas foi classificada como "Won't Have" nesta entrega. Todas são pertinentes ao domínio e podem ser entregues em fases subsequentes conforme prioridade.

**Sugestão:** Se o prazo for extremamente curto (MVP de 2 semanas), considerar mover **15 e 16** para Won't temporariamente.

---

## Resumo da Priorização

| Prioridade | Histórias |
|------------|-----------|
| **Must Have (M)** | 1, 2, 3, 4, 5, 7, 8, 11, 12, 13, 14 |
| **Should Have (S)** | 6, 9 |
| **Could Have (C)** | 10, 15, 16 |
| **Won't Have (W)** | — |

**Total Must:** 11 histórias  
**Total Should:** 2 histórias  
**Total Could:** 3 histórias

---

# Critérios de Aceite Funcional e Não Funcional (Gherkin)


# HISTÓRIA 1 – CADASTRO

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

## Cenário 2: Cadastro com CPF já existente

```gherkin
Given que sou um visitante não autenticado
And já existe um usuário cadastrado com CPF "123.456.789-00"
When tento me cadastrar com o CPF "123.456.789-00"
Then devo ver a mensagem de erro "CPF já cadastrado"
And devo permanecer na página de cadastro
```

## Cenário 3: Cadastro com e-mail inválido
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

# HISTÓRIA 2 – LOGIN

## Cenário 1: Login válido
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

## Cenário 2: Senha incorreta
```gherkin
Given que sou um usuário cadastrado com e-mail "user@example.com"
When preencho o campo e-mail com "user@example.com"
And preencho o campo senha com "senha_errada"
And clico no botão "Entrar"
Then devo ver a mensagem de erro "E-mail ou senha incorretos"
And devo permanecer na página de login
```

## Cenário 3: Usuário inexistente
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

# HISTÓRIA 3 – LISTAR ITENS

## Cenário 1: Listar veículos
```gherkin
Given que sou um usuário autenticado
And existem 10 veículos disponíveis no sistema
When acesso a página "Veículos"
Then devo ver a lista com os 10 veículos
And cada veículo deve exibir "foto", "nome", "marca", "modelo" e "preço por dia"
And devo ver apenas veículos com status "disponível"
```

## Cenário 2: Listar eletrônicos
```gherkin
Given que sou um usuário autenticado
And existem 5 eletrônicos disponíveis no sistema
When acesso a página "Eletrônicos"
Then devo ver a lista com os 5 eletrônicos
And cada eletrônico deve exibir "foto", "nome", "especificações" e "preço por dia"
```

## Cenário 3: Nenhum item disponível
```gherkin
Given que sou um usuário autenticado
And não existem veículos disponíveis no sistema
When acesso a página "Veículos"
Then devo ver a mensagem "Nenhum veículo disponível no momento"
```

### RNFs
- RNF-01: Carregamento até 3s
- RNF-07: 20 itens por página
- RNF-08: Imagens WebP

---

# HISTÓRIA 4 – INICIAR LOCAÇÃO

## Cenário 1: Veículo
```gherkin
Given que sou um usuário autenticado
And estou visualizando a listagem de veículos
When clico no botão "Alugar" de um veículo disponível
Then devo ser redirecionado para a página de detalhes da locação
And devo ver as informações completas do veículo selecionado
And devo ver os campos para inserir "data de início" e "data de término"
```

## Cenário 2: Eletrônico
```gherkin
Given que sou um usuário autenticado
And estou visualizando a listagem de eletrônicos
When clico no botão "Alugar" de um eletrônico disponível
Then devo ser redirecionado para a página de detalhes da locação
And devo ver as informações completas do eletrônico selecionado
And não devo ver a opção de selecionar seguro
```

### RNFs
- RNF-01: Navegação < 1s
- RNF-09: Persistência de estado

---

# HISTÓRIA 5 – DEFINIR DATAS

## Cenário 1: Datas válidas
```gherkin
Given que estou na página de detalhes da locação
When seleciono a data de início como "2026-03-01"
And seleciono a data de término como "2026-03-10"
Then devo ver o cálculo automático do valor total
And devo ver "9 diárias x R$ 150,00 = R$ 1.350,00"
```

## Cenário 2: Data inválida (passado)
```gherkin
Given que estou na página de detalhes da locação
And a data atual é "2026-02-21"
When seleciono a data de início como "2026-02-20"
Then devo ver a mensagem de erro "A data de início não pode ser anterior à data atual"
```

## Cenário 3: Data final menor que inicial
```gherkin
Given que selecionei a data de início como "2026-03-10"
When seleciono a data de término como "2026-03-05"
Then devo ver a mensagem de erro "A data de término deve ser posterior à data de início"
```

### RNFs
- RNF-01
- RNF-04
- RNF-10: ISO 8601
- RNF-11: Bloqueio de datas reservadas

---

# HISTÓRIA 6 – SEGURO

## Cenário 1: Seguro básico
```gherkin
Given que estou criando uma locação de veículo
And existem opções de seguro disponíveis
When seleciono o seguro "Básico - R$ 20,00/dia"
Then o valor do seguro deve ser adicionado ao total
And devo ver "Seguro Básico: R$ 180,00 (9 dias)"
```

## Cenário 2: Sem seguro
```gherkin
Given que estou criando uma locação de veículo
When não seleciono nenhum seguro
Then devo ver um aviso "Você optou por não contratar seguro. Responsabilidade integral em caso de sinistro."
And devo poder prosseguir com a locação
```

## Cenário 3: Eletrônico sem seguro
```gherkin
Given que estou criando uma locação de eletrônico
Then não devo ver a opção de contratar seguro
```

### RNFs
- RNF-12
- RNF-01

---

# HISTÓRIA 7 – CONFIRMAR LOCAÇÃO

## Cenário 1: Sucesso
```gherkin
Given que preenchi "data de início", "data de término" e "seguro" (se aplicável)
And o valor total foi calculado
When clico no botão "Confirmar Locação"
Then devo ver a mensagem "Locação criada com sucesso"
And devo ser redirecionado para a página de pagamento
And a locação deve ter status "Pendente de Pagamento"
```

## Cenário 2: Datas não preenchidas
```gherkin
Given que não preenchi a data de início ou data de término
When clico no botão "Confirmar Locação"
Then devo ver a mensagem de erro "Por favor, preencha todas as datas obrigatórias"
And devo permanecer na página de detalhes da locação
```

## Cenário 3: Item indisponível
```gherkin
Given que iniciei uma locação para o veículo "Fiat Uno"
And outro usuário reservou o mesmo veículo no mesmo período
When tento confirmar a locação
Then devo ver a mensagem "Este item não está mais disponível para o período selecionado"
And devo ser redirecionado para a listagem
```

### RNFs
- RNF-13
- RNF-14
- RNF-01

---

# HISTÓRIA 8 – PAGAMENTO

## Cenário 1: Cartão aprovado
```gherkin
Given que confirmei uma locação com valor de R$ 1.350,00
And estou na página de pagamento
When seleciono a forma de pagamento "Cartão de Crédito"
And preencho os dados do cartão
And clico em "Pagar"
Then devo ver a mensagem "Pagamento aprovado com sucesso"
And devo ser redirecionado para a página de confirmação
And a locação deve mudar o status para "Ativa"
And devo receber um e-mail com os detalhes da locação
```

## Cenário 2: Pagamento recusado
```gherkin
Given que confirmei uma locação
And estou na página de pagamento
When tento realizar o pagamento com um cartão sem saldo
Then devo ver a mensagem "Pagamento recusado. Tente outro método de pagamento."
And a locação deve permanecer com status "Pendente de Pagamento"
```

## Cenário 3: PIX
```gherkin
Given que confirmei uma locação
When seleciono a forma de pagamento "PIX"
Then devo ver um QR Code para pagamento
And devo ver o código PIX copia e cola
And a locação deve ficar com status "Aguardando Pagamento"
```

### RNFs
- RNF-15
- RNF-16
- RNF-17
- RNF-02

---

# HISTÓRIA 9 – TEMPO RESTANTE

## Cenário 1
```gherkin
Given que tenho uma locação ativa
And a data de término é "2026-03-10"
And a data atual é "2026-03-05"
When acesso a página "Meus Aluguéis"
Then devo ver "5 dias restantes" para essa locação
```

## Cenário 2
```gherkin
Given que tenho uma locação ativa
And faltam 2 dias para o término
When acesso a página "Meus Aluguéis"
Then devo ver um alerta destacado "⚠️ Faltam 2 dias para devolução"
```

## Cenário 3
```gherkin
Given que tenho uma locação ativa
And a data de término foi ultrapassada
When acesso a página "Meus Aluguéis"
Then devo ver "Locação vencida há X dias" em vermelho
And devo ver "Entre em contato para regularização"
```

---

# HISTÓRIA 10 – CANCELAR LOCAÇÃO

```gherkin
Given que tenho uma locação com status "Pendente de Pagamento"
When cancelo a locação
Then status deve mudar para "Cancelada"
And o item deve ficar disponível novamente
```

---

# HISTÓRIA 11 – PAINEL ADMIN

```gherkin
Given que sou um usuário com perfil "Administrador"
When acesso "/admin/dashboard"
Then devo ver o painel administrativo
```

---

# HISTÓRIA 12 – CADASTRAR ITEM

```gherkin
Given que sou administrador autenticado
When cadastro um novo veículo
Then o status deve ser "Disponível"
```

---

# HISTÓRIA 13 – LISTAR ITENS ADMIN

```gherkin
Given que sou administrador
When acesso "Admin - Veículos"
Then devo ver veículos com status diversos
```

---

# HISTÓRIA 14 – LISTAR USUÁRIOS

```gherkin
Given que sou administrador
When acesso "Admin - Usuários"
Then devo ver lista paginada
```

---

# HISTÓRIA 15 – PROMOVER USUÁRIO

```gherkin
Given que sou administrador
When promovo usuário a administrador
Then perfil deve mudar para "Administrador"
```

---

# HISTÓRIA 16 – DESATIVAR USUÁRIO

```gherkin
Given que sou administrador
When desativo usuário
Then status deve mudar para "Inativo"
```

---

# TABELA COMPLETA DE RNFs

| ID | Descrição | Categoria | Prioridade |
|----|------------|------------|------------|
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

---


