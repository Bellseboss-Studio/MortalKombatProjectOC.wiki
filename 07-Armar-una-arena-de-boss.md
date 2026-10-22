# Armar una arena de boss

Checklist para agregar un encuentro de boss completo.

## 1. Geometría

- [ ] Colocá el piso de la arena.
- [ ] Colocá las barreras (N/S/O) y la pared de salida (E).
- [ ] **Las barreras y el exit wall van en la capa `Floor` (13).** Es lo que permite que el Deoccluder las vea.
- [ ] Verificá que la matriz de colisiones no rompa nada: `Floor` colisiona con `Default`, `Player` y `Enemies`.
- [ ] Marcá la geometría como `Static`.

## 2. `BossArena`

- [ ] Arrastrá `Boss/BossArena`.
- [ ] Escalá su `BoxCollider` (trigger) al tamaño de la arena.
- [ ] Asigná:
  - `trigger` → el mismo `BoxCollider`.
  - `barriers` → las tres barreras.
  - `exitWall` → la pared de salida.
  - `exitPortal` → el portal de salida (inactivo).
- [ ] Dejá `closeDelaySeconds = 1`.

## 3. Spawner y entrada

- [ ] Arrastrá `Boss/BossEncounter` al punto donde aparece el boss.
- [ ] Asigná `prefab = Boss_Brute`.
- [ ] Dejá `spawnOnStart = false`.
- [ ] Arrastrá `Boss/BossEntryZone` **antes** de la arena.
- [ ] Asigná su `spawner` al `BossEncounter`.
- [ ] Ampliá el `BoxCollider` de la entrada para cubrir el paso completo (plataforma + salto + umbral), no solo una franja fina.

## 4. Cámara de boss

- [ ] Arrastrá `Cameras/BossTargetGroup`. Dejalo vacío: el director agrega los miembros.
- [ ] Arrastrá `Cameras/BossVcam`.
- [ ] `Follow` y `LookAt` = el `BossTargetGroup`.
- [ ] Prioridad `0` en reposo (el director la sube a 30). Sin `CameraRig`.
- [ ] En el `CinemachineDeoccluder` de la vcam:
  - `CollideAgainst` = **Floor | Wall**.
  - `AvoidObstacles.Strategy` = **PreserveCameraHeight**.
  - `CameraRadius` ≈ 0.3.
  - `MinimumDistanceFromTarget` ≈ 1.5.
  - `IgnoreTag` vacío.
- [ ] En el `CameraDirector`:
  - `bossCamera` → la `BossVcam`.
  - `bossGroup` → el `BossTargetGroup`.
  - `bossArenaVolume` → el `BoxCollider` del `BossArena`.

## 5. FlowDirector

El `FlowDirector` es único por escena. Si ya existe, solo agregá lo nuevo.

- [ ] Arrastrá `Flow/FlowDirector` si no existe.
- [ ] Verificá que tenga:
  - `PlayableDirector` + `CinematicDirector` + `GameFlowController`.
  - Un hijo `PD_<Beat>` por cada cinemática.
- [ ] En el `CinematicDirector`:
  - `bindings` → cada definición con su `PlayableDirector`.
  - `hudRoot` → el HUD.
  - `cameras` → el `CameraDirector`.
  - `motor`, `playerDamage`, `playerActor` → componentes del Player.
- [ ] En el `GameFlowController`:
  - `cinematics` → el `CinematicDirector`.
  - `intro`, `beat`, `bossIntro`, `bossTransition`, `demoEnd` → las definiciones.
  - `bossTrigger` → el `BossEntryZone`.
  - `pauseMenu` → el `PauseMenu`.
- [ ] Arrastrá `UI/PauseMenu` a la raíz de la escena.

## 6. Cinemáticas

- [ ] Creá una `ShotVcam` por plano (prioridad 100, inactiva, sin `CameraRig`).
- [ ] Creá la timeline con un `CinemachineTrack` bindeado al Brain y un `CinemachineShot` por plano.
- [ ] Creá la `CinematicDefinition` y asigná la timeline.
- [ ] Agregá el `PlayableDirector` como hijo `PD_<Beat>` del `FlowDirector`.
- [ ] Agregá el binding en el `CinematicDirector`.
- [ ] Asigná la definición en el campo correspondiente del `GameFlowController`.

Detalle completo: [Cinemáticas y Flow](02-Cinematicas-y-Flow).

## 7. Checkpoint

- [ ] Colocá `World/Checkpoint` en el camino de entrada a la arena.
- [ ] Verificá que el respawn quede **fuera** de la arena.

## 8. Prueba

- [ ] Entrá a la arena: se reproduce `BossIntro` y aparece el boss.
- [ ] El boss arranca **quieto** durante la intro.
- [ ] Al terminar la intro, el boss se mueve y ataca.
- [ ] Pegate a la pared del lado de la cámara: la cámara tiene que subir y no ocultar al jugador.
- [ ] Llevá al boss a fase 2: se reproduce `BossTransition`.
- [ ] Matá al boss: se reproduce `DemoEnd` y aparece el cartel **DEMO COMPLETE**.
- [ ] Morí en fase 2: al respawnear, el boss tiene que estar en **fase 1**, en su spawn y quieto.
- [ ] Volvé a entrar: la intro se reproduce de nuevo.
- [ ] `A` en el cartel final reinicia el nivel.

## Errores comunes

| Síntoma | Causa probable |
|---|---|
| El boss no spawnea al entrar | El trigger de entrada es muy chico o el `spawner` no está asignado. |
| El boss camina antes de la pelea | Falta el freeze de dormancia; verificá que `SpawnBoss` lo deje `Frozen`. |
| La cámara ignora la pared | Las barreras están en `Default`, no en `Floor`. |
| La cámara encuadra al boss pero no al jugador | El `BossTargetGroup` no recibió al jugador; verificá `CameraDirector.player`. |
| La cámara se va al punto medio entre spawn y arena | El jugador respawneó lejos y el modo boss no salió; verificá `bossArenaVolume`. |
| El boss no vuelve a su spawn | El reset solo escribió `transform.position`; tiene que escribir `rb.position`. |
| No se reproduce la intro al volver | `BossEncounterTrigger` quedó `fired`; verificá el `Rearm()` en la muerte. |
| El HUD del boss queda visible afuera | El `BossHealthBar` no tiene el gate de arena. |
