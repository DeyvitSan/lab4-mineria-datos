# AI_USAGE.md — Lab 4: Descubrimiento de temas con K-Means

## Herramienta utilizada
Claude (Anthropic) — claude.ai

## Celdas donde se utilizó IA

| Celda | Qué generó la IA | Qué modifiqué yo |
|-------|-----------------|------------------|
| Sección 1 — TF-IDF + L2 | Implementación de `tf`, `idf`, `tfidf` y normalización L2 con NumPy | Verifiqué que la norma de cada fila fuera exactamente 1.0 y que el vocabulario (199 términos) coincidiera con el del Lab 1 |
| Sección 2 — K-Means desde cero | Clase `kmeans` completa con asignación, actualización e inercia; barrido k=2..8; código de gráficas | Analicé las curvas de codo y silueta para elegir k=5 y redacté la justificación |
| Sección 3 — Clustering e interpretación | Código para imprimir términos top por centroide | Asigné manualmente los nombres temáticos a cada cluster basándome en los términos que arrojó el centroide |
| Sección 4 — Falla de significado | Código para verificar cluster de d02, d13 y d04 | Redacté la explicación teórica conectando TF-IDF con la falla léxica y embeddings |
| Sección 5 — Visualización PCA | Código completo de reducción PCA y gráfica de dispersión | Verifiqué que d02 y d13 quedaran visualmente separados, confirmando la falla de significado |

## Qué entiendo del código generado

- **TF-IDF desde cero:** TF es frecuencia relativa del término en el documento; IDF penaliza términos que aparecen en muchos documentos con `log((N+1)/(df+1))+1`. La multiplicación da mayor peso a términos frecuentes en un doc pero raros en el corpus.
- **Normalización L2:** Dividir cada fila entre su norma euclídea hace que minimizar distancia euclídea equivalga a maximizar similitud coseno, eliminando el sesgo por longitud de documento.
- **K-Means:** Inicialización aleatoria → asignación al centroide más cercano → actualización de centroides como media del cluster → repetir hasta convergencia. Se repite `n_init` veces y se guarda el resultado con menor inercia.
- **Elección de k=5:** El codo de la inercia se aplana en k=5 y la silueta alcanza su máximo ahí. Coincide con los 5 temas identificables en el corpus.
- **PCA:** Reduce 199 dimensiones a 2 para poder graficar. Los ejes no tienen significado semántico directo, solo conservan la mayor varianza posible.

## Proceso de verificación
Todos los resultados fueron ejecutados localmente antes de incluirlos: vocabulario 199 términos, normas L2 = 1.0, clusters con miembros coherentes temáticamente, y separación visible de d02/d13 en la gráfica PCA.