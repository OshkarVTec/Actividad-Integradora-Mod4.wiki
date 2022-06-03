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