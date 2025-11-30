# Diagrama UML simple (clases: Modelo, Vista, Controlador)

<img width="830" height="401" alt="image" src="https://github.com/user-attachments/assets/f9a082c0-cd32-407d-a477-2912fa0b48d5" />

## ¿Qué clase(s) pertenecen al Modelo?

Las clases del Modelo son las encargadas de contener toda la lógica del juego:

- Partida  
- Jugador  
- Ficha  
- Tablero  
- Dado  
- ResultadoTurno

Estas clases manejan reglas, estados, posiciones, movimientos y validaciones.

## ¿Qué clase(s) pertenecen a la Vista?

La Vista incluye todos los elementos que el jugador puede ver e interactuar:

- index.html  
- GameStateManager.js  
- BoardRenderer.js  
- PieceManager.js

Estas clases se encargan de la interfaz gráfica, pantallas, animaciones y renderizado del tablero.

## ¿Qué clase(s) pertenecen al Controlador?

Los controladores coordinan la comunicación entre la Vista y el Modelo:

- ControladorTurno (Java)
- Broker (Java)
- client.js / WebSocketClient.js (JS)
- server.js (NodeBridge) [opcional incluirlo]

Se encargan de procesar acciones del jugador, actualizar el modelo
y enviar eventos a los clientes conectados.

## Justificación: ¿Cómo ayuda MVC a mantener bajo acoplamiento?

El patrón MVC separa claramente la lógica del juego, la interfaz y el flujo
de comunicación. Esto reduce el acoplamiento de las siguientes formas:

- La Vista no contiene reglas del juego; solo muestra información.
- El Modelo no depende de HTML/JS ni de ningún detalle visual.
- El Controlador traduce acciones del usuario en operaciones del modelo.
- Permite modificar la UI sin afectar la lógica del juego.
- Permite agregar reglas nuevas sin cambiar la interfaz.
- Aumenta la mantenibilidad y escalabilidad del sistema.
- Facilita las pruebas unitarias por capa (Modelo, Vista, Controlador).

Gracias a MVC, el sistema es modular, flexible y fácil de extender.
