# Enemigos

## Prefabs disponibles

`Assets/_MKRebuild/Prefabs/Enemies/`

| Prefab | Rol |
|---|---|
| `Esbirro` | Melee básico. |
| `Embestidor` | Carga en línea recta. |
| `Punalada` | Ataque rápido y corto. |
| `Tirador` | Ataque a distancia (usa `EnemyProjectile`). |
| `Boss_Brute` | Boss de dos fases. |
| `EnemyProjectile` | Proyectil genérico de enemigo. |
| `XBotVisual` | Visual placeholder. |

Cada enemigo tiene su `EnemyController`, un `HitReceiver` y una `EnemyDefinition` asignada.

---

## `EnemySpawner`

Prefab `World/EnemySpawner`. Coloca una oleada.

| Campo | Qué es |
|---|---|
| `prefab` | `EnemyController` a instanciar. |
| `spawnPoints` | Array de transforms donde aparecen. |
| `initialCount` | Cuántos spawnea al inicio. |
| `spawnOnStart` | Si spawnea solo al cargar la escena. |

- Si `spawnPoints` tiene menos puntos que `initialCount`, rota entre ellos.
- `ResetEncounter()` se llama desde `SectionReset` al morir el jugador: destruye la oleada y la vuelve a spawnear.

### Cómo colocar una oleada

1. Arrastrá `World/EnemySpawner` a la escena.
2. Asigná el prefab del enemigo.
3. Creá hijos vacíos como puntos de spawn y arrastralos al array.
4. Definí `initialCount`.
5. Dejá `spawnOnStart` en `true` salvo que quieras dispararlo por código.

---

## `EnemyDefinition`

ScriptableObject en `Assets/_MKRebuild/Data/`. Un asset por arquetipo: `Enemy_Esbirro`, `Enemy_Embestidor`, `Enemy_Punalada`, `Enemy_Tirador`.

| Campo | Qué controla |
|---|---|
| `id` | Identificador para debug. |
| `maxHp` | Vida. |
| `moveSpeed` | Velocidad de movimiento. |
| `aggroRadius` | Radio de detección. |
| `turnSpeed` | Giro por segundo. |
| `attackRange` | Alcance. |
| `attackDamage` | Daño. |
| `attackTell` | Anticipación del ataque. |
| `attackRecovery` | Recuperación post ataque. |
| `attackCooldown` | Cooldown entre ataques. |
| `poiseThreshold` | Golpes para romper la pose. |
| `staggerDuration` | Duración del stagger. |
| `deathDelay` | Delay antes de desaparecer. |
| `attackKind` | `Melee`, `Charge`, `Ranged`, `Backstab`. |
| `chargeStartRange`, `chargeSpeed`, `chargeDistance`, `chargeOvershoot` | Parámetros del ataque de carga. |

Los números viven en el asset, no en el código.

---

## Boss

### `Boss_Brute`

- Dos fases. `BossDefinition` define `phaseHp` (400 por defecto).
- Fase 1: slam telegrafiado y carga en línea.
- Al recibir el golpe letal de fase 1: pasa a fase 2, se vuelve invulnerable y ruge.
- Fase 2: más rápido, invoca esbirros.
- Al morir: habilita la salida de la arena.

### `BossEncounter` (`BossSpawner`)

Prefab `Boss/BossEncounter`.

| Campo | Qué es |
|---|---|
| `prefab` | `Boss_Brute`. |
| `spawnPoint` | Dónde aparece. |
| `spawnOnStart` | Dejalo en **false** para un encuentro on-demand. |

- `SpawnBoss()` es idempotente: si ya hay un boss vivo, no hace nada.
- Instancia el boss **dormido** (`Frozen = true`). El flow lo despierta al entrar a `BossFight`.
- `ResetBoss()` → `ResetForRespawn`, que hace el retry completo a fase 1.

### `BossEntryZone` (`BossEncounterTrigger`)

Prefab `Boss/BossEntryZone`.

- `BoxCollider` en trigger.
- Campo `spawner` (arrastrá el `BossEncounter`) y `once`.
- Al entrar el jugador: `SpawnBoss()` y emite `Triggered`, que el flow usa para `BossIntro`.
- `Rearm()` lo vuelve a habilitar tras una muerte.

### `BossArena`

Prefab `Boss/BossArena`.

| Campo | Qué es |
|---|---|
| `trigger` | Volumen de la arena. Detecta al jugador. |
| `barriers` | Paredes N/S/O que se cierran durante la pelea. |
| `exitWall` | Pared del lado de la salida. |
| `exitPortal` | Portal de salida (inactivo hasta matar al boss). |
| `closeDelaySeconds` | Delay antes de cerrar (1 s). |

- Las barreras y el exit wall **tienen que estar en la capa `Floor` (13)** para que el Deoccluder las vea.
- El `CameraDirector.bossArenaVolume` apunta al `BoxCollider` de este objeto.
- Al morir el boss: `UnlockExit()` abre todo y activa el portal.

### Cómo colocar el encuentro

1. Arrastrá `Boss/BossArena`; escalá el trigger al tamaño de la arena.
2. Asigná las barreras, el exit wall y el exit portal.
3. Arrastrá `Boss/BossEncounter` al punto de spawn y asignale `Boss_Brute`.
4. Arrastrá `Boss/BossEntryZone` antes de la arena y asignale el spawner.
5. Configurá la cámara de boss (ver [Cámaras](01-Camaras)).
6. Cableá el `FlowDirector` (ver [Armar una arena de boss](07-Armar-una-arena-de-boss)).
