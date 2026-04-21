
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