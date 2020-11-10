    • The game will be a simplified version of Blackjack as it is played in a casino. The primary goal of black jack game is to beat the dealer without going over 21 points and having less number of points than dealer in game.
    • There are two users :
        ◦ User
        ◦ Dealer
    • The computer will act as the dealer. user are player's who plays the game.
    • To define the number of cards and type of cards which have to be in the game.
        ◦ Face cards are worth of 10 points.
        ◦ Ace card worth one or eleven points whichever makes a better hand.
    • To write the simple logic of black jack with the proper terminology.
        ◦ First, two cards are dealt into each player's hand.(Dealer)
            ▪ If the dealer's hand has a value of 21 at this point, then the dealer wins. Otherwise, if the user has 21, then the user wins. (This is called a "Blackjack".) Note that the dealer wins on a tie, so if both players have Blackjack, then the dealer wins.
        ◦ To hit is to ask for one more card.(User)
            ▪ If the user Hits, there is a possibility that the user will go over 2.
        ◦ Stand is to hold your total and end your game(User)
        ◦ Now, if the game has not ended, the user gets a chance to add some cards to her hand.(User)
            ▪ In this phase, the user sees her own cards and sees one of the dealer's two cards. The user makes a decision whether to "Hit", which means to add another card to her hand, or to "Stand", which means to stop taking cards.
    • I should write a subroutine in which the user plays one game.(Dealer)
        ◦ The subroutine should return a Boolean value to indicate whether the user wins the game or not. Return true if the user wins, false if the dealer wins. 