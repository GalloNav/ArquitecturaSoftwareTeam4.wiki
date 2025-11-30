
# Diagrama de clases UML del modelo

<img width="976" height="673" alt="image" src="https://github.com/user-attachments/assets/e241a966-addb-4164-9b75-a3b3334339ab" />

El siguiente diagrama muestra las clases principales del **modelo de dominio del juego Parchis**:

- `Partida`
- `Jugador`
- `Ficha`
- `Tablero`
- `Dado`
- `ResultadoTurno`
- `EventoPartida`

---

## Atributos y métodos clave de cada clase

### `Partida`

**Atributos principales**

- `id : String`  
- `jugadores : List<Jugador>`  
- `tablero : Tablero`  
- `dado : Dado`  
- `jugadorActual : Jugador`  
- `estadoPartida : EstadoPartida`  

**Métodos clave**

- `agregarJugador(jugador: Jugador) : boolean`  
- `removerJugador(jugador: Jugador) : boolean`  
- `iniciarPartidaBajoSolicitud() : boolean`  
- `iniciarPartida() : boolean`  
- `terminarPartida(motivo: String) : void`  
- `siguienteTurno() : void`  
- `notificarCambioTurno() : void`  
- `notificarEvento(e: EventoPartida) : void`  
- `getJugadores() : List<Jugador>`  
- `getTablero() : Tablero`  
- `getDado() : Dado`  

> **Rol:** Coordina toda la lógica de la partida: alta de jugadores, inicio, fin y rotación de turnos.

---

### `Jugador`

**Atributos principales**

- `id : int`  
- `nombre : String`  
- `color : Color`  

**Métodos clave**

- `getId() : int`  
- `getNombre() : String`  
- `getColor() : Color`  
- `seleccionarFicha(idFicha: int) : Ficha`  
- `getFichasEnMeta() : int`  

> **Rol:** Representa a un jugador humano, su identidad y su color de fichas.

---

### `Ficha`

**Atributos principales**

- `id : int`  
- `color : Color`  
- `posicion : int`  

**Métodos clave**

- `getId() : int`  
- `getColor() : Color`  
- `getPosicion() : int`  
- `setPosicion(p: int) : void`  
- `estaEnBase() : boolean`  
- `estaEnMeta() : boolean`  
- `estaEnPasillo() : boolean`  
- `getIndicePasillo() : int`  
- `volverACasa() : void`  

> **Rol:** Modela el estado individual de una ficha (base, anillo, pasillo o meta).

---

### `Tablero`

**Atributos principales**

- `casillas : List<Casilla>`  

**Métodos clave**

- `inicializarTablero() : void`  
- `movimientoLegal(j: Jugador, f: Ficha, pasos: int) : boolean`  
- `calcularNuevaPosicion(f: Ficha, pasos: int) : int`  
- `esSegura(pos: int) : boolean`  
- `esBarrera(pos: int) : boolean`  
- `hayRivalSolo(pos: int, color: Color) : boolean`  
- `buscarRivalEn(pos: int, color: Color) : Ficha`  
- `casillaSalida(color: Color) : int`  
- `esCasillaInicio(pos: int, color: Color) : boolean`  
- `avanzarEnPasillo(f: Ficha, pasos: int) : int`  
- `puedeEntrarMeta(f: Ficha, pasos: int) : boolean`  

> **Rol:** Encapsula todas las reglas espaciales del tablero: salidas, pasillos, casillas seguras, barreras y meta.

---

### `Dado`

**Método clave**

- `lanzar() : int`  

> **Rol:** Genera un valor entero aleatorio entre 1 y 6 para cada turno.

---

### `ResultadoTurno`

**Atributos principales**

- `exito : boolean`  
- `mensaje : String`  
- `turnoExtra : boolean`  
- `huboCaptura : boolean`  
- `valorDado : Integer`  

**Métodos clave**

- `isExito() : boolean`  
- `getMensaje() : String`  
- `isTurnoExtra() : boolean`  
- `getValorDado() : Integer`  

> **Rol:** Devuelve al controlador el resultado de intentar ejecutar un movimiento (éxito, mensaje, si hay turno extra, etc.).

---

### `EventoPartida`

**Atributos principales**

- `tipoEvento : TipoEvento`  
- `jugadorAfectado : Jugador`  
- `fichaAfectada : Ficha`  
- `valorDado : int`  
- `posicionAnterior : int`  
- `posicionNueva : int`  
- `mensaje : String`  

**Métodos clave**

- `getTipoEvento() : TipoEvento`  
- `getJugadorAfectado() : Jugador`  
- `getFichaAfectada() : Ficha`  
- `getMensaje() : String`  

> **Rol:** Es el mensaje de dominio que viaja hacia el Broker/cliente para notificar cambios (movimientos, capturas, victoria, etc.).

---

## Relaciones entre clases

- **`Partida` – `Jugador`**
  - Relación de asociación *uno a muchos* (`Partida` contiene una `List<Jugador>`).
  - Un objeto `Partida` administra a todos los jugadores registrados.

- **`Partida` – `Tablero`**
  - `Partida` **compone** un `Tablero`. El tablero sólo existe en el contexto de una partida.

- **`Partida` – `Dado`**
  - `Partida` **agrega** un `Dado`, usado para sortear el valor de cada turno.

- **`Jugador` – `Ficha`**
  - Asociación implícita: cada jugador posee 4 fichas de su color.
  - La relación se materializa a través de las estructuras en `Partida` y los métodos como `seleccionarFicha`.

- **`Tablero` – `Ficha`**
  - `Tablero` usa `Ficha` para calcular posiciones y validar movimientos (`movimientoLegal`, `calcularNuevaPosicion`, `avanzarEnPasillo`, etc.).

- **`Partida` – `ResultadoTurno`**
  - `Partida` y el `ControladorTurno` producen un `ResultadoTurno` al procesar cada jugada.

- **`Partida` – `EventoPartida`**
  - `Partida` genera `EventoPartida` para notificar acciones relevantes (ficha movida, captura, victoria, cambio de turno).

> En conjunto, estas asociaciones permiten que el modelo represente coherentemente el estado del juego y sus transiciones.

---

## Reglas de negocio implementadas

Algunas de las reglas de negocio más importantes modeladas en estas clases son:

1. **Salida de base con 5**
   - Una ficha que está en base (`ficha.estaEnBase() == true`) sólo puede salir al anillo si el valor del dado es **5**.
   - La casilla de salida se obtiene con `tablero.casillaSalida(color)`.

2. **No se puede mover si está en meta**
   - Si `ficha.estaEnMeta() == true`, los métodos de movimiento no permiten avanzar más.
   - `movimientoLegal` devuelve `false` para fichas en meta.

3. **Validación de movimientos**
   - Antes de mover una ficha, `Tablero.movimientoLegal(j, f, pasos)` verifica:
     - Que la nueva posición esté dentro del recorrido permitido.
     - Que no se viole ninguna regla de barreras o pasillos.
     - Que el número de pasos sea compatible con entrar al pasillo o meta.

4. **Casillas seguras y barreras**
   - `esSegura(pos)` indica si una casilla es segura (no se puede capturar).
   - `esBarrera(pos)` indica si hay una barrera (dos fichas del mismo color), que:
     - No puede ser saltada por otras fichas.
     - Bloquea el paso por esa casilla.

5. **Captura de rivales**
   - Si al avanzar la ficha cae en una casilla donde `hayRivalSolo(pos, color)` es verdadero, se produce una **captura**:
     - `buscarRivalEn(pos, color)` devuelve la ficha rival.
     - La ficha capturada usa `volverACasa()` y regresa a la base.
     - `ResultadoTurno.huboCaptura` se marca en `true` y puede conceder turno extra según las reglas del juego.

6. **Entrada al pasillo y meta**
   - `esCasillaInicio(pos, color)` y `avanzarEnPasillo(f, pasos)` controlan la entrada al pasillo de color cuando la ficha ha completado la vuelta.
   - `puedeEntrarMeta(f, pasos)` verifica si, con los pasos actuales, la ficha llega exactamente a meta.
   - Si no se puede llegar exactamente, el movimiento se considera ilegal.

7. **Turno extra**
   - De acuerdo a la lógica del juego, `ResultadoTurno.turnoExtra` se marca en `true` cuando se cumple una condición especial (por ejemplo, captura o algún valor del dado).
   - La clase `Partida` y el `ControladorTurno` utilizan este indicador para decidir si el turno pasa al siguiente jugador o se repite.

8. **Inicio y fin de partida**
   - `iniciarPartidaBajoSolicitud()` e `iniciarPartida()` verifican que existan jugadores suficientes y que los colores no estén repetidos.
   - `terminarPartida(motivo)` cambia el `estadoPartida` y genera un `EventoPartida` de tipo fin de partida (victoria, abandono, error, etc.).

Estas reglas, distribuidas entre `Partida`, `Tablero`, `Ficha`, `Jugador` y `ResultadoTurno`, constituyen el **núcleo de negocio** del juego Parchis y garantizan que la simulación respete las normas del tablero físico.
