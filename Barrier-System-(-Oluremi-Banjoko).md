## Player 3 - Barrier System (Oluremi)


### 1. Requirement

The Barrier System provides protection for the player against incoming enemy bullets. It consists of four destructible barriers made from small green rectangular blocks. Both player and enemy bullets can damage the barriers.


### 2. Design

The barriers sit above the player and absorb bullets. Four are spaced evenly across the screen (x = 96, 272, 448, 624 at y = 480). A Barrier class has three methods: _init_ builds the blocks, hit() checks a bullet and removes damaged blocks, and draw() draws the remaining blocks in green.

* _init_: builds the blocks from the shape.
* hit(): checks a bullet and removes the damaged blocks.
* draw(): draws the remaining blocks in green.




### 3. Development

The following steps were implemented.

* Blocks: nested loops make a 16x6 grid of 5x5 pixels blocks.
* Collision: collidelist() finds which block a bullet touches, and returns -1 if it misses.
* Damage: a 15x15 area is centered on the hit block, and colliderect() removes every block inside it, taking a chunk out of the barrier.
* Bullets and reset: the same hit() works for player and enemy bullets, and the bullet is removed when it hits. Barriers are rebuilt in reset_game().




### 4. Unit Testing


**Barrier creation**

Expected Result: Four green barriers appear evenly spaced at the bottom, each made of a 6 x 16 grid of blocks.

Test Result:     Four green barriers successfully appeared at the correct positions. 

Pass/Fail:       Pass



**Player bullet collision**

Expected Result:   Blocks are removed where a player bullet hits, and the bullet disappears.

Test Result:       Blocks were removed at the impact point, and the player bullet was deleted.

Pass/Fail:         Pass



**Alien bullet collision**

Expected Result:     Blocks are removed when an alien bullet hits, and the bullet disappears.

Test Result:         Blocks were removed at the impact point, and the alien bullet was deleted.

Pass/Fail:           Pass



**Area damage**

Expected Result:       A 15 x 15-pixel area of blocks is removed around the hit.

Test Result:           A small chunk of blocks was removed around each impact.

Pass/Fail:             Pass



**Barrier erosion**

Expected Result:       The barriers deteriorate leaving gaps for bullets to pass through when hit.

Test Result:           Barriers eroded over repeated hits and bullets passed through the gaps.

Pass/Fail:             Pass



### 5. Conclusion

The Barrier System adds destructible cover to the game. It protects the player from enemy fire while allowing both types of bullets to damage it. Using a class makes the system reusable, organised and easy to maintain.