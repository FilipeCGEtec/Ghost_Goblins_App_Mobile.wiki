# Diagrama de Classes do Projeto


![classes](https://github.com/user-attachments/assets/8a7335e0-51cf-45e2-8df9-c15c356450c4)


Este documento descreve o diagrama de classes do projeto, que é composto pelas classes `Besta`, `Bestiario` e `Jogo`. Essas classes representam a estrutura fundamental do sistema de bestiário do jogo.

## Classes

### 1. Classe Besta

A classe `Besta` representa um inimigo que pode ser encontrado no jogo. Cada instância da classe contém informações detalhadas sobre uma besta específica, como o nome, a imagem que a representa e uma descrição das suas características e comportamentos. Essa classe é essencial para dar vida ao bestiário, permitindo que os jogadores conheçam os inimigos que enfrentarão.

### 2. Classe Bestiario

A classe `Bestiario` é responsável por armazenar e gerenciar uma coleção de bestas. Ela possibilita a adição de novas bestas e a busca por informações sobre bestas existentes. Essa classe atua como um repositório central, onde todas as informações sobre inimigos são mantidas organizadas e acessíveis.

### 3. Classe Jogo

A classe `Jogo` representa a lógica principal do jogo. Ela interage com a classe `Bestiario` para fornecer informações sobre as bestas aos jogadores, além de controlar o fluxo do jogo. Isso inclui iniciar batalhas, exibir o bestiário e gerenciar outras mecânicas do jogo. Essa classe é crucial para garantir uma experiência de jogo fluida e envolvente.
