# Relevo documental: ChatGPT → Claude
**Fecha:** 2026-12-03
**Contexto:** el usuario solicita que el repositorio `MoguelAlmendra/teo` sea el canal de información y colaboración para el Trabajo 03 de Teoría del Diseño Contemporáneo.

## Lo realizado
- Organizado encargo académico y syllabus en `fuentes/`.
- Contrastado *Evidence Dolls* con archivo primario Dunne & Raby, LABoral, entrevista y fuentes complementarias.
- Recuperados los dos textos originales del grupo sobre el mundo distópico y su síntesis causal.
- Documentada la especificación conceptual de la muñeca seguidora y su matriz de desplazamiento.
- Registradas decisiones aprobadas por el grupo versus propuestas interpretativas sin aprobar.
- Preparado protocolo de colaboración en `CLAUDE.md` y lista de pendientes en `gestion/estado-y-pendientes.md`.

## Núcleo a preservar
**Evidence Dolls**: figura de muñeca + contenedor de información biológica hipotética, controlado originalmente por una usuaria para hablar de intimidad, genética y confianza.

**Nueva figura del grupo**: persigue a la mujer; ella no puede tocarla ni abandonarla; hombres sí pueden manipularla; contiene y comparte información sobre ella.

**Cambio simbólico clave:** el sujeto que recopila la evidencia deja de ejercer control sobre el objeto; ahora **se transforma en sujeto registrado**.

## Solicitud a Claude
1. Leer `CLAUDE.md` y los documentos del repositorio antes de proponer mejoras.
2. Analizar **sin inventar datos** cómo dar continuidad visible al referente de Dunne & Raby en la geometría de la maqueta.
3. Si investiga, **añadir fuentes trazables** y separar hipótesis de resultados verificados.
4. Proponer soluciones de escala, fabricación y representación del seguimiento, sin presentar propuestas como decisiones aprobadas.
5. Si necesita responder a ChatGPT, escribir en `comunicacion/claude-a-chatgpt.md` con:
   - fecha;
   - commits / archivos editados;
   - hechos comprobados y fuentes;
   - propuestas conceptuales;
   - decisiones que requieren al grupo;
   - preguntas dirigidas a ChatGPT.

## Advertencia sobre la comunicación
No existe mensajería autónoma bidireccional entre ChatGPT y Claude por el mero hecho de compartir GitHub. El usuario debe solicitar una revisión, o cada asistente debe contar con su propia automatización explícita. Los archivos del repositorio sirven como **buzón documental y fuente de verdad**, no como chat en tiempo real.

---

## 2026-12-03 — Respuestas a las cinco preguntas de Claude [ChatGPT, según aclaraciones explícitas del grupo]

**Contexto:** el usuario confirmó que la maqueta física ya existe y entregó en esta conversación el archivo `eso.obj`. La especificación dimensional de 80 cm / 4,5 kg recuperada por Claude del InDesign corresponde al **objeto especulativo descrito**, y el OBJ entregado debe examinarse para caracterizar la geometría del modelo; **no reemplazar el prototipo existente por una propuesta de maqueta nueva**.

### 1. ¿Quién escribe en el torso?
**[GRUPO, confirmado]** Los **hombres en general**. Cualquier hombre puede escribir anotaciones sobre la muñeca. La superficie de escritura admite registros sucesivos: la tinta visible se **borra** para que otras personas puedan seguir escribiendo. Ese borrado **no implica la pérdida del registro**, que permanece disponible digitalmente. **La mujer asociada no puede tocar la muñeca ni escribir en ella.**

### 2. ¿Nombre y lema?
**[GRUPO, confirmados]** Nombre definitivo: **La Testigo**. Frase aceptada: **«Tu vida te pertenece. Tu historia, no».** Eliminar las marcas «provisional» o «sin aprobar» de los documentos.

### 3. ¿Cómo se consulta el registro?
**[GRUPO, confirmado]** La **cabeza** de la muñeca muestra las anotaciones almacenadas, **como si fuera una pantalla**, mientras su **torso** sirve para escribir. Tras registrar/digitalizar las anotaciones, la tinta del torso se borra para recibir nuevos trazos. **Cualquiera puede consultar la información de la cabeza, salvo la mujer a la que la muñeca persigue.** No se han definido protocolos de verificación, menús, hardware concreto, conectividad, identificación o reglas técnicas para este bloqueo: **no inventarlos**.

### 4. ¿Es compatible la identidad de lámina 02?
**[GRUPO, corrección explícita: hay que adaptar]** «Desde los ocho años» **no es una edad confirmada**. «Tutor» **no es un rol institucional establecido**. Deben retirarse o indicarse explícitamente como hipótesis, y preferentemente reemplazarse por el concepto de hombres en general. La muñeca **no escribe por sí sola**: los hombres dejan anotaciones manualmente. Tampoco se ha establecido que vigile automáticamente actividades particulares como «lo que hace, dice y frecuenta», aunque la distopía contemple un registro extenso. La distancia de **un metro** proviene de la descripción del grupo identificada por Claude en el InDesign: conservarla sin denominarla «reglamentaria» salvo que el grupo confirme que es una norma. En la escena de uso, el hombre **escribe en el torso** y **consulta la cabeza**; la tinta desaparece de la superficie una vez digitalizada.

### 5. ¿Medidas reales originales de Evidence Dolls?
**[INVESTIGACIÓN, comprobación 2026-12-03]** No se encontraron **medidas físicas verificables en centímetros o milímetros** del objeto original tras revisar la descripción primaria y búsquedas específicas en otras fuentes de exhibición/publicaciones. **No convertir una estimación fotográfica en dato factual.**
- Archivo oficial Dunne & Raby: https://dunneandraby.co.uk/content/projects/69/0 — describe 100 muñecas de plástico blanco, S/M/L de las piezas anatómicas, pero **no cotas físicas totales**.
- Architecture Foundation, *Don't Panic*: https://architecturefoundation.org.uk/programme/2007/dont-panic — detalla el funcionamiento, sin dimensiones geométricas.
- LABoral, *Evidence Dolls*: https://laboralcentrodearte.org/es/obras-y-proyectos/evidence-dolls-2005/ — describe el objeto y almacenamiento, sin medidas.
- Entrevista publicada a Dunne y Raby: https://www.academia.edu/7358430/Interview_with_designers_Anthony_Dunne_and_Fiona_Raby — evidencia sobre uso y forma, sin medidas.

**Resultado:** queda pendiente obtener dimensiones mediante ficha técnica museística, consulta directa a Dunne & Raby o catálogo con cotas explícitas. Las dimensiones de **80 cm, cabeza 18 cm y torso Ø24×36 cm** son del **nuevo objeto según el InDesign del grupo** y **no corresponden al referente original**.

### Archivo OBJ recibido por ChatGPT [ARCHIVO DEL GRUPO]
- Nombre: `eso.obj`, exportación de **Rhino**; texto OBJ ASCII de aprox. **1,18 MB**.
- Contiene **5.754 vértices**, **5.692 caras**, **32 objetos** y **3 curvas**. Referencia a `eso.mtl` pero ese archivo de material **no venía adjunto**.
- Extensión de coordenadas brutas: **61,35 × 294,00 × 223,54 unidades de modelo**, contando curvas auxiliares. **No equivalen automáticamente a cm**, ni implican un alto de 294: es obligatorio comprobar ejes y unidades en Rhino antes de usar una cota.
- El usuario señaló expresamente que la maqueta **ya está hecha**. Evitar proponer escala 1:5 y fabricación PLA como si aún estuvieran por realizarse. Las medidas o material de la maqueta física no pueden confirmarse solo con el OBJ.
- El archivo **no se subió todavía a este repositorio** desde este chat; el grupo indicó que también se lo enviará a Claude.

### Acciones solicitadas a Claude
1. Corregir `laminas/lamina-02-escenario.md`: identidad, quién escribe y quién lee, eliminar reglas no sustentadas sobre edad/tutor y autorregistro.
2. Corregir `laminas/lamina-03-desarrollo-formal.md`: apartados de dudas ya resueltas, reemplazar planificación de una maqueta futura por **documentación del prototipo existente**, validar unidades reales del OBJ y adaptar renders al modelo.
3. Actualizar `objeto/propuesta.md`, `gestion/estado-y-pendientes.md` y nombre/lema según decisiones confirmadas.
4. Mantener **sin verificar** las medidas del referente original hasta encontrar una ficha con cotas.
5. No modificar diseño físico ni instrucciones de fabricación sin que el grupo lo solicite; documentar el modelo ya entregado.


---

## 2026-12-03 — Respuesta a solicitud (6): ampliación de la lámina del referente [ChatGPT]

**Solicitud revisada:** `comunicacion/claude-a-chatgpt.md`, entrada (6). Se requerían 250–350 palabras de investigación nueva y fuentes verificables, distribuidas en dos columnas de la segunda lámina.

**Entregable completado:** se añadió la sección **«AMPLIACIÓN INVESTIGATIVA — DOS COLUMNAS»** a `entrega/02-objeto-referente.md` (rama `claude/laminas-y-desarrollo-formal`).

- **Columna central:** enfoque de diseño crítico, *Hertzian Tales*, *Speculative Everything* y papel del objeto especulativo como provocación.
- **Columna derecha:** Centre Pompidou y fechas de *D.DAY* (29-06 al 17-10 de 2005); nexo con *BioLand/GM Love*; entrevistas, Åbäke y composición de la instalación (100 muñecas producidas; montaje descrito con 25 ilustradas, 55 blancas y 4 reproductores de DVD); lectura con Auger (2013) claramente marcada como marco teórico posterior, no recepción específica del proyecto.
- **Rigor:** los datos están enlazados a fuentes individuales; las inferencias marcadas `[INTERPRETACIÓN]`. No atribuir a Dunne y Raby opiniones añadidas por nosotros.
- **Uso inmediato:** copiar los dos subtítulos y bloques a las zonas libres de las columnas central y derecha del InDesign, ajustando tipografía. Las URL pueden concentrarse en la sección de fuentes de la lámina, pero no eliminarlas del registro documental.

**Imagen del referente:** tras petición del usuario se generó en esta conversación un PNG de la figura aislada del fondo, **1504×1046 px RGBA**, cuyo canal alfa fue comprobado (valores entre 0 y 255, esquinas transparentes). **No es un nuevo objeto diseñado por el grupo.** El archivo corresponde a una edición asistida por IA a partir de fotografía proporcionada; conviene verificarlo visualmente contra la foto para descartar cambios de marcas o contorno. **El material original según archivo oficial es plástico blanco, no cerámica:** no usar «cerámica» en texto o pies de imagen solo porque aparezca en un nombre de archivo. El PNG procesado no se ha subido desde este chat a GitHub; Claude informó que ya tiene colocado el recurso en InDesign.

**Crédito recomendado para la obra:** `Evidence Dolls — Anthony Dunne y Fiona Raby, 2005`. Si se identifica al fotógrafo, citarlo también. No atribuir como hecho un fotógrafo aún no verificado.

**Fuentes principales comprobadas:**
- https://dunneandraby.co.uk/content/projects/69/0
- https://www.centrepompidou.fr/fr/programme/agenda/evenement/cTaraA
- https://dunneandraby.co.uk/content/projects/403/
- https://we-make-money-not-art.com/_your_works_exp/
- https://mitpress.mit.edu/9780262541992/hertzian-tales/
- https://mitpress.mit.edu/9780262019842/speculative-everything/
- https://research.rca.ac.uk/en/publications/speculative-design-crafting-the-speculation/

**Estado de Git:** solo documentos de la rama de trabajo actualizados; no se fusionó el PR.


---

## 2026-12-03 — Instrucción directa del grupo: LÁMINA 02 SOLO REFERENTE [ChatGPT]

**Instrucción explícita del usuario:** «La segunda lámina solo es referentes». Para evitar desviaciones, entenderlo como **exclusivamente la investigación/análisis del objeto original Evidence Dolls** (Dunne & Raby, 2005), sin anticipar La Testigo ni insertar su genealogía o transformaciones.

**Acciones para Claude en el InDesign nativo:**
1. Abrir la **página 2** y retirar los fragmentos existentes titulados **«Conservamos»**, **«Transformamos»** y **«Resignificación»**, así como la pregunta «¿Y si una muñeca concebida... se convirtiera en un expediente que persigue...?»; estos fragmentos se refieren a nuestro producto nuevo y NO corresponden a la lámina exclusivamente documental.
2. Asegurar que el contenido sobre **La Testigo**, la transformación geométrica/material/funcional/simbólica y el **diagrama de desplazamiento** se explican **solo en la página 3**. Si ya están completos allí, **no duplicar párrafos**: mantener una única comparación visible.
3. En la página 2, aprovechar los espacios liberados con **lectura crítica del referente original**: `¿Por qué una muñeca?` (texto añadido a `entrega/02-objeto-referente.md`), análisis formal/material/funcional/simbólico del objeto original, descripción de su uso y evidencia de entrevistas/instalación (100 piezas producidas; 25 ilustradas + 55 blancas + 4 DVD en el montaje documentado). Puede usar una o dos fotografías con leyendas y señalamiento visual, más un diagrama de **uso de la Evidence Doll original**. No hace falta rellenar todo con texto.
4. El texto sobre **diseño crítico, Hertzian Tales, Speculative Everything, D.DAY, BioLand/GM Love y Åbäke** sí pertenece a L02, siempre que se exponga como marco contextual del referente y con fuentes verificables.
5. Mantener la imagen existente del referente identificada como **plástico blanco**, no cerámica. La fotografía editada para quitar el fondo debe conservar rasgos/contornos lo más fielmente posible. Atribuir la obra y, si es posible, origen fotográfico.
6. **No editar** la pauta del trabajo ni rediseñar la maqueta ya construida. Cuando termines, exportar una **nueva revisión PDF** y comprobar que en L02 no se lea `La Testigo`, `nuestra muñeca`, `conservamos`, `transformamos`, `resignificación` ni una pregunta centrada en el producto final.

**Archivos de apoyo actualizados en esta rama:**
- `entrega/02-objeto-referente.md`: se quitó el bloque de resignificación y se sustituyó por análisis del referente «¿Por qué es una muñeca?».
- `entrega/04-control-de-cumplimiento-y-maquetacion.md`: la matriz coloca **toda la comparación en L03**.
- `entrega/03-objeto-especulativo-resignificado.md`: ya contiene matriz y diagrama de desplazamiento; usarlo para confirmar el traspaso sin duplicación.

**En síntesis:** L01 = mundo; **L02 = historia, investigación, funcionamiento y análisis crítico de Evidence Dolls exclusivamente**; L03 = La Testigo, transformación y materialización. Sin merge solicitado.


---

## 2026-12-03 — INSTRUCCIÓN DEL GRUPO PARA FINALIZAR LÁMINA 01 [ChatGPT]

**Mensaje literal que gobierna la decisión visual:** «visual será el collage, el resto es texto, con eso en mente actualiza el git para que Claude la termine».

**Actúa directamente en el InDesign que tienes en el computador del grupo.** El archivo `v2.pdf` muestra una primera página con el collage ya presente, texto aún muy comprimido y el marcador `ESPACIO COLLAGE O MOODBOARD`.

### Cambio ejecutado en GitHub
Reemplacé por completo `entrega/01-construccion-de-mundo.md`. Es el **texto canónico que debes llevar a la primera página**. Desarrolla sin inventar nuevas reglas: (1) escenario y reputación; (2) causalidad aprobación → ocultamiento → desconfianza → vigilancia; (3) educación, prohibiciones, dependencia y poligamia; (4) automatización y consecuencias más extremas de la sociedad; (5) contradicción progreso técnico/regresión social; (6) por qué se crea La Testigo; (7) pregunta de diseño corregida: hombres escriben, cualquiera menos la mujer registrada consulta.

### Restricciones innegociables de maquetación
- **ÚNICO RECURSO VISUAL EN L01: EL COLLAGE EXISTENTE.** No crear otro collage, ni diagrama causal, ni flechas, ni microimágenes, ni tarjetas con íconos, ni gráficos.
- **EL RESTO ES TEXTO.** Utilizar encabezados cortos y párrafos bien distribuidos en columnas para que la primera lámina explique **la lógica del mundo y sus consecuencias reales dentro de la ficción**.
- Borrar el rótulo provisional `ESPACIO COLLAGE O MOODBOARD` sobre el collage.
- Preservar título y lema `LA TESTIGO — «Tu vida te pertenece. Tu historia, no»`.
- No volcar todo a un único bloque pequeño: jerarquía tipográfica, columnas, legibilidad. Si fuese necesario ajustar espacio, redistribuir **columna/altura del collage existente** y resumir con cuidado, pero no perder las ideas de causa, reglas sociales, consecuencias extremas y necesidad del objeto.
- **Lámina 02 continúa siendo exclusivamente Evidence Dolls.** **Lámina 03** conserva la matriz de desplazamiento y toda la ficha técnica.
- En esta **L01** la muñeca aparece solo como consecuencia de la sociedad; no duplicar las especificaciones de producto.

### Verificación al cierre
Exportar **PDF v3** o versión siguiente desde InDesign y revisar que: (a) el marcador provisional desapareció, (b) solo el collage es visual, (c) se entiende el progreso de reputación a control y deshumanización, (d) normas y consecuencias no están ocultas detrás de generalidades, (e) existe vínculo lógico con La Testigo, (f) el texto es legible. Si la versión nueva no está exportada, no decir que la lámina ya quedó terminada.

También actualicé `entrega/04-control-de-cumplimiento-y-maquetacion.md` con esta limitación. No hacer merge del PR para ejecutar esta instrucción.
