# Mutli Threaded Card Game Simulation

This program plays a multi-threaded card game simulation. Each player runs on a separate thread. Players draw and discard cards until one player wins.

## About This Program

The program has four main classes:

- **Card** - This class holds one card. Each card has one value. The value does not change.
- **Player** - This class controls one player. Each player runs on its own thread.
- **CardDeck** - This class holds one deck of cards. Players draw cards from a deck and add cards to a deck.
- **CardGame** - This class starts the game. It creates the players and the decks. It sets up the game and starts each player thread.

## Requirements

You must have Java installed on your computer. Use Java 17 or a later version. The jar files will not run on an older version of Java.

## How to Run the Game

Follow these steps to run the game.

1. Open a terminal window.
2. Go to the folder that contains `cards.jar`.
3. Run this command:

   ```
   java -jar cards.jar
   ```

4. The program will ask for the number of players. Type a number and press Enter.
5. The program will ask for the location of the pack file. Type the file path and press Enter.

### About the Pack File

The pack file is a text file. Each line in the file must contain one whole number. Each number is the value of one card.

The pack file must contain enough cards for the game. If you have `n` players, the pack file must contain `8n` cards. This gives each player 4 cards and each deck 4 cards.

## Output Files

When the game ends, the program creates one output file for each player. Each file has the name `player<number>.txt`. For example, player 1's file has the name `player1.txt`.

Each output file lists the actions that the player took during the game. It also states whether that player won or lost.

## How to Run the Tests

The file `cardsTest.jar` contains the tests for this program. The tests use the JUnit 4 framework.

Follow these steps to run the tests.

1. Open a terminal window.
2. Go to the folder that contains `cardsTest.jar`.
3. Run this command:

   ```
   java -jar cardsTest.jar
   ```

4. The program will run all tests and show the results in the terminal.

## Test Coverage

The tests check these classes:

- **Card** - Checks that a card keeps the correct value.
- **Player** - Checks that a player can be created, can hold cards, can add cards to its hand, can discard cards, and can correctly detect a winning hand. The tests also check edge cases, such as an empty hand or a full hand.
- **CardDeck** - Checks that a deck can be created, can add a card, and can draw a card. The tests also check the edge case of an empty deck.
- **CardPack** - Checks that a card pack can be created and can hold cards correctly.
