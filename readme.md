# 💰 Controle Financeiro

Aplicação web simples para **controle de finanças pessoais**, desenvolvida para registrar e acompanhar receitas e despesas.

O projeto permite cadastrar transações, visualizar o histórico financeiro, editar ou excluir lançamentos e acompanhar automaticamente o saldo disponível.

## 📋 Sobre o projeto

O **Controle Financeiro** foi desenvolvido utilizando tecnologias web básicas, com o objetivo de praticar conceitos de desenvolvimento front-end, manipulação do DOM, consumo de API e operações CRUD.

A aplicação utiliza o **JSON Server** para disponibilizar uma API REST local e armazenar as transações no arquivo `db.json`.

## 🚀 Funcionalidades

* ✅ Cadastro de novas transações
* ✅ Visualização do histórico de transações
* ✅ Cálculo automático do saldo
* ✅ Identificação de receitas e despesas
* ✅ Edição de transações existentes
* ✅ Exclusão de transações
* ✅ Formatação dos valores em Real Brasileiro (BRL)
* ✅ Persistência dos dados através do JSON Server

## 🛠️ Tecnologias utilizadas

* **HTML5** — estrutura da aplicação
* **CSS3** — estilização e layout
* **JavaScript** — lógica da aplicação e manipulação do DOM
* **Node.js** — ambiente utilizado para executar o projeto
* **JSON Server** — criação da API REST e armazenamento local dos dados
* **npm** — gerenciamento de dependências

A principal dependência utilizada no projeto é o `json-server`, configurado no `package.json`.

## 📁 Estrutura do projeto

```text
Controle-financeiro/
│
├── index.html          # Interface principal da aplicação
├── index.js            # Lógica e funcionalidades do sistema
├── style.css           # Estilos da aplicação
├── db.json             # Banco de dados local
├── package.json        # Configurações e dependências
├── package-lock.json   # Controle das versões das dependências
└── node_modules/       # Dependências instaladas
```

## ⚙️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/flavio088/Controle-financeiro.git
```

### 2. Acesse a pasta

```bash
cd Controle-financeiro
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Inicie o JSON Server

```bash
npm run serve
```

O comando `serve` inicia o JSON Server utilizando o arquivo `db.json`.

Por padrão, a API ficará disponível em:

```text
http://localhost:3000
```

O sistema utiliza o endpoint:

```text
http://localhost:3000/transactions
```

para consultar e manipular as transações.

### 5. Abra a aplicação

Depois de iniciar o servidor, abra o arquivo:

```text
index.html
```

no navegador.

## 🔄 Funcionamento

As transações são armazenadas no arquivo `db.json`.

Cada transação possui a seguinte estrutura:

```json
{
  "id": 1,
  "name": "Salário",
  "amount": 3200
}
```

### 💵 Receitas

Valores positivos representam entradas de dinheiro:

```json
{
  "name": "Salário",
  "amount": 3200
}
```

### 💸 Despesas

Valores negativos representam saídas de dinheiro:

```json
{
  "name": "Conta de água",
  "amount": -60
}
```

O saldo é calculado automaticamente somando os valores de todas as transações cadastradas.

## 🔌 API

O projeto utiliza o **JSON Server** para disponibilizar uma API REST.

### Listar transações

```http
GET /transactions
```

### Criar transação

```http
POST /transactions
```

Exemplo:

```json
{
  "name": "Freela",
  "amount": 300
}
```

### Editar transação

```http
PUT /transactions/:id
```

### Excluir transação

```http
DELETE /transactions/:id
```

## 🖥️ Interface

A interface possui:

* 📝 Formulário para cadastro de transações
* 💰 Campo para nome da transação
* 💵 Campo para valor
* 📊 Exibição do saldo atual
* 📋 Histórico das transações cadastradas
* ✏️ Opção para editar lançamentos
* 🗑️ Opção para excluir lançamentos

A página principal está estruturada no arquivo `index.html`, enquanto o comportamento da aplicação é controlado pelo `index.js`.

## 📚 Objetivo de aprendizado

Este projeto foi desenvolvido com foco no aprendizado e prática de:

* Manipulação do DOM
* Eventos em JavaScript
* Funções assíncronas
* `fetch()` e consumo de APIs
* Requisições HTTP
* Operações CRUD
* JSON
* Uso do JSON Server
* Organização de um projeto web
* Formatação de valores monetários com `Intl.NumberFormat`

## 🔮 Possíveis melhorias

Algumas funcionalidades que podem ser adicionadas futuramente:

* [ ] Categorias para receitas e despesas
* [ ] Filtro por período
* [ ] Filtro por categoria
* [ ] Gráficos financeiros
* [ ] Controle por mês
* [ ] Metas financeiras
* [ ] Exportação dos dados
* [ ] Responsividade aprimorada
* [ ] Validação dos campos
* [ ] Confirmação antes de excluir uma transação
* [ ] Autenticação de usuários
* [ ] Migração para um banco de dados real

## 👨‍💻 Autor

**Flávio**

GitHub: [@flavio088](https://github.com/flavio088)

## 📄 Licença

Este projeto está sob a licença **ISC**, conforme definido no `package.json`.
