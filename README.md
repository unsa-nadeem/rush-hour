# Rush Hour - Menu Part

## What I have done so far
Taxi color screen and name entry screen. The player chooses red, yellow or random, then types a name.
Leaderboard screen, and reading the top 5 names and scores from highscores.txt.

## Variables I made
- screen: remembers which page is showing. 1 is the taxi color page and 2 is the name page. It starts at 1.
- taxiColor: remembers the chosen taxi color. 0 means nothing chosen yet, 1 means red and 2 means yellow. It is saved when the player presses 1, 2 or 3 on the color page.
- playerName: a string that holds the typed name. It starts empty (""), and every time a key is typed on the name page, that letter is added to the end of it.
- names[5] and scores[5]: two arrays of size 5 (like rows of 5 lockers). names[0] and scores[0] belong to the same player, the #1 player, names[1] and scores[1] to the #2 player, and so on. They hold the top 5 players while the game is running.
- screen = 4: the leaderboard page.

## Functions I made
- DrawColorScreen(): writes four lines on the window with DrawString: the title "Choose your taxi", then "1. Red", "2. Yellow" and "3. Random". The first number in DrawString (300) is the distance from the left edge, so the lines line up. The second number is the distance up from the bottom and drops by 50 each line (650, 600, 550, 500), so each line sits lower than the one above.
- DrawNameScreen(): the first line writes the fixed words "Enter your name:". The second line shows playerName, so the typed name appears under the title. 
- DrawLeaderBoard(): writes the title "LeaderBoard", then a loop that runs 5 times (i = 0 to 4). Each time it writes one line with names[i], some spaces, and the score. Num2Str(scores[i]) turns the score number into text, because DrawString can only write text. The y position is 600 - i * 50, so the first line is at 600 and each next line is 50 lower. The last line says "Press B to go back".
- LoadHighScores(): opens highscores.txt for reading with ifstream. If the file can't be opened, it prints a message and stops (return). Otherwise a loop runs 5 times, and file >> names[i] >> scores[i] reads one name and one score from each line into locker i. Then file.close() closes the file. It is called once in main, when the game starts.

## How the keys work (PrintableKeys)
- On the color page: key 1 saves red (taxiColor = 1), key 2 saves yellow (taxiColor = 2), and key 3 picks a random color. All three then set screen = 2 to move to the name page.
- Why 3 is random: GetRandInRange(1, 2) is a function from util.h. It gives back 1 or 2 at random, and that number is saved in taxiColor.
- On the name page: playerName += key; glues the pressed key onto the end of the name.
- Why I used else if: pressing 2 on the color page sets screen = 2. With a plain if, the computer kept reading down, saw screen was now 2, and typed that same 2 into the name.
- On the leaderboard page: pressing b or B sets screen = 1, so the player leaves the page. (For now it goes to the taxi color page. Later it will go back to the main menu.)

## highscores.txt
This file has 5 lines, and each line is "name score" (for example: Ali 50). Names must not have spaces, because the reading stops at the first space. At the start the file has five lines of "- 0", which means the leaderboard is empty. #include <fstream> brings in the tools for reading and writing files.
