The main file of this program incorporates the basic logic of the program, and is home to GUI of the program. It is responsible for handling all the user events, as well as carrying a `mainloop()` function to indefinitely check for events and updating the GUI based on the events. It is responsible for updating the current GameState of the program, changing behaviour of the program based on the selected game mode and broadcasting to the user appropriate prompts whenever a player is checkmated or stalemated.

## The game state

The `draw_game_state()` method is there for updating the current GUI of the program based on user events.

```python
def draw_game_state(screen: pygame.display, gs: board.GameState) -> None:
    draw_squares(screen)
    draw_pieces(screen, gs.board)
```
It calls two methods whenever it is called:
- `draw_squares()` - It is used to draw the squares visible to the user, based on values stored in `Constants.py` file. It uses the values `WIDTH`, `HEIGHT`, `DIMENSION` and `board_colors[][]` to be able to do so.
- `draw_pieces()` - It draws the pieces on the board based on the current arrangement of all the pieces in the `board` array and placing them on appropriate squares with the piece images taken from the `IMAGES` dictionary, initialized at the beginning of the program.

## The main class

The `Main` class is responsible for everything in the program, be it calling appropriate methods wherever necessary, and handling user events with the correct methods.

### The init method

Code for the `__init()__` method looks like this:

```python
def __init__(self) -> None:
        pygame.init()
        self.screen = pygame.display.set_mode((WIDTH, HEIGHT))
        self.screen.fill((255, 255, 255))
        self.clock = pygame.time.Clock()
        self.undo = False

        self.gs = board.GameState()
        load_images()
```

This method first initializes the `pygame` library, then initializes the screen where the GUI will be present, loads the images, initalizes the pygame clock which is responsible for the frame rate of the program, and most importantly, it initializes the `gs` or the `GameState` variable, which is responsible for handling all the internal logic of the program.

### The mainloop

The `mainloop()` method is responsible for repeatedly looking out for user interaction, and doing the necessary steps to respond to a user's actions.

```python
def mainloop(self) -> int:
        square_selected = ()
        player_clicks = []
```

The first block of the `mainloop()` function initializes the variables responsible for recording the user's clicks.

The next few blocks check for the selected `GameMode` and runs the infinite `while` loop accordingly. The explanation will just be for the `GameMode` `GameMode.PLAYER_VS_AI`, because on understanding the logic for this `GameMode`, others will seem relatively easy. If any incorrect `GameMode` is fed in the `Constants.py` file, the program will `raise` the `InvalidGameModeError`, and the program gets terminated.

```python
if self.gs.is_checkmate(self.gs.active_player()):
        print(f"{self.gs.active_player()} has been checkmated!")
        return 0

if self.gs.is_stalemate(self.gs.active_player()):
        print(f"{self.gs.active_player()} has been stalemated!")
        return 0
```

This block of code runs on every iteration of the infinite `while` loop and checks if any of players have been checkmated or stalemated. Once the condition is satisfied, it breaks out the infinite loop, and displays the appropriate message in the console, and the program gets terminated.

```python
if not self.gs.white_to_move:
        ai.make_move(self.gs)
```

Since the `GameMode` is `GameMode.PLAYER_VS_AI`, the AI plays as black. Thus, whenever black is to move, the `ai.make_move()` method is called with the current `GameState` as the parameter, and the AI does the appropriate job of making a move.