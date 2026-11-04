# Sonido

Dirección de sonido: música y efectos (ART-3, ART-6 y ART-7).

## Música adaptativa
- **Cada nivel tiene su tema**, de misterio y resolución.
- **El filtro activo añade una capa de acordes** con la emoción de su color. Al girar el disco, entra la capa nueva con un fundido.
- **Mismo tempo y tonalidad** en todas las capas de un nivel, para que encajen en cualquier momento.

| Color | Emoción | Capa _(propuesta de timbres)_ |
|---|---|---|
| Sin filtro | Misterio | Solo el tema del nivel |
| Rojo | Grave | Contrabajo, chelos, modo menor |
| Azul | Tecno / acuático | Sintes con filtro paso-bajo, arpegios, reverb |
| Amarillo | Bestial | Percusión tribal |
| Verde | Terrenal | Marimba, guitarra, flautas de madera |
| Violeta | Mágico | Arpa, campanillas, coros |
| Naranja | Solar | Metales brillantes, modo mayor |

**Referencias:** bandas sonoras de *Hue* (Alkis Livathinos), *Fez* (Disasterpeace) y *Hollow Knight* (Christopher Larkin).
**Músico:** se busca un músico _(pendiente: quién y cómo se le acredita)_.

## Efectos de sonido
| Efecto | Cuándo suena | Issue |
|---|---|---|
| Clic del disco | Cada paso de giro | ART-3 |
| Cambio de filtro | Al terminar el giro | ART-3 |
| Objeto que se vuelve transparente | Puertas, muros y plataformas de su color | ART-3 |
| Objeto oculto que aparece | _(propuesta)_ | _(sin issue)_ |
| Salto y aterrizaje | _(propuesta)_ | _(sin issue)_ |
| Recoger llave o disco | _(propuesta)_ | _(sin issue)_ |
| Muerte | Pinchos, caída, enemigo | _(sin issue)_ |
| Victoria | Llegar a la salida | ART-3 |
| Reinicio | Pulsar R / Y | ART-3 |
| Menús | Navegar y confirmar _(propuesta)_ | _(sin issue)_ |
| Ambiente | Fondo de cada nivel | ART-6 |

## Técnico
- **Capas sincronizadas** con `AudioStreamSynchronized`: todas arrancan a la vez y el filtro solo cambia su volumen.
- **Fundido** al cambiar de filtro: _(propuesta: igual que la animación de giro, ≈0,25 s)_.
- **Volúmenes de música y efectos por separado** en Ajustes. Se equilibran en ART-7.
