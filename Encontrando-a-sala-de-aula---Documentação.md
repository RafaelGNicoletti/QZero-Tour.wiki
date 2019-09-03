# ClassRoom Finder
Documento para explicar o funcionamento do jogo para encontrar a sala de aula.

## Acesso
O jogo é acessado ao falar com um NPC (devidamente demarcado) que está perdido no campus de Santo André da UFABC. Ao falar com ele o jogador é levado para a tela desse jogo.

## Funcionamento
Um código de sala é sorteado de forma aleatória a partir de uma lista, o jogador deverá encaixar peças que traduzam o código de sala para a linguagem escrita. 
### Exemplos: 
- É mostrado o código "L706". O jogador deverá responder encaixando as peças "Bloco B", "7º Andar", "Sala 06".
- É mostrado o código "S306-1". O jogador deverá responde encaixando as peças "Bloco A", "Torre 1", "3º Andar", "Sala 06";

## Anotações

Códigos de salas observados:

- Bloco A:
    - Térreo:
        - S002-0
        - S005-0
        - S007
        - S003
    - 1º Andar:
        - A101-0
        - A102-0
    - 2º Andar:
        - S209-0
        - S210-0
        - E201-0
        - E202-0
        - E203-0
    - 3º Andar, Bloco 1:
        - S306-1
    - 5º Andar, Bloco 1:
        - S507-1
- Bloco B:
    - 1º Andar:
        - S102
        - L102
    - 7º Andar:
        - L703
        - L703A
        - L706

## Protótipo da tela do jogo:
Protótipo da tela do jogo sem as interfaces padrões (como por exemplo, botão de sair do jogo):

![IndicandoSala](https://user-images.githubusercontent.com/22963660/64178446-de52c400-ce37-11e9-9339-6d46de31cfac.png)

Caso queira utilizar peças ao invés de abas, a ordem de encaixe delas poderia ser assim:

![Peças](https://user-images.githubusercontent.com/22963660/64178527-017d7380-ce38-11e9-9db5-3c001fb8d305.png)

Aí o problema seria como mostrar essas peças para o jogador.