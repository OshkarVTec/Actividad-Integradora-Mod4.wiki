Se utilizaron funciones auxiliares para la ejecución, las cuales son las siguientes:
La función start muestra la pantalla de presentación y llama a la función playAgain, que será explicada más adelante.
```py

def start():
    my_font = pygame.font.SysFont('liberationsans', 30)
    my_font2 = pygame.font.SysFont('liberationsans', 20)
    title_font = pygame.font.SysFont('liberationsans', 200)
    #Title
    title = title_font.render('T R O N', True, cycle1_color)
    title_rect = title.get_rect()
    title_rect.midtop = (window_x//2, window_y//5 + 10)
    frame1 = Rect(0, 0, 760, 255)
    frame1.midtop = (window_x//2, window_y//5)
    frame2 = Rect(0, 0, 740, 235)
    frame2.midtop = (window_x//2, window_y//5 + 10)
    pygame.draw.rect(game_window, cycle1_color, frame1)
    pygame.draw.rect(game_window, black, frame2)
    game_window.blit(title, title_rect)
    #"Press r"
    press_key_text = my_font.render('PRESS r TO START', True, white)
    press_rect = press_key_text.get_rect()
    press_rect.midtop = (window_x//2, window_y - window_y // 3)
    game_window.blit(press_key_text, press_rect)
    #Authors
    text = my_font2.render('Hand-coded with love by:', True, white)
    text_rect = text.get_rect()
    text_rect.midtop = (window_x//2, window_y - window_y // 4)
    game_window.blit(text, text_rect)
    text = my_font.render('DIEGO GARCIA            OSKAR VILLA', True, white)
    text_rect = text.get_rect()
    text_rect.midtop = (window_x//2, window_y - window_y // 5)
    game_window.blit(text, text_rect)
    #Display
    pygame.display.flip()
    playAgain()

 
```
La función gameOver ocurre cuando uno de los jugadores muere. Esta reinicia las posiciones y actualiza las vidas de cada jugador.
``` py 
def gameOver(looser):
    time.sleep(1)
    cycle1_position = [window_x/2, 50]
    cycle2_position = [window_x/2, window_y - 50]
    cycle1_body = [[window_x/2, 50],[window_x/2, 50 - lightCycle1.cube_size]]
    cycle2_body = [[window_x/2, window_y - 50],[window_x/2, window_y - 50 + lightCycle1.cube_size]]
    cycle1_direction = 'DOWN'   #Initial Direction
    cycle2_direction = 'UP'     #Initial Direction
    if looser:
        lightCycle2.hearts -= 1
    else:
        lightCycle1.hearts -= 1
    IntegradoraMod4OLED.displayOLED(lightCycle1.hearts, lightCycle2.hearts)
    if (lightCycle2.hearts == 0):
        winner(False) #False = player 1 winner
    if (lightCycle1.hearts == 0):
        winner(True) #True = player 2 winner
    #Respawn position
    lightCycle1.rect.x = cycle1_position[0]-cube_size
    lightCycle1.rect.y = cycle1_position[1]
    lightCycle2.rect.x = cycle2_position[0]-cube_size
    lightCycle2.rect.y = cycle2_position[1]
    lightCycle1.updateCycle(cycle1_position, cycle1_body, cycle1_direction, cycle1_direction)
    lightCycle2.updateCycle(cycle2_position, cycle2_body, cycle2_direction, cycle1_direction)
    
```
La función playAgain se ejecuta infinitamente hasta que recibe una tecla para volver a jugar o para salir. También se utiliza al iniciar el juego. También se revisa si termina la canción para iniciarla de nuevo.
```py
def playAgain():
    while(1):
        for event in pygame.event.get():
            if event.type == MUSIC_END:
                pygame.mixer.music.play()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_r:
                    return
                if event.key == pygame.K_q:
                    pygame.quit()
                    quit()
 
```
La función winner se ejecuta cuando alguno de los jugadores se queda sin vida. Esta muestra una imagen y un texto que indica al ganador, y llama a la función playAgain.
```py
def winner(player):
    my_font = pygame.font.SysFont('liberationsans', 70)
    my_font2 = pygame.font.SysFont('liberationsans', 30)
    game_window.fill(black)
    if player:
        image = pygame.image.load('endOrange.jpg')
        image = pygame.transform.flip(image,1,0)
        #image = pygame.transform.scale(image,(window_x,window_y))
        game_window.blit(image,(0,0))
        pygame.display.update()
        gameOver_surface = my_font.render('PLAYER 2 WINS', True, cycle2_color)
    else:
        image = pygame.image.load('endBlue.jpg')
        #image = pygame.transform.scale(image,(window_x,window_y))
        game_window.blit(image,(0,0))
        pygame.display.update()
        gameOver_surface = my_font.render('PLAYER 1 WINS', True, cycle1_color)
    
    gameOver_rect = gameOver_surface.get_rect()
    gameOver_rect.midtop = (window_x - window_x//3 ,  window_y//7)
    game_window.blit(gameOver_surface, gameOver_rect)
    press_key_text = my_font2.render('PRESS r TO PLAY AGAIN OR q TO QUIT', True, white)
    press_rect = press_key_text.get_rect()
    press_rect.midtop = (window_x - window_x//3, window_y//7 + 70)
    game_window.blit(press_key_text, press_rect)
    pygame.display.flip()
    
    playAgain()      
    lightCycle1.hearts = 3
    lightCycle2.hearts = 3
    IntegradoraMod4OLED.displayOLED(lightCycle1.hearts, lightCycle2.hearts)
    #pygame.quit()
    #quit()

```
Antes de iniciar el main loop se definen las funciones callback, que se ejecutan cuando se presiona un botón conectado a GPIO, las cuales actualizan el movimiento del jugador 1.
```py
def button1_callback(channel):
    lightCycle1.movementUp()
    lightCycle1.movementRestriction(lightCycle1.direction)
def button2_callback(channel):
    lightCycle1.movementLeft()
    lightCycle1.movementRestriction(lightCycle1.direction)
def button3_callback(channel):
    lightCycle1.movementDown()
    lightCycle1.movementRestriction(lightCycle1.direction) 
def button4_callback(channel):
    lightCycle1.movementRight()
    lightCycle1.movementRestriction(lightCycle2.direction)

```
También se inician los objetos de los jugadores.
```py
lightCycle1 = lightCycle(cycle1_position, cycle1_body, cycle1_direction, cycle1_direction, cycle1_color, 3, cube_size, cycle1_sprites[2], cycle1_sprites)
lightCycle2 = lightCycle(cycle2_position, cycle2_body, cycle2_direction, cycle1_direction, cycle2_color, 3, cube_size, cycle2_sprites[0], cycle2_sprites)

```
En esta sección se crean los rectángulos para los sprites.
```py
#/////////////////////////////////////////////////////////////////////
allsprites = pygame.sprite.RenderPlain((lightCycle1, lightCycle2))
#Starting positions
lightCycle1.rect.x = cycle1_position[0]-cube_size
lightCycle1.rect.y = cycle1_position[1]
lightCycle2.rect.x = cycle2_position[0]-cube_size
lightCycle2.rect.y = cycle2_position[1]

```
También se añade la detección de eventos para poder ejecutar los callbacks.
```py
#/////////////////////////////////////////////////////////////////////
#Event detection for GPIO
GPIO.add_event_detect(btn1,GPIO.FALLING,callback=button1_callback) #Button pressed event
GPIO.add_event_detect(btn2,GPIO.FALLING,callback=button2_callback) #Button pressed event
GPIO.add_event_detect(btn3,GPIO.FALLING,callback=button3_callback) #Button pressed event
GPIO.add_event_detect(btn4,GPIO.FALLING,callback=button4_callback) #Button pressed event```