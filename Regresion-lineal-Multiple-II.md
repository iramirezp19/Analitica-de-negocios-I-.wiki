
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/73be5908-a82d-47fb-9ddd-a7dcb4fe7c04" />
 
## Supuestos teoricos
Los supuestos teóricos de la regresión lineal múltiple son condiciones que deben cumplirse para que el modelo sea válido y las estimaciones sean confiables.

1. Linealidad
El modelo debe ser lineal en los parámetros. Esto significa que la relación entre la variable dependiente (Y) y las variables independientes (X₁, X₂, ..., Xₖ)

✔ La relación entre Y y cada X debe ser lineal. ✔ No significa que las variables no puedan transformarse (log, cuadrado, etc.), sino que los coeficientes aparecen linealmente.

Cada variable contra y tenga comportamiento lineal

2. Independencia de los Errores (No autocorrelación)
Los errores (ε) deben ser independientes entre sí.

✔ No debe existir autocorrelación. ✔ Es especialmente importante en datos de series de tiempo. ✔ Se puede verificar con la prueba de Durbin-Watson.

Si hay autocorrelación:

Los coeficientes siguen siendo insesgados.

❌ Pero los errores estándar están mal calculados.

❌ Las pruebas t y F pueden ser incorrectas.

❌ Puedes concluir que una variable es significativa cuando no lo es.

Homocedasticidad
La varianza de los errores debe ser constante para todos los valores de X.

✔ Var(ε) = σ² (constante) ❌ Si la varianza cambia, hay heterocedasticidad.

Exogeneidad
El valor esperado del error condicionado a las variables independientes debe ser cero

✔ Significa que las X no están correlacionadas con el error. ✔ Si no se cumple, hay sesgo por variable omitida, simultaneidad o error de medición.

Cuando hay heterocedasticidad:

Los estimadores siguen siendo insesgados,

Pero pierden eficiencia,

Y los errores estándar pueden ser incorrectos.

No multicolinealidad perfecta
Las variables independientes no deben estar perfectamente correlacionadas entre sí.

✔ No debe existir combinación lineal exacta entre las X. ✔ Se puede evaluar con el Factor de Inflación de la Varianza (VIF).

Si existe multicolinealidad alta:

Los coeficientes se vuelven inestables.

Aumentan los errores estándar.

Se dificulta interpretar el modelo.

Normalidad de los errores
Los errores deben seguir una distribución normal

✔ Este supuesto es necesario principalmente para realizar pruebas de hipótesis (t y F). ✔ No es estrictamente necesario para estimar los coeficientes por Mínimos Cuadrados Ordinarios (MCO).

[ Add a custom footer](https://github.com/iramirezp19/Analitica-de-negocios-I-/wiki/_new?wiki%5Bname%5D=_Footer)


## **Evaluación de Eficiencia de un Modelo de Regresión**

* Pregunta clave:
¿Qué tan bueno es mi modelo?

* Para evaluarlo usamos principalmente:

• Error Cuadrático Medio (MSE)
• Raíz del Error Cuadrático Medio (RMSE)
• Coeficiente de Determinación (R2)

**Error Cuadrático Medio (MSE)**

Definición
Es la métrica estándar que penaliza fuertemente los errores grandes (porque los eleva al cuadrado).
Es el corazón de la optimización por Mínimos Cuadrados Ordinarios (OLS).
Fórmula

Donde:
• = valor real
• = valor estimado por el modelo
• = número de observaciones
Interpretación
• Mide el promedio de los errores al cuadrado.
• Siempre es positivo.
• Penaliza mucho los errores grandes.
Está en unidades cuadradas de la variable dependiente (ej: si Y está en pesos, el MSE está en
pesos2).
•
Problema: no es tan intuitivo porque está en unidades al cuadrado.

Raíz del Error Cuadrático Medio (RMSE)
Definición
Es la raíz cuadrada del MSE.
Devuelve el error en las mismas unidades originales de la variable dependiente.
Fórmula
02/24/2026 - Clase 6
martes, 24 de febrero de 2026 7:16 a. m.

Analitica de negocios II página 1

Fórmula

o

Interpretación
• Es más visual e intuitivo.
• Indica, en promedio, cuánto se equivoca el modelo.
• Es muy usada en economía y forecasting.
Ejemplo:
Si el RMSE = 2, significa que el modelo se equivoca en promedio 2 unidades de Y.
Entre más pequeño, mejor el modelo.
Coeficiente de Determinación (R2)
Definición
Mide qué porcentaje de la variabilidad total de los datos es explicado por el modelo.
Compara el modelo estimado contra un modelo básico (que solo usa la media).
Fórmula

Donde:

• = Suma de Cuadrados de los residuos
• = Suma de Cuadrados total
• = media de Y
Interpretación
• Toma valores entre 0 y 1 (en modelos simples).
• Se interpreta como porcentaje.
Ejemplo:
• R2 = 0.80 → El modelo explica el 80% de la variabilidad de Y.
• R2 = 0.30 → El modelo explica el 30%.
R2 mide cuánto mejora el modelo respecto a simplemente usar la media como predicción.
Si:
• R2 = 0 → El modelo no mejora respecto al promedio.
• R2 = 1 → El modelo explica perfectamente los datos.
Analitica de negocios II página 2

• R2 = 1 → El modelo explica perfectamente los datos.