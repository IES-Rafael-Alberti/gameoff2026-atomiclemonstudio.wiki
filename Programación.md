# Programación

Arquitectura, motor, sistemas y plataformas.

## Motor
- **Godot 4.7**, proyecto `ColorShift/`, con GDScript.
- **Renderizador:** *Compatibility*. Es el único que exporta a web; el proyecto está ahora en *Forward+* y hay que cambiarlo.
- **Exportación:** HTML5 sin hilos, para itch.io.

## Sistemas
| Sistema | Qué hace | Issue | Responsable |
|---|---|---|---|
| `GameManager` (autoload) | Estado de la partida (jugando, pausa, game over, victoria) y filtro activo | PRG-2 | @sdurutr436 |
| `SceneManager` (autoload) | Cambio de nivel con fundido a negro y reinicio de pantalla | PRG-8 | @sdurutr436 |
| `ColorState` | Posición de cada disco, filtro resultante y señal `filter_changed(color)` | PRG-2, PRG-5 | @sdurutr436, @JoelDevHub |
| `ColoredObject` | Color propio; atravesable con su filtro; modo oculto | PRG-3 | @GunterMagno |
| Shader de tinte | Escala de grises sin filtro; tinte del escenario con filtro | PRG-4 | @GunterMagno |
| Jugador | Movimiento, salto, acción, habilidades por color, muerte | PRG-1 | @JoelDevHub |
| Inventario de discos | Disco izquierdo recogible y guardado entre niveles | PRG-6 | @JoelDevHub |
| Elementos de puzle | Puertas, plataformas, interruptores, llave, salida | PRG-7 | @GunterMagno |
| Enemigos | Patrulla de lado a lado, color, muerte al tocar | _(sin issue)_ | _(pendiente)_ |
| Música adaptativa | Capas por filtro | _(sin issue)_ | _(pendiente)_ |
| Menús y ajustes | Menú principal, pausa, remapeo, volúmenes | PRG-8 | @sdurutr436 |
| Controles táctiles | Mando virtual en móvil | _(sin issue)_ | _(pendiente)_ |
| Modo daltónico | Iconos por color _(si da tiempo)_ | PRG-9 | @GunterMagno |
| VFX | Transición del filtro, partículas, desvanecido | PRG-10 | @GunterMagno |

## Representación del color _(propuesta)_
Cada primario es un bit: rojo = 1, amarillo = 2, azul = 4. El filtro activo es `disco_izq | disco_dcho`:

| Valor | Filtro |
|---|---|
| 0 | Sin filtro |
| 1 / 2 / 4 | Rojo / amarillo / azul |
| 3 | Naranja (R+A) |
| 5 | Violeta (R+Az) |
| 6 | Verde (A+Az) |

Así la tabla de mezclas sale sola y "un objeto reacciona a su filtro" es `objeto.color == filtro`. Como cada disco solo tiene un color, el 7 no puede darse.

## Reglas en el motor _(propuesta)_
- **Atravesable:** al recibir `filter_changed`, cada `ColoredObject` activa o desactiva su colisión y cambia su aspecto.
- **Oculto:** sin su filtro, el objeto se oculta y desactiva su colisión.
- **Enemigo de color:** con su filtro se oculta, pero mantiene su área de daño.
- **Habilidad:** el jugador escucha `filter_changed` y cambia sus parámetros (gravedad, salto…).

## Estado actual del código
- `game_manager.gd` tiene `colors {GREY, RED, GREEN, BLUE}`: hay que cambiar el verde por el amarillo y añadir las mezclas.
- `GameManager` y `SceneManager` no están registrados como autoload en `project.godot`.
- `SceneManager` busca las escenas en `res://scenes/`, pero la carpeta es `Scenes/`. En web y Linux se distinguen mayúsculas y minúsculas, así que fallaría al exportar.
- `game_manager.gd` llama a `change_scene("END")`, pero `"END"` no está en `paths`.

## Plataformas objetivo
Navegador web en escritorio y móvil, mediante itch.io. El análisis completo (características, ventajas, limitaciones y justificación) está en el GDD de una página.

**Adaptaciones técnicas:**
- Pasar el renderizador a *Compatibility*; los shaders deben ser compatibles con WebGL 2.
- Pantalla de "pulsa para empezar" para desbloquear el audio.
- Distinguir Shift izquierdo y derecho con `InputEventKey.location`.
- Mando con la Gamepad API del navegador; mando virtual táctil en móvil.
- Orientación horizontal, botón de pantalla completa y elementos legibles en pantallas pequeñas.
- Guardado del progreso y de los controles en `user://` (en web se guarda en el almacenamiento del navegador).
