# spring-boot-rest-api

REST API para gerenciamento de produtos, construída com Spring Boot 3, PostgreSQL e containerizada com Docker.

## Stack

- **Java 17** + **Spring Boot 3.2**
- **Spring Data JPA** + **PostgreSQL**
- **Docker** + **Docker Compose**
- **Bean Validation** (Jakarta)

## Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/products` | Lista todos os produtos |
| GET | `/api/products?name=query` | Busca por nome |
| GET | `/api/products/{id}` | Busca por ID |
| POST | `/api/products` | Cria novo produto |
| PUT | `/api/products/{id}` | Atualiza produto |
| DELETE | `/api/products/{id}` | Remove produto |

## Como executar

### Com Docker Compose (recomendado)

```bash
docker compose up --build
```

A API estará disponível em `http://localhost:8080`.

### Local (requer PostgreSQL rodando)

```bash
export DB_USER=postgres
export DB_PASSWORD=postgres
mvn spring-boot:run
```

## Exemplo de uso

```bash
# Criar produto
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Produto Teste", "description": "Descrição", "price": 49.90, "stock": 10}'

# Listar produtos
curl http://localhost:8080/api/products

# Buscar por nome
curl http://localhost:8080/api/products?name=teste
```

## Estrutura do Projeto

```
src/main/java/com/sergioem/api/
├── controller/   # Camada HTTP / REST
├── service/      # Regras de negócio
├── model/        # Entidades JPA
└── repository/   # Acesso a dados
```
