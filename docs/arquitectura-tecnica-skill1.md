# Skill 1 — Arquitectura técnica del MVP

**Base de esta entrega.** No llegaron las decisiones de la Sección 12 ni las respuestas a las 17 preguntas de la ronda anterior. Por eso:

- Las 17 preguntas se toman como "default" (opción a). Cada una está en la tabla de Supuestos técnicos (S-01 a S-17) para que la confirmen o la cambien.
- P-01 a P-07 siguen PENDIENTES. La arquitectura está armada para que decidirlos sea cambiar un valor de Config, no reescribir sistemas; donde sí cambia algo, está marcado.
- Para todo vacío V-xx sin decidir, el código no añade ninguna regla: el flujo sigue tal como lo escribe el GDD y queda un punto de extensión con nombre (ver sección 7).

Documentos fuente: GDD y `arquitectura-sistemas-mvp.md` (REQ-01 a REQ-55, P-01 a P-07, V-01 a V-31).

---

## 1. Árbol exacto del Explorer

Flujo de trabajo asumido: solo Studio con Team Create (S-17), así que no hay estructura `src/`. Un único Script arranca el servidor y un único LocalScript arranca el cliente; todo lo demás son ModuleScripts.

```
game
├── Workspace                         [StreamingEnabled = true]
│   ├── Map                           (Folder) Suelo, decoración y límites. Todo anclado.
│   ├── Farms                         (Folder)
│   │   └── Farm_01 … Farm_10         (Model, Persistent) Una porción. Atributos: OwnerUserId, Protected.
│   │       ├── Spawn                 (SpawnLocation) Punto de aparición del dueño.
│   │       ├── CorralZone            (Part invisible) Volumen que define "dentro del corral" (REQ-15).
│   │       ├── DeliveryZone          (Part invisible) Volumen donde se entrega huevo o animal robado.
│   │       ├── AnimalSlots           (Folder) Slot_01…n (Part ancla). Atributos del animal visible + prompt de robo.
│   │       ├── IncubatorSlots        (Folder) Slot_01…n (Part ancla). Atributos del huevo en eclosión.
│   │       ├── TutorialTree          (Model) Árbol trepable con su Nest (REQ-04).
│   │       └── Decor                 (Folder) Cercas y adornos. Anclado.
│   ├── FlightZone
│   │   ├── Bounds                    (Part invisible) Cilindro que delimita la zona de vuelo y de ataque.
│   │   └── Stages
│   │       ├── Stage_1_Basicos       (Folder) Atributo StageId = 1.
│   │       │   ├── Decor             (Folder) Ambientación de la etapa.
│   │       │   └── Nests             (Folder)
│   │       │       └── Nest_01…n     (Model, Persistent) Atributos: NestId, StageId, MotherSpeciesId.
│   │       │           ├── EggPoints (Folder) Point_01…n (Part ancla). Atributo EggTypeId + prompt de recogida.
│   │       │           └── MotherHome(Attachment) Posición donde duerme la madre.
│   │       ├── Stage_2_Intermedios   (misma estructura, StageId = 2)
│   │       └── Stage_3_Avanzados     (misma estructura, StageId = 3)
│   └── Runtime                       (Folder) Solo instancias creadas por el servidor en ejecución.
│       ├── Mounts                    (Folder) Animales montados; la física la simula el cliente del jinete.
│       └── SuspendedEggs             (Folder) Huevos suspendidos tras un golpe (Part anclada + prompt).
│
├── ServerScriptService
│   ├── Main                          (Script) Único punto de entrada: carga Services en orden, Init y luego Start.
│   ├── Services                      (Folder de ModuleScripts)
│   │   ├── DataService               Carga, guarda y libera perfiles con ProfileStore. Única puerta a los datos.
│   │   ├── PlayerStateService        Estado de sesión por jugador (a pie, montado, con huevo, con animal, inconsciente).
│   │   ├── ReplicationService        Envía el estado inicial y los cambios de datos privados al cliente.
│   │   ├── FarmService               Asigna y libera porciones; administra slots y capacidad.
│   │   ├── HatchService              Incubación por timestamp, eclosión y sorteo del animal.
│   │   ├── AnimalService             Crea, borra, vende y mejora animales; genera IDs únicos.
│   │   ├── EconomyService            Dinero: ingreso pasivo por tick, cobros y precios.
│   │   ├── MountService              Montar y desmontar; crea el modelo y asigna la propiedad de red.
│   │   ├── FlightValidationService   Compara el movimiento del montado con su velocidad máxima permitida.
│   │   ├── NestService               Huevos disponibles en nidos, recogida y reaparición (incluye el nido tutorial).
│   │   ├── MotherService             Madres lógicas: dormir, perseguir, alcanzar, volver.
│   │   ├── EggCarryService           Huevo en mano, entrega en granja, huevo suspendido y regreso al nido.
│   │   ├── CombatService             Valida ataques, cooldowns e inconsciencia.
│   │   ├── DayNightService           Reloj del ciclo; publica fase y hora de cambio.
│   │   ├── FarmProtectionService     Calcula protegido/expuesto por granja según presencia del dueño.
│   │   ├── AnimalTheftService        Robo nocturno: tomar, transportar, entregar, recuperar.
│   │   ├── WeatherService            Fenómenos climáticos y mutaciones de huevos.
│   │   └── MonetizationService       ProcessReceipt, productos y compras con Robux.
│   ├── Lib                           (Folder de ModuleScripts)
│   │   ├── RemoteGuard               Envoltura de todo remote entrante: tipos, rate limit y estado.
│   │   ├── RateLimiter               Contador por jugador y por remote.
│   │   ├── ZoneQuery                 Comprueba si un punto está dentro de un volumen (corral, entrega, zona de vuelo).
│   │   └── Scheduler                 Bucles de servidor a frecuencia fija (1 Hz, 5 Hz, 10 Hz).
│   └── Packages
│       └── ProfileStore              (ModuleScript de terceros) Guardado con bloqueo de sesión.
│
├── ServerStorage
│   ├── ServerConfig                  (Folder de ModuleScripts) Lo que el cliente no debe leer.
│   │   ├── HatchPools                Pool de animales y probabilidades por tipo de huevo (REQ-06, REQ-26).
│   │   ├── RollTables                Rangos de kg, probabilidad de variante y de stats iniciales (REQ-07).
│   │   ├── AntiCheatConfig           Tolerancias de velocidad, distancia y rate limits.
│   │   └── ProductsConfig            ID de producto → efecto que otorga.
│   └── Templates
│       ├── MountBase                 (Model) Base física única de todos los montados: una Part, asiento y constraints.
│       └── SuspendedEgg              (Part) Plantilla del huevo suspendido con su prompt.
│
├── ReplicatedStorage
│   ├── Shared                        (Folder de ModuleScripts) Lo que usan servidor y cliente.
│   │   ├── Config
│   │   │   ├── GameConfig            Jugadores por servidor, frecuencias de tick y flags generales.
│   │   │   ├── StagesConfig          Las 3 etapas: alturas y velocidad de la madre.
│   │   │   ├── SpeciesConfig         Especies: clase, etapa, stats base, tope de niveles y ataque.
│   │   │   ├── EggsConfig            Tipos de huevo: etapa, aspecto y tiempo de eclosión (sin probabilidades).
│   │   │   ├── VariantsConfig        Normal, Oro y Diamante; multiplicadores (P-01).
│   │   │   ├── UpgradesConfig        Costo por nivel de vuelo y de picada.
│   │   │   ├── CombatConfig          Cooldown, alcance y aturdimiento por ataque (P-04).
│   │   │   ├── DayNightConfig        Duración del día y de la noche (P-03).
│   │   │   ├── NestsConfig           Huevos por nido y reaparición (P-05).
│   │   │   ├── FarmConfig            Capacidad inicial, ampliaciones y límite de incubación (P-02, P-06).
│   │   │   └── WeatherConfig         Fenómenos, frecuencia y mutaciones.
│   │   ├── Types                     Tipos Luau: AnimalData, EggData, ProfileData y payloads de remotes.
│   │   ├── Enums                     PlayerState, DayPhase, ErrorCode, NotifyCode, MotherState.
│   │   └── Util
│   │       ├── FlightMath            Fórmulas de velocidad, ascenso y picada; las usan cliente y validador.
│   │       ├── Formulas              Ingreso, precio de venta y costo de mejora (el servidor siempre recalcula).
│   │       ├── Trove                 Limpieza de conexiones e instancias por jugador.
│   │       └── Signal                Eventos internos entre módulos.
│   ├── Remotes                       (Folder) Creados a mano en Studio, nunca en ejecución.
│   │   ├── Events                    RemoteEvents y UnreliableRemoteEvents de la sección 2.
│   │   └── Functions                 GetInitialState (única RemoteFunction).
│   └── Assets
│       ├── Animals                   Modelos visuales por especie (montado y corral).
│       ├── Mothers                   Modelos visuales de las madres.
│       ├── Eggs                      Modelos por tipo de huevo.
│       ├── Animations                Vuelo, picada, ataque, caída, reposo.
│       ├── VFX                       Golpe, rayo, eclosión, variantes.
│       └── Sounds
│
├── StarterPlayer
│   ├── StarterPlayerScripts
│   │   ├── ClientMain                (LocalScript) Único punto de entrada: carga Controllers, Init y luego Start.
│   │   └── Controllers               (Folder de ModuleScripts)
│   │       ├── StateController       Recibe estado inicial y cambios; fuente única de datos para la UI.
│   │       ├── InputController       Traduce teclado, táctil y mando a acciones (acelerar, atacar, interactuar).
│   │       ├── FlightController      Simula el vuelo del animal propio en cada frame.
│   │       ├── CameraController      Cámara de vuelo y cámara de granja.
│   │       ├── MountController       Lado cliente de montar y desmontar.
│   │       ├── CombatController      Apunta, pide el ataque y muestra el resultado.
│   │       ├── StunController        Bloquea el input y anima la caída mientras dura la inconsciencia.
│   │       ├── InteractionController Aspecto y visibilidad de los prompts de mantener pulsado.
│   │       ├── MotherVisualController Dibuja e interpola las madres a partir de su estado lógico.
│   │       ├── FarmVisualController  Dibuja animales y huevos de todos los corrales desde los atributos de los slots.
│   │       ├── CarryVisualController Dibuja el huevo o el animal que lleva cada jugador.
│   │       ├── DayNightController    Ajusta Lighting según la fase.
│   │       ├── WeatherController     Efectos de clima y de mutación.
│   │       └── NotificationController Avisos al jugador (robo, recuperación, eclosión, errores).
│   └── StarterCharacterScripts       (vacío)
│
├── StarterGui                        (todos los ScreenGui con ResetOnSpawn = false)
│   ├── HUD                           Dinero, fase día/noche, botín en mano, cooldown de ataque.
│   ├── MobileControls                Botones táctiles: acelerar y atacar.
│   ├── FarmMenu                      Lista de animales, mejorar, vender, capacidad.
│   ├── HatchPanel                    Huevos en eclosión, tiempo restante, acelerar.
│   ├── Shop                          Compras con Robux.
│   └── Notifications                 Cola de avisos.
│
├── Lighting                          Controlado por DayNightController.
└── SoundService                      Grupos de sonido (música, efectos, UI).
```

Los scripts de UI viven como módulos dentro de cada ScreenGui y leen solo de `StateController`.

---

## 2. Contrato de RemoteEvents y RemoteFunctions

Reglas comunes a todos:

- Todo remote entrante pasa por `RemoteGuard`: tipo de cada campo, rate limit, perfil cargado y estado del jugador. Si falla, se descarta sin procesar.
- El servidor calcula siempre precios, probabilidades, distancias, tiempos y aciertos. El cliente solo pide acciones.
- Un rechazo visible para el jugador se responde con `ActionRejected`; el spam se descarta en silencio y se cuenta.

### 2.1 Cliente → servidor

| Nombre | Tipo | Payload | Validaciones del servidor | Respuesta | REQ |
|---|---|---|---|---|---|
| `GetInitialState` | RemoteFunction C→S | (sin argumentos) | Espera a que el perfil esté cargado, con tiempo límite. Una llamada útil por sesión; 1 cada 5 s. | `{ data: ProfileView, farmId: number, serverTime: number }`. `ProfileView` excluye los recibos de compra. | REQ-03, REQ-54 |
| `RequestMount` | RemoteEvent C→S | `{ animalId: string }` | `animalId` es string y existe en el perfil. El animal está en un slot, no en tránsito por robo. Jugador a pie y dentro de su granja. 2/s. | Crea el montado, asigna propiedad de red, atributo `Mounted` y `StateDelta`. | REQ-10, REQ-22 |
| `RequestDismount` | RemoteEvent C→S | `{}` | Jugador montado, no inconsciente, dentro de su granja (S-05). 2/s. | Destruye el montado; el animal vuelve a su slot. | REQ-10 |
| `RequestAttack` | RemoteEvent C→S | `{ targetUserId: number }` | Atacante montado, no inconsciente, dentro de `Bounds`. Cooldown de su especie medido con reloj del servidor. El objetivo es un jugador, no un NPC, y está dentro de `Bounds`. Distancia y ángulo calculados con posiciones del servidor, dentro del alcance más tolerancia. 1 por cooldown; máximo 5/s antes de contar como spam. | `AttackResolved` a todos. Si acierta: inconsciencia del objetivo y, si llevaba huevo, huevo suspendido. | REQ-32 a REQ-37, REQ-43 |
| `RequestUpgradeStat` | RemoteEvent C→S | `{ animalId: string, stat: "Flight" \| "Dive" }` | Animal propio, en slot, no montado ni en tránsito. Nivel menor al tope de la especie. Dinero suficiente según costo calculado en servidor. 5/s. | Descuenta dinero, sube nivel y `StateDelta`. | REQ-47, REQ-48 |
| `RequestSellAnimal` | RemoteEvent C→S | `{ animalId: string }` | Animal propio, en slot, no montado ni en tránsito. Precio calculado en servidor. 3/s. | Borra el animal, suma dinero, libera slot y `StateDelta`. | REQ-46 |
| `RequestMoveAnimal` | RemoteEvent C→S | `{ animalId: string, slotIndex: number }` | Animal propio; `slotIndex` entero dentro de la capacidad y libre. 5/s. Depende de P-02. | Actualiza el slot y `StateDelta`. | REQ-09 |
| `RequestExpandCapacity` | RemoteEvent C→S | `{}` | Nivel de capacidad menor al máximo; dinero suficiente. 2/s. | Descuenta dinero, sube capacidad y `StateDelta`. | REQ-13 |
| `RequestRobuxAction` | RemoteEvent C→S | `{ action: "SkipHatch" \| "UpgradeStat" \| "ExpandCapacity", targetId: string?, stat: string? }` | La acción existe; el objetivo es propio y la acción es aplicable ahora (huevo aún en eclosión, nivel bajo el tope, capacidad bajo el máximo). 1/s. | El servidor guarda la intención y abre la compra. El efecto se aplica solo en `ProcessReceipt`. | REQ-49 |

### 2.2 Interacciones por ProximityPrompt (sin remote)

Los prompts viven en Parts ancla que crea o controla el servidor, así que el evento llega al servidor con el jugador ya identificado. El servidor no confía en el prompt: valida distancia real y que entre el inicio y el final del pulsado pasó la duración exigida.

| Interacción | Dónde está el prompt | Validaciones del servidor | Resultado | REQ |
|---|---|---|---|---|
| Recoger huevo de nido | `EggPoints/Point_nn` | Distancia; tiempo de pulsado; el punto tiene huevo; jugador montado (o a pie si es el nido tutorial), no inconsciente y sin botín. | Vacía el punto, atributo `CarryEggTypeId` en el jugador, despierta a la madre. | REQ-04, REQ-27 a REQ-29 |
| Recoger huevo suspendido | `Runtime/SuspendedEggs` | Distancia; tiempo de pulsado; el huevo sigue existiendo; jugador montado, no inconsciente y sin botín. Solo gana el primero que el servidor procesa. | Destruye el huevo suspendido y lo pasa al jugador. | REQ-38 |
| Robar animal | `AnimalSlots/Slot_nn` | Distancia; tiempo de pulsado; es de noche; la granja no está protegida; el ladrón no es el dueño y no lleva botín; el slot tiene animal y no está en tránsito. | Marca el animal en tránsito, atributo `CarryAnimalId` en el ladrón y `Notify` al dueño. | REQ-40 a REQ-42 |

Entregas sin interacción: el servidor comprueba 10 veces por segundo si un jugador con botín está dentro de su propia `DeliveryZone`. Si lo está, entrega el huevo (REQ-05) o completa el robo del animal (REQ-41).

### 2.3 Servidor → cliente

| Nombre | Tipo | Payload | Cuándo se envía | REQ |
|---|---|---|---|---|
| `StateDelta` | RemoteEvent S→C | `{ changes: { { path: {string}, value: any? } } }`. `value = nil` borra la clave. | Cada cambio de datos privados: dinero, animales, huevos, capacidad. | REQ-44 a REQ-48, REQ-54 |
| `ActionRejected` | RemoteEvent S→C | `{ action: string, code: ErrorCode }` | Una petición válida en forma pero rechazada por regla (sin dinero, tope alcanzado, granja protegida…). | Todos los C→S |
| `Notify` | RemoteEvent S→C | `{ code: NotifyCode, data: { [string]: any }? }` | Te robaron un animal, lo recuperaste, eclosionó un huevo, compra aplicada. | REQ-42, REQ-43 |
| `HatchResult` | RemoteEvent S→C | `{ eggId: string, animalId: string }`. Los datos del animal llegan por `StateDelta`. | Al eclosionar un huevo del jugador, para la animación de revelado. | REQ-06, REQ-07 |
| `AttackResolved` | RemoteEvent S→todos | `{ attackerUserId: number, targetUserId: number, hit: boolean }` | Tras validar cada ataque, para animación y sonido. | REQ-32, REQ-35 |
| `MotherStateChanged` | RemoteEvent S→todos | `{ nestId: string, state: MotherState, targetUserId: number? }` | Cuando una madre despierta, persigue, vuelve o se duerme. | REQ-29 |
| `MotherSync` | UnreliableRemoteEvent S→todos | `{ { nestId: string, position: Vector3 } }` | 10 veces por segundo, solo con las madres que están en movimiento. | REQ-29, REQ-30 |
| `MutationApplied` | RemoteEvent S→todos | `{ farmId: number, slotIndex: number, mutationId: string }` | Cuando un fenómeno muta un huevo, para el efecto visual. | REQ-52, REQ-53 |

No hay ninguna RemoteFunction servidor → cliente.

### 2.4 Estado público por atributos (sin remote)

El servidor escribe; todos los clientes leen. Nada privado va aquí: el dinero y el inventario viajan solo por `StateDelta`.

| Dónde | Atributos | Para qué |
|---|---|---|
| `Workspace` | `DayPhase`, `PhaseEndsAt`, `WeatherId`, `WeatherEndsAt` | Ciclo día/noche y clima (REQ-31, REQ-51). |
| `Farms/Farm_nn` | `OwnerUserId`, `Protected` | Dueño de la porción y estado del corral (REQ-01, REQ-14, REQ-15). |
| `AnimalSlots/Slot_nn` | `AnimalId`, `SpeciesId`, `Kg`, `Variant`, `MutationId`, `InTransit` | Dibujar los animales de cada corral (REQ-08, REQ-09). |
| `IncubatorSlots/Slot_nn` | `EggId`, `EggTypeId`, `HatchAt`, `MutationId` | Dibujar huevos en eclosión y su cuenta atrás (REQ-05). |
| `EggPoints/Point_nn` | `EggTypeId` (vacío si no hay huevo) | Dibujar los huevos de cada nido (REQ-24, REQ-25). |
| `Player` | `Mounted`, `MountSpeciesId`, `CarryEggTypeId`, `CarryAnimalId`, `StunnedUntil` | Estado visible de cada jugador (REQ-35, REQ-37, REQ-41). |

Las cuentas atrás del cliente se calculan contra el reloj del servidor, no contra el del dispositivo.

---

## 3. Esquema JSON del DataStore

- Almacén: `PlayerData_v1`. Clave: `Player_<UserId>`. Un perfil por jugador, gestionado con ProfileStore.
- Todas las fechas son segundos UTC de `os.time()` del servidor.
- No se guarda nada en tránsito (S-16): un huevo en mano no existe en el perfil y un animal robado sigue en el perfil de su dueño hasta que el ladrón lo entrega.

```json
{
  "schemaVersion": 1,
  "createdAt": 1794787200,
  "lastSeenAt": 1794790800,
  "money": 1250,
  "farm": {
    "capacityLevel": 0,
    "robuxCapacityLevel": 0
  },
  "animals": {
    "a_7f3c9e2b41d0": {
      "speciesId": "torcaza",
      "eggTypeId": "egg_stage1_a",
      "stageId": 1,
      "kg": 2.35,
      "variant": "Normal",
      "mutationId": null,
      "baseFlight": 1.04,
      "baseDive": 0.97,
      "flightLevel": 2,
      "diveLevel": 0,
      "slot": 1,
      "bornAt": 1794787900,
      "hatchedByUserId": 123456789
    }
  },
  "eggs": {
    "e_1a2b3c4d5e6f": {
      "eggTypeId": "egg_stage1_a",
      "stageId": 1,
      "slot": 1,
      "startedAt": 1794788000,
      "hatchAt": 1794788300,
      "mutationId": null
    }
  },
  "purchases": {
    "processedReceipts": ["purchase-id-ejemplo-1", "purchase-id-ejemplo-2"]
  },
  "counters": {
    "eggsDelivered": 4,
    "animalsStolen": 0,
    "animalsLost": 0,
    "totalEarned": 3100
  },
  "flags": {
    "firstEggDone": true
  }
}
```

| Campo | Notas | Depende de |
|---|---|---|
| `schemaVersion` | Entero. Sube en 1 con cada cambio de estructura. | — |
| `lastSeenAt` | Se escribe al salir. Hoy no se usa para dinero (S-15); queda listo si se aprueba ingreso sin conexión. | V-25 |
| `money` | Entero. Solo lo modifica `EconomyService`. | — |
| `farm.capacityLevel`, `farm.robuxCapacityLevel` | Niveles, no cantidades: la capacidad real sale de `FarmConfig`. Separados para no perder lo comprado con Robux si se rebalancea. | P-02 |
| `animals` | Diccionario por ID único. El ID se genera en el servidor al eclosionar y no cambia nunca, ni al cambiar de dueño. | — |
| `animals.*.kg`, `variant` | Se guardan siempre. Si P-01 decide que suben estadísticas, el efecto se calcula con `VariantsConfig`; el esquema no cambia. | P-01 |
| `animals.*.baseFlight`, `baseDive` | Estadísticas iniciales aleatorias (REQ-07). Cómo se combinan con los niveles está sin definir. | V-28 |
| `animals.*.flightLevel`, `diveLevel` | Niveles comprados. El tope sale de `SpeciesConfig`. | — |
| `animals.*.slot` | Entero = está en el corral. `null` = inventario inactivo, solo si P-02 lo aprueba; mientras tanto nunca es `null`. | P-02 |
| `animals.*.mutationId` | Heredado del huevo. Su efecto está sin definir. | V-22 |
| `eggs` | Solo huevos ya entregados en la granja. El máximo simultáneo sale de `FarmConfig`. | P-06 |
| `eggs.*.hatchAt` | Fecha absoluta: la eclosión avanza con el jugador desconectado (S-15). Acelerar con Robux reescribe este campo. | P-06, V-23, V-26 |
| `purchases.processedReceipts` | Últimos 100 `PurchaseId` ya aplicados. Un recibo repetido no vuelve a dar nada. | — |
| `counters` | Solo estadística; ninguna regla depende de ellos. | — |
| `flags.firstEggDone` | Marca que ya pasó por el nido tutorial. | V-06 |

Campos que todavía no existen porque su regla no está definida: "calidad" (V-24) y "rango" (P-01).

**Nota de migración.**

1. La plantilla del perfil vive en `DataService`. Al cargar, ProfileStore rellena las claves nuevas que falten con el valor de la plantilla.
2. Si `schemaVersion` del perfil es menor que la actual, `DataService` ejecuta en orden las funciones `Migrations[n]` (de la versión n a la n+1) y luego actualiza `schemaVersion`.
3. Nunca se renombra ni se borra un campo sin una migración escrita. Cada migración se prueba primero sobre una copia del perfil en un lugar de pruebas.
4. Un cambio que rompa todo se resuelve con un almacén nuevo (`PlayerData_v2`) y una migración de lectura del anterior, no editando perfiles a mano.

---

## 4. Orden de implementación

Roles genéricos porque los roles reales del equipo no se han indicado (T-01): **SV** scripter de servidor y datos, **CL** scripter de cliente y vuelo, **B1** y **B2** builders/3D, **UI** interfaz y diseño.

| Fase | Días | Qué se construye | Depende de | Prueba en servidor local (2–3 jugadores) | Rol |
|---|---|---|---|---|---|
| 0. Esqueleto | 1–2 | Árbol del Explorer completo con módulos vacíos, `Main` y `ClientMain`, carpeta `Remotes`, `RemoteGuard`, `RateLimiter`, Config con valores de prueba. Mapa en bloques grises: 10 porciones y cilindro con 3 alturas. | — | Entran 3 jugadores y cada uno aparece en una porción distinta; al salir, la porción queda libre. | SV, B1 |
| 1. Datos y estado | 2–4 | `DataService` con ProfileStore, `PlayerStateService`, `ReplicationService`, `StateController`, HUD con dinero. | 0 | Un comando de prueba suma dinero; salir y volver lo conserva. Dos jugadores tienen datos distintos. Si el perfil no carga, el jugador es expulsado con mensaje. | SV, UI |
| 2. Vuelo | 3–7 | `MountBase`, `MountService`, `FlightController`, `InputController` (teclado y táctil), `CameraController`, `FlightMath`. `FlightValidationService` en modo solo registro. | 0 | Tres jugadores vuelan a la vez con un animal de prueba sin tirones. Al forzar velocidad desde un comando, el servidor lo registra. | CL |
| 3. Granja y economía | 5–9 | `FarmService`, `HatchService`, `AnimalService`, `EconomyService`, mejoras, venta, capacidad, `FarmVisualController`, `FarmMenu`, `HatchPanel`. | 1 | Un comando da un huevo: eclosiona, el animal genera dinero, se mejora, se vende. Todo persiste al volver. Los demás ven tus animales y huevos. | SV, UI, B2 |
| 4. Nidos y madres | 8–12 | `NestService`, `EggCarryService` (llevar y entregar), `MotherService`, `MotherVisualController`, nido tutorial. | 2, 3 | Un jugador nuevo completa el ciclo entero: árbol, primer huevo, eclosión, montar, robar en etapa 1 con la madre persiguiéndolo, entregar. | SV, CL |
| 5. Combate aéreo | 11–14 | `CombatService`, inconsciencia con caída controlada, huevo suspendido con tiempo límite y regreso al nido, `CombatController`. `FlightValidationService` pasa de registrar a corregir. | 4 | A lleva huevo, B lo golpea, el huevo queda suspendido y C lo recoge. Sin recogerlo, vuelve al nido. Enviar el remote de ataque en ráfaga no produce golpes extra. | SV, CL |
| 6. Día/noche y robo | 13–17 | `DayNightService`, `FarmProtectionService`, `AnimalTheftService`, `Notify`, `DayNightController`. | 3, 5 | Con un ciclo de 30 s: el dueño sale y su granja queda expuesta; el ladrón roba y el dueño recibe aviso; si el dueño lo golpea, el animal vuelve; si el ladrón entrega, el animal cambia de dueño y así sigue para ambos tras salir y volver. | SV, CL, UI |
| 7. Clima y Robux | 16–19 | `WeatherService`, mutaciones, `MonetizationService`, `Shop`. | 3 | Una tormenta forzada muta un huevo en eclosión y todos ven el efecto. Una compra de prueba acelera un huevo; repetir el mismo recibo no da nada. | SV, UI |
| 8. Endurecimiento | 18–24 | Ajuste de tolerancias y rate limits, prueba con las 10 granjas llenas, prueba en móvil, casos de desconexión con botín, cierre del servidor con jugadores dentro, valores finales de Config. | Todas | Servidor de prueba publicado con 6 a 10 personas reales: sin duplicados de animales, sin caídas de fotogramas en móvil, sin pérdida de datos al cerrar el servidor. | Todos |

En paralelo desde el día 1: **B1** mapa final y ambientación de las 3 etapas; **B2** modelos y animaciones de especies, madres y huevos; **UI** todas las pantallas sobre datos de prueba. Los modelos finales reemplazan a los de prueba sin tocar código porque los módulos solo leen IDs de Config.

---

## 5. Supuestos técnicos

Todos son decisiones por defecto. Si alguna cambia, la última columna dice qué se rehace.

| ID | Supuesto | Motivo | Si lo cambian |
|---|---|---|---|
| S-01 | Plataformas: PC y móvil. | Mayor alcance con un solo esquema extra de input. | Consola añade mapeo de mando en `InputController`. |
| S-02 | La cámara dirige el vuelo y un botón acelera. | Un solo control sirve para teclado y táctil. | Se reescribe `FlightController`; el servidor no cambia. |
| S-03 | La picada se activa sola al apuntar hacia abajo pasado un ángulo. | Sin botón extra en móvil. | Un botón más en `InputController`. |
| S-04 | Sin techo de altura: la Velocidad de vuelo también fija la velocidad de ascenso. Toca regla de juego (V-07). | Respeta "sin muros invisibles" con el menor código. | Techo o estamina se añaden en `FlightMath` y en el validador. |
| S-05 | Solo se puede desmontar dentro de la granja propia. Toca regla de juego. | Evita duplicar cada estado en versión a pie. | Hay que definir botín, ataque e inconsciencia a pie. |
| S-06 | El cliente simula su animal y el servidor valida. Server Authority queda para después del MVP. | Es lo más documentado. Server Authority ya está en full release, pero hay reportes de problemas con servidores de 12 jugadores (fuentes al final). | Cambiar a Server Authority reescribe `FlightController` y elimina gran parte de `FlightValidationService`. |
| S-07 | Las madres son lógicas: el servidor mueve una posición en línea recta y cada cliente dibuja el modelo. | En el aire no hay obstáculos ni pathfinding útil; costo casi nulo. | Madres físicas añaden modelos en servidor y carga de red. |
| S-08 | Sin colisión entre montados ni con madres. | Con física en el cliente, chocar permite lanzar a otros jugadores. | Reactivar colisiones exige pasar a Server Authority. |
| S-09 | Durante la inconsciencia el servidor toma la física del montado y la devuelve al terminar. | El atacado no puede ignorar el aturdimiento desde su cliente. | Con ragdoll libre, el aturdimiento es evadible. |
| S-10 | Los animales del corral son visuales creados en cada cliente; en el servidor solo existen como atributos de un slot. | Diez granjas llenas no cuestan física ni red. | Animales que caminan en servidor son el mayor riesgo de lag. |
| S-11 | El cliente propone el golpe y el servidor lo valida con sus propias posiciones. | Se siente inmediato y no se puede falsear el acierto. | Hitbox total en servidor se siente con retraso. |
| S-12 | Movimiento imposible con botín: el servidor recoloca al jugador; a la tercera vez en poco tiempo, el botín vuelve a su origen. | Castiga sin expulsar por un pico de lag. | Cambia solo `AntiCheatConfig`. |
| S-13 | Datos privados por estado inicial y cambios; estado público por atributos. | Pocos remotes y nada privado a la vista de otros. | Una librería de réplica sustituye a `ReplicationService`. |
| S-14 | Guardado con ProfileStore. | Trae autoguardado y bloqueo de sesión; es el sucesor de ProfileService. | Módulo propio: hay que escribir el bloqueo de sesión a mano. |
| S-15 | La eclosión avanza sin conexión; el dinero pasivo no. Toca regla de juego (V-23, V-25). | Fecha absoluta para el huevo; sin dinero inflado por tiempo ausente. | Ingreso sin conexión usa `lastSeenAt`, que ya está en el esquema. |
| S-16 | El botín en tránsito no se guarda. Si el portador o el dueño se desconectan, el huevo vuelve al nido y el animal a su dueño. Toca regla de juego (V-09, V-18). | El cambio de dueño solo se escribe con los dos perfiles cargados. | Escribir en perfiles de jugadores ausentes abre riesgo de duplicados. |
| S-17 | Team Create, sin Rojo ni Git. | Menos herramientas para un equipo principiante. | Con Rojo, el árbol se traduce a carpetas `src/`. |
| S-18 | Si el perfil no carga, el jugador es expulsado con un mensaje; nunca juega con datos vacíos. | Jugar con datos por defecto y guardarlos borra el progreso real. | — |
| S-19 | Toda interacción de mantener pulsado usa ProximityPrompt en una Part del servidor. | Funciona igual en PC, móvil y mando, y resuelve "mantener una tecla" de REQ-27. | Prompts propios exigen dos remotes por interacción. |
| S-20 | Máximo de jugadores del servidor = número de porciones del mapa (10). | Nunca entra alguien sin granja. | Menos porciones obliga a bajar el máximo. |
| S-21 | El botón de reiniciar personaje está desactivado. | Evita soltar botín o escapar de una persecución reiniciando. | Hay que definir qué pasa con el botín al reiniciar (T-06). |
| S-22 | `Farms` y `Nests` se marcan como persistentes en streaming; el resto del mapa se carga por distancia. | El cliente necesita siempre los slots y puntos de huevo para dibujar. | Sin streaming sube el uso de memoria en móvil. |
| S-23 | Las probabilidades de eclosión viven solo en el servidor. | El cliente no puede leerlas ni enviarlas. | Si se quieren mostrar, se envía una copia de solo lectura. |

---

## 6. Vacíos técnicos nuevos (T-xx)

- **T-01** Roles reales de las 5 personas sin indicar; la asignación por fase es provisional.
- **T-02** Fórmula que convierte el nivel de Velocidad de vuelo y de picada en velocidad real y en velocidad de ascenso. La necesitan `FlightMath` y el validador.
- **T-03** Ángulo que activa la picada y si la picada acelera de golpe o de forma gradual.
- **T-04** Tamaño del mapa: diámetro del cilindro y altura de cada etapa. Condiciona velocidades, radio de streaming y alcance de los ataques.
- **T-05** Límites del mundo: qué pasa al salir del cilindro, subir por encima de la etapa 3 o caer bajo el suelo.
- **T-06** Muerte o reinicio del personaje con botín o montado: no hay sistema de vida definido (liga V-10).
- **T-07** Tolerancias iniciales del validador (margen sobre velocidad máxima y sobre alcance de ataque). Se calibran en la Fase 8 con latencia real.
- **T-08** Entrega de un huevo sin slot de incubación libre: el servidor necesita una respuesta definida (liga P-06, V-23).
- **T-09** Lista exacta de productos de Robux y si cada uno es consumible o permanente (liga V-26).
- **T-10** Mutaciones con el dueño desconectado: su granja no existe en ningún servidor, así que hoy un huevo solo puede mutar con el dueño conectado.
- **T-11** Huevo que eclosiona sin conexión y con la granja llena al volver (liga P-02, V-23).
- **T-12** Botones táctiles definitivos en móvil: acelerar, atacar y posible picada.
- **T-13** Jugador que cambia de servidor a mitad de sesión: recibe otra porción; confirmar que no importa cuál.

---

## 7. Puntos de extensión para los V-xx sin decidir

Cada uno es una función vacía hoy. Decidir el vacío es rellenarla, sin tocar el resto.

| Punto de extensión | Dónde | Vacío que cierra | Comportamiento actual |
|---|---|---|---|
| `OnMotherReachedThief(nestId, player)` | `MotherService` | V-01 | No pasa nada; la madre sigue pegada al ladrón. |
| `OnChaseEnded(nestId, reason)` | `MotherService` | V-02 | La madre vuelve a su nido y duerme al entregar o desconectarse el ladrón. |
| `ResolveMotherTarget(nestId, event)` | `MotherService` | V-03, V-04 | Sigue al ladrón original. |
| `CanPickUp(player, loot)` | `EggCarryService` | V-08, V-12 | Un solo botín a la vez. |
| `OnStunnedHitGround(player)` | `CombatService` | V-10 | Se recupera en el suelo sin penalización. |
| `IsAttackAllowedAt(position)` | `CombatService` | V-11 | Solo dentro de `Bounds`. |
| `OnPhaseChangedDuringTheft(theft)` | `AnimalTheftService` | V-13 | El robo en curso continúa. |
| `OnOwnerReturnedDuringTheft(theft)` | `AnimalTheftService` | V-14 | El robo en curso continúa. |
| `OnThiefHitByThirdParty(theft, attacker)` | `AnimalTheftService` | V-15 | El ladrón queda inconsciente y conserva el animal. |
| `OnDeliveryWithoutSpace(player, loot)` | `FarmService` | V-17, V-23, T-08 | La entrega se rechaza y el botín vuelve a su origen. |
| `ApplyMutation(animal, mutationId)` | `HatchService` | V-22 | El animal guarda la mutación; no cambia nada más. |

---

## 8. Riesgos más probables

**Anti-exploit**

1. **Duplicación de animales.** El momento crítico es la entrega de un animal robado, que modifica dos perfiles. Medidas: ambos perfiles se modifican en el mismo paso del servidor y se fuerza su guardado inmediato; el ID del animal nunca cambia, así que un duplicado es detectable; venta, mejora y robo comprueban que el animal no esté en tránsito; el bloqueo de sesión impide cargar el mismo perfil en dos servidores.
2. **Speed hack o teletransporte con botín.** La física la simula el cliente (S-06). Medidas: el validador compara cada 0,2 s el desplazamiento real con el máximo que permite el animal; la entrega solo cuenta si el recorrido fue válido; reincidir devuelve el botín a su origen (S-12).
3. **Spam de remotes.** Medidas: `RemoteGuard` en todos, límites por remote, descarte silencioso y expulsión al superar un umbral sostenido.
4. **Prompts disparados a distancia o sin esperar.** Medidas: el servidor mide distancia y tiempo de pulsado por su cuenta (sección 2.2).
5. **Aciertos falsos.** El cliente solo dice a quién apunta; distancia, ángulo y cooldown los calcula el servidor (S-11).
6. **Doble cobro o doble entrega en compras.** Medidas: recibos procesados en el perfil; el efecto se aplica una sola vez y solo dentro de `ProcessReceipt`.
7. **Lanzar a otros jugadores con física.** Medidas: colisiones desactivadas entre montados (S-08).

**Lag**

1. **Diez granjas llenas.** Medidas: animales del corral solo visuales y anclados en cada cliente (S-10); animar solo los cercanos; ningún Humanoid en animales.
2. **Madres.** Medidas: sin física ni pathfinding (S-07); se sincronizan solo las que se mueven, por canal no fiable a 10 Hz.
3. **Bucles del servidor.** Medidas: un solo bucle de 1 Hz reparte el dinero de todos los jugadores; presencia en corral a 5 Hz; entregas y madres a 10 Hz. Ningún bucle por animal.
4. **DataStore.** Medidas: nunca se guarda por cada cambio; ProfileStore agrupa los guardados y solo se fuerza uno tras un cambio de dueño o una compra.
5. **Cambio de propiedad de red al aturdir (S-09).** Puede producir un salto visible. Se prueba en la Fase 5; si molesta, la caída pasa a animarse en el cliente con verificación del servidor.

---

## Fuentes

- Server Authority, full release: https://devforum.roblox.com/t/full-release-ship-fair-and-competitive-games-with-server-authority/4727993
- Server Authority, nota oficial de julio de 2026: https://about.roblox.com/newsroom/2026/07/creating-responsive-cheat-resistant-games-roblox-server-authority
- Server Authority, reporte de problemas con 12 jugadores: https://devforum.roblox.com/t/server-authority-issues/4728153
- ProfileStore: https://devforum.roblox.com/t/profilestore/3190543
- ProfileService sin soporte: https://devforum.roblox.com/t/save-your-player-data-with-profileservice-datastore-module/667805
