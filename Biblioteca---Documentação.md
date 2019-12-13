# Library
Documento para explicar o funcionamento do jogo de encontrar um livro na biblioteca.

## Acesso

Através da tela do Mapa de Santo André, ao entrar na biblioteca e aceitar participar do jogo.

## Funcionamento

## Montando Objetos da Cena

### Livros
Utilizar a prefab "Livro" e adicionar uma string de nome no script "Livro". Adicionar uma imagem, que será mostrada na tela de status e qual é o código do livro (atualmente, não é usado em lugar algum). O nome é a forma como o livro é reconhecido.

A lista de relação de livros está aqui: https://docs.google.com/spreadsheets/d/1aSBp0mw_w11LrebD9RwU2ShgQjDQ7YjIwO7r3mIZtGk/edit#gid=0

Todos os objetos Livro devem ser colocados como filhos do GameObject "Livros" e após isso, ser colocado em algum dos slots das estantes. Caso a primeira parte aconteça sem a segunda, é possível criar uma situação em que não é possível terminar o jogo.

### Estante
Utilizar a prefab "Estante" e, caso queria adicionar um livro nela, conectar no componente "EstanteScript" um GameObject que tenha o componente "Livro" (de preferência, utilizar a prefab "Livro").

## A fazer:
- Completar tabela de relação de livros.
- Criar os livros dentro do jogo.
- Fazer tutorial antes de iniciar o jogo.