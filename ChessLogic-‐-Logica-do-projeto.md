# Lógica de Movimentação das peças
### [**Move.cs:**](https://github.com/raulaugusto/ChessGame/blob/master/ChessLogic/Moves/Move.cs) 
Esta classe abstrata define a interface e comportamento básico de um movimento de xadrez, incluindo a execução e verificação se o movimento coloca o jogador em cheque.
### [**NormalMove.cs:**](https://github.com/raulaugusto/ChessGame/blob/master/ChessLogic/Moves/NormalMove.cs)
Implementa um movimento básico, em que uma peça é movida de uma posição para outra sem regras especiais.

# Implementação individual das peças

### [**Bishop.cs:**](https://github.com/raulaugusto/ChessGame/blob/master/ChessLogic/Pieces/Bishop.cs)
1. **Visão geral da classe:** Explicação sobre o bispo, como ele se movimenta no xadrez e o que representa no código.

2. **Propriedades e métodos:**

  -  Type: Define o tipo da peça como Bishop (bispo).
   - Color: Define a cor do jogador a quem a peça pertence.
   - Copy: Cria uma cópia do bispo, incluindo o estado de movimento (útil para rastrear regras como roque e outras condições).
   - dirs: Define as direções diagonais nas quais o bispo pode se mover.
   - GetMoves: Implementa a lógica que retorna todos os movimentos possíveis que o bispo pode fazer a partir de sua posição atual no tabuleiro.

### [**King.cs:**](https://github.com/raulaugusto/ChessGame/blob/master/ChessLogic/Pieces/King.cs) 
1. **Visão geral da classe:** Explicação sobre o rei, seu papel no jogo e as limitações de movimento.

2. **Propriedades e métodos:**

  - Type: Define o tipo da peça como King (rei).
   - Color: Define a cor do jogador (branco ou preto) a quem a peça pertence.
   - dirs: Define as direções em que o rei pode se mover, cobrindo todas as direções horizontais, verticais e diagonais.
   - MovePositions: Calcula as posições válidas em que o rei pode se mover, verificando os limites do tabuleiro e a presença de peças adversárias.
   - GetMoves: Gera todos os movimentos possíveis do rei com base nas posições válidas calculadas.
   - CanCaptureOpponentKing: Verifica se o rei pode capturar o rei adversário, essencial para as verificações de xeque.

3. **Roque:** Há um método comentado que mostra como o roque pelo lado da rainha seria implementado. Esse método está parcialmente implementado e poderia ser ativado ou expandido.
