# Chess Playing Board
lets start off this final update with big news, the following video:
***
[![Chess Game](https://img.youtube.com/vi/VNf8TPJNRsk/0.jpg)](https://www.youtube.com/watch?v=VNf8TPJNRsk)
***
Finally the board is able to play a full game and crush any player that faces it, even at the lowest difficulty the bot shows no mercy.
# PCB update
PCB issues are somewhat resolved. I identified the issues to stem from them being made of lower quality materials which causes the pads to release from the PCB. This was remedied for the time being by soldering wires to the traces and their destinations.

# GUI update
We had a slight issue with the board crashing at the end of the game but this seemed to be an issue with multiple messages overwhelming the display handler at the end of game. The display received two messages that updated the turn status and ended the game at the same moment which crashed the GUI. This was fixed by eliminating the turn change status update when the game is ending as there is no need for it.

# Code update
We added a feature to update the piece board from the chess lib interface at the end of a turn as to eliminate any ghosting that occurs from a piece being slightly shifted from its spot mid turn. This maintains the board accurate to the internal reference.

We also added a systemm service that starts our ROS launch file once the system is fully booted.. 