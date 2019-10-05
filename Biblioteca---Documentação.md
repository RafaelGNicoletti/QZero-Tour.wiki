# Library
Documento para explicar o funcionamento do jogo de encontrar um livro na biblioteca.

## Acesso

Através da tela do Mapa de Santo André, ao entrar na biblioteca e aceitar participar do jogo.

## Funcionamento

## Montando Objetos da Cena

### Livros
Utilizar a prefab "Livro" e adicionar uma string de nome no script "Livro". O nome é a forma como o livro é reconhecido.

### Estante
Utilizar a prefab "Estante" e, caso queria adicionar um livro nela, conectar no componente "EstanteScript" um GameObject que tenha o componente "Livro" (de preferência, utilizar a prefab "Livro").