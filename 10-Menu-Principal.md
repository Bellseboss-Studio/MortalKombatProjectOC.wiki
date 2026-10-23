# Menú principal

`_MKRebuild/Scenes/MainMenu_.unity` es un fork de la escena legacy al que se le quitaron **todos** los scripts, FMOD, PlayFab, PPv2 y herramientas de editor. El arte y la cinemática quedaron intactos.

![Menú principal en Play Mode](images/mainmenu_ui.png)

## La cinemática

`TL_Menu` dura **5:31** y tiene 15 tracks:

| Track | Bindeado a |
|---|---|
| `CinemachineTrack` | `MainCamera` (brain) → shot `Camera` |
| `AnimationTrack` | `Camera` |
| `AnimationTrack` | `Leena_Model` |
| 6× `AnimationTrack` | `Logo`, `Play`, `Options`, `Extras`, `Credits`, `Quit`, `FadeOut_image` |
| 2× `ActivationTrack` | `Amuleto01`, `Logo` |
| 3× `AudioTrack` | sting, ambience, música |

Los clips grabados viven dentro del `.playable`, así que viajan con el asset.

## `MenuCinematicBoot`

Vive en `MainMenuBoot`. Campos:

| Campo | Qué es |
|---|---|
| `director` | El `PlayableDirector` de `TL_Menu`. |
| `bindings` | Tabla explícita de 15 filas: track → target. |
| `exposedReferences` | El shot de Cinemachine. |
| `menuMusicLoop` | AudioSource de loop para cuando termina el clip de música del timeline. |
| `menuReadyTime` | **12 s** por defecto. Al pasar ese tiempo el menú se vuelve interactivo aunque la cinemática siga. |
| `skipAction` | Acción `UI/Skip`. A salta al último frame. |

### Comportamiento

- Reproduce el timeline al entrar.
- A los `menuReadyTime` segundos (o al saltar) dispara `Finished`: el menú se habilita y el timeline sigue como ambiente.
- Al saltar, arranca el loop de música de inmediato para que el menú no quede en silencio.
- Nunca avanza el flow: el menú es el destino.

## `MainMenuController`

Maneja la interacción.

| Botón | Acción |
|---|---|
| **Play** | `SceneFlowController.LoadNext()` → `Playground`. |
| **Options** | Abre el panel de opciones. |
| **Credits** | Abre el panel de créditos. |
| **Extras** | Deshabilitado (arte de la cinemática). |
| **Quit** | `Application.Quit()`. |

### Gamepad y cursor

- El cursor está **oculto y bloqueado** (`Cursor.visible = false`, `CursorLockMode.Locked`), re-afirmado cada frame.
- `Play` se selecciona solo cuando la cinemática termina o se salta.
- D-pad/stick navega con `Navigation.Mode.Automatic`.
- A / Submit activa.
- B / Esc cierra un panel.
- Mientras un panel está abierto, los botones del menú quedan `interactable = false` para que el D-pad no se escape al fondo.

### Icono de selección

`Amuleto01` se mueve al borde izquierdo del botón enfocado. Si el foco cambia, el icono se mueve con un offset fijo (`iconGap`, 17.31).

## `MenuPanel`

Panel modal construido en runtime (`Code/UI/Menu/MenuPanel.cs`). Tiene:

- Canvas overlay con dim, panel, título y botón **VOLVER**.
- `Content` para agregar sliders o texto.
- Fila con **barra de acento**, fondo azul y label blanco cuando está enfocada (`MenuRowHighlight`).

### Options

- **MASTER** → `AudioListener.volume` (funciona en todas las escenas).
- **MÚSICA** → `AudioDirector.MusicVolume` (existe en Playground).
- **SFX** → `AudioDirector.SfxVolume`.

> En el menú no hay `AudioDirector`, así que MÚSICA/SFX no afectan la música del menú; MASTER sí.

### Credits

Texto simple editable en `MainMenuController.OpenCredits()`.

## Cómo agregar una opción

1. Agregá el botón al arte del menú (o reutilizá uno existente).
2. Asignalo en `MainMenuController` (`options`, `credits`, o el array `unavailable`).
3. Si abre un panel, creá el `MenuPanel` y poblá `Content`.
4. Si es un slider, usá `MenuPanel.CreateSlider` para heredar el resaltado de fila.
5. Verificá que el botón tenga `Navigation.Mode.Automatic`.

## Splash screen

`ProjectSettings` usa `_MKRebuild/2D/LogoBellseboss.png` (logo del estudio) después del logo de Unity, 2 s cada uno, fondo negro. Se configura en **Project Settings → Player → Splash Image**.

![Menú principal sin overlay](images/mainmenu.png)
