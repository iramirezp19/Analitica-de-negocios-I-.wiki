













# Forecasting 
Apartir de los datos estimar el comportamiento en el futuro de esos datos.

El forecasting en analítica es el proceso de utilizar datos históricos y técnicas estadísticas o de aprendizaje automático para predecir valores futuros. Se emplea para apoyar la toma de decisiones en negocios, finanzas, logística, ventas y muchas otras áreas.


- ¿Para qué sirve?

Algunos ejemplos de aplicación son:

Predecir ventas de los próximos meses.
Estimar la demanda de productos.
Pronosticar ingresos o gastos.
Prever el tráfico de un sitio web.
Anticipar el consumo de inventario o energía.

Las variables exógenas son factores externos que influyen en la variable que queremos pronosticar, pero que no dependen de ella.

En otras palabras, son variables que ayudan a explicar por qué cambia un resultado, aunque no formen parte de la serie de datos principal.

La tendencia es el comportamiento general de una serie de datos a lo largo del tiempo. Puede ser:

* 📈 Creciente: los valores aumentan.
* 📉 Decreciente: los valores disminuyen.
* ➡️ Constante: no hay una dirección clara.















# **PRONOSTICOS SERIES DE TIEMPO**

- Todos los planes parten de un pronostico 

_El pronostico y gestión de demanda_

START UP: aqui no aplica 

Y aqui necesitamos datos hitoricos 


## GESTIÓN DE LA DEMANDA - DEMAN PLANNER 

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/70b9fc7c-ebce-426b-be63-1d30557e3ac9" />

**SOP: SALES, OPERATION PLANNING**

### **ANALITICA PREDICTIVA**
 

= BUSINESS INTELLIGENCE 
+ PRONOSTICO EL NEGIOCIO + MACHINE LEARNING + AI 

## MÉTODOS DE PRONOSTICO

- Series de tiempo - Información historica 
- Ciclo de vida - Curvas de ventas de productos similares  
- Causa-efecto - Relación de ´causalidad´
- Juicio - Utiliza información basada en la opinión 



# Series de tiempo 

DATO = patrón + error (señal + ruido) 

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/05362f6e-2163-483c-8598-fe273c6a0b8a" />


_Vamos a identificar ese patrón teniendo en cuenta :_

* **El nivel** : es la unidad en la que vamos a estudiar o anailizar los datos, escala o order.
* **La tendencia**
AL alza / a la baja/ sin tendencia 
que tanto aunmenta o dismunyen los datos a travez del tiempo 
* **Estacionalidad** Patrones estacionales en intervalos fijos de tiempo 
* **Ciclos** variaciones de sensibilidad de los clicos economicos, cambios en TRM aranceles, etc que tanto mi mercado responde eslastisidades, estabilidades / contracciones y expansiones 

## ERROR 

MAE- MEAN ABSOLUTE ERROR - promedio de los errores absultos 
MSE - MEAN SQUARED ERROR - promedio de errores al cuadrado 
MAPE- MEAN ABSOLUTE PERCENTAGE ERROR - promedio de porcentajes de error 

<img width="800" height="273" alt="image" src="https://github.com/user-attachments/assets/150b9a23-3289-45cb-bdc8-1816b7468558" />

### Promedio movil 

- EJERCIO EXCEL 

## PROMEDIO MOVIL PONDERADO  

En los poderados yo le doy los pesos a los datos (la reciente o la más antigua) habitualmente usamos los pesos mas altos para el dato + reciente.

Suavisacion exponencial 

<img width="489" height="165" alt="image" src="https://github.com/user-attachments/assets/eebac826-15ac-4819-8edb-36c9729c612e" />


## PRONOSTICOS ESTACIONALES 
*MODELO ADITIVO 
*MODELO MULTIPLICATIVO 

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/bf48755f-9503-4f9f-a41f-ea88344e87f1" />



los promedio moviles se usan para datos que no prsentes picos muy altos, o que no sean estables 


