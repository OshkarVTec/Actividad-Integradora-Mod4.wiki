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
Image_name, Image, Sprites: Estos atributos son utilizados para colocar el sprite de cada _LightCycle_, permiten que al cambiar la dirección el sprite también cambie apuntando a la nueva dirección, igualmente cambiara en caso de que llegue a estrellarse, colocando en esta situación el Sprite de la explosión y finalmente se define mediante un _Rect_ la posición en la que se ira moviendo el Sprite desplazándolo.