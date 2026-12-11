# Canasta — Juego de cartas multijugador en Java

Implementación del juego de cartas **Canasta** para cuatro jugadores (dos equipos de dos), desarrollada en Java como trabajo práctico de Programación Orientada a Objetos (2025). El juego usa una arquitectura **Modelo-Vista-Controlador distribuida**: un servidor mantiene el estado de la partida y cada jugador se conecta desde su propio cliente mediante **Java RMI**, a través de la librería `LibreriaRMIMVC` de la UNLu. Cada jugador puede elegir jugar con una **vista gráfica** (cartas con imágenes) o una **vista de consola** (comandos de texto).

---

## Tabla de contenidos

1. [Requisitos](#requisitos)
2. [Ejecución](#ejecución)
3. [Estructura del proyecto](#estructura-del-proyecto)
4. [Arquitectura](#arquitectura)
5. [Modelo](#modelo)
6. [Controlador](#controlador)
7. [Vistas](#vistas)
8. [Reglas implementadas](#reglas-implementadas)
9. [Persistencia de puntajes](#persistencia-de-puntajes)
10. [Diagrama UML](#diagrama-uml)

---

## Requisitos

- **JDK 24 o superior** (el proyecto compila con `javac.source=24`).
- Librerías incluidas en `dist/lib/`:
  - `LibreriaRMIMVC.jar`: infraestructura cliente/servidor RMI y patrón Observer remoto (`ar.edu.unlu.rmimvc`).
  - `javafx.base.jar` y `javafx-swt.jar`: se usan solo por la clase `javafx.util.Pair`.
  - `AbsoluteLayout.jar`: layout de los formularios de NetBeans.
- (Opcional) **Apache NetBeans** para abrir el proyecto y editar los formularios `.form`.

## Ejecución

La partida necesita **un servidor y cuatro clientes**. Todos se conectan por defecto a `127.0.0.1:1234`.

### 1. Iniciar el servidor

```bash
cd dist
java -cp Canasta.jar MainServidor
```

### 2. Iniciar cuatro clientes

En cuatro terminales distintas:

```bash
cd dist
java -cp Canasta.jar MainCliente
```

Cada cliente abre un menú donde el jugador ingresa su **nombre** y elige la vista (**GRAFICO** o **CONSOLA**). La partida empieza automáticamente cuando se conecta el cuarto jugador.

> Se usa `-cp` en lugar de `-jar` porque el proyecto tiene dos puntos de entrada (`MainServidor` y `MainCliente`). Las dependencias de `dist/lib/` se cargan a través del `Class-Path` del manifest, así que la carpeta `lib/` debe estar junto a `Canasta.jar`.

### Jugar en red

Para jugar desde varias computadoras hay que modificar las constantes de `MainServidor.java` y `MainCliente.java`: `servidorHost` debe ser la IP de la máquina servidor y `clienteHost` la IP de cada cliente. El puerto del servidor es `1234` y el del cliente es `0` (lo asigna el sistema operativo).

### Desde el IDE

Abrir el proyecto en NetBeans, verificar que los `.jar` de `dist/lib/` estén en **Libraries** (las rutas de `nbproject/project.properties` apuntan a la máquina original) y ejecutar primero `MainServidor` y luego cuatro veces `MainCliente` con *Run File*.

## Estructura del proyecto

```
POO_2025_canasta/
├── src/
│   ├── MainServidor.java         # Punto de entrada del servidor
│   ├── MainCliente.java          # Punto de entrada de cada jugador
│   ├── Controlador/
│   │   └── Controlador.java      # Puente entre una vista y el modelo remoto
│   ├── Modelo/
│   │   ├── Canasta.java          # Fachada del juego (modelo observable remoto)
│   │   ├── AdminJugadores.java   # Equipos, jugadores, turnos y puntajes
│   │   ├── Equipo.java           # Combinaciones y cálculo de puntaje del equipo
│   │   ├── Jugador.java          # Jugador con su mano y estado
│   │   ├── Mano.java             # Cartas en mano
│   │   ├── Mazo.java             # Pila de robo (108 cartas)
│   │   ├── Descarte.java         # Pozo de descarte y su estado
│   │   ├── Combinacion.java      # Juego bajado (cartas del mismo valor)
│   │   ├── Carta.java            # Carta con color, palo, valor, puntaje y tipo
│   │   ├── CreadorCarta.java     # Fábrica de cartas según valor y palo
│   │   ├── Persistencia.java     # Lectura/escritura de puntaje.dat
│   │   ├── RegistroPuntajes.java # Registro serializable de un equipo
│   │   ├── Enum/                 # Color, Palo, Valor, Tipo y estados del juego
│   │   └── Interfaz/             # ICanasta, IControlador, IVista, ICarta, IEquipo...
│   ├── Vista/
│   │   ├── vistaMenu.java        # Menú inicial: nombre y tipo de vista
│   │   ├── VistaGrafica.java     # Mesa de juego con imágenes de cartas
│   │   ├── VistaConsola.java     # Vista de texto con comandos
│   │   ├── ValidadorEntrada.java # Parseo de comandos de la consola
│   │   └── PanelFondo.java       # JPanel con imagen de fondo
│   └── png/                      # Imágenes de cartas, dorso, fondo y avatar
├── dist/                         # Canasta.jar y dependencias
├── diagrama-uml-canasta*.drawio  # Diagramas UML (draw.io)
├── diagrama-uml-canasta-.jpg     # Diagrama UML exportado
└── puntaje.dat                   # Historial de puntajes (se genera al jugar)
```

## Arquitectura

El proyecto aplica **MVC** sobre **RMI**. El modelo vive en un único proceso servidor y es compartido por todos los jugadores; cada cliente tiene su propio controlador y su propia vista.

```mermaid
flowchart LR
    subgraph Servidor
        M[Canasta<br/>ObservableRemoto]
        M --> AJ[AdminJugadores]
        M --> MZ[Mazo]
        M --> DS[Descarte]
        AJ --> EQ[Equipo x2]
        EQ --> JG[Jugador x2]
        EQ --> CB[Combinacion]
    end

    subgraph Cliente[Cliente 1..4]
        V[IVista<br/>Gráfica o Consola] -- acciones --> C[Controlador]
        C -- refresca --> V
    end

    C -- "llamadas RMI<br/>(tomar, combinar, descartar...)" --> M
    M -. "notificarObservadores()<br/>→ actualizar()" .-> C
```

### Rol de cada capa

- **Modelo (`Canasta`)**: contiene todo el estado y las reglas. Extiende `ObservableRemoto` e implementa `ICanasta`, de modo que sus métodos se invocan de forma remota. Tras cada cambio relevante llama a `notificarObservadores()`.
- **Controlador (`Controlador`)**: implementa `IControladorRemoto` (para recibir notificaciones del servidor) e `IControlador` (la API que usan las vistas). Guarda la referencia al modelo remoto, a su vista y al jugador que representa.
- **Vista (`IVista`)**: muestra el estado consultando al controlador y traduce las acciones del usuario en llamadas a él. Nunca accede al modelo directamente.

Las interfaces de `Modelo/Interfaz` desacoplan las capas: las vistas trabajan con `ICarta`, `IEquipo`, `IJugador`, etc., en lugar de las clases concretas.

### Patrón Observer remoto

1. Al iniciarse, `Cliente.iniciar(controlador)` (de `LibreriaRMIMVC`) obtiene el modelo del servidor, se lo inyecta al controlador con `setModeloRemoto(...)` y lo registra como observador.
2. Cuando un jugador realiza una acción, el modelo actualiza su estado y llama a `notificarObservadores()`.
3. El servidor invoca `actualizar(...)` en **los cuatro controladores**. Cada uno revisa el estado del juego y le pide a su vista que se redibuje:
   - `CORRIENDO` → `vista.mostrarJuego()`
   - `FIN` → `vista.mostrarFin()`
   - si el compañero pidió retirarse → `vista.responderSolicitudRetiro()`

### Flujo de conexión

1. `MainServidor` crea `Canasta` (que crea dos equipos vacíos, el mazo y el descarte) y lo publica en `127.0.0.1:1234`.
2. `MainCliente` crea un `Controlador`, lo conecta al servidor y abre `vistaMenu`.
3. En el menú, al presionar **Jugar**, se crea la vista elegida, se asocia al controlador y se llama a `controlador.conectar(nombre)`.
4. El modelo crea un `Jugador`, lo asigna al primer equipo con lugar libre y le asigna el nombre.
5. Al conectarse el cuarto jugador, `validarCantidadJugadores()` dispara `iniciarJuego()`: se intercalan los turnos, se cargan los puntajes previos, se reparten las cartas, se da vuelta la primera carta del pozo y se notifica a todos.

## Modelo

| Clase | Responsabilidad |
|---|---|
| `Canasta` | Fachada del juego: recibe las acciones remotas, valida reglas (combinaciones, toma del pozo, reparto) y revisa las condiciones de fin después de cada acción. |
| `AdminJugadores` | Administra los equipos, la cola de turnos (`Queue<Jugador>`), el jugador y el estado del turno, el retiro y la comunicación con `Persistencia`. |
| `Equipo` | Guarda sus jugadores y combinaciones, calcula el puntaje parcial y final, el puntaje mínimo de primera bajada y el estado de retiro. |
| `Jugador` | Identificador, nombre, mano y estado (`ACTIVO`, `SOLICITUD`, `RETIRADO`). |
| `Mano` | Lista de cartas del jugador. |
| `Mazo` | `Stack<Carta>` con dos barajas francesas y cuatro comodines (108 cartas), mezclado al crearse. |
| `Descarte` | Pila del pozo y su estado (`INICIO`, `LIBRE`, `BLOQUEADA`, `CONGELADA`). |
| `Combinacion` | Cartas bajadas de un mismo valor, su puntaje y si forman canasta natural o mixta. |
| `Carta` / `CreadorCarta` | Carta y fábrica estática que le asigna color, puntaje y tipo (`NATURAL`, `COMODIN`, `TRES`) según su valor y palo. |

Las clases del modelo que viajan a los clientes (`Carta`, `Jugador`, `Equipo`, `Combinacion`, `Mano`) implementan `Serializable`, porque RMI las envía por copia.

### Estados del juego

```mermaid
stateDiagram-v2
    [*] --> ESPERA
    ESPERA --> CORRIENDO: se conecta el 4.º jugador
    CORRIENDO --> FIN: mazo vacío / equipo ≥ 5000 / mano vacía / equipo retirado
    FIN --> [*]
```

### Turno de un jugador

```mermaid
stateDiagram-v2
    [*] --> TOMAR_CARTA
    TOMAR_CARTA --> COMBINAR_DESCARTAR_CARTA: tomar del mazo o del pozo
    COMBINAR_DESCARTAR_CARTA --> COMBINAR_DESCARTAR_CARTA: combinar
    COMBINAR_DESCARTAR_CARTA --> TOMAR_CARTA: descartar (pasa al siguiente jugador)
```

Los turnos se intercalan entre equipos: primero juegan el primer jugador de cada equipo y luego los segundos.

## Controlador

`Controlador` es delgado: cada método delega en el modelo remoto y le pasa el jugador que representa cuando hace falta. Las cartas se identifican con un `Pair<Valor, Palo>`, porque las vistas trabajan con copias y el modelo debe encontrar la carta real en la mano del jugador. Por ejemplo:

- `tomar("MAZO" | "DESCARTE")` → `modelo.tomarMazo()` / `modelo.tomarDescarte()`
- `combinacion(pares)` → `modelo.formarCombinacion(pares)`
- `descartar(par)` → `modelo.descartar(par)`
- `solicitarRetiro()` / `responderRetiro(boolean)` → retiro del equipo

Si una acción no es válida, el modelo lanza una `RemoteException` con el motivo, y la vista lo muestra al usuario.

## Vistas

Ambas vistas implementan `IVista` y se eligen en tiempo de ejecución desde `vistaMenu`, por lo que en una misma partida pueden convivir jugadores con vista gráfica y de consola.

### Vista gráfica (`VistaGrafica`)

Mesa de juego en Swing con fondo, imágenes de cartas (`src/png`) y paneles para cada jugador y para las combinaciones propias y rivales.

- **Mano:** cada carta es un `JToggleButton` que guarda su valor y palo como propiedades del componente. Se seleccionan haciendo clic.
- **Mazo / Pozo:** al hacer clic se toma una carta del mazo o el pozo completo. El pozo congelado se dibuja con una carta cruzada.
- **Combinar:** baja las cartas seleccionadas.
- **Descartar:** descarta la única carta seleccionada.
- **Retirarse:** envía la solicitud de retiro al compañero, que la acepta o rechaza en un cuadro de diálogo.
- Se muestran el puntaje del equipo y el puntaje mínimo requerido para la primera bajada.

### Vista de consola (`VistaConsola`)

Ventana con un área de texto donde se imprime el estado (combinaciones, puntajes, cantidad de cartas del mazo, estado y tope del pozo, mano y turno) y un campo para escribir comandos. `ValidadorEntrada` se encarga de parsearlos:

| Momento | Comando | Ejemplo |
|---|---|---|
| Tomar carta | `MAZO` o `DESCARTE` | `MAZO` |
| Combinar | `COMBINAR [VALOR] [PALO] ...` | `COMBINAR K PICA K CORAZON DOS TREBOL` |
| Descartar | `DESCARTAR [VALOR] [PALO]` | `DESCARTAR SIETE DIAMANTE` |
| Durante el propio turno | `RETIRARSE` | `RETIRARSE` |
| Solicitud del compañero | `SI` o `NO` | `SI` |

Valores: `DOS`, `TRES`, `CUATRO`, `CINCO`, `SEIS`, `SIETE`, `OCHO`, `NUEVE`, `DIEZ`, `J`, `Q`, `K`, `A`, `JOKER`. Palos: `PICA`, `CORAZON`, `DIAMANTE`, `TREBOL`. El comodín se escribe `JOKER` seguido de cualquier palo.

## Reglas implementadas

### Mazo y valor de las cartas

Se juega con 108 cartas: dos barajas francesas de 52 cartas más 4 comodines.

| Carta | Tipo | Puntos |
|---|---|---|
| Joker | Comodín | 50 |
| 2 | Comodín | 20 |
| A | Natural | 20 |
| K, Q, J, 10, 9, 8 | Natural | 10 |
| 7, 6, 5, 4 | Natural | 5 |
| 3 rojo | Tres | 100 |
| 3 negro | Tres | 0 |

### Reparto y tres rojos

Cada jugador recibe 11 cartas. Los tres rojos nunca quedan en la mano: al recibirlos (en el reparto o al robar) se bajan automáticamente a una combinación de treses del equipo y se roba otra carta en su lugar.

### Combinaciones

- Una combinación nueva necesita **al menos 3 cartas del mismo valor**, con **al menos 2 naturales** y **como máximo 3 comodines**. No se pueden usar tres negros.
- A una combinación existente del equipo solo se le agregan cartas naturales de ese valor.
- La **primera bajada** del equipo debe alcanzar un puntaje mínimo que depende de su puntaje acumulado en partidas anteriores:

| Puntaje anterior | Mínimo para la primera bajada |
|---|---|
| 0 o menos | 15 |
| hasta 1500 | 50 |
| hasta 3000 | 90 |
| más de 3000 | 120 |

- Una combinación de 7 cartas es una **canasta**: **natural** si no tiene comodines, **mixta** si los tiene. Tener al menos una canasta habilita el retiro.

### Pozo de descarte

- Al comenzar se da vuelta una carta natural o un tres negro del mazo. El pozo pasa de `INICIO` a `LIBRE` cuando se realiza la primera bajada.
- Si se descarta un comodín o un tres con el pozo `LIBRE`, queda `BLOQUEADA`; el descarte siguiente lo deja `CONGELADA`.
- Para tomar el pozo, el equipo debe tener una combinación del valor del tope o el jugador debe poder formarla con su mano. Si está congelado, se necesitan dos naturales de ese valor en la mano.
- Quien toma el pozo se lleva todas sus cartas y se da vuelta una nueva carta del mazo.

### Fin de la partida y puntaje final

La partida termina cuando se cumple alguna de estas condiciones: el mazo queda vacío, un equipo alcanza 5000 puntos, un jugador se queda sin cartas o un equipo se retira (el compañero acepta la solicitud de retiro).

El puntaje final de cada equipo es la suma de:

- los puntos de sus combinaciones (más el puntaje de partidas anteriores),
- **500** por cada canasta natural y **300** por cada canasta mixta,
- **100** si el equipo se retiró,
- **400** extra si consiguió los cuatro tres rojos,

menos los puntos de las cartas que quedaron en las manos de sus jugadores. Si el equipo no bajó ninguna combinación, su puntaje también se resta. Gana el equipo con mayor puntaje final.

## Persistencia de puntajes

Al terminar la partida, `AdminJugadores.crearRegistros()` genera un `RegistroPuntajes` por equipo (nombres de sus dos jugadores y puntaje obtenido) y `Persistencia` lo guarda serializado en `puntaje.dat`, en el directorio de trabajo del servidor. Si la pareja ya existía, su puntaje se actualiza; los nombres se comparan sin distinguir mayúsculas ni orden.

Al iniciar una nueva partida, `lecturaEquipos()` busca la pareja de cada equipo en el archivo, carga su puntaje anterior y ajusta el mínimo de primera bajada según la tabla anterior. Así, los mismos jugadores pueden seguir acumulando puntos entre partidas.

## Diagrama UML

El diagrama de clases completo está en `diagrama-uml-canasta-2.drawio` (editable con [draw.io](https://app.diagrams.net/)) y exportado como imagen:

![Diagrama UML de Canasta](diagrama-uml-canasta-.jpg)
