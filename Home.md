<h1>Assignment 1 user stories:</h1>
          <article>
          <ol>
          <li> 1. Deal
          <b>Card:</b> "As a player, I want to deal four cards, so that I can move on with game play."<br>
          <b>Conversation:</b> We want to add the functionality to allow new cards to be added. This way, we can continue playing when we run out of pairs of cards with the same suit.<br>
          <b>Confirmation:</b> To verify the deal, we can check that four new cards have been added to play, and that those same four cards are no longer in the deck.
          </li>
          <li> 2. Move
          <b>Card:</b> "As a player, I want to move a card to an open column, so that I can use the card below it."<br>
          <b>Conversation:</b> Adding the functionality to move a card to an open space will allow new access to the card immediately below it. The newly revealed card can now be used in game play to create suit pairs.<br>
          <b>Confirmation:</b> To verify that the card has successfully moved, we can check the column it was once in to be sure it is no longer there. We can then check the empty space for this card that should now be there.
          </li>
          <li> 3. Remove
          <b>Card:</b> "As a player, I want to remove lower valued cards of suit pairs, so that I can access the cards below them."<br>
          <b>Conversation:</b> We want to have the capability to remove the lower valued card of a suit pair. This will allow use to progress in game play by eliminating cards from play. Additionally, each card removed will allow access to the card below it which can be used in later gameplay.<br>
          <b>Confirmation:</b> We can test that a card is removed by checking the cards currently in play and ensuring that the card is not there.
          </li>
          <li> 4. Shuffle
          <b>Card: </b> "As a player, I want to shuffle the deck so that I can play a new game.<br>
          <b>Conversation </b> Implementing a "New Game" button to clear out current game (possibly with a confirmation). This will allow the user to play a new game at any given time. <br>
          <b>Confirmation </b> We can start a game and test the button to see if it will eliminate all the cards at play.<br>
          </ol>
          
          </article>