# Mega-Sena | Cadastro de Jogos

Aplicação web para cadastro e consulta de jogos da Mega-Sena, permitindo registrar combinações de seis dezenas e visualizar os jogos armazenados em um banco de dados PostgreSQL.

Desenvolvido como atividade acadêmica do curso de Desenvolvimento de Software Multiplataforma (DSM) da Fatec.

## Sobre o projeto

O projeto consiste em uma aplicação web que permite cadastrar jogos da Mega-Sena por meio de uma interface simples e intuitiva.

A aplicação utiliza JavaScript para a interação com o usuário, Node.js e Express para o gerenciamento das requisições HTTP e PostgreSQL para a persistência dos dados.

Os jogos são enviados ao backend por meio de requisições HTTP e armazenados no banco de dados, permitindo sua recuperação e exibição na interface.

## Funcionalidades

- **Cadastro de jogos:** permite registrar combinações de seis dezenas.
- **Consulta de jogos:** recupera os jogos cadastrados no banco de dados.
- **Exibição visual:** apresenta as dezenas de cada jogo em elementos individuais.
- **Persistência de dados:** armazena os registros utilizando PostgreSQL.
- **Feedback de operações:** apresenta mensagens de sucesso, carregamento e erro durante as operações.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura da interface |
| CSS3 | Estilização da aplicação |
| JavaScript | Interatividade e lógica do frontend |
| Node.js | Ambiente de execução do backend |
| Express.js | Gerenciamento de rotas e requisições HTTP |
| PostgreSQL | Banco de dados relacional |
| node-postgres (pg) | Comunicação com o PostgreSQL |
| dotenv | Gerenciamento de variáveis de ambiente |

## Estrutura do projeto

```text
1dsm-atv4-program/
├── public/
│   ├── assets/
│   │   ├── css/
│   │   │   └── main.css
│   │   └── js/
│   │       └── main.js
│   └── pages/
│       └── index.html
│
├── src/
│   ├── database/
│   │   ├── connection.js
│   │   └── senas.js
│   │
│   ├── routes/
│   │   └── sena.routes.js
│   │
│   └── server.js
│
├── package.json
└── package-lock.json
```

## Como executar o projeto

### Pré-requisitos

- Node.js
- npm
- PostgreSQL

### 1. Clone o repositório

```bash
git clone https://github.com/EnzoSuzukiProkopas/1dsm-atv4-program.git
```

### 2. Acesse o diretório

```bash
cd 1dsm-atv4-program
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
PORT=3000

POSTGRES_HOST=localhost
POSTGRES_USER=seu_usuario
POSTGRES_PASSWORD=sua_senha
POSTGRES_DB=seu_banco
POSTGRES_PORT=5432
```

Substitua os valores pelas configurações do seu ambiente PostgreSQL.

### 5. Configure o banco de dados

Crie a tabela utilizada pela aplicação:

```sql
CREATE TABLE senas (
    id_sena SERIAL PRIMARY KEY,
    nros VARCHAR(50) NOT NULL
);
```

### 6. Execute a aplicação

Modo de desenvolvimento:

```bash
npm run dev
```

Execução normal:

```bash
npm start
```

Acesse a aplicação pelo endereço:

```text
http://localhost:3000
```

*Caso utilize outra porta, substitua `3000` pela porta configurada no arquivo `.env`.*

## Rotas da aplicação

A aplicação disponibiliza as seguintes rotas para gerenciamento dos jogos:

| Método HTTP | Endpoint | Descrição |
|---|---|---|
| GET | `/senas` | Lista os jogos cadastrados |
| POST | `/senas` | Cadastra um novo jogo |

### Exemplo de requisição POST

```json
{
  "nros": "05 12 23 34 45 56"
}
```

## Informações acadêmicas

| Informação | Descrição |
|---|---|
| Instituição | Fatec |
| Curso | Desenvolvimento de Software Multiplataforma (DSM) |
| Semestre | 1º Semestre |
| Atividade | Atividade 04 |
| Categoria | Desenvolvimento Web / Backend |

## Autor

**Enzo Suzuki Prokopas**

- GitHub: [@EnzoSuzukiProkopas](https://github.com/EnzoSuzukiProkopas)
- Repositório: [1dsm-atv4-program](https://github.com/EnzoSuzukiProkopas/1dsm-atv4-program)

---

<p align="center">
  Desenvolvido para fins educacionais.
</p>
