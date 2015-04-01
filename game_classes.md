## class Character
The character class. Properties, which all characters should have.
### def collision_detect(self)
Checks if the character is colliding with the world.
### def rand_create_character(self)
Positions the character at a random position in the world.
### def pick_loot(self)
Picks loot.
### def display_inventory(self)
Prints out the inventory contents.

## class Enemy
Properties, which are related to enemies.

## class player
Properties, which are related to the player.
### def mine_block(self, mouse_click_pos)
Mines the block under mouse_click_pos.
### def shoot(self, mouse_click_pos, lifetime=30000, explode_size=3, color=(255, 255, 255))
Shoots at mouse_click_pos.
### def ft(self, mouse_pos)
Fires flamethrower.