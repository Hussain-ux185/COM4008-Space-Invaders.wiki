Player 3 - Barrier System (Oluremi)


1. Requirement

The four green barriers protect the player from invader bullets. Both invader and player bullets damage the barriers gradually when they hit them.

2. Design

I used a python list 
Overview

The Barrier System provides protection for the player against incoming enemy bullets. It consists of four destructible barriers made from small green rectangular blocks. Both player and enemy bullets can damage the barriers.

Constants
BLOCK_SIZE = 5 – Size of each block.
DAMAGE_SIZE = 15 – Size of the damaged area.
BARRIER_Y = 480 – Vertical position of the barriers.
Barrier Class

The Barrier class manages barrier creation, collision detection, damage and drawing.

__init__() – Creates a barrier containing 6 rows and 16 columns (96 blocks).
hit() – Checks whether a bullet hits a block. If it does, nearby blocks within a 15 × 15 pixel area are removed.
draw() – Draws all remaining blocks in green.
Barrier Setup

Four barriers are created inside reset_game() at the following X positions:

96, 272, 448, 624

All barriers are positioned at Y = 480.

Collision Detection

The system checks both player and enemy bullets using barrier.hit(bullet).

If a bullet hits a barrier, the affected blocks are removed.
The bullet is also removed from its bullet list.
If there is no collision, the barrier remains unchanged.
Drawing

The game loops through all barriers and calls barrier.draw() to display the remaining blocks on screen.

Summary

The Barrier System adds destructible cover to the game. It protects the player from enemy fire while allowing both types of bullets to damage it. Using a class makes the system reusable, organised and easy to maintain.