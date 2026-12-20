# KravConnect API — Go

Backend REST do KravConnect, plataforma de gestão para academias de Krav Maga.

Projeto desenvolvido e utilizado em produção, responsável pela comunicação entre o frontend e os serviços da aplicação.

**Frontend:** https://kravconnect.vercel.app  
**API:** https://api-krav-maga-app.onrender.com

### Stack
- Go
- net/http
- MySQL + GORM
- Redis
- MongoDB
- JWT
- SMTP

### Funcionalidades
- Cadastro, autenticação e recuperação de senha.
- Gestão de academias, alunos, professores e instrutores.
- Convites e solicitações de entrada.
- Gerenciamento de aulas e presença por GPS.
- Catálogo de produtos.
- Pagamentos e integração com Pix.

### Executar localmente

```bash
git clone https://github.com/Rocha0306/api-krav-maga-app.git
cd api-krav-maga-app
go mod download
go run .
```

Configure as conexões com MySQL, Redis e MongoDB antes de executar.

Servidor padrão: `localhost:8080`.
