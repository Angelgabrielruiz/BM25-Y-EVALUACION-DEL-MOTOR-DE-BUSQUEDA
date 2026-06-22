# Declaración de uso de IA — Lab 2 (Motor de búsqueda)

## Herramienta
Claude Code (Anthropic), usado como asistente conversacional dentro del entorno de desarrollo.

## Para qué se usó

**1. Implementación de las funciones núcleo (`fcd694ab`, `7a758e5b`, `573c9e24`, `ab228282`)**
Se le pidió completar los `TODO` de `preprocesar` (copiada idéntica del Lab 1), `tf`, `idf`, `tfidf`, `vectorizar_consulta`, `coseno` y `buscar`, siguiendo las fórmulas y restricciones ya indicadas en las celdas markdown del notebook (frecuencia relativa para `tf`, `ln(N/df(t))` para `idf`, manejo del caso de norma 0 en `coseno`, reutilizar el mismo `IDF` del corpus para la consulta).
*Qué dio:* el código de las seis funciones.
*Qué se hizo con eso:* se revisó cada función línea por línea contra las fórmulas de clase y se ejecutó el notebook completo para confirmar que `buscar('sequia y cultivos de maiz')` y el caso de clase ("problemas de agua") dieran los resultados esperados (rankear alto `d04`/`d02`, y mostrar la falla de `d02` vs `d13`).

**2. Diseño y validación de las 2 consultas fallidas propias (sección 4.a)**
Se le pidió proponer consultas que expusieran limitaciones distintas a la de sinonimia ya dada en el ejemplo de clase ("agua"/"hídrico"). Se probaron varias alternativas ejecutando `buscar()` sobre el índice real del corpus antes de elegir las dos finales:
- *"terremoto en chiapas"* → falla por sinonimia (sismo/terremoto).
- *"no hubo sequia este ano"* → falla por negación + colisión de acentos ("año"→"ano").
*Qué dio:* las consultas candidatas y un borrador de explicación de cada causa.
*Qué se cambió:* se eligieron las dos consultas con base en los números reales obtenidos (no las primeras propuestas), y se reescribió la explicación de la causa para asegurarse de que reflejara con precisión lo que el ranking mostraba (por ejemplo, agregar el dato de que `d08` queda primero pese a ser irrelevante, no solo que `d04` "queda bajo").

## Qué no se delegó a la IA
- El **entorno virtual (`.venv`) y el `.gitignore`** fueron creados y configurados por el autor, no por la IA.
- El **Lab 1** (preprocesamiento: normalización, decisión de acentos, stopwords, stemming vs. lematización, función `preprocesar`) fue configurado y entendido por el autor; el flujo completo del pipeline (por qué la consulta debe pasar por el mismo `preprocesar` que el corpus, qué hace cada paso) fue comprendido antes de pedir ayuda con el Lab 2.
- La decisión de **qué tipo de fallas demostrar** y la verificación de que las explicaciones fueran correctas y defendibles se hizo revisando directamente los resultados del `buscar()` ejecutado, no solo aceptando el texto generado.

La IA se usó puntualmente para **el código** de las funciones del Lab 2 (`tf`, `idf`, `tfidf`, `coseno`, `vectorizar_consulta`, `buscar`) sobre una base de pipeline y entorno ya entendidos y construidos por el autor.

---

# Declaración de uso de IA — Lab 3 (BM25 y evaluación)

## Herramienta
Claude Code (Anthropic), usado como asistente conversacional dentro del entorno de desarrollo.

## Para qué se usó

**1. Propuestas de código para los `TODO` de `idf_bm25`, `bm25`, `buscar_bm25`, las 5 métricas (`precision_at_k`, `recall_at_k`, `mrr`, `average_precision`, `ndcg_at_k`) y la función `evaluar`.**
Se le pidió generar un primer borrador de cada función siguiendo la fórmula de BM25 dada en la celda markdown y las definiciones estándar de las métricas de IR. El trabajo se hizo celda por celda: la IA proponía la implementación, el autor la revisaba contra la fórmula del slide, pedía aclaraciones cuando algo no era obvio (por ejemplo, por qué `idf_bm25` puede ser distinto del `idf` del Lab 2, o por qué `average_precision` solo promedia en los "aciertos" y no en cada posición) y solo después de entenderla y validar que el resultado tuviera sentido se aceptaba la celda. Ninguna celda se aceptó sin ejecutarla y revisar su salida contra lo esperado.

**2. Diseño de los `qrels` (B.1) y elección de las consultas de comparación (A.3).**
La IA propuso un primer conjunto de 4 consultas adicionales con sus juicios de relevancia graduada. El autor las revisó una por una contra el contenido real de `corpus_procesado.json` (qué documento habla de qué) para confirmar que los grados de relevancia (3/2/1) tuvieran sentido, y pidió ajustar las consultas de ejemplo en A.3 y los `qrels` de B.1 hasta que mostraran un caso real y verificable donde TF-IDF y BM25 difieren en el orden (no solo en el score), en vez de quedarse con el primer ejemplo propuesto que no mostraba ninguna diferencia útil.

**3. Verificación numérica de la tabla comparativa (B.3) y la decisión final (B.4).**
Antes de aceptar la redacción de la decisión en B.4, se ejecutó el notebook completo y se revisaron los números reales de la tabla (Precision@5, Recall@5, MRR, MAP, NDCG@5) para confirmar que el texto de la decisión describiera exactamente lo que arrojó la ejecución (P/R/MRR empatados, BM25 mejor en MAP y NDCG@5 por el caso concreto de "cultivo cafe cacao chiapa"), y no una justificación genérica desconectada de los datos del corpus.

## Qué no se delegó a la IA
- El **entendimiento de la fórmula de BM25** (qué hace `k1`, qué hace `b`, por qué el IDF suavizado nunca es negativo) se discutió y se verificó con el barrido de A.4 antes de aceptar la explicación escrita; no se aceptó texto que el autor no pudiera reproducir o defender oralmente.
- La **elección final de qué consultas y `qrels` usar** se hizo revisando el corpus documento por documento, no aceptando la primera propuesta.
- La **decisión de B.4** (BM25 con `k1=1.5, b=0.75`, justificada con NDCG@5) se aceptó solo después de verificar con los números reales de la ejecución que la métrica elegida sí mostraba la ventaja descrita.

La IA se usó como apoyo para redactar un primer borrador de código y de las consultas/`qrels`, pero cada celda fue revisada, cuestionada y ejecutada por el autor antes de aceptarla; el contenido final refleja decisiones supervisadas y entendidas por el autor, no una aceptación automática de lo generado.
