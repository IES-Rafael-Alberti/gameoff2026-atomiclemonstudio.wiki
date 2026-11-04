# Sound

Sound direction: music and effects (ART-3, ART-6 and ART-7).

## Adaptive music
- **Each level has its own theme**, built on mystery and resolution.
- **The active filter adds a layer of chords** carrying its color's feeling. When the disc turns, the new layer fades in.
- **Same tempo and key** for every layer in a level, so they fit together at any moment.

| Color | Feeling | Layer _(timbre proposal)_ |
|---|---|---|
| No filter | Mystery | Level theme only |
| Red | Deep | Double bass, cellos, minor mode |
| Blue | Techno / aquatic | Low-pass filtered synths, arpeggios, reverb |
| Yellow | Wild | Tribal percussion |
| Green | Earthy | Marimba, guitar, wooden flutes |
| Violet | Magical | Harp, chimes, choir |
| Orange | Solar | Bright brass, major mode |

**References:** the soundtracks of *Hue* (Alkis Livathinos), *Fez* (Disasterpeace) and *Hollow Knight* (Christopher Larkin).
**Composer:** looking for a musician _(pending: who, and how they are credited)_.

## Sound effects
| Effect | When it plays | Issue |
|---|---|---|
| Disc click | Each rotation step | ART-3 |
| Filter change | When the rotation ends | ART-3 |
| Object turns transparent | Doors, walls and platforms of its color | ART-3 |
| Hidden object appears | _(proposal)_ | _(no issue)_ |
| Jump and landing | _(proposal)_ | _(no issue)_ |
| Pick up key or disc | _(proposal)_ | _(no issue)_ |
| Death | Spikes, fall, enemy | _(no issue)_ |
| Victory | Reaching the exit | ART-3 |
| Restart | Pressing R / Y | ART-3 |
| Menus | Navigate and confirm _(proposal)_ | _(no issue)_ |
| Ambience | Background of each level | ART-6 |

## Technical
- **Synchronized layers** with `AudioStreamSynchronized`: all of them start together and the filter only changes their volume.
- **Fade** on filter change: _(proposal: same as the rotation animation, ≈0.25 s)_.
- **Separate music and SFX volumes** in Settings. Balanced in ART-7.
