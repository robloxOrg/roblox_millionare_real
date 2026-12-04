# Skill 2 — Especificación técnica: Sistema 3, PvP y robo

Entradas usadas: GDD, `arquitectura-sistemas-mvp.md`, `arquitectura-tecnica-skill1.md`, `skill2-spec-granja.md` y `skill2-spec-vuelo-nidos.md`. Los supuestos S-01 a S-23 se toman como aceptados, y los cambios de contrato de los Sistemas 1 y 2 como vigentes.

Convención: **PENDIENTE** significa que la regla no está decidida. Cada pendiente trae opciones con la recomendada primero y una **conducta provisional** tras un valor de Config. Los vacíos técnicos nuevos continúan la numeración de la Skill 1 (T-14 en adelante).

---

## 1. Resumen y alcance

**Qué cubre.** El reloj de día y noche, el ataque entre jugadores montados, la inconsciencia, el huevo suspendido, y el robo nocturno de animales con su transporte, entrega y recuperación.

**Requerimientos que implementa.**

| Bloque | REQ |
|---|---|
| Ciclo día/noche | REQ-31 |
| Combate aéreo | REQ-32, REQ-33, REQ-34, REQ-35, REQ-36 |
| Huevo suspendido | REQ-37, REQ-38, REQ-39 |
| Robo de animales | REQ-40, REQ-41, REQ-42, REQ-43 |

**Qué queda fuera y quién lo cubre.**

| Tema | Sistema | Cómo se conecta |
|---|---|---|
| Protegido o expuesto por presencia (REQ-14 a REQ-16) | 1 | Este sistema publica la fase; Granja calcula `Protected` y responde `IsProtected`. |
| Slots, capacidad y traspaso del animal entre perfiles | 1 | `ReserveSlot`, `SetAnimalStatus`, `TransferAnimal`. |
| Montura, huevo en mano, madres, validador | 2 | `GetMount`, `Drop`, `Give`, `ReturnEgg`, `OnEggEvent`, `IsPathValid`, `SetExempt`. |
| Si un animal robado en tránsito genera dinero | 4 | V-25. |
| Eventos (huevo exótico) e intercambios | Fuera del MVP | P-07. |

Módulos: `DayNightService`, `CombatService`, `EggCarryService` (parte de huevo suspendido), `AnimalTheftService`, `DayNightController`, `CombatController`, `StunController`, `NotificationController`, `CarryVisualController` (animal robado).

---

## 2. Máquinas de estados

### 2.1 Ciclo día/noche

```mermaid
stateDiagram-v2
    [*] --> Dia
    Dia --> Noche: C1 se cumple la duración del día
    Noche --> Dia: C2 se cumple la duración de la noche
```

| ID | Quién la dispara | Qué hace el servidor |
|---|---|---|
| C1, C2 | Servidor, reloj a 1 Hz | Escribe `DayPhase` y `PhaseEndsAt` en `Workspace` y emite la señal interna `PhaseChanged`, que Granja usa para recalcular todas las porciones en el mismo tick. Cada servidor tiene su propio ciclo y siempre arranca de día. |

### 2.2 Jugador en combate

```mermaid
stateDiagram-v2
    [*] --> Listo
    Listo --> EnEnfriamiento: K1 pide atacar
    EnEnfriamiento --> Listo: K2 pasa el cooldown de su especie
    Listo --> Inconsciente: K3 recibe un golpe válido
    EnEnfriamiento --> Inconsciente: K3 recibe un golpe válido
    Inconsciente --> Listo: K4 termina el aturdimiento
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| K1 | Cliente, `RequestAttack` | Ver sección 6. Toda petición bien formada inicia el cooldown, acierte o no. Emite `AttackResolved`. |
| K2 | Servidor | Solo compara la hora; no hay evento. |
| K3 | Servidor, tras validar el ataque de otro jugador | Escribe `StunnedUntil`. Toma la propiedad de red de la montura del atacado y la hace descender a `StunFallSpeed` (S-09). Exime al atacado del validador de movimiento. Borra cualquier recogida en curso. Si llevaba huevo, lo suspende. Si llevaba un animal robado y el atacante es el dueño, lo recupera. |
| K4 | Servidor, bucle a 10 Hz | Llegó `StunnedUntil`. Devuelve la propiedad de red al jugador y mantiene la exención del validador medio segundo más. No hay inmunidad posterior (REQ-36). |

### 2.3 Huevo suspendido

```mermaid
stateDiagram-v2
    [*] --> Transportado
    Transportado --> Suspendido: E1 golpean al portador
    Suspendido --> Transportado: E2 un jugador lo recoge
    Suspendido --> EnNido: E3 se acaba el tiempo
    EnNido --> [*]
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| E1 | Servidor (K3) | `EggCarryService.Drop` quita el huevo al portador. Crea una Part anclada con prompt en `Runtime/SuspendedEggs`, en la posición de la montura en el momento del golpe, con `EggTypeId`. Anota la hora de expiración y avisa a `MotherService`. |
| E2 | Cliente, prompt del huevo suspendido | Distancia real; tiempo de pulsado; el huevo sigue existiendo; jugador montado, no inconsciente, sin botín y con recorrido válido. Gana el primero que el servidor procesa. Destruye la Part y llama a `EggCarryService.Give`. |
| E3 | Servidor, bucle a 10 Hz | Llegó la expiración. Destruye la Part y llama a `NestService.ReturnEgg` (REQ-39). |

### 2.4 Robo de animal

```mermaid
stateDiagram-v2
    [*] --> EnCasa
    EnCasa --> EnTransito: R1 un ladrón completa el prompt de robo
    EnTransito --> Entregado: R2 el ladrón entra en su zona de entrega
    EnTransito --> EnCasa: R3 el dueño golpea al ladrón
    EnTransito --> EnCasa: R4 el robo se cancela
    Entregado --> [*]
```

| ID | Quién la dispara | Qué valida y hace el servidor |
|---|---|---|
| R1 | Cliente, prompt del `AnimalSlot` | Distancia real; tiempo de pulsado; es de noche; la granja no está protegida; el ladrón no es el dueño, está montado, no inconsciente, sin botín y con recorrido válido; el slot está en estado `Home`; la granja del ladrón tiene sitio y se le aparta un slot. Marca el animal `InTransit`, escribe `CarryAnimalId` en el ladrón y envía `Notify` al dueño. |
| R2 | Servidor, bucle de entrega a 10 Hz | Ladrón dentro de su `DeliveryZone` con recorrido válido; los perfiles de dueño y ladrón están cargados. Llama a `FarmService.TransferAnimal`, fuerza el guardado de ambos perfiles y envía `Notify` a los dos. |
| R3 | Servidor (K3) cuando el atacante es el dueño del animal | Devuelve el animal a `Home` en su slot original, libera el slot apartado del ladrón, borra `CarryAnimalId` y envía `Notify` a los dos (REQ-43). |
| R4 | Servidor | El ladrón sale del servidor o muere; el dueño sale del servidor; o el validador devuelve el botín a su origen (S-12, S-16). Mismo efecto que R3. |

---

## 3. Responsabilidades cliente vs servidor

| Acción | Cliente | Servidor |
|---|---|---|
| Reloj día/noche | Ajusta la iluminación y muestra la cuenta atrás hasta la noche. | Lleva el reloj y publica fase y hora de cambio. |
| Atacar | Elige al jugador montado más cercano dentro del alcance y el cono de su animal, envía a quién apunta y reproduce la animación. | Decide si el golpe vale con sus propias posiciones y su propio reloj. |
| Cooldown | Muestra un indicador estimado. | Lleva el cooldown real. |
| Inconsciencia | Bloquea el input y reproduce la animación de caída mientras `StunnedUntil` no haya pasado. | Mueve la montura durante la caída y decide cuándo termina. |
| Huevo suspendido | Dibuja el huevo y su cuenta atrás. | Crea la Part, lleva el tiempo y decide quién lo recoge. |
| Robar un animal | Mantiene pulsado el prompt; lo oculta de día y en granjas protegidas. | Valida todo y marca el animal en tránsito. |
| Llevar el animal robado | Dibuja el animal colgando de la montura de quien tenga `CarryAnimalId`. | Guarda el robo en memoria. |
| Aviso al dueño | Muestra el aviso y, si se aprueba T-15, un marcador sobre el ladrón. | Envía `Notify`. |
| Entregar o recuperar | Nada. | Detecta la zona o el golpe del dueño y mueve el animal. |

---

## 4. Datos

### 4.1 En memoria del servidor

```
DayNightService.State = { phase: "Day" | "Night", endsAt: number }
CombatService.Players[userId] = {
    nextAttackAt: number,        -- reloj del servidor
    stunnedUntil: number?,
}
EggCarryService.Suspended[eggUid] = {
    part: BasePart, egg: CarriedEgg, expiresAt: number, droppedByUserId: number,
}
AnimalTheftService.Thefts[animalId] = {
    animalId: string, ownerUserId: number, thiefUserId: number,
    fromFarmId: number, fromSlot: number, startedAt: number,
}
AnimalTheftService.ByThief[userId] = animalId
AnimalTheftService.CountThisNight[userId] = number     -- solo si se aprueba un límite por noche
```

### 4.2 Firmas que usan los otros sistemas

```
DayNightService.GetPhase(): (string, number)
DayNightService.PhaseChanged: Signal
CombatService.IsStunned(userId): boolean
CombatService.Stun(userId, seconds: number, reason: string): ()   -- lo usará V-01 si se aprueba
AnimalTheftService.GetTheftByThief(userId): Theft?
AnimalTheftService.Cancel(animalId: string, reason: string): ()
```

### 4.3 Atributos replicados

- `Workspace`: `DayPhase`, `PhaseEndsAt`.
- Jugador: `StunnedUntil`, `CarryAnimalId`, `CarryEggTypeId`.
- `AnimalSlot`: `Status` (cambio de contrato del Sistema 1). Mientras el animal está `InTransit`, el slot conserva `SpeciesId`, `Kg` y `Variant`; el cliente los usa para dibujar el animal robado.
- Part de huevo suspendido: `EggTypeId`, `ExpiresAt`.

### 4.4 Campos del DataStore que toca

| Campo | Cuándo |
|---|---|
| `animals.*` de dueño y ladrón | Solo en R2, dentro de `TransferAnimal`. |
| `counters.animalsStolen`, `counters.animalsLost` | En R2. |

Nada más se guarda. Aturdimientos, cooldowns, huevos suspendidos y robos en curso viven solo en memoria.

---

## 5. Remotes usados

Del contrato: `RequestAttack`, `AttackResolved`, `Notify`, `ActionRejected`, los prompts "Recoger huevo suspendido" y "Robar animal", y los atributos de la sección 4.3.

**Sin cambios de contrato.** Se añaden cuatro códigos al enum `NotifyCode`, que no cambian la forma del remote: `AnimalStolen`, `AnimalRecovered`, `AnimalLost`, `AnimalGained`.

### 5.1 Golpe y huevo suspendido

```mermaid
sequenceDiagram
    participant A as Cliente atacante
    participant S as Servidor
    participant V as Cliente atacado
    participant O as Todos los clientes
    A->>S: RequestAttack targetUserId
    S->>S: valida estado, cooldown, zona, distancia y ángulo
    S-->>O: AttackResolved con hit verdadero
    S->>S: toma la física de la montura del atacado
    S-->>O: atributo StunnedUntil en el atacado
    V->>V: bloquea input y anima la caída
    S->>S: quita el huevo al atacado y crea el huevo suspendido
    S-->>O: Part del huevo suspendido con su prompt
    A->>S: completa el prompt del huevo suspendido
    S->>S: valida distancia, tiempo y que nadie lo tomó antes
    S-->>O: Part destruida, atacante con CarryEggTypeId
    Note over S: al llegar StunnedUntil
    S->>S: devuelve la física de la montura al atacado
```

### 5.2 Robo y recuperación de animal

```mermaid
sequenceDiagram
    participant L as Cliente ladrón
    participant S as Servidor
    participant D as Cliente dueño
    participant O as Todos los clientes
    L->>S: completa el prompt de robo en un slot
    S->>S: valida noche, granja expuesta, estado Home y sitio en la granja del ladrón
    S-->>O: slot en Status InTransit, ladrón con CarryAnimalId
    S-->>D: Notify AnimalStolen
    alt el dueño golpea al ladrón
        D->>S: RequestAttack con el ladrón como objetivo
        S->>S: golpe válido y el atacante es el dueño
        S-->>O: slot en Status Home, ladrón sin CarryAnimalId
        S-->>D: Notify AnimalRecovered
        S-->>L: Notify AnimalLost
    else el ladrón llega a su granja
        S->>S: TransferAnimal y guardado forzado de los dos perfiles
        S-->>O: slot original vacío, slot nuevo en la granja del ladrón
        S-->>D: StateDelta borra el animal y Notify AnimalLost
        S-->>L: StateDelta crea el animal y Notify AnimalGained
    end
```

---

## 6. Validaciones anti-exploit

| Entrada | Tipo de dato | Distancia | Estado exigido | Límite | Si falla |
|---|---|---|---|---|---|
| `RequestAttack` | `targetUserId` número entero | Entre las monturas de atacante y objetivo, medida en servidor: hasta `Range` más `RangeTolerance`. Ángulo entre el frente de la montura del atacante y el objetivo: hasta medio `ConeDeg` más `AngleToleranceDeg`. | Atacante montado, no inconsciente, con recorrido válido y dentro de `Bounds`. Objetivo: otro jugador, montado, dentro de `Bounds`, fuera de su propia granja y no inconsciente. Cooldown cumplido. | 1 por cooldown; más de 5/s cuenta como spam | Forma inválida: ignorar y registrar. Cooldown no cumplido: ignorar. Resto: `AttackResolved` con `hit` falso y el cooldown corre. |
| Prompt de huevo suspendido | — | Hasta `PickupDistance` más tolerancia | Huevo existente; jugador montado, no inconsciente, sin botín, recorrido válido; tiempo de pulsado cumplido | 5/s | Ignorar. |
| Prompt de robo | — | Hasta `StealDistance` más tolerancia | Los de R1 | 5/s | Ignorar y registrar. Sin sitio en la granja del ladrón: `ActionRejected` con `CapacityFull`. |
| Entrega del animal | — | Dentro de la propia `DeliveryZone` | `IsPathValid` verdadero; ambos perfiles cargados | 10 Hz | No se entrega. Reincidir: el animal vuelve a su dueño (S-12). |

Notas:

- El objetivo de un ataque nunca puede ser un NPC: el servidor solo acepta `UserId` de jugadores conectados (REQ-33).
- El cliente solo dice a quién apunta. No envía posiciones, ni la hora, ni si acertó.
- Durante el aturdimiento el servidor es dueño de la física de la montura, así que el atacado no puede moverse aunque modifique su cliente.
- Un tramposo puede automatizar el apuntado, porque elegir objetivo es cosa del cliente. Alcance, cono y cooldown limitan cuánto gana con eso. Queda como riesgo aceptado del MVP.
- El prompt de robo se valida también contra `IsProtected` en el momento de completarse: si el dueño volvió durante el pulsado, falla.
- La entrega de un animal robado toca dos perfiles. Se hace en un solo paso sin esperas y el guardado forzado va después; el ID del animal no cambia, así que un duplicado sería detectable.

---

## 7. Rendimiento

| Qué | Dónde | Frecuencia |
|---|---|---|
| Reloj día/noche | Servidor | 1 Hz |
| Fin de aturdimientos y expiración de huevos suspendidos | Servidor | 10 Hz, listas de 10 elementos como mucho |
| Entrega de animales robados | Servidor | 10 Hz, solo ladrones con botín |
| Validación de ataques, robos y recogidas | Servidor | Por evento |
| Iluminación | Cliente | Interpolación suave al cambiar de fase, no por frame continuo |
| Selección de objetivo | Cliente | Solo al pulsar atacar |
| Animación de caída y efectos de golpe | Cliente | Por evento |

Nada corre por frame en el servidor. Como mucho hay 10 huevos suspendidos y 10 robos a la vez, uno por jugador. El cambio de propiedad de red al aturdir puede dar un salto visual; se mide en la prueba 6.

---

## 8. Casos borde

| Caso | Conducta |
|---|---|
| **Desconexión del atacado inconsciente** | Se limpia su estado; su huevo ya estaba suspendido y sigue su tiempo. |
| **Desconexión del ladrón de animal** | R4: el animal vuelve a `Home`. |
| **Desconexión del dueño durante un robo** | R4: el robo se cancela y el animal sale con su perfil, que nunca lo perdió (S-16, V-18). |
| **Reaparición** | El jugador reaparece a pie en su granja, sin aturdimiento, sin botín y con el cooldown a cero. |
| **Muerte o caída al vacío** | Igual que desconexión para el botín: huevo al nido, animal a su dueño. PENDIENTE T-06. |
| **Servidor lleno** | No aplica. |
| **Cierre del servidor (BindToClose)** | Los robos en curso no se guardan: el animal sigue siendo de su dueño. Los huevos suspendidos se pierden. |
| **P-03 Duración del día y la noche** | PENDIENTE. Provisional: valores de la sección 9. |
| **P-04 Cooldown, alcance, cono y aturdimiento** | PENDIENTE. Provisional: valores de la sección 9. |
| **P-01 Rango del animal** | PENDIENTE. El GDD dice que el rango determina el potencial de ataque pero no lo define. Provisional: no existe; el ataque depende solo de la especie. |
| **V-08 Huevo suspendido** | PENDIENTE. Duración: valor de la sección 9. ¿Puede atacar quien lleva huevo? (a) Sí. (b) No. Provisional: (a). Quien ya lleva botín no puede recoger otro (REQ-28). |
| **V-09 Huevo del portador que sale** | Lo resuelve el Sistema 2: vuelve al nido. |
| **V-10 Inconsciente que toca el suelo** | PENDIENTE. Provisional: la montura se detiene en el suelo y el jugador se recupera sin penalización. El GDD no define vida ni daño. |
| **V-11 Dónde vale atacar** | PENDIENTE. (a) En todo el cielo, también sobre las granjas, salvo contra un jugador que está dentro de su propia granja. (b) Solo en el cilindro central. Provisional: lo define el tamaño de la Part `Bounds`, más `Config.Combat.TargetSafeInOwnFarm = true`. Con (b) el dueño casi no tiene margen para recuperar su animal, porque el ladrón sale del cilindro enseguida. |
| **V-11 Atacar a un jugador a pie** | PENDIENTE. Provisional: no; el objetivo debe estar montado. |
| **V-12 Cómo transporta el ladrón** | Con S-05, fuera de su granja todo jugador va montado: el ladrón roba y transporta montado en su propio animal. PENDIENTE si se quiere permitir a pie. Un solo botín a la vez, sea huevo o animal. |
| **V-13 Amanece con un robo en curso** | PENDIENTE. (a) El robo continúa. (b) El animal vuelve a su dueño. Provisional: (a). Un pulsado sin completar al amanecer sí falla. |
| **V-14 El dueño vuelve a su corral con el robo en curso** | PENDIENTE. (a) El robo continúa. (b) Se cancela. Provisional: (a). |
| **V-15 Un tercero golpea al ladrón** | PENDIENTE. (a) Solo lo aturde. (b) El animal vuelve al dueño. (c) El animal queda suspendido como un huevo. Provisional: (a). |
| **V-16 Qué se puede robar y cuánto** | PENDIENTE. Provisional: solo animales en estado `Home`; no los montados ni los huevos en eclosión; sin límite por noche, uno a la vez. |
| **V-17 Granja del ladrón llena** | PENDIENTE. Provisional: se comprueba al iniciar y se aparta un slot. |
| **V-18 Granja de quien sale de noche** | Se libera y queda sin animales. |
| **V-19 Presencia** | La calcula Granja. Este sistema solo pregunta `IsProtected`. |
| **V-20 Cambio de dueño permanente** | PENDIENTE de confirmar. Provisional: sí; el animal pasa al perfil del ladrón y el dueño solo puede recuperarlo robándolo de vuelta. |
| **T-14 Golpear a un jugador ya inconsciente** | PENDIENTE (nuevo). (a) No cuenta. (b) Reinicia el aturdimiento. Provisional: (a). REQ-36 solo habla de después del aturdimiento. |
| **T-15 Marcador del ladrón para el dueño** | PENDIENTE (nuevo). (a) El dueño ve un marcador sobre el ladrón mientras dure el robo. (b) Solo recibe el aviso de texto. Provisional: (a); sin marcador, perseguir (REQ-43) es poco viable. |
| **T-16 Ataque al aire** | PENDIENTE (nuevo). Si no hay objetivo, el cliente no envía nada y el servidor no gasta cooldown. (a) Aceptarlo en el MVP. (b) Enviar también los ataques sin objetivo. Provisional: (a). |
| **El dueño no está montado cuando le roban** | Debe montar antes de poder atacar. No es un vacío; conviene que el aviso lo deje claro. |
| **Dos ladrones sobre el mismo animal** | Gana el primero que el servidor procesa. |
| **Robar al ladrón el animal que lleva** | No es posible: un animal `InTransit` no admite otro robo. |
| **El dueño vende o mejora un animal en tránsito** | Granja y Economía lo rechazan por estado. |
| **Golpe simultáneo de dos jugadores** | El primero aturde; el segundo cae en T-14. |

---

## 9. Valores de configuración

| Config | Valor propuesto | Estado |
|---|---|---|
| `Config.DayNight.DaySeconds` | 300 | PENDIENTE P-03 |
| `Config.DayNight.NightSeconds` | 120 | PENDIENTE P-03 |
| `Config.DayNight.NightWarningSeconds` | 20 | Propuesto (solo interfaz) |
| `Config.Combat.Attacks.PicotazoBasico` (Iniciales) | Alcance 12, cono 60°, cooldown 2,0 s, aturdimiento 2,0 s | PENDIENTE P-04 |
| `Config.Combat.Attacks.PicotazoLargo` (Intermedios) | Alcance 18, cono 60°, cooldown 1,5 s, aturdimiento 2,5 s | PENDIENTE P-04 |
| `Config.Combat.Attacks.AtaqueAvanzado` (Avanzados) | Alcance 24, cono 70°, cooldown 1,5 s, aturdimiento 3,0 s | PENDIENTE P-04 |
| `Config.Species[id].AttackId` | Uno de los tres anteriores según la clase | PENDIENTE V-30 |
| `Config.Combat.RankMultiplier` | 1 (sin efecto) | PENDIENTE P-01 |
| `Config.Combat.StunFallSpeed` | 15 studs/s | Propuesto ("unos metros": 30 a 45 studs) |
| `Config.Combat.RangeTolerance` | 6 studs | Técnico (T-07) |
| `Config.Combat.AngleToleranceDeg` | 15 | Técnico (T-07) |
| `Config.Combat.TargetSafeInOwnFarm` | `true` | PENDIENTE V-11 |
| `Config.Combat.TargetMustBeMounted` | `true` | PENDIENTE V-11 |
| `Config.Combat.CarrierCanAttack` | `true` | PENDIENTE V-08 |
| `Config.Combat.HitWhileStunned` | `"Ignore"` | PENDIENTE T-14 |
| `Config.Eggs.SuspendedSeconds` | 8 | PENDIENTE V-08 |
| `Config.Eggs.SuspendedPickupHoldSeconds` | 0,5 | PENDIENTE V-08 |
| `Config.Theft.StealHoldSeconds` | 3,0 | PENDIENTE V-16 |
| `Config.Theft.StealDistance` | 14 studs | Técnico |
| `Config.Theft.ThiefMustBeMounted` | `true` | PENDIENTE V-12 |
| `Config.Theft.MaxPerNight` | 0 (sin límite) | PENDIENTE V-16 |
| `Config.Theft.OnDawn` | `"Continue"` | PENDIENTE V-13 |
| `Config.Theft.OnOwnerReturn` | `"Continue"` | PENDIENTE V-14 |
| `Config.Theft.OnThirdPartyHit` | `"StunOnly"` | PENDIENTE V-15 |
| `Config.Theft.CheckCapacityAt` | `"Start"` | PENDIENTE V-17 |
| `Config.Theft.ShowThiefMarker` | `true` | PENDIENTE T-15 |

---

## 10. Criterios de aceptación

1. **Dado** un servidor recién creado, **cuando** pasan `DaySeconds`, **entonces** todos los clientes ven la noche y `PhaseEndsAt` marca el siguiente cambio.
2. **Dado** un jugador que entra a mitad de la noche, **cuando** carga, **entonces** ve la noche y la cuenta atrás correcta.
3. **Dado** dos jugadores montados dentro del alcance y el cono, **cuando** uno ataca, **entonces** el otro queda inconsciente la duración del ataque de esa especie, desciende sin control y luego recupera el mando.
4. **Dado** un atacante fuera de alcance o de cono, **cuando** ataca, **entonces** el objetivo no se ve afectado y el cooldown corre igual.
5. **Dado** un atacante en cooldown, **cuando** envía otro ataque, **entonces** no ocurre nada.
6. **Dado** un atacado que llevaba huevo, **cuando** recibe el golpe, **entonces** el huevo queda suspendido en el punto del impacto y cualquier jugador montado sin botín puede recogerlo.
7. **Dado** un huevo suspendido, **cuando** pasa `SuspendedSeconds` sin que nadie lo recoja, **entonces** reaparece en su punto de origen del nido.
8. **Dado** un jugador recién recuperado, **cuando** lo atacan de nuevo, **entonces** el golpe vale.
9. **Dado** que es de día, **cuando** un jugador intenta robar un animal, **entonces** no puede.
10. **Dado** que es de noche y el dueño está dentro de su corral, **cuando** un jugador intenta robar, **entonces** no puede.
11. **Dado** que es de noche y la granja está expuesta, **cuando** un ladrón montado y con sitio completa el prompt, **entonces** el animal desaparece del corral, el ladrón lo lleva a la vista de todos y el dueño recibe el aviso.
12. **Dado** un robo en curso, **cuando** el dueño golpea al ladrón, **entonces** el animal vuelve a su slot y ambos reciben aviso.
13. **Dado** un robo en curso, **cuando** el ladrón entra en su `DeliveryZone`, **entonces** el animal aparece en su corral y, tras salir y volver a entrar los dos, sigue siendo del ladrón y solo del ladrón.
14. **Dado** un robo en curso, **cuando** el ladrón o el dueño salen del servidor, **entonces** el animal sigue siendo del dueño.
15. **Dado** un ladrón con la granja llena, **cuando** intenta robar, **entonces** recibe `ActionRejected` y el animal no se mueve.
16. **Dado** un animal en tránsito, **cuando** su dueño intenta venderlo o mejorarlo, **entonces** se rechaza.

---

## 11. Plan de prueba en Studio

Preparación: los comandos de prueba anteriores más `Debug.SetPhase`, `Debug.SetPhaseDurations(day, night)` y `Debug.Stun(player, seconds)`. Iniciar con Test > Servidor local, 3 jugadores, cada uno con un animal.

| # | Pasos | Resultado esperado |
|---|---|---|
| 1 | `SetPhaseDurations(20, 20)` y observar dos ciclos. | Los tres clientes cambian a la vez; la cuenta atrás coincide. |
| 2 | Cerrar y reabrir un cliente a mitad de la noche. | Entra viendo la noche. |
| 3 | Jugador 1 ataca al 2 a corta distancia y de frente. | El 2 queda inconsciente, desciende y se recupera a tiempo. |
| 4 | Jugador 1 ataca desde lejos, de espaldas y durante el cooldown. | Ningún efecto en los tres casos. |
| 5 | Jugador 2 lleva huevo; el 1 lo golpea; el 3 recoge el huevo suspendido. | El 3 lo lleva; la madre cambia de objetivo según `TargetMode`. |
| 6 | Repetir 3 diez veces observando al atacado en los otros dos clientes. | Sin saltos de posición notables al empezar y terminar el aturdimiento. |
| 7 | Repetir 5 sin que nadie recoja el huevo. | Vuelve al nido al terminar el tiempo. |
| 8 | De día, el jugador 2 intenta robar en la granja del 1. | No aparece el prompt y, si se fuerza, el servidor lo ignora. |
| 9 | De noche, el jugador 1 se queda en su corral; el 2 intenta robar. | No puede. |
| 10 | De noche, el jugador 1 sale; el 2 roba un animal. | Animal en tránsito; aviso y marcador para el 1. |
| 11 | El jugador 1 monta, alcanza al 2 y lo golpea. | El animal vuelve a su slot. |
| 12 | Repetir 10 y dejar que el 2 entregue. Salir y volver a entrar los dos. | El animal es del 2 en ambos perfiles; el 1 ya no lo tiene. |
| 13 | Repetir 10 y cerrar la ventana del ladrón; repetir cerrando la del dueño. | En ambos casos el animal sigue siendo del 1. |
| 14 | Llenar la granja del jugador 2 e intentar robar. | Rechazado con `CapacityFull`. |
| 15 | **Exploit, spam.** Enviar `RequestAttack` 200 veces seguidas desde el cliente. | Un solo ataque procesado por cooldown; el exceso se registra. |
| 16 | **Exploit, objetivo falso.** Enviar `RequestAttack` con el propio `UserId`, con uno inexistente, con un texto y con un jugador al otro lado del mapa. | Ningún aturdimiento y ningún error en el servidor. |
| 17 | **Exploit, robo lejano.** En el cliente, poner la distancia del prompt de un slot en 1000 y la duración en 0; activarlo de lejos, de día y con el dueño dentro. | Ignorado en los tres casos. |
| 18 | **Exploit, teletransporte con animal.** Con un animal robado, mover la montura a la `DeliveryZone` desde el cliente. | No se entrega; el ladrón es recolocado; a la tercera el animal vuelve a su dueño. |
| 19 | **Exploit, ignorar el aturdimiento.** Estando inconsciente, intentar mover la montura desde el cliente. | La montura sigue cayendo según el servidor. |
| 20 | **Exploit, duplicado.** Durante la entrega de un animal robado, el dueño envía en ráfaga `RequestSellAnimal` de ese animal. | Una sola de las dos operaciones tiene efecto; el animal no existe dos veces ni se paga y se entrega a la vez. |
| 21 | Detener el servidor con un robo en curso y un huevo suspendido. | Al reiniciar, el animal es del dueño. |

---

## 12. Tareas

Roles: **SV** scripter de servidor, **CL** scripter de cliente, **3D** builder, **UI**.

| # | Tarea | Rol | Días | Depende de |
|---|---|---|---|---|
| PV-01 | `DayNightConfig` y `DayNightService`: reloj, atributos y señal de cambio. | SV | 0,5 | Fase 0 |
| PV-02 | `DayNightController`: iluminación de día y de noche, aviso de noche próxima. | CL | 0,5 | PV-01 |
| PV-03 | Indicador de fase y cuenta atrás en el HUD. | UI | 0,5 | PV-01 |
| PV-04 | `CombatConfig` y `CombatService`: validación de `RequestAttack` y cooldown. | SV | 1 | Vuelo VN-03, VN-09 |
| PV-05 | `CombatService`: aturdimiento, cambio de propiedad de red y caída controlada. | SV | 1 | PV-04 |
| PV-06 | `CombatController`: selección de objetivo, envío y animación de ataque. | CL | 1 | PV-04 |
| PV-07 | `StunController`: bloqueo de input, animación de caída y recuperación. | CL | 0,5 | PV-05 |
| PV-08 | Huevo suspendido: Part con prompt, expiración, regreso al nido y aviso a la madre. | SV | 1 | PV-05, Vuelo VN-12 |
| PV-09 | Botón táctil de ataque e indicador de cooldown. | UI | 0,5 | PV-06 |
| PV-10 | `AnimalTheftService`: prompt de robo, validaciones, reserva y estado en tránsito. | SV | 1 | Granja G-05, G-14, PV-01 |
| PV-11 | `AnimalTheftService`: entrega con `TransferAnimal` y guardado forzado. | SV | 1 | PV-10 |
| PV-12 | `AnimalTheftService`: recuperación por golpe del dueño y cancelaciones. | SV | 0,5 | PV-05, PV-10 |
| PV-13 | `CarryVisualController`: animal robado colgando de la montura; prompts de robo visibles solo cuando procede. | CL | 1 | PV-10 |
| PV-14 | `NotificationController`: avisos de robo, recuperación, pérdida y ganancia; marcador del ladrón. | CL, UI | 1 | PV-10 |
| PV-15 | Efectos de golpe, aturdimiento y huevo suspendido; animaciones de ataque por clase. | 3D | 1 | — |
| PV-16 | Módulo de pruebas y ejecución del plan de la sección 11. | SV, CL | 1 | Todas |

Total aproximado: 13 días de trabajo, unos 6,5 del scripter de servidor y 4 del de cliente. PV-01 a PV-03 no dependen del combate y pueden hacerse antes, junto con la protección de Granja (G-14).

---

## Pendientes a decidir antes de programar este sistema

Ordenados por cuánto bloquean.

**Bloquean el inicio**

1. **V-11** Dónde vale atacar. Decide el tamaño de `Bounds` y si recuperar un animal es viable.
2. **P-04** Alcance, cono, cooldown y aturdimiento por ataque. Sin números no se puede probar el combate.
3. **P-01** Qué es el "rango" y si modifica el ataque.
4. **V-20** Confirmar que el animal robado cambia de dueño para siempre.

**Bloquean una tarea concreta**

5. **V-15** Qué pasa si un tercero golpea al ladrón (PV-12).
6. **V-13 y V-14** Amanecer o regreso del dueño con un robo en curso (PV-12).
7. **V-16** Qué se puede robar, con qué pulsado y si hay límite por noche (PV-10).
8. **V-17** Cuándo se comprueba el sitio en la granja del ladrón (PV-10).
9. **V-08** Duración del huevo suspendido y si quien lleva huevo puede atacar (PV-04, PV-08).
10. **T-15** Marcador del ladrón para el dueño (PV-14).
11. **T-14** Golpear a un jugador ya inconsciente (PV-05).

**Solo valores; se ajustan al final**

12. **P-03** Duración del día y de la noche.
13. Velocidad de caída del inconsciente y tolerancias de alcance y ángulo (T-07).
14. **V-10** Si tocar el suelo inconsciente tiene alguna consecuencia.
15. **T-16** Si los ataques al aire gastan cooldown.
