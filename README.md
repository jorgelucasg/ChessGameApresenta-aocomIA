# Jogo de Xadrez com IA

Este projeto é um jogo de xadrez em Java com interface gráfica Swing que agora inclui uma IA para jogar contra o usuário.

## Novas Funcionalidades Adicionadas

### 1. Inteligência Artificial (IA)
- **Classe AIPlayer**: Nova classe que implementa a lógica da IA
- **Movimentos Aleatórios**: A IA escolhe movimentos válidos aleatoriamente
- **Validação de Movimentos**: A IA verifica se os movimentos não colocam o próprio rei em xeque
- **Integração com o Jogo**: A IA é integrada ao fluxo normal do jogo

### 2. Interface de Usuário Atualizada
- **Botão "Ativar IA"**: Novo botão no painel lateral para ativar/desativar o modo IA
- **Feedback Visual**: O botão muda o texto para "Desativar IA" quando ativo
- **Bloqueio de Movimentos**: Quando é a vez da IA, os cliques do jogador são bloqueados
- **Mensagens Informativas**: Diálogos informam quando a IA é ativada/desativada

### 3. Melhorias no Código
- **Classe Move Atualizada**: Adicionado construtor simples para facilitar o uso pela IA
- **Métodos de Controle**: Novos métodos para gerenciar o estado da IA
- **Integração Automática**: A IA joga automaticamente após o movimento do jogador

## Como Usar

1. **Compilar o Projeto**:
   ```bash
   javac -d . src/controller/*.java src/model/board/*.java src/model/pieces/*.java src/view/*.java
   ```

2. **Executar o Jogo**:
   ```bash
   java view.ChessGUI
   ```
   
   Ou usar o arquivo JAR:
   ```bash
   java -jar ChessGame.jar
   ```

3. **Ativar a IA**:
   - Clique no botão "Ativar IA" no painel lateral
   - A IA jogará automaticamente como as peças pretas
   - Para desativar, clique novamente no botão

## Estrutura do Projeto

```
ChessGame/
├── src/
│   ├── controller/
│   │   ├── Game.java (atualizado com suporte à IA)
│   │   └── AIPlayer.java (nova classe)
│   ├── model/
│   │   ├── board/
│   │   │   ├── Board.java
│   │   │   ├── Move.java (atualizado)
│   │   │   └── Position.java
│   │   └── pieces/
│   │       ├── Piece.java
│   │       ├── King.java
│   │       ├── Queen.java
│   │       ├── Rook.java
│   │       ├── Bishop.java
│   │       ├── Knight.java
│   │       └── Pawn.java
│   └── view/
│       └── ChessGUI.java (atualizado com botão de IA)
└── ChessGame.jar (arquivo executável)
```

## Funcionalidades da IA

- **Cor das Peças**: Por padrão, a IA joga com as peças pretas
- **Nível de Dificuldade**: Atualmente implementa movimentos aleatórios válidos
- **Validação**: Todos os movimentos da IA são validados pelas mesmas regras do jogador
- **Integração**: A IA se integra perfeitamente ao sistema de turnos existente

## Possíveis Melhorias Futuras

1. **Algoritmos Mais Avançados**: Implementar minimax, alpha-beta pruning
2. **Níveis de Dificuldade**: Diferentes níveis de IA
3. **Avaliação de Posição**: Sistema de pontuação para escolher melhores movimentos
4. **Abertura e Finais**: Conhecimento específico de aberturas e finais de jogo
5. **Interface Melhorada**: Indicadores visuais dos movimentos da IA

## Requisitos

- Java 11 ou superior
- Sistema operacional com suporte a interface gráfica (para executar Swing)

## Notas Técnicas

- A IA utiliza a mesma validação de movimentos que o jogador humano
- Todos os movimentos especiais (roque, en passant, promoção) são suportados
- O sistema de detecção de xeque e xeque-mate funciona normalmente com a IA

