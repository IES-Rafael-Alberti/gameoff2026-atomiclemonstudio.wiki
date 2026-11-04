# Producción

Equipo, calendario, entregables y plan de recorte.

## Equipo
| Persona | Rol |
|---|---|
| Sergio (@sdurutr436) | Productor, programador |
| Antonio (@trueantonio) | Diseñador de niveles, sonido |
| Alejandro (@GunterMagno) | Programador, VFX |
| Joel (@JoelDevHub) | Diseñador principal, programador |
| Lorena (@lorenagl-1402) | Arte, marketing |
| Gloria (@Gloriaa177) | Artista principal |

## Metodología
- **Scrum** con 4 sprints de una semana. El tablero es GitHub Projects, con los campos Role, Priority Level, Sprint y Estimated time.
- **Reunión semanal** de seguimiento: _(pendiente: día y hora)_.
- **Ramas:** `develop` → PR → `main`.
- **Commits:** `feat:`, `fix:`, `chore:`, `merge:`.

## Calendario
| Sprint | Fechas | Objetivo | Entregables |
|---|---|---|---|
| S1 | 4–10 nov | Preproducción y base | GDD de una página y extenso, dirección de arte, blockout, controlador, sistema de color, shader de tinte |
| S2 | 11–17 nov | Mecánicas completas | Segundo disco y mezclas, elementos de puzle, gestor de niveles, viewmaster y HUD, primera pasada de sonido |
| S3 | 18–24 nov | Contenido | Niveles 1–8, arte de entornos y objetos, música, VFX, pistas |
| S4 | 25–30 nov | Pulido y entrega | Pruebas externas, corrección de errores, build web, página de itch.io, envío |

## Hitos
| Hito | Fecha |
|---|---|
| Hito 1: mecánicas completas | 17/11/26 |
| Hito 2: niveles 1–8 completos (congelación de contenido) | 24/11/26 |
| Hito 3: pulido y pruebas externas completos | 29/11/26 |
| Envío a la Game Off (24 h de margen) | 30/11/26 |
| **Fecha límite** | **01/12/26, 22:00** |

## Plan de recorte
Si algo se retrasa, se recorta de abajo arriba:
1. Niveles 9 y 10.
2. Habilidades de los secundarios (verde, violeta, naranja).
3. Modo daltónico con iconos (la paleta se sigue probando con simuladores).
4. Sistema de pistas.
5. Controles táctiles (el juego queda solo para escritorio).
6. Nunca se recorta: los 8 niveles con un disco y con dos, las 3 habilidades primarias y la build web.

_(propuesta de orden: confirmar con el equipo)_

## Riesgos
| Riesgo | Mitigación |
|---|---|
| Alcance demasiado grande | 8 niveles buenos valen más que 15 mediocres; aplicar el plan de recorte |
| Legibilidad del color | Probar con simuladores de daltonismo desde S1 |
| El shader de tinte se complica | Plan B: tintar los sprites directamente (PRG-4) |
| Carga desigual (Antonio: niveles y sonido en S3) | Mover la música (ART-6) a otra persona o al músico externo |
| Rendimiento en móvil | Probar la build web en un móvil de gama media desde S2 |
| Sistemas sin issue (enemigos, música adaptativa, controles táctiles) | Crear sus issues en S1 |
