# Skill 2 — Especificación técnica: Sistema 4, Economía, clima y persistencia

Entradas usadas: GDD, `arquitectura-sistemas-mvp.md`, `arquitectura-tecnica-skill1.md` y las especificaciones de los Sistemas 1, 2 y 3. Los supuestos S-01 a S-23 se toman como aceptados, y los cambios de contrato de los Sistemas 1 y 2 como vigentes.

Convención: **PENDIENTE** significa que la regla no está decidida. Cada pendiente trae opciones con la recomendada primero y una **conducta provisional** tras un valor de Config. Los vacíos técnicos nuevos continúan la numeración (T-17 en adelante).

Este sistema contiene la Fase 1 del orden de implementación (datos y estado), que es lo primero que se programa de todo el juego. Las tareas EC-01 a EC-05 van antes que cualquier otro sistema.

---

## 1. Resumen y alcance

**Qué cubre.** Guardado y carga del perfil, envío de datos privados al cliente, dinero, ingreso pasivo, mejoras de vuelo y picada, fórmulas de precios, compras con Robux, y fenómenos climáticos con sus mutaciones.

**Requerimientos que implementa.**

| Bloque | REQ |
|---|---|
| Economía | REQ-44, REQ-45, REQ-46 (solo el precio), REQ-47, REQ-48, REQ-50, REQ-11 (mejorar), REQ-13 (costos) |
| Robux | REQ-49 |
| Clima | REQ-51, REQ-52, REQ-53 |
| Persistencia | REQ-54, REQ-55 |

**Qué queda fuera y quién lo cubre.**

| Tema | Sistema | Cómo se conecta |
|---|---|---|
| Slots, eclosión, venta, capacidad | 1 | Granja llama a `EconomyService` y a `Formulas`; este sistema llama a `HatchService.Skip` y `SetMutation`. |
| Efecto de los niveles en el vuelo | 2 | `FlightMath` lee los niveles que este sistema escribe. |
| Traspaso de animales robados | 3 | Usa `DataService.SaveNow` tras el traspaso. |
| Intercambios entre jugadores | Fuera del MVP | PENDIENTE P-07. |

Módulos: `DataService`, `ReplicationService`, `EconomyService`, `AnimalService` (mejoras), `MonetizationService`, `WeatherService`, `StateController`, `WeatherController`, `Formulas`, y las pantallas `HUD` y `Shop`.

---

## 2. Máquinas de estados

### 2.1 Perfil del jugador

```mermaid
stateDiagram-v2
    [*] --> Cargando: P1 el jugador entra
    Cargando --> Activo: P2 la sesión se abre y los datos son válidos
    Cargando --> Expulsado: P3 la carga falla o tarda demasiado
    Activo --> Liberando: P4 el jugador sale o el servidor se cierra
    Activo --> Expulsado: P5 otro servidor toma la sesión
    Liberando --> [*]
    Expulsado --> [*]
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| P1 | Servidor, al entrar el jugador | Pide a ProfileStore abrir la sesión de `Player_<UserId>`. Se cancela si el jugador se va mientras tanto. |
| P2 | Servidor | Asocia el `UserId` al perfil, rellena claves que falten con la plantilla y ejecuta migraciones sobre una copia; solo si todas terminan bien sustituye los datos. Emite `ProfileLoaded`, que desencadena la asignación de granja. |
| P3 | Servidor | Sin sesión tras `LoadTimeoutSeconds`, o una migración falla: expulsa con mensaje y no escribe nada (S-18). |
| P4 | Servidor | En este orden: cancelar botín en tránsito, liberar la granja, escribir `lastSeenAt`, cerrar la sesión. ProfileStore hace el guardado final. |
| P5 | ProfileStore | La sesión terminó sin que el servidor lo pidiera. Se expulsa al jugador para que no siga jugando sobre datos que ya no se guardan. |

### 2.2 Compra con Robux

```mermaid
stateDiagram-v2
    [*] --> SinIntencion
    SinIntencion --> IntencionGuardada: B1 pide una acción de Robux válida
    IntencionGuardada --> SinIntencion: B2 cancela o caduca
    IntencionGuardada --> ReciboRecibido: B3 Roblox entrega el recibo
    SinIntencion --> ReciboRecibido: B4 llega un recibo sin intención
    ReciboRecibido --> Aplicada: B5 el objetivo sigue siendo válido
    ReciboRecibido --> Acreditada: B6 no hay objetivo válido
    Aplicada --> Confirmada: B7 el guardado incluye el recibo
    Acreditada --> Confirmada: B7 el guardado incluye el recibo
    Confirmada --> [*]
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| B1 | Cliente, `RequestRobuxAction` | Acción dentro de la lista; objetivo propio y aplicable ahora. Si el jugador tiene un crédito de esa acción, lo gasta y aplica el efecto sin abrir compra. Si no, guarda la intención con su hora de caducidad y abre la compra desde el servidor. |
| B2 | Cliente al cerrar la ventana de compra, o servidor por tiempo | Borra la intención. |
| B3, B4 | Roblox, `ProcessReceipt` | Jugador conectado y perfil activo; si no, responde "aún no procesado" y Roblox reintenta. Si el `PurchaseId` ya está en `processedReceipts`, responde "concedido" sin aplicar nada. |
| B5 | Servidor | La intención coincide con el producto del recibo y el objetivo sigue siendo válido. Aplica el efecto y anota el recibo, todo en el mismo paso sin esperas. |
| B6 | Servidor | No hay intención, no coincide el producto o el objetivo ya no es válido (por ejemplo, el huevo eclosionó). Suma un crédito de esa acción y anota el recibo. PENDIENTE T-17. |
| B7 | Servidor | Fuerza un guardado y solo responde "concedido" a Roblox cuando ese guardado termina bien. Si falla, responde "aún no procesado". |

### 2.3 Clima

```mermaid
stateDiagram-v2
    [*] --> Despejado
    Despejado --> Fenomeno: W1 llega la hora del siguiente fenómeno
    Fenomeno --> Fenomeno: W2 un impacto muta un huevo
    Fenomeno --> Despejado: W3 se cumple su duración
```

| ID | Quién la dispara | Qué hace el servidor |
|---|---|---|
| W1 | Servidor, bucle a 1 Hz | Elige un fenómeno de `WeatherConfig`, escribe `WeatherId` y `WeatherEndsAt` en `Workspace` y sortea la hora del siguiente. |
| W2 | Servidor, cada `StrikeIntervalSeconds` | Con probabilidad `StrikeChance`, elige al azar un huevo en eclosión sin mutación entre todas las granjas, llama a `HatchService.SetMutation` y emite `MutationApplied`. Sin huevos elegibles no pasa nada. |
| W3 | Servidor | Limpia `WeatherId`. |

---

## 3. Responsabilidades cliente vs servidor

| Acción | Cliente | Servidor |
|---|---|---|
| Cargar datos | Pide `GetInitialState` y guarda la copia en `StateController`. | Carga el perfil y responde cuando está listo. |
| Mantener datos al día | Aplica cada `StateDelta` sobre su copia y avisa a la interfaz. | Agrupa los cambios y los envía 10 veces por segundo como mucho. |
| Ingreso pasivo | Muestra el dinero y el ingreso por segundo. | Calcula y suma el dinero una vez por segundo. |
| Mejorar una estadística | Envía `RequestUpgradeStat`; puede mostrar el costo estimado con `Formulas`. | Calcula el costo real, cobra y sube el nivel. |
| Comprar con Robux | Envía `RequestRobuxAction`; la ventana de compra la muestra Roblox. | Valida, guarda la intención, abre la compra y aplica el efecto solo al recibir el recibo. |
| Clima | Dibuja cielo, lluvia y rayos según `WeatherId`; reproduce el efecto de `MutationApplied`. | Decide cuándo hay fenómeno y qué huevo muta. |
| Guardar | Nada. El cliente nunca envía datos para guardar. | Guardado periódico de ProfileStore, al salir y forzado en traspasos y compras. |

---

## 4. Datos

### 4.1 En memoria del servidor

```
DataService.Profiles[userId] = Profile                -- objeto de ProfileStore; Profile.Data sigue el esquema
ReplicationService.Pending[userId] = { { path: {string}, value: any? } }
EconomyService.Income[userId] = { perSecond: number, remainder: number }
MonetizationService.Intents[userId] = {
    action: string, targetId: string?, stat: string?, productId: number, expiresAt: number,
}
WeatherService.State = { weatherId: string?, endsAt: number?, nextAt: number, nextStrikeAt: number? }
```

### 4.2 Firmas que usan los otros sistemas

```
DataService.IsLoaded(userId): boolean
DataService.Get(userId): ProfileData?                         -- solo lectura por convención
DataService.Update(userId, path: {string}, value: any?): ()   -- única forma de escribir; encola el StateDelta
DataService.SaveNow(userId): boolean                          -- espera al resultado del guardado
DataService.ProfileLoaded: Signal
DataService.ProfileReleasing: Signal
EconomyService.Add(userId, amount: number, reason: string): ()
EconomyService.TrySpend(userId, amount: number, reason: string): boolean
EconomyService.RecalculateIncome(userId): ()
Formulas.IncomePerSecond(animal: AnimalData): number
Formulas.UpgradeCost(animal: AnimalData, stat: string): number
Formulas.SellPrice(animal: AnimalData): number
Formulas.CapacityCost(level: number): number
```

Regla para quien programe: ningún servicio escribe en `Profile.Data` directamente. Todo pasa por `DataService.Update`, que además encola el cambio para el cliente. Así es imposible olvidar un `StateDelta`.

### 4.3 Atributos replicados

`Workspace`: `WeatherId`, `WeatherEndsAt`. El dinero y el inventario nunca van por atributos.

### 4.4 Esquema del DataStore

Usa el esquema completo de la Skill 1. Este sistema es el dueño de `schemaVersion`, `createdAt`, `lastSeenAt`, `money`, `purchases` y `counters.totalEarned`, y escribe `animals.*.flightLevel` y `diveLevel`.

**Cambio de esquema (uno).** Se añade `purchases.credits`. Motivo: una compra ya cobrada cuyo objetivo dejó de ser válido no puede devolverse desde el juego, así que debe quedar guardada como saldo a favor (T-17). Como el juego aún no está publicado, entra en la plantilla sin subir `schemaVersion`.

```json
{
  "purchases": {
    "processedReceipts": ["purchase-id-ejemplo-1"],
    "credits": {
      "SkipHatch": 0,
      "UpgradeStat": 0,
      "ExpandCapacity": 0
    }
  }
}
```

Almacén: `PlayerData_v1` en el juego publicado y `PlayerData_dev` en Studio, para que las pruebas no ensucien datos reales.

---

## 5. Remotes usados

Del contrato: `GetInitialState`, `StateDelta`, `RequestUpgradeStat`, `RequestRobuxAction`, `ActionRejected`, `Notify`, `MutationApplied`, y los atributos de clima.

**Sin cambios de contrato.** Se añaden dos códigos a `NotifyCode`: `PurchaseApplied` y `PurchaseCredited`.

### 5.1 Ingreso pasivo y mejora

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    loop una vez por segundo
        S->>S: suma el ingreso de cada jugador conectado
        S-->>C: StateDelta money
    end
    C->>S: RequestUpgradeStat animalId, Flight
    S->>S: valida dueño, estado Home y nivel bajo el tope
    S->>S: calcula el costo y descuenta el dinero
    S-->>C: StateDelta money y flightLevel
    C->>S: RequestUpgradeStat con el nivel ya en el tope
    S-->>C: ActionRejected MaxLevel
```

### 5.2 Compra con Robux

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    participant R as Roblox
    participant P as ProfileStore
    C->>S: RequestRobuxAction SkipHatch, eggId
    S->>S: valida que el huevo es suyo y sigue eclosionando
    S->>S: guarda la intención
    S->>R: abre la compra del producto para ese jugador
    R-->>C: ventana de compra
    C->>R: confirma
    R->>S: ProcessReceipt con PurchaseId
    S->>S: el recibo es nuevo y la intención coincide
    S->>S: aplica el efecto y anota el recibo
    S->>P: guardado forzado
    P-->>S: guardado correcto
    S-->>R: concedido
    S-->>C: StateDelta y Notify PurchaseApplied
```

---

## 6. Validaciones anti-exploit

| Entrada | Tipo de dato | Estado exigido | Límite | Si falla |
|---|---|---|---|---|
| `GetInitialState` | Sin argumentos | Perfil activo | 1 cada 5 s | Devuelve `nil`. |
| `RequestUpgradeStat` | `animalId` string de hasta 32 caracteres; `stat` exactamente `"Flight"` o `"Dive"` | Animal propio en estado `Home`; nivel bajo el tope de su especie; dinero suficiente | 5/s | `ActionRejected` con `NotOwner`, `InvalidState`, `MaxLevel` o `NotEnoughMoney`. Tipos inválidos: ignorar y registrar. |
| `RequestRobuxAction` | `action` dentro de la lista; `targetId` string de hasta 32 caracteres si aplica; `stat` válido si aplica | Objetivo propio y aplicable | 1/s; una sola intención viva por jugador | `ActionRejected`; no se abre la compra. |
| `ProcessReceipt` | Viene de Roblox, no del cliente | Jugador conectado; perfil activo; recibo no procesado | — | "Aún no procesado": Roblox reintenta. |

Notas:

- **Dinero.** Solo `EconomyService` lo cambia. Rechaza cantidades negativas, no enteras, no finitas o que no sean número. El resultado se limita a `MaxMoney`.
- **Sin esperas entre comprobar y cobrar.** `TrySpend` comprueba y descuenta en el mismo paso, y la subida de nivel va justo después, sin ninguna espera en medio. Dos peticiones seguidas no pueden gastar el mismo dinero.
- **El cliente no envía precios.** Costos, ingresos y precios de venta se calculan siempre en servidor con `Formulas`; lo que muestre el cliente es solo una estimación.
- **Producto y efecto van atados.** El efecto que se aplica sale del producto del recibo, no de lo que el cliente pidió. Así no se puede pagar el producto barato y reclamar el efecto caro.
- **Recibos repetidos.** Roblox puede entregar el mismo recibo varias veces; `processedReceipts` garantiza un solo efecto.
- **Reloj.** Toda hora sale del servidor. Cambiar el reloj del dispositivo no adelanta eclosiones ni ingresos.
- **Dos servidores a la vez.** El bloqueo de sesión de ProfileStore impide cargar el mismo perfil en dos servidores, que es la vía clásica para duplicar animales.
- **Remotes de salida.** El servidor no escucha nada en `StateDelta`, `Notify` ni `MutationApplied`; que un cliente los dispare no tiene efecto.
- **Datos ajenos.** `StateDelta` se envía solo a su dueño.

---

## 7. Rendimiento

| Qué | Dónde | Frecuencia |
|---|---|---|
| Ingreso pasivo | Servidor | 1 Hz, una suma por jugador con el ingreso ya calculado. Nunca un bucle por animal. |
| Recalcular el ingreso de un jugador | Servidor | Por evento: animal añadido, quitado, cambio de estado o mutación. |
| Envío de `StateDelta` | Servidor | 10 Hz como mucho y solo a jugadores con cambios; el dinero, 1 vez por segundo. |
| Reloj del clima e impactos | Servidor | 1 Hz |
| Guardado | Servidor | Periódico por ProfileStore, al salir, y forzado en traspasos y compras. Nunca por cada cambio. |
| Efectos de clima | Cliente | Partículas y sonido locales; los rayos, por evento. |
| Interfaz de dinero | Cliente | Se actualiza al llegar un `StateDelta`, no por frame. |

Nada corre por frame en el servidor. El perfil de un jugador con 20 animales ocupa unos pocos kilobytes, muy por debajo del límite de una clave del DataStore.

---

## 8. Casos borde

| Caso | Conducta |
|---|---|
| **Desconexión** | P4. El ingreso se detiene (S-15). La intención de compra se borra. |
| **Desconexión con una compra a medias** | Si el recibo llega sin el jugador, se responde "aún no procesado". Al volver, llega sin intención y se convierte en crédito (B6). |
| **Reaparición, muerte o caída** | Sin efecto sobre dinero, niveles ni datos. |
| **Servidor lleno** | No aplica. |
| **Cierre del servidor (BindToClose)** | ProfileStore guarda todos los perfiles antes de cerrar. Un recibo sin confirmar queda como "aún no procesado" y Roblox lo reintenta en el siguiente servidor. |
| **Caída del servidor sin aviso** | Se pierde lo ocurrido desde el último guardado periódico, salvo traspasos y compras, que fuerzan guardado. |
| **Perfil abierto en otro servidor** | Al saltar rápido de servidor, ProfileStore espera a que el anterior lo libere. Si no ocurre en `LoadTimeoutSeconds`, P3. |
| **DataStore caído** | No se puede cargar: expulsión con mensaje. Los guardados fallidos se reintentan; las compras quedan "aún no procesadas". |
| **Fallo en una migración** | Los datos originales no se tocan; expulsión con mensaje. |
| **Dinero en el tope** | Se limita a `MaxMoney`; el exceso se pierde. PENDIENTE T-18. |
| **P-01 Variantes y kg** | PENDIENTE. ¿Suben estadísticas de vuelo? (a) No, son visuales y económicas. (b) Sí. Provisional: (a) con multiplicadores de dinero y de precio de venta de la sección 9. El "rango" sigue sin definir. |
| **V-24 "Calidad"** | PENDIENTE. El GDD la nombra como factor del dinero y no la define. Provisional: factor 1, sin efecto. |
| **V-25 Dinero pasivo** | PENDIENTE. Cobro: (a) automático al saldo cada segundo; (b) se acumula sobre el animal y hay que recogerlo. Qué animales generan: (a) solo los que están en casa; (b) todos los propios. Sin conexión: no (S-15). Provisional: (a) en ambas. La opción (b) de cobro necesitaría un remote nuevo. |
| **V-26 Robux** | PENDIENTE. Acelerar: instantáneo (lo define Granja). Mejoras con Robux: (a) respetan el tope de la especie; (b) lo superan. Provisional: (a). |
| **T-09 Lista de productos** | PENDIENTE. Provisional: tres productos consumibles (acelerar un huevo, subir un nivel, ampliar capacidad un nivel) y ningún pase permanente. |
| **V-27 Precio de venta** | PENDIENTE. (a) Precio base de la especie por el multiplicador de variante. (b) Lo anterior más una parte de lo gastado en mejoras. Provisional: (a). |
| **V-28 Mejoras y estadísticas iniciales** | PENDIENTE. Provisional: la mejora multiplica la estadística inicial del animal (fórmula del Sistema 2). |
| **V-21 Fenómenos del MVP** | PENDIENTE. Alcance: (a) uno por servidor, afecta a todas las granjas; (b) por granja. Provisional: (a) con un solo fenómeno, la tormenta del GDD. |
| **V-22 Mutación** | PENDIENTE. Efecto: (a) multiplica el dinero que genera el animal; (b) solo visual. Acumulación: (a) una por huevo; (b) varias. Provisional: sin efecto y una por huevo. Con (a) el clima pasa a tener peso en el juego. |
| **V-23 Eclosión sin conexión** | La resuelve Granja con `hatchAt`. |
| **V-29 Cuándo se guarda** | PENDIENTE. (a) Periódico, al salir y forzado en traspasos y compras. (b) Además en cada eclosión y venta. Provisional: (a). La opción (b) gasta más cuota del DataStore sin proteger nada crítico. |
| **P-07 Intercambios** | PENDIENTE. Fuera del MVP. Si se aprueba, necesita remotes nuevos y las mismas protecciones que el traspaso por robo. |
| **T-10 Mutación con dueño ausente** | No ocurre: solo son elegibles huevos de jugadores conectados. |
| **T-17 Compra sin objetivo válido** | PENDIENTE (nuevo). (a) Se guarda como crédito y se usa en la siguiente acción del mismo tipo. (b) Se aplica al primer objetivo válido que haya. Provisional: (a). |
| **T-18 Dinero inicial y tope** | PENDIENTE (nuevo). Provisional: empieza en 0, como dice el GDD, y el tope es técnico. |
| **T-19 Política de ítems aleatorios de pago** | PENDIENTE (nuevo). Roblox exige mostrar probabilidades cuando se paga, directa o indirectamente, por un resultado aleatorio, y su guía cita "eclosionar un huevo" como ejemplo. Aquí los huevos se consiguen jugando, pero acelerar con Robux una eclosión aleatoria es un caso dudoso. Hay que confirmarlo antes de publicar; si aplica, las probabilidades deben mostrarse al jugador (cambia S-23) y respetarse la restricción por país. Fuente al final. |
| **Mejorar un animal montado o en tránsito** | Rechazado por estado. Las velocidades de un animal montado se calculan al montar. |
| **Fenómeno sin huevos en eclosión** | Se ve el clima; no hay impactos. |
| **Jugador que entra durante un fenómeno** | Lo ve por los atributos de `Workspace`. |
| **Impacto sobre un huevo que eclosiona en ese mismo segundo** | `SetMutation` responde falso y no se emite `MutationApplied`. |

---

## 9. Valores de configuración

| Config | Valor propuesto | Estado |
|---|---|---|
| `Config.Data.StoreName` | `PlayerData_v1`; en Studio `PlayerData_dev` | Técnico |
| `Config.Data.LoadTimeoutSeconds` | 30 | Técnico |
| `Config.Data.ReceiptHistory` | 100 | Técnico |
| `Config.Replication.FlushHz` | 10 | Técnico |
| `Config.Economy.StartingMoney` | 0 | PENDIENTE T-18 |
| `Config.Economy.MaxMoney` | 1 000 000 000 000 | PENDIENTE T-18 |
| `Config.Economy.IncomeTickSeconds` | 1 | Técnico |
| `Config.Economy.AutoCollect` | `true` | PENDIENTE V-25 |
| `Config.Economy.IncomeStatuses` | Solo `Home` | PENDIENTE V-25 |
| `Config.Species[clase].BaseIncome` | Iniciales 1, Intermedios 1,5, Avanzados 2 por segundo | PENDIENTE (balance) |
| `Config.Stages[1..3].IncomeMult` | 1, 4, 12 | PENDIENTE (balance) |
| `Config.Variants[v].IncomeMult` y `SellMult` | Normal 1, Oro 3, Diamante 10 | PENDIENTE P-01 |
| `Config.Variants[v].StatMult`, `KgAffectsStats` | 1 y `false` | PENDIENTE P-01 |
| `Config.Economy.QualityMult` | 1 | PENDIENTE V-24 |
| `Config.Mutations.Rayo.IncomeMult` | 1 (sin efecto) | PENDIENTE V-22 |
| `Config.Species[clase].MaxFlightLevel`, `MaxDiveLevel` | Iniciales 5, Intermedios 10, Avanzados 15 | PENDIENTE (balance) |
| `Config.Upgrades.BaseCost[clase]` | 25, 150, 800 | PENDIENTE (balance) |
| `Config.Upgrades.CostGrowth` | 1,6 por nivel | PENDIENTE (balance) |
| `Config.Species[clase].BaseSellPrice` | 40, 250, 1 200 | PENDIENTE V-27 |
| `Config.Farm.CapacityCost[1..7]` | 100, 300, 800, 2 000, 5 000, 12 000, 30 000 | PENDIENTE (balance) |
| `Config.Farm.MaxRobuxCapacityLevel` | 5 | PENDIENTE T-09 |
| `Config.Monetization.RobuxUpgradeRespectsCap` | `true` | PENDIENTE V-26 |
| `Config.Monetization.IntentTimeoutSeconds` | 120 | Técnico |
| `Config.Monetization.InvalidTargetMode` | `"Credit"` | PENDIENTE T-17 |
| `ProductsConfig`: acelerar, subir nivel, ampliar | 19, 29 y 99 Robux | PENDIENTE T-09 |
| `Config.Weather.Scope` | `"Server"` | PENDIENTE V-21 |
| `Config.Weather.IntervalMinSeconds`, `IntervalMaxSeconds` | 240 y 480 | PENDIENTE V-21 |
| `Config.Weather.Phenomena.Tormenta` | Duración 60 s, impacto cada 5 s con probabilidad 0,25, mutación `Rayo` | PENDIENTE V-21 |
| `Config.Weather.MaxMutationsPerEgg` | 1 | PENDIENTE V-22 |

Fórmulas provisionales, todas en `Formulas`:

- Ingreso por segundo = ingreso base de la especie × multiplicador de etapa × multiplicador de variante × multiplicador de mutación × calidad.
- Costo de subir del nivel n al n+1 = costo base de la clase × crecimiento elevado a n, redondeado.
- Precio de venta = precio base de la especie × multiplicador de variante.

Los precios en Robux se fijan en el panel de creador, no en el código; `ProductsConfig` solo guarda el ID de cada producto y el efecto que da.

---

## 10. Criterios de aceptación

1. **Dado** un jugador nuevo, **cuando** entra, **entonces** su perfil se crea con la plantilla, `schemaVersion` actual y `StartingMoney`.
2. **Dado** un jugador con datos, **cuando** sale y vuelve a entrar, **entonces** dinero, animales, niveles, huevos y capacidad son idénticos.
3. **Dado** un fallo al abrir la sesión, **cuando** pasa `LoadTimeoutSeconds`, **entonces** el jugador es expulsado con mensaje y no se escribe ningún dato.
4. **Dado** un perfil con una versión de esquema anterior, **cuando** carga, **entonces** se migra y queda en la versión actual sin perder campos.
5. **Dado** un jugador con animales en casa, **cuando** pasan 60 segundos, **entonces** su dinero sube lo que indica `Formulas.IncomePerSecond` sumado para esos animales, con un error menor de una unidad.
6. **Dado** un animal montado o en tránsito, **cuando** pasa el tiempo, **entonces** no aporta ingreso.
7. **Dado** un animal bajo el tope y dinero suficiente, **cuando** el dueño mejora el vuelo, **entonces** se descuenta el costo de `Formulas`, el nivel sube en 1 y, al montarlo, vuela más rápido.
8. **Dado** un animal en el tope de su especie, **cuando** el dueño pide mejorar, **entonces** recibe `ActionRejected` con `MaxLevel` y no se cobra.
9. **Dado** dinero insuficiente, **cuando** pide mejorar, **entonces** recibe `NotEnoughMoney` y nada cambia.
10. **Dado** un huevo en eclosión, **cuando** el dueño compra acelerar y confirma, **entonces** el huevo eclosiona, el recibo queda anotado y el guardado se completa antes de dar la compra por concedida.
11. **Dado** un recibo ya procesado, **cuando** Roblox lo entrega otra vez, **entonces** no se aplica ningún efecto adicional.
12. **Dado** una compra cuyo huevo eclosionó antes de llegar el recibo, **cuando** llega, **entonces** el jugador recibe un crédito y un aviso, y la siguiente vez que acelera un huevo se gasta el crédito sin abrir compra.
13. **Dado** un fenómeno activo y huevos en eclosión, **cuando** ocurre un impacto, **entonces** un huevo recibe la mutación, todos ven el efecto y el animal que nace la conserva.
14. **Dado** un huevo ya mutado, **cuando** ocurre otro impacto sobre él, **entonces** no cambia.
15. **Dado** un jugador conectado, **cuando** cambia cualquier dato suyo, **entonces** su interfaz lo refleja en menos de medio segundo y ningún otro cliente recibe ese dato.
16. **Dado** un traspaso de animal por robo, **cuando** el servidor se detiene justo después, **entonces** al volver el animal está en un solo perfil.

---

## 11. Plan de prueba en Studio

Preparación:

- Activar el acceso de Studio a los servicios de API. Las compras en Studio son de prueba y no gastan Robux reales.
- Comandos de prueba: `Debug.SetMoney`, `Debug.GiveAnimal`, `Debug.GiveEgg`, `Debug.StartWeather(weatherId)`, `Debug.ReplayLastReceipt(player)`, `Debug.WipeProfile(player)`, `Debug.SetSchemaVersion(player, n)`.
- Iniciar con Test > Servidor local, 2 jugadores.

| # | Pasos | Resultado esperado |
|---|---|---|
| 1 | `WipeProfile` y entrar. | Perfil nuevo con la plantilla y dinero inicial. |
| 2 | Dar dinero y animales, detener el servidor, volver a iniciar. | Todo igual que antes. |
| 3 | Dar dos animales a un jugador y esperar 60 s. | El dinero sube lo calculado; el otro jugador no ve ese dinero. |
| 4 | Montar uno de los dos animales y esperar 60 s. | Solo genera el que está en casa. |
| 5 | Mejorar el vuelo hasta el tope de la especie. | El costo crece según la fórmula; al llegar al tope, `MaxLevel`. |
| 6 | `SetMoney(0)` y pedir mejorar. | `NotEnoughMoney`. |
| 7 | Con un huevo en eclosión, comprar acelerar. | Eclosiona; aviso `PurchaseApplied`. |
| 8 | `ReplayLastReceipt`. | Ningún efecto. |
| 9 | Guardar una intención de acelerar, esperar a que el huevo eclosione y luego confirmar la compra. | Crédito y aviso `PurchaseCredited`. Dar otro huevo y acelerar: se gasta el crédito sin ventana de compra. |
| 10 | `StartWeather("Tormenta")` con tres huevos en eclosión repartidos en dos granjas. | Efecto de clima en ambos clientes; algún huevo recibe la mutación; el animal que nace la conserva tras reiniciar. |
| 11 | `StartWeather` sin huevos. | Clima visible, ningún error. |
| 12 | `SetSchemaVersion(player, 0)` con una migración de prueba de 0 a 1 y volver a entrar. | Perfil migrado a la versión actual. |
| 13 | Forzar un fallo de carga con un comando de prueba. | Expulsión con mensaje; al volver sin el fallo, los datos están intactos. |
| 14 | **Exploit, spam.** Enviar `RequestUpgradeStat` 200 veces seguidas con dinero para 3 mejoras. | Exactamente 3 niveles y el dinero nunca queda negativo. |
| 15 | **Exploit, animal ajeno.** Mejorar un `animalId` del otro jugador. | `NotOwner`. |
| 16 | **Exploit, payload inválido.** `stat` igual a `"Money"`, a un número y ausente; `animalId` como tabla. | Ningún cambio y ningún error en el servidor. |
| 17 | **Exploit, acción falsa.** `RequestRobuxAction` con una acción inexistente y con el `eggId` de otro jugador. | Rechazado; no se abre ninguna compra. |
| 18 | **Exploit, producto cruzado.** Guardar la intención de ampliar capacidad y hacer llegar un recibo del producto de acelerar con un comando de prueba. | Se aplica o acredita el efecto de acelerar, nunca el de ampliar. |
| 19 | **Exploit, reloj.** Cambiar la hora del sistema del equipo de pruebas a mitad de una eclosión. | La cuenta atrás y el dinero no se alteran. |
| 20 | **Exploit, remotes de salida.** Desde el cliente, disparar `StateDelta` y `Notify` hacia el servidor. | Sin efecto. |
| 21 | Salir y volver a entrar diez veces seguidas lo más rápido posible. | Nunca se pierde ni se duplica nada; como mucho, una espera al cargar. |
| 22 | Con 10 jugadores y 20 animales cada uno, observar el servidor 5 minutos. | El bucle de ingreso no aparece como carga apreciable. |

---

## 12. Tareas

Roles: **SV** scripter de servidor, **CL** scripter de cliente, **3D** builder, **UI**.

| # | Tarea | Rol | Días | Depende de |
|---|---|---|---|---|
| EC-01 | `DataService`: plantilla, abrir sesión, expulsar si falla, cerrar al salir, almacén de Studio. | SV | 1 | Fase 0 |
| EC-02 | `DataService`: `Update`, migraciones sobre copia y `SaveNow`. | SV | 0,5 | EC-01 |
| EC-03 | `ReplicationService`: `GetInitialState`, cola de cambios y envío agrupado. | SV | 0,5 | EC-02 |
| EC-04 | `StateController`: copia local, aplicar cambios y avisar a la interfaz. | CL | 0,5 | EC-03 |
| EC-05 | `EconomyService`: `Add`, `TrySpend`, tope y contador. | SV | 0,5 | EC-02 |
| EC-06 | `Formulas` y los Config de economía con valores de prueba. | SV | 0,5 | Fase 0 |
| EC-07 | Ingreso pasivo: ingreso por jugador calculado por evento y bucle de 1 Hz. | SV | 1 | EC-05, EC-06, Granja G-07 |
| EC-08 | Mejoras con `RequestUpgradeStat`. | SV | 0,5 | EC-05, EC-06, Granja G-07 |
| EC-09 | HUD de dinero e ingreso por segundo; botones de mejora en `FarmMenu`. | UI | 1 | EC-04, EC-08 |
| EC-10 | `MonetizationService`: intenciones, apertura de compra, `ProcessReceipt`, recibos y créditos. | SV | 1 | EC-02 |
| EC-11 | Efectos de compra y confirmación por guardado: acelerar, subir nivel, ampliar. | SV | 0,5 | EC-10, Granja G-06 y G-09 |
| EC-12 | `Shop` y botones de Robux en `HatchPanel` y `FarmMenu`. | UI | 1 | EC-10 |
| EC-13 | Crear los productos en el panel de creador y cargar sus ID en `ProductsConfig`. | UI | 0,5 | T-09 decidido |
| EC-14 | `WeatherService`: calendario, atributos, impactos y `MutationApplied`. | SV | 1 | Granja G-06 |
| EC-15 | `WeatherController`: cielo, lluvia, rayos y marca de mutación en huevos y animales. | CL | 1 | EC-14 |
| EC-16 | Efectos y sonidos de clima y de mutación. | 3D | 1 | — |
| EC-17 | Módulo de pruebas y ejecución del plan de la sección 11. | SV, CL | 1 | Todas |

Total aproximado: 13 días de trabajo, de los que unos 7,5 son del scripter de servidor. EC-01 a EC-05 son la Fase 1 y bloquean a todos los demás sistemas; el resto puede esperar a las Fases 3 y 7.

---

## Pendientes a decidir antes de programar este sistema

Ordenados por cuánto bloquean.

**Bloquean el inicio**

1. **V-25** Cobro automático o manual del dinero pasivo, y qué animales generan. El cobro manual añade un remote y cambia la interfaz.
2. **P-01** Si variantes y kg afectan estadísticas, dinero o solo el aspecto, y qué es el "rango".
3. **V-24** Qué es la "calidad" que el GDD nombra como factor del dinero.
4. **T-09 y V-26** Lista exacta de productos de Robux y si las mejoras compradas respetan el tope.
5. **T-19** Confirmar con la política de Roblox si acelerar una eclosión con Robux obliga a mostrar probabilidades. Hay que resolverlo antes de publicar cualquier compra.

**Bloquean una tarea concreta**

6. **V-22** Efecto de la mutación y si se acumulan (EC-07, EC-14).
7. **V-21** Qué fenómenos entran al MVP y si son por servidor o por granja (EC-14).
8. **V-27** Fórmula del precio de venta (EC-06).
9. **V-28** Cómo se combinan mejoras y estadísticas iniciales (EC-06; compartido con el Sistema 2).
10. **T-17** Qué hacer con una compra sin objetivo válido (EC-10).
11. **V-29** Momentos de guardado, si se quiere algo distinto de lo provisional (EC-02).
12. **P-07** Intercambios: confirmar que quedan fuera del MVP.

**Solo valores; se ajustan al final**

13. Ingresos, multiplicadores de etapa y de variante.
14. Topes de nivel, costos de mejora y de capacidad, precios de venta.
15. Precios en Robux.
16. Frecuencia, duración y probabilidad de los fenómenos.
17. **T-18** Dinero inicial y tope.

**Aprobación aparte:** el cambio de esquema de la sección 4.4 (`purchases.credits`).

---

## Fuente

- Política de ítems aleatorios de pago de Roblox: https://create.roblox.com/docs/en-us/production/monetization/paid-random-items
