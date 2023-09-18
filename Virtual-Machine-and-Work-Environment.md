For everything related to the Virtual Machine or, more generally, the work environment (Ubuntu, WSL, and so on).

## Killing / ending a `screen` session

One will often need to monitor the output of its board using the `screen` command.
However, this will prevent other processes from accessing the board (e.g., flashing the board with STM32CubeIDE).

Instead of unplugging the board, press <kbd>CTRL</kbd>+<kbd>A</kbd>, then <kbd>K</kbd> to kill the session. Finally, press <kbd>Y</kbd> to confirm.