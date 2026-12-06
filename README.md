# 🐾 PetCare API REST

API REST desenvolvida em **PHP puro**, com banco de dados **MySQL**, para gerenciamento de tutores e animais de estimação de uma clínica veterinária.

O projeto permite consultar tutores e pets publicamente, enquanto as operações de cadastro, atualização e exclusão são protegidas por autenticação via token.

## 📌 Sobre o projeto

A PetCare é uma API criada para centralizar o gerenciamento de tutores e seus respectivos animais.

A aplicação funciona por meio de requisições HTTP: outros sistemas, como um site ou painel administrativo, podem consumir a API para consultar e manipular informações.

### Principais funcionalidades

- Consulta pública de tutores e pets.
- Cadastro de novos tutores e animais.
- Atualização de informações.
- Exclusão de registros.
- Autenticação de funcionários por token.
- Proteção das operações de escrita.
- Validação dos dados recebidos.
- Tratamento de erros com códigos HTTP apropriados.
- Integração com banco de dados MySQL.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| PHP | Desenvolvimento da API REST |
| MySQL | Armazenamento dos dados |
| PDO | Comunicação entre PHP e MySQL |
| Apache | Servidor web |
| JSON | Formato de comunicação |
| HTTP | Protocolo de comunicação |
| XAMPP | Ambiente de desenvolvimento local |
| Git e GitHub | Versionamento e hospedagem do código |

## 📂 Estrutura do projeto

```text
PetCare/
│
├── .htaccess          # Redirecionamento das rotas para index.php
├── index.php          # Lógica principal da API e roteamento
├── config.php         # Configurações de conexão e autenticação
├── banco.sql          # Criação do banco, tabelas e dados iniciais
├── requisicoes.http   # Testes das rotas da API
├── painel.html        # Interface extra para consumir a API
└── README.md          # Documentação do projeto
```

## 🔐 Autenticação e segurança

A API utiliza autenticação baseada em token.

O acesso às funcionalidades é dividido em duas categorias:

**Acesso público:**
- Consultar a lista de tutores.
- Consultar tutores individualmente.
- Consultar a lista de pets.
- Consultar pets individualmente.

**Acesso restrito a funcionários autenticados:**
- Cadastrar tutores.
- Atualizar tutores.
- Excluir tutores.
- Cadastrar pets.
- Atualizar pets.
- Excluir pets.

### Como funciona o login?

1. O funcionário envia suas credenciais para a
