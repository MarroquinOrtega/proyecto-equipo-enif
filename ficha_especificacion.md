# Participación en criptomonedas, preferencias intertemporales e inclusión financiera entre hombres jóvenes en México: evidencia de la ENIF 2024

**Econometría I — Facultad de Ciencias, UNAM**  
**Semestre:** 2027-I  
**Equipo:** [Sánchez Martínez Issabela], [Marroquín Ortega David]

##  Pregunta empírica

**¿En qué medida las preferencias intertemporales, las condiciones de inclusión financiera y las características sociodemográficas se asocian con la probabilidad de participación en criptomonedas entre los hombres de 18 a 34 años en México, de acuerdo con la ENIF 2024?**

La investigación trata de analisar las diferencias en la participación en criptomonedas entre hombres jóvenes con distintas características individuales, preferencias financieras y condiciones de inclusión financiera. El interés empírico consiste en determinar si estas dimensiones presentan asociaciones estadísticamente identificables con la probabilidad de haber comprado o invertido en criptomonedas o activos virtuales.

La pregunta se aborda desde una perspectiva observacional y de asociación condicional. Por tanto, el objetivo no es identificar el efecto causal de las preferencias financieras o de la inclusión financiera sobre la participación en criptomonedas, sino examinar cómo se relacionan estas variables una vez consideradas otras características observables de los individuos.

##  Datos y población de estudio

- **Fuente:** Encuesta Nacional de Inclusión Financiera (ENIF) 2024, INEGI y Comisión Nacional Bancaria y de Valores.
- **Periodo de referencia:** 2024.
- **Unidad de observación:** individuo.
- **Población de interés:** hombres de 18 a 34 años.
- **Archivos de entrada:** `datos/TMODULO.csv` y `datos/TSDEM.csv` (unidos por `FOLIO`, `VIV_SEL`, `HOGAR` y `N_REN`).
- **Identificación individual:** llave compuesta por `FOLIO`, `VIV_SEL`, `HOGAR` y `N_REN`.
- **Tamaño de la muestra:** pendiente de definir al aplicar los filtros, se supone que quedarán unos cientos o un par de miles de hombres jóvenes tras limpiar faltantes.
- **Muestra por especificación:** pendiente de determinar, se asume que M1 y M2 tendrán más casos que M3 si `log_ingreso` tiene no respuesta.

La base de análisis se construye a partir de los microdatos de ENIF 2024. Se utilizan las variables individuales del módulo correspondiente y se conserva la información necesaria para identificar a cada persona y respetar el diseño muestral.

La selección de la población se realiza mediante dos condiciones: `SEXO == 1` y `18 <= EDAD_V <= 34`. La variable dependiente identifica la participación declarada en criptomonedas mediante la pregunta `P7_4`.

### Variables del análisis

| Variable | Significado | Unidades o codificación |
|---|---|---|
| `cripto` | Participación en criptomonedas | Binaria: 1 = sí, 0 = no |
| `edad` | Edad del informante | Años cumplidos |
| `sesgo_presente` | Indicador de orientación al presente | Categórica: acuerdo, neutralidad y desacuerdo |
| `prefiere_gastar` | Preferencia por gasto inmediato | Binaria: 1 = siempre o algunas veces, 0 = nunca |
| `afore` | Tenencia de AFORE | Binaria: 1 = sí, 0 = no |
| `cuenta_digital` | Tenencia de cuenta digital | Binaria: 1 = sí, 0 = no |
| `escolaridad` | Nivel educativo agrupado | Categórica |
| `ocupado` | Condición de ocupación | Binaria: 1 = ocupado, 0 = no ocupado |
| `estado_conyugal` | Situación conyugal | Categórica |
| `localidad` | Tamaño de localidad | Categórica |
| `ingreso_laboral_mensual` | Ingreso laboral homologado a periodicidad mensual | Pesos mexicanos |
| `log_ingreso` | Transformación del ingreso laboral | ln(1 + ingreso mensual) |
| `FAC_PER` | Factor de expansión individual | Ponderador |
| `UPM_DIS` | Unidad primaria de muestreo | Identificador de conglomerado |
| `EST_DIS` | Estrato de diseño | Identificador de estrato |


## Modelo y estimador

La variable dependiente es binaria:

$$
Y_i = \begin{cases}
1 & \text{si el individuo declara participar en criptomonedas} \\
0 & \text{si declara no participar}
\end{cases}
$$

Se estiman modelos de respuesta binaria mediante máxima verosimilitud:

**Modelo Logit**

$$
P(Y_i = 1 \mid X_i) = \frac{\exp(X_i'\beta)}{1 + \exp(X_i'\beta)}
$$

**Modelo Probit**

$$
P(Y_i = 1 \mid X_i) = \Phi(X_i'\beta)
$$

Donde $X_i$ contiene las preferencias intertemporales, los indicadores de inclusión financiera y las características sociodemográficas y económicas de cada individuo.

La elección de estos estimadores responde a la naturaleza dicotómica de la variable dependiente. A diferencia de un modelo lineal de probabilidad estimado por mínimos cuadrados ordinarios, Logit y Probit modelan directamente probabilidades acotadas entre cero y uno.

### Especificaciones progresivas

Se estiman tres especificaciones para examinar la estabilidad de las asociaciones al incorporar sucesivamente distintos grupos de variables:

- **M1. Modelo inicial:** edad, orientación al presente, preferencia por gasto inmediato, tenencia de AFORE y cuenta digital.
- **M2. Modelo sociodemográfico:** incorpora a M1 escolaridad, condición de ocupación, estado conyugal y tamaño de localidad.
- **M3. Modelo económico:** incorpora a M2 el logaritmo del ingreso laboral mensual.

La comparación entre M2 y M3 se realizará tanto en sus muestras disponibles como en una muestra común, con el propósito de distinguir los cambios asociados con la incorporación del ingreso de aquellos derivados de la modificación de la composición muestral.

### Efectos marginales

El resultado principal de interpretación serán los efectos marginales promedio (AME):

$$
AME_j = \frac{1}{N} \sum_{i=1}^{N} \frac{\partial P(Y_i = 1 \mid X_i)}{\partial X_{ij}}
$$

Los AME permiten expresar las asociaciones estimadas en términos de cambios promedio en la probabilidad predicha de participación en criptomonedas. Para variables categóricas se calcularán cambios discretos respecto de una categoría de referencia.

### Errores estándar y diseño muestral

La ENIF 2024 cuenta con un diseño muestral complejo. Por ello, la inferencia debe considerar el factor de expansión individual `FAC_PER`, los estratos `EST_DIS` y las unidades primarias de muestreo `UPM_DIS`.

**Procedimiento planeado (ex-ante):** Se planea usar `FAC_PER` para los descriptivos ponderados y, en principio, suponer que en los modelos Logit y Probit se podrá ajustar por `EST_DIS`, `UPM_DIS` y ponderadores, o al menos agrupar errores por conglomerado si la librería no soporta diseño complejo completo. Los AME se calcularán como promedio de los efectos marginales individuales, suponiendo que se podrá propagar la varianza correspondiente.

**Previsión de limitación técnica:** Como todavía no se programa ni prueba el estimador, se anticipa que podría ser difícil incorporar simultáneamente pesos y diseño complejo en máxima verosimilitud estándar; si ocurre, se documentará como limitación y los resultados se tratarán solo como exploratorios.

##  Estrategia de identificación y alcance de las conclusiones

**La investigación tiene un alcance descriptivo y de asociación condicional; no busca identificar relaciones causales.**

La estrategia empírica consiste en estimar la relación estadística entre la participación en criptomonedas y un conjunto de características observables: preferencias intertemporales, inclusión financiera, edad, escolaridad, condición laboral, estado conyugal, tamaño de localidad e ingreso laboral.

En este contexto, el supuesto de trabajo es que las especificaciones estimadas describen adecuadamente las asociaciones condicionales dentro de la población observada, siempre que la medición de las variables sea correcta, la selección de la muestra esté documentada y la forma funcional no imponga restricciones incompatibles con los datos.

Este supuesto no equivale a suponer que las variables explicativas son exógenas, ni permite interpretar sus coeficientes como efectos causales.

Existen varias amenazas concretas para una interpretación causal:

1. **Heterogeneidad individual no observada:** características como la tolerancia al riesgo, la alfabetización financiera, la experiencia previa con inversiones y la familiaridad tecnológica pueden relacionarse tanto con las preferencias financieras como con la participación en criptomonedas.

2. **Simultaneidad y causalidad inversa:** la participación en criptomonedas puede estar relacionada con cambios en el comportamiento financiero, la apertura de cuentas digitales o las decisiones de ahorro. Por tanto, la dirección temporal de las asociaciones no puede establecerse con una encuesta transversal.

3. **Variables omitidas:** factores como los ingresos del hogar, la riqueza, el acceso a internet y la exposición a información financiera pueden influir en las diferencias observadas entre participantes y no participantes.

4. **Selección y medición:** la participación declarada, los ingresos no reportados y la falta de respuesta en determinadas preguntas pueden introducir diferencias entre la muestra analizada y la población de interés.

5. **Especificación estadística:** la agrupación de categorías, la elección de variables de control y la cantidad limitada de participantes en criptomonedas pueden afectar la precisión y estabilidad de las estimaciones.


### Evidencia y comprobaciones para respaldar el análisis

Dado que el diseño es observacional, la evidencia no se presentará como una prueba de exogeneidad. Se utilizarán comprobaciones compatibles con el alcance del estudio:

- Comparación de las características observables entre participantes y no participantes.
- Revisión de las frecuencias, valores faltantes y posibles problemas de medición.
- Comparación de las estimaciones Logit y Probit.
- Evaluación de la estabilidad de los AME entre M1, M2 y M3.
- Comparación de M2 y M3 en una muestra común.
- Diagnóstico de convergencia, separación y multicolinealidad.
- Evaluación de la sensibilidad de los resultados a especificaciones alternativas.

Estas comprobaciones permiten valorar la consistencia estadística de las asociaciones observadas, pero no eliminan la posibilidad de confusión por variables no observadas.

En consecuencia, los resultados se interpretarán como asociaciones condicionadas a las variables incluidas en cada especificación y a las características de la muestra. No se afirmará que las preferencias intertemporales, la inclusión financiera o las características sociodemográficas causan la participación en criptomonedas.

## Resultados esperados:

- **Resultado 1. Preferencias intertemporales:** Se anticipa que un mayor sesgo hacia el presente o una mayor preferencia por el gasto corriente podría asociarse negativamente con la participación declarada en criptoactivos, sin una expectativa firme sobre el signo definitivo ni la magnitud del efecto.
- **Resultado 2. Inclusión financiera:** Se espera que la tenencia de cuenta digital y, de forma más tentativa, la afiliación a AFORE— se relacione positivamente con la probabilidad de reportar inversión en criptomonedas, sin prejuzgar si la magnitud será moderada o sustancial.
- **Resultado 3. Características sociodemográficas:** Se proyecta una asociación positiva entre mayor escolaridad y participación, mientras que para edad, condición de ocupación, estado conyugal y estrato de localidad no se establece una dirección *a priori*.
- **Resultado 4. Ingreso laboral:** Se conjetura que un mayor ingreso podría elevar la probabilidad estimada de participación, aunque no se anticipa si su incorporación modificará de manera relevante los efectos obtenidos en M2.
- **Resultado 5. Comparación de estimadores:** Se prevé concordancia en el signo de las asociaciones entre las especificaciones Logit y Probit, si bien las magnitudes puntuales quedan sujetas a la estimación empírica.

