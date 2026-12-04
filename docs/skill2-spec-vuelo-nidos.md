# Skill 2 — Especificación técnica: Sistema 2, Vuelo y nidos

Entradas usadas: GDD, `arquitectura-sistemas-mvp.md`, `arquitectura-tecnica-skill1.md` y `skill2-spec-granja.md`. Los supuestos S-01 a S-23 se toman como aceptados.

Convención: **PENDIENTE** significa que la regla no está decidida. Cada pendiente trae opciones con la recomendada primero y una **conducta provisional** tras un valor de Config.

---

## 1. Resumen y alcance

**Qué cubre.** Montar y desmontar, el vuelo y la picada, las tres etapas por altura, los nidos y la recogida de huevos, llevar el huevo hasta la granja, las madres y su persecución, el nido del árbol tutorial y el validador de movimiento.

**Requerimientos que implementa.**

| Bloque | REQ |
|---|---|
| Montura y vuelo | REQ-10, REQ-21, REQ-22, REQ-23 |
| Etapas | REQ-17, REQ-18, REQ-19 (solo dificultad), REQ-20 |
| Nidos y huevos | REQ-04 (recogida del primer huevo), REQ-24, REQ-25, REQ-26 (tipo de huevo por nido), REQ-27, REQ-28 |
| Entrega | REQ-05 (detección; la aceptación es de Granja) |
| Madres | REQ-29, REQ-30 |

**Qué queda fuera y quién lo cubre.**

| Tema | Sistema | Lo que este sistema le ofrece |
|---|---|---|
| Aceptar el huevo, eclosión, slots | 1 | Llama a `FarmService.TryAcceptEgg` y `SetAnimalStatus` |
| Ataques, inconsciencia, huevo suspendido | 3 | `EggCarryService.Drop`, `EggCarryService.Give`, `MountService.GetMount`, `MotherService.OnEggEvent` |
| Robo de animales llevando al animal | 3 | `FlightValidationService.IsPathValid` |
| Mejoras de vuelo y picada, precios | 4 | `FlightMath` lee los niveles del animal |

Módulos: `MountService`, `FlightValidationService`, `NestService`, `EggCarryService` (llevar y entregar), `MotherService`, `FlightController`, `InputController`, `CameraController`, `MountController`, `MotherVisualController`, `CarryVisualController`, `InteractionController`, `FlightMath`.

---

## 2. Máquinas de estados

### 2.1 Jugador y montura

```mermaid
stateDiagram-v2
    [*] --> APie
    APie --> Montado: M1 pide montar un animal suyo dentro de su granja
    Montado --> APie: M2 pide desmontar dentro de su granja
    Montado --> APie: M3 el personaje muere o sale del servidor
    Montado --> Inconsciente: M4 recibe un golpe
    Inconsciente --> Montado: M5 termina el aturdimiento
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| M1 | Cliente, `RequestMount` | Animal propio en estado `Home`; jugador a pie, dentro de su granja y sin petición de montar en el último segundo. Clona `MountBase`, suelda el modelo de la especie escalado por kg, sienta al jugador, le da la propiedad de red, bloquea el salto y marca el animal como `Mounted`. |
| M2 | Cliente, `RequestDismount` | Jugador montado, no inconsciente y dentro de su granja (S-05). Destruye la montura, devuelve el salto y marca el animal como `Home`. Si lleva huevo, lo conserva a pie. |
| M3 | Servidor, al morir el personaje o salir el jugador | Destruye la montura, animal a `Home`, el huevo en mano vuelve a su nido (S-16). |
| M4, M5 | Sistema 3 | Este sistema solo entrega la montura con `MountService.GetMount`; el Sistema 3 toma y devuelve la propiedad de red (S-09). |

### 2.2 Huevo de nido

```mermaid
stateDiagram-v2
    [*] --> EnNido
    EnNido --> Recogiendo: N1 un jugador empieza a mantener pulsado
    Recogiendo --> EnNido: N2 suelta, se aleja o queda inconsciente
    Recogiendo --> Transportado: N3 completa el tiempo de recogida
    Transportado --> Entregado: N4 el portador entra en su zona de entrega
    Transportado --> Suspendido: N5 golpean al portador
    Suspendido --> Transportado: N6 otro jugador lo recoge
    Suspendido --> EnNido: N7 se acaba el tiempo
    Transportado --> EnNido: N8 el portador sale del servidor o muere
    Entregado --> [*]
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| N1 | Cliente, al empezar a pulsar el prompt | El servidor anota la hora de inicio para ese jugador y ese punto. No cambia nada visible: varios jugadores pueden estar pulsando a la vez. |
| N2 | Cliente al soltar o alejarse; Sistema 3 al aturdir | Borra la hora de inicio. |
| N3 | Cliente, al completar el prompt | El punto tiene huevo; pasó el tiempo exigido desde N1; distancia real dentro del límite; jugador montado (o a pie si es su nido tutorial), no inconsciente, sin botín y con recorrido válido. Gana el primero que el servidor procesa. Vacía el punto, da el huevo al jugador, programa la reaparición y despierta a la madre. |
| N4 | Servidor, bucle de entrega a 10 Hz | Portador dentro de su `DeliveryZone` con recorrido válido; `FarmService.TryAcceptEgg` responde que sí. Quita el huevo de la mano y avisa a `MotherService`. |
| N5, N6, N7 | Sistema 3 | Usa `EggCarryService.Drop` y `Give`. En N7 llama a `NestService.ReturnEgg`. |
| N8 | Servidor | `NestService.ReturnEgg` al punto de origen. |
| N9 | Servidor, bucle de reaparición a 1 Hz | Un punto vacío recibe un huevo nuevo cuando vence su tiempo. PENDIENTE P-05. |

### 2.3 Madre

```mermaid
stateDiagram-v2
    [*] --> Dormida
    Dormida --> Persiguiendo: D1 roban un huevo de su nido
    Persiguiendo --> Persiguiendo: D2 cambia de objetivo
    Persiguiendo --> Regresando: D3 ya no queda ningún huevo suyo fuera
    Regresando --> Persiguiendo: D4 roban otro huevo de su nido
    Regresando --> Dormida: D5 llega a su nido
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| D1 | Servidor (N3) | El nido tiene madre. Tras `WakeDelaySeconds` empieza a moverse hacia el objetivo. |
| D2 | Servidor, cada segundo o por evento del huevo | Recalcula el objetivo según `TargetMode` y `MultiTargetMode`. PENDIENTE V-03 y V-04. |
| D3 | Servidor | Todos los huevos robados de su nido fueron entregados o devueltos. PENDIENTE V-02. |
| D5 | Servidor | Posición lógica a menos de 2 studs de `MotherHome`. |
| Alcance | Servidor, tick de 10 Hz | Distancia al objetivo menor que `CatchRadius`. Llama al punto de extensión `OnMotherReachedThief`. PENDIENTE V-01. |

---

## 3. Responsabilidades cliente vs servidor

| Acción | Cliente | Servidor |
|---|---|---|
| Montar y desmontar | Envía la petición; cambia cámara y controles al ver el atributo `Mounted`. | Valida, crea o destruye la montura y asigna la propiedad de red. |
| Volar | Lee el input, calcula la velocidad con `FlightMath` y mueve su propia montura en cada frame. | No mueve la montura. Comprueba 5 veces por segundo que el desplazamiento es posible. |
| Picada | Detecta el ángulo de la cámara y aplica la velocidad de picada. | El validador admite la velocidad de picada solo cuando el movimiento es descendente. |
| Ver a otros jugadores volar | Nada: llega por la replicación de física del motor. | Nada. |
| Recoger un huevo | Mantiene pulsado el prompt. | Mide tiempo y distancia por su cuenta y decide quién se lo lleva. |
| Llevar el huevo | Dibuja el huevo en la montura de quien tenga `CarryEggTypeId`. | Guarda quién lleva qué en memoria. |
| Entregar | Nada. | Detecta la zona y llama a Granja. |
| Madres | Dibuja el modelo, lo interpola entre posiciones recibidas y lo anima. | Decide estado, objetivo, posición y alcance. |
| Reaparición de huevos | Dibuja el huevo cuando el punto tiene `EggTypeId`. | Lleva los tiempos y escribe el atributo. |

---

## 4. Datos

### 4.1 En memoria del servidor

```
MountService.Mounts[userId] = {
    model: Model,                -- clon de MountBase en Workspace.Runtime.Mounts
    root: BasePart,              -- única pieza física; también es la caja de golpe del Sistema 3
    animalId: string,
    maxFlight: number,           -- calculadas una vez al montar con FlightMath
    maxDive: number,
    maxClimb: number,
}
FlightValidationService.Track[userId] = {
    lastPosition: Vector3,
    lastValidPosition: Vector3,
    lastTime: number,
    budget: number,              -- studs disponibles; se recarga a la velocidad máxima permitida
    strikes: number,
    lastStrikeAt: number,
}
NestService.Nests[nestId] = {
    model: Model, stageId: number, eggTypeId: string, hasMother: boolean,
    points: { [pointIndex]: { part: BasePart, hasEgg: boolean, respawnAt: number? } },
}
NestService.Holds[userId] = { prompt: ProximityPrompt, startedAt: number }
EggCarryService.Carry[userId] = {
    eggTypeId: string, stageId: number, nestId: string, pointIndex: number, pickedAt: number,
}
MotherService.Mothers[nestId] = {
    state: "Sleeping" | "Chasing" | "Returning",
    position: Vector3, home: Vector3, speed: number,
    stolen: { [pointIndex]: userId? },   -- huevos suyos que están fuera y quién los lleva
    targetUserId: number?,
    wakeAt: number?,
}
```

### 4.2 Firmas que usan los otros sistemas

```
MountService.GetMount(userId): Mount?
MountService.ForceDismount(userId, reason: string): ()
FlightValidationService.IsPathValid(player): boolean
FlightValidationService.SetExempt(player, seconds: number): ()   -- para la caída del aturdimiento
EggCarryService.GetCarried(userId): CarriedEgg?
EggCarryService.Drop(userId): CarriedEgg?                        -- Sistema 3, al golpear
EggCarryService.Give(player, egg: CarriedEgg): boolean           -- Sistema 3, huevo suspendido
NestService.ReturnEgg(nestId: string, pointIndex: number): ()
MotherService.OnEggEvent(nestId: string, pointIndex: number, event: string, userId: number?): ()
FlightMath.MaxSpeeds(animal: AnimalData): (number, number, number)   -- vuelo, picada, ascenso
```

Firma nueva que este sistema necesita de Granja: `FarmService.IsInsideOwnFarm(player): boolean`, verdadera si el jugador está dentro de su `CorralZone` o de su `DeliveryZone`. No es un remote; se añade a la lista de firmas de Granja.

### 4.3 Atributos replicados

- En el jugador: `Mounted`, `MountSpeciesId`, `CarryEggTypeId`.
- En cada punto de huevo: `EggTypeId` (vacío si no hay huevo).
- En cada nido: `NestId`, `StageId`, `MotherSpeciesId`, más los dos del cambio de contrato de la sección 5.
- La montura es un modelo real replicado; no necesita atributos para dibujarse.

### 4.4 Campos del DataStore que toca

Solo lectura de `animals.*` (especie, `baseFlight`, `baseDive`, `flightLevel`, `diveLevel`, `kg`) al montar, y de `flags.firstEggDone`, que escribe al entregar el primer huevo. Nada de este sistema se guarda mientras está en curso: montura, huevo en mano y madres viven solo en memoria.

---

## 5. Remotes usados

Del contrato de la Skill 1: `RequestMount`, `RequestDismount`, `MotherSync`, `ActionRejected`, `StateDelta` (indirecto, vía Granja), más los prompts de "Recoger huevo de nido" de la sección 2.2 del contrato y los atributos de la 2.4.

**Cambio de contrato (uno).** `MotherStateChanged` deja de ser un RemoteEvent y pasa a ser dos atributos en cada nido: `MotherState` y `MotherTargetUserId`. Motivo: un evento solo llega a quien está conectado en ese momento, así que un jugador que entra a mitad de una persecución no sabría que la madre está despierta. Los atributos llegan solos a quien entra tarde. `MotherSync` se mantiene igual para las posiciones.

### 5.1 Montar y volar

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    participant O as Otros clientes
    C->>S: RequestMount animalId
    S->>S: valida dueño, estado Home y que está en su granja
    S->>S: crea la montura y da la propiedad de red al jugador
    S-->>C: atributo Mounted y montura replicada
    S-->>O: atributo Mounted y montura replicada
    loop cada frame
        C->>C: lee input y mueve su montura con FlightMath
    end
    Note over C,O: la posición viaja por la replicación de física del motor
    loop 5 veces por segundo
        S->>S: compara el desplazamiento con el máximo permitido
    end
    C->>S: RequestDismount
    S->>S: valida que está en su granja
    S-->>C: montura destruida y atributo Mounted apagado
```

### 5.2 Recoger, huir y entregar

```mermaid
sequenceDiagram
    participant C as Cliente ladrón
    participant S as Servidor
    participant O as Todos los clientes
    C->>S: empieza a pulsar el prompt del huevo
    S->>S: anota la hora de inicio
    C->>S: completa el prompt
    S->>S: valida tiempo, distancia, estado y que el punto tiene huevo
    S-->>O: punto sin EggTypeId y jugador con CarryEggTypeId
    S-->>O: atributos del nido, madre persiguiendo al ladrón
    loop 10 veces por segundo mientras persigue
        S->>S: avanza la posición de la madre hacia su objetivo
        S-->>O: MotherSync con las madres en movimiento
    end
    Note over S: bucle de entrega detecta al portador en su DeliveryZone
    S->>S: FarmService.TryAcceptEgg
    S-->>C: StateDelta crea el huevo en eclosión
    S-->>O: jugador sin CarryEggTypeId, madre regresando
    S-->>O: atributos del nido, madre dormida al llegar
```

---

## 6. Validaciones anti-exploit

| Entrada | Tipo de dato | Distancia | Estado exigido | Límite | Si falla |
|---|---|---|---|---|---|
| `RequestMount` | `animalId` string de hasta 32 caracteres | Jugador dentro de su granja, medido en servidor | A pie; animal propio y `Home` | 2/s y 1 s entre montadas | `ActionRejected`. Tipos inválidos: ignorar y registrar. |
| `RequestDismount` | Tabla vacía | Dentro de su granja | Montado, no inconsciente | 2/s | `ActionRejected` con `InvalidState` o `TooFar`. |
| Prompt de huevo, inicio | — | — | — | 10/s | Ignorar. |
| Prompt de huevo, fin | — | Distancia entre la montura (o el personaje) y el punto, hasta `PickupDistance` más `PickupDistanceTolerance` | Punto con huevo; montado o a pie en su nido tutorial; sin botín; no inconsciente; recorrido válido; tiempo transcurrido de al menos `PickupHoldSeconds` menos `HoldTolerance` | 5/s | Ignorar y registrar. No se da aviso al cliente para no orientar al tramposo. |
| Nido tutorial | — | Igual | El nido pertenece a la granja del jugador y cumple `Tutorial.AvailableWhen` | 5/s | Ignorar. |
| Movimiento montado | — | Desplazamiento entre dos muestras dentro del presupuesto | — | 5 Hz | Golpe de sospecha. Ver abajo. |
| Movimiento a pie | — | Desplazamiento horizontal dentro del presupuesto de caminar | — | 5 Hz | Golpe de sospecha. |
| Entrega | — | Dentro de la propia `DeliveryZone` | `IsPathValid` verdadero | 10 Hz | No se entrega. |

**Validador de movimiento.**

- Cada jugador tiene un presupuesto de distancia que se recarga a su velocidad máxima permitida, multiplicada por `1 + SpeedTolerance`, y que acumula como mucho `BurstSeconds` de recarga. Así un tirón de red corto no cuenta como trampa.
- Velocidad máxima permitida: montado, la de picada si el movimiento es descendente, la de ascenso si sube más de lo que avanza y la de vuelo en el resto; a pie, la de caminar. Las caídas a pie no se miden en vertical.
- Si el desplazamiento supera el presupuesto: se suma un golpe de sospecha, el servidor recoloca al jugador en su última posición válida e `IsPathValid` responde falso durante `DeliverySuspectWindow`.
- Con `StrikesToReturnLoot` golpes dentro de `StrikeDecaySeconds`, el huevo vuelve a su nido (S-12).
- `AntiCheatConfig.Mode` empieza en `"LogOnly"`: solo registra. Pasa a `"Enforce"` en la Fase 5, tras ajustar tolerancias con datos reales (T-07).
- Posiciones fuera de la caja del mundo cuentan siempre como inválidas (T-05).

---

## 7. Rendimiento

| Qué | Dónde | Frecuencia |
|---|---|---|
| Input, cálculo de velocidad y cámara | Cliente, solo para la montura propia | Cada frame |
| Interpolación y animación de madres | Cliente | Cada frame, solo madres despiertas o a menos de `MotherAnimDistance` |
| Validador de movimiento | Servidor | 5 Hz, una resta de vectores por jugador |
| Avance de madres y `MotherSync` | Servidor | 10 Hz, solo madres despiertas |
| Bucle de entrega | Servidor | 10 Hz, solo jugadores con huevo |
| Reaparición de huevos | Servidor | 1 Hz |
| Recogida, montar, desmontar | Servidor | Por evento |

Nada de este sistema corre por frame en el servidor.

Límites y decisiones:

- Como mucho 10 monturas físicas, cada una de una sola pieza con colisión. El modelo visual de la especie va soldado, sin masa y sin colisión.
- Monturas en un grupo de colisión propio que no choca con otras monturas ni con personajes (S-08), pero sí con el mapa.
- Madres: una por nido, 12 con los valores propuestos. Son modelos locales de cada cliente, anclados y sin colisión. `MotherSync` envía solo las que se mueven.
- Los nidos son persistentes en streaming (S-22). Las monturas lejanas pueden no estar cargadas en un cliente; la lógica del servidor no depende de eso.
- El prompt de cada punto de huevo se apaga en el cliente cuando el punto está vacío, para no evaluar prompts inútiles.

---

## 8. Casos borde

| Caso | Conducta |
|---|---|
| **Desconexión montado** | M3: montura destruida, animal a `Home` antes de cerrar el perfil. |
| **Desconexión con huevo** | N8: el huevo vuelve a su punto y la madre recalcula. |
| **Reaparición** | El jugador reaparece a pie en su granja. La montura anterior ya fue destruida en M3. |
| **Muerte o caída al vacío** | Igual que M3 y N8. El suelo del mapa debe impedir pasar por debajo. PENDIENTE T-06 si se quiere otra regla para el botín. |
| **Servidor lleno** | No aplica: lo resuelve Granja (S-20). |
| **Cierre del servidor (BindToClose)** | Nada que guardar: montura, huevo en mano y madres no se persisten. Los huevos en mano se pierden y sus puntos reaparecen en el siguiente servidor. |
| **El jugador se levanta del asiento fuera de su granja** | Con el salto bloqueado no debería ocurrir. Si ocurre, `ForceDismount`: se trata como M3. |
| **Montura atascada en geometría** | PENDIENTE técnico. Provisional: un botón "Volver a la granja" que teletransporta desde el servidor y devuelve el huevo al nido. |
| **Dos jugadores completan el mismo huevo** | Gana el primero que procesa el servidor; el segundo se ignora. |
| **Venden o roban el animal montado** | Granja lo rechaza por estado `Mounted`. |
| **V-01 La madre alcanza al ladrón** | PENDIENTE. (a) El ladrón queda inconsciente y el huevo vuelve al nido. (b) Solo pierde el huevo. (c) Nada. Provisional: (c), `Config.Mothers.OnCatch = "None"`, porque (a) y (b) necesitan piezas del Sistema 3. Sin esta regla la madre no supone ningún riesgo. |
| **V-02 Fin de la persecución** | PENDIENTE. (a) Al entregarse o devolverse el huevo, la madre regresa a su nido. (b) Espera un tiempo fuera de la granja. Provisional: (a). |
| **V-03 El huevo cambia de portador** | PENDIENTE. (a) La madre persigue a quien lleve el huevo; si queda suspendido, vuela hacia él. (b) Sigue al ladrón original. Provisional: (a), `Config.Mothers.TargetMode = "EggCarrier"`. Cambia la conducta provisional de la Skill 1, que era (b). |
| **V-04 Varios ladrones del mismo nido** | PENDIENTE. (a) Persigue al portador más cercano y lo recalcula cada segundo. (b) Persigue al primero hasta resolverlo. Provisional: (a), `Config.Mothers.MultiTargetMode = "Nearest"`. |
| **V-05 Recogida** | PENDIENTE. Duración: valores de la sección 9. Qué la interrumpe: soltar, alejarse o quedar inconsciente. Cuándo despierta la madre: (a) al completar la recogida, como dice el GDD; (b) al empezar. Provisional: (a). |
| **V-06 Nido tutorial** | PENDIENTE. Madre: (a) no tiene; (b) tiene una lenta. Disponibilidad: (a) siempre que el jugador tenga 0 animales y 0 huevos; (b) solo la primera vez. Provisional: (a) en ambas. Solo el dueño de la granja puede usar su árbol. |
| **V-07 Límite de altura** | Sin techo; la velocidad de ascenso depende del nivel de vuelo (S-04). Lo que impide subir es no poder escapar de madres más rápidas. |
| **V-08 Un huevo por viaje** | El servidor rechaza cualquier recogida con botín en mano (REQ-28). Si quien lleva huevo puede atacar es del Sistema 3. |
| **V-09 Portador desmonta o reaparece** | Desmontar solo es posible en su granja y conserva el huevo a pie. Reaparecer: N8. |
| **V-10 Inconsciente que toca el suelo** | Sistema 3. Este sistema solo garantiza que el suelo sostiene a la montura. |
| **V-11 Límite de la zona de vuelo** | Sistema 3. Este sistema entrega la Part `Bounds`. |
| **P-05 Huevos por nido y reaparición** | PENDIENTE. Provisional: valores de la sección 9; el tiempo corre desde la recogida y se cancela si el huevo vuelve al nido. |
| **T-05 Límites del mundo** | PENDIENTE. (a) Caja del mundo: el cliente no deja salir y el validador recoloca. (b) Zona exterior que empuja hacia dentro. Provisional: (a). |
| **T-03 Picada** | PENDIENTE. Provisional: ángulo y aceleración de la sección 9. |
| **T-12 Botones en móvil** | PENDIENTE. Provisional: un botón de acelerar a la derecha; la picada no tiene botón (S-03); recoger usa el prompt. |
| **Jugador nuevo sin animal intenta volar** | No puede montar. El único huevo a su alcance es el de su árbol. |
| **Robar en un nido con la madre ya despierta** | Permitido; se añade a la lista de huevos fuera y la madre recalcula (V-04). |

---

## 9. Valores de configuración

Todas las velocidades están en studs por segundo.

| Config | Valor propuesto | Estado |
|---|---|---|
| `Config.Flight.HoverWhenIdle` | `true`: sin acelerar, el animal frena y se queda flotando | Técnico, propuesto |
| `Config.Flight.Accel`, `Brake`, `DiveAccel` | 60, 90, 120 studs/s² | Técnico, propuesto |
| `Config.Flight.MaxPitchDeg` | 80 | Técnico, propuesto |
| `Config.Flight.DiveAngleDeg` | 35 hacia abajo | PENDIENTE T-03 |
| `Config.Flight.ClimbFactor` | 0,6 de la velocidad de vuelo | PENDIENTE V-07 |
| `Config.Flight.PCMouseLock` | `true`: el ratón dirige la cámara al volar | Técnico, propuesto |
| `Config.Species[Iniciales].BaseFlightSpeed`, `BaseDiveSpeed` | 50 y 80 | PENDIENTE T-02 |
| `Config.Species[Intermedios].BaseFlightSpeed`, `BaseDiveSpeed` | 75 y 120 | PENDIENTE T-02 |
| `Config.Species[Avanzados].BaseFlightSpeed`, `BaseDiveSpeed` | 105 y 170 | PENDIENTE T-02 |
| `Config.Upgrades.FlightPerLevel`, `DivePerLevel` | 0,06 (6 % por nivel) | PENDIENTE T-02 |
| Fórmula en `FlightMath` | velocidad base × stat inicial × (1 + mejora por nivel × nivel) | PENDIENTE T-02, V-28 |
| `Config.Stages[1..3].MinY`, `MaxY` | 80–180, 300–420, 560–700 | PENDIENTE T-04 |
| `Config.World.Radius`, `MaxY` | 500 y 800 | PENDIENTE T-04, T-05 |
| `Config.Stages[1..3].MotherSpeed` | 55, 85, 120 | PENDIENTE (balance) |
| `Config.Mothers.WakeDelaySeconds` | 1,0 | PENDIENTE (balance) |
| `Config.Mothers.CatchRadius` | 8 studs | PENDIENTE V-01 |
| `Config.Mothers.OnCatch` | `"None"` | PENDIENTE V-01 |
| `Config.Mothers.TargetMode` | `"EggCarrier"` | PENDIENTE V-03 |
| `Config.Mothers.MultiTargetMode` | `"Nearest"` | PENDIENTE V-04 |
| `Config.Mothers.ReturnSpeedMultiplier` | 1,5 | Técnico, propuesto |
| `Config.Mothers.TickHz` | 10 | Técnico |
| `Config.Nests.NestsPerStage` | 4 | PENDIENTE P-05, T-04 |
| `Config.Nests.EggPointsPerNest` | 3 | PENDIENTE P-05 |
| `Config.Nests.RespawnSeconds[1..3]` | 30, 60, 120 | PENDIENTE P-05 |
| `Config.Nests.PickupHoldSeconds[tutorial, 1..3]` | 1,0 · 1,5 · 2,5 · 3,5 | PENDIENTE V-05 |
| `Config.Nests.PickupDistance` | 14 studs | Técnico, depende del tamaño de los animales |
| `Config.Nests.PickupDistanceTolerance`, `HoldTolerance` | 4 studs y 0,15 s | Técnico (T-07) |
| `Config.Tutorial.HasMother` | `false` | PENDIENTE V-06 |
| `Config.Tutorial.AvailableWhen` | `"NoAnimalsNoEggs"` | PENDIENTE V-06 |
| `AntiCheatConfig.Mode` | `"LogOnly"` hasta la Fase 5 | Técnico |
| `AntiCheatConfig.ValidationHz` | 5 | Técnico |
| `AntiCheatConfig.SpeedTolerance` | 0,25 | Técnico (T-07) |
| `AntiCheatConfig.BurstSeconds` | 1,0 | Técnico (T-07) |
| `AntiCheatConfig.StrikesToReturnLoot`, `StrikeDecaySeconds` | 3 y 10 | Técnico (S-12) |
| `Config.Client.MotherAnimDistance` | 200 studs | Técnico, depende de T-04 |

Lógica de las velocidades propuestas: la madre de una etapa es algo más rápida en vuelo recto que un animal sin mejorar de esa misma etapa, y más lenta que su picada. Así escapar exige mejorar el animal o bajar en picada, que es lo que pide el GDD. Es balance, no una regla técnica: se ajusta en Config.

---

## 10. Criterios de aceptación

1. **Dado** un jugador a pie en su granja con un animal `Home`, **cuando** pide montarlo, **entonces** queda sentado en la montura, el animal desaparece de su slot para todos y los demás lo ven montado.
2. **Dado** un jugador fuera de su granja, **cuando** pide montar o desmontar, **entonces** nada cambia y recibe `ActionRejected`.
3. **Dado** un jugador montado que acelera en horizontal, **cuando** alcanza su velocidad estable, **entonces** esta coincide con la de `FlightMath` para ese animal, con un margen del 5 %.
4. **Dado** el mismo jugador, **cuando** apunta la cámara más de `DiveAngleDeg` hacia abajo y acelera, **entonces** su velocidad sube hasta la de picada.
5. **Dado** el mismo jugador, **cuando** sube en vertical, **entonces** su velocidad de ascenso no supera `ClimbFactor` por su velocidad de vuelo.
6. **Dado** un jugador montado que suelta el acelerador, **cuando** pasan dos segundos, **entonces** está quieto en el aire sin caer.
7. **Dado** dos animales de la misma especie con distinto nivel de vuelo, **cuando** vuelan en paralelo, **entonces** el de mayor nivel es visiblemente más rápido.
8. **Dado** un jugador montado sin botín junto a un punto con huevo, **cuando** mantiene el prompt el tiempo exigido, **entonces** el huevo desaparece del nido, aparece en su montura y la madre despierta tras `WakeDelaySeconds`.
9. **Dado** un jugador que ya lleva un huevo, **cuando** completa el prompt de otro, **entonces** no obtiene nada.
10. **Dado** una madre persiguiendo, **cuando** el ladrón vuela en línea recta más lento que ella, **entonces** la distancia se reduce y todos los clientes la ven moverse sin saltos.
11. **Dado** una madre persiguiendo, **cuando** entra un jugador nuevo al servidor, **entonces** la ve despierta y en movimiento en menos de un segundo.
12. **Dado** un portador con sitio en su granja, **cuando** entra en su `DeliveryZone`, **entonces** el huevo pasa a eclosionar y la madre regresa y se duerme.
13. **Dado** un portador, **cuando** sale del servidor, **entonces** el huevo reaparece en su punto de origen y la madre regresa.
14. **Dado** un punto vacío, **cuando** pasa `RespawnSeconds` de su etapa, **entonces** vuelve a tener huevo.
15. **Dado** un jugador nuevo sin animales, **cuando** trepa su árbol y mantiene el prompt, **entonces** obtiene el huevo tutorial a pie y puede entregarlo caminando.
16. **Dado** un jugador con animales, **cuando** intenta usar su árbol o el de otro, **entonces** no obtiene nada.
17. **Dado** el validador en modo `"Enforce"`, **cuando** un jugador se mueve al triple de su velocidad máxima, **entonces** el servidor lo recoloca y no puede entregar durante `DeliverySuspectWindow`.

---

## 11. Plan de prueba en Studio

Preparación: los comandos de prueba de Granja más `Debug.GiveAnimal(player, speciesId, flightLevel, diveLevel)` y `Debug.SetAntiCheatMode("LogOnly" | "Enforce")`. Iniciar con Test > Servidor local, 3 jugadores.

| # | Pasos | Resultado esperado |
|---|---|---|
| 1 | `GiveAnimal` al jugador 1; montar en su granja. | Montado; los otros dos lo ven; el slot queda vacío a la vista. |
| 2 | Volar en horizontal, subir y bajar en picada midiendo la velocidad con un texto de prueba en pantalla. | Tres velocidades que coinciden con `FlightMath`. |
| 3 | Soltar el acelerador en el aire. | Frena y flota. |
| 4 | Repetir 2 en un dispositivo táctil emulado. | Mismo resultado con el botón de acelerar. |
| 5 | Dar al jugador 2 la misma especie con 5 niveles más y volar los dos en paralelo. | El jugador 2 se adelanta. |
| 6 | Intentar desmontar en el aire y en la granja de otro. | Rechazado en ambos casos. |
| 7 | Jugador 1 recoge un huevo de etapa 1 y vuela recto hacia su granja. | La madre despierta, lo sigue y los tres clientes la ven moverse con suavidad. |
| 8 | Jugador 1 entrega. | Huevo en incubadora; la madre vuelve y se duerme. |
| 9 | Jugadores 1 y 2 mantienen el prompt del mismo huevo a la vez. | Solo uno lo obtiene. |
| 10 | Jugador 1 roba un huevo y jugador 2 roba otro del mismo nido. | La madre persigue al más cercano y cambia si se cruzan. |
| 11 | Jugador 1 recoge un huevo y cierra su ventana. | El huevo reaparece en su punto; la madre regresa. |
| 12 | Con una persecución en curso, detener y volver a iniciar una ventana de cliente. | El cliente nuevo ve a la madre despierta. |
| 13 | Jugador nuevo sin animales: trepar el árbol, recoger, caminar a la zona de entrega. | Ciclo completo a pie. Con un animal en su perfil, el árbol no le da nada. |
| 14 | **Exploit, spam.** Desde la barra de comandos del cliente, enviar `RequestMount` 200 veces. | Una sola montura; el exceso se descarta y se registra. |
| 15 | **Exploit, animal ajeno.** Enviar `RequestMount` con un `animalId` de otro jugador y con un número en vez de texto. | Sin montura y sin errores en la consola del servidor. |
| 16 | **Exploit, huevo lejano.** En el cliente, poner la distancia del prompt en 1000 y su duración en 0, y activarlo desde lejos. | El servidor lo ignora: falla distancia y tiempo. El huevo sigue en el nido. |
| 17 | **Exploit, velocidad.** En modo `"Enforce"`, multiplicar por 5 la velocidad de la montura desde el cliente. | El servidor recoloca al jugador; a la tercera vez con huevo, el huevo vuelve al nido. |
| 18 | **Exploit, teletransporte con huevo.** Con huevo en mano, mover la montura a la `DeliveryZone` desde el cliente. | No se entrega durante `DeliverySuspectWindow`; el jugador vuelve a su última posición válida. |
| 19 | **Falso positivo.** En modo `"LogOnly"`, volar 5 minutos con un retraso de red simulado de 200 ms en los ajustes de Studio. | Ningún golpe de sospecha registrado. Si los hay, subir tolerancias antes de pasar a `"Enforce"`. |
| 20 | Diez monturas volando (clientes de prueba o personas reales) con cuatro madres despiertas. | Sin tirones en servidor ni en cliente. |

Las pruebas 14 y 15 de la especificación de Granja (teletransporte con huevo y presencia falsa) quedan cubiertas aquí por las pruebas 17 y 18 una vez exista el validador.

---

## 12. Tareas

Roles: **SV** scripter de servidor, **CL** scripter de cliente, **3D** builder, **UI**.

| # | Tarea | Rol | Días | Depende de |
|---|---|---|---|---|
| VN-01 | `MountBase`: pieza física, asiento, constraints, grupo de colisión. | CL | 0,5 | Fase 0 |
| VN-02 | `FlightMath` y `SpeciesConfig`, `StagesConfig`, `UpgradesConfig` con valores de prueba. | CL | 0,5 | Fase 0 |
| VN-03 | `MountService`: `RequestMount`, `RequestDismount`, propiedad de red, limpieza al morir o salir. | SV | 1 | Granja G-05, VN-01 |
| VN-04 | `InputController`: acciones de acelerar e interactuar en teclado y táctil. | CL | 0,5 | Fase 0 |
| VN-05 | `FlightController`: vuelo, frenado y flotación. | CL | 1 | VN-01, VN-02, VN-04 |
| VN-06 | `FlightController`: picada y límite de ascenso. | CL | 0,5 | VN-05 |
| VN-07 | `CameraController` de vuelo en PC y móvil. | CL | 1 | VN-05 |
| VN-08 | `FlightValidationService` en modo solo registro, montado y a pie. | SV | 1 | VN-03 |
| VN-09 | `FlightValidationService`: recolocar, golpes de sospecha, `IsPathValid`. | SV | 0,5 | VN-08 |
| VN-10 | Zona de vuelo en bloques grises: 3 etapas, 4 nidos por etapa con puntos y `MotherHome`, `Bounds`. | 3D | 1 | T-04 decidido |
| VN-11 | `NestService`: carga de nidos, prompts, validación de recogida, reaparición. | SV | 1 | VN-10 |
| VN-12 | `EggCarryService`: llevar, bucle de entrega, devolver al nido, `Drop` y `Give`. | SV | 1 | VN-11, Granja G-05 |
| VN-13 | `MotherService`: estados, objetivo, avance, `MotherSync`, atributos del nido. | SV | 1 | VN-11 |
| VN-14 | `MotherVisualController`: modelo, interpolación, animaciones. | CL | 1 | VN-13 |
| VN-15 | `CarryVisualController` e `InteractionController`: huevo en la montura y aspecto de los prompts. | CL | 0,5 | VN-12 |
| VN-16 | Nido tutorial: tronco trepable, reglas de disponibilidad y de dueño. | SV, 3D | 0,5 | VN-11 |
| VN-17 | Botones táctiles en `MobileControls` e indicador de etapa en el HUD. | UI | 0,5 | VN-04 |
| VN-18 | Modelos y animaciones de prueba: 1 animal por clase, 1 madre, 3 huevos. | 3D | 1 | — |
| VN-19 | Módulo de pruebas y ejecución del plan de la sección 11. | SV, CL | 1 | Todas |

Total aproximado: 15 días de trabajo. El scripter de cliente y el de servidor cargan unos 6 cada uno, así que este sistema sí avanza en paralelo. VN-01 a VN-09 no dependen de los nidos y pueden empezar junto con Granja.

---

## Pendientes a decidir antes de programar este sistema

Ordenados por cuánto bloquean.

**Bloquean el inicio**

1. **T-04** Tamaño del mapa y altura de cada etapa. Sin esto 3D no puede construir la zona de vuelo y ninguna velocidad tiene sentido.
2. **T-02 y V-28** Fórmula de velocidad y cómo se combinan stat inicial y niveles. La usan a la vez el vuelo y el validador.
3. **V-30** Lista de especies y a qué clase pertenece cada una.
4. **P-05** Cuántos nidos por etapa y cuántos huevos por nido. Decide lo que construye 3D.

**Bloquean una tarea concreta**

5. **V-01** Qué pasa cuando la madre alcanza al ladrón (VN-13). Es la decisión de diseño más importante de este sistema.
6. **V-03 y V-04** A quién persigue la madre (VN-13).
7. **V-05** Duración de la recogida y cuándo despierta la madre (VN-11).
8. **V-06** Madre y disponibilidad del nido tutorial (VN-16).
9. **T-05** Límites del mundo (VN-08, VN-10).
10. **T-12** Botones táctiles definitivos (VN-04, VN-17).

**Solo valores; se ajustan al final**

11. Velocidades de madres, retraso al despertar y radio de alcance.
12. **T-03** Ángulo y aceleración de la picada.
13. **P-05** Tiempos de reaparición.
14. **T-07** Tolerancias del validador, con los datos de la prueba 19.
15. **V-02** Fin de la persecución, si se quiere algo distinto de regresar al nido.

**Aprobación aparte:** el cambio de contrato de la sección 5 (`MotherStateChanged` pasa a atributos del nido) y la firma nueva `FarmService.IsInsideOwnFarm`.
