Welcome to the COM4008-Space-Invaders wiki!

# Player 1 – Alien System (Hussain)

## 1. Requirement

My assigned requirement was to develop the Alien System for the Space Invaders game.

The system needed to:
- Create three types of aliens.
- Move aliens from side to side.
- Allow aliens to shoot at the player randomly.
- Increase alien movement speed as aliens are destroyed.

## 2. Design

I used a Python list called `invaders` to store all the aliens.

Each alien is stored as a dictionary containing:
- `x`: The horizontal position.
- `y`: The vertical position.
- `type`: The alien type.

Nested for loops create three rows of eight aliens, giving 24 aliens in total.

## 3. Development

### Alien Creation

I used nested loops to create the alien formation.

### Alien Movement

I used a direction variable to control horizontal movement. When an alien reaches the screen boundary, the direction changes and all aliens move down.

### Random Shooting

I used `random.choice()` to select a random alien to shoot a bullet.

A timer controls how often aliens can shoot.

### Increasing Speed

I used the number of remaining aliens to calculate their movement speed. As aliens are destroyed, their movement speed increases.

### Alien Appearance

I implemented three different alien types using custom PNG sprites that I created myself using Piskel. Each row of aliens uses a different image, replacing the original coloured rectangles. This makes the aliens visually distinct, gives the game my own personal touch and improves its overall appearance.


<img width="1296" height="1000" alt="image" src="https://github.com/user-attachments/assets/cd1987f8-f383-44d7-9f69-f2096b007b5b" />




## 4. Testing

Testing was carried out to check that the Alien System worked correctly.

The following table shows the tests carried out to check that the Alien System meets its requirements.

The Alien System was developed to meet the four features in my assigned requirement.

| Test | Expected Result | Actual Result |
|---|---|---|
| Alien creation | 24 aliens appear in 3 rows of 8 | Tested (24 aliens successfully appeared) |
| Alien types | Each type has its own sprite | Tested (Three different alien sprites appeared) |
| Alien movement | Aliens move left and right | Tested (Aliens moved left and right) |
| Edge detection | Aliens reverse direction and move down | Tested (Aliens reversed direction and moved down) |
| Random shooting | Random aliens fire bullets | Tested (Aliens successfully fired bullets) |
| Increasing speed | Aliens move faster as they are destroyed | Tested (Aliens moved faster as their numbers decreased) |

## 5. Conclusion

The Alien System was successfully developed to meet the four assigned requirements. It creates three types of aliens, moves them from side to side, allows them to shoot randomly and increases their movement speed as their numbers decrease. Through this development, I gained experience using Python lists, dictionaries, nested loops, random functions and timers.