En el programa se usaron 2 _LightCycles_ por lo cual se decidió crear una clase para así poder manipular las 2 instancias correctamente, lo primero que se tenia que definir era el constructor con todos los atributos de la clase, estos serian inicializados posteriormente en el programa. 
```py
     def __init__(self, position, body, direction, change_to, color, hearts, cube_size, image_name, sprites):
      pygame.sprite.Sprite.__init__(self) #call Sprite initializer
      self.position = position
      self.body = body
      self.direction = direction
      self.change_to = change_to
      self.color = color
      self.hearts = hearts
      self.cube_size = cube_size
      self.image_name = image_name
      self.image, self.rect = loadImage(self.image_name,-1)
      self.sprites = sprites
```
LOs atributos realizan las siguientes opciones:
* Se inicializa el Sprite de cada _LightCycle_ con la funcion **pygame.Sprite**
* Position: 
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