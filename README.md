# proyecto-mia-fraude-bdp-xai
proyecto mia udla
# Bitácora del Proyecto — Detección de Fraude Transaccional (Banco del Pacífico)

## Semana 4 (S4) — Diseño Inicial, EDA y Comparativa Base
- Se estructuró el pipeline de procesamiento y modelado con partición temporal estricta (70% entrenamiento, 15% validación y 15% prueba ciega) y semilla fija (`SEED = 42`) para garantizar reproducibilidad y evitar fuga de datos.
- Se estableció la Regresión Logística como modelo *baseline* y se contrastó frente a XGBoost sobre transacciones digitalizadas sin exposición de datos personales (cumplimiento LOPDP).

## Semana 5 (S5) — Radiografía de Datos, Matriz de Confusión y Análisis de Errores
- Se incorporó la radiografía detallada del conjunto de 25,000 registros (~1.56% de fraude), incluyendo tipos de datos, porcentaje de nulos y tratamiento por variable en `scikit-learn`.
- Se formalizó la matriz de confusión por partición y se examinaron casos de fallo concretos (`TX_022052` y `TX_024716`), junto con el protocolo de autenticación adaptativa para proteger al usuario ante alertas o bloqueos bajo la LOPDP.

## Semana 6 (S6) — Ajustes al Prototipo, Validación Estadística y Documentación
- **Preprocesamiento y características:** Implementación de `ImputadorPorCanal` para imputar `ratio_monto_promedio` por canal digital (`Banca_Movil`, `Banca_Web`, `Pasarela_Ecom`) con respaldo en la mediana global, más las variables `riesgo_nocturno_canal` e `indice_presion_tx`.
- **Modelo y umbral:** Ajuste de XGBoost con peso moderado a la clase positiva y calibración del umbral en `0.46` (logrando `Recall = 96.67%`, `Precision = 100.00%`, `F1-Score = 0.9831`, `PR-AUC = 0.9982` y `0 FP` en prueba ciega).
- **Validación y repositorio:** Evaluación mediante validación cruzada estratificada de 5 pliegues (`5-Fold StratifiedKFold`) reportando media y desviación estándar, actualización de la documentación y verificación del acceso del colaborador `DavidPonce84`.
