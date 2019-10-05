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

## Perguntas
- Como o jogador sabe qual livro ele está segurando? (Ideia: Um texto no canvas que fala qual é o livro que ele está segurando)
- Como o jogador sabe qual livro ele vai pegar? (Ideia: Caixa de texto perguntando se ele quer mesmo pegar/trocar pelo livro da estante)
- Quais são as condições para completar o jogo?