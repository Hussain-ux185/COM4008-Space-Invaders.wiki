# Player 2 – Combat and Collision System (Ramzy)

## 1. Requirement

My job was the combat part of the game: the player can shoot continuously, bullets can hit things, and the player has lives.

## 2. Design

The player and every bullet is a `pygame.Rect`. I keep the bullets in two lists, `player_bullets` and `enemy_bullets`. I also use `lives`, `score` and a `game_over` variable.

## 3. Development

I built it in four small steps, one file each in my folder.

1. **Movement:** the left and right keys move the player, and `clamp_ip()` keeps them on the screen.
2. **Shooting:** holding SPACE fires bullets. I limited it to 5 bullets at once and a 250 ms gap between shots, using `get_ticks()`.
3. **Hitting aliens:** I use `colliderect()` to check if a bullet touches an alien. If it does, the alien and bullet are removed and the score goes up by 10. I loop over a copy of the list so removing things doesn't cause problems.
4. **Enemy bullets and lives:** enemy bullets fall down the screen. If one hits the player, they lose a life and go back to the middle, and the enemy bullets are cleared. At 0 lives the game stops and shows GAME OVER.

## 4. Testing

**| Test **|                                        |**Expected **|                                                 |**Result |**

| Left and right keys                               | Player moves, stays on screen                                 | Pass    |
| Hold SPACE                                        | Max 5 bullets, short gap between shots                        | Pass    |
| Shoot an alien                                    | Alien disappears, score +10                                   | Pass    |
| Player hit                                        | Lives go down by 1, player respawns                           | Pass    |
| Lives reach 0                                     | GAME OVER shows and the game stops                            | Pass    |

Tested on 08/12/2026.
<img width="2212" height="1659" alt="Game-over" src="https://github.com/user-attachments/assets/b3fd9903-6f40-48d3-b0a8-ae3cee9ea742" />


## 5. Conclusion

My part covers continuous shooting, collisions and lives. I worked on the `feature/combat` branch and made pull request #11.


<img width="2212" height="1659" alt="Game-over" src="https://github.com/user-attachments/assets/21f6a265-4c16-4fb0-a7e3-62de9e52e436" />

