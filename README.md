# Proyecto final de Econometría I

## ¿En qué medida las preferencias intertemporales, las condiciones de inclusión financiera y las características sociodemográficas se asocian con la probabilidad de participación en criptomonedas entre los hombres de 18 a 34 años en México, de acuerdo con la ENIF 2024?

**Curso:** Econometría I · Facultad de Ciencias, UNAM · Semestre 2027-I  
**Equipo:** [Sánchez Martínez Issabela], [Marroquín Ortega David]
**Fuente de datos:** ENIF 2024 (https://www.inegi.org.mx/programas/enif/2024/) Microdatos, base de datos. 

## Contribuciones de los integrantes

Realizamos el trabajo de manera conjunta con Issabela en sus partes principales. Elegimos juntos la base de datos de la ENIF 2024, definimos la pregunta de investigación y desarrollamos el código de análisis en Python. Ambos participamos en la construcción de variables, la revisión de los resultados y la discusión de las conclusiones.

En particular, nos enfocamos en revisar las especificaciones econométricas, las estimaciones y la comprobación de los efectos marginales. Por su parte, Issabela se enfocó principalmente en revisar la organización de la información, la construcción e interpretación de algunas variables y la redacción de los resultados. Estas tareas fueron complementarias y discutimos las decisiones importantes.

## Pregunta de investigación

**¿Qué características sociodemográficas, laborales y de inclusión financiera se asocian con una mayor probabilidad de que los hombres de 18 a 34 años en México declaren haber invertido en criptomonedas, según la ENIF 2024?**

El objetivo es identificar qué características distinguen a quienes reportan haber invertido en criptomonedas de quienes no lo reportan. Para ello consideré variables como edad, escolaridad, situación laboral, ingreso, tenencia de AFORE, preferencia por gastar y uso de una cuenta digital.

La variable principal del análisis es `cripto`, que indica si la persona declaró haber invertido en criptomonedas. La unidad de análisis es cada persona entrevistada.


**Fuente:** Encuesta Nacional de Inclusión Financiera (ENIF) 2024, INEGI y Comisión Nacional Bancaria y de Valores.
- **Periodo de referencia:** 2024.
- **Unidad de observación:** individuo.
- **Población de interés:** hombres de 18 a 34 años.
- **Archivos de entrada:** `datos/TMODULO.csv` y `datos/TSDEM.csv` (unidos por `FOLIO`, `VIV_SEL`, `HOGAR` y `N_REN`).
- **Identificación individual:** llave compuesta por `FOLIO`, `VIV_SEL`, `HOGAR` y `N_REN`.

La tasa ponderada de participación declarada en criptomonedas es de 5.64 %, equivalente a 117 casos de 1,973 observaciones en el análisis descriptivo. La participación es, por tanto, minoritaria dentro de la población estudiada.

En las regresiones, el número de observaciones cambia según las variables incluidas:

| Modelo | Observaciones | Casos que reportan inversión |
| :--- | ---: | ---: |
| M1 | 1,894 | 115 |
| M2 | 1,687 | 103 |
| M3 | 1,687 | 103 |

M2 y M3 utilizan la misma muestra. En comparación con M1, los modelos ampliados pierden 207 observaciones debido a la información faltante en algunas variables. Por eso, interpreto sus resultados considerando que corresponden a una muestra más pequeña.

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


## Modelos econométricos

Estimamos modelos Logit y Probit, adecuados para estudiar una variable dependiente binaria como `cripto`. Trabajamos con tres especificaciones:

- **M1 (modelo base):** incluye edad, sesgo presente, preferencia por gastar, AFORE y cuenta digital.
- **M2 (modelo ampliado):** agrega escolaridad, ocupación, estado conyugal y localidad.
- **M3 (modelo con ingreso):** incorpora también el ingreso laboral mensual transformado.

Los seis modelos estimados convergieron. El pseudo-$R^2$ de Cox–Snell se ubicó aproximadamente entre 0.0549 y 0.0790. Esto indica que las variables incluidas ayudan a identificar algunas diferencias entre quienes invierten y quienes no, pero que el modelo no explica por completo esa decisión.

Para interpretar los resultados se utilizaron los efectos marginales promedio (AME), que permiten expresar las diferencias en términos de cambios en la probabilidad estimada. Los resultados se presentan en puntos porcentuales (pp).

## Resultados y conclusiones por variable

### Cuenta digital

Tener una cuenta digital presenta la asociación positiva más clara y constante de todo el análisis.

| Modelo | Logit | Probit |
| :--- | ---: | ---: |
| M1 | +13.38 pp | +13.63 pp |
| M2 | +11.57 pp | +11.96 pp |
| M3 | +11.25 pp | +11.65 pp |

**Conclusión:** Los hombres que tienen una cuenta digital presentan una probabilidad estimada de reportar inversión en criptomonedas entre 11.25 y 13.63 puntos porcentuales mayor que quienes no tienen una, según la especificación. La relación se mantiene en los tres modelos y con Logit y Probit. Esto muestra que la inversión en criptomonedas está fuertemente relacionada con la integración a servicios financieros digitales. Sin embargo, no significa que tener una cuenta digital provoque que una persona invierta; ambas características pueden estar relacionadas con otros factores, como el acceso a tecnología o la familiaridad con servicios financieros.

### Escolaridad

En comparación con quienes tienen educación básica o menor, los hombres con educación superior presentan una diferencia positiva de aproximadamente 5.6 a 5.9 puntos porcentuales en la probabilidad estimada de invertir en criptomonedas. Esta diferencia es estadísticamente significativa.

En cambio, la educación media superior o técnica no presenta una diferencia significativa frente a la educación básica.

La asociación positiva se concentra en quienes cuentan con educación superior. No observo que cada nivel educativo adicional esté relacionado de manera gradual con una mayor participación. El resultado podría estar relacionado con diferencias de conocimientos o familiaridad financiera, pero el análisis no permite identificar cuál de estos factores explica la relación.

### Edad

En el modelo base, la edad no presenta una asociación estadísticamente significativa. Al agregar controles, la relación se vuelve negativa. En M3, cada año adicional de edad se relaciona con una reducción aproximada de 0.42 a 0.43 puntos porcentuales en la probabilidad estimada de invertir.

Dentro del grupo de hombres de 18 a 34 años, los participantes en criptomonedas tienden a ser relativamente más jóvenes. La diferencia por año es pequeña y aparece principalmente en los modelos ampliados, por lo que debe interpretarse como una asociación condicionada y no como un efecto causal de la edad.

### Sesgo presente

En el modelo base, quienes están en desacuerdo con la afirmación utilizada para medir esta variable presentan una probabilidad estimada de inversión alrededor de 4 puntos porcentuales mayor que quienes están de acuerdo. Sin embargo, al incorporar más controles, la diferencia deja de ser estadísticamente significativa al nivel del 5 %. La categoría neutral tampoco presenta diferencias significativas.


### Ingreso laboral

En M3, el efecto marginal estimado del ingreso es positivo: +0.84 pp en Logit y +0.74 pp en Probit. Sin embargo, los resultados no son estadísticamente significativos al 5 %.

Aunque el signo es positivo, no se cuenta con evidencia suficiente para afirmar que un mayor ingreso esté relacionado de manera clara con una mayor probabilidad de invertir.

### AFORE y preferencia por gastar

En M3, la tenencia de AFORE presenta un efecto marginal de +1.02 pp, mientras que la preferencia por gastar presenta uno de +0.80 pp. Ninguno de los dos resultados es estadísticamente significativo.

No hay evidencia suficiente para afirmar que tener AFORE o preferir gastar en el presente esté relacionado de manera independiente con la inversión en criptomonedas.

### Ocupación

La variable de ocupación presenta un resultado negativo, pero no es estadísticamente significativo y su intervalo de confianza es muy amplio. Además, la proporción de personas ocupadas en la muestra es muy alta, alrededor de 98.46 %, por lo que existen pocas observaciones para comparar adecuadamente ambos grupos. La falta de significancia puede estar relacionada con la poca variación de esta variable en la muestra.

### Localidad y estado conyugal

El contraste entre localidades presenta un resultado significativo en una de las especificaciones Probit, pero deja de serlo en las demás. El estado conyugal tampoco presenta diferencias estadísticamente significativas.


## Conclusiones generales

Los resultados muestran que la característica más relacionada con la inversión declarada en criptomonedas es tener una cuenta digital. La diferencia estimada se mantiene entre 11.25 y 13.63 puntos porcentuales en los distintos modelos y enlaces. Esto sugiere que la participación en criptomonedas está estrechamente vinculada con la integración financiera digital.

La educación superior también presenta una asociación positiva: quienes cuentan con este nivel educativo tienen una probabilidad estimada de inversión alrededor de 5.6 a 5.9 puntos porcentuales mayor que quienes tienen educación básica o menor. La relación no se repite para la educación media superior o técnica.

La edad presenta una asociación negativa pequeña en los modelos ampliados. En términos generales, dentro del rango de 18 a 34 años, los participantes tienden a ser más jóvenes.

Por otra parte, no se encontró evidencia estadística concluyente para el ingreso laboral, la tenencia de AFORE, la preferencia por gastar, la ocupación o el estado conyugal. Algunos resultados, como localidad y sesgo presente, cambian al incorporar controles, por lo que no deben considerarse relaciones sólidas.

En conjunto, los resultados apuntan a que la inversión en criptomonedas se relaciona más claramente con la integración financiera digital y la educación superior que con el ingreso laboral o las preferencias de gasto consideradas en el análisis. Sin embargo, los modelos tienen un poder explicativo modesto y no incluyen todos los factores que pueden influir en esta decisión.

Es importante señalar que los resultados muestran asociaciones estadísticas y no relaciones de causa y efecto. La ENIF permite identificar qué características están relacionadas con la inversión declarada, pero no permite afirmar que una de ellas sea la causa directa de esa conducta.

## Verificación de los efectos marginales

Realizamos una comprobación numérica de los efectos marginales promedio, comparando los resultados analíticos con una aproximación basada en diferencias de probabilidades predichas.

Resultado reportado: Las 8 verificaciones realizadas fueron aprobadas, con diferencias muy pequeñas y por debajo de la tolerancia establecida. Tolerancia $10^{-5}$, diferencia máxima $1.30 \times 10^{-13}$ en `verificacion_AME.csv` Esto respalda que los efectos marginales se calcularon correctamente en los casos comprobados.

## Declaración de uso de inteligencia artificial

Debido a la cantidad de información y a la complejidad de la base de datos utilizada, recurrimos a herramientas de inteligencia artificial, específicamente ChatGPT y Gemini, como apoyo durante el desarrollo del proyecto.

En un primer momento, las utilizamos para solicitar recomendaciones sobre cómo organizar el análisis, construir algunas variables y plantear los procedimientos estadísticos. Después, para comprobar los procedimientos que se realizaron, revisar posibles errores y comparar distintas formas de resolver una misma tarea. Cuando obteniamos un resultado que considerabamos adecuado, volviamos a consultar las herramientas para revisar si el procedimiento y la interpretación eran consistentes.

Considero que la inteligencia artificial será una herramienta cada vez más presente en las actividades académicas y profesionales, y que probablemente se utilizará de manera cotidiana en muchos campos. Facilita tareas, además en ampliar las posibilidades para investigar, analizar información y resolver problemas. Ya existen ejemplos de problemas científicos que durante mucho tiempo fueron difíciles de resolver y en los que los avances de la inteligencia artificial han permitido lograr progresos importantes. Conforme estas herramientas mejoren, también aumentará el nivel de complejidad de los problemas que podremos abordar y de las habilidades que necesitaremos desarrollar.

Por eso, consideramos que lo importante es aprender a hacerlo de manera responsable, saber formular preguntas, revisar sus respuestas, comprobar los procedimientos y mantener el criterio propio. En este proyecto se utilizó como apoyo para aprender, verificar y mejorar el trabajo.

Probablemente nuestro trabajo tiene muchas deficiencias en cuanto a ejecución y planteamiento, sin embargo, consideramos que fue un reto usar esta base tan robusta a la hora de crear y considerar variables y la razón del por qué. A estas altura se junta todo el conocimiento de la carrera y nos hace cuestionarnos cual será el camino más eficiente a la hora de trabajar con los datos, dudando de lo visto en materias anteriores y dejando opciones que también las considerabamos viables, solo quedó confiar en nuestro proceso y tratar de aprender de esto. 

## Referencia

- INEGI y Comisión Nacional Bancaria y de Valores. Encuesta Nacional de Inclusión Financiera (ENIF) 2024. Microdatos, cuestionario y documentación oficial.