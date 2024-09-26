# Code Run through
As you can probably assume from the title its been a rough week. Coding the piece movements and detection was alot harder than I thought it would be but it got there. 

So now we have 3 distinct python scripts running off the raspberry pi:
MoveDetect.py : does exactly as the title gives off, detects piece movements.
stockfishscript.py: this script is for move validation and bot move generation.
gantrymovement.py: this script communicates with the arduino mega controlling the motors and magnet to move the pieces.
***
you'll find a quick run through in the video below:
***
[Screencast_15-09-24_20:18:39.webm](https://github.com/user-attachments/assets/77095e54-477b-4d55-a61e-863549938fbf)
***
## GUI Development
So the GUI was developed using ewin on an arduino GIGA. Relatively new board with relatively new ways to program an arduino product as it uses Mbed OS. However lets not get into that right now. 
***
The approach to this was to have an introductory screen then a game setup screen and then play with added buttons for ending the turn and surrendering. which is exactly what we ended up with.
***
This is the beginning of coding this interface with little to no features
***
https://github.com/user-attachments/assets/10bfcf76-9e2e-44af-8ed6-fac0448e4734
***
Then here we added more screens with the difficulty and color selection included
***
https://github.com/user-attachments/assets/0ecfcf1a-f20b-4c49-852a-89a8087f4f4f
***
Finally here we added a game screen and a piece positioning screen to make sure all the pieces are detected.
***

https://github.com/user-attachments/assets/17734c04-c23f-482f-bf0f-5a291d73ec7e

***
## Movement Test
In the video below we are testing the gantrymovement script using some random piece movements. Though the speed of it maybe an issue with it causing some slip it could easily be remedied.
***
https://github.com/user-attachments/assets/c66ee639-77ee-4b31-ae30-5f7b45bb8057


