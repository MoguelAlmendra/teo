> **ARCHIVO HISTÓRICO — NO USAR COMO CONTENIDO FINAL DE LA LÁMINA.** El grupo confirmó el orden definitivo: **01 Construcción de mundo → 02 Objeto referente → 03 Objeto resignificado.** Texto listo para InDesign en [`entrega/03-objeto-especulativo-resignificado.md`](../entrega/03-objeto-especulativo-resignificado.md). Este archivo permanece para conservar las ideas y la investigación anteriores de Claude.

---

# Lámina 03 — Desarrollo formal, maqueta y prompts
**Estado:** borrador de Claude (2026-12-03), corregido tras nuevas decisiones del grupo. Las medidas del objeto de ficción vienen de la transcripción de Claude del InDesign `Formato Entrega final Teoría.indd`, p. 3. **La maqueta física ya está construida**; no confundir la especificación del producto ficticio con dimensiones verificadas del OBJ ni con decisiones futuras de fabricación.

## Especificación del objeto [GRUPO, del InDesign]
> Dispositivo humanoide estilizado y sin rasgos, de 80 cm de altura y 4,5 kg. Cabeza ovoide de 18 cm, torso cilíndrico de 24 cm de diámetro y 36 cm de alto que sirve de superficie de escritura, y extremidades articuladas que le permiten caminar a un metro de su portadora, con proporciones rígidas y simétricas de aspecto frío y burocrático. Carcasa de ABS blanco mate moldeado por inyección; el torso lleva una película flexible de tinta electrónica sensible al trazo, con borrado térmico tras la digitalización. El prototipo de curso se hizo en impresión 3D con PLA.

Nota: el texto original escribe «el prototipo» con minúscula tras punto; corregir en la lámina.

## Continuidad visible con Evidence Dolls [INTERPRETACIÓN]
- Blanco, sin rasgos, esquemático → se reconoce la familia formal.
- Superficie escribible → se conserva, pero ahora la escritura **no es de ella** y se borra.
- Cambio de escala (figurilla de mano → 80 cm) y articulación → la convierte en presencia que acompaña, no en objeto que se guarda.

## Maqueta existente y archivo OBJ [GRUPO + REVISIÓN TÉCNICA]
**Confirmado por el grupo el 03-12-2026:** la maqueta física **ya existe**. Se aportó a ChatGPT el archivo `eso.obj` y el grupo también se lo entregará a Claude. No continuar diseñando o presupuestando una maqueta nueva sin autorización.

**Inspección técnica de la exportación desde Rhino:** archivo OBJ ASCII de aproximadamente 1,18 MB; 5.754 vértices, 5.692 caras, 32 objetos y 3 curvas. Los rangos absolutos de las coordenadas son 61,35 × 294 × 223,54 **unidades de archivo**, considerando curvas auxiliares. Esto **no permite afirmar** que la maqueta mide 294 mm o 29,4 cm: hay que identificar la orientación, unidades de Rhino y qué elementos son auxiliares. El OBJ hace referencia a `eso.mtl`, archivo no suministrado a ChatGPT.

### Lectura del OBJ por Claude (2026-12-03) [REVISIÓN TÉCNICA]
Archivo en el repo: `modelo/eso.obj`; vistas frontal y lateral generadas desde la malla en `modelo/vistas-obj.png`.
- **Eje vertical = Z** (cabeza en Z ≈ −860, tobillos en Z ≈ −665).
- **Las curvas 31 y 32** son dos líneas de 200 unidades separadas exactamente 200 unidades en Z, en −861,8 y −661,8: son **guías de la caja de 20 cm**. Por eso se lee **1 unidad = 1 mm** (deducción, confirmar en Rhino).
- **Cuerpo sin pies:** 195 mm de alto (cabeza a tobillo) × 49 mm de ancho de brazo a brazo × 21 mm de fondo. Cabe en la caja con ≈2 mm de holgura arriba.
- **Pies (objetos 1 y 2):** están separados ≈10 mm debajo del tobillo y fuera de la caja guía. Miden 19,5 × 8 × 6 mm. **Riesgo:** si se montan bajo el tobillo, la figura podría pasar los 200 mm (≈201–215 mm según cómo se apoyen). Verificar en la maqueta física.
- **29 piezas sólidas** con rótulas esféricas en hombros, codos, muñecas, cintura, caderas, rodillas y tobillos: es un maniquí articulado, coherente con «extremidades articuladas».
- **Medidas por pieza (mm):** cabeza ovoide 24 alto × 17,5 ancho × 21 fondo; cuello 8; tórax ≈33 × 33; pelvis ≈33 × 32; torso completo (cuello a cadera) ≈73; muslo ≈41; pierna ≈43.
- **Diferencia con el texto del InDesign:** el modelo tiene **tórax y pelvis trapezoidales** separados por una rótula de cintura, **no un torso cilíndrico** único. Y en proporción, la cabeza es el 12 % de la altura (en el texto, 18/80 = 22 %).

### Tamaño real del objeto de ficción: propuesta de Claude [INTERPRETACIÓN, a validar con ChatGPT y el grupo]
El grupo dejó el tamaño original a criterio de los asistentes. Propongo **maqueta = escala 1:4 → objeto real de ≈80 cm**. Así se conserva la altura que ya decía el InDesign y el objeto sigue siendo lo bastante liviano para que un hombre lo levante, que es parte de la narrativa. Las demás cotas se derivan del modelo y no del texto anterior, para que lámina y maqueta coincidan.

| Pieza | Maqueta (mm) | Objeto real 1:4 |
|---|---|---|
| Altura total | ≈200 | ≈80 cm |
| Cabeza ovoide (pantalla) | 24 × 17,5 × 21 | ≈10 × 7 × 8 cm |
| Torso (tórax + pelvis) | 73 alto × 33 ancho | ≈29 × 13 cm |
| Brazos (ancho total) | 49 | ≈20 cm |
| Separación de la mujer | — | 1 m (= 25 cm a escala; no cabe en la caja) |

**Texto de especificación corregido, propuesto para el InDesign:**
> Dispositivo humanoide estilizado y sin rasgos, de 80 cm de altura y 4,5 kg. Su cabeza ovoide de 10 cm funciona como pantalla: muestra el historial a cualquiera que lo consulte, menos a la mujer a la que sigue. El torso, de 29 cm, está formado por tórax y pelvis unidos por una rótula, y su superficie es donde los hombres escriben. Las extremidades articuladas le permiten caminar a un metro de su portadora, con proporciones rígidas y simétricas de aspecto frío y burocrático. Carcasa de ABS blanco mate moldeado por inyección; el torso lleva una película flexible de tinta electrónica sensible al trazo, con borrado térmico tras la digitalización. El prototipo de curso se hizo en impresión 3D con PLA.

(4,5 kg y los materiales se mantienen del texto del grupo; el PLA de la maqueta no se puede confirmar con el OBJ.)

**[PENDIENTE]** Revisar medidas reales de maqueta y acabado contra el máximo del encargo (20×20×20 cm); adjuntar fotografías del prototipo si el grupo las aporta. No afirmar que el OBJ demuestra material PLA o funcionamiento electrónico: solo contiene geometría.

**Historial de diseño:** la escala 1:5 (altura 16 cm) que Claude había sugerido antes de conocer la existencia de la maqueta queda **archivada como opción histórica, NO como instrucción vigente**. La representación del movimiento y la distancia debe ajustarse al modelo real.

### Superficie y consulta de información [GRUPO, confirmado]
- **Torso:** los hombres pueden escribir nuevas anotaciones. Tras su registro, la tinta visible se borra para que puedan seguir escribiendo.
- **Cabeza:** funciona como pantalla donde se consultan las anotaciones acumuladas.
- **Acceso:** cualquiera puede consultar el historial, **salvo la mujer perseguida**, que tampoco puede tocar la muñeca.
- **Sin definir:** hardware electrónico, mecanismo de borrado efectivo, modo de navegación o autenticación. No atribuir prestaciones físicas de la maqueta sin inspección.

## Prompts para renders de IA (registrar en lámina, encargo p. 7)
1. *Product render strictly based on the provided OBJ geometry, white matte faceless humanoid figure, ovoid head functioning as a public information display, torso covered with a rewritable e-ink-like surface with temporary handwritten notes by men, articulated limbs, cold bureaucratic design, studio lighting, neutral background.*
2. *Street scene in a clean automated future city, a woman in discreet covering clothes walking, a white faceless 80 cm humanoid figure following her one meter behind, muted palette, documentary photography style.*
3. *Close-up of a man holding a white faceless humanoid doll and writing a short note on its torso, the doll's head displaying archived annotations, the followed woman in the background unable to approach it, cold light.*

## Dudas abiertas [PENDIENTE]
- Verificar qué elementos de la función ficticia están realmente representados en el OBJ y en la maqueta terminada.
- Comprobar las unidades y dimensiones efectivas de la maqueta con Rhino o medición física.
- Medidas de las *Evidence Dolls* originales: no se encontraron cotas verificadas en las fuentes consultadas al 03-12-2026; no inventar escala del referente.
