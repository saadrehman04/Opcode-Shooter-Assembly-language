# Opcode Shooter

Two-player platform shooter for MS-DOS, written in about 4,200 lines of 16-bit x86 assembly.

Both players share one keyboard. Drain your opponent's health to win a round. The first to win three rounds takes the match.

## Technical highlights

- **Graphics:** VGA mode 13h (320 × 200, 256 colours), written directly to video memory
- **Double buffering:** each frame is drawn off screen, then copied over with `REP MOVSW` to prevent flicker
- **Keyboard driver:** a custom INT 9h handler tracks 128 keys, so both players can press keys at the same time
- **Physics:** jumping, gravity and tile collision, with three maps
- **Power-ups:** shield, health and ultra items appear at random in open spaces

## Controls

| Action | Player 1 | Player 2 |
| :-- | :-- | :-- |
| Move | Left and Right arrows | A and D |
| Jump | Up arrow | W |
| Fire | K | F |

## Build and run

You need [DOSBox](https://www.dosbox.com). The assembler and linker are in `main/src`.

```bash
git clone https://github.com/saadrehman04/Opcode-Shooter-Assembly-language.git
```

In DOSBox, mount the source folder, using your own path:

```
mount c /path/to/Opcode-Shooter-Assembly-language/main/src
c:
masm input.asm;
masm map.asm;
masm player.asm;
masm bullets.asm;
masm powerups.asm;
masm main.asm;
link main.obj input.obj map.obj player.obj bullets.obj powerups.obj;
main.exe
```

## Source files

| File | Handles |
| :-- | :-- |
| `main.asm` | Startup, game loop, scoring and screen updates |
| `input.asm` | Keyboard interrupt handler |
| `player.asm` | Movement, collision and player sprites |
| `bullets.asm` | Shots, hits and damage |
| `map.asm` | Maps and tile drawing |
| `powerups.asm` | Item spawning and effects |

Built as a Computer Organization and Assembly Language course project.
