# 🎮 DSList

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=springboot)
![Maven](https://img.shields.io/badge/Maven-3.9+-C71A36?style=for-the-badge&logo=apachemaven)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=for-the-badge&logo=postgresql)
![H2](https://img.shields.io/badge/H2-Database-blue?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker)

API REST desenvolvida durante o **Intensivão Java Spring** da DevSuperior.

O projeto simula um catálogo de jogos permitindo listar jogos, consultar detalhes e reorganizar a ordem dos jogos dentro de listas personalizadas.

Além da implementação proposta no curso, o projeto recebeu uma etapa de **refatoração e melhoria de qualidade de código**, aplicando boas práticas utilizadas no desenvolvimento profissional com Spring Boot.

---

# 🚀 Tecnologias

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Maven
- PostgreSQL
- H2 Database
- Docker

---

# 🏛 Arquitetura

O projeto segue a arquitetura em camadas utilizada em aplicações Spring Boot.

```
Controller
     │
     ▼
Service
     │
     ▼
Repository
     │
     ▼
Database
```

Cada camada possui responsabilidade única.

- **Controller** → recebe as requisições HTTP.
- **Service** → regras de negócio.
- **Repository** → acesso aos dados.
- **Database** → persistência.

---

# 📂 Estrutura do Projeto

```
src
 └── main
      ├── java
      │     └── com.devsuperior.dslist
      │             ├── controllers
      │             ├── dto
      │             ├── entities
      │             ├── exceptions
      │             ├── projections
      │             ├── repositories
      │             └── services
      │
      └── resources
            ├── application.properties
            ├── application-dev.properties
            ├── application-test.properties
            └── application-prod.properties
```

---

# 📌 Funcionalidades

- Listar jogos
- Buscar jogo por ID
- Listar listas de jogos
- Listar jogos pertencentes a uma lista
- Reordenar jogos dentro de uma lista
- Persistência com PostgreSQL
- Ambiente de testes com H2

---

# 🌐 Endpoints

## Jogos

| Método | Endpoint |
|---------|----------|
| GET | `/games` |
| GET | `/games/{id}` |

---

## Listas

| Método | Endpoint |
|---------|----------|
| GET | `/lists` |
| GET | `/lists/{listId}/games` |
| POST | `/lists/{listId}/replacement` |

---

# 📦 Exemplo de Requisição

```http
POST /lists/2/replacement
```

Body

```json
{
    "sourceIndex": 3,
    "destinationIndex": 1
}
```

---

# ⚙️ Perfis da Aplicação

O projeto utiliza diferentes perfis para facilitar o desenvolvimento.

### dev

- PostgreSQL

### test

- Banco H2 em memória

### prod

- Configuração para produção utilizando variáveis de ambiente.

---

# 🐳 Docker

Construir imagem

```bash
docker build -t dslist .
```

Executar container

```bash
docker run -p 8080:8080 dslist
```

---

# ▶️ Executando o Projeto

Clone o repositório

```bash
git clone https://github.com/dwdPonto04/dslist.git
```

Entre na pasta

```bash
cd dslist
```

Execute

```bash
./mvnw spring-boot:run
```

ou

```bash
mvn spring-boot:run
```

---

# ✨ Melhorias Implementadas

Além da implementação original do curso, foram realizadas melhorias visando aumentar a qualidade do projeto.

- Refatoração utilizando Constructor Injection
- Criação de exceção personalizada (`ResourceNotFoundException`)
- Remoção do uso inseguro de `Optional.get()`
- Validação da regra de movimentação dos jogos
- Extração de responsabilidades para métodos privados
- Organização do `pom.xml`
- Limpeza do `.gitignore`
- Organização dos perfis da aplicação
- Revisão da estrutura do projeto

---

# 📚 Aprendizados

Durante o desenvolvimento deste projeto foram praticados conceitos como:

- Arquitetura em Camadas
- API REST
- DTO
- JPA
- Spring Data
- Injeção de Dependência
- Tratamento de Exceções
- Organização de Código
- Refatoração
- Boas práticas com Spring Boot

---

# 🚀 Próximos Passos

Planejados para futuras versões.

- Global Exception Handler (`@RestControllerAdvice`)
- Bean Validation
- Swagger / OpenAPI
- Testes automatizados
- Pipeline CI/CD

---

# 👨‍💻 Autor

**David dos Santos**

Desenvolvedor Back-end Java em formação.

- GitHub: https://github.com/dwdPonto04

---

# 📄 Licença

Projeto desenvolvido para fins de estudo.