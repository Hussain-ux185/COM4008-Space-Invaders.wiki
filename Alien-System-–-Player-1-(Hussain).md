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

I plan to create my own alien sprites to give each of the three alien types a unique appearance.

These sprites will replace the basic coloured rectangles currently used in the game. This will make the aliens more visually distinct.

## 4. Testing

Testing was carried out to check that the Alien System worked correctly.

The test results will be recorded below after testing the completed game.

## 5. Conclusion

The Alien System was developed to meet the four features in my assigned requirement.

## 4. Testing

The Alien System will be tested to make sure each feature works as expected.

| Test | Expected Result | Actual Result |
|---|---|---|
| Alien creation | 24 aliens appear in 3 rows of 8 | Tested |
| Alien types | Each type has its own sprite | To be tested |
| Alien movement | Aliens move left and right | Tested |
| Edge detection | Aliens reverse direction and move down | To be tested |
| Random shooting | Random aliens fire bullets | To be tested |
| Increasing speed | Aliens move faster as they are destroyed | To be tested |