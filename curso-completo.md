# Matemática financiera

> La matemática del valor del dinero en el tiempo: interés y descuento simple, compuesto y continuo, la fuerza de interés, rentas ciertas constantes, fraccionadas, variables y continuas, amortización, bonos y empréstitos, duración e inmunización, títulos de capitalización y el cálculo de la tasa.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-matematica-financiera/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El precio del tiempo

Las formas de acumular y de descontar un capital, y la equivalencia entre todas ellas.

### 01. Interés simple y la función de acumulación

El interés que se calcula siempre sobre el capital inicial: la primera función de acumulación.

- Capital, tiempo, tasa e interés: los factores de una operación
- La función de acumulación a(t) y la de monto
- Interés simple: a(t) = 1 + it, una recta
- Interés simple exacto y ordinario: el año de 365 y de 360 días
- Valor actual a interés simple
- La ecuación de valor y la fecha focal

**Laboratorios**

- Línea de tiempo: arrastra un capital y la fecha focal y mira cómo cambian su valor final y su valor actual
- Mismo préstamo con año de 360 y de 365 días: mira la diferencia de interés según el plazo
- Calculadora de la ecuación de valor: plantea deudas y pagos, elige la fecha focal y mira cada término trasladado y la incógnita despejada
- Juego de predicción: a interés simple, ¿cambia el pago si mueves la fecha focal? Apuesta y compruébalo con la misma operación

**Prácticas**

- En Python, cuenta los días entre dos fechas con `datetime` y calcula el interés simple exacto y el ordinario. Qué observar: cuál es mayor y en qué proporción

**La idea clave:** Comparar dinero en fechas distintas exige llevarlo a una misma fecha con una función de acumulación.

### 02. Descuento simple y equivalencia de capitales

Descuento racional y comercial, la equivalencia de tasas y el vencimiento común y medio.

- Descontar: cobrar hoy un capital que vence después
- Descuento racional y descuento comercial
- Equivalencia entre la tasa de interés y la tasa de descuento simple
- Por qué el descuento comercial no es consistente para plazos largos
- Sustituir varios capitales por uno: vencimiento común
- Vencimiento medio

**Laboratorios**

- Mueve el plazo y la tasa y compara el descuento racional con el comercial hasta ver el valor descontado comercial volverse negativo
- Reemplaza tres pagarés por uno solo: arrastra la fecha y mira el monto equivalente
- Tasa de interés equivalente: mueve el plazo y mira subir la tasa de interés que equivale a una misma tasa de descuento comercial
- Vencimiento medio paso a paso: pondera cada fecha por su monto y mira dónde cae la fecha única

**Prácticas**

- Programa en Python la tasa de interés simple equivalente a una tasa de descuento comercial para varios plazos y grafícala. Qué observar: que la equivalencia depende del plazo

**La idea clave:** Dos tasas son equivalentes si producen el mismo valor, y a interés simple esa equivalencia depende del plazo.

### 03. Interés compuesto: tasas efectivas y nominales

El interés que gana interés: la exponencial discreta y las tasas que se convierten entre sí.

- Capitalizar: el interés se suma al capital
- a(t) = (1 + i)ᵗ y su característica fundamental: a(s + t) = a(s) a(t)
- Tasa efectiva y tasa nominal convertible m veces
- Equivalencia entre tasas efectivas y nominales
- Comparación con el interés simple: quién gana antes y después del primer período
- Valor actual y el factor de descuento v

**Laboratorios**

- Simple contra compuesto: mira las dos curvas de acumulación cruzarse en t = 1
- Mueve m de 1 a 365 y mira cómo crece la tasa efectiva para una misma nominal
- a(s + t) = a(s) a(t): parte un plazo en dos tramos y reinvierte; con interés compuesto el resultado no cambia, con simple sí
- Comparador de ofertas: varias tasas nominales con distinta capitalización convertidas a efectiva y ordenadas de mejor a peor
- Regla del 72: predice en cuántos años se duplica un capital y compáralo con el valor exacto para varias tasas

**Prácticas**

- Con NumPy, tabula la tasa efectiva equivalente a una nominal del 12 % para m = 1, 2, 4, 12, 365 y 10⁶. Qué observar: que se acerca a e^0,12 − 1

**La idea clave:** Una función de acumulación con a(s + t) = a(s) a(t) es necesariamente exponencial: eso es el interés compuesto.

### 04. Interés continuo y la fuerza de interés

El límite de capitalizar infinitas veces y la tasa instantánea δ(t) = a′(t)/a(t).

- El límite de (1 + i/m)ᵐ (el cálculo del límite está en Cálculo en una variable)
- La tasa continua y la equivalencia entre tasas efectivas, nominales y continua
- La fuerza de interés como derivada logarítmica
- Teorema: a(t) = exp(∫ δ(s) ds) (demostración)
- Fuerzas de interés variables
- Valor final y valor actual a fuerza de interés

**Laboratorios**

- Dibuja una fuerza de interés δ(t) con el ratón y mira la función de acumulación que produce
- El límite en vivo: aumenta m y mira (1 + i/m)ᵐ acercarse a la exponencial, con los dígitos que se van estabilizando
- La integral paso a paso: suma rectángulos bajo δ(t) y mira la exponencial de esa suma alcanzar a(t)
- Fuerza constante frente a fuerza creciente con el mismo valor final: compara las dos trayectorias de acumulación

**Prácticas**

- Con SymPy, integra una fuerza de interés δ(t) = 0,05 + 0,01 t y obtén a(t) cerrada; compárala con una integración numérica de `scipy.integrate.quad`. Qué observar: que coinciden

**La idea clave:** Toda función de acumulación se describe por su fuerza de interés, y se recupera integrándola.

### 05. Descuento compuesto y equivalencia de capitales a interés compuesto

La tasa de descuento, sus versiones nominal y continua, y las relaciones entre i, d, v y δ.

- La tasa de descuento d y el descuento a una tasa de interés
- Tasa nominal de descuento d⁽ᵐ⁾ y tasa continua
- Las identidades d = iv, d = 1 − v y δ = −ln v
- Equivalencia entre tasas de interés y de descuento compuestos
- Vencimiento común y vencimiento medio a interés compuesto
- La ecuación de valor a interés compuesto y su independencia de la fecha focal (demostración)

**Laboratorios**

- Mueve i y mira en una misma gráfica i, i⁽ᵐ⁾, δ, d⁽ᵐ⁾ y d ordenados de mayor a menor
- Vencimiento medio: compara la aproximación aritmética con el valor exacto a interés compuesto
- Identidades a la vista: mueve i y mira d = iv, d = 1 − v y δ = −ln v cumplirse a la vez en tres medidores
- Fecha focal a interés compuesto: arrastra la fecha y comprueba que la ecuación de valor da la misma incógnita en cualquier punto

**Prácticas**

- Comprueba numéricamente en Python la cadena i > i⁽ᵐ⁾ > δ > d⁽ᵐ⁾ > d para varias tasas. Qué observar: que las cinco convergen a δ cuando i tiende a cero

**La idea clave:** A interés compuesto, una ecuación de valor da el mismo resultado sea cual sea la fecha focal.

## Parte 2 · Rentas ciertas

Sucesiones de pagos: su valor actual y final, constantes, fraccionadas, variables y continuas.

### 06. Rentas ciertas constantes

Vencidas y anticipadas, inmediatas y diferidas, temporales y perpetuas: todas son series geométricas.

- Definición y clasificación de las rentas
- Valor actual y final de la renta vencida: aₙ y sₙ (la suma geométrica está en Sucesiones y series)
- La renta anticipada: äₙ = (1 + i) aₙ
- Rentas diferidas
- Perpetuidades
- Relaciones entre los símbolos y su lectura en la línea de tiempo

**Laboratorios**

- Línea de tiempo de pagos: arrastra la fecha de valoración y mira pasar de aₙ a äₙ, a sₙ y a una renta diferida
- Alarga n y mira cómo aₙ se acerca a la perpetuidad 1/i
- La renta como suma geométrica: mira los términos vᵏ apilarse uno a uno y la fórmula cerrada de aₙ aparecer al lado
- Calculadora con pasos: fija el valor actual, la tasa y el plazo y mira cómo se despeja la cuota

**Prácticas**

- Calcula con `numpy_financial.pv` el valor actual de una renta y compáralo con la fórmula cerrada programada a mano. Qué observar: la convención de signos de la librería

**La idea clave:** Una renta es una serie geométrica de valores actuales, y casi todas sus fórmulas salen de sumarla.

### 07. Rentas fraccionadas y rentas continuas

Pagos más frecuentes que la tasa, y el límite de pagos que fluyen sin interrupción.

- Pagos m veces al año con tasa anual efectiva o nominal
- Los símbolos a⁽ᵐ⁾ y ä⁽ᵐ⁾ y su relación con aₙ
- Pagos y capitalización de distinta frecuencia
- La renta continua āₙ como integral
- Relación āₙ = (i/δ) aₙ y su lectura

**Laboratorios**

- Mueve m y mira el valor de la renta fraccionada acercarse a la continua
- Pagos mensuales con tasa efectiva o nominal: cambia la convención y mira la cuota mensual y la tasa mensual equivalente
- Frecuencias distintas: elige la frecuencia de pago y la de capitalización y mira la tasa equivalente que las concilia en la línea de tiempo
- āₙ = (i/δ) aₙ: mueve i y mira el cociente i/δ y la distancia entre la renta continua y la anual

**Prácticas**

- Con `scipy.integrate.quad`, integra v^t de 0 a n y compáralo con (1 − vⁿ)/δ. Qué observar: que coinciden y cuánto se separan de aₙ

**La idea clave:** Una renta continua es una integral, y la mayoría de sus fórmulas son las discretas con i cambiada por δ.

### 08. Rentas variables y el cálculo de diferencias finitas

Pagos en progresión aritmética y geométrica, discretos y continuos, y la herramienta que los suma.

- Rentas en progresión aritmética: (Ia)ₙ y (Da)ₙ
- Rentas en progresión geométrica y la tasa ajustada
- Rentas variables fraccionadas
- Rentas variables continuas: (Īā)ₙ
- Diferencias finitas: los operadores Δ y E y la suma por partes
- Calcular rentas variables con diferencias finitas (demostración de (Ia)ₙ)

**Laboratorios**

- Elige pagos crecientes, decrecientes o geométricos y mira las barras de pagos y su valor actual
- Suma por partes: mira cómo la fórmula de (Ia)ₙ se arma paso a paso
- Renta geométrica: sube la tasa de crecimiento hasta igualar la de interés y mira la tasa ajustada llegar a cero
- Operadores Δ y E: aplícalos a una sucesión que escribes y mira formarse la tabla de diferencias

**Prácticas**

- Deduce (Ia)ₙ con SymPy usando `summation` y compárala con la fórmula del capítulo. Qué observar: que la forma simplificada es (äₙ − nvⁿ)/i

**La idea clave:** Una renta variable se reduce a rentas constantes con la suma por partes, como una integral por partes discreta.

## Parte 3 · Deudas y valores

Préstamos que se amortizan, bonos que se valoran y la sensibilidad de esos valores a la tasa.

### 09. Sistemas de amortización

Cuota nivelada, cuota de capital constante, cuotas en progresión y fondo de amortización.

- Saldo, interés y amortización en cada período
- Cuota financiera nivelada (sistema francés)
- Cuota variable con amortización constante (sistema alemán)
- Cuota variable en progresión aritmética
- Método del fondo de amortización
- Saldo prospectivo y retrospectivo: dos fórmulas que coinciden (demostración)
- El cuadro de amortización

**Laboratorios**

- Mueve tasa, plazo y sistema y mira el cuadro de amortización y el reparto entre interés y capital en cada cuota
- Mismo préstamo, tres sistemas: compara el total de intereses pagados
- Saldo prospectivo y retrospectivo: elige un período y mira las dos fórmulas llegar al mismo saldo
- Fondo de amortización frente a sistema francés: cambia la tasa del fondo y mira cuándo conviene cada uno
- Abono extraordinario: adelanta un pago y compara reducir la cuota con reducir el plazo

**Prácticas**

- Construye en `pandas` el cuadro de amortización de un préstamo francés con `numpy_financial.pmt`, `ipmt` y `ppmt`. Qué observar: que el saldo final es cero y que la suma de las amortizaciones es el capital

**La idea clave:** El saldo de una deuda es el valor actual de lo que falta pagar, o lo prestado acumulado menos lo pagado acumulado.

### 10. Empréstitos y bonos: precio, rendimiento y fórmula de Makeham

Cuánto vale un bono, qué rendimiento ofrece y cómo se arma una emisión.

- Préstamos y empréstitos: públicos y privados
- El precio de un bono como valor actual de cupones y reembolso
- La fórmula de Makeham (demostración)
- Bonos con prima y con descuento: la amortización de la prima
- Precio entre fechas de cupón: precio sucio y precio limpio
- Determinación de la tasa de rendimiento
- Nuda propiedad y usufructo
- Precio de una emisión de bonos

**Laboratorios**

- Mueve la tasa de mercado alrededor de la tasa de cupón y mira el bono pasar de prima a descuento
- Precio sucio y limpio a lo largo de un año: mira el diente de sierra del sucio
- Makeham paso a paso: descompón el precio en el valor actual del reembolso y el de los cupones y mira armarse la fórmula
- Amortización de la prima: mira el valor en libros del bono acercarse cupón a cupón al valor de reembolso
- Nuda propiedad y usufructo: mueve la tasa y mira cómo se reparte el precio entre los dos

**Prácticas**

- Calcula con `scipy.optimize.brentq` el rendimiento al vencimiento de un bono dado su precio. Qué observar: que al reponer ese rendimiento en la fórmula se recupera el precio

**La idea clave:** El precio de un bono y su rendimiento son la misma información: uno es el valor actual, el otro la tasa que lo produce.

### 11. Empréstitos seriados y con sorteo: cuadros de amortización y vida de un bono

Emisiones que se reembolsan por series o por lotes, y la probabilidad de que un título salga en cada sorteo.

- Empréstitos seriados y con lotes
- Formas de reembolso y sorteos
- Construcción del cuadro de amortización de títulos
- Probabilidad de que un título se amortice en cada sorteo
- Vida probable, vida media y vida matemática de un bono

**Laboratorios**

- Simula los sorteos de una emisión y mira la distribución del año de reembolso de un título
- Cuadro de amortización de títulos: cambia el número de títulos y la anualidad y mira cuántos se sortean cada año con el redondeo
- Vida probable, media y matemática: mira las tres sobre la distribución del año de reembolso y cuál de ellas depende de la tasa
- Empréstito con lotes: agrega premios a los sorteos y mira cambiar el precio de emisión y el rendimiento

**Prácticas**

- Simula en NumPy diez mil emisiones con sorteo y estima la vida media de un título. Qué observar: que coincide con la fórmula del cuadro de amortización

**La idea clave:** En un empréstito por sorteo, el plazo de cada título es aleatorio y sus vidas probable, media y matemática lo resumen.

### 12. Duración, convexidad e inmunización

Cuánto cambia el valor de un flujo cuando cambia la tasa, y cómo proteger un balance de ese cambio.

- Sensibilidad del valor actual a la tasa: la derivada
- Duración de Macaulay y duración modificada
- Convexidad y la aproximación de segundo orden
- Inmunización de Redington: activos y pasivos con igual duración y mayor convexidad (demostración)
- Inmunización completa
- Los límites: tasa plana y desplazamientos paralelos (las curvas de tasas están en Finanzas cuantitativas)

**Laboratorios**

- Mueve la tasa y compara el precio exacto con la aproximación de duración y con la de duración y convexidad
- Ajusta dos activos para cubrir un pasivo y mira si el excedente queda positivo ante cualquier cambio de tasa
- La duración como centro de gravedad: mira los flujos como pesos sobre la línea de tiempo y el punto de equilibrio moverse con la tasa
- Contraejemplo de Redington: con un cambio de tasas que no es paralelo, mira el excedente inmunizado volverse negativo

**Prácticas**

- Calcula con NumPy la duración y la convexidad de un bono y compara la variación de precio estimada con la exacta para cambios de ±1 % y ±3 %. Qué observar: dónde la aproximación lineal deja de servir

**La idea clave:** La duración es la elasticidad del valor respecto a la tasa, y casar duraciones protege contra cambios pequeños.

## Parte 4 · Capitalización, depreciación y tasas

Planes de ahorro con reservas, la pérdida de valor de los activos y el cálculo de la tasa de una operación.

### 13. Títulos de capitalización: primas, reservas y rescate

Planes de ahorro a plazo con primas periódicas, su reserva matemática y lo que se devuelve si se cancelan.

- Qué es un título de capitalización
- Primas anuales y fraccionadas, puras y comerciales
- La reserva matemática: método prospectivo
- Método retrospectivo y su equivalencia con el prospectivo (demostración)
- Método de recurrencia
- Valores de rescate y de rescisión

**Laboratorios**

- Mueve la prima y el plazo y mira crecer la reserva año a año por los dos métodos
- Prima pura y comercial: agrega los recargos y mira la diferencia acumularse en la línea de tiempo
- Recurrencia de la reserva: avanza año a año y mira la reserva anterior más la prima, con su interés, dar la reserva siguiente
- Rescate: cancela el título en el año que elijas y compara el valor de rescate con la reserva

**Prácticas**

- Calcula en Python la reserva de un título por recurrencia y por el método prospectivo. Qué observar: que coinciden en cada año

**La idea clave:** La reserva es lo que la entidad debe tener hoy para cumplir mañana: lo prometido menos lo que falta cobrar.

### 14. Depreciación, intereses variables y el cálculo de la tasa

Métodos de depreciación, operaciones de corto plazo y cómo se despeja la tasa de una operación.

- Depreciación: línea recta, suma de dígitos, saldo decreciente y fondo de amortización
- Intereses variables a lo largo de la operación
- Créditos a corto plazo y operaciones de fideicomiso
- La tasa interna de retorno como raíz de un polinomio
- Existencia y unicidad: la regla de los signos de Descartes y el criterio de Norstrøm
- Bisección y Newton-Raphson para la tasa (el análisis de convergencia está en Análisis numérico)
- La tasa de costo efectivo de un crédito con comisiones

**Laboratorios**

- Compara los cuatro métodos de depreciación sobre el mismo activo: mira el valor en libros año a año
- Newton-Raphson en vivo sobre el valor actual neto: mueve el punto de partida y mira las iteraciones
- Flujos con varios cambios de signo: mira aparecer dos tasas internas
- Intereses variables: dibuja una tasa distinta por tramo y mira la acumulación por trozos
- Costo efectivo: agrega comisiones y gastos iniciales a un crédito y mira la tasa de costo efectivo separarse de la nominal

**Prácticas**

- Calcula la tasa interna de unos flujos con `numpy_financial.irr` y con `scipy.optimize.newton`. Qué observar: que en flujos con dos cambios de signo cada método puede devolver una raíz distinta

**La idea clave:** Despejar la tasa es resolver una ecuación polinómica, y no siempre tiene una sola solución.
