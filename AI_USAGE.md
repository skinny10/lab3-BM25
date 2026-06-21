# AI_USAGE.md — Lab 3: BM25 y evaluación de búsqueda

## Herramienta utilizada
Claude (Anthropic), vía interfaz de chat.

## Cómo se usó

No se le pidió a la IA que resolviera las celdas `# TODO` directamente. Se usó
como tutor para entender los conceptos antes de implementarlos:

1. **Fórmula de BM25 e IDF suavizado:** se preguntó por qué el IDF de BM25 usa
   `ln(1 + (N - df + 0.5)/(df + 0.5))` en vez del IDF clásico de TF-IDF, y por
   qué esa variante nunca puede ser negativa (el `+1` dentro del logaritmo
   evita que términos muy frecuentes generen un IDF negativo).

2. **Diferencia conceptual entre TF-IDF y BM25:** se discutió por qué BM25
   "satura" la frecuencia de término con el parámetro `k1` y por qué eso evita
   que un documento que repite una palabra 50 veces tenga un score
   desproporcionadamente alto comparado con uno que la repite 5 veces.

3. **Efecto del parámetro `b`:** se preguntó por qué `b=0` anula la
   normalización por longitud y por qué `b=1` la aplica al máximo, para poder
   interpretar correctamente los resultados del barrido de parámetros (A.4).

4. **Métricas de IR (Precision@k, Recall@k, MRR, AP, NDCG):** se pidió una
   explicación de la diferencia entre AP y NDCG, en particular por qué NDCG
   necesita relevancia graduada (0-3) mientras que AP solo distingue
   relevante/no relevante.

5. **Estructura general del notebook:** se usó para organizar el andamiaje del
   notebook en celdas Markdown + código, y para armar el esqueleto de las
   funciones manteniendo los TODOs como ejercicio propio.

## Qué se le dio a la IA
- El enunciado completo del Lab 3 (texto del laboratorio).
- Contexto de que ya se completaron los Labs 1 y 2 (preprocesamiento NLP y
  motor TF-IDF), y que ese motor TF-IDF se reutiliza aquí como línea base.
- Las recurrentes incidencias técnicas del entorno (uso de `py` en vez de
  `python` en PowerShell, prefijo `.\` para activar el venv, necesidad de
  reimportar librerías por celda para evitar `NameError` al ejecutar fuera de
  orden).

## Qué cambié del andamiaje propuesto
- Las funciones `tf`, `idf`, `coseno`, `vectorizar_consulta`, `preprocesar` y
  `buscar_tfidf` de la sección "Línea base TF-IDF" corresponden literalmente a
  mi implementación del Lab 2; las adapté/pegué aquí en vez de aceptar una
  implementación nueva sugerida por la IA.
- Las consultas de A.3 (`"sequia agua escasez"`, `"cafe y cacao produccion"`,
  `"tuxtla gutierrez"`), la consulta del barrido en A.4, y los `qrels` de las
  5 consultas en B.1 fueron elegidas por mí sobre mi corpus real de 14
  noticias de Chiapas, no son los placeholders genéricos que vinieron al
  inicio.
- Las celdas Markdown de análisis (A.3, A.4, B.4) las completé yo mismo después
  de ejecutar el código y observar los resultados reales sobre mi corpus.
- La justificación de cada juicio de relevancia en `qrels` (por qué un
  documento es 3, 2 o 1 para cada consulta) la escribí yo, leyendo el
  contenido real de cada noticia, no la IA.
- Verifiqué manualmente, con ejemplos pequeños hechos a mano, que `bm25()` y
  las cinco métricas (`precision_at_k`, `recall_at_k`, `mrr`,
  `average_precision`, `ndcg_at_k`) dieran los valores esperados antes de
  confiar en la tabla comparativa final.

## Lo que no usé
- No usé IA para etiquetar los `qrels`: esa relevancia la decidí yo, leyendo
  los documentos de mi propio corpus.
- No usé `scikit-learn` ni ninguna librería de NLP/IR para resolver BM25 o las
  métricas; todo el cálculo (`idf_bm25`, `bm25`, `precision_at_k`, etc.) está
  implementado desde cero en Python puro, como exige el enunciado.
