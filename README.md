# Papelaria Manager — Sistema Gerenciador de Papelaria

Aplicação desktop para gerenciamento de uma papelaria, desenvolvida em C# Windows Forms e MySQL.

## Integrantes
- [Kauã Boni Amaral de Souza - RA 924112224]
- [Gustavo Oliveira Monteiro - RA 924111036]
- [Isabela Rocha De Lacerda Eloi - RA 924105987]
- [Marcos Vinicius Santos Da Costa - RA 924110256]


## Tecnologias
- C# / .NET 8 Windows Forms
- MySQL 8+
- MySqlConnector (NuGet)
- Visual Studio 2022

## Funcionalidades implementadas
- Login de usuário (senha armazenada com SHA-256).
- CRUD de clientes, produtos, fornecedores, categorias, usuários e promoções.
- Registro de vendas com cálculo do total e baixa automática no estoque.
- Transação de banco de dados para proteger a operação de venda.
- Movimentação manual de estoque (entrada e saída).
- Consulta de histórico de vendas e produtos com estoque baixo.
- SQL parametrizado, validações e tratamento de exceções.

## Modelo de dados
O banco contém 13 tabelas. Os relacionamentos N:N são:
1. Fornecedor ↔ Produto (`fornecedor_produto`).
2. Promoção ↔ Produto (`promocao_produto`).
3. Pedido de compra ↔ Produto (`itens_pedido_compra`).
4. Venda ↔ Produto (`itens_venda`).

O MER e o modelo físico estão em `docs/Modelagem_Banco_Papelaria.pdf`.

## Requisitos
- Windows 10/11
- Visual Studio 2022 com workload **Desenvolvimento para desktop com .NET**
- MySQL Server 8+

## Instalação do banco
1. Abra o MySQL Workbench.
2. Abra `database/papelaria_db.sql`.
3. Execute o script completo.
4. O script cria o banco `papelaria_db`, as tabelas e dados de demonstração.

## Configuração da conexão
Abra `PapelariaManager/Infrastructure/Db.cs` e ajuste `Server`, `Port`, `Database`, `User ID` e `Password` para os dados do seu MySQL local.

## Executar no Visual Studio
1. Abra `PapelariaManager.sln`.
2. Aguarde a restauração do pacote NuGet `MySqlConnector`.
3. Confira a conexão no arquivo `Db.cs`.
4. Execute com F5.

## Acesso inicial
- Usuário: `admin`
- Senha: `admin123`

Altere a senha após o primeiro acesso em um ambiente real.

## Estrutura
- `PapelariaManager/Models`: configurações e modelos.
- `PapelariaManager/DAO`: acesso a dados.
- `PapelariaManager/Forms`: telas Windows Forms criadas por código.
- `PapelariaManager/Infrastructure`: conexão e componentes visuais.
- `database`: script SQL.
- `docs`: documentação da modelagem.

## Observações importantes
- Para cadastrar um produto, cadastre antes uma categoria e informe o ID dela.
- Para registrar venda, o produto precisa possuir registro na tabela `estoque`.
- O ID do cliente na venda é opcional; quando informado, deve existir.
- Os formulários CRUD usam campos de texto genéricos: datas devem ser informadas como `AAAA-MM-DD`, valores decimais com ponto ou vírgula e campos numéricos com números válidos.
- O projeto é uma base funcional para demonstração acadêmica. Antes da entrega, compile e teste no computador que será usado na apresentação, ajuste a conexão MySQL, complete os nomes dos integrantes e publique no GitHub.
