# UI/UX y lista de assets del MVP

Fase de planeación. Este documento define qué pantallas y qué assets hay que producir para que builders, 3D y UI trabajen en paralelo a los scripters. No contiene código.

Fuentes: GDD (`Idea_general_del_juego.pdf`), `arquitectura-sistemas-mvp.md`, `arquitectura-tecnica-skill1.md` (árbol del Explorer, contrato de remotes y atributos), las cuatro specs de la Skill 2 y `balance-economia.md`.

Convenciones:

- **MVP** entra en el lanzamiento. **Act. 1** queda para la Actualización 1.
- **PENDIENTE X-xx** depende de una decisión abierta. Donde aplica se dan las variantes.
- Los datos de cada elemento vienen de una de estas fuentes:
  - **`StateController`:** datos privados del jugador (dinero, animales, huevos, capacidad). Los recibe por `GetInitialState` y `StateDelta`.
  - **Atributo:** estado público que cualquier cliente lee (contrato 2.4 y cambios de las specs).
  - **Remote:** un evento puntual (`Notify`, `ActionRejected`, `HatchResult`, `AttackResolved`, `MutationApplied`, `MotherSync`).
  - **Config:** valores fijos en `Shared/Config`, más las fórmulas de `Shared/Util/Formulas` y `FlightMath`. El cliente los usa para mostrar números; el servidor siempre recalcula.

---

## 0. Decisiones y supuestos usados

| Tema | Qué se usa aquí | Origen |
|---|---|---|
| Plataformas | PC y móvil. Cada acción tiene botón táctil; nada depende solo del teclado. El mando no entra en el MVP. | S-01 (decidido) |
| Picada | Se activa sola al apuntar hacia abajo: no lleva botón. | S-03 |
| Interacciones de mantener pulsado | ProximityPrompt (recoger huevo, robar animal, huevo suspendido). UI solo define su aspecto. | S-19 |
| Desmontar | Solo dentro de la granja propia. | S-05 |
| Reiniciar personaje | Desactivado: no aparece en Ajustes. | S-21 |
| Etapas | 3 en el MVP, como dicen el GDD y esta skill. El balance trabaja con 8 y recomienda lanzar 6: **PENDIENTE (pregunta 1 del balance)**. Cada etapa extra suma una fila a cada tabla de assets sin cambiar la UI. | GDD §11, balance |
| Especies | 6 en el MVP, 2 por etapa (común 75 % y rara 25 %, modelo del balance). Ver tabla abajo. Una tercera especie por etapa, hasta 9, sería Act. 1. **PENDIENTE V-30**: lista y clase de cada especie. | Balance §3 |
| Variantes y kg | Opción (a) del balance: Oro y Diamante cambian el dinero y el aspecto; el kg cambia solo el tamaño (escala 0,8 a 1,4). **PENDIENTE P-01**: si se elige (b), la ficha muestra también el bono de estadísticas. | Balance §5 |
| Granja | Capacidad inicial 6, máximo 20 en 7 ampliaciones; 3 incubadoras. Corral físico o inventario: **PENDIENTE P-02**, con dos variantes de menú (sección 3.1). | Balance §9 |
| Día y noche | Día de 5 min y noche de 2 min (objetivo de ritmo). **PENDIENTE P-03** para los valores finales; la UI solo muestra la cuenta atrás. | Balance §1 |
| Clima | Un fenómeno en el MVP, Tormenta, con la mutación Rayo. El resto: **PENDIENTE V-21**. Efecto de la mutación: **PENDIENTE V-22**. | Spec Sistema 4 |
| Compras con Robux | Acelerar eclosión, subir un nivel y ampliar capacidad, con los precios propuestos por el balance. **PENDIENTE T-09 y V-26**. Mostrar probabilidades al acelerar: **PENDIENTE T-19**. | Balance §11 |
| Marcador del ladrón | Variante (a): el dueño ve un marcador sobre el ladrón mientras dura el robo. **PENDIENTE T-15**. | Spec Sistema 3 |
| Intercambios | No entran en el MVP. **PENDIENTE P-07**. Si se aprueban, son Act. 1 con su propia pantalla. | GDD §12 |
| Estado de la madre | Atributos `MotherState` y `MotherTargetUserId` en cada nido, no el remote `MotherStateChanged`. | Cambio de contrato, spec Sistema 2 |
| Estado del animal en el slot | Atributo `Status` (`Home`, `Mounted`, `InTransit`) en cada `AnimalSlot`. | Cambio de contrato, spec Sistema 1 |

**Especies del MVP** (nombres provisionales del balance; los que no tienen nombre llevan un ID de trabajo):

| Etapa | Clase | Común (75 %) | Rara (25 %) | Huevo |
|---|---|---|---|---|
| 1, Básicos (copas de árboles) | Iniciales | Torcaza | Básico B | `Egg_Stage1` |
| 2, Intermedios | Intermedios | Águila | Cóndor | `Egg_Stage2` |
| 3, Avanzados | Avanzados | Especial A | Especial B | `Egg_Stage3` |
| Árbol tutorial | — | Mismo pool que la etapa 1 | | `Egg_Tutorial` |

En el balance el Cóndor es la común de su propia etapa. Aquí ocupa el lugar de la rara de la etapa 2 porque el GDD agrupa "águilas y cóndores" en la misma clase. **PENDIENTE V-30.**

---

## 1. Mapa de pantallas

```mermaid
flowchart TD
    Join([Entrar al servidor]) --> Loading[Pantalla de carga]
    Loading -->|perfil cargado| HUD
    Loading -->|perfil no carga| Kick[Mensaje de expulsión de Roblox]

    subgraph Visibles["Siempre visibles"]
        HUD[HUD por contexto]
        Notif[Notificaciones]
        Mobile[MobileControls, solo táctil]
    end

    HUD -->|botón Granja| FarmMenu[Granja: lista de animales]
    FarmMenu -->|tocar un animal| Card[Ficha de animal]
    Card -->|Mejorar| Upg[Mejoras: vuelo y picada]
    Card -->|Vender| SellConfirm[Confirmar venta]
    Card -->|Mover| MoveMode[Elegir slot - PENDIENTE P-02]
    Card -->|Montar| Mounted[HUD montado]
    FarmMenu -->|Ampliar capacidad| Expand[Confirmar ampliación]

    HUD -->|botón Huevos| Hatch[Eclosión]
    Hatch -->|Acelerar| RobuxPrompt[Compra de Roblox]
    Upg -->|Subir con Robux| RobuxPrompt
    Expand -->|Ampliar con Robux| RobuxPrompt

    HUD -->|botón Tienda| Shop[Tienda Robux]
    Shop --> RobuxPrompt
    HUD -->|botón Ajustes| Settings[Ajustes]

    Mounted -->|Desmontar dentro de la granja| HUD
    Notif -.->|tocar aviso de eclosión| Hatch
    Notif -.->|tocar aviso de robo| HUD
```

Reglas de navegación:

- Un solo menú abierto a la vez. Abrir otro cierra el anterior; Escape (PC) o la X (táctil) vuelve al HUD.
- Con un menú abierto, el personaje no camina ni vuela. Montado, solo se abren Ajustes y la Tienda; el resto de botones de menú se ocultan.
- Si el jugador queda inconsciente o empieza a llevar botín, se cierra cualquier menú.
- La compra con Robux abre la ventana nativa de Roblox. La UI propia solo muestra qué se compra y el precio antes de abrirla.

---

## 2. HUD por contexto

Posiciones según una pantalla dividida en 9 zonas (superior/centro/inferior × izquierda/centro/derecha). Todo respeta el área segura de Roblox (`ScreenInsets = CoreUISafeInsets`), así que nada queda bajo los botones del sistema ni bajo la muesca del móvil.

Elementos comunes a todos los contextos:

| Elemento | Posición | Dato | Fuente | Prioridad |
|---|---|---|---|---|
| Dinero | Superior centro | `money`, abreviado desde 1 M (1,25 M) | `StateController` | MVP |
| Ingreso por segundo | Bajo el dinero, más pequeño | Suma de `Formulas.IncomePerSecond` de los animales en estado `Home` | `StateController` + `Formulas` | MVP |
| Fase día/noche y cuenta atrás | Superior derecha | Icono sol o luna y `PhaseEndsAt − ahora` | Atributos `DayPhase` y `PhaseEndsAt` en `Workspace` | MVP |
| Clima activo | Junto a la fase | Icono del fenómeno y tiempo restante | Atributos `WeatherId` y `WeatherEndsAt` | MVP |
| Botón Ajustes | Superior izquierda | — | — | MVP |

Las cuentas atrás se calculan con `workspace:GetServerTimeNow()`, nunca con el reloj del dispositivo (contrato 2.4).

### 2.1 A pie en la granja

```
┌───────────────────────────────────────────────────────────┐
│ [⚙]              $ 12.450                   ☀ 3:12  ⛈ 0:40 │
│                  +8,4 /s                                  │
│ [🐔 Granja 6/8]                                            │
│ [🥚 Huevos 1✓]                                             │
│ [🛒 Tienda ]                                               │
│                                                           │
│                    (mundo 3D)                             │
│                                                           │
│                                   [ prompts del mundo ]   │
└───────────────────────────────────────────────────────────┘
```

| Elemento | Posición | Dato | Fuente | Prioridad |
|---|---|---|---|---|
| Botón Granja con contador | Izquierda, columna de botones | Animales / capacidad | `StateController` (`animals`, `farm.capacityLevel`) + `FarmConfig` | MVP |
| Botón Huevos con insignia | Bajo Granja | Huevos eclosionando; marca ✓ si alguno terminó en los últimos segundos | `StateController` (`eggs`) y `HatchResult` | MVP |
| Botón Tienda | Bajo Huevos | — | — | MVP |
| Estado de la granja | Solo de noche, bajo la fase | Escudo "Protegida" o escudo roto "Expuesta" | Atributo `Protected` de `Farms/Farm_nn` | MVP |

Los botones de la columna izquierda miden 64×64 px en la resolución de referencia (ver sección 9) y se separan 12 px.

### 2.2 Montado volando

```
┌───────────────────────────────────────────────────────────┐
│ [⚙]              $ 12.450                   ☀ 3:12        │
│                  +8,4 /s                                  │
│  ETAPA 2 ▮▮▯                                              │
│  ↑ 412 m                                                  │
│                         ✛                                 │
│                                                           │
│  ⌂ 230 m ←                                  [ATACAR ◔]    │
│                          [DESMONTAR]         [ACELERAR]   │
└───────────────────────────────────────────────────────────┘
```

| Elemento | Posición | Dato | Fuente | Prioridad |
|---|---|---|---|---|
| Indicador de etapa | Izquierda | Etapa actual y altura; las barras marcan las 3 etapas | Altura de la montura comparada con `StagesConfig` | MVP |
| Retícula | Centro | Hacia dónde apunta la cámara (dirige el vuelo, S-02). Se pone roja si hay un jugador dentro del alcance y el cono del ataque. | `CombatConfig` + posiciones locales | MVP |
| Flecha a mi granja | Inferior izquierda | Dirección y distancia a mi `DeliveryZone` | Posición de `Farms/Farm_nn` del `farmId` | MVP |
| Botón Acelerar | Inferior derecha, el más grande | Mantener pulsado para acelerar (S-02). En PC, la tecla que defina `InputController`. | — | MVP, **PENDIENTE T-12** |
| Botón Atacar con cooldown | Sobre Acelerar | Relleno circular que se vacía durante el cooldown | `AttackResolved` (atacante = yo) + `CombatConfig` | MVP, **PENDIENTE T-12 y P-04** |
| Botón Desmontar | Inferior centro | Solo visible dentro de la granja propia (S-05) | Posición local dentro de `CorralZone` | MVP |
| Velocidad actual | Bajo la etapa | Velocidad y velocidad máxima del animal | `FlightMath` | Act. 1 |

Se ocultan Granja, Huevos y Tienda. Los botones de acelerar y atacar existen en PC solo como referencia de teclas, en pequeño; en táctil son los botones reales de `MobileControls`.

### 2.3 Llevando huevo (o animal robado)

Mismo HUD que montado, más:

| Elemento | Posición | Dato | Fuente | Prioridad |
|---|---|---|---|---|
| Tarjeta de botín | Superior centro, bajo el dinero | Icono del huevo (color del tipo) y "Llévalo a tu granja" | Atributo `CarryEggTypeId` del jugador | MVP |
| Flecha a mi granja resaltada | Inferior izquierda | Igual que la normal, pero pulsando y más grande | Igual | MVP |
| Haz de luz sobre mi zona de entrega | Mundo 3D | Columna de luz que solo ve el portador | Posición de `DeliveryZone` | MVP |
| Aviso de incubadoras llenas | Bajo la tarjeta | "Tus 3 incubadoras están ocupadas" si llega sin sitio | `StateController` (`eggs`) + `FarmConfig.MaxIncubating` | MVP, **PENDIENTE T-08 y V-23** (qué pasa al entregar sin sitio) |
| Animal robado (ladrón) | Tarjeta de botín | Silueta de la especie y "Entrégalo antes de que te atrapen" | Atributo `CarryAnimalId` + `Status = InTransit` del slot | MVP |

En el modo tutorial (huevo a pie) la tarjeta dice "Llévalo a la zona brillante de tu granja" y no hay flecha de vuelo.

### 2.4 Perseguido por la madre

Se activa cuando un nido tiene `MotherTargetUserId` igual a mi `UserId` y `MotherState = Chasing` (los estados de la madre son `Sleeping`, `Chasing` y `Returning`).

```
┌───────────────────────────────────────────────────────────┐
│ ░░            ¡LA MADRE TE PERSIGUE!                    ░░ │
│ ░░            ████████░░░░  18 m                        ░░ │
│                                                           │
│  ◀ (madre)                 ✛                              │
│                                                           │
│        Apunta hacia abajo para ir en picada ↓             │
└───────────────────────────────────────────────────────────┘
```

| Elemento | Posición | Dato | Fuente | Prioridad |
|---|---|---|---|---|
| Banner de persecución | Superior centro | Texto fijo mientras dure | Atributos `MotherState` y `MotherTargetUserId` del nido | MVP |
| Barra de distancia | Bajo el banner | Distancia madre–montura; se vuelve roja por debajo de 20 studs | Posición de la madre por `MotherSync` | MVP |
| Indicador en el borde | Borde de pantalla | Flecha hacia la madre cuando está fuera de cámara | `MotherSync` | MVP |
| Viñeta roja | Bordes | Intensidad según cercanía | `MotherSync` | MVP |
| Consejo de picada | Inferior centro | Solo en las 3 primeras persecuciones de la cuenta | `counters.eggsDelivered` < 3 en `StateController` | MVP |

Qué pasa cuando la madre alcanza al jugador: **PENDIENTE V-01**. La UI reserva un aviso "La madre recuperó su huevo" (sección 4) por si esa es la regla elegida.

### 2.5 Inconsciente

Se activa mientras `StunnedUntil` del jugador sea mayor que la hora del servidor.

| Elemento | Posición | Dato | Fuente | Prioridad |
|---|---|---|---|---|
| Filtro de pantalla | Toda | Desaturado y ligero desenfoque | `StunnedUntil` | MVP |
| Cuenta atrás | Centro | "Aturdido 1,5 s" | `StunnedUntil` − hora del servidor | MVP |
| Aviso de huevo perdido | Bajo la cuenta | "Tu huevo quedó flotando: recupéralo en 8 s" con marcador 3D sobre el huevo | Part en `Runtime/SuspendedEggs` (`EggTypeId`, `ExpiresAt`) | MVP |
| Botones táctiles | Inferior derecha | En gris y sin respuesta | `StunnedUntil` | MVP |

### 2.6 Noche con granja expuesta

Se activa si es de noche y `Protected = false` en mi granja.

| Elemento | Posición | Dato | Fuente | Prioridad |
|---|---|---|---|---|
| Banner persistente | Superior centro | "Tu granja está expuesta" con escudo roto | Atributos `DayPhase` y `Protected` | MVP |
| Flecha a mi granja | Inferior izquierda | Dirección y distancia al corral | Posición de `CorralZone` | MVP |
| Aviso de noche próxima | Superior centro | "La noche empieza en 20 s: vuelve a tu corral", `NightWarningSeconds` (20 s) antes del cambio | `PhaseEndsAt` | MVP |
| Robo en curso | Sustituye al banner | "¡Te están robando a [especie]!", nombre del ladrón y marcador sobre él | `Notify AnimalStolen` + `CarryAnimalId` de los jugadores | MVP, marcador **PENDIENTE T-15** |
| Consejo de recuperación | Bajo el aviso | "Golpéalo para recuperarlo". Si estoy a pie: "Monta un animal para perseguirlo". | Atributo `Mounted` propio | MVP |

---

## 3. Menús

Los números de los wireframes son de ejemplo. Todos los menús son paneles centrados con fondo semitransparente detrás, X arriba a la derecha y título a la izquierda. En móvil ocupan el 90 % del ancho; en PC, como máximo 720 px. Leen solo de `StateController` y de Config; las acciones envían el remote del contrato y esperan el `StateDelta` o el `ActionRejected`.

Estados comunes:

| Estado | Cómo se ve |
|---|---|
| Cargando | Mientras `StateController` no tiene la foto inicial: esqueleto gris de la lista, sin botones activos. |
| Acción en curso | El botón pulsado muestra un indicador giratorio y se desactiva hasta recibir `StateDelta` o `ActionRejected`, o hasta 3 s. |
| Error | `ActionRejected` → mensaje bajo el botón con el texto del `ErrorCode` (tabla de la sección 4.2), durante 3 s. |
| Sin dinero | El botón de compra se ve gris con el precio en rojo; al tocarlo vibra y muestra "Te faltan $X". |

### 3.1 Granja: lista de animales

```
┌──────────────────────────────────────────────┐
│ MI GRANJA                 Capacidad 6/8   [X] │
│ ┌──────────────────────────────────────────┐ │
│ │ Ordenar: [Ingreso ▾]   Filtro: [Todos ▾] │ │
│ ├──────────────────────────────────────────┤ │
│ │ [ico] Águila   ORO   7,2 kg   +12/s  [>] │ │
│ │ [ico] Torcaza        0,6 kg   +1/s   [>] │ │
│ │ [ico] Torcaza  🌩    0,4 kg   +1/s   [>] │ │
│ │ [ico] Básico B       0,8 kg   +2/s   [>] │ │
│ │ ...                                      │ │
│ └──────────────────────────────────────────┘ │
│ [ Ampliar capacidad  $700 ]  [ R$ 19 ]       │
└──────────────────────────────────────────────┘
```

| Elemento | Dato | Fuente | Prioridad |
|---|---|---|---|
| Fila de animal | Icono de especie, nombre, insignia de variante, icono de mutación, kg, ingreso/s | `animals` + `SpeciesConfig` + `Formulas.IncomePerSecond` | MVP |
| Marca de estado | "Montado" o "Robándose" sobre la fila, con la fila en gris | `Status` del slot | MVP |
| Capacidad | Animales / capacidad | `animals` + `farm.capacityLevel` + `FarmConfig` | MVP |
| Ampliar con dinero | Costo del siguiente nivel | `Formulas.CapacityCost` | MVP |
| Ampliar con Robux | Precio en R$ | `ProductsConfig` (cliente: solo precio y nombre) | MVP, **PENDIENTE T-09** |
| Ordenar y filtrar | Por ingreso, kg, especie o etapa; filtro por etapa y variante | Local | Act. 1 |

Estados: **vacío** → "Aún no tienes animales. Roba el huevo del árbol de tu granja" con flecha al árbol (enlaza con el onboarding). **Capacidad al máximo** → el botón dice "Capacidad máxima" y se desactiva.

**Variantes por P-02 (PENDIENTE):**

- **(a) Corral físico.** La lista es la del corral; cada fila lleva su número de slot. "Mover" abre una cuadrícula con los 20 slots (los ocupados en gris), y elegir uno envía `RequestMoveAnimal`.
- **(b) Inventario inactivo.** Dos pestañas: "En el corral (generan dinero)" y "Guardados". Cada fila tiene "Sacar" o "Guardar". El contador pasa a ser "Activos X/Y · Guardados Z". Hace falta un remote nuevo que hoy no está en el contrato.

### 3.2 Ficha de animal

```
┌──────────────────────────────────────────────┐
│ [<] ÁGUILA                     ORO  🌩    [X] │
│ ┌──────────┐  Etapa 2 · Intermedios · Común  │
│ │ vista 3D │  7,2 kg (rango 4–12)            │
│ │ girando  │  Ingreso: +12 /s                │
│ └──────────┘  Nacido: hace 2 h               │
│                                              │
│  Vuelo   ▮▮▮▮▮▯▯▯▯▯▯▯▯▯  5 / 14   [Mejorar]  │
│  Picada  ▮▮▮▯▯▯▯▯▯▯▯▯▯▯  3 / 14   [Mejorar]  │
│                                              │
│ [ MONTAR ]   [ Mover ]   [ Vender $1.800 ]   │
└──────────────────────────────────────────────┘
```

| Elemento | Dato | Fuente | Prioridad |
|---|---|---|---|
| Vista 3D | Modelo de la especie con su variante y escala por kg, girando | `Assets/Animals` + `kg` + `variant` | MVP |
| Encabezado | Especie, variante, mutación, etapa, clase, rareza | `animals[id]` + `SpeciesConfig` | MVP |
| kg y rango | kg del animal y rango de su especie | `animals[id].kg` + `EggsConfig` | MVP |
| Ingreso | Ingreso/s con variante aplicada | `Formulas.IncomePerSecond` | MVP |
| Barras de vuelo y picada | Nivel actual / tope de la especie | `flightLevel`, `diveLevel` + `SpeciesConfig` | MVP |
| Estadística inicial | "Vuelo inicial +2 %" si la tirada no es 1,00 | `baseFlight`, `baseDive` | Act. 1 |
| Rango y ataque | Nombre del ataque de su clase | `SpeciesConfig` | MVP, **PENDIENTE P-01** (qué es el "rango") |
| Montar | Solo activo a pie, dentro de mi granja y con `Status = Home` | `StateController` + posición + `Status` | MVP |
| Vender | Precio de venta | `Formulas.SellPrice` | MVP |

Acciones:

- **Mejorar:** abre la sección 3.3 sobre esa estadística.
- **Montar:** envía `RequestMount`, cierra el menú y pasa al HUD montado.
- **Mover:** solo en la variante (a) de P-02.
- **Vender:** pide confirmación. "¿Vender Águila ORO 7,2 kg por $1.800? No se puede deshacer." El botón de confirmar se activa tras 1 s para evitar toques sin querer. Si el animal es Oro, Diamante o tiene mutación, se pide escribir o mantener pulsado 1,5 s.

Estados: **montado o en tránsito** → Vender, Mover y Mejorar se desactivan con el texto "No disponible mientras está montado" o "…mientras lo roban" (criterio 9 de Granja, criterio 16 de PvP).

### 3.3 Mejoras

Panel lateral dentro de la ficha, para no cambiar de pantalla.

```
┌──────────────────────────────────────────────┐
│ MEJORAR VUELO · Águila                   [X] │
│   Nivel 5 → 6                                │
│   Velocidad 72 → 74 studs/s (+2,5 %)         │
│   Para la etapa 3 necesitas nivel 9          │
│                                              │
│   [ Mejorar  $43.000 ]     [ R$ 9 ]          │
│   Te quedan 9 niveles                        │
└──────────────────────────────────────────────┘
```

| Elemento | Dato | Fuente | Prioridad |
|---|---|---|---|
| Nivel actual → siguiente | `flightLevel` o `diveLevel` | `StateController` | MVP |
| Velocidad antes → después | `FlightMath` con el nivel actual y el siguiente | `FlightMath` + `SpeciesConfig` | MVP |
| Objetivo | Nivel de referencia para la etapa siguiente (60 % del tope) | `StagesConfig` / balance §6 | MVP |
| Costo | `Formulas.UpgradeCost` | `Formulas` | MVP |
| Botón Robux | Precio por nivel; se oculta al superar el 30 % del tope | `ProductsConfig` | MVP, **PENDIENTE V-26** |

Acción: "Mejorar" envía `RequestUpgradeStat`. Se puede mantener pulsado para comprar niveles seguidos: un pedido cada 0,3 s, dentro del límite de 5/s del contrato.

Estados: **tope alcanzado** → "Nivel máximo" sin botón (`MaxLevel`); **sin dinero** → estado común.

### 3.4 Eclosión

```
┌──────────────────────────────────────────────┐
│ HUEVOS EN ECLOSIÓN                 2 / 3  [X] │
│ ┌──────┐ Huevo etapa 2          ⛈ ¡Tormenta! │
│ │ 🥚   │ ▮▮▮▮▮▮▯▯▯▯  1:05                     │
│ └──────┘                 [ Acelerar R$ 9 ]   │
│ ┌──────┐ Huevo etapa 1                       │
│ │ 🥚🌩 │ ▮▮▮▮▮▮▮▮▮▯  0:12  Mutado: Rayo       │
│ └──────┘                 [ Acelerar R$ 5 ]   │
│ ┌──────┐                                     │
│ │  +   │ Incubadora libre: trae un huevo     │
│ └──────┘                                     │
└──────────────────────────────────────────────┘
```

| Elemento | Dato | Fuente | Prioridad |
|---|---|---|---|
| Ranura de incubadora | Tipo de huevo, barra y tiempo restante | `eggs` (`startedAt`, `hatchAt`) | MVP |
| Marca de mutación | Icono y nombre | `eggs[id].mutationId` y `MutationApplied` | MVP |
| Aviso de clima | "¡Tormenta! Tus huevos pueden mutar" | Atributo `WeatherId` | MVP |
| Acelerar | Precio por etapa del huevo | `ProductsConfig` | MVP, **PENDIENTE T-09** |
| Crédito a favor | "Tienes 1 aceleración gratis" en lugar del precio | `purchases.credits.SkipHatch` | MVP |
| Probabilidades del huevo | Lista de especies posibles con su porcentaje | Copia de solo lectura (S-23) | **PENDIENTE T-19**: obligatorio si la política de Roblox lo exige al vender aceleración |

Acción: "Acelerar" envía `RequestRobuxAction { action = "SkipHatch", targetId = eggId }`. El servidor abre la compra. Al confirmarse llega `HatchResult` y se reproduce el revelado (sección 4).

Estados: **vacío** → 3 ranuras "Trae un huevo del cielo"; **huevo listo sin conexión** → al entrar, el animal ya está en la granja y se muestra un aviso "Mientras no estabas nació…" (criterio 7 de Granja).

### 3.5 Tienda Robux

```
┌──────────────────────────────────────────────┐
│ TIENDA                                   [X] │
│ ┌───────────────┐ ┌───────────────┐          │
│ │ Acelerar      │ │ Subir nivel   │          │
│ │ eclosión      │ │ de un animal  │          │
│ │ desde R$ 5    │ │ desde R$ 5    │          │
│ └───────────────┘ └───────────────┘          │
│ ┌───────────────┐                            │
│ │ Ampliar       │   Las compras aceleran,    │
│ │ granja        │   no saltan el juego.      │
│ │ desde R$ 19   │                            │
│ └───────────────┘                            │
└──────────────────────────────────────────────┘
```

El balance pone precios para 8 etapas; con 3 hay que reasignarlos (**PENDIENTE**). Cada tarjeta lleva al lugar donde se aplica la compra (Eclosión, lista de animales o ampliación), porque todas necesitan un objetivo. La tienda no vende nada sin objetivo en el MVP.

| Producto | Precio propuesto | Prioridad |
|---|---|---|
| Acelerar eclosión | Desde 5 R$, sube con la etapa del huevo (balance §11) | MVP, **PENDIENTE T-09** |
| Subir un nivel | Desde 5 R$, sube con la etapa de la especie (balance §11) | MVP, **PENDIENTE V-26** |
| Ampliar capacidad | 19 / 19 / 19 / 39 / 39 / 39 / 99 R$ | MVP, **PENDIENTE T-09** |
| Pases de juego u otras ventajas | — | Act. 1, sin definir |

Estados: **compra pendiente** → "Esperando confirmación…" mientras el servidor guarda (criterio 10 del Sistema 4); **compra acreditada** → aviso `PurchaseCredited` si el objetivo ya no era válido.

### 3.6 Ajustes

```
┌──────────────────────────────────────────────┐
│ AJUSTES                                  [X] │
│ Música              [━━━━━━●━━]              │
│ Efectos             [━━━━━━━━●]              │
│ Sensibilidad vuelo  [━━━━●━━━━]              │
│ Invertir eje Y      [ No | Sí ]              │
│ Mostrar consejos    [ Sí | No ]              │
│ Calidad de efectos  [ Baja | Media | Alta ]  │
└──────────────────────────────────────────────┘
```

| Ajuste | Para qué | Prioridad |
|---|---|---|
| Música y efectos | Volumen de los grupos de `SoundService` | MVP |
| Sensibilidad de vuelo e invertir eje Y | La cámara dirige el vuelo (S-02) | MVP |
| Mostrar consejos | Oculta los consejos del onboarding | MVP |
| Calidad de efectos | Menos partículas en móviles lentos | Act. 1 |

Guardar los ajustes entre sesiones necesita un campo nuevo en el esquema del DataStore: **PENDIENTE**. Sin él, duran solo la sesión. No hay botón de reiniciar personaje (S-21).

---

## 4. Notificaciones y feedback

Reglas de la cola (`NotificationController` y ScreenGui `Notifications`):

- **Alta:** banner centrado con sonido. Interrumpe a los de prioridad media y baja y no se acumula: si llega otro de prioridad alta, reemplaza al anterior.
- **Media:** toast a la derecha, 4 s. Como máximo 3 en pantalla; los demás esperan en cola.
- **Baja:** toast pequeño, 2,5 s, o solo sonido o efecto en el mundo.
- Todo aviso importante lleva sonido además de texto, y nada depende solo del color (sección 9).

### 4.1 Eventos

| Evento | Tipo | Prioridad | Fuente | Texto de ejemplo | MVP / Act. 1 |
|---|---|---|---|---|---|
| Te roban un animal | Banner + sonido de alarma + viñeta roja breve | Alta | `Notify AnimalStolen` | "¡[Jugador] te está robando a Águila!" | MVP |
| Recuperaste el animal | Toast + sonido positivo | Media | `Notify AnimalRecovered` | "Recuperaste a Águila" | MVP |
| El ladrón entregó tu animal | Toast + sonido triste | Media | `Notify AnimalLost` | "[Jugador] se llevó a Águila" | MVP |
| Robo entregado (ladrón) | Toast + fanfarria | Media | `Notify AnimalGained` | "¡Águila ahora es tuya!" | MVP |
| La madre despierta (me persigue) | Banner + rugido + viñeta | Alta | Atributos `MotherState` y `MotherTargetUserId` | "¡La madre te persigue!" | MVP |
| Una madre despierta (otro jugador) | Solo sonido 3D en el mundo | Baja | `MotherState` | — | MVP |
| La madre te alcanza | Banner | Alta | **PENDIENTE V-01** | "La madre recuperó su huevo" | MVP si V-01 lo define |
| Pierdo el huevo por un golpe | Aviso en la pantalla de inconsciente + marcador 3D | Alta | Part en `SuspendedEggs` | "Tu huevo quedó flotando: 8 s" | MVP |
| Huevo suspendido cerca (otros) | Brillo y marcador 3D con cuenta atrás | Baja | Atributos `EggTypeId` y `ExpiresAt` de la Part | — | MVP |
| Golpe acertado | Marca en la retícula + sonido seco + nombre del objetivo | Media | `AttackResolved` (atacante = yo, `hit = true`) | "¡Golpe a [Jugador]!" | MVP |
| Golpe fallado | Retícula con una X breve | Baja | `AttackResolved` (`hit = false`) | — | MVP |
| Golpe recibido | Destello rojo + sacudida de cámara + sonido | Alta | `AttackResolved` (objetivo = yo) / `StunnedUntil` | — | MVP |
| Noche en 20 s | Toast + campana | Media | `PhaseEndsAt` y `NightWarningSeconds` | "La noche empieza en 20 s: vuelve a tu corral" | MVP |
| Anochecer | Banner + transición de luz | Alta si mi granja queda expuesta; si no, media | `DayPhase` | "Cae la noche: protege tu granja" | MVP |
| Amanecer | Toast + sonido suave | Baja | `DayPhase` | "Amanece: tu granja está a salvo" | MVP |
| Huevo entregado | Toast + sonido + efecto en la incubadora | Media | `StateDelta` (`eggs` añade uno) | "¡Huevo en eclosión! 1:30" | MVP |
| Eclosión lista (en la granja) | Revelado sobre la incubadora (sección 8) | Media | `HatchResult` | "¡Nació un Águila ORO de 7,2 kg!" | MVP |
| Eclosión lista (lejos) | Toast con botón "Ver" | Media | `HatchResult` | "Nació un Águila. Ver" | MVP |
| Nació mientras no estabas | Toast al entrar | Media | Diferencia entre la foto inicial y la sesión anterior | "Mientras no estabas nació…" | Act. 1 |
| Mutación | Rayo sobre el huevo + toast | Media | `MutationApplied` en mi granja | "¡Un rayo mutó tu huevo!" | MVP |
| Empieza la tormenta | Toast + trueno lejano | Baja | `WeatherId` | "Tormenta: tus huevos pueden mutar" | MVP |
| Compra aplicada | Toast + sonido de caja | Media | `Notify PurchaseApplied` | "Compra aplicada" | MVP |
| Compra guardada como crédito | Toast | Media | `Notify PurchaseCredited` | "Ese huevo ya nació: te guardamos la aceleración" | MVP |
| Incubadoras llenas al entregar | Toast | Media | **PENDIENTE T-08 y V-23** | "No hay incubadora libre" | MVP |
| Granja llena al nacer | Toast | Media | **PENDIENTE T-11** | — | MVP si se define |
| Acción rechazada | Texto junto al botón | Baja | `ActionRejected` | Ver 4.2 | MVP |

### 4.2 Textos de `ErrorCode`

| Código | Texto para el jugador |
|---|---|
| `NotEnoughMoney` | "Te falta dinero" (y cuánto, si el menú lo sabe) |
| `MaxLevel` | "Ya está al nivel máximo" |
| `CapacityFull` | "Tu granja está llena: amplíala o vende un animal" |
| `InvalidState` | "Ahora no se puede: [motivo según la acción]" |
| `NotOwner` | "Ese animal no es tuyo" |
| `TooFar` | "Acércate más" |
| `Protected` | "Esa granja está protegida" |
| `NotLoaded` | "Cargando tus datos…" |

---

## 5. Onboarding: los primeros 5 minutos

Principio: un solo consejo a la vez, siempre en el mismo sitio (inferior centro), nunca bloquea y se puede apagar en Ajustes. Cada paso se deduce de los datos que ya existen, sin guardar un "paso del tutorial". La única marca guardada es `flags.firstEggDone`, que ya está en el esquema.

| Tiempo (balance §2) | Paso | Se activa cuando | Qué muestra la UI | Termina cuando |
|---|---|---|---|---|
| 0:00 | Encontrar el árbol | Sin animales, sin huevos y sin botín | Haz de luz sobre el nido del árbol, flecha en el suelo y el consejo "Sube al árbol y roba el huevo" | Llega al nido |
| 0:10–0:40 | Trepar | Cerca del tronco | En móvil, "Salta para subir". El tronco tiene escalones anchos o un TrussPart (riesgo alto del balance). | Llega a la copa |
| 0:40 | Robar | Junto al punto del nido | ProximityPrompt grande "Mantén para robar" (1,0 s) | `CarryEggTypeId = Egg_Tutorial` |
| 0:40–1:10 | Entregar | Lleva el huevo tutorial | La zona de entrega brilla, flecha en el suelo y el consejo "Llévalo a la zona brillante" | El huevo entra en eclosión |
| 1:10–2:10 | Esperar la eclosión | Un huevo eclosionando y ningún animal | Cuenta atrás grande sobre la incubadora. Cada 20 s cambia el consejo: "Tus animales ganarán dinero solos", "Arriba hay 3 etapas con huevos mejores", "De noche, quédate en tu corral". Botón "Mirar el cielo" que gira la cámara hacia las etapas (Act. 1). | `HatchResult` |
| 2:10 | Montar | Primer animal y nunca montado (`flightLevel` y `diveLevel` en 0 y `eggsDelivered` = 1) | Revelado y, debajo, el botón grande "Montar" que envía `RequestMount` | `Mounted = true` |
| 2:10–2:39 | Primer vuelo | Montado y `eggsDelivered` = 1 | "Mira hacia donde quieres ir y mantén Acelerar", marcador sobre el nido más cercano de la etapa 1 y la etapa 1 resaltada en el indicador | Recoge un huevo del cielo |
| Primera huida | Picada | Primera persecución (`eggsDelivered` < 3) | "Apunta hacia abajo para ir en picada ↓" (riesgo alto del balance: la madre 1 es más rápida en recto) | Entrega o pierde el huevo |
| 2:39–3:40 | Llenar incubadoras | `eggsDelivered` < 4 | Flecha a la granja al llevar botín (sección 2.3) | 3 incubadoras ocupadas |
| 3:40–4:55 | Primera mejora | El dinero alcanza el primer nivel de picada | Insignia "!" en el botón Granja y luego en el animal; el consejo dice "Mejora la picada para escapar mejor" | `diveLevel` ≥ 1 |

Después de la primera mejora no se muestran más consejos automáticos. Los avisos de noche (sección 4) cubren el robo nocturno la primera vez que cae la noche.

---

## 6. Lista de assets 3D

Presupuestos propuestos. 3D los confirma en el primer playtest en móvil; los de corral vienen de la spec de Granja (15 MeshParts y 10 000 triángulos por modelo de corral, PENDIENTE de 3D). Todo lo anclado lleva `CanCollide`, `CanTouch` y `CanQuery` apagados salvo que se indique.

### 6.1 Mundo y granjas

| Asset | Descripción | Presupuesto | Tipo | Anclaje y requisitos | Nombre | Prioridad |
|---|---|---|---|---|---|---|
| Mapa base | Disco circular: terreno de granjas alrededor y zona central de despegue. Diámetro **PENDIENTE T-04**. | Terrain para el suelo; ≤ 300 Parts/MeshParts de decoración; ≤ 80 000 triángulos visibles a la vez | Terrain + Model | Todo anclado dentro de `Workspace/Map` | `Map` | MVP |
| Límite de vuelo | Cilindro invisible que delimita la zona de vuelo y de ataque | 1 Part | Part | Centrado en el mapa; altura total de las etapas + margen (T-04, T-05) | `FlightZone/Bounds` | MVP |
| Plantilla de parcela | Porción de pizza: suelo, cerca baja, corral, zona de entrega, 20 slots de animal, 3 incubadoras, árbol tutorial. Se duplica 10 veces rotándola. | ≤ 150 Parts/MeshParts y ≤ 20 000 triángulos sin animales | Model (Persistent) | Hijos con los nombres exactos del árbol de la Skill 1 (sección 10) | `Farm_01` a `Farm_10` | MVP |
| Slot de animal | Pedestal o parche de pasto marcado donde aparece cada animal | Part ancla invisible de 1×1 studs + ≤ 300 triángulos de decoración | Part + MeshPart | Frente del animal = `LookVector` de la Part | `AnimalSlots/Slot_01` a `Slot_20` | MVP, cantidad **PENDIENTE P-02** |
| Incubadora | Nido de paja con lámpara cálida | ≤ 1 500 triángulos, ≤ 4 MeshParts | Model | Part ancla `Slot_nn` + Attachment `EggAttachment` donde va el huevo | `IncubatorSlots/Slot_01` a `Slot_03` | MVP, cantidad **PENDIENTE P-06** |
| Zona de entrega | Círculo luminoso en el suelo junto al corral | 1 Part invisible (volumen) + 1 MeshPart plano | Part + MeshPart | Volumen = `DeliveryZone`; el plano visible es `DeliveryPad` | `DeliveryZone`, `DeliveryPad` | MVP |
| Volumen del corral | Define "dentro del corral" para la protección nocturna | 1 Part invisible | Part | Tamaño **PENDIENTE V-19** | `CorralZone` | MVP |
| Árbol tutorial | Árbol alto con escalones anchos alrededor del tronco o un TrussPart y un nido pequeño en la copa | ≤ 8 000 triángulos | Model | `TutorialTree/Nest/EggPoints/Point_01` y `MotherHome` (sin madre) | `TutorialTree` | MVP |
| Decoración de parcela | Cercas, flores, cartel con el nombre del dueño | Dentro del presupuesto de la parcela | MeshPart | Carpeta `Decor` | `Decor` | MVP |
| Variantes de parcela | Decoración que cambia al ampliar la capacidad | ≤ 5 000 triángulos por nivel | Model | — | `Decor_Lvl_n` | Act. 1 |

### 6.2 Etapas del cielo

Ambientación **propuesta de arte**; la altura de cada etapa es **PENDIENTE T-04** (el balance usa 150, 350 y 550 studs).

| Asset | Descripción | Presupuesto | Tipo | Requisitos | Nombre | Prioridad |
|---|---|---|---|---|---|---|
| Etapa 1, Básicos | Copas de árboles gigantes que sobresalen de las nubes, ramas anchas y hojas en tonos verdes | ≤ 60 000 triángulos por etapa; streaming por distancia | Models | Carpeta `Decor` de la etapa | `Stage_1_Basicos` | MVP |
| Etapa 2, Intermedios | Picos rocosos y acantilados sobre un mar de nubes, para águilas y cóndores | ≤ 60 000 triángulos | Models | Igual | `Stage_2_Intermedios` | MVP |
| Etapa 3, Avanzados | Islas flotantes con cristales y luz de aurora | ≤ 60 000 triángulos | Models | Igual | `Stage_3_Avanzados` | MVP |
| Nido etapa 1 | Nido de ramitas sobre una rama ancha | ≤ 3 000 triángulos | Model (Persistent) | `EggPoints/Point_01` a `Point_03` (Parts ancla) + Attachment `MotherHome` | `Nest_01…` dentro de la etapa | MVP |
| Nido etapa 2 | Nido grande de ramas y huesos en una cornisa | ≤ 3 000 triángulos | Model (Persistent) | Igual | Igual | MVP |
| Nido etapa 3 | Nido de cristal o con brillo | ≤ 3 000 triángulos | Model (Persistent) | Igual | Igual | MVP |

Cantidad de nidos: 4, 4 y 3 según el balance §10 (11 nidos, 33 puntos de huevo). **PENDIENTE P-05**. Cada etapa reutiliza su mismo modelo de nido.

### 6.3 Huevos

Un MeshPart por tipo. Se distinguen por tamaño, color y dibujo para que el jugador reconozca su valor de lejos (GDD §3.3). Tamaño de referencia en studs de alto.

| Asset | Aspecto propuesto | Tamaño | Presupuesto | Tipo | Anclaje | Nombre | Prioridad |
|---|---|---|---|---|---|---|---|
| Huevo tutorial | Crema liso con manchas cafés | 1,0 | ≤ 400 triángulos | MeshPart | Pivote en el centro de la base | `Egg_Tutorial` | MVP |
| Huevo etapa 1 | Verde claro con pintas, como el follaje | 1,2 | ≤ 400 | MeshPart | Igual | `Egg_Stage1` | MVP |
| Huevo etapa 2 | Gris piedra con vetas doradas | 1,6 | ≤ 500 | MeshPart | Igual | `Egg_Stage2` | MVP |
| Huevo etapa 3 | Violeta translúcido con brillo interior | 2,0 | ≤ 600 | MeshPart | Igual | `Egg_Stage3` | MVP |
| Marca de mutación en huevo | Grietas luminosas en forma de rayo (textura superpuesta o partículas) | — | Partículas ≤ 20 | VFX | Attachment en el huevo | `VFX/Mutation_Rayo` | MVP |

### 6.4 Especies

Un modelo por especie, el mismo para el corral y para la montura (árbol de la Skill 1). El script lo suelda a `MountBase` y lo escala por kg, así que 3D no hace versiones por tamaño ni por variante.

| Requisito | Detalle |
|---|---|
| Tipo | Model con un MeshPart con huesos (recomendado) o varios MeshParts con Motor6D. `AnimationController` + `Animator`. |
| Presupuesto | ≤ 15 MeshParts y ≤ 10 000 triángulos (spec de Granja); ≤ 6 000 para las especies de la etapa 1. |
| `PrimaryPart` | `Root`: Part invisible en el centro del cuerpo, con el frente hacia −Z (frente de Roblox). |
| Attachments | `SaddleAttachment` en el lomo, donde se sienta el jugador. `CarryAttachment` bajo el cuerpo, donde cuelga el huevo o el animal robado. `MouthAttachment` en el pico o la boca, origen del efecto de ataque. `TrailAttachment0` y `TrailAttachment1` en la punta de las alas, para la estela. |
| Tamaño base | Escala 1,0 = kg medio de su especie. El script aplica `ScaleTo` entre 0,8 y 1,4 (balance §5); las animaciones deben verse bien en ese rango. |
| Tamaño del jinete | Con escala 1,0, el lomo debe admitir un avatar R15 sentado sin que atraviese el modelo. |
| Pintable | Los MeshParts del cuerpo y las plumas llevan el atributo `Paintable = true`; ojos, pico y garras no. Así el script aplica Oro y Diamante sin modelos extra. |
| Colisión | Todas las partes con `CanCollide`, `CanTouch` y `CanQuery` apagados; la física la lleva `MountBase`. |

| Especie | Etapa | Clase | Silueta propuesta | Nombre | Prioridad |
|---|---|---|---|---|---|
| Torcaza | 1 | Iniciales | Paloma pequeña y regordeta | `Animal_Torcaza` | MVP |
| Básico B | 1 | Iniciales | Ave pequeña de color llamativo (rara) | `Animal_BasicoB` | MVP, **PENDIENTE V-30** |
| Águila | 2 | Intermedios | Rapaz de alas largas | `Animal_Aguila` | MVP |
| Cóndor | 2 | Intermedios | Rapaz enorme con collar blanco | `Animal_Condor` | MVP |
| Especial A | 3 | Avanzados | Especie especial o fantástica (**PENDIENTE V-30**) | `Animal_EspecialA` | MVP |
| Especial B | 3 | Avanzados | Variante rara de la especial (**PENDIENTE V-30**) | `Animal_EspecialB` | MVP |
| Tercera especie por etapa | 1 a 3 | — | Hasta llegar a 9 especies | `Animal_<Id>` | Act. 1 |
| Dragones y superiores | 4+ | Superiores | Del GDD, fuera del MVP | `Animal_<Id>` | Act. 1 |

**Cómo se ve cada variante.** Todas se generan con materiales sobre las partes `Paintable`:

| Variante | Aspecto | Assets que pide |
|---|---|---|
| Normal | Texturas originales | — |
| Oro | Material metálico dorado y destellos suaves cada pocos segundos | `MaterialVariant` `MV_Oro` + `VFX/Variant_Oro` (≤ 10 partículas) |
| Diamante | Material cristalino celeste, reflejos y brillo constante | `MaterialVariant` `MV_Diamante` + `VFX/Variant_Diamante` (≤ 15 partículas) |
| Mutación Rayo | Chispas eléctricas intermitentes, compatible con cualquier variante | `VFX/Mutation_Rayo` |

En el corral los destellos se apagan a más de `FarmAnimDistance` para no cargar el móvil.

### 6.5 Madres

Gigantes, dormidas sobre su nido. Son lógicas (S-07): el servidor mueve un punto y cada cliente dibuja el modelo, así que no llevan física ni colisión.

| Asset | Descripción | Presupuesto | Tipo | Requisitos | Nombre | Prioridad |
|---|---|---|---|---|---|---|
| Madre etapa 1 | Torcaza gigante (unas 4 veces una montura), plumaje erizado y ojos que brillan al despertar | ≤ 12 000 triángulos | Model con rig | `Root` (PrimaryPart) + `AnimationController`. Los ojos son una pieza aparte con el atributo `Eyes = true`, para encenderlos. | `Mother_Stage1` | MVP |
| Madre etapa 2 | Rapaz gigante (águila o cóndor) | ≤ 15 000 | Model con rig | Igual | `Mother_Stage2` | MVP |
| Madre etapa 3 | Especial gigante | ≤ 15 000 | Model con rig | Igual | `Mother_Stage3` | MVP |

Opción rápida para el MVP: reutilizar el modelo de la especie común de la etapa, escalado ×4, con detalles extra (cresta, ojos brillantes). Ahorra 2 o 3 días de 3D; los modelos propios quedan para Act. 1. Qué especie es cada madre se lee del atributo `MotherSpeciesId` del nido.

### 6.6 Clima, día y noche

| Asset | Descripción | Tipo | Nombre | Prioridad |
|---|---|---|---|---|
| Cielo de día | Skybox claro | Sky | `Sky_Day` | MVP |
| Cielo de noche | Skybox estrellado y luna | Sky | `Sky_Night` | MVP |
| Ajustes de luz por fase | Valores de `Lighting`, `Atmosphere` y `ColorCorrection` para día, atardecer y noche | Valores en Config, no un modelo | `DayNightConfig` | MVP |
| Tormenta | Nubes oscuras (ajuste de `Clouds`), lluvia con partículas alrededor de la cámara y rayo (Beam + destello) | VFX | `VFX/Weather_Tormenta`, `VFX/Lightning_Strike` | MVP |
| Otros fenómenos | Según V-21 | VFX | `VFX/Weather_<Id>` | Act. 1 |

### 6.7 Assets 2D de interfaz

| Asset | Cantidad | Nombre | Prioridad |
|---|---|---|---|
| Icono de especie | 6 | `Icon_Animal_<Id>` | MVP |
| Icono de huevo | 4 | `Icon_Egg_<Id>` | MVP |
| Insignias de variante (Oro, Diamante) y de rareza (Común, Rara) | 4 | `Badge_<Nombre>` | MVP |
| Icono de mutación Rayo | 1 | `Icon_Mutation_Rayo` | MVP |
| Iconos de HUD: sol, luna, escudo, escudo roto, tormenta, dinero, flecha, granja, huevo, tienda, ajustes | 11 | `Icon_<Nombre>` | MVP |
| Botones táctiles: acelerar, atacar, desmontar | 3 | `Btn_<Nombre>` | MVP |
| Icono del juego y miniaturas de la página | 1 + 3 | — | MVP |

---

## 7. Animaciones

Para ahorrar trabajo, las especies de una misma clase comparten esqueleto y animaciones: un rig de ave pequeña (Iniciales), uno de rapaz (Intermedios) y uno especial (Avanzados). Si V-30 cambia las clases, cambia esta agrupación.

### 7.1 Especies (por rig de clase)

| Animación | Bucle | Duración | Cuándo la reproduce el cliente | Prioridad |
|---|---|---|---|---|
| `Fly` | Sí | 0,8–1,2 s por aleteo | Montado y en movimiento | MVP |
| `Hover` | Sí | 1,0 s | Montado y quieto en el aire (criterio 6 de Vuelo) | MVP |
| `Dive` | Sí | 0,6 s | Picada (ángulo mayor que `DiveAngleDeg`) | MVP |
| `IdleCorral` | Sí | 3–4 s, con 2 variaciones | En el slot, a menos de `FarmAnimDistance` | MVP |
| `Attack` | No | 0,4 s | Al enviar `RequestAttack`, para que se sienta inmediato (S-11). Una por clase: picotazo básico, picotazo largo, ataque avanzado (balance §8). | MVP |
| `Stunned` | Sí | 0,8 s | Mientras `StunnedUntil` está vigente | MVP |
| `Carry` | Sí | Igual que `Fly` | Llevando el animal robado colgado (pose plegada) | MVP |
| `Takeoff` y `Land` | No | 0,5 s | Montar y desmontar | Act. 1 |

### 7.2 Madres

| Animación | Bucle | Duración | Cuándo | Prioridad |
|---|---|---|---|---|
| `Sleep` | Sí | 4 s, respiración lenta | `MotherState = Sleeping` | MVP |
| `Wake` | No | Igual a `WakeDelaySeconds` (1 s en el balance) | Al pasar de `Sleeping` a `Chasing`, antes de empezar a volar; los ojos se encienden | MVP |
| `Chase` | Sí | 0,6 s, aleteo rápido | `MotherState = Chasing` | MVP |
| `Return` | Sí | 1,0 s, aleteo tranquilo | `MotherState = Returning` | MVP |
| `Catch` | No | 0,6 s | Cuando alcanza al ladrón | **PENDIENTE V-01** |

### 7.3 Jugador (R15)

| Animación | Bucle | Duración | Cuándo | Prioridad |
|---|---|---|---|---|
| Trepar | Sí | — | Árbol tutorial. MVP con la animación de trepar por defecto de Roblox (TrussPart). | MVP (por defecto); propia en Act. 1 |
| `GrabEgg` | Sí mientras dura el prompt | 1,0 s | Mantener el prompt de un nido | MVP |
| `CarryEggOnFoot` | Sí | — | Huevo tutorial en brazos, a pie | MVP |
| `Ride` | Sí | — | Sentado en la montura; se inclina con el giro | MVP |
| `StealHold` | Sí mientras dura el prompt | 3,0 s | Prompt de robo nocturno | MVP |
| `StunnedRider` | Sí | 0,8 s | Inconsciente sobre la montura | MVP |
| `Celebrate` | No | 1,5 s | Revelado de una eclosión | Act. 1 |

---

## 8. VFX y audio

Sonidos en tres grupos de `SoundService`: `Musica`, `Efectos` e `Interfaz` (sus volúmenes se controlan en Ajustes). Los efectos del mundo son sonidos 3D colocados en el objeto; los de interfaz son 2D.

| Evento | VFX | Audio | Lo dispara | Prioridad |
|---|---|---|---|---|
| Recoger huevo del nido | Destello en el punto y partículas de hojas o plumas | "Pop" corto | El jugador recibe `CarryEggTypeId` | MVP |
| La madre despierta | Ojos que se encienden y nube de plumas | Chillido grave (3D) | `MotherState` deja de ser `Sleeping` | MVP |
| Persecución | Estela roja detrás de la madre | Música de persecución, solo para el perseguido | `MotherState = Chasing` y `MotherTargetUserId` = yo | MVP |
| Madre de vuelta en el nido | Plumas que se asientan | Arrullo suave | `MotherState = Sleeping` | Act. 1 |
| Entrega de huevo | Anillo de luz en `DeliveryPad` y la incubadora se enciende | Jingle corto | `StateDelta` añade un huevo | MVP |
| Eclosión | Grietas, la cáscara estalla y luz del color de la variante: blanca, dorada o celeste | Crujido y fanfarria más larga para Oro y Diamante | `HatchResult` | MVP |
| Ataque | Efecto por clase desde `MouthAttachment`: picotazo básico, picotazo largo o ataque avanzado | "Whoosh" por clase | El propio cliente al enviar `RequestAttack` | MVP |
| Golpe acertado | Plumas y estrella de impacto sobre el objetivo | Golpe seco | `AttackResolved` con `hit = true` | MVP |
| Inconsciente | Estrellas girando sobre el jinete | Sonido de mareo | `StunnedUntil` vigente | MVP |
| Huevo suspendido | Halo, giro lento y cuenta atrás en el mundo | Latido que se acelera al final | Part en `Runtime/SuspendedEggs` | MVP |
| El huevo vuelve al nido | Destello en el punto de origen | "Whoosh" inverso | El punto recupera su `EggTypeId` | MVP |
| Robo en curso | Aura roja sobre el ladrón y el animal colgando | Alarma (solo para el dueño) | `CarryAnimalId` + `Notify AnimalStolen` | MVP |
| Animal recuperado | Destello verde en el slot | Sonido positivo | `Notify AnimalRecovered` | MVP |
| Granja expuesta | Borde del corral en rojo pulsante, visible solo para el dueño | — | `Protected = false` | MVP |
| Anochecer y amanecer | Transición de luz de 3 s | Cambio de música | `DayPhase` | MVP |
| Tormenta | Lluvia alrededor de la cámara y nubes oscuras | Lluvia y truenos lejanos | `WeatherId = Tormenta` | MVP |
| Rayo que muta un huevo | Rayo sobre la incubadora y chispas que se quedan en el huevo | Trueno cercano | `MutationApplied` | MVP |
| Variante en el corral | Destellos de Oro y Diamante | — | Atributo `Variant` del slot | MVP |
| Mejora comprada | Anillo ascendente en la vista 3D de la ficha | "Level up" | `StateDelta` sube un nivel | MVP |
| Venta | Monedas que saltan hacia el contador de dinero | Caja registradora | `StateDelta` borra el animal y suma dinero | MVP |
| Compra con Robux aplicada | Confeti pequeño en la interfaz | Sonido de premio | `Notify PurchaseApplied` | MVP |
| Interfaz | — | Clic, abrir y cerrar menú, error | Botones y `ActionRejected` | MVP |
| Música de fondo | — | Granja de día, granja de noche, vuelo y persecución | Contexto del HUD | MVP |

Límites de rendimiento: como máximo 30 partículas por emisor en efectos puntuales y 15 en efectos que se repiten en bucle. La lluvia va pegada a la cámara, no a todo el mapa. En Ajustes, "Calidad de efectos" (Act. 1) reduce todo a la mitad.

---

## 9. Guía de estilo

### 9.1 Paleta por zona

Propuesta de arte para validar con el equipo. Cada zona tiene un color principal, uno de acento y uno de luz.

| Zona | Principal | Acento | Luz o cielo | Sensación |
|---|---|---|---|---|
| Granjas (día) | `#7BC950` pasto | `#C68B59` madera | `#8FD3FF` | Cálida y segura |
| Granjas (noche) | `#1B2A4A` | `#F2C94C` luna y faroles | `#3A4E7A` | Tensa pero legible |
| Etapa 1, Básicos | `#3E8E41` hojas | `#A5D86E` | `#F4E9C1` | Bosque luminoso |
| Etapa 2, Intermedios | `#8A8F99` piedra | `#D9A441` | `#DDE6F0` nubes | Altura y viento |
| Etapa 3, Avanzados | `#6C4AB6` | `#3FD0C9` cristal | `#FFD6F5` aurora | Mágica y rara |

### 9.2 Interfaz

| Uso | Color |
|---|---|
| Fondo de paneles | `#1E1E2A` al 85 % de opacidad |
| Texto principal | `#FFFFFF` |
| Texto secundario | `#B8BCC8` |
| Dinero | `#FFD447` |
| Botón principal (acción del juego) | `#3BB273` |
| Botón de Robux | `#00A2FF`, siempre con el símbolo R$ |
| Peligro y venta | `#E5484D` |

### 9.3 Estados

| Estado | Color | Icono | Además |
|---|---|---|---|
| Seguro (protegida) | `#3BB273` | Escudo entero | Ninguno |
| Expuesto | `#E5484D` | Escudo roto | Pulso lento y banner de texto |
| Perseguido | `#E5484D` | Silueta de la madre | Viñeta y música |
| Inconsciente | Desaturado | Estrellas | Cuenta atrás |

El color nunca va solo: cada estado lleva icono y texto, para jugadores con daltonismo.

### 9.4 Rarezas y variantes

| Marca | Color | Icono | Dónde se ve |
|---|---|---|---|
| Común | `#B0B7C3` | Sin marco | Ficha y lista |
| Rara | `#3B82F6` | Marco azul | Ficha, lista y revelado |
| Oro | `#FFC83D` | Corona | Lista, ficha, revelado y modelo |
| Diamante | `#7FDBFF` | Gema | Lista, ficha, revelado y modelo |
| Mutación Rayo | `#FFE14D` | Rayo | Lista, ficha, incubadora y modelo |

### 9.5 Tipografía y medidas

| Elemento | Fuente | Tamaño (referencia 1920×1080) |
|---|---|---|
| Títulos y banners | Fredoka One | 36–48 px |
| Números (dinero, tiempos) | Builder Sans Bold | 28–40 px |
| Texto de interfaz | Builder Sans Medium | 18–22 px |
| Mínimo en móvil | — | 14 px reales |

- **Resoluciones de prueba:** 1920×1080 (PC), 1366×768 (portátil) y 844×390 (teléfono horizontal).
- **Tamaño táctil:** ningún botón por debajo de 48×48 px reales en el teléfono de referencia, con 8 px de separación. Acelerar mide 96 px y Atacar 80 px, al alcance del pulgar derecho.
- **Escalado:** tamaños en Scale con `UIAspectRatioConstraint`; textos con `TextScaled` y `UITextSizeConstraint` para que no se vuelvan ilegibles.
- **Números:** punto como separador de miles (1.250) y abreviados desde 1 millón (1,25 M; 3,4 B).
- **Iconos:** planos, esquinas redondeadas y contorno oscuro de 3 px, para que se lean sobre cualquier fondo.
- **Idioma:** español en el MVP. Todos los textos viven en una tabla de cadenas, para traducirlos en Act. 1.

---

## 10. Convenciones para Studio

### 10.1 Nombres

- Instancias en PascalCase y sin espacios. El sufijo del nombre es el ID que usan los Config, así que el script encuentra el modelo sin tabla extra.
- `Animal_<SpeciesId>` (`Animal_Torcaza`), `Egg_<EggTypeId>` (`Egg_Stage1`), `Mother_Stage<n>`, `Icon_<...>`, `VFX/<Evento>`, `Sfx_<Evento>`, `Music_<Contexto>`.
- Animaciones: `<Rig>_<Nombre>` (`Iniciales_Fly`, `Mother_Wake`, `Player_StealHold`), con los nombres de la sección 7.
- Instancias numeradas con dos dígitos: `Farm_01`, `Slot_07`, `Nest_03`, `Point_02`.

### 10.2 Carpetas

| Dónde | Qué va | Quién lo llena |
|---|---|---|
| `Workspace/Map` | Suelo y decoración general | B1 |
| `Workspace/Farms/Farm_01…10` | Parcelas con la estructura de la Skill 1 | B1 |
| `Workspace/FlightZone/Bounds` y `Stages/Stage_n_<Nombre>` | Límite, ambientación y nidos | B1 |
| `ReplicatedStorage/Assets/Animals` | `Animal_<Id>` | B2 |
| `ReplicatedStorage/Assets/Mothers` | `Mother_Stage<n>` | B2 |
| `ReplicatedStorage/Assets/Eggs` | `Egg_<Id>` | B2 |
| `ReplicatedStorage/Assets/Animations/<Rig>` | Instancias `Animation` con su ID | B2 |
| `ReplicatedStorage/Assets/VFX` y `Sounds` | Efectos y sonidos | B2 y UI |
| `MaterialService` | `MV_Oro`, `MV_Diamante` | B2 |
| `ServerStorage/Templates` | `MountBase` y `SuspendedEgg`. Los hacen los scripters; 3D no los toca. | SV y CL |
| `StarterGui/<Pantalla>` | ScreenGui con `ResetOnSpawn = false` y su módulo de interfaz dentro | UI |

Los modelos van en `ReplicatedStorage` y no en `ServerStorage` porque los dibuja cada cliente (S-10, S-07).

### 10.3 Lo que cada modelo debe traer

| Modelo | `PrimaryPart` | Atributos que pone quien construye | Hijos con nombre exacto | Lo pone el servidor (no tocar) |
|---|---|---|---|---|
| `Animal_<Id>` | `Root` | `SpeciesId` (texto), `Rig` (`Iniciales`, `Intermedios`, `Avanzados`); `Paintable = true` en las partes del cuerpo | `SaddleAttachment`, `CarryAttachment`, `MouthAttachment`, `TrailAttachment0`, `TrailAttachment1`, `AnimationController` | — |
| `Egg_<Id>` | El MeshPart | `EggTypeId` | — | — |
| `Mother_Stage<n>` | `Root` | `StageId`; `Eyes = true` en los ojos | `AnimationController` | — |
| `Farm_nn` | — | Ninguno | `Spawn`, `CorralZone`, `DeliveryZone`, `DeliveryPad`, `AnimalSlots`, `IncubatorSlots`, `TutorialTree`, `Decor` | `OwnerUserId`, `Protected` |
| `AnimalSlots/Slot_nn` | — | Ninguno | — | `AnimalId`, `SpeciesId`, `Kg`, `Variant`, `MutationId`, `Status` |
| `IncubatorSlots/Slot_nn` | — | Ninguno | `EggAttachment` | `EggId`, `EggTypeId`, `HatchAt`, `MutationId` |
| `Stage_n_<Nombre>` | — | `StageId` | `Decor`, `Nests` | — |
| `Nest_nn` | — | `NestId`, `StageId`, `MotherSpeciesId` | `EggPoints`, `MotherHome` (Attachment) | `MotherState`, `MotherTargetUserId` |
| `EggPoints/Point_nn` | — | Ninguno | — | `EggTypeId` |

Reglas de construcción:

- Ningún modelo lleva scripts dentro: toda la lógica vive en Services y Controllers.
- Todo anclado. `CanCollide`, `CanTouch` y `CanQuery` apagados en animales, huevos, madres y decoración de etapas (el corral y el suelo sí colisionan).
- `Farms` y cada `Nest` con `ModelStreamingMode = Persistent` (S-22).
- Texturas de 1024 px como máximo; 512 px en huevos e iconos.
- Pivote de cada modelo bien colocado: el script coloca por pivote.
- En Team Create, cada rol edita solo sus carpetas de la tabla 10.2 para no pisarse.

---

## 11. Tabla de producción

Roles de la Skill 1: **B1** builder de mapa, **B2** 3D de modelos y animación, **UI** interfaz. Días de una persona. Las tareas en bloques grises desbloquean a los scripters y van primero.

| # | Asset o pantalla | Responsable | Prioridad | Días | Depende de |
|---|---|---|---|---|---|
| 1 | Mapa en bloques grises: 10 porciones y cilindro con 3 alturas | B1 | MVP, Fase 0 | 1 | Valores provisionales de T-04 |
| 2 | Plantilla de parcela en gris: zonas, slots, incubadoras y árbol | B1 | MVP, Fase 0 | 1 | Provisionales de P-02, P-06 y V-19 |
| 3 | Etapas en gris con nidos, puntos y `MotherHome` | B1 | MVP, Fase 2 | 1 | T-04, P-05 |
| 4 | Árbol tutorial final | B1 | MVP | 0,5 | 2 |
| 5 | Mapa base final y decoración de granjas | B1 | MVP | 3 | 1, 2 |
| 6 | Ambientación etapa 1 | B1 | MVP | 2 | 3 |
| 7 | Ambientación etapa 2 | B1 | MVP | 2 | 3 |
| 8 | Ambientación etapa 3 | B1 | MVP | 2 | 3 |
| 9 | Cielos de día y de noche, luz por fase, tormenta y rayo | B1 | MVP | 1,5 | — |
| 10 | Nidos (3 modelos) | B2 | MVP | 1,5 | — |
| 11 | Huevos (4) y marca de mutación | B2 | MVP | 1 | — |
| 12 | Rig Iniciales: Torcaza y Básico B | B2 | MVP | 3 | V-30 para Básico B |
| 13 | Rig Intermedios: Águila y Cóndor | B2 | MVP | 3 | — |
| 14 | Rig Avanzados: Especial A y B | B2 | MVP | 3 | V-30 |
| 15 | Animaciones de especies (3 rigs × 7) | B2 | MVP | 4,5 | 12 a 14 |
| 16 | Madres (opción rápida: especie común ×4) y sus animaciones | B2 | MVP | 2,5 | 12 a 14 |
| 17 | Materiales Oro y Diamante y sus destellos | B2 | MVP | 1 | 12 |
| 18 | Animaciones del jugador | B2 | MVP | 1 | — |
| 19 | VFX de combate, eclosión, entrega, huevo suspendido y robo | B2 | MVP | 2 | — |
| 20 | Música (4 pistas) y efectos de sonido | UI | MVP | 2 | — |
| 21 | Iconos 2D | UI | MVP | 2 | 12 a 14 para los de especie |
| 22 | HUD en todos sus contextos | UI | MVP | 3 | Fase 1 (`StateController`) |
| 23 | `MobileControls` | UI | MVP | 1 | T-12 |
| 24 | Granja, ficha de animal y mejoras | UI | MVP | 3 | P-02 |
| 25 | Eclosión | UI | MVP | 1 | — |
| 26 | Tienda y flujos de Robux | UI | MVP | 1,5 | T-09, V-26, T-19 |
| 27 | Ajustes | UI | MVP | 0,5 | — |
| 28 | Notificaciones | UI | MVP | 1,5 | — |
| 29 | Onboarding: consejos y marcadores | UI | MVP | 1,5 | 22, 4 |
| 30 | Icono del juego y miniaturas | UI | MVP | 1 | Assets finales |
| 31 | Tercera especie por etapa | B2 | Act. 1 | 4,5 | V-30 |
| 32 | Madres con modelo propio | B2 | Act. 1 | 4 | — |
| 33 | Otros fenómenos de clima | B1, B2 | Act. 1 | 2 | V-21 |
| 34 | Pantalla de intercambio | UI | Act. 1 | 2 | P-07 |

Carga del MVP por rol: **B1** unos 14 días, **B2** unos 23 y **UI** unos 18.

**Riesgo de calendario:** B2 no cabe en la meta de 3 a 4 semanas (15 a 20 días hábiles). Opciones, de menor a mayor impacto:

1. Partir de modelos base de la tienda de creadores con licencia libre y adaptarlos.
2. B1 toma los nidos, los huevos y los VFX (filas 10, 11 y 19) cuando termine las etapas.
3. Elegir la alternativa (b) de V-30: una especie por etapa en el MVP. Así salen 3 especies en vez de 6 y se ahorran unos 3 días de modelado, más sus iconos.

---

## Pendientes que afectan a UI y assets

| ID | Qué falta decidir | Qué bloquea aquí |
|---|---|---|
| Alcance de etapas (balance, pregunta 1) | 3 etapas del GDD o 6 del balance | Cantidad de ambientaciones, nidos, huevos, madres y especies |
| V-30 | Lista de especies y su clase | Modelos 12 a 14, rigs compartidos e iconos |
| T-04 | Tamaño del mapa y altura de etapas | Mapa, `Bounds` y ambientaciones |
| P-02 | Corral físico o inventario | Número de slots y variante del menú Granja |
| P-06, V-19 | Incubadoras y volumen del corral | Plantilla de parcela |
| P-05 | Nidos por etapa y huevos por nido | Cantidad de nidos y de puntos |
| P-01 | Efecto de variantes y kg; qué es el "rango" | Datos de la ficha de animal |
| P-04, T-12 | Números del ataque y botones táctiles definitivos | Botón Atacar, cooldown y `MobileControls` |
| V-01 | Qué pasa cuando la madre alcanza al ladrón | Aviso y animación `Catch` |
| T-08, V-23, T-11 | Entregar o nacer sin sitio | Avisos de incubadoras o granja llenas |
| T-09, V-26, T-19 | Productos, precios con 3 etapas, tope de las compras y si se muestran probabilidades | Tienda, eclosión y mejoras con Robux |
| T-15 | Marcador sobre el ladrón | HUD de robo |
| V-21, V-22 | Fenómenos de clima y efecto de las mutaciones | VFX de clima y textos de mutación |
| P-03 | Duración final del día y de la noche | Solo valores; la UI no cambia |
| P-07 | Intercambios | Pantalla de intercambio (Act. 1) |
| Nuevo | Guardar los ajustes del jugador entre sesiones (campo nuevo en el esquema) | Menú de Ajustes |

## Fuente

Skill UI/UX y Lista de Assets aplicada sobre: `Idea_general_del_juego.pdf`, `arquitectura-sistemas-mvp.md`, `arquitectura-tecnica-skill1.md`, `skill2-spec-granja.md`, `skill2-spec-vuelo-nidos.md`, `skill2-spec-pvp-robo.md`, `skill2-spec-economia-clima-persistencia.md` y `balance-economia.md`.
