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
* Position: Es un atributo que recibe un array con 2 elementos, cada elemento representa una coordenada del actual header de cada _Lightcycle_.
* Body: Este atributo consiste en un array de la posición de cada cuadro de Luz dejado por la moto. Originalmente cada uno de estos elementos es el header pero se sobrescribe pasando a ser un elemento del cuerpo. 
* Direction: Este atributo describe la dirección actual que esta siguiendo la _LightCycle_.
* Change_to: Este atributo define la siguiente dirección a la que se desplazará la _LightCycle_, es mediante este atributo que se definira la siguiente dirección. Asimismo sirve para evitar movimientos que se consideran imposibles (por ejemplo que la dirección actual sea ir a la izquierda la _LightCycle_ no podría ir a la derecha).
* Image_name, Image, Sprites: Estos atributos son utilizados para colocar el sprite de cada _LightCycle_, permiten que al cambiar la dirección el sprite también cambie apuntando a la nueva dirección, igualmente cambiara en caso de que llegue a estrellarse, colocando en esta situación el Sprite de la explosión y finalmente se define mediante un _Rect_ la posición en la que se ira moviendo el Sprite desplazándolo.

## Funciones de Movimiento
Estas funciones permiten definir la nueva dirección de la _LightCycle_, estos valores posteriormente definirán el cambio de dirección.
```py
 def movementRight(self):
        self.change_to = 'RIGHT'
    def movementLeft(self):
      self.change_to = 'LEFT'
    def movementUp(self):
      self.change_to = 'UP'   
    def movementDown(self):
      self.change_to = 'DOWN'
```
## Funciones de restricción
Estas funciones limitan los movimientos que no se consideran permitidos, estos movimientos consisten cuando la _LightCycle_ va en cierta dirección y el jugador busca cambiar la dirección a la dirección contraria que se encuentra apuntando, se limitan todos estos casos manteniendo la misma dirección en caso de que se quiera cambiar con un movimiento no permitido.

```py
    def movementRestriction(self, direction):
      if self.change_to == 'UP' and self.direction != 'DOWN':
          self.direction = 'UP'
          self.rect.midtop = (self.position[0]+4, self.position[1])
      if self.change_to == 'DOWN' and self.direction != 'UP':
          self.direction = 'DOWN'
          self.rect.midbottom = (self.position[0]+4, self.position[1]+6)
      if self.change_to == 'LEFT' and self.direction != 'RIGHT':
          self.direction = 'LEFT'
          self.rect.midleft = (self.position[0], self.position[1]+18)
      if self.change_to == 'RIGHT' and self.direction != 'LEFT':
          self.direction = 'RIGHT'
          self.rect.midright = (self.position[0]-22, self.position[1]+14)
```

## Función de creación de Luz
En esta función se determina que sprite será el que aparecerá en pantalla, esto depende de la dirección que tenga la _LightCycle_, igualmente dependiendo de la dirección se moverá la coordenada de posición correspondiente (por ejemplo, si se mueve a la derecha entonces la coordenada de posición x o self.position[0] tendrá un incremento de movimiento (+=movementSize), otro caso es cuando avanza hacia abajo, en este caso la coordenada de posición y o self.position[1] tendrá un incremento de movimiento haciendo que la posición del _header_ descienda).

Posteriormente se inserta un nuevo elemento a la lista de body, este nuevo elemento se convertirá en el nuevo _header_ de la lista con las nuevas coordenadas de posición asignadas mientras que el _header_ anterior se volverá parte del cuerpo finalmente se establece el tipo de movimiento que se generará en los ejes x y y, este movimiento es necesario ya que es este el que definirá el movimiento del sprite para que así su posición pueda ser la misma que la del _header_.

Finalmente se indica el nuevo sprite a utilizar, dependiendo de la dirección que lleve, asimismo se asigna su nueva posición usando la linea **self.rect.move** en el que lops parametros será el movimiento que definimos anteriormente (movementX y movementY).
```py
 def light(self):
        movementSize = 5
        if self.direction == 'UP':
            self.image_name = self.sprites[0]
            self.position[1] -= movementSize
            self.body.insert(0, list(self.position))
            movementX = 0
            movementY = -movementSize  
        if self.direction == 'DOWN':
            self.image_name = self.sprites[2]
            self.position[1] += movementSize
            self.body.insert(0, list(self.position))
            movementX = 0
            movementY = movementSize    
        if self.direction == 'LEFT':
            self.image_name = self.sprites[3]
            self.position[0] -= movementSize
            self.body.insert(0, list(self.position))
            movementX = -movementSize
            movementY = 0     
        if self.direction == 'RIGHT':
            self.image_name = self.sprites[1]
            self.position[0] += movementSize
            self.body.insert(0, list(self.position))
            movementX = movementSize
            movementY = 0 
        self.image = loadImage(self.image_name)
        newpos = self.rect.move((movementX, movementY))
        self.rect = newpos
        game_window.fill(black)
```

## Función Explosión
Esta función se ejecuta en caso de que alguna de las _LightCycles_ llegue a una condición de Game Over como lo serian que se estrelle con el limite del mapa o que se estrelle con su propia luz. Cuando ocurre esto entonces se reproduce el sonido de explosión, se modifica el sprite del objeto cambiandolo por un sprite de una explosión, de la misma manera se establece la posición en la que aparecerá este sprite, la ventana se cambia a color negro para asi dar un efecto de _reset_, se actualizan todos los sprites y se reinicia la pantalla de juego.

```py
    def explosion(self):
        explosion_sound.play()
        self.image = loadImage('ExplosionImage.png')
        newpos = self.rect.move((0, 0))
        self.rect = newpos
        game_window.fill(black)
        allsprites.update()
        game_window.blit(game_window, (0, 0))
        allsprites.draw(game_window)
        # Refresh game screen
        pygame.display.flip()
```