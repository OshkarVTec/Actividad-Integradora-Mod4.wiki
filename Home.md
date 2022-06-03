```py
class boostObject(pygame.sprite.Sprite):
   def __init__(self, position, cube_size, image_name):
      pygame.sprite.Sprite.__init__(self) #call Sprite initializer
      self.position = position
      self.cube_size = cube_size
      self.image_name = image_name
      self.image = loadImage(self.imageName, -1)

   def generate(self):
      self.image = loadImage(self.image_name)
      game_window.fill(black)
      self.position = boostPosition()
```

```py
def boostPosition(Cycle1Body1, Cycle1Body2, Cycle2Body1, Cycle2Body2):
   x_position = random.randint(window_x * 5) % 5
   y_position = random.randint(window_y * 5) % 5
   pos = [0,0]
   while(x_position == Cycle1Body1) and (y_position == Cycle1Body2) or \
         (x_position == Cycle2Body1) and (y_position == Cycle2Body2):
            x_position = random.randint(window_x * 5) % 5
            y_position = random.randint(window_y * 5) % 5
            pos = [x_position, y_position]
   return pos
```