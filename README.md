README.md
# 🧩 API de Produtos - ASP.NET Core 9 + SQL Server

> API REST desenvolvida em **.NET 9** utilizando **Entity Framework Core** e **SQL Server**, com documentação automática via **Swagger (Scalar)**.  
> O projeto foi criado para estudos e portfólio, demonstrando boas práticas de desenvolvimento de APIs RESTful.

---

## 📘 Funcionalidades

- 🔍 Listar todos os produtos  
- 📄 Buscar produto por ID  
- ➕ Criar um novo produto  
- ✏️ Editar um produto existente  
- ❌ Deletar um produto  

---

## ⚙️ Tecnologias utilizadas

- **.NET 9 / ASP.NET Core**
- **C#**
- **Entity Framework Core**
- **SQL Server**
- **Swagger (Scalar)**
- **Visual Studio 2022 / VS Code**

---

## 🏗️ Estrutura do Projeto

ApiWeb9/
├── Controllers/
│ └── ProdutoController.cs
├── Data/
│ └── AppDbContext.cs
├── Models/
│ ├── ProdutoModel.cs
│ └── ProdutoCreateDto.cs
├── Properties/
│ └── launchSettings.json
├── appsettings.json
└── Program.cs

---

## 🚀 Como executar o projeto

### 🧩 Pré-requisitos
- [.NET SDK 9.0](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/pt-br/sql-server/sql-server-downloads)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) ou [VS Code](https://code.visualstudio.com/)

---

### 🪄 Passos

1. **Clone o repositório**

   git clone https://github.com/BRPedroBorges/apiweb9.git
   cd apiweb9
Configure o banco de dados
No arquivo appsettings.json, altere a DefaultConnection com os dados do seu SQL Server:

"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=ApiWeb9Db;User Id=seuUsuario;Password=suaSenha;TrustServerCertificate=True;"
}

Execute as migrações (caso use migrations)
dotnet ef database update

Rode o projeto
dotnet run

Acesse o Swagger (Scalar)
https://localhost:7000/scalar

📡 Endpoints
Método	Rota	Descrição
GET	/api/produto	Retorna todos os produtos
GET	/api/produto/{id}	Retorna um produto pelo ID
POST	/api/produto	Cria um novo produto
PUT	/api/produto/{id}	Atualiza um produto existente
DELETE	/api/produto/{id}	Remove um produto

🧱 Exemplo de corpo para criação (POST /api/produto)

{
  "nome": "Mouse Gamer",
  "descricao": "Mouse óptico com RGB e 16000 DPI",
  "quantidadeEstoque": 15,
  "codigoDeBarras": "123456789",
  "marca": "Logitech"
}

🧠 Boas práticas aplicadas
Uso de DTOs para controlar os dados de entrada

Estrutura organizada em camadas (Controller / Model / Data)

Utilização de CreatedAtAction para retorno do POST

Tratamento de erros e respostas padronizadas

Conexão via DbContext com Dependency Injection

Documentação automática via Swagger Scalar

✨ Autor
👨‍💻 Pedro Borges Souza
📎 LinkedIn: linkedin.com/in/pedro-borges-b97a33234
📦 GitHub: https://github.com/BRPedroBorges

💬 Projeto criado com foco em aprendizado e demonstração de habilidades em desenvolvimento back-end com .NET e SQL Server.
