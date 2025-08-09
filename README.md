Funcionalidade: Login
  Como usuário
  Eu quero poder fazer login no sistema
  Para acessar as funcionalidades do sistema

Cenário: Login com credenciais válidas
  Dado que eu estou na página de login
  Quando eu insiro meu nome de usuário e senha válidos
  E eu clico no botão de login
  Então eu sou redirecionado para a página principal do sistema

Cenário: Login com credenciais inválidas
  Dado que eu estou na página de login
  Quando eu insiro meu nome de usuário e senha inválidos
  E eu clico no botão de login
  Então eu vejo uma mensagem de erro informando que as credenciais são inválidas
