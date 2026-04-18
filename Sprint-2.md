## Lista de Histórias selecionadas para a Sprint 2


5) HU5 - Como usuário autenticado, quero selecionar uma opção de seguro ao locar um veículo, para reduzir riscos e aumentar minha segurança durante o uso.

6)  HU6 -Como usuário autenticado, quero realizar o pagamento de uma locação escolhendo um método de pagamento, para finalizar a contratação e validar a locação.

7)  HU7 -Como usuário autenticado, quero ver o tempo restante da minha locação, para me organizar para devolução e evitar problemas com atraso.

8)  HU8 -Como administrador, quero acessar um painel administrativo, para gerenciar os recursos do sistema de forma centralizada.


![Sprint2](https://github.com/PauloHudson/CC7540---LocaFacil/blob/main/Sprint2.png)

https://trello.com/b/FKhS0ZvD/sprint

## Tarefas Sprint 2


1) **Backend - Opções de Seguro** 

- Endpoint GET para buscar todas as opções de seguro disponíveis

-  Estrutura: id, nome, descrição, valor_mensal, cobertura_detalhes

- Validação de autenticação (token JWT)

- Retorno formatado em JSON

2) **Modal seleção de Seguro**

- Cards exibindo cada opção de seguro com:

   - Nome do seguro

   - Descrição da cobertura

   - Valor mensal

  - Ícone representativo

- Botão "Selecionar" em cada card

- Botão "Voltar" ou "Cancelar"

- Indicação visual da opção selecionada

- Spinner de carregamento enquanto busca dados

3) **Backend - Processamento de Pagamento**

- Endpoint POST para processar pagamento  
- Parâmetros: usuario_id, veiculo_id, duracao_dias, seguro_id, metodo_pagamento  

- Validações:
  - Usuário autenticado  
  - Veículo disponível  
  - Seguro válido  
  - Saldo ou limite disponível  

- Retorno com:
  - transacao_id  
  - status  
  - data_processamento  

- Tratamento de erros:
  - Cartão recusado  
  - Dados inválidos  


4) **Modal/Tela - Seleção e Realização de Pagamento**

- Resumo da locação:
  - Veículo (modelo, placa)  
  - Período (data inicial, data final, dias)  
  - Valor da diária  
  - Seguro selecionado + valor  
  - Total a pagar  

- Opções de pagamento:
  - Cartão de Crédito  
  - Cartão de Débito  
  - Transferência Bancária  

- Campos específicos por método:
  - Cartão: número, validade, CVV, nome do titular  
  - Débito: dados bancários  
  - Transferência: instruções  

- Botões:
  - "Confirmar Pagamento"  
  - "Voltar"  

- Indicador de segurança/criptografia  


5) **Backend - Locações Ativas**

- Endpoint GET /api/locacoes/ativas para usuário autenticado  

- Retorna:
  - locacao_id  
  - veiculo_id, marca, modelo, placa  
  - data_inicio, data_fim  
  - tempo_restante (em horas/dias)  
  - seguro_id, seguro_nome  
  - status (ativa, proxima_vencimento, etc)  
  - valor_diaria, valor_total  

- Ordenação:
  - Por data de vencimento (mais próximas primeiro)
  
6) **Lista de Locações Ativas**

- Exibição em formato de cards, contendo para cada locação:
  - Imagem do veículo  
  - Marca e modelo  
  - Placa  
  - Data de devolução  
  - Contador regressivo (tempo restante em horas/dias)  

- Indicadores visuais:
  - Alerta visual quando faltar menos de 24h para devolução  
  - Ícone de relógio/tempo para enfatizar urgência  

- Ações disponíveis:
  - Botão "Ver Detalhes"  
  - Botão "Estender Locação" (quando aplicável)  

7) **Backend - Sistema de Autenticação Admin**

- Middleware de validação de role admin  

- Endpoint POST /api/auth/admin-login:
  - Email  
  - Senha  

- Validações:
  - Permissão admin  

- Retorno:
  - Token com flag isAdmin  

- Proteções:
  - Rotas admin exigem token com isAdmin: true  

- Endpoint:
  - Validação de sessão admin  


8) **Front-end - Painel Admin**

- Layout com sidebar contendo:
  - Dashboard (resumo do sistema)  
  - Usuários (listar, editar, deletar)  
  - Veículos (listar, adicionar, editar, deletar)  
  - Locações (listar, filtrar, cancelar)  
  - Seguros (configurar opções e valores)  
  - Relatórios  

- Header:
  - Logo/Nome do sistema  
  - Nome do admin logado  
  - Botão de logout  

- Funcionalidades:
  - Validação de permissão admin ao carregar  
  - Redirecionamento para login se não autenticado  

- Requisitos:
  - Responsivo (prioridade desktop)  
  - Tema consistente com o app principal  


