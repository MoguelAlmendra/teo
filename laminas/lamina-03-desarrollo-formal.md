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
