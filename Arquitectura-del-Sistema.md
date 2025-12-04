# Diagrama de Componentes
En la siguiente figura se muestran los componentes lógicos del sistema y cómo se relacionan entre sí: cliente web, servidor web (NodeBridge) y servidor de juego (Broker Java).

<img width="906" height="612" alt="Diagrama Componentes" src="https://github.com/user-attachments/assets/fc4e8102-8a84-451f-8baf-fe9e088055f7" />

# Diagrama de Despliegue
Este diagrama muestra en qué nodo físico se ejecuta cada componente y qué protocolos se usan para comunicarlos (HTTP/WebSocket entre navegador y Node.js, TCP entre Node.js y el Broker Java).

<img width="997" height="617" alt="Diagrama Despliegue" src="https://github.com/user-attachments/assets/882fb20f-9362-44bd-9185-05ec5db1f49e" />

# Estilo arquitectónico: Event-Driven Architecture (EDA)

<img width="1007" height="510" alt="image" src="https://github.com/user-attachments/assets/254c2fa8-16d1-41c9-80c0-6403050cedf7" />

El proyecto utiliza un estilo arquitectónico orientado a eventos (EDA).  
En este estilo los componentes no se llaman directamente entre sí, sino que publican y consumen eventos. Cada evento describe algo que ocurrió en el sistema (por ejemplo: `JUGADOR_CONECTADO`, `PARTIDA_INICIADA`, `TURNO_CAMBIADO`, `FICHA_MOVIDA`, `VICTORIA`), y otros componentes reaccionan a esos eventos.

### Aplicación del EDA en el proyecto

En Parchis Web el flujo de eventos funciona así:

- El cliente web (HTML + `client.js`) envía eventos al servidor usando WebSocket, serializados como objetos `EventoPartida` en JSON (`SOLICITAR_REGISTRO`, `SOLICITAR_INICIO`, `SOLICITAR_TURNO`, etc.).
- El servidor web / NodeBridge (`server.js`) actúa como **dispatcher**: recibe los eventos WebSocket del navegador y los reenvía por **TCP** al **Broker Java**; cuando el Broker genera nuevos eventos, el NodeBridge los vuelve a enviar por WebSocket a todos los navegadores conectados.
- El **Broker Java** recibe los eventos (clase `EventoPartida`), actualiza el modelo (`Partida`, `Tablero`, `Jugador`, `Ficha`, `MotorReglas`) y **emite nuevos eventos** que describen el resultado (`PARTIDA_INICIADA`, `TURNO_CAMBIADO`, `FICHA_MOVIDA`, `CAPTURA`, `MOVIMIENTO_IMPOSIBLE`, etc.).
- El **cliente web** procesa esos eventos en `client.js::procesarEvento(...)` y actualiza la interfaz a través de `GameStateManager`, `BoardRenderer` y `PieceManager`.

Gracias a este enfoque, los componentes están **débilmente acoplados**: el cliente no conoce los detalles internos del Broker, solo envía/recibe eventos; el Broker no sabe cómo se dibuja el tablero, solo emite `EventoPartida`.

### Componentes principales y sus responsabilidades

| Componente                       | Responsabilidad principal                                                                 | Tecnología usada                                                                 |
|----------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Cliente Web (navegador)**     | Muestra la interfaz del jugador, gestiona pantallas (inicio, registro, lobby, juego), envía eventos de registro, inicio y turnos, y renderiza tablero y fichas. | HTML5, CSS, JavaScript (`index.html`, `GameStateManager.js`, `client.js`, `BoardRenderer.js`, `PieceManager.js`, `WebSocketClient.js`). |
| **Servidor Web / NodeBridge**   | Sirve los archivos estáticos del cliente, mantiene el **WebSocket server**, recibe eventos del navegador, los traduce y reenvía por TCP al Broker Java; también reenvía los eventos del Broker a todos los clientes conectados. | Node.js (`server.js`), Express, librería `ws` para WebSocket, módulo `net` para TCP. |
| **Servidor de juego (Broker)**  | Es el núcleo del juego: gestiona conexiones de clientes, mantiene la `Partida`, controla turnos, aplica las reglas con `MotorReglas`, lanza el `Dado` y genera `EventoPartida` que se difunden a todos los jugadores. | Java (`Broker`, `ProxyCliente`, `Partida`, `Tablero`, `Dado`, `MotorReglas`, `EventoPartida`, enums de estado). |
| **Gestor de partidas**          | Encapsula la lógica del estado de la partida: jugadores conectados, mínimo/máximo de jugadores, validación para iniciar (`iniciarPartidaBajoSolicitud`, `puedeIniciar`), control de turnos y detección de victoria. | Java (`Partida`, `ControladorTurno` y observadores de partida). |
| **Motor de reglas**             | Implementa las reglas detalladas del Parchis: movimientos válidos, salidas con 5, barreras, capturas, pasillos y meta. | Java (`MotorReglas`, `ReglaMovimientoBloqueos`, `ReglaPasilloYMeta`, `ReglaSacarConCinco`, etc.). |
