# Registro de Consumo de Energia

## Descrição

Projeto desenvolvido em Node.js e MariaDB para registrar o consumo de energia de equipamentos e locais.

## Tecnologias

- Node.js
- Express
- MariaDB
- MySQL2
- CORS
- Insomnia

## Como executar

1. Inicie o MySQL no XAMPP.
2. Execute o arquivo `db/script.sql`.
3. Instale as dependências:

```bash
npm install
```

4. Inicie o servidor:

```bash
npm run dev
```

5. Teste as rotas utilizando o Insomnia.

## Prints

### MER/DER

![MER DER](docs/der_energia.png)

### Cadastro de Usuário

![Cadastro](docs/01.usuario.cadastrar.png)

### Listagem de Usuários

![Listagem](docs/02.usuario.listar.png)

### Alteração de Usuário

![Alteração](docs/03.usuario.alterar.png)

### Login

![Login](docs/04.usuario.login.png)

### Cadastro de Consumo

![Cadastro Consumo](docs/05.consumo.cadastrar.png)

### Listagem de Consumo

![Listagem Consumo](docs/06.consumo.listar.png)

### Alteração de Consumo

![Alteração Consumo](docs/07.consumo.alterar.png)

### Exclusão de Consumo

![Exclusão Consumo](docs/08.consumo.excluir.png)

### Resumo

![Resumo](docs/09.consumo.resumo.png)

### Exclusão de Usuário

![Exclusão Usuário](docs/10.usuario.excluir.png)