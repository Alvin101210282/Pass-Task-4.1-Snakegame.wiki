# Introduction to game
The player controls the snake object on the plane. The snake has a fixed size, the body follows the head when the player moves the snake. The snake gains its length when it eats food. The game ends when the snake runs into an obstacle or itself.

# Instruction
1. Move the snake using arrow keys.
2. Avoid colliding with the obstacle "="
3. Eat the food "@" using the snake head ">" to gain the snake length "*"

# Game Interface
![img1](https://github.com/Alvin101210282/Pass-Task-4.1-Snakegame/blob/master/Capture.PNG)
Interface during the gameplay

![img2](https://github.com/Alvin101210282/Pass-Task-4.1-Snakegame/blob/master/Capture2.PNG)
Interface when player loses

# Functional issues discovered
* The program shuts down before displaying the Game Over text along with high score on certain computers. To fix this, a simple readline() was added, so that the program will wait for user input before closing.

# Changes made to the file
* Added more comments to explain each line of code clearer.