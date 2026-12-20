# KravConnect

API REST desenvolvida para a plataforma KravConnect, com duas implementações independentes: uma em **Go** e outra em **Java com Spring Boot**.

## Funcionalidades

- Gerenciamento de usuários.
- Autenticação e autorização com JWT.
- Integração com banco de dados.
- Envio de e-mails.
- Gerenciamento das funcionalidades da plataforma.

## Implementações

| Linguagem | Tecnologias principais | Repositório |
|---|---|---|
| Go | Go, GORM, MySQL, Redis, MongoDB, JWT | [api-krav-maga-app](https://github.com/Rocha0306/api-krav-maga-app) |
| Java | Java 21, Spring Boot, Spring Security, JPA, PostgreSQL, Flyway, JWT | [BackEndKravMagaApp](https://github.com/Rocha0306/BackEndKravMagaApp) |

## Executando o projeto

### Go

```bash
git clone https://github.com/Rocha0306/api-krav-maga-app.git
cd api-krav-maga-app
go mod download
go run .
```

Configure as conexões com os serviços necessários antes de executar.

### Java / Spring Boot

```bash
git clone https://github.com/Rocha0306/BackEndKravMagaApp.git
cd BackEndKravMagaApp
./mvnw spring-boot:run
```

**Requisitos:** Java 21 e PostgreSQL.

Configure as credenciais do banco de dados e do serviço de e-mail antes de executar.

---

**Frontend:** [KravConnect](https://github.com/Rocha0306)
