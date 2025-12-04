# a. Patrón MVC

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
- server.js (NodeBridge)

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

# b. Patrón Dispatcher (Front Controller)

<img width="1012" height="721" alt="image" src="https://github.com/user-attachments/assets/585cbfa1-2ebe-42da-a3c5-2d1c4c3c7648" />

### Descripción del componente Dispatcher o FrontController

En este proyecto, el patrón **Dispatcher / FrontController** está implementado en el módulo **server.js** (Node.js), el cual actúa como el **punto único de entrada y distribución** de todos los eventos generados por los jugadores.

El Dispatcher:

- Recibe todos los mensajes WebSocket enviados desde los clientes web.
- Interpreta su tipo (`REGISTRO`, `TIRAR_DADO`, `MOVER_FICHA`, etc.).
- Reenvía el evento al **Broker Java** mediante una conexión TCP.
- Recibe las respuestas del servidor de juego y las reenvía al/los clientes correspondientes.
- Asegura que *toda la comunicación* pase por un único componente centralizado.

Este patrón evita que el cliente web se comunique directamente con la lógica del juego, manteniendo un flujo controlado y seguro.

---

### Ejemplo de uso

**Caso: “Cuando un jugador hace clic en *Lanzar Dado*…”**

1. El jugador presiona el botón **Lanzar Dado** en la interfaz web.
2. `client.js` envía un mensaje WebSocket al servidor:

   ```json
   { "tipo": "TIRAR_DADO" }

3. El mensaje llega a server.js, el Dispatcher.

4. El Dispatcher identifica el tipo de evento y lo reenvía al Broker Java por TCP:

   TIRAR_DADO | idJugador

5. El Broker ejecuta la lógica del turno y genera un EventoPartida.

6. El Broker devuelve la respuesta a través de TCP hacia Node.js.

7. Node.js reenvía la respuesta por WebSocket al jugador o a todos los jugadores:
   
   ```json
   { "tipo": "DADO_RESULTADO", "valor": 5 }

`client.js` actualiza la interfaz:

- GameStateManager coordina la acción.

- BoardRenderer muestra el valor del dado.

- PieceManager prepara el movimiento de fichas.

El Dispatcher controla todo el flujo, actuando como intermediario oficial entre vista y modelo.

## Beneficios del Patrón Dispatcher

### 1. Centralización

- Todos los mensajes entrantes y salientes pasan por un solo archivo (server.js).

- El mantenimiento es más fácil y la arquitectura es más limpia.

- Permite agregar validaciones, logs, filtros o reglas sin modificar múltiples módulos.

### 2. Seguridad

El Dispatcher puede validar:

- Que el jugador esté registrado.

- Que no envíe acciones fuera de su turno.

- Que el mensaje tenga el formato correcto.

Además, evita que la vista interactúe directamente con el modelo del juego.

### 3. Trazabilidad

- Todo evento queda registrado en un único punto.

- Facilita la detección de errores en la comunicación.

- Permite auditorías completas de turnos, acciones y comportamientos sospechosos.

- Mantiene logs consistentes y fáciles de analizar.