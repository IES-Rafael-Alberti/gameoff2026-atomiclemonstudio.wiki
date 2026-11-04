# Controles e interfaz

Controles, prototipo de interfaz y flujo de menús (#22).

## Controles
| Acción | Teclado | Mando (distribución Xbox) | Táctil |
|---|---|---|---|
| Moverse | WASD | Stick izquierdo / cruceta | Stick virtual |
| Saltar | Espacio | A (abajo) | Botón A |
| Acción (interruptores, llaves) | E | X (izquierda) | Botón X |
| Reiniciar pantalla | R | Y (arriba) | Botón Y |
| Girar disco izquierdo (horario) | Shift izquierdo | L1 | Palanca izquierda |
| Girar disco derecho (antihorario) | Shift derecho | R1 | Palanca derecha |
| Pausa | Esc _(propuesta)_ | Start _(propuesta)_ | Botón de pausa _(propuesta)_ |

- **Todo es remapeable** desde Ajustes, para jugar con una sola mano o adaptar los controles a una discapacidad permanente o temporal.
- **Teclas especiales de Windows:** pulsar Shift 5 veces abre ese aviso. El juego avisa la primera vez y ofrece remapear.
- **Táctil:** es el mando adaptado a la pantalla. Los discos se giran con dos palancas, una a cada lado.

## HUD
El HUD es el propio Cromoscopio:
- **Marco del visor:** el borde de plástico se ve en los márgenes de la pantalla.
- **Discos:** se ven los que tienes y en qué posición está cada uno.
- **Color activo:** se ve en el tinte del escenario y en los discos.
- **Pista disponible:** _(pendiente)_.

## Flujo de menús
```mermaid
flowchart LR
  A[Pulsa para empezar] --> B[Menú principal]
  B --> C[Nivel]
  B --> D[Ajustes]
  B --> E[Créditos]
  C --> F[Pausa]
  F --> C
  F --> D
  F --> B
  C --> G[Siguiente nivel]
  G --> C
  C --> H[Pantalla final]
  H --> B
```

| Pantalla | Opciones |
|---|---|
| Pulsa para empezar | Desbloquea el audio en el navegador |
| Menú principal | Jugar / Continuar _(propuesta)_, Ajustes, Créditos |
| Pausa | Continuar, Reiniciar pantalla, Ajustes, Salir al menú |
| Ajustes | Controles (remapeo), volumen de música y de efectos, pantalla completa, modo daltónico _(si da tiempo)_ |
| Pantalla final | Créditos y volver al menú |

Selección de niveles: _(pendiente)_. Guardado del progreso: automático al completar un nivel _(propuesta)_.
