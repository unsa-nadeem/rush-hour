# Rush Hour - Menu Part

## What I have done so far
Taxi color screen and name entry screen. The player chooses red, yellow or random, then types a name.

## Variables I made
- screen: remembers which page is showing. 1 is the taxi color page and 2 is the name page. It starts at 1.
- taxiColor: remembers the chosen taxi color. 0 means nothing chosen yet, 1 means red and 2 means yellow. It is saved when the player presses 1, 2 or 3 on the color page.
- playerName: a string that holds the typed name. It starts empty (""), and every time a key is typed on the name page, that letter is added to the end of it.

## Functions I made
- DrawColorScreen(): writes four lines on the window with DrawString: the title "Choose your taxi", then "1. Red", "2. Yellow" and "3. Random". The first number in DrawString (300) is the distance from the left edge, so the lines line up. The second number is the distance up from the bottom and drops by 50 each line (650, 600, 550, 500), so each line sits lower than the one above.
- DrawNameScreen(): the first line writes the fixed words "Enter your name:". The second line shows playerName, so the typed name appears under the title. 

## How the keys work (PrintableKeys)
- On the color page: key 1 saves red (taxiColor = 1), key 2 saves yellow (taxiColor = 2), and key 3 picks a random color. All three then set screen = 2 to move to the name page.
- Why 3 is random: GetRandInRange(1, 2) is a function from util.h. It gives back 1 or 2 at random, and that number is saved in taxiColor.
- On the name page: playerName += key; glues the pressed key onto the end of the name.
- Why I used else if: pressing 2 on the color page sets screen = 2. With a plain if, the computer kept reading down, saw screen was now 2, and typed that same 2 into the name.
