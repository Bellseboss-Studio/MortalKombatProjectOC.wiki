# Armar una sala

Checklist para agregar una sala nueva al mapa real.

## 1. Geometría

- [ ] Colocá el suelo con `World/Wall` (o el bloque que uses).
- [ ] Colocá las paredes. Si pueden tapar la cámara de boss, van en `Floor`; si no, `Default`.
- [ ] Marcá la geometría estática como `Static`.
- [ ] Verificá que el jugador pueda entrar y salir caminando.

## 2. Checkpoint

- [ ] Arrastrá `World/Checkpoint` a la entrada de la sala.
- [ ] Asigná un `sectionId` único.
- [ ] Ajustá el `BoxCollider` para que cubra el paso.

## 3. Cámara de sala

- [ ] Colocá `Cameras/RoomVcam` dentro de la sala.
- [ ] `Follow` y `LookAt` = Player.
- [ ] Ajustá `FollowOffset` y `FOV` para el ángulo que querés.
- [ ] **Mantené el yaw dentro de ±25° respecto de la cámara base.** El gizmo te avisa.
- [ ] Colocá `Cameras/CameraZone` cubriendo la sala.
- [ ] Arrastrá la `RoomVcam` al campo `vcam` de la zona.
- [ ] Dejá `priority = 20`, `blend = 0.35`, `reentry = Reenter`.
- [ ] Verificá que haya **un solo** `CameraDirector` en la escena.

## 4. Enemigos (opcional)

- [ ] Arrastrá `World/EnemySpawner`.
- [ ] Asigná el prefab del enemigo.
- [ ] Creá puntos de spawn como hijos vacíos.
- [ ] Definí `initialCount` y `spawnOnStart`.

## 5. Peligros (opcional)

- [ ] Si hay un hueco, colocá `World/KillPit` cubriéndolo.
- [ ] Si hay una caída no letal, colocá `World/SoftPit` y asigná `safePoint`.
- [ ] Si hay una superficie que daña, colocá `World/HazardWall`.

## 6. Flow (opcional)

- [ ] Si la sala dispara una cinemática, arrastrá `Flow/FlowTrigger`.
- [ ] Asigná `target` (normalmente `Beat`) y `once`.
- [ ] Verificá que la transición sea válida desde el estado actual.

## 7. Prueba

- [ ] Entrá a la sala: la cámara tiene que blendear en ~0.35 s.
- [ ] Salí: tiene que volver a la cámara base.
- [ ] Movete y atacá: el input tiene que seguir siendo intuitivo.
- [ ] Morí: tenés que respawnear en el checkpoint de la sala.
- [ ] Revisá la consola: sin errores ni warnings de `CameraDirector`.

## Errores comunes

| Síntoma | Causa probable |
|---|---|
| La cámara no cambia al entrar | La `CameraZone` no tiene la `vcam` asignada, o el `CameraDirector` no está en la escena. |
| La cámara queda trabada en la sala | El jugador quedó dentro del volumen al desactivar la zona (no hay API de disable en runtime). |
| El input se siente invertido | La sala está fuera de la banda de ±25°. |
| El blend es instantáneo | El `CinemachineBrain` quedó en `Cut` (una cinemática no restauró el blend). |
| El jugador atraviesa las paredes | La pared está en `Wall` (15) y el Player en `Default`. |
