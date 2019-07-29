### Montando o mapa:
Separar cada nível do mapa em um Tilemap diferente, por exemplo:

- Base: Chão do nível menos elevado.
- Nível 1: As paredes do entorno e/ou superfícies elevadas
- Nível 2: Segue a mesma tendência entre a base e o Nível 1.
- Colliders: Posição de todos os colliders, que deverão ser pintados na scene. Para fazê-los desaparecerem é só desabilitar o Tilemap Renderer ou então colocar o script "Hide Tilemap Collider On Play"

### Montando um NPC:
**Importante:** Colocar a tag NPC_Talk no GameObject principal.

#### Componentes:
- Sprite Renderer (**Sorting Layer:** Default)
- NPC Talk
- Collider 2D
 - Esse Collider serve para delimitar a área para interação. Ativar o "isTrigger".

Colocar um outro GameObject como filho do NPC para adicionar um outro Collider 2D. Agora para impedir que o jogador passe por dentro do NPC.