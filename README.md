# truco

Truco argentino para [Runik](https://github.com/nextsigner/runik): 2 jugadores, con flor o sin flor,
cada uno en su celular (o en otra ventana de Runik), conectados por el servidor
[jsonwss](https://github.com/nextsigner/jsonwss).

**Requiere Runik con QtWebSockets.** Si Runik tiene Qt Text to Speech, los
cantos se dicen en voz alta ("¡Truco!", "¡Quiero!", "Juan juega el 7 de espada").

## Cómo jugar sin compu (servidor en el celular)

1. Los dos celulares en la misma Wi-Fi (o uno con el punto de acceso prendido y el otro conectado a él).
2. Uno toca **Crear servidor y mesa en este celular**. Su celular pasa a ser el servidor
   (un `WebSocketServer` en el puerto 8765) y en pantalla aparece su IP, por ejemplo
   `192.168.0.50`. También se ve en el **Menú**.
3. El otro pone esa IP en **Servidor** (alcanza con `192.168.0.50`, el puerto 8765 se
   agrega solo), el mismo nombre de mesa, y toca **Unirme a la mesa**.

El servidor del celular hace lo mismo que jsonwss: rebota cada JSON a los de la misma mesa.
Si el que creó el servidor sale de la partida o cierra la app, el servidor se apaga.

## Cómo jugar con jsonwss

1. Que jsonwss esté corriendo (por ejemplo en `192.168.1.12`, puerto 8765).
2. En Runik abrí `https://github.com/nextsigner/truco`.
3. Poné el servidor (`ws://192.168.1.12:8765`), tu nombre y un nombre de mesa (por ejemplo `1`).
   El que crea la mesa elige a cuántos puntos, si es **con flor o sin flor** y si la
   falta envido es **a una falta o a dos faltas**.
4. Uno toca **Crear mesa en jsonwss**. El otro pone **la misma mesa** y toca **Unirme a la mesa**.
5. Cuando están los dos, se reparte solo.

- Tocá una carta para jugarla (las que se pueden jugar tienen borde amarillo).
- Los botones de abajo muestran **solo lo que se puede hacer en ese momento**:
  Envido, Real envido, Falta envido, Truco / Retruco / Vale cuatro, Quiero,
  No quiero y Me voy al mazo.
- Debajo de tus cartas se ve tu envido (o tu flor, si tenés).
- **Tanteador con fósforos**: cada cuadrado son 5 puntos (4 lados y la diagonal).
  En el partido a 30, una raya separa las malas de las buenas.
- En la mesa, el borde verde marca qué carta ganó cada baza y el amarillo, las pardas.
- **Menú**: voz sí/no, cartas con dibujo o simples y grandes, historial de la
  mano, empezar partida nueva (solo el que creó la mesa) y **Abandonar partida**.
- **Abandonar partida** pide confirmación. El rival recibe un aviso grande (y en voz
  alta) de que su oponente abandonó y gana la partida. Si el que se queda es el
  que creó la mesa, puede esperar a otro rival en la misma mesa.
- Si se corta la conexión, se reconecta sola. Si el que creó la mesa cierra la
  app, al volver a crear la mesa (con el mismo botón y el mismo nombre) se retoma la partida.
- Un tercero que entra a una mesa llena queda mirando.

## Modo accesibilidad (modo exploración, como hegel y aristoteles)

En el inicio y en el **Menú** está el botón **Modo accesibilidad: Sí / No** (queda guardado).
Mientras no se toque, se activa solo si TalkBack está prendido.

Con el modo accesibilidad activado se prende el **modo exploración** (`Exploracion.qml`, el mismo de hegel):
- **Pasar un dedo por la pantalla**: dice qué hay debajo. Un marco naranja muestra el elemento
  y abajo aparece lo que se dijo. Se leen las cartas ("Tu carta 1 de 3: 1 de basto"), el rival
  ("Nico, es mano, le quedan 2 cartas"), cada baza ("Primera baza: Vos jugaste el 7 de espada,
  Nico jugó el 3 de oro. La ganó Nico"), tu envido, el tanteador, el turno, los botones y los campos.
- **Doble toque**: activa lo que está debajo (juega la carta, aprieta el botón, abre el teclado en un campo).
  Si la carta no se puede jugar, dice por qué. Doble toque sobre el turno dice cómo va la partida.
- **Dos dedos**: desplazan la pantalla (el inicio, la mesa) y recorren el historial.
- Al repartir dice tus cartas y tu envido, y avisa cuando te toca jugar o contestar un canto.
- El botón **Estado** dice todo junto: puntos, tus cartas, las bazas y a quién le toca.
- **Con TalkBack** prendido funciona igual: el juego le pide a Runik `accesibilidad.exploracionPropia`
  (la capa que le pasa el dedo de TalkBack a la app) solo mientras el modo está activado.
  Al apagarlo, TalkBack vuelve a funcionar como siempre.

## Salir con el gesto Atrás

El gesto (o botón) **Atrás** de Android no cierra el juego de golpe: pregunta
**¿Querés salir del juego?** con **Sí, salir** y **No, seguir jugando** (también en voz alta,
y se puede explorar con el dedo en el modo accesibilidad). Hacer Atrás otra vez cancela.

## Reglas

- Mazo español de 40 cartas. De mayor a menor: 1 de espada, 1 de basto, 7 de espada,
  7 de oro, los 3, los 2, 1 de copa y de oro, 12, 11, 10, 7 de copa y de basto, 6, 5, 4.
- Partida a 30 o a 15, con flor o sin flor, a una falta o a dos faltas (se elige al crear la mesa).
- **Envido**: solo en la primera baza, antes de tirar tu primera carta.
  Envido 2, Real envido 3, Falta envido:
  - **A una falta**: el que gana la falta gana la partida, en cualquier momento.
  - **A dos faltas**: si los dos están en las malas (menos de 15 en el partido a 30),
    la falta lleva al ganador a 15 (pasa a las buenas). Si alguno ya está en las
    buenas, se lleva lo que le falta al que va ganando. Se puede encadenar
  envido-envido, envido-real, etc. No querido: los puntos de lo ya cantado, o 1.
  Empate: gana el mano.
- **Los tantos**: cuando se quiere el envido, el mano canta los suyos (**Tengo 28**)
  y el otro dice **Son buenas** o, si tiene más, **33 son mejores**.
- **Mentir**: el botón **Mentir** abre todos los tantos que se pueden decir (de 21 a 33;
  el que contesta, solo los que le ganan a lo que dijo el mano). Si ganás el envido
  mintiendo, al final de la mano solo podés tocar **No muestro los tantos** y los puntos
  del envido son para el otro. Lo mismo pasa si las cartas que quedaron en la mesa
  muestran que no los tenías.
- **Mostrar los tantos**: el que ganó el envido tiene que tocar **Mostrar los tantos**
  al final de la mano. Recién ahí se anotan los puntos del envido, y hasta que no los
  muestre nadie puede tocar **Repartir otra mano**. Si las cartas del tanto ya quedaron
  en la mesa, se anotan solos, sin mostrar nada. El envido se anota antes que los
  puntos de la mano.
- **El envido está primero**: si te cantan truco antes de tirar tu primera
  carta, podés contestar con envido.
- **Truco** 2, **Retruco** 3, **Vale cuatro** 4. Solo puede subir el que quiso el
  último canto. Subir ("Quiero retruco") es querer lo anterior.
  No querido: el que cantó se lleva lo que valía antes.
- **Flor** (si se juega con flor): las tres cartas del mismo palo, vale 20 + el
  envido de las tres. Es obligatoria: hay que cantarla antes de tirar la primera
  carta (hasta entonces no se puede jugar) y con flor no se canta envido.
  - Flor sola: 3 puntos.
  - La flor anula el envido y está primero ante el truco (después del canto de flor,
    vuelve la pregunta del truco).
  - Si el otro también tiene flor: **Con flor me achico** (4 para el que cantó),
    **Contraflor** (querida: 6 para la flor más alta; no querida: 4) o
    **Contraflor al resto** (querida: como la falta envido; no querida: 4, o 6 si
    venía de una contraflor). Empate: gana el mano.
- **Bazas**: gana la mano el que gana dos. Primera parda: define la segunda.
  Parda después de ganar una: gana el que ganó. Todas pardas: gana el mano.
- **Irse al mazo**: el otro se lleva lo que vale la mano en ese momento.

## Cómo funciona por dentro

jsonwss solo rebota cada JSON a todos los de la sala, así que **el que crea la
mesa es el anfitrión**: su app tiene las reglas (`Truco.js`), reparte, valida
cada jugada y manda el estado de la partida a todos. El que se une solo manda
lo que quiere hacer y dibuja el estado que le llega.

La sala de jsonwss es `/truco-<mesa>` (mesa `1` → `ws://192.168.1.12:8765/truco-1`).

```
invitado  -> {"app":"truco","t":"unirse","uid":"…","nombre":"Juan"}
invitado  -> {"app":"truco","t":"accion","uid":"…","accion":{"accion":"jugar","carta":"7e"}}
anfitrión -> {"app":"truco","t":"estado","host":"…","estado":{ … }}
anfitrión -> {"app":"truco","t":"error","para":"…","texto":"No es tu turno"}
```

Acciones: `jugar` (con `carta`), `envido` (con `canto`: `envido`, `real` o `falta`),
`truco`, `tantos`, `sonbuenas`, `mostrar`, `flor`, `contraflor` (con `canto`: `contraflor` o `resto`), `achico`,
`quiero`, `noquiero`, `mazo`, `abandonar`, `siguiente` (repartir otra mano) y `nueva`
(otra partida). Cartas: número + palo (`e` espada, `b` basto, `o` oro, `c` copa):
`1e`, `7o`, `12c`.

Ojo: como todo pasa por la sala, las cartas de los dos van en el JSON del estado.
La app solo te muestra las tuyas, pero alguien que mire los mensajes crudos
(por ejemplo con la app Chat JSON en la misma sala) las vería. Es para jugar
entre amigos.

## Archivos

- `main.qml`: lanzador mínimo. Carga `TrucoApp.qml` y, si falla, muestra el
  error de QML en pantalla para copiarlo.
- `TrucoApp.qml`: la interfaz y la conexión con jsonwss.
- `Truco.js`: las reglas del truco (sin QML, se puede probar con node).
- `Exploracion.qml`: el modo exploración (copiado de hegel, con desplazamiento de pantallas con dos dedos).
- `imgs/`: las cartas españolas (`1e.png`, `7o.png`, …).

El servidor Node anterior (`server/`) quedó en el historial del repositorio;
las imágenes de las cartas se movieron de `server/imgs` a `imgs/`.

Para agrandar o achicar todo: `property real escala: 1.6` al principio de `TrucoApp.qml`.
