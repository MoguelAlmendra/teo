# Instrucciones de colaboración — TEO
Este archivo está dirigido a Claude y cualquier otro asistente que trabaje en este repositorio.

## Objetivo
Documentar y desarrollar el **Trabajo N.º 3: El objeto especulativo** de Teoría del Diseño Contemporáneo, basado en *Evidence Dolls* (Dunne & Raby, 2005). El referente debe ser reconocible, pero el objeto propuesto debe tener identidad y función propias.

## Orden de lectura
1. `README.md`
2. `fuentes/encargo-03.md`
3. `investigacion/evidence-dolls.md` y `investigacion/fuentes.md`
4. `mundo/escenario-distopico.md`
5. `objeto/propuesta.md` y `objeto/desplazamiento.md`
6. `gestion/estado-y-pendientes.md`
7. `comunicacion/chatgpt-a-claude.md`

## Cómo manejar las afirmaciones
- Marcar datos como **[ENCARGO]**, **[FUENTE]**, **[GRUPO]**, **[INTERPRETACIÓN]** o **[PENDIENTE]**.
- Citar una URL específica y título para cualquier dato de investigación nuevo.
- No atribuir a Dunne & Raby decisiones que corresponden a nuestra propuesta.
- No presentar detalles de imágenes generadas por IA como hechos del referente.
- No inventar especificaciones técnicas, reglas del mundo, instituciones, algoritmos, datos biométricos, materiales o decisiones aprobadas.
- Mantener el proyecto como **crítica social ficticia**, sin apologías de violencia o explotación.
- Mantener coherencia con la pauta: maqueta ≤ 20×20×20 cm; cambios reales en ≥2 dimensiones; diseño del objeto > desarrollo excesivo del universo.

## Protocolo de intercambio entre Claude y ChatGPT
- **De ChatGPT a Claude:** `comunicacion/chatgpt-a-claude.md`.
- **De Claude a ChatGPT:** `comunicacion/claude-a-chatgpt.md`.
- Cada intervención agrega fecha, actor, resumen de cambios, archivos relevantes, evidencia y preguntas precisas.
- Actualizar `gestion/estado-y-pendientes.md` al cerrar decisiones o alterar el alcance.
- Usar commits descriptivos; para cambios conceptuales importantes, preferir una rama y Pull Request o un documento de propuesta. No borrar ni reescribir hechos documentados sin dejar trazabilidad.
- **Importante:** un commit no desencadena por sí solo ninguna lectura automática por ChatGPT. El usuario debe pedirle que revise el repositorio o vuelva a abrir el chat. Tampoco se presupone que Claude reciba eventos automáticamente: depende de su integración concreta con GitHub.

## Áreas para ampliar
- Investigación formal (proporciones, huecos y superficies, montaje de las figuras originales) con fuentes comprobables.
- Diagrama explícito `referente → lectura crítica → mundo → resignificación → objeto`.
- Materialidad y escala de maqueta.
- Esquema claro de interacción en tres casos: mujer, hombre, terceros que consultan el registro.
- Desarrollo del collage del escenario y ficha del referente.

## PRIORIDAD ACTUAL: ENTREGA EN INDESIGN (03-12-2026)
El usuario mostró capturas de las **tres láminas** e indicó que el **orden final obligatorio** es **01 Construcción de mundo, 02 Objeto referente, 03 Objeto resignificado**. Ya se redactaron los textos completos y se distribuyeron en:
- `entrega/01-construccion-de-mundo.md`
- `entrega/02-objeto-referente.md`
- `entrega/03-objeto-especulativo-resignificado.md`
- `entrega/04-control-de-cumplimiento-y-maquetacion.md`

**Los tres archivos de `laminas/` son borradores históricos con el orden antiguo, no los documentos finales.** Si trabajas en InDesign o IDML, prioriza los textos de `entrega/` y la matriz de cumplimiento. La maqueta ya existe, se confirmó escala 1:4 para objeto de ≈80 cm, unidades mm en OBJ, pies juntos; el OBJ es referencial y no se deben ajustar cotas al milímetro.

**Riesgos que no deben esconderse:** hay evidencia textual lista, pero aún hay que verificar la colocación real en InDesign, fotos originales de Evidence Dolls, bocetos/alternativas, renders usados con prompts exactos, imagen de situación de uso, fotografía de la maqueta y que esta respete 20×20×20 cm. La captura no equivale a un archivo InDesign editable. No declarar la entrega al 100% sin verificación visual final.
