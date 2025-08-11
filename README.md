# App Local Database

Uma aplicação Flutter que demonstra o uso do SQLite para cadastro e gerenciamento de usuários com email e senha.

## Funcionalidades

- ✅ Cadastro de usuários com email e senha
- ✅ Validação de email e senha
- ✅ Listagem de usuários cadastrados
- ✅ Exclusão de usuários
- ✅ Banco de dados SQLite local
- ✅ Interface responsiva e intuitiva

## Screenshots

<div align="center">

### Tela de Cadastro
<img src="assets/img01.png" width="300" alt="Tela de Cadastro">

### Validação de Campos
<img src="assets/img02.png" width="300" alt="Validação de Campos">

### Lista de Usuários
<img src="assets/img03.png" width="300" alt="Lista de Usuários">

### Confirmação de Exclusão
<img src="assets/img04.png" width="300" alt="Confirmação de Exclusão">

</div>

## Estrutura do Projeto

```
lib/
├── main.dart                    # Ponto de entrada da aplicação
├── models/
│   └── user.dart               # Modelo de dados do usuário
├── database/
│   └── database_helper.dart    # Helper para operações do banco de dados
└── screens/
    ├── register_screen.dart    # Tela de cadastro
    └── user_list_screen.dart   # Tela de listagem de usuários
```

## Dependências

- `sqflite: ^2.3.0` - Para operações com banco de dados SQLite
- `path: ^1.8.0` - Para gerenciamento de caminhos de arquivos

## Como executar

1. Certifique-se de ter o Flutter instalado
2. Clone o repositório
3. Instale as dependências:
   ```bash
   flutter pub get
   ```
4. Execute a aplicação:
   ```bash
   flutter run
   ```

## Funcionalidades do Banco de Dados

O aplicativo utiliza SQLite com as seguintes operações:

- **Criar usuário**: Insere um novo usuário no banco de dados
- **Listar usuários**: Retorna todos os usuários cadastrados
- **Buscar por email**: Encontra um usuário específico
- **Deletar usuário**: Remove um usuário do banco de dados
- **Atualizar usuário**: Atualiza informações de um usuário

## Validações Implementadas

- Email deve ter formato válido
- Senha deve ter pelo menos 6 caracteres
- Confirmação de senha deve coincidir
- Email deve ser único no banco de dados

## Fluxo da Aplicação

1. **Tela de Cadastro** → usuário se registra e é direcionado para a listagem
2. **Tela de Usuários** → lista todos os usuários cadastrados com opções de:
   - Excluir usuários existentes
   - Adicionar novos usuários (botão flutuante e ícone na AppBar)
   - Atualizar a listagem

## Capturas de Tela Detalhadas

| Imagem | Descrição |
|--------|-----------|
| `img01.png` | **Tela de Cadastro**: Interface para registro de novos usuários com campos de email, senha e confirmação de senha |
| `img02.png` | **Validação de Campos**: Exemplo das validações implementadas (email válido, senha mínima, confirmação de senha) |
| `img03.png` | **Lista de Usuários**: Visualização de todos os usuários cadastrados com opções de exclusão e botão flutuante para novo cadastro |
| `img04.png` | **Confirmação de Exclusão**: Dialog de confirmação antes de deletar um usuário do banco de dados |

## Segurança

⚠️ **Nota**: Este é um projeto de demonstração. Em um ambiente de produção, as senhas devem ser criptografadas antes de serem armazenadas no banco de dados.
