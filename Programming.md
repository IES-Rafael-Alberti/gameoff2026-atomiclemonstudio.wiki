# Programming

Architecture, engine, systems and platforms.

## Engine
- **Godot 4.7**, project `ColorShift/`, with GDScript.
- **Renderer:** *Compatibility*. It is the only one that exports to the web; the project currently uses *Forward+* and has to be switched.
- **Export:** single-threaded HTML5, for itch.io.

## Systems
| System | What it does | Issue | Owner |
|---|---|---|---|
| `GameManager` (autoload) | Game state (playing, paused, game over, victory) and active filter | PRG-2 | @sdurutr436 |
| `SceneManager` (autoload) | Level changes with fade to black, and screen restart | PRG-8 | @sdurutr436 |
| `ColorState` | Position of each disc, resulting filter, and the `filter_changed(color)` signal | PRG-2, PRG-5 | @sdurutr436, @JoelDevHub |
| `ColoredObject` | Own color; passable under its filter; hidden mode | PRG-3 | @GunterMagno |
| Tint shader | Greyscale with no filter; scenery tint with a filter | PRG-4 | @GunterMagno |
| Player | Movement, jump, interact, color abilities, death | PRG-1 | @JoelDevHub |
| Disc inventory | Left disc pickup, kept between levels | PRG-6 | @JoelDevHub |
| Puzzle elements | Doors, platforms, switches, key, exit | PRG-7 | @GunterMagno |
| Enemies | Side-to-side patrol, color, kill on touch | _(no issue)_ | _(pending)_ |
| Adaptive music | Layers per filter | _(no issue)_ | _(pending)_ |
| Menus and settings | Main menu, pause, remapping, volumes | PRG-8 | @sdurutr436 |
| Touch controls | Virtual gamepad on mobile | _(no issue)_ | _(pending)_ |
| Colorblind mode | Color icons _(if time allows)_ | PRG-9 | @GunterMagno |
| VFX | Filter transition, particles, fade-out | PRG-10 | @GunterMagno |

## Color representation _(proposal)_
Each primary is one bit: red = 1, yellow = 2, blue = 4. The active filter is `left_disc | right_disc`:

| Value | Filter |
|---|---|
| 0 | No filter |
| 1 / 2 / 4 | Red / yellow / blue |
| 3 | Orange (R+Y) |
| 5 | Violet (R+B) |
| 6 | Green (Y+B) |

This way the mix table comes for free, and "an object reacts to its filter" is just `object.color == filter`. Since each disc holds a single color, 7 can never happen.

## Rules in the engine _(proposal)_
- **Passable:** on `filter_changed`, each `ColoredObject` toggles its collision and updates its look.
- **Hidden:** without its filter, the object hides and disables its collision.
- **Colored enemy:** under its filter it hides, but keeps its damage area.
- **Ability:** the player listens to `filter_changed` and changes its parameters (gravity, jump…).

## Current state of the code
- `game_manager.gd` has `colors {GREY, RED, GREEN, BLUE}`: green has to be replaced by yellow, and the mixes added.
- `GameManager` and `SceneManager` are not registered as autoloads in `project.godot`.
- `SceneManager` looks for scenes in `res://scenes/`, but the folder is `Scenes/`. The web and Linux are case-sensitive, so it would fail once exported.
- `game_manager.gd` calls `change_scene("END")`, but `"END"` is not in `paths`.

## Target platforms
Web browser on desktop and mobile, through itch.io. The full analysis (features, advantages, limitations and justification) is in the one-page GDD.

**Technical adaptations:**
- Switch the renderer to *Compatibility*; shaders must be WebGL 2 compatible.
- "Press to start" screen to unlock audio.
- Tell left and right Shift apart with `InputEventKey.location`.
- Gamepad through the browser's Gamepad API; virtual touch gamepad on mobile.
- Landscape orientation, fullscreen button, and elements readable on small screens.
- Progress and controls saved to `user://` (on the web it is stored in the browser's storage).
