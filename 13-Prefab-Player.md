# Prefab del jugador y sus parámetros

Esta página explica cómo está armado el jugador, dónde vive cada número y cómo moverlo sin tocar código.

---

## Qué prefabs existen

| Prefab | Qué es | Cuándo usarlo |
|---|---|---|
| `Prefabs/Player.prefab` | El jugador **actual**. Tiene todos los sistemas nuevos. | Desarrollo en curso. |
| `Prefabs/Player_v1.prefab` | La **V1 congelada** (demo v0.2.0). Sin sistemas nuevos. | Comparar, o usarlo como segundo personaje. |

### Cómo se mantiene la V1 sin duplicar código

No hay una copia de los scripts. La V1 es el mismo código con **un componente menos**:

```
Player.prefab      → tiene PlayerStance  → estilos + bloqueo
Player_v1.prefab   → NO tiene PlayerStance → comportamiento v0.2.0
```

Todos los seams que leen `PlayerStance` son **null-safe**: si el componente no está, los multiplicadores valen 1 y no pasa nada.

> **CONTRATO**: cualquier mecánica nueva que cambie cómo se siente la V1 tiene que ser null-safe o vivir detrás de un gate en `PlayerStance`. Si no, la V1 cambia en silencio.

**Para usar la V1**: arrastrá `Player_v1.prefab` a la escena en lugar de `Player.prefab`. Nada más.

---

## Componentes del jugador

Todos en la raíz del prefab, namespace `MK.Rebuild`:

| Componente | Rol |
|---|---|
| `PlayerMotor` | Movimiento, salto, muro, ledge. El dueño de la física. |
| `PlayerDash` | El dash. |
| `PlayerCombat` | Combos, buffers, hitboxes, hitstop, cancel windows. |
| `PlayerAbilities` | Habilidades H1 (proyectil) y H2 (área). |
| `PlayerDamage` | Vida, hit reaction, muerte. El "hurt path". |
| `PlayerStance` | **Nuevo.** Estilo (Mantis/Tarkatana) y bloqueo. |
| `AnimatorVisual` | Driver concreto del Animator. |
| `StyleMeter` | Rango y cargas de fatality (valor interno, sin HUD). |
| `PlayerKnockback` | Empuje al recibir un golpe. |
| `PlayerShadow` | Sombra de contacto. |
| `CheckpointSystem` | Respawn. |

Más los de Unity: `Transform`, `MeshFilter`, `MeshRenderer`, `CapsuleCollider`, `Rigidbody`.

---

## Dónde vive cada número

Hay **tres niveles**, de más rápido a más permanente.

### 1. En vivo, en Play Mode — `DebugWindow` (F1)

El panel de debug ya expone sliders para las perillas de combate. **Son los mismos knobs del diseño de feel**, así que no hay que tocar código para probar:

| Slider | Qué hace |
|---|---|
| `attackSpeedScale` | Multiplica la cadencia de todos los pasos. 2 = el doble de rápido. |
| `attackReachScale` | Multiplica radio **y** offset del hitbox (el borde crece con él). |
| `hitstopScale` | Multiplica el freeze al conectar. 0 = sin freeze. |
| `cancelStartScale` | > 1 abre la ventana de cancel **más temprano**. |
| `maxTargetsOverride` | 0 = usa el `maxTargets` de cada paso; N > 0 = fuerza N víctimas. |

Se pierden al salir de Play Mode. Sirven para encontrar el valor, no para guardarlo.

### 2. En el asset — `Data/PlayerParams.asset`

El **único** lugar de los números de gameplay. Un asset por perfil. Si mañana hay dos personajes, son dos `PlayerParams`.

#### Locomoción y salto
| Campo | Valor actual | Qué controla |
|---|---|---|
| `walkSpeed` | 6.0 | Velocidad de caminata (m/s, fija en la zona de walk). |
| `runSpeed` | 9.0 | Velocidad de carrera (m/s, fija). |
| `jumpVelocity` | 10.0 | Velocidad de despegue (**no** altura: apex = v²/2g). |
| `gravity` | −25 | Gravedad en el aire. |
| `walkInputThreshold` | 0.2 | Debajo de esto = idle. |
| `runInputThreshold` | 0.4 | Hasta esto = walk; arriba = run. |
| `fallGravityMultiplier` | 2.2 | Gravedad extra al caer (snap down). |
| `jumpCutMultiplier` | 0.45 | Soltar salto ascendiendo escala la velocidad (short hop). |
| `maxFallSpeed` | −25 | Caída máxima. |

#### Timing de salto
| Campo | Valor actual | Qué controla |
|---|---|---|
| `jumpBuffer` | 0.15 | Cuánto dura un salto bufferizado en el aire. |
| `coyoteTime` | 0.12 | Gracia para saltar después de dejar el suelo. |
| `jumpLockout` | 0.33 | **Fallback** del lockout de aterrizaje. El valor vivo se deriva del clip. |
| `landingClipSpeed` | 4.0 | **Tiene que coincidir** con el `m_Speed` del estado Landing en `Leena.controller`. |
| `jumpLockoutExtra` | 0.1 | Asentamiento extra sobre el clip de landing. |

#### Retiming de clips (temporal)
| Campo | Valor actual | Qué controla |
|---|---|---|
| `jumpStartSpeed` | 8.2 | Velocidad del estado JumpStart. |
| `flipMidAirSpeed` | 3.5 | Velocidad de FlipMidAir. |
| `dashClipSpeed` | 2.29 | Velocidad del estado Dash. |
| `deathClipSpeed` | 3.5 | Velocidad de Death (el respawn se deriva de esto). |
| `hitReactionClipSpeed` | 1.0 | Velocidad de HitReaction. |
| `mantleClipSpeed` | 2.78 | Velocidad del mantle. |

> Estos multiplicadores existen porque los clips **todavía no están retimeados a x1**. Cuando los animadores los entreguen, van a 1 y el código no cambia.

#### Combate
| Campo | Valor actual | Qué controla |
|---|---|---|
| `attackSpeedScale` | 1.5 | Cadencia (también en F1). **Hoy el asset está a 1.5x**: los ataques van 50% más rápido que lo autoriado. |
| `attackReachScale` | 1.0 | Alcance (también en F1). |
| `hitstopScale` | 1.0 | Hitstop (también en F1). |
| `cancelStartScale` | 1.0 | Inicio de ventana de cancel (también en F1). |
| `maxTargetsOverride` | 0 | Tope de víctimas (también en F1). |
| `directionFlickWindow` | 0.22 | Cuánto hay que **mantener** una dirección para que cuente como variante. Un flick elige Forward/Side/Back; caminar con el stick usa el combo neutral. |

#### Feel
| Campo | Valor actual | Qué controla |
|---|---|---|
| `accelTime` | 0.08 | Tiempo a velocidad máxima. |
| `decelTime` | 0.10 | Tiempo en frenar. |
| `airControlFactor` | 0.66 | Control aéreo (0-1). |
| `turnSpeed` | 1500 | Giro visual (grados/s). |

#### Grounding y muros
| Campo | Valor actual | Qué controla |
|---|---|---|
| `groundRayOffset` | 0.4 | Radio de los 4 rayos de suelo. |
| `groundNormalMinDot` | 0.7 | Normal mínima para contar como suelo (hasta 45°). |
| `wallCheckDistance` | 0.7 | Distancia de sonda al muro. |
| `wallBandSize` / `wallBandHeight` | 1.2·0.6·1.2 / 0.4 | Volumen de la banda de agarre. |
| `wallNormalThreshold` | 0.5 | Máximo `|normal.y|` que sigue contando como muro. |
| `wallSlideSpeed` | 0.0 | Deslizamiento colgado (0 = quieto). |
| `wallJumpVelocity` / `wallJumpPushOff` | 8.0 / 6.0 | Salto de pared: altura y empuje. |
| `wallJumpLockTime` / `wallReGrabDelay` | 0.15 / 0.20 | Bloqueo de control / anti re-agarre. |
| `facingDotThreshold` | 0.5 | Solo agarra si mira al muro. |
| `wallCoyoteTime` | 0.12 | Gracia para encadenar salto de pared. |
| `wallReleaseHop` / `wallReleaseThreshold` | 3.0 / −0.5 | Soltar la pared con abajo. |

#### Ledge (mantle)
| Campo | Valor actual | Qué controla |
|---|---|---|
| `gripDepth` | 0.6 | Cuánto cuelga por debajo del borde. |
| `hangGripHeight` / `hangBandSize` | 0.4 / 1.2·0.3·0.7 | Banda de manos: el borde tiene que tocar **esto**, no el cuerpo. |
| `autoMantle` | false | true = sube solo; false = colgar + salto. |
| `mantleDuration` | 0.4 | Duración del warp de subida. |
| `mantleStepForward` | 1.0 | Paso adelante al terminar (limpia el trigger). |
| `mantleArcRadius` | 1.5 | Bulge del arco, en múltiplos del radio del cuerpo. |

### 3. En `PlayerStance` — bloqueo y estilos

Se edita en el inspector del prefab, no en un asset:

| Campo | Valor actual | Qué controla |
|---|---|---|
| `initialStance` | Mantis | Estilo al arrancar. |
| `blockSpeedMultiplier` | 0.35 | Velocidad mientras bloquea (el "slow strafe"). |
| `blockDamageMultiplier` | 0.2 | Daño recibido bloqueando (−80%). |
| `allowStanceSwitch` | on | **Gate.** Apagado, el cambio de estilo se ignora. |
| `allowBlock` | on | **Gate.** Apagado, el bloqueo se ignora por completo. |
| `allowDashParry` | on | **Gate.** Apagado, el dash no consume golpes (solo conserva los iframes). |
| `parryWindowSeconds` | 0.15 | Duración de la ventana de parry en Mantis (y de la plantada). |
| `tarkatanaDashDistanceMultiplier` | 1.35 | Cuánto más lejos llega el lunge en Tarkatana. |
| `mantisTint` / `tarkatanaTint` / `blockTint` | azul / naranja / celeste | Tinte de **debug**, no es el VFX final. |
| `parryTint` / `parryFlashSeconds` | blanco / 0.18 | Flash al parar un golpe. |

**El dash cambia por estilo** — mismo botón, verbos opuestos:

| | Mantis | Tarkatana |
|---|---|---|
| Qué hace | **Se planta y espera** | **Se lanza hacia adelante** |
| Distancia | 0 m | ×1.35 del valor base |
| Ventana | 0.15 s | sin frames defensivos |
| Si entra un golpe | **PARRY**: anula el daño y deja al enemigo en stagger | lo come |

> El parry **no te mueve**: apretar el botón en Mantis te clava en el lugar. Si el golpe entra, el enemigo queda expuesto y podés contraatacar; si no, comés el golpe y el cooldown ya se gastó.

> El lunge **no se puede cancelar** — ni con ataque ni con salto. Es un compromiso, y cancelarlo se siente como un dash débil.

> El lunge **ignora el rango del aim-assist**: elige al enemigo más cercano dentro del cono sin importar la distancia, y la distancia del dash **se estira hasta llegar** (tope en `maxLungeDistance`), a velocidad constante. Un lunge que se queda corto se ve cansado.

Tunables del lunge (en `PlayerDash`, no en `PlayerStance`):

| Campo | Default | Qué controla |
|---|---|---|
| `maxLungeDistance` | 10 | Tope de alcance del lunge. |
| `lungeSpeed` | 14 | Velocidad de viaje; la duración se estira con la distancia. |
| `lungeStopOffset` | 1.0 | A cuántos metros del enemigo frena (no te metés adentro). |

Sin `PlayerStance` (la V1), el dash queda exactamente como lo autoriado.

**Limitación conocida:** el stagger del atacante se busca por sonda (el hurt path solo lleva la dirección del empuje, no la referencia del atacante). En 1v1 es exacto; en multitud puede stunear al más cercano. Se resuelve pasando un parámetro `source` cuando se refactorice el hurt path.

Los gates existen para poder apagar un sistema sin quitar el componente — útil para comparar sensaciones.

---

## Input

Archivo: `Input/Player.inputactions`. El wrapper `PlayerInput.cs` **se regenera solo** (`generateWrapperCode: 1` en el `.meta`) — nunca hace falta escribirlo a mano.

| Acción | Teclado / Mouse | Gamepad | Joystick |
|---|---|---|---|
| `Move` | WASD | leftStick | stick, hat |
| `Jump` | Space | buttonSouth | button1, trigger |
| `LightAttack` | Mouse izq. | buttonWest | button2, button3 |
| `HeavyAttack` | Mouse der. | buttonNorth | button4 |
| `Dash` | LeftShift | buttonEast | button5, button6 |
| `Skill1` | Digit1 | rightTrigger | button7, button9 |
| `Skill2` | Digit2 | leftTrigger | button8, button10 |
| `Block` | E | leftShoulder | button11 |
| `Grab` | F | rightShoulder | button12 |
| `StanceSwitch` | Q | **R3** (rightStickButton) | button13 |

> Los bindings de `Joystick` son obligatorios: los pads genéricos y de Android **no enumeran como `Gamepad`**. Sin ellos, el control anda en gameplay y muere en el menú.

`Grab` todavía no tiene consumidor: la acción existe para cuando se implemente el agarre.

---

## Gotchas

- **Los defaults del script NO son los del asset.** `PlayerParams.cs` trae `jumpVelocity 8`, `gravity −20`, `landingClipSpeed 2`, `attackSpeedScale 1` y `turnSpeed 720`; el asset entregado tiene **10, −25, 4, 1.5 y 1500**. Si creás un `PlayerParams` nuevo desde el menú, arranca con los defaults del script: **duplicá el asset**, no lo crees de cero.
- `attackSpeedScale` está en **1.5** en el asset: los combos ya van 50% más rápido que lo autoriado, además del retiming de los clips. Es la primera perilla a mover si "las combos están muy rápidas".
- `landingClipSpeed` **tiene que coincidir** con el `m_Speed` del estado Landing en `Leena.controller`, o el lockout deriva mal.
- Los `*ClipSpeed` son **temporales**. Si un clip se retimea, el multiplicador va a 1 — no se borra el campo.
- `PlayerMotor`, `PlayerCombat` y `PlayerStance` crean **cada uno** su `new PlayerInput()`. Funciona, pero es deuda: consolidar en un servicio compartido está pendiente.
- El tinte de `PlayerStance` escribe `_BaseColor` y `_Color` por `MaterialPropertyBlock`: **no modifica ningún material**. Si el shader del personaje no tiene ninguna de esas propiedades, no hay feedback visual (el log de consola funciona igual).
