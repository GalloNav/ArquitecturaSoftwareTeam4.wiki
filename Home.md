# Parchis

## Curso: Arquitectura de Software

## Equipo
- Jesús Sergio Aboytia  – ID 252037 – Rol: backend
- Ana Lucía Aguilar     – ID 94300  – Rol: backend
- Dulce María Hernández – ID 252538 – Rol: frontend
- Miguel Ernesto Leyva  – ID 252626 – Rol: backend
- José María Quiroz     – ID 252973 – Rol: backend

## Repositorios
`https://github.com/GalloNav/ArquitecturaSoftwareTeam4`
`https://github.com/MissCandyBerry/Parchis-Web.git`

## Descripción del proyecto

El proyecto implementa el juego **Parchís**, donde varios usuarios se conectan desde su navegador web para jugar una partida sincronizada.  
La arquitectura combina:

- **Servidor de juego en Java** (modelo, reglas y broker de red).
- **Cliente web en HTML/CSS/JavaScript** (interfaz gráfica y lógica de interacción).
- **Servidor puente en Node.js** (`server.js`) que traduce entre WebSocket (navegador) y TCP (broker Java).

El servidor central (Broker) administra a los jugadores conectados, valida reglas (salida con 5, barreras, casillas seguras, pasillos, meta, etc.), controla los turnos y difunde eventos (`EventoPartida`) a todos los clientes para mantener el tablero sincronizado.
