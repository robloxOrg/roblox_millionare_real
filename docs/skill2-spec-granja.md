# Skill 2 — Especificación técnica: Sistema 1, Granja

Entradas usadas: GDD, `arquitectura-sistemas-mvp.md` (REQ, P-xx, V-xx) y `arquitectura-tecnica-skill1.md` (árbol, contrato, esquema, S-xx, T-xx). Los supuestos S-01 a S-23 se toman como aceptados por el equipo.

Convención: **PENDIENTE** significa que la regla no está decidida. Cada pendiente trae opciones con la recomendada primero y una **conducta provisional** tras un valor de Config, para que se pueda programar y cambiar después sin reescribir.

---

## 1. Resumen y alcance

**Qué cubre.** La porción de cada jugador desde que entra hasta que sale: asignación, aparición, slots de animales e incubadoras, entrega y eclosión de huevos, capacidad, organización, venta y protección nocturna por presencia.

**Requerimientos que implementa.**

| Bloque | REQ |
|---|---|
| Parcelas e inicio | REQ-01, REQ-02, REQ-03, REQ-04 (solo la ubicación del árbol) |
| Eclosión | REQ-05, REQ-06, REQ-07, REQ-08 |
| Gestión de animales | REQ-09, REQ-11 (solo venta), REQ-12, REQ-13, REQ-46, REQ-55 |
| Protección | REQ-14, REQ-15, REQ-16 |

**Qué queda fuera y quién lo cubre.**

| Tema | Sistema | Lo que Granja le ofrece |
|---|---|---|
| Montar y desmontar (REQ-10) | 2 | `FarmService.SetAnimalStatus` |
| Recoger el huevo del árbol tutorial y de los nidos | 2 | `FarmService.TryAcceptEgg` |
| Robo y recuperación de animales, reloj día/noche | 3 | `FarmProtectionService.IsProtected`, `FarmService.ReserveSlot`, `FarmService.TransferAnimal` |
| Dinero pasivo, mejoras de stats, precios, Robux, clima | 4 | `HatchService.Skip`, `HatchService.SetMutation`, evento interno `AnimalAdded` / `AnimalRemoved` |

Módulos de este sistema: `FarmService`, `HatchService`, `AnimalService` (crear, mover, vender), `FarmProtectionService`, `FarmVisualController`, `FarmMenu`, `HatchPanel`.

---

## 2. Máquinas de estados

### 2.1 Parcela

```mermaid
stateDiagram-v2
    [*] --> Libre
    Libre --> Asignada: F1 un jugador entra y su perfil carga
    state Asignada {
        [*] --> Protegida
        Protegida --> Expuesta: F2 es de noche y el dueño está fuera del corral
        Expuesta --> Protegida: F3 el dueño vuelve al corral o amanece
    }
    Asignada --> Libre: F4 el dueño sale del servidor
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| F1 | Servidor, al terminar de cargar el perfil | Hay una porción con `OwnerUserId = 0`. Escribe `OwnerUserId`, vuelca animales y huevos del perfil en los atributos de los slots, fija el punto de aparición y solo entonces carga el personaje. Sin porción libre: expulsión con mensaje. |
| F2 | Servidor, bucle de presencia a 5 Hz | `DayPhase = "Night"` y la posición del dueño lleva fuera de `CorralZone` más de `PresenceDebounceSeconds`. Escribe `Protected = false`. |
| F3 | Servidor, mismo bucle o cambio de fase | El dueño está dentro de `CorralZone`, o `DayPhase = "Day"`. Escribe `Protected = true`. |
| F4 | Servidor, al salir el jugador | Cancela lo que esté en tránsito (S-16), limpia todos los atributos de slots, pone `OwnerUserId = 0` y `Protected = true`, y cierra la sesión del perfil. |

### 2.2 Huevo (desde que llega a la granja)

```mermaid
stateDiagram-v2
    [*] --> Transportado
    Transportado --> Eclosionando: H1 el portador entra en su zona de entrega
    Transportado --> Rechazado: H2 no hay espacio
    Eclosionando --> Eclosionando: H3 un fenómeno le da una mutación
    Eclosionando --> Eclosionando: H4 se acelera con Robux
    Eclosionando --> Eclosionado: H5 llega la hora de eclosión
    Eclosionado --> [*]
    Rechazado --> [*]
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| H1 | Servidor, bucle de entrega a 10 Hz (Sistema 2 llama a `TryAcceptEgg`) | El portador está en su propia `DeliveryZone`; su recorrido es válido según el validador de movimiento; hay incubadora libre y capacidad. Crea el huevo en el perfil con `startedAt` y `hatchAt`, ocupa el primer `IncubatorSlot` libre y envía `StateDelta`. |
| H2 | Servidor, mismo punto | Falla incubadora o capacidad. PENDIENTE T-08: ver casos borde. |
| H3 | Servidor, `WeatherService` (Sistema 4) llama a `SetMutation` | El huevo existe y sigue eclosionando. Escribe `mutationId` en perfil y atributo; emite `MutationApplied`. |
| H4 | Servidor, `MonetizationService` (Sistema 4) llama a `Skip` dentro de `ProcessReceipt` | El huevo existe, es del comprador y sigue eclosionando. Reescribe `hatchAt`. PENDIENTE V-26. |
| H5 | Servidor, bucle de eclosión a 1 Hz | `os.time() >= hatchAt` y el dueño está conectado. Sortea el animal, lo crea, borra el huevo, libera la incubadora, ocupa un `AnimalSlot` y envía `StateDelta` y `HatchResult`. |

### 2.3 Animal (dentro de la granja)

```mermaid
stateDiagram-v2
    [*] --> EnSlot: A1 nace de un huevo
    EnSlot --> EnSlot: A2 el dueño lo mueve a otro slot
    EnSlot --> Montado: A3 el dueño lo monta
    Montado --> EnSlot: A4 el dueño desmonta
    EnSlot --> EnTransito: A5 lo roban de noche
    EnTransito --> EnSlot: A6 el dueño lo recupera o el robo se cancela
    EnTransito --> Transferido: A7 el ladrón lo entrega en su granja
    EnSlot --> Vendido: A8 el dueño lo vende
    Transferido --> [*]
    Vendido --> [*]
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| A1 | Servidor (H5) | Ver H5. Estado inicial `Home`. |
| A2 | Cliente, `RequestMoveAnimal` | Animal propio en estado `Home`; `slotIndex` entero, dentro de la capacidad y libre. |
| A3, A4 | Sistema 2, vía `SetAnimalStatus` | Granja solo cambia el estado del slot a `Mounted` o `Home`. El slot sigue reservado mientras está montado. |
| A5, A6, A7 | Sistema 3, vía `SetAnimalStatus` y `TransferAnimal` | Granja cambia el estado a `InTransit`, lo devuelve a `Home`, o mueve el animal de un perfil a otro en un solo paso sin esperas. |
| A8 | Cliente, `RequestSellAnimal` | Animal propio en estado `Home`. Calcula el precio en servidor, borra el animal, suma dinero y libera el slot. |

En el esquema del DataStore solo existe el animal y su `slot`. Los estados `Mounted` e `InTransit` viven en memoria y en el atributo del slot; nunca se guardan (S-16).

---

## 3. Responsabilidades cliente vs servidor

| Acción | Cliente | Servidor |
|---|---|---|
| Entrar al juego | Pide `GetInitialState` y arma la UI. | Carga perfil, asigna porción, eclosiona lo vencido, carga el personaje. |
| Dibujar corrales | `FarmVisualController` crea, escala (REQ-08) y anima un modelo por cada slot con `AnimalId`. | Solo escribe atributos en los slots. No crea modelos de animales. |
| Dibujar huevos y cuenta atrás | Crea el modelo del huevo y muestra `HatchAt` menos la hora del servidor, una vez por segundo. | Escribe `EggTypeId`, `HatchAt`, `MutationId`. |
| Entregar un huevo | Nada: no hay petición. | Detecta al portador en su zona y decide. |
| Eclosionar | Reproduce la animación al recibir `HatchResult`. | Decide cuándo, sortea especie, kg, variante y stats. |
| Mover un animal | Envía `RequestMoveAnimal`. | Valida y actualiza. |
| Vender | Muestra confirmación y envía `RequestSellAnimal`. Puede mostrar un precio estimado. | Calcula el precio real, borra el animal y paga. |
| Ampliar capacidad | Envía `RequestExpandCapacity` o `RequestRobuxAction`. | Calcula costo, cobra y sube el nivel. |
| Protección nocturna | Muestra el estado según `Protected` y avisa cuánto falta para la noche. | Calcula presencia y escribe `Protected`. |

---

## 4. Datos

### 4.1 En memoria del servidor

```
FarmService.Farms[farmId] = {
    farmId: number,                         -- 1 a 10
    model: Model,                           -- Workspace.Farms.Farm_nn
    ownerUserId: number?,                   -- nil si está libre
    ownerInside: boolean,
    outsideSince: number?,                  -- reloj del servidor, para el margen de presencia
    protected: boolean,
    animalSlots: { [slotIndex]: animalId }, -- incluye Mounted e InTransit
    incubatorSlots: { [slotIndex]: eggId },
    reservations: number,                   -- slots apartados por robos en curso (Sistema 3)
}
FarmService.FarmOfUser[userId] = farmId
AnimalService.Status[animalId] = "Home" | "Mounted" | "InTransit"
HatchService.Due = { { hatchAt: number, userId: number, eggId: string } }   -- ordenada por hatchAt
```

### 4.2 Firmas que usan los otros sistemas

```
FarmService.AssignFarm(player): number?
FarmService.ReleaseFarm(player): ()
FarmService.GetFarmOf(userId): Farm?
FarmService.GetFreeCapacity(userId): number
FarmService.TryAcceptEgg(player, eggTypeId: string): (boolean, ErrorCode?)
FarmService.ReserveSlot(userId): boolean
FarmService.CancelReservation(userId): ()
FarmService.TransferAnimal(fromUserId, toUserId, animalId: string): (boolean, ErrorCode?)
FarmService.SetAnimalStatus(userId, animalId: string, status: string): boolean
HatchService.Skip(userId, eggId: string): boolean
HatchService.SetMutation(userId, eggId: string, mutationId: string): boolean
FarmProtectionService.IsProtected(farmId: number): boolean
```

### 4.3 Atributos replicados

Los de la sección 2.4 del contrato: `OwnerUserId` y `Protected` en la porción; `AnimalId`, `SpeciesId`, `Kg`, `Variant`, `MutationId` en cada `AnimalSlot`; `EggId`, `EggTypeId`, `HatchAt`, `MutationId` en cada `IncubatorSlot`. Con un cambio, descrito en la sección 5.

### 4.4 Campos del DataStore que toca

| Campo | Lee | Escribe |
|---|---|---|
| `farm.capacityLevel`, `farm.robuxCapacityLevel` | Capacidad | Ampliaciones |
| `animals.*` completo | Volcado al entrar | Eclosión, venta, transferencia |
| `animals.*.slot` | Posición en el corral | Mover |
| `eggs.*` completo | Volcado al entrar, eclosión | Entrega, mutación, acelerar, eclosión |
| `money` | — | Venta y ampliación (a través de `EconomyService`) |
| `counters.eggsDelivered` | — | Entrega |

---

## 5. Remotes usados

Del contrato de la Skill 1: `GetInitialState`, `RequestMoveAnimal`, `RequestSellAnimal`, `RequestExpandCapacity`, `RequestRobuxAction` (acciones `SkipHatch` y `ExpandCapacity`), `StateDelta`, `ActionRejected`, `Notify`, `HatchResult`, `MutationApplied`.

**Cambio de contrato (uno).** En `AnimalSlots/Slot_nn`, el atributo `InTransit: boolean` pasa a ser `Status: "Home" | "Mounted" | "InTransit"`. Motivo: el cliente necesita ocultar el modelo del corral cuando el dueño lo está montando, y el prompt de robo debe apagarse para un animal montado; con un booleano de tránsito no se distinguen los tres casos.

### 5.1 Entrada y asignación

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    participant P as ProfileStore
    participant O as Otros clientes
    C->>S: entra al servidor
    S->>P: inicia la sesión del perfil
    P-->>S: perfil cargado
    S->>S: asigna porción libre y vuelca animales y huevos a los slots
    S-->>O: atributos de la porción y de sus slots
    S->>S: eclosiona los huevos vencidos sin conexión
    S->>C: carga el personaje en el Spawn de su granja
    C->>S: GetInitialState
    S-->>C: data, farmId, serverTime
    S-->>C: HatchResult por cada huevo eclosionado
```

### 5.2 Entrega, eclosión y venta

```mermaid
sequenceDiagram
    participant C as Cliente dueño
    participant S as Servidor
    participant O as Otros clientes
    Note over S: bucle de entrega 10 Hz, portador dentro de su DeliveryZone
    S->>S: TryAcceptEgg valida incubadora y capacidad
    S-->>C: StateDelta crea eggs.e_id
    S-->>O: atributos del IncubatorSlot
    Note over S: bucle de eclosión 1 Hz, hatchAt vencido
    S->>S: sortea especie, kg, variante y stats
    S-->>C: StateDelta borra el huevo y crea el animal
    S-->>C: HatchResult eggId, animalId
    S-->>O: atributos del AnimalSlot
    C->>S: RequestSellAnimal animalId
    S->>S: valida dueño y estado Home, calcula precio
    S-->>C: StateDelta borra el animal y suma dinero
    S-->>O: AnimalSlot vacío
    C->>S: RequestSellAnimal con el mismo animalId
    S-->>C: ActionRejected NotOwner
```

---

## 6. Validaciones anti-exploit

Regla de oro para quien programe: entre la validación y el cambio de datos no puede haber ninguna espera (`task.wait`, llamadas al DataStore, `InvokeClient`). Así dos peticiones seguidas nunca ven el mismo animal como disponible.

| Entrada | Tipo de dato | Distancia | Estado exigido | Límite | Si falla |
|---|---|---|---|---|---|
| `GetInitialState` | Sin argumentos | — | Perfil cargado | 1 cada 5 s | Devuelve `nil`; repetir en exceso se registra. |
| `RequestMoveAnimal` | `animalId` string de hasta 32 caracteres; `slotIndex` número entero, finito, entre 1 y la capacidad | — | Animal propio, `Home`; slot libre | 5/s | `ActionRejected`. Tipos inválidos: ignorar y registrar. |
| `RequestSellAnimal` | `animalId` string de hasta 32 caracteres | — | Animal propio, `Home` | 3/s | `ActionRejected` con `NotOwner` o `InvalidState`. |
| `RequestExpandCapacity` | Tabla vacía | — | Nivel bajo el máximo; dinero suficiente | 2/s | `ActionRejected` con `MaxLevel` o `NotEnoughMoney`. |
| `RequestRobuxAction` | `action` dentro de la lista; `targetId` string si aplica | — | Huevo propio aún eclosionando, o capacidad bajo el máximo | 1/s | `ActionRejected`; no se abre la compra. |
| Entrega de huevo (sin remote) | — | Portador dentro de su `DeliveryZone`, medido en servidor | Recorrido válido en los últimos `DeliverySuspectWindow` segundos | 10 Hz | No se entrega; el huevo sigue en mano. Reincidir: el botín vuelve al nido (S-12). |
| Presencia en corral (sin remote) | — | Posición del dueño dentro de `CorralZone`, medida en servidor | — | 5 Hz | Un salto de posición imposible no cuenta como presencia hasta que el validador lo dé por bueno. |

Notas:

- Los atributos que un cliente cambie en su copia local no llegan al servidor ni a otros jugadores; no hay nada que validar ahí.
- La presencia depende de la posición del personaje, que simula el cliente (S-06). Por eso el validador de movimiento del Sistema 2 debe cubrir también al jugador a pie, no solo al montado. Sin eso, un tramposo puede "volver" a su corral por teletransporte.
- Un jugador con el menú abierto puede pedir vender un animal que le acaban de robar: el estado `InTransit` lo rechaza.

---

## 7. Rendimiento

| Qué | Dónde | Frecuencia |
|---|---|---|
| Presencia del dueño en su corral | Servidor | 5 Hz, un cálculo de punto dentro de caja por porción asignada (máximo 10). |
| Eclosiones vencidas | Servidor | 1 Hz; solo mira el primer elemento de la lista ordenada. |
| Escritura de atributos | Servidor | Solo por evento (entrega, eclosión, mover, vender, estado). Nunca por tick. |
| Crear y borrar modelos de animales y huevos | Cliente | Por evento, al cambiar un atributo de slot. |
| Animación de animales del corral | Cliente | Solo a menos de `FarmAnimDistance`; más lejos, pose fija. |
| Textos de cuenta atrás | Cliente | 1 Hz y solo para huevos a menos de `EggTimerDistance`. |

Nada de este sistema corre por frame en el servidor.

Límites:

- Hasta 10 porciones × `MaxAnimalSlots` (20) = 200 animales visibles, todos anclados, sin Humanoid, con `CanCollide`, `CanTouch` y `CanQuery` apagados.
- Presupuesto propuesto por modelo de corral: 15 MeshParts y 10 000 triángulos como máximo (PENDIENTE, lo fija 3D).
- `Farms` es persistente en streaming (S-22): sus slots siempre existen en el cliente. Los modelos de animales los crea cada cliente, así que no pasan por streaming.

---

## 8. Casos borde

| Caso | Conducta |
|---|---|
| **Desconexión del dueño** | F4. Sus huevos siguen su `hatchAt` en el perfil (S-15). Un animal suyo en tránsito vuelve a `Home` antes de cerrar el perfil, porque nunca salió de él (S-16). |
| **Desconexión con huevo en mano** | El huevo no existe en el perfil; lo resuelve el Sistema 2 (vuelve al nido). |
| **Reaparición** | El personaje reaparece en el `Spawn` de su porción. La presencia se recalcula en el siguiente tick. |
| **Muerte o caída al vacío** | Mientras el personaje no existe, el dueño cuenta como fuera del corral. PENDIENTE T-06 para el botín. |
| **Servidor lleno** | El máximo de jugadores es igual al número de porciones (S-20), así que no debería ocurrir. Si ocurre, expulsión con mensaje "Servidor lleno". |
| **Cierre del servidor (BindToClose)** | ProfileStore guarda todos los perfiles. Granja no hace nada especial: no hay temporizadores en memoria que perder, porque `hatchAt` es una fecha absoluta. |
| **Fallo al cargar el perfil** | Expulsión con mensaje; no se asigna porción (S-18). |
| **V-31 Asignación al entrar y salir** | PENDIENTE. (a) Primera porción libre por orden; al salir se libera de inmediato. (b) Se reserva un tiempo por si el jugador vuelve. Provisional: (a), `Config.Farm.AssignMode = "FirstFree"`. |
| **V-19 Qué cuenta como dentro del corral** | PENDIENTE. (a) Toda la porción hasta una altura. (b) Solo el área cercada. Provisional: lo define el tamaño de la Part `CorralZone`; el código no cambia. |
| **V-19 Dueño inconsciente dentro** | PENDIENTE. (a) Sigue protegiendo. (b) No protege. Provisional: (a), `Config.Farm.StunnedOwnerProtects = true`. |
| **V-18 Granja de quien sale de noche** | Al liberarse la porción ya no tiene animales: no hay nada que robar. |
| **P-02 Corral físico o inventario** | PENDIENTE. (a) Todos los animales en el corral; capacidad igual a slots. (b) Inventario inactivo aparte. Provisional: (a); `slot` nunca es nulo. |
| **P-06 Tiempos y límite de incubación** | PENDIENTE. Provisional: valores de la sección 9. |
| **V-23 y T-08 Entrega sin espacio** | PENDIENTE. (a) El huevo cuenta para la capacidad desde la entrega; si no cabe, el portador lo conserva en mano y recibe un aviso. (b) Si no cabe, vuelve al nido (conducta provisional de la Skill 1). Provisional: (a), `Config.Farm.ReserveSlotOnDelivery = true` y `Config.Farm.RejectedEggReturnsToNest = false`. Con (a) un huevo siempre tiene sitio al eclosionar. |
| **V-23 y T-11 Huevo vencido sin conexión** | Eclosiona al entrar, antes de cargar el personaje. Con la opción (a) anterior siempre hay sitio. |
| **V-17 Granja del ladrón llena** | PENDIENTE (Sistema 3). (a) Se comprueba al iniciar el robo y se aparta un slot. (b) Se comprueba al entregar. Granja ofrece `ReserveSlot` para (a). |
| **V-16 Animal montado, ¿robable?** | Con el cambio de contrato, un slot en estado `Mounted` no admite robo. La regla final es del Sistema 3. |
| **V-06 Jugador sin animales ni huevos** | PENDIENTE. (a) El árbol tutorial vuelve a estar disponible siempre que el jugador tenga 0 animales y 0 huevos. (b) Se impide vender el último animal. La opción (b) no cubre el caso de quedarse sin animales por robo. Provisional: la venta no se restringe. |
| **V-27 Precio de venta** | PENDIENTE (Sistema 4). Granja llama a `Formulas.SellPrice(animal)` y no conoce la fórmula. |
| **V-26 Acelerar con Robux** | PENDIENTE. (a) Instantáneo. (b) Resta un tiempo fijo. Provisional: (a), `Config.Eggs.SkipMode = "Instant"`. |
| **V-22 Mutación** | PENDIENTE. Provisional: una sola por huevo, la primera se conserva, el animal la hereda y no tiene efecto. |
| **P-01 Variantes** | PENDIENTE. Se sortean y se guardan siempre; su efecto se decide en el Sistema 4. |
| **T-10 Mutación con dueño ausente** | No ocurre: sin dueño conectado el huevo no está en ningún servidor. |
| **T-13 Cambio de servidor** | El jugador recibe otra porción; sus datos no dependen de cuál. |
| **Dos entregas en el mismo tick** | Se procesan en orden; la segunda ve la capacidad ya actualizada. |
| **Vender mientras se eclosiona un huevo** | Permitido; liberar un slot no afecta a los huevos. |

---

## 9. Valores de configuración

| Config | Valor propuesto | Estado |
|---|---|---|
| `Config.Game.MaxPlayers` | 10 | Decidido (GDD, S-20) |
| `Config.Farm.AssignMode` | `"FirstFree"` | PENDIENTE V-31 |
| `Config.Farm.BaseCapacity` | 6 | PENDIENTE P-02 |
| `Config.Farm.CapacityPerLevel` | 2 | PENDIENTE P-02 |
| `Config.Farm.MaxCapacityLevel` | 7 (20 animales en total) | PENDIENTE P-02 |
| `Config.Farm.CapacityCost[nivel]` | Sin proponer | PENDIENTE (Sistema 4) |
| `Config.Farm.MaxAnimalSlots` | 20 slots construidos por porción | PENDIENTE P-02 |
| `Config.Farm.MaxIncubating` | 3 | PENDIENTE P-06 |
| `Config.Farm.ReserveSlotOnDelivery` | `true` | PENDIENTE V-23 |
| `Config.Farm.RejectedEggReturnsToNest` | `false` | PENDIENTE T-08 |
| `Config.Farm.PresenceCheckHz` | 5 | Técnico, propuesto |
| `Config.Farm.PresenceDebounceSeconds` | 0,5 | Técnico, propuesto |
| `Config.Farm.StunnedOwnerProtects` | `true` | PENDIENTE V-19 |
| `Config.Farm.DeliverySuspectWindow` | 3 s | Técnico, se calibra en la Fase 8 (T-07) |
| `Config.Eggs[tutorial].HatchSeconds` | 20 | PENDIENTE P-06 |
| `Config.Eggs[etapa 1].HatchSeconds` | 60 | PENDIENTE P-06 |
| `Config.Eggs[etapa 2].HatchSeconds` | 240 | PENDIENTE P-06 |
| `Config.Eggs[etapa 3].HatchSeconds` | 600 | PENDIENTE P-06 |
| `Config.Eggs.SkipMode` | `"Instant"` | PENDIENTE V-26 |
| `ServerConfig.HatchPools[eggTypeId]` | Lista de `{ speciesId, weight }` | PENDIENTE V-30 |
| `ServerConfig.RollTables.VariantWeights` | Normal 90, Oro 9, Diamante 1 | PENDIENTE P-01 |
| `ServerConfig.RollTables.Kg[speciesId]` | `{ min, max }` por especie | PENDIENTE P-01 |
| `ServerConfig.RollTables.BaseStatRange` | 0,9 a 1,1 | PENDIENTE V-28 |
| `Config.Variants.MinScale`, `MaxScale` | 0,8 y 1,4 | Propuesto (REQ-08) |
| `Config.Client.FarmAnimDistance` | 150 studs | Técnico, depende de T-04 |
| `Config.Client.EggTimerDistance` | 80 studs | Técnico, depende de T-04 |

Escala visual (REQ-08): el cliente interpola entre `MinScale` y `MaxScale` según dónde cae el kg del animal dentro del rango de su especie.

---

## 10. Criterios de aceptación

1. **Dado** un servidor con porciones libres, **cuando** entra un jugador, **entonces** aparece dentro de una porción con su `OwnerUserId` y ningún otro jugador comparte esa porción.
2. **Dado** un jugador nuevo, **cuando** entra, **entonces** su perfil tiene 0 animales, 0 huevos y capacidad `BaseCapacity`.
3. **Dado** un jugador con animales guardados, **cuando** entra, **entonces** todos los clientes ven esos animales en sus slots con el tamaño que corresponde a su kg.
4. **Dado** un jugador con un huevo en mano e incubadora libre, **cuando** entra en su `DeliveryZone`, **entonces** el huevo aparece en un `IncubatorSlot` con cuenta atrás y deja de estar en su mano.
5. **Dado** un jugador con `MaxIncubating` huevos eclosionando, **cuando** entra en su `DeliveryZone` con otro, **entonces** no se crea ningún huevo y recibe un aviso una sola vez.
6. **Dado** un huevo cuyo `hatchAt` llegó, **cuando** pasa el siguiente segundo, **entonces** desaparece el huevo, aparece un animal de su pool y el dueño recibe `HatchResult`.
7. **Dado** un huevo con `hatchAt` vencido mientras el dueño estaba desconectado, **cuando** el dueño entra, **entonces** el animal ya está en su corral.
8. **Dado** un animal en estado `Home`, **cuando** su dueño lo vende, **entonces** desaparece para todos, el dinero sube según el precio del servidor y el cambio persiste al volver a entrar.
9. **Dado** un animal `Mounted` o `InTransit`, **cuando** su dueño pide venderlo o moverlo, **entonces** nada cambia y recibe `ActionRejected`.
10. **Dado** un jugador con dinero suficiente y nivel bajo el máximo, **cuando** amplía la capacidad, **entonces** se descuenta el costo, la capacidad sube `CapacityPerLevel` y persiste.
11. **Dado** que es de día, **cuando** el dueño sale de su corral, **entonces** `Protected` sigue en `true`.
12. **Dado** que es de noche, **cuando** el dueño lleva más de `PresenceDebounceSeconds` fuera de `CorralZone`, **entonces** `Protected` pasa a `false`; **cuando** vuelve a entrar, pasa a `true`.
13. **Dado** que es de noche y una granja está expuesta, **cuando** amanece, **entonces** `Protected` pasa a `true` en el mismo tick.
14. **Dado** un jugador con animales y huevos, **cuando** sale del servidor, **entonces** su porción queda con `OwnerUserId = 0` y sin ningún atributo de slot, y el siguiente jugador puede recibirla.
15. **Dado** 10 porciones con 20 animales cada una, **cuando** un jugador en móvil recorre el mapa, **entonces** no hay caídas de fotogramas atribuibles a los corrales.

---

## 11. Plan de prueba en Studio

Preparación:

- Activar el acceso de Studio a los servicios de API en la configuración del juego, o el guardado no funcionará en pruebas.
- Módulo de pruebas solo para Studio con tres comandos de servidor: `Debug.GiveEgg(player, eggTypeId)`, `Debug.SetMoney(player, amount)`, `Debug.SetPhase("Day" | "Night")`. Hacen falta porque nidos y reloj llegan en fases posteriores.
- Iniciar con Test > Servidor local, 3 jugadores.

| # | Pasos | Resultado esperado |
|---|---|---|
| 1 | Iniciar con 3 jugadores. | Tres porciones distintas con dueño; cada jugador aparece dentro de la suya. |
| 2 | Cerrar la ventana del jugador 2 y volver a iniciar con 3. | La porción se libera sin atributos sobrantes y se reasigna. |
| 3 | `GiveEgg` al jugador 1 y caminar a su `DeliveryZone`. | Huevo en incubadora con cuenta atrás, visible para los 3. |
| 4 | Esperar `HatchSeconds`. | Animal en un slot, visible para los 3; animación de revelado solo en el jugador 1. |
| 5 | Dar 4 huevos seguidos con `MaxIncubating = 3`. | El cuarto no entra; un solo aviso. |
| 6 | Dar un huevo, salir antes de que eclosione, esperar y volver a entrar. | El animal ya está en el corral al entrar. |
| 7 | Vender un animal desde `FarmMenu`. | Desaparece para todos y sube el dinero. Salir y volver: sigue vendido. |
| 8 | `SetMoney` alto y ampliar la capacidad hasta el máximo. | Sube de 2 en 2 hasta 20 y luego `ActionRejected` con `MaxLevel`. |
| 9 | `SetPhase("Night")`; el jugador 1 sale de su corral y vuelve. | `Protected` pasa a `false` medio segundo después de salir y a `true` al volver. |
| 10 | `SetPhase("Day")` con el jugador 1 fuera. | `Protected` pasa a `true` de inmediato. |
| 11 | **Exploit, spam.** Desde la barra de comandos del cliente 1, enviar `RequestSellAnimal` 200 veces con el mismo `animalId`. | Una sola venta, un solo pago; el resto se descarta y el exceso queda registrado. |
| 12 | **Exploit, animal ajeno.** El cliente 2 envía `RequestSellAnimal` con un `animalId` del jugador 1. | `ActionRejected` con `NotOwner`; el animal sigue en su sitio. |
| 13 | **Exploit, payload inválido.** Enviar `RequestMoveAnimal` con `slotIndex` igual a 999, -1, 1,5, un texto y sin tabla. | Ningún cambio y ningún error en la consola del servidor. |
| 14 | **Exploit, teletransporte con huevo.** Con huevo en mano, mover el personaje a la `DeliveryZone` desde la barra de comandos del cliente. | No se entrega mientras el recorrido sea sospechoso. Depende del validador del Sistema 2; hasta que exista, se anota como prueba pendiente. |
| 15 | **Exploit, presencia falsa.** De noche, teletransportar al dueño a su corral desde el cliente. | Igual que el 14: no cuenta como presencia hasta que el validador exista. |
| 16 | **Exploit, atributos.** Desde el cliente 2, cambiar `Protected` y `AnimalId` en la porción del jugador 1. | Solo cambia en la pantalla del cliente 2; el servidor y los demás no ven nada. |
| 17 | Detener el servidor con huevos eclosionando y animales recién creados. | Al volver a iniciar, todo está como se dejó. |
| 18 | Llenar las 10 porciones con 20 animales mediante un comando de prueba y recorrer el mapa. | Sin tirones; revisar memoria y tiempo por fotograma. |

---

## 12. Tareas

Roles: **SV** scripter de servidor, **CL** scripter de cliente, **3D** builder, **UI**.

| # | Tarea | Rol | Días | Depende de |
|---|---|---|---|---|
| G-01 | Plantilla de porción: `Spawn`, `CorralZone`, `DeliveryZone`, 20 `AnimalSlots`, 3 `IncubatorSlots`, `TutorialTree`. Duplicarla en las 10 posiciones. | 3D | 1 | Fase 0 |
| G-02 | `FarmConfig`, `EggsConfig`, `VariantsConfig`, `HatchPools` y `RollTables` con valores de prueba. | SV | 0,5 | Fase 0 |
| G-03 | `FarmService`: asignar, liberar, punto de aparición y carga del personaje tras el perfil. | SV | 1 | Fase 1, G-01 |
| G-04 | `FarmService`: volcado de perfil a atributos de slots y limpieza al salir. | SV | 0,5 | G-03 |
| G-05 | `FarmService`: capacidad, reservas, `TryAcceptEgg`, `SetAnimalStatus`. | SV | 1 | G-04 |
| G-06 | `HatchService`: lista ordenada, bucle de 1 Hz, eclosión sin conexión. | SV | 1 | G-05 |
| G-07 | `AnimalService`: sorteo, creación con ID único, `RequestMoveAnimal`. | SV | 1 | G-06 |
| G-08 | `AnimalService`: venta con `RequestSellAnimal`. | SV | 0,5 | G-07, `EconomyService` |
| G-09 | Ampliación de capacidad con `RequestExpandCapacity`. | SV | 0,5 | G-05, `EconomyService` |
| G-10 | `FarmVisualController`: modelos de animales por atributo, escala por kg, distancia de animación. | CL | 1 | G-04 |
| G-11 | `FarmVisualController`: huevos en incubadora, cuenta atrás y revelado con `HatchResult`. | CL | 1 | G-06 |
| G-12 | `FarmMenu`: lista de animales, mover, vender con confirmación, capacidad. | UI | 1 | G-07, `StateController` |
| G-13 | `HatchPanel`: huevos, tiempo restante y botón de acelerar (sin compra todavía). | UI | 0,5 | G-06 |
| G-14 | `FarmProtectionService`: bucle de presencia, margen y atributo `Protected`. | SV | 1 | G-03 |
| G-15 | Indicador visual de protegido o expuesto y aviso de noche próxima. | CL | 0,5 | G-14 |
| G-16 | Modelos de prueba: 2 especies y 2 huevos con el presupuesto de la sección 7. | 3D | 1 | — |
| G-17 | Módulo de pruebas y ejecución del plan de la sección 11. | SV, CL | 1 | Todas |

Total aproximado: 14 días de trabajo. El scripter de servidor concentra unos 8 (G-02 a G-09, G-14 y parte de G-17), así que marca la duración real del sistema. Para acortarla, G-14 y G-09 no dependen del resto de la cadena y las puede tomar el scripter de cliente.

---

## Pendientes a decidir antes de programar este sistema

Ordenados por cuánto bloquean.

**Bloquean el inicio (cambian datos o estructura)**

1. **P-02** Corral físico o inventario inactivo. Decide los slots que construye 3D y si `slot` puede ser nulo.
2. **V-23 / T-08** Entrega sin espacio y si el huevo aparta sitio desde la entrega. Decide si existe un estado de huevo "esperando".
3. **P-06** Límite de huevos a la vez. Decide cuántos `IncubatorSlots` se construyen.
4. **V-19** Qué volumen cuenta como corral. Decide el tamaño de `CorralZone` en la plantilla de porción.

**Bloquean una tarea concreta**

5. **V-31** Liberar la porción de inmediato o reservarla (G-03).
6. **V-06** Qué pasa con un jugador sin animales ni huevos (G-08).
7. **V-30** Lista de especies y pools por huevo (G-02, G-16).
8. **V-27** Fórmula del precio de venta (G-08; es del Sistema 4).

**Solo valores; se pueden ajustar al final**

9. **P-06** Tiempos de eclosión por etapa.
10. **P-01** Probabilidades de variante, rangos de kg y si afectan estadísticas.
11. **V-26** Acelerar instantáneo o parcial.
12. **V-22** Efecto y acumulación de mutaciones.
13. **V-19** Si el dueño inconsciente protege.
14. Costos de ampliación de capacidad y presupuesto de modelos.

**Aprobación aparte:** el cambio de contrato de la sección 5 (`InTransit` pasa a `Status`).
