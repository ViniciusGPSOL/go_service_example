# Estrutura do Projeto `my_service`

Este projeto é uma aplicação em **Go** organizada seguindo boas práticas de arquitetura limpa, separando responsabilidades e facilitando manutenção e testes.

## Estrutura de Diretórios

```
my_service/
├── .vscode/
├── api/
├── cmd/
├── internal/
├── pkg/
├── test/
├── go.mod
├── go.sum
└── readme.md
```

---

### `.vscode/`

Configurações do Visual Studio Code, como extensões recomendadas e ajustes do editor.

- `extensions.json`: lista de extensões recomendadas para trabalhar com o projeto.
- `settings.json`: configurações específicas do editor para este projeto.

---

### `api/`

Define a interface da API da aplicação.

- `swagger/`: arquivos do **Swagger** para documentação da API.
- `api.yaml`: definição dos endpoints, parâmetros e respostas da API.

---

### `cmd/my_service/`

Ponto de entrada da aplicação.

- `main.go`: arquivo principal que inicia o servidor e configura dependências.

---

### `internal/`

Código interno da aplicação, não exportado para outros módulos.

- `config/`: arquivos de configuração da aplicação.

  - `.env`: variáveis de ambiente.

- `db/`: lógica relacionada ao banco de dados.

  - `migrations/`: scripts de migração de banco.
  - `seed/`: scripts de popular dados iniciais.

- `domain/`: definição das entidades e regras de negócio.

  - `my_service.go`: structs e interfaces do domínio.

- `handler/`: camada que recebe requisições HTTP.

  - `my_service.go`: endpoints e controladores.

- `repository/`: acesso a dados e persistência.

  - `database_repository.go`: implementação do acesso ao banco.
  - `my_service_repository.go`: operações específicas da entidade.

- `server/`: configuração do servidor HTTP.

  - `http.go`: inicialização e roteamento de endpoints.

- `service/`: lógica de negócio da aplicação.

  - `my_service.go`: regras de negócio e integração entre repositórios e handlers.

---

### `pkg/`

Código compartilhável entre múltiplos projetos ou módulos.

- `logger/logger.go`: utilitário de logging.
- `utils/hash.go`: funções utilitárias, por exemplo, hashing de senhas.

---

### `test/`

Testes da aplicação.

- `mocks/my_service_mock.go`: mocks para testes unitários.
- `handler_test.go`: testes dos handlers.
- `service.test.go`: testes da camada de serviço.

---

### Arquivos raiz

- `go.mod` / `go.sum`: arquivos de gerenciamento de dependências do Go.
- `readme.md`: documentação do projeto.
