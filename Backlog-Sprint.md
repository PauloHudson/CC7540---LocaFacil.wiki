# Diagramas de Caso de Uso

## Diagrama usuário

```mermaid
flowchart LR
    %% Ator
    Usuario[Usuário]
    Gateway[Gateway de Pagamento]

    %% Fronteira do Sistema
    subgraph LocaFacil["Sistema LocaFácil"]
        CU1((Cadastrar-se))
        CU2((Realizar Login))
        CU3((Consultar Produtos))
        CU4((Iniciar Locação))
        CU5((Selecionar Seguro))
        CU6((Efetuar Pagamento))
        CU7((Consultar Tempo de Locação))
    end

    %% Relacionamentos
    Usuario --> CU1
    Usuario --> CU2
    Usuario --> CU3
    Usuario --> CU4
    Usuario --> CU6
    Usuario --> CU7

    %% Includes
    CU4 -. "<<include>>" .-> CU5

    %% Integração Externa
    CU6 --> Gateway
```

## Diagrama admin

```mermaid
flowchart LR
    %% Ator
    Admin[Administrador]

    %% Fronteira do Sistema
    subgraph LocaFacilAdmin["Sistema LocaFácil – Admin"]
        CU8((Acessar Painel Administrativo))
        CU9((Cadastrar Produto))
        CU10((Listar Produtos))
        CU11((Listar Usuários))
    end

    %% Relacionamentos
    Admin --> CU8
    Admin --> CU9
    Admin --> CU10
    Admin --> CU11
```