# Welcome to the Color-Game-using-Tkinter wiki!
## Color Game with GUI in Python using Tkinter
## Prerequisite for Color Game with GUI in Python using Tkinter:

* Basic Knowledge about Tkinter
* Basic knowledge about Oops in Python
## Working: Color Game
* In this game, the player will answer the name of the color of the displayed word.
* After every correct answer, the score will be incremented by 1.
* Every time word will change after submitting the answer.
* The player has 30 sec of time.
* Colors used in the Game are Red, Green, Blue, Brown, Yellow, Orange, Pink, Black, Purple.

## Insights of the code:
* Color is the name of class.
* master is the Tk root widget.
* count represents the score.
* timevar represents the remaining time.
* structure() is also a member function of the Color class, it defines the structure of GUI. GUI contains Tkinter widgets like Entry, Label, Button, Messagebox.
* changecolor is also the member function of the class Color. This method changing the color the word and updating the text of the label display_lbl
* reset is also the member function of the class Color and used to clear the Entry widget that is col_ent.
* The countdown is also the member function of the class Color.  It is updating the timevar after every seconds. If the timevar (remaining time) becomes zero the window will close.
* The submit is also the member function of the class Color.
* It is called when the submit button is clicked.
* It increments the score by one when the answer is correct.
