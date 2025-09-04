# BLACKJACK---GAME
A simple blackjack game made in python language , using the concepts of OOPs , function and game logic in simple and interactive format..


## Blackjack Game in Python 🃏

A Blackjack game in Python. Play against the dealer, place bets, and try to get as close to 21 as possible without going over. This project demonstrates Python OOP, functions, and game logic in a simple, interactive format.

## Features

1. Full 52-card deck: Hearts, Diamonds, Clubs, Spades
2. Accurate card values:
 . 2–10 → Face value
 . Jack, Queen, King → 10
 . Ace → 11 (or 1 if total > 21)
3. Betting system with chips (default 100)
4. Player vs Dealer gameplay
5. Player options: Hit or Stand
6. Dealer hits automatically until reaching 17 or more
7. Handles busts, wins, losses, and ties (Push)
8. Multiple rounds supported

## How to Play

1. Run the code.
2. Enter the number of chips you want to bet.
3. Player is dealt 2 cards, dealer is dealt 2 cards (1 hidden).
4. Choose to Hit (h) to take another card or Stand (s) to keep your hand.
5. Dealer plays automatically after the player stands.
5. Results are calculated:
  . Player bust → Dealer wins
  . Dealer bust → Player wins
  . Higher hand wins
  . Tie → Push (no chips lost)
6. Your chip total is updated.
7. Option to play another round or exit.

## Code Structure

1. Card class: Represents a single card (suit + rank)
2. Deck class: Full deck, shuffling, dealing cards
3. Hand class: Tracks cards, hand value, and Ace adjustments
4. Chips class: Tracks total chips and bets
5. Gameplay functions:
  . take_bet() → Player enters bet
  . hit() / hit_or_stand() → Deal cards to hand
  . show_some() / show_all() → Display player and dealer cards
6. Outcome functions → player_wins(), dealer_wins(), player_busts(), dealer_busts(), push()

## CODE
```python

import random

suits = ('Hearts', 'Diamonds', 'Spades', 'Clubs')
ranks = ('Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 'Eight', 'Nine', 'Ten', 'Jack', 'Queen', 'King', 'Ace')
values = {'Two':2, 'Three':3, 'Four':4, 'Five':5, 'Six':6, 'Seven':7, 'Eight':8, 'Nine':9, 'Ten':10, 'Jack':10,
         'Queen':10, 'King':10, 'Ace':11}

class Card():
    def __init__(self,suit,rank):
        self.suit = suit
        self.rank = rank
    def __str__(self): 
        return self.rank + " of " + self.suit   
    
class Deck():
    def __init__(self):
        self.deck = [Card(suit, rank) for suit in suits for rank in ranks]

    def __str__(self):
        return "The deck has:\n" + '\n'.join([str(card) for card in self.deck])

    def shuffle(self):
        random.shuffle(self.deck)

    def deal(self):
        return self.deck.pop()
    
class Hand():
    def __init__(self):
        self.cards = []
        self.value = 0 
        self.aces = 0 

    def add_card(self,card):
        self.cards.append(card)
        self.value += values[card.rank]
        if card.rank == "Ace":
            self.aces += 1

    def adjust_for_ace(self):
        while self.value > 21 and self.aces:
            self.value -= 10
            self.aces -= 1

class Chips():
    def __init__(self,total = 100):
        self.total = total 
        self.bet = 0

    def win_bet(self):
        self.total += self.bet

    def lose_bet(self):
        self.total -= self.bet    

def take_bet(chips):
    while True:
        try:
            chips.bet  = int(input("How many chips would you like to bet? "))
        except:
            print("Sorry please provide an integer")
        else:
            if chips.bet > chips.total:
                print(f"Sorry you do not have enough chips! You have: {chips.total}") 
            else:
                break
                         
def hit(deck,hand):
    single_card = deck.deal()
    hand.add_card(single_card)
    hand.adjust_for_ace()

def hit_or_stand(deck,hand):
    """Return False if player stands, True if player hits"""
    while True:
        x = input("Hit or Stand? Enter h or s: ").lower()
        if x == "h":
            hit(deck, hand)
            return True
        elif x == "s":
            print("Player stands. Dealer is playing...")
            return False
        else:
            print("Sorry, please try again.")

def show_some(player,dealer):
    print("\nDealer's Hand:")
    print(" <card hidden>")
    print(f" {dealer.cards[1]}")  
    print("\nPlayer's Hand:", *player.cards, sep='\n ')

def show_all(player,dealer):
    print("\nDealer's Hand:", *dealer.cards, sep='\n ')
    print(f"Dealer's Hand = {dealer.value}")
    print("\nPlayer's Hand:", *player.cards, sep='\n ')
    print(f"Player's Hand = {player.value}")       

def player_busts(player,dealer,chips):
    print("\nPlayer busts! Dealer wins!")
    print("Revealing dealer's hand:")
    show_all(player,dealer)
    chips.lose_bet()

def player_wins(player,dealer,chips):
    print("\nPlayer wins!")
    chips.win_bet()

def dealer_busts(player,dealer,chips):
    print("\nDealer busts! Player wins!")
    chips.win_bet()

def dealer_wins(player,dealer,chips):
    print("\nDealer wins!")
    chips.lose_bet()

def push(player,dealer):
    print("\nDealer and Player tie! PUSH")    

# Main game loop
while True:
    playing = True  # reset per round

    print("\nWelcome To Blackjack!")
    print("""

          ===== Blackjack Quick Rules =====


        Objective:
        - Get as close to 21 as possible without going over.
        - Beat the dealer's hand.

        Card Values:
        - 2-10: Face value
        - J, Q, K: 10
        - Ace: 11 or 1 if 11 makes you bust

        Gameplay:
        - Player and dealer get 2 cards each (1 dealer card hidden)
        - Player can:
            Hit (h) -> Take a card
            Stand (s) -> Keep hand
        - Dealer hits until 17 or more

        Winning:
        - Bust (>21) -> Lose
        - Dealer bust -> Win
        - Higher hand wins
        - Tie -> Push (no winner)

        Betting:
         - Win -> Gain bet
        - Lose -> Lose bet
        """)

    deck = Deck()
    deck.shuffle()

    player_hand = Hand()
    player_hand.add_card(deck.deal())
    player_hand.add_card(deck.deal())

    dealer_hand = Hand()
    dealer_hand.add_card(deck.deal())
    dealer_hand.add_card(deck.deal())

    player_chips = Chips()
    take_bet(player_chips)
    show_some(player_hand,dealer_hand)

    # Player's turn
    while playing:
        playing = hit_or_stand(deck,player_hand)
        show_some(player_hand,dealer_hand)
        if player_hand.value > 21:
            player_busts(player_hand,dealer_hand,player_chips)
            break

    # Dealer's turn
    if player_hand.value <= 21:
        print("\nDealer reveals hidden card:")
        show_all(player_hand,dealer_hand)
        while dealer_hand.value < 17:
            hit(deck,dealer_hand)    
        show_all(player_hand,dealer_hand)

        if dealer_hand.value > 21:
            dealer_busts(player_hand,dealer_hand,player_chips)
        elif dealer_hand.value > player_hand.value:
            dealer_wins(player_hand,dealer_hand,player_chips)
        elif dealer_hand.value < player_hand.value:
            player_wins(player_hand,dealer_hand,player_chips)
        else:
            push(player_hand,dealer_hand)

    print(f"\nPlayer total chips: {player_chips.total}")
    new_game = input("Would you like to play again? y/n: ").lower()
    if new_game[0] == "y":
        continue
    else:
        print("Thank you for playing!")
        break
```
## 🛠️ Technologies Used

 .Python 3.13.5
 
## Open for Contribution : 

1. Add GUI (Tkinter, PyQt)

2. Multiplayer support

3. Split/double-down betting

4. Stats tracking 

