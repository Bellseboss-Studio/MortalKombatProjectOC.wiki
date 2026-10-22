# Pausa, muerte y respawn

## `PauseMenu`

UI de pausa construida **por código** en runtime: no hay Canvas en la escena. Vive en `Prefabs/UI/PauseMenu`.

### Qué construye

- `Canvas` (ScreenSpaceOverlay, sorting order 100) + `CanvasScaler` + `GraphicRaycaster`.
- `EventSystem` + `InputSystemUIInputModule` con **acciones default** (Navigate, Submit, Cancel).
- Fondo oscuro, título y botones **RESUME** y **RESTART**.

### Cómo se abre

- `Esc` (teclado) o `Start` (gamepad).
- `Open(restartOnly: true)` para el cartel de **DEMO COMPLETE**: oculta Resume y deja solo Restart.

### Gamepad

- Al abrir, selecciona **RESUME**. En el cartel final, **RESTART**.
- D-pad / stick navega (`Navigation.Mode.Automatic`).
- `A` / Submit activa el botón seleccionado.
- Si se pierde la selección, se re-selecciona sola.
- Al cerrar, limpia la selección.

### Qué hace al abrir

1. Adquiere el token de cuerpo `BodyPriority.Cinematic`.
2. Vacía el buffer de salto.
3. Adquiere `ControlLock(ControlReason.Pause)` → `timeScale = 0`.
4. Desbloquea el cursor, lo muestra.
5. `AudioListener.pause = true`.

Al cerrar hace lo inverso, en orden inverso.

La pausa **puede** abrirse durante una cinemática: se apila sobre `Cinematic` y el `timeScale` vuelve a 0. Al reanudar, la cinemática sigue donde estaba.

### Campos

No tiene campos serializados. Todo se resuelve por `FindFirstObjectByType` y singletons.

---

## `ControlLock`

Arbitra `Time.timeScale` con un **stack de razones**, no con un bool.

```csharp
enum ControlReason { Pause, Cinematic, Hitstop }
```

- `Acquire(reason)` devuelve un `Handle`.
- `Release(handle)` es idempotente y no exige orden LIFO.
- `FreezesTime` = hay al menos un `Pause` o `Hitstop`.
- `Cinematic` se registra pero **no** toca el tiempo.
- `IsPaused` = hay una razón `Pause` activa (no significa `timeScale == 0`, para no confundir hitstop).
- `SetBaseTimeScale(x)` — lo usa el `F6` del debug.
- `Reset()` — limpia el stack, base 1, aplica. Se llama al recargar la escena.

**Regla dura:** `ControlLock` es el único lugar del proyecto que escribe `Time.timeScale`. No escribas `Time.timeScale` en otro lado.

---

## `Checkpoint`

Prefab `World/Checkpoint`.

- `BoxCollider` en trigger + `Checkpoint`.
- Campos: `sectionId`, `flashTint`, `flashDuration`.
- Al entrar el jugador, registra la pose actual (posición + facing) en el `CheckpointSystem` del Player.
- Hace un flash de color para dar feedback.

**Importante:** el `CheckpointSystem` vive en el **Player**. El checkpoint de la escena solo le pasa la pose.

`sectionId` es una etiqueta; hoy no cambia la lógica de respawn.

---

## Muerte y respawn

El dueño es `CheckpointSystem`, en el Player.

1. `PlayerDamage` emite `OnDied`.
2. `CheckpointSystem` adquiere `BodyPriority.Death`, congela el cadáver.
3. Espera la duración del clip de muerte (tiempo **real**, no escalado).
4. Resetea la sección (`SectionReset`): dummies, hazards, spawners de enemigos, boss.
5. Teletransporta al último checkpoint y warpea la cámara por el delta.
6. Cura, da invulnerabilidad y revive.

La espera usa `WaitForSecondsRealtime`: una pausa no cuelga el respawn.

### Boss: retry completo

Si el jugador muere durante la pelea:

- El `GameFlowController` vuelve a `Exploration` y **re-arma** `BossEncounterTrigger`.
- El `BossController.ResetForRespawn` devuelve al boss a **fase 1**, con HP completo y minions limpiados.
- El boss queda **dormido** (`Frozen = true`) hasta que el flow entre a `BossFight`.
- Al volver a entrar, la **intro se reproduce de nuevo**.

Esto es deliberado: la intro es la presentación del boss, así que reintroducirla sin reiniciar la pelea sería incoherente.

El reset escribe `rb.position` además de `transform.position`. Con `autoSyncTransforms` apagado, solo el transform no llega a PhysX.

---

## `SectionReset`

Un `SectionReset` por escena, en un objeto raíz.

- En `Awake` cachea los `HitReceiver` de la escena como templates inactivos, los `IResettable` y los `EnemySpawner`/`BossSpawner`.
- `ResetSection()` re-posiciona los dummies vivos, respawnea los destruidos y limpia los extras de debug.
- También resetea los hazard zones y los spawners.

No mueve al jugador: eso es del `CheckpointSystem`.
