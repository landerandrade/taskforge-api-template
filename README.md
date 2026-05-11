# TaskForge API

Ponto de partida do projeto TaskForge — curso **"Do Código ao Contrato"** da Forgile.

## Como usar

1. Clique em **"Use this template"** no GitHub
2. Dê o nome `taskforge-api` ao seu repositório
3. Clone o repo criado na sua máquina

## Rodando localmente

Pré-requisitos: Java 21 e Docker instalados.

Sobe o banco:
```
docker compose up -d
```

Roda a aplicação:
```
./mvnw spring-boot:run
```

A API sobe em http://localhost:8080

## Estrutura

```
src/main/java/com/forgile/taskforge/
├── controller/    → endpoints REST
├── service/       → regras de negócio
├── repository/    → acesso ao banco
├── model/         → entidades JPA
├── dto/           → objetos de entrada e saída
└── config/        → configurações de segurança
```

## Curso

"Do Código ao Contrato" — Java + Spring Boot, 9 semanas, ao vivo.
Turma Fundadora abrindo em breve → forgile.com
