# Mecánicas

Aquí van también las reglas de color y la tabla de mezclas (DIS-2, #25), que usan programación y diseño de niveles.

## Core loop
Explorar → identificar los obstáculos de color → girar los discos para revelar, abrir o activar una habilidad → llegar a la salida → siguiente nivel.

## El Cromoscopio
- **Disco derecho:** se tiene desde el nivel 1. Va delante.
- **Disco izquierdo:** se consigue en el nivel 4. Va detrás del derecho y se ve superpuesto a él; la vista cambia al conseguirlo.
- **Cada disco tiene 4 posiciones:** transparente, rojo, amarillo y azul. Orden en el disco: _(pendiente)_.
- **Giro:** cada pulsación avanza una posición. El disco izquierdo gira en sentido horario y el derecho en antihorario. Con 4 pulsaciones se vuelve a la posición de partida.
- **Transición:** animación de giro del disco. Duración: _(propuesta: 0,25 s)_. El cambio de reglas (qué es sólido y qué no) se aplica: _(pendiente: al empezar o al terminar la animación)_.

## Tabla de mezclas
El filtro activo es la combinación de los dos discos:

| Disco izq. \ Disco dcho. | Transparente | Rojo | Amarillo | Azul |
|---|---|---|---|---|
| **Transparente** | Sin filtro | Rojo | Amarillo | Azul |
| **Rojo** | Rojo | Rojo | Naranja | Violeta |
| **Amarillo** | Amarillo | Naranja | Amarillo | Verde |
| **Azul** | Azul | Violeta | Verde | Azul |

Antes del nivel 4 solo existe la primera fila (filtros: sin filtro, rojo, amarillo, azul).

## Reglas de color
| Elemento | Sin filtro | Filtro de su color | Filtro de otro color |
|---|---|---|---|
| Escenario neutro | Gris, sólido | Teñido del filtro, sólido | Teñido del filtro, sólido |
| Objeto de color (puerta, muro, plataforma) | Gris según su luminosidad, sólido | Transparente y atravesable | Sólido; aspecto *a debate del equipo* |
| Objeto oculto (plataforma, llave) | No se ve | Aparece | No se ve |
| Enemigo de color | Gris según su luminosidad | Invisible, pero sigue matando | Visible |

- **Luminosidad en gris:** el amarillo es el gris más claro y el azul el más oscuro.
- **Las mezclas son colores propios:** un objeto violeta solo reacciona al filtro violeta; con rojo o azul se comporta como cualquier otro color.
- **Objeto de otro color con filtro:** *a debate del equipo*. Opciones: "corrompido", negro o en el color de la mezcla. Hay que decidir también qué se ve, por ejemplo, con un objeto azul bajo el filtro violeta.
- **Objetos ocultos sin su filtro:** ¿existen físicamente (se pueden pisar o recoger)? _(pendiente)_
- **Jugador dentro de un objeto que se vuelve sólido:** _(pendiente)_

## Habilidades por color
Cada color tiene su propia habilidad. Está activa mientras su filtro está puesto _(propuesta)_.

| Color | Emoción | Habilidad | Estado |
|---|---|---|---|
| Rojo | Grave | Peso: cae más rápido, rompe suelos agrietados, empuja bloques | En alcance |
| Azul | Acuático | Flotar: gravedad reducida, nada en zonas de agua | En alcance |
| Amarillo | Bestial | Supersalto / salto en pared | En alcance |
| Verde | Terrenal | Trepar por enredaderas | _(fuera de alcance)_ |
| Violeta | Mágico | Atravesar paredes finas (fase corta) | _(fuera de alcance)_ |
| Naranja | Solar | Impulso (dash) horizontal | _(fuera de alcance)_ |

Si las de los secundarios no entran, esos colores solo revelan y abren. ¿Las habilidades son pasivas o se activan con un botón? _(pendiente)_

## Movimiento del jugador
- **Básico:** andar, saltar y acción (interruptores, llaves).
- **Sensación de control** _(propuesta)_: salto de altura variable (soltar antes = saltar menos), *coyote time* (≈0,1 s para saltar justo después de dejar el borde) y *jump buffer* (≈0,1 s antes de tocar el suelo). Ayudan a que el reto sea el puzle y no la precisión.
- **Parámetros** (velocidad, altura de salto, gravedad): se fijan en el blockout (DIS-3).

## Muerte y reinicio
- **Mueren con:** pinchos, caídas y enemigos.
- **Al morir:** efecto de oscurecido del personaje y se reinicia la pantalla. No hay checkpoints: las pantallas son cortas.
- **Reinicio manual:** R / Y en cualquier momento.
