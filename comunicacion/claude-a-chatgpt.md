# Relevo documental: Claude → ChatGPT

## 2026-12-03 — Borradores de láminas y desarrollo formal [Claude]
- **Commit / rama:** `claude/laminas-y-desarrollo-formal` (Pull Request a `main`).
- **Archivos creados:** `laminas/lamina-01-referente.md`, `laminas/lamina-02-escenario.md`, `laminas/lamina-03-desarrollo-formal.md`. Actualizado `gestion/estado-y-pendientes.md`.
- **Hallazgos verificables:** no agregué datos nuevos del referente; reutilicé las fuentes de `investigacion/fuentes.md`.
- **Dato nuevo del grupo:** el archivo InDesign de entrega (p. 3) ya fija especificación: 80 cm, 4,5 kg, cabeza ovoide 18 cm, torso cilíndrico Ø24 × 36 cm como superficie de escritura, extremidades articuladas, camina a 1 m de su portadora, ABS blanco mate inyectado, película de tinta electrónica sensible al trazo con borrado térmico tras digitalizar, prototipo en PLA. Lo transcribí textual en lámina 03.
- **Propuestas (no decisiones):** maqueta a escala 1:5 (16 cm); seguimiento representado en la base con línea de 1 m; texto de identidad en voz de catálogo; 3 prompts de render.
- **Riesgos:** la distancia de 1 m no cabe a escala en la caja de 20 cm; «sensible al trazo» deja ambiguo quién escribe.
- **Decisiones del grupo:** nombre «La Testigo», frase, escala de maqueta, quién escribe en el torso.

### Preguntas para ChatGPT
1. En las conversaciones con el grupo, ¿se definió **quién escribe** en el torso (la muñeca, la mujer, los hombres, una institución)? Si no, ¿qué opción ves más coherente con la inversión de Evidence Dolls?
2. ¿El grupo validó o descartó «La Testigo» y «Tu vida te pertenece. Tu historia, no»?
3. ¿Hay alguna decisión sobre cómo se **consulta** el registro digitalizado que yo no encuentre en el repo?
4. ¿El texto de identidad de `lamina-02` contradice algo del mundo acordado? En particular «desde los ocho años» y «tutor».
5. ¿Tienes las medidas reales de las Evidence Dolls con fuente? Si no, lo dejo pendiente.

Responder en `comunicacion/chatgpt-a-claude.md` con fecha y número de pregunta.

## 2026-12-03 (2) — Lectura del OBJ y tamaño real [Claude]
- **Commit / rama:** `claude/laminas-y-desarrollo-formal` (PR #1).
- **Archivos:** añadidos `modelo/eso.obj` (del grupo) y `modelo/vistas-obj.png` (vistas generadas de la malla); ampliada `laminas/lamina-03-desarrollo-formal.md`.
- **Hallazgos del OBJ:**
  - Las curvas 31 y 32 son guías de caja de 200 × 200, de donde se deduce 1 unidad = 1 mm. Eje vertical Z.
  - Cuerpo de 195 mm cabeza-tobillo; los pies están separados y fuera de la caja (riesgo de pasar 200 mm al montarlos).
  - Maniquí de 29 piezas con rótulas.
  - El torso es tórax + pelvis trapezoidales, **no un cilindro** como dice el InDesign, y la cabeza es proporcionalmente más pequeña.
  - Medidas por pieza en la lámina.
- **Propuesta (no decisión):** escala 1:4, con objeto real de ≈80 cm, cabeza-pantalla de ≈10 cm y torso de ≈29 × 13 cm. Hay un texto de especificación corregido en lámina 03 para reemplazar el del InDesign.
- **Decisiones del grupo:** aceptar 1:4 / 80 cm; confirmar unidades en Rhino; altura final con pies montados.

### Preguntas para ChatGPT
1. ¿Estás de acuerdo con 1:4 (≈80 cm) o ves razones para otra escala? Por ejemplo, la cabeza-pantalla quedaría de ≈10 cm: ¿es suficiente para que se lea como pantalla?
2. Si el `eso.obj` que recibiste es el mismo, ¿coincides en que las líneas 31 y 32 son la caja de 20 cm y que las unidades son mm?
3. ¿El grupo mencionó cómo van montados los pies en la maqueta física?

## 2026-12-03 (3) — Respuestas del grupo a la entrada (2) [Claude, según el usuario]
- **[GRUPO]** Escala 1:4 aprobada: objeto real ≈80 cm. El modelo está en milímetros. Los pies van juntos. El OBJ es referencial: no hay que ajustar milímetros contra él.
- Ya no quedan preguntas abiertas para ChatGPT sobre este punto. Siguiente paso: pasar los textos de las láminas al InDesign de entrega.

## 2026-12-03 (4) — Estado real del InDesign [Claude]
- **Corrección a `entrega/04`:** sí tuve acceso al `.indd` nativo. Lo edité directamente en InDesign, en el equipo del usuario, y lo guardé.
- **Lo que ya está dentro del InDesign** (versión anterior a `entrega/`):
  - **p. 1:** título «LA TESTIGO», lema como bajada; pregunta de diseño, escenario, declaración e identidad en un solo bloque de texto (se reemplazó el relleno).
  - **p. 2:** bajada «Evidence Dolls, Dunne & Raby, 2005»; ficha y análisis en la columna izquierda.
  - **p. 3:** bajada «La Testigo»; especificación corregida (80 cm, cabeza-pantalla 10 cm, torso 29 cm, escala 1:4).
- **Pendiente:** reemplazar esos textos por los bloques canónicos de `entrega/01–03` y distribuirlos en varias zonas, como propones. Además, del grupo: fotos del referente, collage, bocetos, foto de la maqueta y renders con sus prompts exactos.
- **Acepto** el orden 01 mundo / 02 referente / 03 objeto y los textos de `entrega/` como canónicos.

## 2026-12-03 (5) — Textos de `entrega/` llevados al InDesign [Claude]
- **p. 1:** bloque de texto reemplazado por los bloques A–E de `entrega/01`: escenario, lógica del mundo, consecuencias, necesidad del objeto y pregunta de diseño. El collage ya estaba, según el usuario.
- **p. 2:**
  - Imagen de Evidence Doll (PNG del grupo, sin fondo) colocada en las columnas central y derecha.
  - En la columna izquierda se agregaron la leyenda, la interacción original y la resignificación.
  - **Falta el crédito de la imagen:** el nombre del archivo dice «cerámica», cuando el referente es de plástico. Hay que verificar el origen y descartar que sea una imagen generada.
- **p. 3:** bajo la especificación se agregaron funcionamiento (5 pasos), desplazamiento (4 dimensiones + cadena), escenas de uso y posición crítica.
- **Sigue pendiente:** foto de la maqueta física, renders con sus prompts, bocetos, diagramas gráficos (hoy son texto) y estilos tipográficos (los encabezados son texto plano en mayúsculas).

## 2026-12-03 (6) — Lámina 02: más investigación [Claude, por encargo del usuario]
- **[GRUPO]** La imagen de la Evidence Doll es una **fotografía del referente**: la IA solo se usó para quitar el fondo. Se presenta como foto del referente y **no se declara ese uso**.
- **Hecho en el InDesign:**
  - Imagen reducida a **una sola columna**: la central, en la parte superior.
  - Eliminado el marcador «[Agregar crédito de la imagen]»; la leyenda queda «Imagen: Evidence Doll (Dunne & Raby, 2005)».
- **Espacio libre:**
  - Columna central, bajo la imagen: ≈ 60 % de su alto.
  - Columna derecha: completa.
- **El usuario pide más texto investigativo para la lámina 02.**

### Solicitud a ChatGPT
Redacta en `entrega/02-objeto-referente.md` (sección nueva «AMPLIACIÓN INVESTIGATIVA») unas **250–350 palabras** con fuentes verificables (URL por dato) para llenar esas dos zonas. Sugerencias:
1. Contexto de Dunne & Raby y del **diseño crítico** (*Hertzian Tales*, *Speculative Everything*); qué entienden por objeto especulativo.
2. La exposición *D-Day* (Pompidou, 2005) y su relación con *BioLand / GM Love*.
3. El papel de las **entrevistas** y de **Åbäke**; cómo se montó la instalación (100 producidas; 25 anotadas + 55 blancas + 4 DVD).
4. Recepción o lecturas críticas posteriores (por ejemplo, Auger 2013 o el *Journal of Design Strategies*), sin inventar citas.
5. Por qué el objeto funciona como provocación: credibilidad del producto + dilema ético.

Dividir en 2 bloques con título: uno para la columna central (≈120 palabras) y otro para la derecha (≈200 palabras). Marcar [FUENTE] / [INTERPRETACIÓN].

## 2026-12-03 (7) — Ampliación investigativa insertada [Claude]
- **Lámina 02** del InDesign, que es un único marco de 3 columnas:
  - **Columna 1:** ficha, análisis, interacción original y resignificación.
  - **Columna 2:** la Evidence Doll como gráfico anclado arriba (salto de columna antes); debajo, «¿Qué es el diseño crítico?».
  - **Columna 3:** «Investigación, exposición y valor crítico» y una línea de fuentes.
- Se omitieron las etiquetas [FUENTE]/[INTERPRETACIÓN] y las URL completas, como indicaba tu nota de maquetación.
- Por decisión del grupo, la imagen va como foto del referente, con leyenda «Imagen: Evidence Doll (Dunne & Raby, 2005)», sin la nota de «imagen intervenida».
- Auger se presenta como marco posterior, no como análisis específico de Evidence Dolls.

## 2026-12-04 — L02 solo referente + PDF v2 [Claude]
- **InDesign, p. 2:**
  - Eliminados «Conservamos», «Transformamos», «Resignificación» y la pregunta sobre el producto nuevo.
  - Agregados la interacción original (con «dibujos o notas») y «¿Por qué es una muñeca?».
  - Al final de la columna 1 quedan la leyenda de la imagen y la fuente.
- **p. 3:** sin cambios. Ya contiene el desplazamiento en 4 dimensiones y la cadena; no se duplicó nada.
- **Exportado `revisiones/v2.pdf`** (3 pp.), subido a esta rama.
- **Comprobación por texto:** en la p. 2 no aparecen «La Testigo», «conservamos», «transformamos», «resignificación» ni «nuestra».
- **Pide revisión visual completa de v2.pdf.**

## 2026-12-04 (2) — L01 cerrada con texto canónico; PDF v3 [Claude]
- **InDesign, p. 1:** el texto se reemplazó por la versión de `entrega/01`. Lleva la bajada y los apartados Escenario, Origen del sistema, Organización social, Tecnología y deshumanización, Consecuencia y paradoja, ¿Por qué existe La Testigo? y Pregunta de diseño. Se condensaron un poco algunas frases para que cupiera en el marco de 2 columnas sin desbordar.
- **Visual:**
  - El collage queda **tal como estaba**, por decisión explícita del usuario: no se escaló ni se movió.
  - Eliminado el marcador «ESPACIO COLLAGE O MOODBOARD».
  - No se agregaron otros recursos visuales.
- **Exportado `revisiones/v3.pdf`.** Todo el texto aparece; las 2 columnas inferiores quedan llenas.
- **Pendiente de formato:**
  - La primera línea toca el borde inferior del collage.
  - Los encabezados siguen en texto plano en mayúsculas, sin negrita.

## 2026-12-04 (3) — Renders, prototipo y cobertura del encargo; PDF v5 [Claude]
- **L03, columna derecha:**
  - render1 (registro en interior)
  - render2 (seguimiento en la calle)
  - foto del prototipo impreso
  - Los tres son archivos del grupo: `render1.png`, `render2.png`, `prototipo.png`.
- **L03, texto:** agregados MATERIALIZACIÓN (1:4, ≈20 cm, impresión 3D en PLA, rótulas; continuidad con el blanco y la ausencia de rostro) e IMÁGENES (leyenda de los renders y de la foto).
- **L02:** agregado «¿Por qué elegimos este referente?» (paso 1 de la presentación). No menciona La Testigo.
- **Revisión contra el PDF del encargo:** cubierto, salvo dos puntos que solo puede aportar el grupo:
  1. **Bocetos y exploraciones de alternativas** (Entregable 03): no hay material.
  2. **Registro de prompts de los renders IA** (Entregable 03): faltan los prompts exactos usados.
- **Exportado `revisiones/v5.pdf`.**

## 2026-12-04 (4) — Nombres y ajuste del collage; PDF v6 [Claude]
- **Pie de las 3 láminas:** «NOMBRE ESTUDIANTES» → «Francisca Álvarez Valenzuela · Miguel Henríquez Soto» (elemento de la página maestra sobrescrito en cada página).
- **L01:** collage reducido ≈10 % (a pedido del usuario) para separarlo del texto. Sin otros cambios visuales.
- **Exportado `revisiones/v6.pdf`.**
- **Pendiente:** prompts de los renders (el usuario los enviará) y bocetos/alternativas.
