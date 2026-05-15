📄 Estrutura de Documentação (README.md)
Sistema de Gestão - Indústria de Cosméticos (CRUD PHP & MySQL)
Este projeto é um sistema de gerenciamento interno desenvolvido para uma indústria de cosméticos, focado no controle de usuários e no estoque de matérias-primas. O sistema implementa operações completas de CRUD (Create, Read, Update, Delete) com foco em segurança de dados e precisão técnica.

🚀 Funcionalidades
👥 Gestão de Usuários
Listagem Dinâmica: Visualização de todos os colaboradores cadastrados.

Controle de Acesso: Diferenciação entre usuários comuns e administradores.

Segurança Básica: Utilização de Prepared Statements para evitar SQL Injection.

Edição Flexível: Permite atualizar dados cadastrais e senhas de forma independente.

🧪 Controle de Matérias-Primas
Rastreabilidade: Registro detalhado de lote e fornecedor para conformidade industrial.

Precisão Industrial: Suporte a casas decimais (gramas) para controle rigoroso de peso (ex: 0,505 kg).

Gestão de Validade: Monitoramento visual das datas de vencimento dos insumos.

🛠️ Tecnologias Utilizadas
Linguagem: PHP 8.x

Banco de dados: MySQL /MariaDB

Interface: HTML5 / CSS3

Conectividade: Extensão mysqli com suporte a utf8.

📂 Estrutura do Projeto
Texto de reclamação
├── conexao.php           # Configuração central da conexão com o banco de dados
├── usuarios/
│   ├── index.php         # Listagem de usuários
│   ├── cadastrar.php     # Lógica e formulário de novo usuário
│   ├── editar.php        # Atualização de dados existentes
│   └── excluir.php       # Remoção lógica de registros
└── materias/
    ├── index_materia.php # Painel de controle do estoque
    ├── form_cadastra_materia.php # Interface de entrada de insumos
    ├── editar_materia.php # Ajuste de saldo ou dados técnicos
    └── excluir_materia.php # Baixa de materiais
🗄️ Modelagem de Dados (SQL)
Para rodar este projeto localmente, utilize as definições de tabela abaixo:

SQL
CREATE DATABASE cosmeticos_db;
USE cosmeticos_db;

CREATE TABLE usuarios (
    codigo INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL,
    administrador TINYINT(1) DEFAULT 0
);

CREATE TABLE materias_primas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    fornecedor VARCHAR(100),
    lote VARCHAR(50),
    validade DATE,
    qtde DECIMAL(10,3) -- Precisão para gramas
);
🔧 Como instalar
Clone o repositório em seu servidor local (ex: XAMPP, WAMP).

Importe o arquivo SQL acima no seu phpMyAdmin.

Configure as credenciais (servidor, usuário, senha) no arquivo conexao.php.

Acesse localhost/nome-do-projeto/usuarios/index.php.

💡 Pontos de Melhoria (Roadmap)
[ ] Implementar password_hash() para criptografia de senhas.

[ ] Adicionar autenticação (Login/Sessão).

[ ] Gerar relatórios de validade em PDF.

Desenvolvido por: Niko
Estudante de Banco de Dados - Fatec Bauru
