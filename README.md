<h1 align="center">🌾 Celeiro Criativo</h1>

<p align="center">
  Sistema de gestão de projetos para uma agência de marketing digital 🎨📈<br>
  <sub>Projeto Interdisciplinar · FATEC Rio Preto · 4º ADS · 2026</sub>
</p>

<p align="center">
  ✅ <b>Funcional</b> — login por perfil, CRUD ligado ao SQL Server, kanban de tarefas, comentários e upload de arquivos
</p>

---

## 💡 Sobre o projeto

A **Celeiro Criativo** é uma agência de marketing digital que gerenciava tudo por **e-mail** 📧: pedidos de clientes, distribuição de tarefas, entrega de arquivos... Com muitos projetos ao mesmo tempo, isso virava uma bagunça, e o cliente ficava sem saber em que pé estava o projeto dele. 😵‍💫

Pra resolver isso, criamos um **sistema web orientado a projetos** em que cada pessoa tem o seu espaço:

| Perfil | O que faz |
| --- | --- |
| 🙋 **Cliente** | Se cadastra pelo site, acompanha os seus projetos, vê as tarefas liberadas pela agência e baixa os arquivos entregues |
| 🧑‍💻 **Funcionário** | Vê os projetos e as tarefas, atualiza o andamento no kanban, comenta e envia arquivos |
| 🧑‍💼 **Gestor** | Cadastra e desativa funcionários, aprova ou nega as ideias dos clientes, cria projetos e tarefas, monta a equipe de cada tarefa e controla o que o cliente enxerga |

## 🔄 Como funciona

```
💭 Cliente envia uma ideia pelo site da agência (projeto "Em análise")
        ↓
✅ Gestor aprova (ou nega) e o projeto entra em andamento
        ↓
👷 Gestor divide em tarefas e escolhe a equipe de cada uma
        ↓
📋 Equipe move a tarefa no kanban: A fazer → Em andamento → Finalizado
        ↓
📤 Funcionários anexam arquivos e conversam nos comentários da tarefa
        ↓
🎉 Projeto finalizado: o cliente acompanha e baixa as entregas
```

## ✨ Funcionalidades

- 🔐 **Login por perfil** (Cliente, Funcionário e Gestor), com a sessão guardando quem está logado. Cada perfil cai na sua versão de cada tela.
- 🔑 **Recuperação de senha** das contas de cliente, por código de verificação de 6 dígitos.
- 👤 **Perfil editável** para os três perfis, com a opção de desativar a conta.
- 📁 **Projetos**: o cliente solicita, o gestor aprova ou nega, cria e edita.
- 🧩 **Tarefas em kanban** (A fazer · Em andamento · Finalizado), com categoria, datas e equipe (relação N:N entre funcionários e tarefas, com o campo `responsável`).
- 👁️ **Visibilidade por tarefa**: o gestor decide quais tarefas o cliente pode ver.
- 💬 **Comentários** nas tarefas, só para quem está na equipe.
- 📎 **Upload e exclusão de documentos** nas tarefas (os arquivos ficam em `wwwroot/uploads/tarefa-{id}/`).
- 🔒 **Travas de regra de negócio**: tarefa e projeto finalizados não aceitam edição, projeto em análise só recebe tarefas depois de aprovado, e as datas de início e fim são preenchidas automaticamente conforme o status.
- 🧾 **Máscara e validação** de CPF/CNPJ e telefone nos formulários.
- 🔗 Botão **Compartilhar** no kanban do gestor, que libera a tarefa para o cliente ver.

## 🛠️ Tecnologias

- ⚙️ **C# / ASP.NET Core MVC** (.NET 10), com sessão para o controle de acesso
- 🗄️ **SQL Server**, acessado com ADO.NET (`Microsoft.Data.SqlClient`), usando **views**, **functions** e **stored procedures** para os cadastros
- 🎨 **HTML + CSS + JavaScript** nas Views Razor (`.cshtml`)

## 📁 Estrutura

```
📦 celeirocriativo
 ┣ 📂 Controllers     → recebem as requisições, conferem o perfil logado e escolhem a view
 ┣ 📂 Models          → entidades do sistema (Pessoa, Cliente, Funcionario, Projeto, Tarefa,
 ┃                      Comentario, Documento, Usuario...)
 ┣ 📂 Repositories    → acesso ao banco via SQL (um repositório por entidade + DataConnection)
 ┣ 📂 Views           → telas por área (Home, Usuario, Perfil, Projeto, Tarefa, Funcionario),
 ┃                      cada uma com a versão de Cliente, Funcionário e Gestor
 ┣ 📂 wwwroot         → CSS, JS, imagens e os arquivos enviados (uploads, fora do git)
 ┣ 📂 Database
 ┃ ┗ 📂 Script        → Celeiro_Criativo_Completo.sql (tabelas, functions, views, procedures e dados de teste)
 ┣ 📂 Anotações       → anotações da equipe e lista de pendências conhecidas
 ┣ 📜 APICeleiroCriativo.csproj → projeto .NET
 ┗ 📜 Program.cs      → ponto de entrada da aplicação
```

## 🚀 Como rodar

### 1️⃣ Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Um **SQL Server** disponível (LocalDB, Express ou outro) e o SSMS ou Azure Data Studio

### 2️⃣ Banco de dados

1. Abra `Database/Script/Celeiro_Criativo_Completo.sql` no SSMS e aperte **F5** uma vez. Ele recria o banco `CeleiroCriativo` do zero (⚠️ **apaga o que existir**) com tabelas, functions, views, procedures e dados de teste.
2. Ajuste a conexão em `Repositories/DataConnection.cs` com o seu servidor, mantendo `Database=CeleiroCriativo`. Por padrão ela usa o LocalDB do Windows:

   ```
   Server=(localdb)\MSSQLLocalDB; Database=CeleiroCriativo; Trusted_Connection=True; TrustServerCertificate=true
   ```

### 3️⃣ Aplicação

```bash
dotnet run
```

Abra [http://localhost:5028](http://localhost:5028) no navegador. 🎉

### 🧪 Usuários de teste

O script cria estes acessos (todos com a senha `123456`):

| Perfil | E-mail |
| --- | --- |
| 🧑‍💼 Gestor | `gestor@celeirocriativo.com` |
| 🧑‍💻 Funcionário | `funcionario@celeirocriativo.com` |
| 🙋 Cliente | `cliente@gmail.com` |

## 🗺️ Modelo de dados

O banco tem 11 tabelas: `Pessoas`, `Cargos`, `Status`, `Categorias`, `Funcionarios`, `Clientes`, `Projetos`, `Tarefas`, `TarefaFuncionarios`, `Documentos` e `Comentarios`. Em resumo:

- 👤 **Pessoa** é a base de **Cliente** e **Funcionário** (os dois guardam e-mail e senha)
- 🏷️ Cada **Funcionário** tem um **Cargo**
- 📁 Um **Cliente** abre vários **Projetos**, e cada **Projeto** tem um **Status**
- ✅ Um **Projeto** tem várias **Tarefas**
- 🤝 **Funcionários** são alocados às **Tarefas** (relação N:N, com o campo `responsável`)
- 🗂️ Cada **Tarefa** tem **Categoria**, **Documentos** e **Comentários** (o status da tarefa é um atributo dela)
- 💬 Só quem está alocado na tarefa pode **comentar** nela

## ⚠️ Limitações conhecidas

O projeto é acadêmico e ainda tem pontos a melhorar, todos registrados em [`Anotações/pendencias.md`](Anotações/pendencias.md). Os principais:

- 🔓 As senhas ficam **em texto puro** no banco e não há regra de força de senha.
- 📧 O código de recuperação de senha é gerado e gravado no banco, mas **ainda não é enviado por e-mail**.
- 🧱 Validações no servidor (CPF, e-mail, tamanhos) e proteção antiforgery nos formulários ainda estão incompletas.
- 🔗 Os arquivos de `wwwroot/uploads` podem ser baixados por quem tiver o link, mesmo sem login.

Por isso, **não use com dados reais**.

## 👥 Equipe

Feito com 💚 por:

- Enzo Oliveira Batista
- Henrique de Aguiar Fernandes
- Kauan Talles Silva Dias
- Manuela Pereira Pinotti
- Thayna Isabella Magalhães Pereira

<p align="center">
  <sub>🎓 FATEC Rio Preto · Análise e Desenvolvimento de Sistemas · Engenharia de Software & IHC</sub>
</p>
