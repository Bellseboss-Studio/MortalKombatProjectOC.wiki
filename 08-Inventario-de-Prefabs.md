# Inventario de prefabs

Todos los prefabs viven bajo `Assets/_MKRebuild/Prefabs/`.

La columna **Cablear** indica qué referencias de escena quedan vacías al colocar el prefab y tenés que asignar vos.

---

## Cámaras

| Prefab | Qué es | Cablear |
|---|---|---|
| `Cameras/GameplayCamera` | Vcam base + `CameraRig`. Prioridad 10. | `Follow`/`LookAt` = Player |
| `Cameras/RoomVcam` | Vcam de sala (Follow + Composer). Prioridad 0. | `Follow`/`LookAt` = Player |
| `Cameras/CameraZone` | Trigger + `CameraZone`. Prioridad 20. | `vcam` = la `RoomVcam` de la sala |
| `Cameras/BossVcam` | Vcam de boss (Follow + Composer + Deoccluder). Prioridad 0. | `Follow`/`LookAt` = `BossTargetGroup` |
| `Cameras/BossTargetGroup` | `CinemachineTargetGroup`. Se llena en runtime. | — |
| `Cameras/CameraDirector` | Árbitro de cámaras. | `brain`, `baseCamera`, `player`; para boss: `bossCamera`, `bossGroup`, `bossArenaVolume` |
| `Cameras/ShotVcam` | Vcam de plano de cinemática. Prioridad 100, **inactiva**. | — (se referencia desde la timeline) |

## Flow y cinemáticas

| Prefab | Qué es | Cablear |
|---|---|---|
| `Flow/FlowDirector` | `PlayableDirector` + `CinematicDirector` + `GameFlowController` + 5 `PD_*` hijos. | `bindings`, `hudRoot`, `cameras`, `motor`, `playerDamage`, `playerActor`; `cinematics`, definiciones, `bossTrigger`, `pauseMenu` |
| `Flow/FlowTrigger` | Trigger + `FlowTrigger`. Dispara un estado. | `target` (estado), `once` |
| `Actions/KillAllEnemiesAction` | Acción de ejemplo: mata a todos los enemigos. | — (se referencia desde un `CinematicEvent`) |

## Boss

| Prefab | Qué es | Cablear |
|---|---|---|
| `Boss/BossEncounter` | `BossSpawner`. | `prefab` = `Boss_Brute`, `spawnPoint`, `spawnOnStart = false` |
| `Boss/BossEntryZone` | Trigger + `BossEncounterTrigger`. | `spawner` = el `BossEncounter` |
| `Boss/BossArena` | Trigger + `BossArena` + barreras + exit wall. | `trigger`, `barriers`, `exitWall`, `exitPortal` |

## Enemigos

| Prefab | Qué es | Cablear |
|---|---|---|
| `Enemies/Esbirro` | Melee básico. | — |
| `Enemies/Embestidor` | Carga. | — |
| `Enemies/Punalada` | Ataque corto. | — |
| `Enemies/Tirador` | A distancia. | — |
| `Enemies/Boss_Brute` | Boss de dos fases. | — |
| `Enemies/EnemyProjectile` | Proyectil. | — |
| `World/EnemySpawner` | Oleada. | `prefab`, `spawnPoints`, `initialCount`, `spawnOnStart` |

## Mundo

| Prefab | Qué es | Cablear |
|---|---|---|
| `World/Wall` | Cubo sólido. | Capa según uso |
| `World/Ledge` | Marcador de borde para colgarse. | — |
| `World/Grabbable` | Marcador de pared agarrable. | — |
| `World/Checkpoint` | Registra respawn. | `sectionId` |
| `World/KillPit` | `Hazard_KillPit`. | — |
| `World/SoftPit` | `Hazard_SoftPit`. | `safePoint` |
| `World/HazardWall` | `Hazard_Wall`. | — |

## UI

| Prefab | Qué es | Cablear |
|---|---|---|
| `UI/HUD` | Canvas con `BossHealthBar`. | — |
| `UI/PauseMenu` | Menú de pausa y cartel final. | — (se auto-resuelve) |

---

## Assets que no son prefabs

### Definiciones (`Assets/_MKRebuild/Data/`)

| Asset | Tipo |
|---|---|
| `Cinematic_Intro`, `Cinematic_Beat`, `Cinematic_BossIntro`, `Cinematic_BossTransition`, `Cinematic_DemoEnd` | `CinematicDefinition` |
| `Enemy_Esbirro`, `Enemy_Embestidor`, `Enemy_Punalada`, `Enemy_Tirador` | `EnemyDefinition` |
| `Boss_Brute` | `BossDefinition` |
| `Hazard_KillPit`, `Hazard_SoftPit`, `Hazard_Wall` | `HazardDefinition` |
| `PlayerParams` | `PlayerParams` |

### Timelines (`Assets/_MKRebuild/Timelines/`)

`TL_Intro`, `TL_Beat`, `TL_BossIntro`, `TL_BossTransition`, `TL_DemoEnd`, `TL_Test`.

Cada una tiene un `CinemachineTrack` + un `CinemachineShot` de 2.8 s. Son **placeholders**: reemplazá los encuadres.

---

## Reglas al crear un prefab nuevo

1. Guardalo en la carpeta que corresponda.
2. Si contiene referencias a objetos de escena, aceptá que quedan vacías: documentá el cableado.
3. Si el prefab necesita una capa específica (por ejemplo, `Floor` para geometría que ocluye), ponela en el prefab.
4. No guardes prefabs con `CameraRig` salvo la cámara base.
5. Para extraer un objeto de la escena sin romperla: `PrefabUtility.SaveAsPrefabAsset` (guarda una copia, no convierte la instancia).
