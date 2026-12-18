# Predicción de deserción de clientes — RedPura Telecom

**Proyecto grupal · Minería de Datos para Análisis de Negocios · ULACIT (Costa Rica) · 2026**

> **English summary:** Churn-prediction project for a fictional Costa Rican telecom (simulated data). A decision tree (depth 5, scikit-learn Pipeline, stratified validation) estimates each customer's churn probability and is compared against a one-variable business rule. The decision is framed economically: contact a customer only if the expected benefit (`p × ₡52,500 − ₡12,000`) is positive, which gives a break-even threshold of 0.2286. Results are delivered as a Jupyter notebook and a two-page Power BI dashboard.

## El problema

RedPura Telecom (empresa ficticia de internet y televisión) reacciona a las cancelaciones cuando el cliente ya decidió irse. La pregunta de negocio es:

> ¿A qué clientes conviene ofrecer una acción de retención **antes** de que cancelen, de modo que el beneficio esperado supere el costo del contacto?

Supuestos del escenario:

| Supuesto | Valor |
|---|---|
| Costo de contactar a un cliente | ₡12.000 |
| Efectividad de la oferta (clientes que iban a irse y se retienen) | 35 % |
| Ingreso futuro por cliente retenido | ₡150.000 |

Beneficio esperado de contactar a un cliente con probabilidad de deserción `p`:

```
p × 0,35 × ₡150.000 − ₡12.000 = p × ₡52.500 − ₡12.000
```

El punto de equilibrio es **p = 12.000 / 52.500 ≈ 0,2286**. El criterio de decisión es el beneficio económico, no la exactitud del clasificador.

## Datos

- Archivo del curso: `escenario1_clientes_redpura.csv` (datos **simulados** con fines académicos; no se incluye en este repositorio, ver [`data/README.md`](data/README.md)).
- 4.040 registros y 16 columnas; tras eliminar 40 duplicados exactos quedan **4.000 clientes**, de los cuales 993 cancelaron (**≈ 24,8 %**).
- Variable objetivo: `se_fue` (canceló entre el 1 de julio y el 30 de septiembre de 2026).
- Los predictores usan solo información disponible al 30 de junio de 2026. `fecha_cancelacion` y `motivo_cancelacion` se excluyen para evitar fuga de información.

## Método

1. **Limpieza y diagnóstico:** deduplicación, estandarización de provincia (28 → 7 formas) y plan (16 → 4), antigüedades negativas y cargos atípicos tratados como faltantes, imputación con mediana / moda.
2. **Modelo de referencia:** regla de una sola variable (`fallas_servicio_6m ≥ 2`).
3. **Modelo principal:** `DecisionTreeClassifier(max_depth=5)` dentro de un `Pipeline` de scikit-learn (imputación + codificación one-hot), con validación cruzada estratificada de 5 particiones; la probabilidad de cada cliente la estima un modelo que no lo vio al entrenar.
4. **Evaluación:** matriz de confusión, ROC-AUC, curva precisión-exhaustividad y **beneficio económico por umbral**.
5. **Interpretación:** importancia de variables, reglas del árbol en lenguaje comercial y revisión de equidad por provincia.
6. **Tablero:** Power BI de dos páginas conectado a las salidas del notebook.

## Resultados principales

| Estrategia | Contactados | Beneficio esperado |
|---|---|---|
| Contactar a todos | 4.000 | ₡4,1 M |
| Regla de referencia (`fallas_servicio_6m ≥ 2`) | — | ₡10,0 M |
| **Árbol de decisión (umbral 0,19)** | 2.416 | **₡11,2 M** |

- ROC-AUC del árbol: **0,662**, frente a 0,633 de la regla de referencia. La ventaja es real pero moderada (≈ ₡1,25 M más de beneficio).
- Umbral recomendado: **0,19**, cercano al equilibrio teórico de 0,23. Con él se contacta al 60 % de la cartera y se captan 766 de los 993 desertores (77 %).
- Las señales más fuertes de deserción: contrato mensual, fallas de servicio, llamadas a soporte y atrasos de pago.

## Tablero en Power BI

![Resumen visual de resultados](images/tablero_redpura.png)

| Página 1 | Página 2 |
|---|---|
| ![Página 1](images/powerbi_pagina1.png) | ![Página 2](images/powerbi_pagina2.png) |

- **Página 1:** indicadores generales (clientes, tasa de deserción, contactos y beneficio esperado) y gráficos de deserción por segmento.
- **Página 2:** detalle de riesgo, importancia de variables y análisis por provincia.
- Tema visual en azul oscuro: [`powerbi/RedPura_azul_oscuro.json`](powerbi/RedPura_azul_oscuro.json) (Vista → Temas → Examinar temas).

## Estructura del repositorio

```
redpura-churn-prediction/
├── README.md
├── requirements.txt
├── notebooks/        # Notebook de análisis y modelado
├── powerbi/          # Tablero y tema de colores
├── images/           # Capturas y figuras
└── data/             # Instrucciones para obtener los datos
```

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
# Colocá escenario1_clientes_redpura.csv en la misma carpeta que el notebook
jupyter notebook notebooks/Proyecto_RedPura_Telecom.ipynb
```

El tablero se alimenta de un Excel que el propio notebook genera al final. Para regenerarlo, ejecutá el notebook completo ("Kernel → Restart & Run All"); el archivo `RedPura_para_PowerBI.xlsx` se crea en la misma carpeta.

## Limitaciones y consideraciones éticas

- Los datos son simulados. Los resultados describen una evaluación retrospectiva y **no demuestran un efecto causal**: antes de aplicarlo habría que validar con un piloto con grupo de control.
- El umbral recomendado se eligió con los mismos datos con que se evaluó, así que el beneficio de ₡11,2 M es algo optimista. El ROC-AUC de 0,66 indica una capacidad predictiva moderada.
- No se probó qué ocurre si cambian los supuestos económicos del escenario.
- La ventaja del árbol depende de la regla de referencia elegida; su mayor valor aparece al priorizar contactos cuando la capacidad comercial es limitada.
- Variables como provincia o método de pago pueden generar tratos desiguales. El uso del modelo debe respetar la minimización de datos y la Ley N.° 8968 de Costa Rica (protección de datos personales). El modelo apoya la decisión; no la reemplaza.

## Autores

Proyecto realizado en equipo para el curso *Minería de Datos para Análisis de Negocios* (profesor: Esteban Vega):

- Fabiana Mora Miranda
- Yerlin Herrera Rodríguez
- Jose Emilio Gallardo Rojas

**Aporte de Jose Emilio Gallardo:** modelado (regla de referencia, árbol de decisión en Pipeline, validación, métricas y beneficio por umbral), notebook y tablero en Power BI. El informe escrito y el resto del análisis fueron trabajo conjunto del grupo.

## Licencia y uso

Proyecto académico. Los datos pertenecen al material del curso y no se redistribuyen aquí.
