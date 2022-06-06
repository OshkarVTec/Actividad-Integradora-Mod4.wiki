Dentro de la función main se encuentra un loop infinito que ejecuta las funciones del juego. 
En la primera sección se encuentra una función que lee el mensaje de UART y después se revisa si la letra coincide con alguno de los caracteres esperados.
```py
def main():
    while True:
        #UART buttons
        player2Button = ser.readline(ser.in_waiting)
        if (player2Button == b'w\r\n'):
            lightCycle2.movementUp()
            lightCycle2.movementRestriction(lightCycle2.direction)           
        if (player2Button == b's\r\n'):
            lightCycle2.movementDown()
            lightCycle2.movementRestriction(lightCycle2.direction)
        if (player2Button == b'a\r\n'):
            lightCycle2.movementLeft()
            lightCycle2.movementRestriction(lightCycle2.direction)
        if (player2Button == b'd\r\n'):
            lightCycle2.movementRight()
            lightCycle2.movementRestriction(lightCycle2.direction)
        #Keyboard control
```
Posteriormente se revisan los eventos de pygame. En específico se utiliza el evento que se genera cuando se termina la música para volverla a iniciar. El otro evento utilizado es KEYDOWN. Este evento se ejecuta cuando se presiona una tecla. Esto se implementó para poder mover los personajes desde el teclado.
```py
        for event in pygame.event.get():
            #Play the music again if it stops
            if event.type == MUSIC_END:
                    pygame.mixer.music.play()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_w:
                    lightCycle1.movementUp()
                    lightCycle1.movementRestriction(lightCycle1.direction)
                if event.key == pygame.K_s:
                    lightCycle1.movementDown()
                    lightCycle1.movementRestriction(lightCycle1.direction)
                if event.key == pygame.K_a:
                    lightCycle1.movementLeft()
                    lightCycle1.movementRestriction(lightCycle1.direction) 
                if event.key == pygame.K_d:
                    lightCycle1.movementRight()
                    lightCycle1.movementRestriction(lightCycle1.direction)
                  
                if event.key == pygame.K_i or player2Button == "w\r\n":
                    lightCycle2.movementUp()
                    lightCycle2.movementRestriction(lightCycle2.direction)           
                if event.key == pygame.K_k or player2Button == "s\r\n":
                    lightCycle2.movementDown()
                    lightCycle2.movementRestriction(lightCycle2.direction)
                if event.key == pygame.K_j or player2Button == "a\r\n":
                    lightCycle2.movementLeft()
                    lightCycle2.movementRestriction(lightCycle2.direction)
                if event.key == pygame.K_l or player2Button == "d\r\n":
                    lightCycle2.movementRight()
                    lightCycle2.movementRestriction(lightCycle2.direction)
```
Después se mueve cada personaje y se dibuja el rastro de luz de cada uno. Para el rastro se utiliza una función que dibuja cuadro por cuadro recorriendo el atributo body del personaje. 
```py
         # LightCycle movement
        lightCycle1.light()
        lightCycle2.light()
        for pos in lightCycle1.body:
            pygame.draw.rect(game_window, lightCycle1.color, pygame.Rect(pos[0], pos[1], cube_size, cube_size))
        for pos in lightCycle2.body:
            pygame.draw.rect(game_window, lightCycle2.color, pygame.Rect(pos[0], pos[1], cube_size, cube_size))
```
Las siguientes líneas revisan las colisiones con el rastro de luz propio, del contrincante o contra las paredes.
```py  
        # Game Over conditions LightCycle 1
        # 1 False - 2 True
        if lightCycle1.position[0] < 0 or lightCycle1.position[0] > window_x-cube_size:
            lightCycle1.explosion()
            gameOver(False)
        if lightCycle1.position[1] < 0 or lightCycle1.position[1]  > window_y-cube_size:
            lightCycle1.explosion()
            gameOver(False)
        # Game Over conditions LightCycle 2  
        if lightCycle2.position[0] < 0 or lightCycle2.position[0] > window_x-cube_size:
            lightCycle2.explosion()
            gameOver(True)
        if lightCycle2.position[1] < 0 or lightCycle2.position[1]  > window_y-cube_size:
            lightCycle2.explosion()
            gameOver(True)
        
         # Touching the lightbeam
        for block in lightCycle1.body[1:]:
            if lightCycle1.position[0] == block[0] and lightCycle1.position[1] == block[1]:
                lightCycle1.explosion()
                gameOver(False)
                break
            if lightCycle2.position[0] == block[0] and lightCycle2.position[1] == block[1]:
                lightCycle2.explosion()
                gameOver(True)
                break
        for block in lightCycle2.body[1:]:
            if (lightCycle2.position[0] == block[0]) and lightCycle2.position[1] == block[1]:
                lightCycle2.explosion()
                gameOver(True)
                break
            if lightCycle1.position[0] == block[0] and lightCycle1.position[1] == block[1]:
                lightCycle1.explosion()
                gameOver(False)
                break
```
Finalmente se actualizan los gráficos del juego.
```py  
        #//////////////////////////////////////////////////////////
        allsprites.update()
        game_window.blit(game_window, (0, 0))
        allsprites.draw(game_window)
        #//////////////////////////////////////////////////////////
        # Refresh game screen
        pygame.display.flip()
        # Frame Per Second /Refresh Rate
        fps.tick(cycle_speed)
```