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

---

# Interés simple y la función de acumulación

*Un dólar de hoy no vale lo mismo que un dólar de dentro de cuatro meses, y por eso no se pueden sumar ni comparar montos que están en fechas distintas. Este capítulo construye la herramienta que lo resuelve: la **función de acumulación** $a(t)$, que dice en cuánto se convierte una unidad después de $t$ años. Con ella se define el interés simple, $a(t)=1+it$, y se demuestra que es la única forma de ganar el mismo interés en cualquier tramo de igual duración. Se cuentan los días con el año de 365 y con el de 360, se lleva un pago al pasado con el valor actual y se plantea la ecuación de valor. Allí aparece la sorpresa del interés simple: la respuesta depende de la fecha en que se comparan los pagos, y un contraejemplo numérico y un teorema dicen cuándo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toda operación financiera mueve dinero entre fechas distintas: se recibe un préstamo hoy y se devuelve dentro de cuatro meses, se cobra una factura a noventa días, se ahorra para pagar una matrícula. El dinero que está en fechas distintas no se puede sumar directamente, igual que no se suman metros con litros. Este capítulo da la primera herramienta para convertirlos a la misma unidad: una función que lleva el dinero de una fecha a otra.

**Observación 1.1** (Las finanzas de Emilia). **Emilia Tobar**, de 34 años, es diseñadora independiente y clienta de **Banco Ejemplo**. Su hija **Lara** tiene 8 años en 2027. El 1 de marzo de 2027 Emilia necesita dinero para comprar equipo antes de entregar un proyecto grande, y pide un **crédito puente** (*bridge loan*, un préstamo corto que cubre el tiempo hasta un cobro) de 5 000 dólares al 15 % de interés simple anual, que devolverá el 29 de junio de 2027. Este hilo la acompaña en todo el curso, siempre en dólares: del crédito puente pasa a un descuento de facturas, un ahorro para la universidad de Lara, una hipoteca y un bono. Todos los personajes y las cifras son ficticios.

## Capital, tiempo, tasa e interés: los factores de una operación

> **Imagínalo así.** Piensa en alquilar una bicicleta. Pagas un precio por cada día y por cada bicicleta: dos bicicletas durante tres días cuestan seis veces el precio de un día. El interés es el alquiler del dinero: depende de cuánto dinero se presta, durante cuánto tiempo y a qué precio por unidad de tiempo.

En una operación de interés intervienen cuatro cantidades. El **capital** (*principal*), $C$, es el dinero que se presta o se invierte al comienzo. El **tiempo** (*term*), $t$, es lo que dura la operación, medido en años o en fracciones de año. La **tasa de interés** (*interest rate*), $i$, es el precio del dinero por unidad de tiempo: el 15 % anual significa 15 centavos por cada dólar y por cada año. El **interés** (*interest*), $I$, es lo que se paga por el uso del dinero, y el **monto** o **valor final** (*accumulated value*), $M$, es el capital más su interés, lo que se devuelve al final.

**Definición 1.2** (interés y monto). Si se presta un capital $C$ durante $t$ años a la tasa anual $i$ y el interés es proporcional al capital, al tiempo y a la tasa, el **interés** es

$$
I=C\,i\,t\qquad\text{y el monto es}\qquad M=C+I=C\,(1+i\,t).\tag{1.1}
$$

La tasa y el tiempo deben estar en la misma unidad: una tasa anual se multiplica por años, una mensual por meses.

*Diagrama: **Los cuatro factores de una operación.** El 1-3-2027, hoy, Emilia recibe un capital $C=5\,000$ (barra hacia arriba: lo que ella recibe sube y lo que paga baja). Pasan 120 días a la tasa del 15 % anual; el 29-6-2027 paga el monto $M=5\,246{,}58$, que son los 5 000 más un interés $I=246{,}58$. Las dos fórmulas del centro resumen la figura.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-1))

El tiempo es la pieza que más errores causa, porque rara vez viene en años. Un plazo de 120 días es $120/365$ de año, o $120/360$, según la convención (la cuarta sección). Un plazo de seis meses es $6/12=0{,}5$ años. La regla práctica: antes de multiplicar, la unidad de la tasa y la del tiempo tienen que coincidir.

**Ejemplo 1.3** (el crédito puente de Emilia). Del 1-3-2027 al 29-6-2027 pasan 120 días. Con el año de 365 días, $t=120/365$ y

$$
I=5\,000\cdot0{,}15\cdot\tfrac{120}{365}=246{,}58,\qquad M=5\,246{,}58.
$$

Con el año de 360 días, $t=120/360=1/3$ y el interés es $250{,}00$. La diferencia de $3{,}42$ dólares es la razón de la cuarta sección.

> **Laboratorio interactivo: Línea de tiempo: arrastra un capital y la fecha focal y mira cómo cambian su valor final y su valor actual**
>
> Un capital está en una fecha, que arrastras con la flecha azul, y la fecha focal es la línea naranja punteada, que también arrastras (o mueves con los deslizadores). La curva muestra cuánto vale ese capital en cada fecha: una recta hacia adelante y una curva que baja hacia atrás. Con los datos de Emilia (5 000 en el día 0, focal en el día 120) la lectura da $5\,246{,}58$. Mueve primero la fecha del capital hasta pasar la focal y mira cómo el valor final se convierte en valor actual.
>
> Arrastra con el ratón o con el dedo la flecha del capital o la línea de la fecha focal; con el teclado usa los deslizadores. Año de 365 días.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-1

## La función de acumulación a(t) y la de monto

Cada modelo de interés responde la misma pregunta: si hoy se invierte 1 dólar, ¿cuánto hay dentro de $t$ años? Esa respuesta, como función de $t$, es todo lo que hace falta saber del modelo.

**Definición 1.4** (función de acumulación). Una **función de acumulación** (*accumulation function*) es una función $a:[0,\infty)\to\mathbb R$ con $a(0)=1$ y creciente. $a(t)$ es el valor en el instante $t$ de una unidad invertida en el instante 0. Para un capital inicial $A(0)$ cualquiera, la **función de monto** (*amount function*) es

$$
A(t)=A(0)\,a(t).\tag{1.2}
$$

Las dos condiciones tienen una razón. $a(0)=1$ dice que en el instante cero no se ha ganado nada. Que $a$ sea creciente dice que el dinero invertido no se encoge, algo razonable cuando el interés es positivo. Nada más se exige: la forma de $a$ la elige el modelo, como muestra la figura.

*Diagrama: **Tres funciones de acumulación.** Todas empiezan en $a(0)=1$ y crecen. La recta suma lo mismo cada año. La convexa suma cada vez más, porque el interés gana interés (el modelo compuesto del [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html)). La cóncava suma cada vez menos. El eje derecho traduce $a(t)$ a monto $A(t)$ para un capital de 5 000.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-2))

Con la función de monto se mide lo que pasa en cada período. El **interés del período** $n$, de $t=n-1$ a $t=n$, es lo que sube el monto en ese año, y la **tasa efectiva del período** es ese interés relativo al monto con que empezó.

**Definición 1.5** (interés y tasa efectiva del período n). Para $n=1,2,3,\dots$, el **interés del período** $n$ es $I_n=A(n)-A(n-1)$, y la **tasa efectiva del período** (*effective rate of interest for the period*) es

$$
i_n=\frac{I_n}{A(n-1)}=\frac{a(n)-a(n-1)}{a(n-1)}=\frac{a(n)}{a(n-1)}-1.\tag{1.3}
$$

Observa que $i_n$ no depende del capital: el cociente $a(n)/a(n-1)$ solo mira la función de acumulación.

*Diagrama: **La escalera de montos.** Con $A(0)=5\,000$ y montos $5\,600$; $6\,300$; $7\,200$ y $8\,400$, el interés de cada período es lo que sube un escalón ($600$; $700$; $900$; $1\,200$) y la tasa del período lo divide por el monto con que empezó el escalón: $12$ %; $12{,}5$ %; $14{,}29$ % y $16{,}67$ %. Una función convexa tiene tasas del período que suben.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-3))

## Interés simple: a(t) = 1 + it, una recta

El modelo más sencillo es el que paga el mismo interés cada año por cada dólar invertido.

**Definición 1.6** (interés simple). En el **interés simple** (*simple interest*) con tasa $i>0$, la función de acumulación es

$$
a(t)=1+i\,t,\qquad t\ge0,\tag{1.4}
$$

y la de monto, $A(t)=A(0)(1+it)$: una recta que sale de $(0,1)$ con pendiente $i$.

Un dólar crece $i$ centavos por cada año que pasa, y el interés ganado nunca se vuelve a invertir: solo el capital original produce intereses. De ahí el nombre.

*Diagrama: **El monto del crédito puente es una recta.** $A(t)=5\,000(1+0{,}15\,t)$ sube $750$ dólares por cada año. A los 120 días, con año de 365, vale $5\,246{,}58$ (punto naranja). La pendiente $C\cdot i=750$ es el interés de cada año.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-4))

**Proposición 1.7** (intereses y tasas del interés simple). Con $a(t)=1+it$ y $A(0)=C$: (a) el interés de cualquier tramo de $s$ a $s+t$ es $C\,i\,t$, sin importar $s$; en particular $I_n=C\,i$ para todo $n$; (b) la tasa efectiva del período $n$ es

$$
i_n=\frac{i}{1+i(n-1)},\tag{1.5}
$$

que decrece con $n$ y tiende a 0.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-in-simple).** (a) $A(s+t)-A(s)=C\bigl(1+i(s+t)\bigr)-C(1+is)=C\,i\,t$. Con $s=n-1$ y $t=1$ sale $I_n=Ci$. (b) Por [(1.3)](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#eq:mf01-in), $i_n=\dfrac{Ci}{C(1+i(n-1))}$, y el denominador crece con $n$ porque $i>0$. Cuando $n\to\infty$ el denominador tiende a infinito y $i_n\to0$. $\blacksquare$

∎

Esto es la paradoja del interés simple: el interés en dólares es constante, pero como el capital sobre el que se mide va subiendo (el monto crece), la tasa efectiva baja. Con 5 000 al 15 % el primer año rinde el 15 %, el segundo el $13{,}04$ %, el tercero el $11{,}54$ %, y el octavo el $7{,}32$ %.

*Diagrama: **Mismo interés, tasa que baja.** A la izquierda, el interés de cada año es $750$ dólares. A la derecha, la tasa efectiva del año $n$, $i/(1+i(n-1))$, cae de $15$ % en el primero a $7{,}32$ % en el octavo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-5))

Una pregunta natural es por qué esta función y no otra. La respuesta es que el interés simple es la única función de acumulación que paga lo mismo por un tramo de cierta duración, sin importar cuándo empiece.

**Proposición 1.8** (caracterización del interés simple). Sea $a$ una función de acumulación (creciente, con $a(0)=1$). Si el interés de un tramo solo depende de su duración, es decir, si existe $g$ con $a(s+t)-a(s)=g(t)$ para todo $s,t\ge0$, entonces $a(t)=1+it$ con $i=a(1)-1$.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-caracterizacion).** Sea $h(t)=a(t)-1$. Con $s=0$, $g(t)=a(t)-a(0)=h(t)$, así que la hipótesis dice $a(s+t)-a(s)=h(t)$. Restando 1 en los dos lados, $h(s+t)=h(s)+h(t)$ para todo $s,t\ge0$: $h$ es **aditiva** (*additive*: la imagen de una suma es la suma de las imágenes).

*Racionales.* Por inducción, $h(nt)=n\,h(t)$ para todo entero $n\ge1$. Con $t=1/m$ resulta $h(1)=m\,h(1/m)$, o sea $h(1/m)=h(1)/m$, y de nuevo $h(p/m)=p\,h(1/m)=(p/m)\,h(1)$. Para todo racional $q\ge0$, $h(q)=q\,h(1)$.

*Reales.* Como $a$ es creciente, $h$ también. Dado $t\ge0$ real y dos racionales $q_1\le t\le q_2$, la monotonía da $q_1h(1)=h(q_1)\le h(t)\le h(q_2)=q_2h(1)$. Haciendo que $q_1$ y $q_2$ se acerquen a $t$, el único valor posible es $h(t)=t\,h(1)$.

Entonces $a(t)=1+h(1)\,t=1+it$, con $i=h(1)=a(1)-1$. $\blacksquare$

∎

*Diagrama: **Cada paso de la demostración.** De la hipótesis (el interés de un tramo no depende de cuándo empieza) se pasa a una función aditiva, de ahí a los racionales, de ahí a los reales con la monotonía y se llega a la recta. Abajo, el recíproco, inmediato.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-6))

El argumento es el mismo que más adelante, con productos en lugar de sumas, caracteriza al interés compuesto como la única función con $a(s+t)=a(s)\,a(t)$; el [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) lo demuestra.

> **Laboratorio interactivo: Mismo préstamo con año de 360 y de 365 días: mira la diferencia de interés según el plazo**
>
> Capital, tasa y plazo en días. Arriba, el interés simple con año de 365 (azul) y de 360 (naranja, discontinuo) en función del plazo: casi se pegan. Abajo, la diferencia agrandada. Con los datos de Emilia (5 000, 15 %, 120 días) la lectura da $246{,}58$ y $250{,}00$. Cambia el plazo y comprueba que el cociente entre los dos intereses nunca cambia.
>
> Las dos rectas casi se tocan; la gráfica de abajo agranda la diferencia. Plazo de ejemplo: del 1-3-2027 al 29-6-2027 son 120 días.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-2

## Interés simple exacto y ordinario: el año de 365 y de 360 días

La fórmula $I=Cit$ pide $t$ en años, pero casi todos los plazos se pactan en días entre dos fechas. Para convertirlos hay que decidir dos cosas: cuántos días hay entre las fechas y de cuántos días es el año.

**Definición 1.9** (interés exacto y ordinario). Sea $n$ el número de días de la operación. El **interés exacto** (*exact simple interest*) usa los días reales y el año de 365 días: $I_{\text{ex}}=C\,i\,n/365$. El **interés ordinario** (*ordinary simple interest*, también «regla del banquero», *banker's rule*) usa los días reales y el año comercial de 360 días: $I_{\text{ord}}=C\,i\,n/360$.

Hay una tercera convención muy usada, la **30/360** (*30/360 day count*): cada mes vale 30 días, así que del 1-3 al 29-6 hay $3\cdot30+28=118$ días sobre 360. Para el crédito de Emilia da $245{,}83$.

*Diagrama: **Contar los días y elegir el año.** Arriba, del 1 de marzo al 29 de junio de 2027 hay $30+30+31+29=120$ días reales. Abajo, el interés del crédito de Emilia con tres convenciones: real/365 ($246{,}58$), 30/360 ($245{,}83$) y real/360 ($250{,}00$).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-7))

La relación entre las dos primeras no depende de los datos.

**Proposición 1.10** (ordinario y exacto). Para los mismos $C$, $i$ y $n$, $\;I_{\text{ord}}=\dfrac{365}{360}I_{\text{ex}}=\dfrac{73}{72}I_{\text{ex}}$. La diferencia es $I_{\text{ord}}-I_{\text{ex}}=C\,i\,n\left(\dfrac1{360}-\dfrac1{365}\right)=\dfrac{C\,i\,n}{26\,280}$.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-exacto-ordinario).** El cociente es $\dfrac{Cin/360}{Cin/365}=\dfrac{365}{360}=\dfrac{73}{72}$, porque $365=5\cdot73$ y $360=5\cdot72$. Y $\dfrac1{360}-\dfrac1{365}=\dfrac{365-360}{360\cdot365}=\dfrac{5}{131\,400}=\dfrac1{26\,280}$. $\blacksquare$

∎

El interés ordinario siempre supera al exacto en $1/72$, el $1{,}39$ %. Para el crédito de Emilia: $246{,}58\cdot\frac{73}{72}=250{,}00$ y la diferencia es $5\,000\cdot0{,}15\cdot120/26\,280=3{,}42$. Esa regla de tres es la razón por la que, entre dos bancos con la misma tasa nominal, cobra más quien usa el año de 360.

*Diagrama: **Cuánto más cobra el año de 360.** A la izquierda, el cociente fijo $73/72=1{,}0139$. A la derecha, la diferencia en dólares sobre 5 000 al 15 %, que crece con el plazo ($0{,}86$ a 30 días, $3{,}42$ a 120, $10{,}27$ a 360): la proporción no cambia, la cantidad sí.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-8))

> **En la práctica.** **Quién usa cada convención.** Un **sistema de tesorería** (*treasury system*) o un **core bancario** (*core banking*, el sistema central que lleva las cuentas) calcula cada noche el **interés devengado** (*accrued interest*, el ganado día a día aunque aún no se pague) de cada cuenta como saldo por tasa por días sobre la base que dice el contrato. Las bases más comunes se llaman *actual/365*, *actual/360* y *30/360*, y la biblioteca QuantLib las ofrece como contadores de días (`ql.Actual365Fixed`, `ql.Actual360`, `ql.Thirty360`). Las hojas de cálculo traen `DIAS` (*DAYS*), `DIAS360` (*DAYS360*) y `FRAC.AÑO` (*YEARFRAC*, con un argumento de base que elige la convención). La normativa de protección al consumidor financiero de cada país suele exigir informar el costo del crédito con una base definida, y por eso un simulador de la banca en línea suele mostrar «base 360» o «base 365» entre sus supuestos.

### Práctica (en la terminal): Cuenta los días con `datetime` y compara el interés exacto y el ordinario

Vas a crear la carpeta de trabajo de todo el curso, `matematica-financiera`, con su entorno virtual de Python, y a programar el crédito puente de Emilia. Necesitas Python 3.10 o más reciente. Los demás capítulos reutilizan esta carpeta.

1. Crea la carpeta, el entorno virtual y las bibliotecas del curso (NumPy, `numpy-financial`, SciPy, SymPy, Matplotlib y pandas):

```
# Windows
mkdir $HOME\matematica-financiera
cd $HOME\matematica-financiera
python -m venv .venv
.venv\Scripts\activate
pip install numpy numpy-financial scipy sympy matplotlib pandas

# macOS y Linux
mkdir ~/matematica-financiera
cd ~/matematica-financiera
python3 -m venv .venv
source .venv/bin/activate
pip install numpy numpy-financial scipy sympy matplotlib pandas
```

Si PowerShell bloquea `.venv\Scripts\activate` por la política de ejecución de scripts, corre antes `Set-ExecutionPolicy -Scope Process RemoteSigned`, que solo vale para esa ventana.

2. Guarda este programa como `interes_simple.py` dentro de `matematica-financiera`:

```
"""Interés simple exacto y ordinario del crédito puente de Emilia (US$ 5 000 al 15 % simple).

Uso: python interes_simple.py
"""
from datetime import date

import matplotlib.pyplot as plt

capital, tasa = 5000.0, 0.15
inicio, fin = date(2027, 3, 1), date(2027, 6, 29)
dias = (fin - inicio).days  # días reales entre las dos fechas

exacto = capital * tasa * dias / 365      # año de 365 días
ordinario = capital * tasa * dias / 360   # año de 360 días, con los días reales
print(f"Días entre {inicio} y {fin}: {dias}")
print(f"Interés exacto (365):    {exacto:9.2f}   monto {capital + exacto:9.2f}")
print(f"Interés ordinario (360): {ordinario:9.2f}   monto {capital + ordinario:9.2f}")
print(f"Diferencia: {ordinario - exacto:.2f}   cociente: {ordinario / exacto:.4f}   (365/360 = {365 / 360:.4f})")

# La misma comparación para otros plazos
plazos = list(range(30, 361, 30))
dif = [capital * tasa * n * (1 / 360 - 1 / 365) for n in plazos]
for n, d in zip(plazos, dif):
    print(f"{n:4d} días: el año de 360 cobra {d:5.2f} más")

fig, (a, b) = plt.subplots(1, 2, figsize=(9, 3.6))
a.bar(["exacto\n(365)", "ordinario\n(360)"], [exacto, ordinario], color=["#2a4fd6", "#d4492f"])
a.set_ylim(240, 252)
a.set_title(f"Interés a {dias} días (US$)")
b.bar([str(n) for n in plazos], dif, color="#d4492f")
b.set_title("Cuánto más cobra el año de 360 (US$)")
b.set_xlabel("plazo en días")
plt.tight_layout()
plt.savefig("interes_simple.png", dpi=120)
plt.show()
```

3. Ejecútalo:

```
python interes_simple.py
```

4. Mira la terminal y la figura `interes_simple.png`.

**Qué observar:** `datetime` resta las dos fechas y da 120 días. El interés exacto es $246{,}58$ y el ordinario $250{,}00$: el ordinario es mayor, y el cociente $1{,}0139$ es exactamente $365/360$. En la lista de plazos, la diferencia crece con el plazo ($0{,}86$ a 30 días, $10{,}27$ a 360) pero siempre es el $1{,}39$ % del interés exacto.

## Valor actual a interés simple

Hasta ahora se pregunta cuánto vale hoy un capital en el futuro. La pregunta contraria es igual de frecuente: cuánto vale hoy un monto que se recibirá dentro de $t$ años.

**Definición 1.11** (valor actual a interés simple). El **valor actual** (*present value*) a interés simple de un monto $M$ que se paga dentro de $t$ años, con tasa $i$, es el capital $C$ que invertido hoy lo produce:

$$
C=\frac{M}{1+i\,t}.\tag{1.6}
$$

Es la función inversa de la acumulación: $1/a(t)$ es el valor actual de una unidad.

Se llega despejando $C$ de $M=C(1+it)$. Para Emilia, $M=5\,246{,}58$ dentro de 120 días al 15 % (año de 365) tiene valor actual

$$
\frac{5\,246{,}58}{1+0{,}15\cdot120/365}=\frac{5\,246{,}58}{1{,}049315}=5\,000{,}00.
$$

El valor actual de un dólar, $1/(1+it)$, es una hipérbola: baja deprisa al principio y cada vez más despacio, y no llega nunca a cero. El [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html) la contrasta con otra manera de «descontar» que sí puede llegar a cero.

*Diagrama: **El valor actual y el camino que se toma.** A la izquierda, el valor actual de 1 000 dólares al 15 %: $869{,}57$ a un año, $769{,}23$ a dos, $689{,}66$ a tres. A la derecha, una advertencia: llevar 1 000 un año adelante (1 150) y luego otro año más (1 322,50) no da lo mismo que llevarlos de golpe dos años (1 300).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-9))

Ese contraste de la derecha es una consecuencia del interés simple que hay que entender bien, porque explica la última sección.

**Proposición 1.12** (el interés simple no se compone). Para $i>0$, trasladar un capital dos veces, de 0 a $s$ y de $s$ a $s+t$, da más que trasladarlo de una vez: $(1+is)(1+it)>1+i(s+t)$.

**Demostración · [Proposición 1.12](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-no-transitiva).** Se desarrolla: $(1+is)(1+it)=1+i(s+t)+i^2st$, y $i^2st>0$ si $i,s,t>0$. $\blacksquare$

∎

Dicho de otra forma, «ser equivalentes» a interés simple (valer lo mismo) no es transitivo: 1 000 hoy son equivalentes a 1 150 en un año, y 1 150 en un año a 1 322,50 en dos, pero 1 000 hoy no son equivalentes a 1 322,50 en dos años. Para medir el traslado de un pago hay que decir siempre a qué fecha se lleva.

## La ecuación de valor y la fecha focal

Un deudor suele querer reemplazar varias deudas por un solo pago en otra fecha. Eso es posible si el pago nuevo **vale lo mismo** que las deudas, y para comparar hay que llevarlo todo a una fecha común.

**Definición 1.13** (ecuación de valor y fecha focal). Una **ecuación de valor** (*equation of value*) iguala el valor de un conjunto de pagos al de otro, comparados en una misma fecha, la **fecha focal** (*focal date*, también «fecha de comparación»). Para llevar un pago $P$ desde su fecha $t$ hasta la focal $F$, a distancia $d=|F-t|$ en años, a interés simple: si $F\ge t$, su valor es $P(1+i\,d)$; si $F<t$, es $P/(1+i\,d)$.

El procedimiento tiene cinco pasos: dibuja la línea de tiempo con cada pago; elige la fecha focal; traslada cada pago a esa fecha con su distancia; iguala el valor de lo que se paga con el de lo que se recibe; despeja la incógnita.

**Ejemplo 1.14** (las deudas de Emilia). Emilia debe 2 000 dólares dentro de 3 meses y 3 000 dentro de 9 meses. Quiere sustituirlas por un solo pago $x$ dentro de 6 meses, con interés simple del 15 % anual (un mes es $1/12$ de año).

*Fecha focal en 0.* Las deudas valen $\dfrac{2\,000}{1+0{,}15\cdot\frac3{12}}+\dfrac{3\,000}{1+0{,}15\cdot\frac9{12}}=1\,927{,}71+2\,696{,}63=4\,624{,}34$, y el pago, $\dfrac{x}{1+0{,}15\cdot\frac6{12}}=\dfrac{x}{1{,}075}$. Entonces $x=4\,624{,}34\cdot1{,}075=4\,971{,}17$.

*Fecha focal en 6.* El primer pago está 3 meses antes: vale $2\,000(1+0{,}15\cdot\frac3{12})=2\,075$; el segundo está 3 meses después: $\dfrac{3\,000}{1+0{,}15\cdot\frac3{12}}=2\,891{,}57$. Como el pago único está en la focal, vale $x$: $x=2\,075+2\,891{,}57=4\,966{,}57$.

*Fecha focal en 12.* Los tres pagos están antes: $2\,000(1+0{,}15\cdot\frac9{12})+3\,000(1+0{,}15\cdot\frac3{12})=2\,225+3\,112{,}50=5\,337{,}50$ y $x(1+0{,}15\cdot\frac6{12})=1{,}075\,x$, así que $x=4\,965{,}12$.

Tres fechas focales, tres respuestas: $4\,971{,}17$; $4\,966{,}57$ y $4\,965{,}12$. Ninguna es «la equivocada».

*Diagrama: **Las deudas de Emilia con tres fechas focales.** Todo lo que Emilia paga va hacia abajo: dos deudas (flechas azules) y el pago único $x$ (flecha verde) en el mes 6. La línea naranja es la fecha focal: en 0, en 6 o en 12. La respuesta cambia en el segundo decimal… y en el primero si el plazo o la tasa son mayores.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-10))

La diferencia es pequeña aquí, pero no es un error de redondeo: es un fenómeno propio del interés simple. Antes de explicarlo con un teorema, conviene apostar.

> **Laboratorio interactivo: Calculadora de la ecuación de valor: plantea deudas y pagos, elige la fecha focal y mira cada término trasladado y la incógnita despejada**
>
> Escribe hasta tres deudas (monto y mes), el mes del pago único y la tasa, y mueve la fecha focal con el deslizador o con los botones. La tabla da la distancia, el factor y el valor trasladado de cada deuda y despeja $x$. Con los datos de Emilia y la focal en 0 sale $4\,971{,}17$; con la focal en 6, $4\,966{,}57$; en 12, $4\,965{,}12$. La última línea compara las tres.
>
> Arrastra con el ratón o con el dedo la línea de la fecha focal; con el teclado usa el deslizador. Todo lo que Emilia paga va hacia abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-3

> **Laboratorio interactivo: Juego de predicción: a interés simple, ¿cambia el pago si mueves la fecha focal? Apuesta y compruébalo con la misma operación**
>
> Elige una operación y apuesta si el pago único cambia al mover la fecha focal; la página calcula $x$ en cada fecha focal y dibuja $x$ en función de la fecha. Hay un caso en que no cambia, aunque la tasa no sea cero, siempre que la fecha focal sea posterior a todos los pagos: no es casualidad, es el siguiente teorema.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-4

Para enunciarlo, sea una ecuación de valor con deudas $C_1,\dots,C_n$ en los tiempos $t_1,\dots,t_n$ (en años) y un pago único $x$ en el tiempo $t$, a interés simple. Se llama $x_F$ a la solución con fecha focal $F$.

**Teorema 1.15** (la fecha focal importa). Sea $F$ una fecha posterior a todos los pagos, $F\ge t_k$ para todo $k$ y $F\ge t$. Entonces

$$
x_F=\frac{\sum_kC_k\bigl(1+i(F-t_k)\bigr)}{1+i(F-t)}.\tag{1.7}
$$

Y dos fechas focales distintas $F\ne F'$ (ambas posteriores a todos los pagos) dan la misma solución si y solo si $x=\sum_kC_k$ y $t=\bar t$, donde $\bar t=\dfrac{\sum_kC_kt_k}{\sum_kC_k}$ es el promedio de las fechas ponderado por los montos.

**Demostración · [Teorema 1.15](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-focal).** La fórmula [(1.7)](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#eq:mf01-xF) sale de aplicar el traslado hacia adelante a cada deuda y al pago único. Escribe $S=\sum C_k$ y $T=\sum C_kt_k$. El numerador vale $S(1+iF)-iT$, y el denominador, $1+iF-it$. La ecuación para una fecha $F$ es

$$
S(1+iF)-iT=x\,(1+iF-it),
$$

que es de primer grado en $F$ en los dos lados. Si $x$ la resuelve para $F$ y para $F'$, se restan las dos ecuaciones: $iS(F-F')=i\,x\,(F-F')$, y como $i>0$ y $F\ne F'$, $x=S$. Con $x=S$, la ecuación queda $-iT=-iSt$, es decir, $t=T/S=\bar t$. Recíprocamente, con $x=S$ y $t=\bar t$ la ecuación se cumple para todo $F$. $\blacksquare$

∎

En el caso de Emilia, $S=5\,000$, $T=2\,000\cdot\frac3{12}+3\,000\cdot\frac9{12}=2\,750$ y $\bar t=0{,}55$ años, es decir, $6{,}6$ meses. Como el pago único está en 6 meses y no en 6,6, la respuesta depende de la fecha focal. Si lo pone en el mes 6,6, paga exactamente $5\,000$ con cualquier fecha focal posterior a todos los pagos. Es el caso de «No cambia» del laboratorio.

**Observación 1.16**. El teorema no dice que el interés simple esté «mal»; dice que una ecuación de valor a interés simple no tiene una respuesta única: depende de una convención. Por eso el contrato debe decir la fecha focal (en la práctica, la fecha del nuevo pago o la de hoy). A interés compuesto esto no ocurre: el [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html) demuestra que la respuesta es la misma en cualquier fecha focal, y esa propiedad es lo que hace de la exponencial la función de acumulación natural.

El promedio $\bar t$ reaparece en el [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html) con el nombre de **vencimiento medio** (*equated time*), y es el mismo promedio ponderado que la esperanza de una variable aleatoria ([Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)): el centro de masa de los pagos.

> **En la práctica.** **Dónde se plantea una ecuación de valor.** Cada vez que un banco refinancia, reestructura una deuda o acepta un pago anticipado, el sistema reemplaza un flujo por otro que vale lo mismo en una fecha de comparación. En las hojas de cálculo, las funciones `VA` (*PV*) y `VF` (*FV*) llevan un pago al presente o al futuro, aunque con interés compuesto. A interés simple, el cálculo se programa con la fórmula del capítulo, como en `interes_simple.py`. La librería `numpy-financial` supone siempre interés compuesto, así que las de interés simple se escriben a mano.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula el interés exacto y el ordinario de un préstamo de 8 000 dólares al 12 % simple durante 200 días.

**Pista.** Usa $I=Cin/365$ y $I=Cin/360$ con $n=200$.

**Solución.** Exacto: $8\,000\cdot0{,}12\cdot200/365=526{,}03$. Ordinario: $8\,000\cdot0{,}12\cdot200/360=533{,}33$. El cociente es $533{,}33/526{,}03=1{,}0139=73/72$.

**Ejercicio 1.2** ★☆☆. ¿Cuánto vale hoy un pago de 10 000 dólares dentro de 150 días, al 9 % simple, con el año de 365 días y con el de 360?

**Pista.** $C=M/(1+it)$ con $t=150/365$ y con $t=150/360$.

**Solución.** Con 365: $10\,000/(1+0{,}09\cdot150/365)=9\,643{,}33$. Con 360: $10\,000/(1+0{,}09\cdot150/360)=9\,638{,}55$. El año de 360 da un valor actual menor, porque cuenta más años.

**Ejercicio 1.3** ★☆☆. Una inversión sigue $A(t)=2\,000(1+0{,}1\,t)$. Calcula el interés del tercer año y la tasa efectiva del tercer período.

**Pista.** $I_3=A(3)-A(2)$ y $i_3=I_3/A(2)$; compara con la fórmula [(1.5)](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#eq:mf01-in-simple).

**Solución.** $A(2)=2\,400$ y $A(3)=2\,600$, así que $I_3=200$ e $i_3=200/2\,400=8{,}33$ %. La fórmula: $0{,}1/(1+0{,}1\cdot2)=0{,}0833$.

**Ejercicio 1.4** ★★☆. Emilia debe 1 000 dólares dentro de 2 meses y 4 000 dentro de 10 meses y quiere pagarlo todo con un solo pago $x$ dentro de 6 meses, al 15 % simple. Calcula $x$ con fecha focal en 0, en 6 y en 12.

**Pista.** Traslada cada deuda con $1\pm i\,d$, con $d$ en años; la distancia al mes 6 es $4/12$ para las dos.

**Solución.** Focal 0: $\dfrac{1\,000}{1+0{,}15\frac2{12}}+\dfrac{4\,000}{1+0{,}15\frac{10}{12}}=975{,}61+3\,555{,}56=4\,531{,}17$ y $x=4\,531{,}17\cdot1{,}075=4\,871{,}00$. Focal 6: $1\,000(1+0{,}05)+\dfrac{4\,000}{1{,}05}=1\,050+3\,809{,}52=4\,859{,}52$. Focal 12: $1\,000(1+0{,}15\cdot\frac{10}{12})+4\,000(1+0{,}15\cdot\frac2{12})=1\,125+4\,100=5\,225$ y $x=5\,225/1{,}075=4\,860{,}47$.

**Ejercicio 1.5** ★★☆. Demuestra que si $h$ es aditiva ($h(s+t)=h(s)+h(t)$), entonces $h(n/m)=\frac nm\,h(1)$ para enteros $n\ge0$, $m\ge1$.

**Pista.** Primero $h(nt)=n\,h(t)$ por inducción; luego usa $t=1/m$.

**Solución.** Por inducción, $h(nt)=h((n-1)t+t)=(n-1)h(t)+h(t)=n\,h(t)$. Con $n=m$ y $t=1/m$: $h(1)=m\,h(1/m)$. Entonces $h(n/m)=n\,h(1/m)=\frac nm\,h(1)$.

**Ejercicio 1.6** ★★☆. ¿Desde qué plazo en días la diferencia entre el interés ordinario y el exacto de 5 000 dólares al 15 % supera 10 dólares?

**Pista.** Con la [Proposición 1.10](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-exacto-ordinario), la diferencia es $Cin/26\,280$.

**Solución.** $5\,000\cdot0{,}15\cdot n/26\,280>10$ da $n>350{,}4$: desde 351 días. Con un año completo de 360 días la diferencia es $10{,}27$.

**Ejercicio 1.7** ★★☆. En las deudas de Emilia (2 000 en el mes 3 y 3 000 en el mes 9, al 15 %), ¿en qué mes debe estar el pago único para que, con cualquier fecha focal posterior a todos los pagos, valga siempre lo mismo? ¿Cuánto vale entonces?

**Pista.** Aplica el [Teorema 1.15](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-focal).

**Solución.** En $\bar t=(2\,000\cdot3+3\,000\cdot9)/5\,000=6{,}6$ meses, y vale $x=2\,000+3\,000=5\,000$. Con focal en 9: $(2\,000\cdot1{,}075+3\,000)/(1+0{,}15\cdot2{,}4/12)=5\,150/1{,}03=5\,000$.

**Ejercicio 1.8** ★★★. Demuestra que la tasa efectiva del período $n$ del interés simple se reduce a la mitad de $i$ exactamente cuando $n=1+1/i$. ¿Qué año es, con $i=15$ %?

**Pista.** Resuelve $i/(1+i(n-1))=i/2$.

**Solución.** $1+i(n-1)=2$ da $n=1+1/i$. Con $i=0{,}15$, $n=7{,}67$: la tasa del año 7 es $7{,}89$ % (todavía mayor que $7{,}5$ %) y la del año 8 es $7{,}32$ %, que ya está por debajo.

**Ejercicio 1.9** ★★★. Demuestra el recíproco de la [Proposición 1.8](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-caracterizacion): si $a(t)=1+it$, el interés de un tramo de duración $t$ es $it$ sin importar cuándo empieza, y explica por qué ese interés es $Cit$ aunque el monto ya haya crecido por encima de $C$.

**Pista.** Es una resta: $a(s+t)-a(s)$.

**Solución.** $a(s+t)-a(s)=1+i(s+t)-1-is=it$. El interés de un tramo de duración $t$ sobre un capital $C$ es $Cit$, aunque en ese momento el monto ya sea mayor que $C$: el interés simple no capitaliza lo ganado.

## Con la IA

### Prompt para la IA: Mi fecha focal

```
Te voy a dar una ecuación de valor a interés simple con dos o tres deudas y un pago único. Resuélvela con tres fechas focales distintas y muéstrame cada traslado. Luego dime, sin darme el resultado, cuál debería ser la fecha del pago único para que la respuesta no cambie de una fecha focal a otra, y explícame por qué.
```

### Prompt para la IA: Revisa mis días

```
Te voy a escribir dos fechas y una tasa. Calcula el interés exacto, el ordinario y el de 30/360, y dime qué base usaría una hoja de cálculo con `DIAS`, `DIAS360` y `FRAC.AÑO`. Señala si olvidé que el día inicial o el final no se cuenta.
```

## La idea clave

Una operación financiera mueve dinero entre fechas, y para compararlo hay que llevarlo a una misma fecha con una función de acumulación $a(t)$, con $a(0)=1$ y creciente. El interés simple es la recta $a(t)=1+it$, la única función que da el mismo interés a todo tramo de igual duración. Su interés en dólares es constante pero su tasa efectiva por período baja. El año de 360 días cobra siempre $73/72$ del interés del año de 365. El valor actual divide por $1+it$, y llevar un capital dos veces en pasos separados no es llevarlo una vez. En la ecuación de valor, la fecha focal cambia la respuesta, y el teorema dice cuándo no: con el pago único en el vencimiento medio y la fecha focal posterior a todos los pagos. **Comparar dinero en fechas distintas exige llevarlo a una misma fecha con una función de acumulación.**

## Pruébate

### Pruébate

- **¿Qué dos condiciones define una función de acumulación?**
  Respuesta: $a(0)=1$ y que sea creciente; $A(t)=A(0)a(t)$ da el monto para cualquier capital.
- **¿Por qué baja la tasa efectiva del período a interés simple si el interés en dólares es constante?**
  Respuesta: Porque se mide sobre un monto que crece: $i_n=i/(1+i(n-1))$.
- **Del 1-3-2027 al 29-6-2027, ¿cuántos días hay, y cuánto interés da el crédito de 5 000 al 15 % con año de 365 y con año de 360?**
  Respuesta: 120 días; $246{,}58$ y $250{,}00$.
- **¿Cuál es el cociente entre el interés ordinario y el exacto?**
  Respuesta: $365/360=73/72=1{,}0139$, para cualquier capital, tasa y plazo.
- **¿Qué caracteriza al interés simple entre las funciones de acumulación?**
  Respuesta: Que el interés de un tramo solo depende de su duración y no de cuándo empieza.
- **¿Por qué a interés simple la respuesta de una ecuación de valor depende de la fecha focal?**
  Respuesta: Porque trasladar dos veces no es trasladar una vez, $(1+is)(1+it)>1+i(s+t)$; solo coincide si el pago único está en el vencimiento medio y la fecha focal es posterior a todos los pagos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la convención actual/actual de la ISDA (*International Swaps and Derivatives Association*, asociación internacional de derivados) y por qué la usan los bonos del tesoro?
   Pista: busca «ISDA actual/actual day count convention».
2. ¿En qué se diferencian 30/360 de los Estados Unidos y 30E/360 europea en los meses de 31 días?
   Pista: busca «30/360 United States vs 30E/360 day count».
3. ¿Qué es la «regla del 78» con la que algunos prestamistas repartían el interés de un préstamo y por qué se prohibió en muchos países?
   Pista: busca «Rule of 78 loan interest allocation».
4. ¿Qué es la tasa efectiva anual que los reguladores obligan a publicar en un crédito y en qué se diferencia de la tasa nominal?
   Pista: busca «annual percentage rate vs effective annual rate disclosure».
5. ¿Cómo calcula una tarjeta de crédito el interés diario sobre el saldo promedio?
   Pista: busca «average daily balance credit card interest».

## Para saber más

### Para saber más

- [Day count convention](https://en.wikipedia.org/wiki/Day_count_convention) · las convenciones actual/365, actual/360 y 30/360 y dónde se usa cada una, en inglés
- [Time value of money](https://en.wikipedia.org/wiki/Time_value_of_money) · la idea de llevar dinero entre fechas y el valor actual, en inglés
- [YEARFRAC, función de Excel](https://support.microsoft.com/en-us/office/yearfrac-function-3844141e-c76d-4143-82b6-208454ddc6a8) · la fracción de año entre dos fechas con distintas bases, en inglés
- [datetime, documentación de Python](https://docs.python.org/3/library/datetime.html) · fechas y diferencias de días, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · las funciones financieras de NumPy, con interés compuesto, en inglés

---

# Descuento simple y equivalencia de capitales

*Una factura que se cobra dentro de tres meses se puede vender hoy a un banco por menos de lo que vale: la diferencia es el descuento. Hay dos maneras de calcularlo. El **descuento racional** es el interés simple sobre lo que se recibe hoy, y el **descuento comercial**, el que usan los bancos, es un porcentaje del valor que aparece escrito en el documento. Este capítulo las compara con las facturas de Emilia, demuestra que una tasa de descuento solo equivale a una tasa de interés para un plazo dado, y descubre por qué el descuento comercial deja de tener sentido cuando el plazo es largo: a la tasa del 18 % el documento llega a valer cero a los 2 000 días. Después se sustituyen varios pagarés por uno solo, con el vencimiento común y con el vencimiento medio, que resulta ser un promedio ponderado exacto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html) se llevó dinero hacia el futuro con $a(t)=1+it$ y de vuelta con $1/(1+it)$. Esta vez la pregunta nace del lado de quien tiene un cobro pendiente y necesita el dinero antes. Cobrar hoy un documento que vence después es descontarlo, y los bancos tienen una regla propia para calcular cuánto se queda cada uno.

**Observación 2.1** (Las finanzas de Emilia). Emilia Tobar, la diseñadora independiente del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), ya devolvió su crédito puente. Un cliente le debe **4 000 dólares** por un proyecto, en una factura que vence en **90 días**, pero ella necesita el dinero hoy. **Banco Ejemplo** se la descuenta al **18 %** anual, con año de 360 días. Más adelante, el mismo cliente le entrega tres **pagarés** (*promissory notes*, promesas escritas de pagar una suma en una fecha) que ella quiere cambiar por uno solo. Las cifras y los personajes son ficticios.

## Descontar: cobrar hoy un capital que vence después

> **Imagínalo así.** Es como vender un boleto de concierto de la semana próxima: quien lo compra te paga menos de lo que vale, porque se queda esperando hasta el día del concierto, y esa espera la cobra. Tú recibes dinero ahora; él recibe el valor completo después.

Descontar un documento es cambiarlo antes de su fecha de **vencimiento** (*maturity*, el día en que se cobra) por una suma menor, que el comprador cobra a cambio de esperar. Los términos son estos. El **valor nominal** (*face value*), $N$, es la cantidad escrita en el documento, la que se cobrará al vencimiento. El **valor descontado** o **valor efectivo** (*discounted value*), $V$, es lo que se paga hoy por él. El **descuento** (*discount*) es la diferencia, $D=N-V$. Y el **plazo** $t$ es el tiempo, en años, entre hoy y el vencimiento.

La diferencia con el interés del capítulo anterior es de punto de vista: en el interés se conoce el capital de hoy y se calcula el monto futuro; en el descuento se conoce lo futuro y se calcula lo de hoy.

*Diagrama: **Descontar es cambiar un cobro futuro por menos dinero hoy.** Lo que Emilia recibe va hacia arriba. La factura de 4 000 dólares es un cobro prometido a Emilia para dentro de 90 días (barra punteada). Hoy Banco Ejemplo le paga $V=3\,820$ (barra sólida) y, a los 90 días, es el banco quien cobra los 4 000 al cliente. La diferencia, $D=180$, es el descuento.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-1))

> **En la práctica.** **Dónde vive el descuento hoy.** El descuento de facturas y pagarés es el corazón del **factoring** (*factoring*, la compra de facturas) y del «financiamiento de **cuentas por cobrar**» (*accounts receivable*, lo que los clientes deben a la empresa). Las plataformas de factoring en línea y los sistemas de facturación electrónica permiten que una empresa suba una factura y reciba una oferta con la **tasa de descuento** (*discount rate*, el porcentaje que se descuenta por año) y el plazo. Un banco carga en su sistema de tesorería el valor nominal, la fecha de vencimiento y la tasa, y el módulo calcula el valor descontado y el descuento exactamente como en este capítulo. Una hoja de cálculo trae `TASA.DESC` (*DISC*) y `CANTIDAD.RECIBIDA` (*RECEIVED*) para los títulos que se descuentan así.

## Descuento racional y descuento comercial

Hay dos formas de decidir cuánto vale hoy el documento, y las dos se llaman «descuento simple».

**Definición 2.2** (descuento racional). En el **descuento racional** (*true discount*, o matemático) el valor descontado es el capital que, invertido hoy a interés simple con la tasa $i$, produce $N$ en el plazo $t$:

$$
V_r=\frac{N}{1+i\,t},\qquad D_r=N-V_r=\frac{N\,i\,t}{1+i\,t}=V_r\,i\,t.\tag{2.1}
$$

El descuento es el interés simple de $V_r$ durante el plazo.

Es el valor actual del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html): el interés se calcula sobre lo que se recibe.

**Definición 2.3** (descuento comercial). En el **descuento comercial** o **bancario** (*bank discount*) se aplica una **tasa de descuento** $d$ sobre el valor nominal $N$ durante el plazo $t$:

$$
D_c=N\,d\,t,\qquad V_c=N-D_c=N\,(1-d\,t).\tag{2.2}
$$

El factor $1-dt$ lleva un dólar que vence en $t$ al presente y se escribe $a^{-1}(t)=1-dt$.

Aquí el porcentaje se cobra sobre el nominal, y en el momento de la operación (por adelantado). Es lo que hacen los bancos con facturas, pagarés y letras.

**Ejemplo 2.4** (la factura de Emilia). $N=4\,000$, $t=90/360=0{,}25$ años, tasa del 18 %.

*Comercial.* $D_c=4\,000\cdot0{,}18\cdot0{,}25=180{,}00$ y $V_c=3\,820{,}00$. Emilia recibe $3\,820$.

*Racional.* $V_r=\dfrac{4\,000}{1+0{,}18\cdot0{,}25}=\dfrac{4\,000}{1{,}045}=3\,827{,}75$ y $D_r=172{,}25$. Emilia recibiría $3\,827{,}75$.

Con la misma tasa del 18 % y el mismo plazo, el descuento comercial cobra 7,75 dólares más.

*Diagrama: **Dos maneras de aplicar el 18 %.** Izquierda: el comercial cobra el 18 % sobre el nominal, $D_c=N\,d\,t=180$. Derecha: el racional lo cobra sobre lo que Emilia recibe, $D_r=V\,i\,t=172{,}25$. Una base más grande da un descuento más grande.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-2))

La brecha entre los dos tiene una forma exacta.

**Proposición 2.5** (comercial frente a racional). Con la misma tasa $r$ ($d=i=r$) y el mismo plazo, (a) $D_c=D_r(1+rt)$, así que $D_c>D_r$ y $V_c<V_r$; (b) $D_c-D_r=\dfrac{D_c\,D_r}{N}$.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-comparacion).** (a) $D_c=Nrt$ y $D_r=\dfrac{Nrt}{1+rt}$, de donde $D_c=D_r(1+rt)$. Como $rt>0$, $D_c>D_r$, y como $V=N-D$, $V_c<V_r$. (b) $D_c-D_r=D_r\,rt$ por (a), y $D_c\,D_r/N=Nrt\cdot D_r/N=D_r\,rt$. $\blacksquare$

∎

Con los datos de Emilia, $D_c-D_r=7{,}75=180\cdot172{,}25/4\,000$. Para un plazo corto casi no se nota; la diferencia crece con el plazo, como muestra la figura, y la sección 4 explica a dónde conduce.

*Diagrama: **El descuento frente al plazo.** Sobre 4 000 al 18 %, el comercial es una recta, $D_c=Ndt$, y el racional una curva **cóncava** (*concave*, se curva hacia abajo) que queda por debajo: $180$ contra $172{,}25$ a los 90 días, $720$ contra $610{,}17$ a los 360.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-3))

> **Laboratorio interactivo: Mueve el plazo y la tasa y compara el descuento racional con el comercial hasta ver el valor descontado comercial volverse negativo**
>
> Valor nominal, tasa y plazo en días. La gráfica muestra el valor descontado comercial (recta naranja) y el racional (curva azul) en función del plazo, con la zona negativa sombreada. Con los datos de Emilia (4 000, 18 %, 90 días) la lectura da $D_c=180{,}00$, $V_c=3\,820{,}00$, $D_r=172{,}25$ y $V_r=3\,827{,}75$. Lleva el plazo a la derecha: la recta cruza el cero y la lectura avisa.
>
> Año comercial de 360 días. Lleva el plazo hacia la derecha hasta que la recta cruce el cero; sube la tasa y mira acercarse ese cruce.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-1

## Equivalencia entre la tasa de interés y la tasa de descuento simple

Dos tasas son equivalentes si, para el mismo plazo, dan el mismo valor descontado. Eso permite comparar la oferta de un banco que habla de «tasa de descuento» con la de otro que habla de «tasa de interés».

**Definición 2.6** (tasas equivalentes). Una tasa de descuento comercial $d$ y una tasa de interés simple $i$ son **equivalentes para el plazo** $t$ (*equivalent rates*) si $N(1-dt)=\dfrac{N}{1+it}$, es decir, si la operación de descontar $N$ con $d$ deja la misma cantidad que la de descontarlo racionalmente con $i$.

**Teorema 2.7** (equivalencia entre d e i). Si $dt<1$, las tasas $d$ e $i$ son equivalentes para el plazo $t$ si y solo si

$$
i=\frac{d}{1-d\,t}\qquad\Longleftrightarrow\qquad d=\frac{i}{1+i\,t}.\tag{2.3}
$$

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-equiv-formula).** La igualdad $N(1-dt)=N/(1+it)$ equivale a $(1-dt)(1+it)=1$. Se desarrolla: $1+it-dt-d\,i\,t^2=1$, o sea $t\,(i-d-d\,i\,t)=0$. Como $t>0$, $i-d-d\,i\,t=0$, es decir, $i(1-dt)=d$, y de ahí $i=d/(1-dt)$ (posible porque $1-dt>0$). Despejando $d$ de la misma ecuación, $d(1+it)=i$. $\blacksquare$

∎

**Ejemplo 2.8** (la tasa de interés equivalente al 18 %). Con $d=0{,}18$: a 90 días, $t=0{,}25$ y $i=\dfrac{0{,}18}{1-0{,}045}=18{,}8482$ %; a 360 días, $t=1$ y $i=\dfrac{0{,}18}{0{,}82}=21{,}9512$ %. Comprobación para la factura de Emilia: con $i=18{,}8482$ %, $V=4\,000/(1+0{,}188482\cdot0{,}25)=3\,820$, igual que $4\,000\cdot(1-0{,}045)$. Es decir: cuando Banco Ejemplo dice «18 % de descuento a 90 días», le cobra a Emilia, en términos de interés, el $18{,}85$ %.

*Diagrama: **De la tasa de descuento a la de interés, y de vuelta.** Con el mismo plazo y el mismo valor descontado, $i=d/(1-dt)$ y $d=i/(1+it)$. Abajo, la tasa de interés simple equivalente al 18 % de descuento para cinco plazos: no es un número, es una función del plazo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-4))

> **Laboratorio interactivo: Tasa de interés equivalente: mueve el plazo y mira subir la tasa de interés que equivale a una misma tasa de descuento comercial**
>
> Elige la tasa de descuento (18 % al abrir) y mueve el plazo. La curva es $i(t)=d/(1-dt)$: con 90 días da $18{,}8482$ %; con 360, $21{,}9512$ %. Los botones llevan el plazo a 90, 360 y 1 000 días. Mira cómo la curva se va hacia arriba al acercarse a $1/d$ y qué dice la lectura si se pasa.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-3

### Práctica (en la terminal): La tasa de interés equivalente a una tasa de descuento, para varios plazos

Vas a programar la fórmula $i=d/(1-dt)$ del [Teorema 2.7](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-equiv-formula) y a graficarla. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `descuento_equivalente.py` dentro de `matematica-financiera`:

```
"""Tasa de interés simple equivalente a una tasa de descuento comercial, según el plazo.

Uso: python descuento_equivalente.py
"""
import matplotlib.pyplot as plt
import numpy as np

d = 0.18           # tasa de descuento comercial anual (año de 360 días)
N = 4000.0         # valor nominal de la factura de Emilia

def i_equivalente(d, dias):
    """Interés simple i con N / (1 + i t) = N (1 - d t); no existe si d t >= 1."""
    t = dias / 360
    return d / (1 - d * t) if d * t < 1 - 1e-9 else np.nan

for dias in (30, 90, 180, 360, 720, 1000, 1900, 2000):
    t = dias / 360
    i = i_equivalente(d, dias)
    v_com = N * (1 - d * t)
    print(f"{dias:5d} días: i = {100 * i:9.4f} %   V comercial = {v_com:9.2f}   V racional con ese i = {N / (1 + i * t):9.2f}")

dias = np.arange(1, 2000, 5)
i = np.array([i_equivalente(d, x) for x in dias])
plt.figure(figsize=(7, 4.2))
plt.plot(dias, 100 * i, label="i equivalente")
plt.axhline(100 * d, color="gray", linestyle="--", label="d = 18 %")
plt.axvline(360 / d, color="tab:red", linestyle=":", label="1/d = 2 000 días")
plt.ylim(0, 100)
plt.xlabel("plazo en días")
plt.ylabel("tasa de interés simple equivalente (%)")
plt.legend()
plt.tight_layout()
plt.savefig("descuento_equivalente.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python descuento_equivalente.py
```

3. Mira la terminal y la figura `descuento_equivalente.png`.

**Qué observar:** la tasa equivalente depende del plazo: $18{,}2741$ % a 30 días, $18{,}8482$ % a 90, $21{,}9512$ % a 360, $36$ % a 1 000 y $360$ % a 1 900. Las dos columnas de valores coinciden en cada fila (el valor comercial con $d$ y el racional con esa $i$): esa es la definición de equivalencia. A los 2 000 días el programa imprime `nan`: ya no existe tasa de interés equivalente, y la curva de la figura sube hasta salirse del dibujo. La sección siguiente explica por qué.

## Por qué el descuento comercial no es consistente para plazos largos

La fórmula $V_c=N(1-dt)$ es lineal en $t$, y una recta que baja termina cruzando el cero. Eso tiene consecuencias.

**Proposición 2.9** (los defectos del descuento comercial). Sea $d>0$. (a) $V_c(t)=N(1-dt)$ se anula en $t=1/d$ y es negativo para $t>1/d$. (b) La tasa de interés equivalente $i(t)=d/(1-dt)$ es estrictamente creciente en $(0,1/d)$ y $i(t)\to\infty$ cuando $t\to1/d$. (c) Descontar en dos pasos no es descontar en uno: $N(1-dt_1)(1-dt_2)-N\bigl(1-d(t_1+t_2)\bigr)=N\,d^2t_1t_2>0$.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-inconsistente).** (a) $1-dt=0$ si y solo si $t=1/d$, y es negativo después. (b) La derivada es $i'(t)=\dfrac{d^2}{(1-dt)^2}>0$, y el denominador $1-dt$ tiende a 0 desde arriba, así que $i(t)\to+\infty$. (c) Se desarrolla el producto: $(1-dt_1)(1-dt_2)=1-d(t_1+t_2)+d^2t_1t_2$. $\blacksquare$

∎

La parte (a) tiene una lectura clara. A la tasa del 18 % el valor descontado de cualquier documento es cero a los $1/0{,}18=5{,}56$ años, es decir, 2 000 días de 360. Un banco descontando una factura a seis años «pagaría» un valor negativo: tendría que ser el vendedor quien le pague por llevársela. Ningún documento real se descuenta así, y esa es la razón de fondo para que el descuento comercial se use solo para plazos cortos, de pocos meses.

*Diagrama: **Dos maneras de bajar hacia cero.** El valor descontado de 4 000 al 18 %: la recta comercial llega a 0 a los 2 000 días y después es negativa; la curva racional baja siempre y nunca toca el cero (a los 2 600 días vale todavía $1\,739{,}13$).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-5))

La parte (b) dice que la tasa de interés equivalente se dispara. A los 1 000 días, un 18 % de descuento equivale a un 36 % de interés; a los 1 900, a un 360 %. Si el plazo es largo, «18 %» deja de ser un precio razonable del dinero.

*Diagrama: **La tasa de interés equivalente a un 18 % de descuento.** Sube de $18{,}27$ % a los 30 días a $21{,}95$ % a los 360, $36$ % a los 1 000 y sin límite al acercarse a los 2 000 días, el plazo $1/d$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-6))

La parte (c) es un defecto de coherencia. Una factura de 4 000 a 180 días vale 3 640 hoy si se descuenta de una sola vez, pero si el banco la descuenta 90 días y la recompra, y vuelve a descontarla otros 90, resulta 3 648,10. El descuento racional se equivoca en sentido contrario: 3 669,72 en un paso y 3 662,92 en dos. Con el interés compuesto del [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html), las dos maneras darán lo mismo.

*Diagrama: **Un paso de 180 días frente a dos de 90.** Arriba, con descuento comercial al 18 %: $3\,640{,}00$ en un paso y $3\,648{,}10$ en dos. Abajo, con racional: $3\,669{,}72$ y $3\,662{,}92$. Ningún descuento simple se «compone».* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-7))

> **En la práctica.** **Plazos cortos y tasas de interés.** Por eso los descuentos comerciales reales son de plazos de 30 a 180 días, y los bancos, y en muchos países las normas de protección al consumidor, suelen exigir informar un costo anualizado equivalente, para que el cliente compare un descuento de facturas con un préstamo de interés. En un simulador de factoring, el campo «tasa de descuento» y el campo «costo financiero anualizado» son d e i del teorema [Teorema 2.7](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-equiv-formula).

## Sustituir varios capitales por uno: vencimiento común

Cuando hay varios documentos, a menudo se quiere cambiarlos por uno solo, con una fecha que conviene a las dos partes. Es el mismo trabajo de la ecuación de valor del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con una regla de descuento en lugar del interés.

**Definición 2.10** (vencimiento común). Dados los capitales $N_1,\dots,N_n$ con vencimientos $t_1,\dots,t_n$ (en años desde hoy), el **vencimiento común** (*common due date*) es el vencimiento $t$ de un único capital $N$ que, descontado hoy con la misma regla, vale lo mismo que los $n$ juntos. A descuento comercial con tasa $d$, la fecha focal es hoy y

$$
N\,(1-dt)=\sum_kN_k\,(1-dt_k)\qquad\Longrightarrow\qquad N=\frac{\sum_kN_k\,(1-dt_k)}{1-dt}.\tag{2.4}
$$

La fecha focal es hoy, que es cuando el banco paga. El [teorema del cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html) advierte que con otra fecha focal la respuesta cambiaría; aquí la fecha de comparación es la del descuento.

**Ejemplo 2.11** (los tres pagarés). El cliente de Emilia le entrega tres pagarés: 1 000 a 30 días, 2 000 a 60 y 3 000 a 90. Ella los quiere cambiar por uno solo con vencimiento a los 75 días, descontados con el 18 % comercial (año de 360 días).

*Valor descontado hoy de cada uno.* $1\,000(1-0{,}18\cdot\frac{30}{360})=985{,}00$; $2\,000(1-0{,}18\cdot\frac{60}{360})=1\,940{,}00$; $3\,000(1-0{,}18\cdot\frac{90}{360})=2\,865{,}00$. En total, $5\,790{,}00$.

*Nominal único.* A los 75 días el factor es $1-0{,}18\cdot\frac{75}{360}=0{,}9625$, y $N=5\,790/0{,}9625=6\,015{,}58$.

Con descuento racional (al 18 %) los tres valen $5\,797{,}78$ y el nominal a 75 días es $5\,797{,}78\cdot1{,}0375=6\,015{,}20$.

El nominal único, $6\,015{,}58$, supera la suma de los tres, $6\,000$, porque vence más tarde que el promedio de los otros.

*Diagrama: **Tres pagarés por uno.** Los tres pagarés (azul) valen hoy $985$; $1\,940$ y $2\,865$, en total $5\,790$. El pagaré único a los 75 días (naranja) tiene el mismo valor descontado hoy cuando su nominal es $6\,015{,}58$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-8))

> **Laboratorio interactivo: Reemplaza tres pagarés por uno solo: arrastra la fecha y mira el monto equivalente**
>
> Los tres pagarés de 1 000, 2 000 y 3 000 a 30, 60 y 90 días son fijos. Arrastra la flecha verde por la línea de tiempo (o usa el deslizador) y la página calcula el nominal del pagaré único con la regla que elijas. A los 75 días, con descuento comercial al 18 %, la lectura da $6\,015{,}58$. La marca naranja es el vencimiento medio, el tema de la última sección.
>
> Arrastra el pagaré único (flecha verde) por la línea de tiempo, o usa el deslizador. La marca naranja es el vencimiento medio: ahí el pagaré único vale lo mismo que la suma, 6 000.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-2

## Vencimiento medio

Si en vez de elegir el vencimiento se elige el nominal, el problema es otro: ¿en qué fecha puede pagarse, de una sola vez, la suma de todos los capitales?

**Definición 2.12** (vencimiento medio). El **vencimiento medio** (*equated time*) de los capitales $N_1,\dots,N_n$ con vencimientos $t_1,\dots,t_n$ es la fecha $\bar t$ en que un único capital igual a la suma $\sum N_k$ vale hoy lo mismo que los $n$ capitales.

**Teorema 2.13** (el vencimiento medio comercial es el promedio ponderado). Con descuento comercial a cualquier tasa $d>0$, el vencimiento medio es

$$
\bar t=\frac{\sum_kN_k\,t_k}{\sum_kN_k},\tag{2.5}
$$

el promedio de los vencimientos ponderado por los nominales, y no depende de $d$.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-medio-teo).** Sea $S=\sum N_k$. La condición es $S\,(1-d\bar t)=\sum_kN_k(1-dt_k)$. El lado derecho vale $S-d\sum N_kt_k$ y el izquierdo, $S-dS\bar t$. Cancelando $S$ y dividiendo por $-d\ne0$ queda $S\bar t=\sum N_kt_k$. $\blacksquare$

∎

La demostración muestra por qué no depende de $d$: la tasa se cancela porque el descuento comercial es lineal en $t$.

**Ejemplo 2.14** (el vencimiento medio de los tres pagarés). $\bar t=\dfrac{1\,000\cdot30+2\,000\cdot60+3\,000\cdot90}{6\,000}=\dfrac{420\,000}{6\,000}=70$ días. Comprobación al 18 %: $6\,000\,(1-0{,}18\cdot\frac{70}{360})=5\,790=985+1\,940+2\,865$.

Este promedio ponderado es el mismo que apareció en el [teorema del cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html): allí era la fecha del pago único para que la ecuación a interés simple diera lo mismo en cualquier fecha focal. Es también el **centro de masa** (*center of mass*, el punto de equilibrio) de los pagos, como la esperanza de una variable aleatoria con probabilidades proporcionales a los nominales ([Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)).

*Diagrama: **El vencimiento medio como punto de equilibrio.** Tres pesos de 1 000, 2 000 y 3 000 en los días 30, 60 y 90 de una regla: se equilibra en 70 días, el cociente 420 000 / 6 000.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-9))

Con el descuento racional el promedio ya no es exacto.

**Proposición 2.15** (vencimiento medio racional). Con descuento racional a la tasa $i$, el vencimiento medio $\bar t_r$ cumple $\dfrac{S}{1+i\bar t_r}=\sum_k\dfrac{N_k}{1+it_k}$, y $\bar t_r\le\bar t$: es menor o igual que el promedio ponderado, con igualdad si y solo si todos los vencimientos coinciden.

**Demostración · [Proposición 2.15](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-medio-racional).** La función $\varphi(t)=1/(1+it)$ es continua, estrictamente decreciente y estrictamente **convexa** (*convex*, se curva hacia arriba) para $t\ge0$, porque $\varphi''(t)=2i^2/(1+it)^3>0$; además $\varphi$ lleva $[0,\infty)$ sobre $(0,1]$, de modo que es una biyección. Con los pesos $w_k=N_k/S$, el número $\sum_kw_k\varphi(t_k)$ es un promedio de valores de $(0,1]$, así que está en $(0,1]$ y existe un único $\bar t_r\ge0$ con $\varphi(\bar t_r)=\sum_kw_k\varphi(t_k)$: el vencimiento medio racional existe. Ahora, la **desigualdad de Jensen** (*Jensen's inequality*; [Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)) da $\sum_kw_k\,\varphi(t_k)\ge\varphi(\sum_kw_kt_k)=\varphi(\bar t)$, con igualdad solo si todos los $t_k$ coinciden. El lado izquierdo es $\varphi(\bar t_r)$ por definición, así que $\varphi(\bar t_r)\ge\varphi(\bar t)$, y como $\varphi$ es decreciente, $\bar t_r\le\bar t$. $\blacksquare$

∎

Con los tres pagarés al 18 %, $\bar t_r=69{,}76$ días contra el promedio exacto de 70: una diferencia de un cuarto de día. Por eso en la práctica se usa el promedio ponderado como aproximación, y se calcula la fecha exacta solo cuando el contrato lo pide.

*Diagrama: **Qué regla usar según lo que se pregunta.** Un solo capital se descuenta con la regla comercial (la del banco) o con la racional (el valor actual puro). Varios capitales se sustituyen por uno: si fijas la fecha, el vencimiento común da el nominal; si fijas el nominal igual a la suma, el vencimiento medio da la fecha. En todos los casos conviene comprobar que $dt<1$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-10))

> **Laboratorio interactivo: Vencimiento medio paso a paso: pondera cada fecha por su monto y mira dónde cae la fecha única**
>
> Tres pagarés con nominales y fechas que puedes cambiar. «Siguiente paso» pondera cada fecha por su nominal, suma y divide. La regla muestra el punto de equilibrio. La lectura comprueba que con descuento comercial los tres pagarés valen lo mismo que uno de la suma en $\bar t$, y calcula también el vencimiento medio racional exacto. Con los valores iniciales sale 70 días y, con descuento racional, $69{,}7568$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-4

> **En la práctica.** **Un vencimiento medio en la tesorería.** Una empresa con varias cuentas por pagar, o un banco con muchas facturas descontadas de un mismo cliente, resume la cartera con su vencimiento medio, el promedio de plazos ponderado por los montos: es un indicador del plazo medio de cobro. En una hoja de cálculo basta `SUMAPRODUCTO` de montos por días, dividido entre `SUMA` de montos; en NumPy, `numpy.average(dias, weights=montos)`. Un banco compara ese plazo con el de sus depósitos para calzar activos y pasivos, una idea que el [cap. 12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html) llevará a la duración.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Un documento de 6 000 dólares vence en 120 días. Calcula el descuento y el valor descontado con descuento comercial al 15 % y con descuento racional al 15 % (año de 360).

**Pista.** Comercial: $D=Ndt$. Racional: $V=N/(1+it)$.

**Solución.** Comercial: $D_c=6\,000\cdot0{,}15\cdot\frac13=300{,}00$, $V_c=5\,700{,}00$. Racional: $V_r=6\,000/1{,}05=5\,714{,}29$, $D_r=285{,}71$. La diferencia $14{,}29=300\cdot285{,}71/6\,000$.

**Ejercicio 2.2** ★☆☆. Emilia descuenta una factura de 2 500 dólares a 60 días con el 21 % comercial (año de 360). ¿Cuánto recibe y cuánto cobra el banco?

**Pista.** $D=Ndt$ con $t=60/360$.

**Solución.** $D=2\,500\cdot0{,}21/6=87{,}50$ y recibe $2\,412{,}50$.

**Ejercicio 2.3** ★★☆. ¿Qué tasa de interés simple es equivalente a un descuento comercial del 12 % a 270 días (año de 360)?

**Pista.** $t=0{,}75$ y $i=d/(1-dt)$.

**Solución.** $i=\dfrac{0{,}12}{1-0{,}09}=\dfrac{0{,}12}{0{,}91}=13{,}1868$ %. Comprobación: $N(1-0{,}09)=0{,}91N$ y $N/(1+0{,}131868\cdot0{,}75)=N/1{,}0989=0{,}91N$.

**Ejercicio 2.4** ★★☆. Un banco descuenta al 24 %. ¿A qué plazo el valor descontado comercial es el 20 % del nominal? ¿Qué tasa de interés equivale ahí?

**Pista.** Resuelve $1-0{,}24\,t=0{,}2$ y usa $i=d/(1-dt)$.

**Solución.** $t=0{,}8/0{,}24=3{,}33$ años, 1 200 días. $i=0{,}24/0{,}2=120$ %. Un 24 % de descuento a ese plazo es un 120 % de interés.

**Ejercicio 2.5** ★★☆. Cambia dos pagarés, 1 500 a 45 días y 2 500 a 75 días, por uno solo con vencimiento a los 60 días, con descuento comercial del 20 % (año de 360). Calcula el nominal.

**Pista.** Usa [(2.4)](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#eq:mf02-comun).

**Solución.** $1\,500(1-0{,}2\cdot\frac{45}{360})+2\,500(1-0{,}2\cdot\frac{75}{360})=1\,462{,}50+2\,395{,}83=3\,858{,}33$. El factor a los 60 días es $1-0{,}2/6=0{,}96667$, y $N=3\,858{,}33/0{,}96667=3\,991{,}38$.

**Ejercicio 2.6** ★★☆. Demuestra que con descuento racional descontar en dos pasos, $t_1$ y luego $t_2$, da menos que descontar en un paso de $t_1+t_2$.

**Pista.** Compara $(1+it_1)(1+it_2)$ con $1+i(t_1+t_2)$.

**Solución.** En dos pasos el valor es $N/((1+it_1)(1+it_2))$ y en uno, $N/(1+i(t_1+t_2))$. Como $(1+it_1)(1+it_2)=1+i(t_1+t_2)+i^2t_1t_2>1+i(t_1+t_2)$, el denominador de dos pasos es mayor y el valor es menor. Con 4 000 a 180 días al 18 %: $3\,662{,}92<3\,669{,}72$.

**Ejercicio 2.7** ★★★. Demuestra que no existen una tasa de descuento comercial $d>0$ y una tasa de interés simple $i$ equivalentes para todos los plazos.

**Pista.** Mira cuánto vale $i$ equivalente a $d$ en $t$ y en $2t$, con la [Proposición 2.9](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-inconsistente).

**Solución.** Si $i$ fuera equivalente para todo $t$ con $dt<1$, $i=d/(1-dt)$ sería constante en $t$. Pero esa función es estrictamente creciente (derivada $d^2/(1-dt)^2>0$): a 90 días vale 18,85 % y a 360, 21,95 %. Una sola $i$ no sirve para dos plazos distintos.

**Ejercicio 2.8** ★★★. Demuestra que si el único capital $N=\sum N_k$ se sitúa en el vencimiento medio $\bar t$, la fórmula de vencimiento común [(2.4)](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#eq:mf02-comun) devuelve exactamente $N=\sum N_k$, y que en cualquier otra fecha da una cantidad distinta. ¿Más grande o más pequeña si la fecha es posterior?

**Pista.** Sustituye $t=\bar t$ y usa $\sum N_k t_k=S\bar t$.

**Solución.** El numerador de [(2.4)](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#eq:mf02-comun) es $S-d\sum N_kt_k=S(1-d\bar t)$, así que con $t=\bar t$, $N=S(1-d\bar t)/(1-d\bar t)=S$. Para $t\ne\bar t$ el denominador cambia y el numerador no, así que $N\ne S$: si $t>\bar t$, $1-dt$ es menor y $N=S(1-d\bar t)/(1-dt)>S$ (con los tres pagarés, 6 015,58 contra 6 000 a los 75 días).

## Con la IA

### Prompt para la IA: Mi tasa de descuento

```
Te voy a dar el valor nominal, el plazo y la tasa de descuento de una factura. Calcula el descuento y el valor descontado comercial y racional, y la tasa de interés equivalente. Si el plazo es largo, dime desde qué plazo el valor comercial deja de tener sentido y qué tasa de interés equivalente corresponde. No me des los números hasta que yo diga mi respuesta.
```

### Prompt para la IA: Revisa mi vencimiento medio

```
Te voy a escribir tres o cuatro pagarés con sus nominales y días. Calcula el vencimiento medio con el promedio ponderado y con descuento racional exacto, y explícame por qué no coinciden. Señala si confundí vencimiento común con vencimiento medio.
```

## La idea clave

Descontar es cobrar hoy lo que vence después, y hay dos reglas: el descuento racional, que es el interés simple sobre lo que se recibe, y el comercial, que cobra la tasa $d$ sobre el nominal, $V=N(1-dt)$. A igual tasa, el comercial descuenta más: $D_c=D_r(1+rt)$. Una tasa de descuento equivale a una de interés solo para un plazo, $i=d/(1-dt)$, y esa equivalencia se dispara cuando el plazo se acerca a $1/d$, donde el valor comercial se anula; por eso se usa en plazos cortos. Varios capitales se sustituyen por uno con vencimiento común, y el vencimiento medio comercial es el promedio de las fechas ponderado por los nominales. **Dos tasas son equivalentes si producen el mismo valor, y a interés simple esa equivalencia depende del plazo.**

## Pruébate

### Pruébate

- **¿Cuánto recibe Emilia con descuento comercial y con racional del 18 % por una factura de 4 000 a 90 días?**
  Respuesta: $3\,820{,}00$ con el comercial ($D=180$) y $3\,827{,}75$ con el racional ($D=172{,}25$).
- **¿Cuál descuenta más a igual tasa y por qué?**
  Respuesta: El comercial, porque aplica la tasa sobre el valor nominal, que es mayor que el valor descontado: $D_c=D_r(1+rt)$.
- **¿Qué tasa de interés equivale a un descuento del 18 % a 90 días y a 360 días?**
  Respuesta: $18{,}8482$ % y $21{,}9512$ %: depende del plazo.
- **¿A qué plazo se anula el valor descontado comercial al 18 %?**
  Respuesta: A $1/d=5{,}56$ años, 2 000 días, y después es negativo.
- **¿Por qué el descuento comercial no se «compone»?**
  Respuesta: Porque $(1-dt_1)(1-dt_2)=1-d(t_1+t_2)+d^2t_1t_2$: descontar en dos pasos da un valor distinto del de un paso.
- **¿Cuál es el vencimiento medio de 1 000, 2 000 y 3 000 a 30, 60 y 90 días?**
  Respuesta: 70 días, el promedio ponderado $420\,000/6\,000$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre descontar una letra de cambio con recurso y sin recurso?
   Pista: busca «factoring with recourse and without recourse».
2. ¿Qué es una tasa de descuento «a la par» (*discount basis*) en las letras del tesoro y cómo se convierte a rendimiento?
   Pista: busca «Treasury bill bank discount yield bond equivalent yield».
3. ¿Qué es la deducción por pronto pago «2/10 neto 30» y cuál es su tasa de interés anual equivalente?
   Pista: busca «2/10 net 30 early payment discount annualized cost».
4. ¿Qué es la vida media ponderada (*weighted average life*, WAL) de un préstamo y en qué se parece y en qué se diferencia del vencimiento medio de varios pagarés?
   Pista: busca «weighted average life WAL of a loan».
5. ¿Por qué se llama «matemático» al descuento racional y «bancario» al comercial en distintos países?
   Pista: busca «descuento matemático descuento comercial bancario».

## Para saber más

### Para saber más

- [Discounting](https://en.wikipedia.org/wiki/Discounting) · el descuento como operación inversa del interés, en inglés
- [Bank discount](https://en.wikipedia.org/wiki/Bank_discount) · el descuento bancario y su tasa, en inglés
- [Factoring (finance)](https://en.wikipedia.org/wiki/Factoring_(finance)) · el negocio de comprar facturas con descuento, en inglés
- [Promissory note](https://en.wikipedia.org/wiki/Promissory_note) · el pagaré como documento, en inglés
- [numpy.average](https://numpy.org/doc/stable/reference/generated/numpy.average.html) · el promedio ponderado, en inglés

---

# Interés compuesto: tasas efectivas y nominales

*Emilia Tobar tiene 10 000 dólares ahorrados y tres bancos le ofrecen tasas que no se pueden comparar a simple vista: 5,8 % «nominal mensual», 5,9 % «nominal trimestral» y 6 % anual. Detrás de las tres hay una sola idea: el interés ganado se suma al capital y empieza a ganar interés él también. Este capítulo la convierte en una función, $a(t)=(1+i)^t$, y demuestra que es la única función de acumulación continua (o monótona) que cumple $a(s+t)=a(s)\,a(t)$: reinvertir en cualquier fecha no cambia el resultado. De ahí salen la tasa efectiva y la nominal convertible $m$ veces, la fórmula que las convierte entre sí, la comparación exacta con el interés simple (quién gana antes y después del primer período, demostrada con convexidad), el factor de descuento $v$ y la regla del 72.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), la función de acumulación $a(t)=1+it$ pagaba cada año los mismos intereses, calculados siempre sobre el capital inicial. Casi nadie ahorra así: lo normal es dejar el interés en la cuenta, y entonces el año siguiente el banco calcula el interés sobre un saldo mayor. Eso es el **interés compuesto** (*compound interest*). Este capítulo lo define, demuestra que es la única forma de acumular que no depende de cuándo se reinvierte, y enseña a convertir entre las tasas con que lo anuncian los bancos.

**Observación 3.1** (Las finanzas de Emilia). **Emilia Tobar**, diseñadora independiente de 34 años y clienta de **Banco Ejemplo**, tiene 10 000 dólares apartados desde marzo de 2027 para la educación de su hija Lara, que tiene 8 años. Quiere saber cuánto tendrá en 10 años y qué oferta de ahorro le conviene. Todo el capítulo usa esos 10 000 y la tasa de referencia del curso, **6 % efectivo anual**.

## Capitalizar: el interés se suma al capital

> **Imagínalo así.** Piensa en un manzano. Con **interés simple**, cada año recoges las manzanas y te las comes: el árbol da siempre la misma cosecha. Con **interés compuesto**, cada año plantas las semillas de la cosecha: al segundo año hay más árboles, y al tercero, todavía más. La cosecha crece porque la ganancia se vuelve parte del huerto.

La palabra clave es **capitalizar** (*to compound*): sumar al capital el interés ganado en un período, de modo que en el período siguiente ese interés también gane interés. Con una tasa efectiva $i$ por período, si al inicio de un período hay un saldo $S$, al final hay $S(1+i)$.

**Definición 3.2** (interés compuesto). Una operación está a **interés compuesto** (*compound interest*) con tasa efectiva $i$ por período si, al final de cada período, el interés ganado, $i$ veces el saldo del inicio, se suma al saldo. Si $A(n)$ es el monto al final del período $n$,

$$
A(n)=A(n-1)\,(1+i),\qquad A(0)=C.\tag{3.1}
$$

**Teorema 3.3** (monto a interés compuesto). Si un capital $C$ está a interés compuesto con tasa $i$ por período, entonces para todo entero $n\ge0$, $A(n)=C\,(1+i)^n$. El interés ganado en el período $n$ es $I_n=A(n)-A(n-1)=C\,i\,(1+i)^{n-1}$.

**Demostración · [Teorema 3.3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#mf03-monto).** Por inducción sobre $n$. Para $n=0$, $A(0)=C=C(1+i)^0$. Si $A(n-1)=C(1+i)^{n-1}$, la recurrencia [(3.1)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-recurrencia) da $A(n)=C(1+i)^{n-1}(1+i)=C(1+i)^n$. El interés del período es $A(n)-A(n-1)=C(1+i)^{n-1}[(1+i)-1]=C\,i\,(1+i)^{n-1}$. $\blacksquare$

∎

Los intereses de un año son los del año anterior multiplicados por $1+i$: forman una **progresión geométrica** (*geometric progression*), mientras que los del interés simple formaban una aritmética de diferencia 0. Con el ahorro de Emilia:

| Año | Saldo al inicio | Interés del año | Saldo al final |
|---|---|---|---|
| 1 | 10 000,00 | 600,00 | 10 600,00 |
| 2 | 10 600,00 | 636,00 | 11 236,00 |
| 3 | 11 236,00 | 674,16 | 11 910,16 |
| 4 | 11 910,16 | 714,61 | 12 624,77 |
| 5 | 12 624,77 | 757,49 | 13 382,26 |
| 10 | 16 894,79 | 1 013,69 | 17 908,48 |

Los intereses suben de 600 a más de 1 000 dólares por año sin que Emilia haya puesto un centavo más. En 10 años gana 7 908,48 dólares; a interés simple habría ganado 6 000. Los 1 908,48 de diferencia son **interés sobre interés** (*interest on interest*).

*Diagrama: **Capital, interés simple e interés sobre interés.** Cada barra es el ahorro de Emilia al final del año $n$, de 0 a 10. Abajo, el capital de 10 000; encima, en verde, el interés que habría ganado a interés simple (600 por año); en naranja, el interés sobre interés, que empieza casi invisible y llega a 1 908,48 en el año 10. El total de la última barra es $17\,908{,}48$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-1))

> **Laboratorio interactivo: Simple contra compuesto: mira las dos curvas de acumulación cruzarse en t = 1**
>
> Mueve la tasa, el horizonte y el instante $t$. La gráfica muestra $a(t)$ en el interés simple (recta, naranja) y en el compuesto (exponencial, azul). En $t=1$ valen lo mismo, siempre. Lleva $t$ a $0{,}5$: el simple gana. Llévalo a $5$: gana el compuesto. La lectura da los montos de un capital de 10 000 dólares y la ventaja de cada uno.
>
> Con la tasa que elijas, las dos curvas valen lo mismo en t = 0 y en t = 1. Antes de 1 gana el simple; después, el compuesto. Con i pequeña casi no se ven; sube la tasa para verlo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-lab-1

## a(t) = (1 + i)ᵗ y su característica fundamental: a(s + t) = a(s) a(t)

El teorema anterior solo vale para períodos enteros. Para saber qué pasa a los 2,5 años o a los 100 días hace falta una función definida para todo $t\ge0$.

**Definición 3.4** (función de acumulación del interés compuesto). Con tasa efectiva $i>0$ por período, el **interés compuesto** tiene función de acumulación

$$
a(t)=(1+i)^t,\qquad t\ge0.\tag{3.2}
$$

Para $t$ entero coincide con el [Teorema 3.3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#mf03-monto); para $t$ fraccionario es la extensión exponencial. El monto de un capital $C$ es $A(t)=C\,a(t)$.

Su propiedad más importante sale de las leyes de los exponentes, y es lo que distingue al interés compuesto de todo lo demás.

**Proposición 3.5** (característica fundamental). Para todo $s,t\ge0$,

$$
a(s+t)=a(s)\,a(t).\tag{3.3}
$$

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#mf03-caracteristica).** $(1+i)^{s+t}=(1+i)^s(1+i)^t$. $\blacksquare$

∎

Lo que dice la [(3.3)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-cauchy) en palabras: **invertir $s+t$ años seguidos da lo mismo que invertir $s$ años, cobrar todo e invertir el monto $t$ años más**. El factor del segundo tramo, $a(t)$, no depende de cuánto se había ganado antes. A interés compuesto no importa cuándo se cobra y se vuelve a invertir, mientras la tasa no cambie. Esa independencia de la historia es lo que más adelante permitirá elegir cualquier fecha para plantear una **ecuación de valor** (*equation of value*, la que iguala pagos comparados en una misma fecha, como en el [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html); [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html)).

El [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html) mostró que el interés simple no cumple la [(3.3)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-cauchy). La diferencia se calcula exacta:

$$
a(s)\,a(t)-a(s+t)=(1+is)(1+it)-(1+i(s+t))=i^2st>0.
$$

Reinvertir a interés simple da $i^2st$ más que esperar: el interés del primer tramo se pone a ganar interés en el segundo, y eso ya es capitalizar. Con Emilia, $i=6\,\%$, $s=2$ y $t=3$: $1{,}12\times1{,}18=1{,}3216$ contra $1+0{,}06\cdot5=1{,}30$, y la diferencia es $0{,}0036\cdot6=0{,}0216$.

*Diagrama: **Dos caminos sobre la misma línea de tiempo.** Capital 1 al 6 %, de 0 a 5 años. Arriba, el camino directo, $a(5)=1{,}06^5=1{,}338226$. Abajo, dos tramos: $a(2)=1{,}1236$ y después $a(3)=1{,}191016$; su producto es $1{,}338226$, igual. Cuadro rojo: a interés simple, $1+0{,}06\cdot5=1{,}30$, pero $1{,}12\times1{,}18=1{,}3216$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-2))

> **Laboratorio interactivo: a(s + t) = a(s) a(t): parte un plazo en dos tramos y reinvierte; con interés compuesto el resultado no cambia, con simple sí**
>
> Elige la tasa, el tramo $s$ y el tramo $t$, y alterna entre interés compuesto y simple. La línea azul es el camino directo y el trazo verde grueso, el camino con reinversión en el año $s$. Con interés compuesto el verde queda tapado por el azul: es la misma curva. Con interés simple se separan, y la lectura da la diferencia, $i^2st$.
>
> Se invierte 1 durante s años, se cobra todo y se reinvierte durante otros t años. ¿Es lo mismo que dejarlo s + t años seguidos? Con interés compuesto sí, siempre. Con interés simple no: el interés del primer tramo se pone a ganar interés en el segundo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-lab-3

La pregunta natural es la recíproca: ¿hay otras funciones de acumulación con la propiedad [(3.3)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-cauchy)? No. El interés compuesto es el único.

**Teorema 3.6** (caracterización del interés compuesto). Sea $a:[0,\infty)\to\mathbb R$ una función de acumulación (con $a(0)=1$) **monótona no decreciente** tal que $a(s+t)=a(s)\,a(t)$ para todo $s,t\ge0$, y sea $1+i=a(1)>1$. Entonces $a(t)=(1+i)^t$ para todo $t\ge0$. (La misma conclusión vale si, en vez de monótona, $a$ es continua.)

La idea: la propiedad fija $a$ en los enteros, después en las fracciones, y la monotonía llena los huecos.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#mf03-unicidad).** **Paso 1: enteros.** Por inducción, $a(n)=a(1)^n$: $a(n+1)=a(n)\,a(1)=a(1)^{n+1}$.

**Paso 2: inversos de enteros.** Para un entero $q\ge1$, $a(1)=a\bigl(q\cdot\tfrac1q\bigr)=a\bigl(\tfrac1q\bigr)^q$ (aplicar la propiedad $q$ veces). Como $a\ge1>0$ por ser monótona con $a(0)=1$, $a(1/q)$ es la única raíz $q$-ésima positiva de $1+i$: $a(1/q)=(1+i)^{1/q}$. (Si en vez de monótona $a$ es continua, también es positiva: $a(t)=a(t/2)^2\ge0$, y $a(t)\ne0$ porque, para $t\le1$, $a(1)=a(t)\,a(1-t)\ne0$ ya que $a(1)=1+i>0$, y para $t>1$, $a(t)=a(t-1)\,a(1)$, con lo que se sube de un tramo de longitud 1 al siguiente por inducción. Luego $a>0$ y la raíz es la misma.)

**Paso 3: racionales.** Para $p,q$ enteros positivos, $a(p/q)=a(1/q)^p=(1+i)^{p/q}$, por el paso 1 aplicado al tramo $1/q$.

**Paso 4: reales.** Sea $t\ge0$ cualquiera. Hay racionales $r_k\le t\le r_k'$ con $r_k\to t$ y $r_k'\to t$. Por la monotonía, $a(r_k)\le a(t)\le a(r_k')$, o sea

$$
(1+i)^{r_k}\le a(t)\le(1+i)^{r_k'}.
$$

Cuando $k\to\infty$, las dos cotas tienden a $(1+i)^t$ por la continuidad de la exponencial, y $a(t)$ queda atrapada: $a(t)=(1+i)^t$. Si $a$ es continua en vez de monótona, el paso 4 es directo: $a(t)=\lim a(r_k)=(1+i)^t$. $\blacksquare$

∎

**Observación 3.7** (Sin monotonía ni continuidad). La hipótesis del paso 4 no se puede quitar. La ecuación $a(s+t)=a(s)\,a(t)$ es la **ecuación funcional de Cauchy** (*Cauchy functional equation*) en su forma multiplicativa, y sin ninguna regularidad admite soluciones raras, no medibles, construidas con el axioma de elección. Ninguna se parece a una función de acumulación: una cantidad de dinero real no da saltos arbitrarios. Para el curso, $a$ siempre es monótona.

*Diagrama: **Esquema de la demostración.** De $a(s+t)=a(s)a(t)$ con $a(1)=1+i$ se obtiene $a(n)=a(1)^n$, luego $a(1/q)^q=a(1)$, luego $a(p/q)=(1+i)^{p/q}$ y, por monotonía (o continuidad), $a(t)=(1+i)^t$ para todo real $t$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-3))

El teorema pasa de un **modelo** (una exponencial) a una **propiedad** (reinvertir sin perder nada). Si un banco asegura que el saldo de una cuenta crece sin importar cuándo se retira y se vuelve a depositar, la cuenta es exponencial. El [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html) llega a la misma conclusión por otro camino: una fuerza de interés constante.

## Tasa efectiva y tasa nominal convertible m veces

En la práctica, el interés casi nunca se capitaliza una vez al año. Una cuenta de ahorros acredita intereses cada mes; un depósito a plazo, cada trimestre. Y el banco anuncia una tasa **anual** aunque el interés se capitalice más seguido. Hay que distinguir dos tasas.

**Definición 3.8** (tasa efectiva y tasa nominal). La **tasa efectiva** (*effective rate*) $i$ de un período es lo que gana realmente un capital de 1 en ese período: $i=a(t+1)/a(t)-1$. La **tasa efectiva anual** es la del año.

Una **tasa nominal anual convertible $m$ veces al año** (*nominal rate compounded $m$ times a year*), que se escribe $i^{(m)}$, es una tasa anunciada: el año se divide en $m$ períodos iguales y en cada uno se aplica la tasa efectiva $i^{(m)}/m$. Para $m=12$ (mensual), $i^{(12)}/12$ es la tasa del mes.

Lo que cambia es el hábito de decir las cosas: «5,8 % nominal mensual» no quiere decir que en un año se gane 5,8 %, sino que cada mes se gana $5{,}8/12=0{,}483333\,\%$, y en un año esas ganancias se componen. Por eso el anuncio es una **tasa por período disfrazada de tasa anual**, y se divide entre $m$ por convención.

**Ejemplo 3.9** (la oferta mensual). Un depósito a «5,8 % nominal convertible mensualmente» gana $0{,}483333\,\%$ al mes. Después de 12 meses, 1 dólar se convierte en $(1{,}00483333)^{12}=1{,}059567$: en el año se gana $5{,}9567\,\%$, no $5{,}8\,\%$. La **tasa efectiva anual** es $5{,}9567\,\%$.

> **Laboratorio interactivo: Mueve m de 1 a 365 y mira cómo crece la tasa efectiva para una misma nominal**
>
> Elige una tasa nominal $j$ y mueve $m$. La curva azul es la tasa efectiva $(1+j/m)^m-1$ en función de $m$; la línea punteada es el límite que alcanzará cuando $m$ crezca sin tope. Los botones llevan $m$ a los valores usuales. Con $j=12\,\%$: $m=1$ da 12 %, $m=2$ da 12,36 %, $m=4$ da 12,5509 %, $m=12$ da 12,6825 % y $m=365$ da 12,7475 %.
>
> La tasa nominal j se divide en m partes iguales, y cada parte gana interés sobre las anteriores. Más capitalizaciones, más efectiva; pero el aumento se frena: el límite es e^j − 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-lab-2

*Diagrama: **Una nominal del 12 % capitalizada cada vez más seguido.** Las barras (con el eje desde 12 %) muestran la tasa efectiva: 12 % con $m=1$; 12,36 % con 2; 12,5509 % con 4; 12,6825 % con 12; 12,7475 % con 365 y, en el límite, 12,7497 %. Cada duplicación de $m$ agrega menos que la anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-4))

## Equivalencia entre tasas efectivas y nominales

**Definición 3.10** (tasas equivalentes). Dos tasas son **equivalentes** (*equivalent rates*) si, aplicadas al mismo capital durante el mismo tiempo, producen el mismo monto. Para el interés compuesto basta comparar un año.

Una nominal $i^{(m)}$ es equivalente a la efectiva $i$ si en un año las dos producen el mismo factor:

$$
1+i=\Bigl(1+\frac{i^{(m)}}{m}\Bigr)^{m}.\tag{3.4}
$$

Despejando una tasa en términos de la otra:

$$
i=\Bigl(1+\frac{i^{(m)}}{m}\Bigr)^{m}-1,\qquad i^{(m)}=m\Bigl[(1+i)^{1/m}-1\Bigr].\tag{3.5}
$$

*Diagrama: **Conversión entre efectiva y nominal.** Arriba, las dos fórmulas de la [(3.5)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-conversion). Abajo, los dos ejemplos con $m=12$: nominal $5{,}8\,\%$ → efectiva $5{,}9567\,\%$, y efectiva $6\,\%$ → nominal $5{,}8411\,\%$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-5))

**Ejemplo 3.11** (una nominal del 12 %). Para $i^{(m)}=12\,\%$: $m=1$ da $i=12\,\%$; $m=2$ da $(1{,}06)^2-1=12{,}36\,\%$; $m=4$ da $(1{,}03)^4-1=12{,}5509\,\%$; $m=12$ da $(1{,}01)^{12}-1=12{,}6825\,\%$; $m=365$ da $12{,}7475\,\%$. Para un millón de capitalizaciones, $12{,}7497\,\%$, que es $e^{0{,}12}-1=12{,}749685\,\%$ (el [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html) demuestra por qué).

La conversión también va de efectiva a nominal. Para el 6 % efectivo de referencia:

| $m$ | 1 | 2 | 4 | 12 | 365 |
|---|---|---|---|---|---|
| $i^{(m)}$ | 6,0000 % | 5,9126 % | 5,8695 % | 5,8411 % | 5,8274 % |

La nominal **baja** al capitalizar más seguido. Es lo contrario del ejemplo anterior, donde la nominal estaba fija y la efectiva subía: son las dos caras de que capitalizar más seguido rinde más. El resultado se demuestra una vez, para todo $m$.

**Proposición 3.12** (el efecto de capitalizar más seguido). Sea $i>0$. (a) La función $m\mapsto i^{(m)}=m[(1+i)^{1/m}-1]$ es decreciente en $m$, con $i^{(1)}=i$; por tanto $i^{(m)}<i$ para todo $m>1$. (b) Para una **nominal fija** $j$, la efectiva $(1+j/m)^m-1$ crece con $m$.

**Demostración · [Proposición 3.12](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#mf03-monotonia).** (a) Sea $\varphi(u)=(1+i)^u$ con $u=1/m\in(0,1]$. Entonces

$$
i^{(m)}=\frac{\varphi(u)-\varphi(0)}{u-0}
$$

es la **pendiente de la secante** de $\varphi$ entre $0$ y $u$. La función $\varphi$ es **convexa** (*convex*: su gráfica se curva hacia arriba; esa propiedad es la **convexidad**, *convexity*), porque $\varphi''(u)=\bigl(\ln(1+i)\bigr)^2(1+i)^u>0$. Y para una función convexa la pendiente de la secante desde un punto fijo crece con el otro extremo: es el lema de las tres cuerdas. Si $x<y<z$, se escribe $y=\lambda x+(1-\lambda)z$ con $\lambda=\frac{z-y}{z-x}$ y la convexidad da $\varphi(y)\le\lambda\varphi(x)+(1-\lambda)\varphi(z)$; como $1-\lambda=\frac{y-x}{z-x}$, al reordenar queda $\frac{\varphi(y)-\varphi(x)}{y-x}\le\frac{\varphi(z)-\varphi(x)}{z-x}$. Al crecer $m$, $u=1/m$ decrece y la pendiente decrece. Con $m=1$ la secante va de $0$ a $1$ y su pendiente es $(1+i)-1=i$.

(b) Sea $i_m$ la efectiva equivalente a la nominal fija $j$ con $m$ conversiones, es decir, $i^{(m)}(i_m)=j$ en la notación de (a), que depende de $i$. Para $m$ fijo, $i\mapsto i^{(m)}$ es creciente. Por (a), a la misma efectiva $i_m$ la nominal con $m+1$ conversiones es menor: $i^{(m+1)}(i_m)<i^{(m)}(i_m)=j=i^{(m+1)}(i_{m+1})$. Como $i\mapsto i^{(m+1)}$ es creciente, esto fuerza $i_m<i_{m+1}$. $\blacksquare$

∎

La conversión también se encadena entre nominales: la efectiva es el puente. Una nominal del 12 % mensual equivale a una efectiva de $12{,}6825\,\%$ y, de ahí, a una nominal trimestral de $4[(1{,}126825)^{1/4}-1]=12{,}1204\,\%$. Y la tasa del **período** (no anualizada) sale de la misma fórmula: al 6 % efectivo anual, el mes rinde $(1{,}06)^{1/12}-1=0{,}486755\,\%$, que es $i^{(12)}/12=5{,}8411/12$: la nominal dividida entre $m$ **es** la tasa efectiva del período.

**Observación 3.13** (Dos usos de «mensual»). «6 % mensual» puede querer decir tres cosas distintas: $0{,}5\,\%$ al mes (nominal), $0{,}486755\,\%$ al mes (equivalente a 6 % efectivo) o 6 % **cada mes**. Los contratos escriben «tasa efectiva anual» y «tasa nominal convertible mensualmente» para evitar la confusión; mejor leer siempre cuál de las dos es.

### Práctica (en la terminal): La tasa efectiva de una nominal del 12 % y el valor de 10 000 dólares

Vas a tabular con NumPy la efectiva equivalente a 12 % nominal con $m=1,2,4,12,365$ y un millón de capitalizaciones, compararla con el límite $e^{0{,}12}-1$ y graficarla. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `tasa_efectiva.py` dentro de `matematica-financiera`. `numpy_financial` usa la convención de signos de **flujo de caja** (*cash flow*, los pagos y cobros a lo largo del tiempo): lo que se paga (el depósito) es **negativo** y lo que se recibe, positivo.

```
"""Tasa efectiva equivalente a una nominal del 12 % convertible m veces al año.

Uso: python tasa_efectiva.py
"""
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt

j = 0.12                                      # tasa nominal anual
ms = np.array([1, 2, 4, 12, 365, 10**6])      # capitalizaciones por año
efectiva = (1 + j / ms) ** ms - 1
limite = np.exp(j) - 1                        # lo que vale en el límite m -> infinito

print(f"{'m':>9} {'efectiva':>12} {'falta para el límite':>22}")
for m, e in zip(ms, efectiva):
    print(f"{m:>9} {100 * e:>10.4f} % {100 * (limite - e):>20.6f} %")
print(f"límite e^0,12 - 1 = {100 * limite:.4f} %")

# numpy_financial usa signos de flujo de caja: lo que se paga (el depósito) es negativo
print("valor final de 10 000 al 6 % en 10 años:", round(npf.fv(0.06, 10, 0, -10000), 2))
print("tasa que lleva 10 000 a 17 908,48 en 10 años:", round(npf.rate(10, 0, -10000, 17908.48), 6))

mm = np.logspace(0, 6, 200)
plt.figure(figsize=(7, 4.2))
plt.semilogx(mm, 100 * ((1 + j / mm) ** mm - 1), label="efectiva (1 + j/m)^m - 1")
plt.axhline(100 * limite, ls="--", color="tab:red", label="límite e^j - 1")
plt.xlabel("m (capitalizaciones por año)")
plt.ylabel("tasa efectiva (%)")
plt.legend()
plt.tight_layout()
plt.savefig("tasa_efectiva.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python tasa_efectiva.py
```

3. Mira la terminal y la figura `tasa_efectiva.png`.

**Qué observar:** la efectiva sube de $12{,}0000\,\%$ ($m=1$) a $12{,}3600\,\%$, $12{,}5509\,\%$, $12{,}6825\,\%$ y $12{,}7475\,\%$ ($m=365$), y con un millón de capitalizaciones llega a $12{,}7497\,\%$, a un millonésimo de punto del límite $e^{0{,}12}-1$. Cada paso agrega menos que el anterior, y en la figura la curva se aplana contra la línea roja. Además, `npf.fv(0.06, 10, 0, -10000)` da $17\,908{,}48$ (positivo, porque es lo que se recibe) y `npf.rate` recupera el $6\,\%$.

> **Laboratorio interactivo: Comparador de ofertas: varias tasas nominales con distinta capitalización convertidas a efectiva y ordenadas de mejor a peor**
>
> Cuatro depósitos, cada uno con su tasa nominal y su forma de capitalizar (anual, semestral, trimestral, mensual o diaria). Cambia cualquier valor y la lista se reordena por tasa efectiva. Las tres primeras filas son las ofertas de Emilia: 5,8 % mensual, 5,9 % trimestral y 6 % anual. Sale ganadora la trimestral, con 6,0318 %.
>
> Cambia una tasa o su forma de capitalizar: la lista se reordena sola. La oferta que anuncia el número más alto no siempre es la mejor.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-lab-4

*Diagrama: **Las tres ofertas de Emilia.** Convertidas a efectiva: 5,8 % mensual → $5{,}9567\,\%$; 5,9 % trimestral → $6{,}0318\,\%$ (la mejor); 6 % anual → $6{,}0000\,\%$. Con 10 000 dólares a 10 años: 17 835,45; 17 962,32 y 17 908,48.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-6))

**Observación 3.14** (Las finanzas de Emilia: tres ofertas). Banco Ejemplo le muestra a Emilia tres productos de ahorro: uno a **5,8 % nominal capitalizado mensualmente**, otro a **5,9 % nominal capitalizado trimestralmente** y un depósito a **6 % efectivo anual**. El de 6 % parece el mejor. Convertidas, las efectivas son $5{,}9567\,\%$, $6{,}0318\,\%$ y $6{,}0000\,\%$: la de 5,9 % trimestral es la mejor, aunque anuncie un número menor. Con 10 000 dólares a 10 años, la diferencia entre la mejor y la peor es de $17\,962{,}32-17\,835{,}45=126{,}87$ dólares.

## Comparación con el interés simple: quién gana antes y después del primer período

Las dos curvas comparten dos puntos: $a(0)=1$ y $a(1)=1+i$. En el primer período la recta del simple y la exponencial del compuesto valen lo mismo en los extremos. ¿Cuál va por encima entre ellos? ¿Y después?

**Teorema 3.15** (simple contra compuesto). Sea $i>0$ y $t>0$. Entonces

$$
(1+i)^t<1+it\quad\text{si }0<t<1,\qquad (1+i)^t=1+it\quad\text{si }t=1,\qquad (1+i)^t>1+it\quad\text{si }t>1.
$$

La idea: la exponencial es convexa, y una función convexa queda **por debajo** de su cuerda entre dos puntos y **por encima** fuera de ellos. La cuerda que une $(0,1)$ con $(1,1+i)$ es justamente la recta del interés simple.

**Demostración · [Teorema 3.15](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#mf03-comparacion).** Sea $\varphi(t)=(1+i)^t$, estrictamente convexa porque $\varphi''(t)=\bigl(\ln(1+i)\bigr)^2(1+i)^t>0$. La recta $r(t)=1+it$ pasa por $(0,1)$ y $(1,1+i)$, los mismos puntos que $\varphi$.

*Caso $0<t<1$.* Se escribe $t=(1-t)\cdot0+t\cdot1$ y se aplica la convexidad estricta:

$$
\varphi(t)<(1-t)\varphi(0)+t\,\varphi(1)=(1-t)+t(1+i)=1+it.
$$

*Caso $t>1$.* Se escribe $1=\bigl(1-\tfrac1t\bigr)\cdot0+\tfrac1t\cdot t$, y se aplica la convexidad:

$$
\varphi(1)<\Bigl(1-\frac1t\Bigr)\varphi(0)+\frac1t\,\varphi(t),\quad\text{es decir,}\quad 1+i<1-\frac1t+\frac{\varphi(t)}t.
$$

Multiplicando por $t>0$ y despejando, $\varphi(t)>t(1+i)-t+1=1+it$. El caso $t=1$ es igualdad por definición. $\blacksquare$

∎

*Diagrama: **Las dos curvas, con una tasa exagerada del 20 %.** Para que la separación se vea, la gráfica usa $i=0{,}20$: la recta $1+0{,}2t$ y la exponencial $1{,}2^t$ se cortan en $t=1$ (valen $1{,}2$). Antes, la recta va ligeramente arriba (naranja); después, la exponencial se despega y a los 3 años vale $1{,}728$ contra $1{,}6$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-7))

Con las tasas reales la diferencia en el primer período es mínima y por eso suele ignorarse. Con el ahorro de Emilia, $C=10\,000$ y $i=6\,\%$:

| $t$ (años) | 0,25 | 0,5 | 1 | 2 | 5 | 10 |
|---|---|---|---|---|---|---|
| Simple | 10 150,00 | 10 300,00 | 10 600,00 | 11 200,00 | 13 000,00 | 16 000,00 |
| Compuesto | 10 146,74 | 10 295,63 | 10 600,00 | 11 236,00 | 13 382,26 | 17 908,48 |

A 3 meses, el simple da 3,26 dólares más; a los 5 años, el compuesto da 382,26 más; a los 10, 1 908,48 más. Eso explica una convención de los contratos: para **fracciones de un período**, muchos bancos aplican la fórmula de interés simple sobre la fracción (la **convención lineal**, *linear convention*): $(1+i)^n(1+if)$ en vez de $(1+i)^{n+f}$. Es una regla de contrato, no una consecuencia del modelo exponencial, y por el teorema siempre da un poco más a quien presta.

*Diagrama: **¿Simple o compuesto?** La primera pregunta es qué pasa con el interés: si se retira o se paga, es simple; si se suma al capital, compuesto. Dentro del compuesto, con un plazo entero de períodos se usa $(1+i)^n$; con fracción, el exponente $t$ o la convención lineal del contrato.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-8))

El tiempo que tarda un capital en duplicarse resume la diferencia. A interés simple al 6 % se duplica cuando $0{,}06\,t=1$, es decir, en $16{,}67$ años; a interés compuesto, en $11{,}896$ años (se calcula en la sección siguiente).

## Valor actual y el factor de descuento v

Hasta aquí se pregunta cuánto vale hoy un capital en el futuro. La pregunta inversa también es frecuente: ¿cuánto hay que poner hoy para tener un monto dado en el futuro?

**Definición 3.16** (factor de descuento y valor actual). El **factor de descuento** (*discount factor*) es $v=(1+i)^{-1}=\dfrac1{1+i}$. El **valor actual** (*present value*) de un capital $C$ que vence dentro de $t$ períodos es el capital que hoy crece hasta $C$:

$$
VA=C\,(1+i)^{-t}=C\,v^{t}.\tag{3.6}
$$

Como $a(t)\,a(t)^{-1}=1$, descontar es deshacer la acumulación: $v^t=1/a(t)$. Por la [(3.3)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-cauchy), $v^{s+t}=v^s\,v^t$, y como $v<1$ cuando $i>0$, $v^t$ decrece al alejarse la fecha: el dinero de mañana vale menos que el de hoy. Con la tasa de referencia, $v=0{,}943396$.

**Ejemplo 3.17** (valor actual de una promesa). Si dentro de 10 años le deben a Emilia 10 000 dólares y la tasa es 6 % efectivo, hoy esa promesa vale $10\,000\cdot1{,}06^{-10}=10\,000\cdot0{,}558395=5\,583{,}95$ dólares. Es el camino inverso del ahorro: 10 000 de hoy llegan a 17 908,48, y 10 000 del año 10 equivalen a 5 583,95 de hoy.

*Diagrama: **Capitalizar y descontar sobre la misma línea de tiempo.** Hacia arriba va lo que Emilia recibe y hacia abajo lo que paga; las flechas punteadas son valores trasladados. Abajo, el depósito de 10 000 que Emilia hace en el año 0 se traslada al año 10 como 17 908,48, al multiplicar por $1{,}06^{10}=1{,}790848$. Arriba, el cobro de 10 000 que espera en el año 10 vale 5 583,95 en el año 0, al multiplicar por $v^{10}=0{,}558395$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-9))

Las mismas fórmulas permiten despejar el plazo y la tasa. De $C(1+i)^n=A$ se obtienen

$$
n=\frac{\ln(A/C)}{\ln(1+i)},\qquad i=\Bigl(\frac AC\Bigr)^{1/n}-1.\tag{3.7}
$$

**¿Cuánto se tarda en duplicar?** Con $A=2C$, $n=\ln2/\ln(1+i)$. Al 6 %, $n=0{,}693147/0{,}058269=11{,}8957$ años, es decir, $11{,}896$ años (11 años y 10,7 meses). **¿Qué tasa duplica en 10 años?** $i=2^{1/10}-1=7{,}177\,\%$.

La **regla del 72** (*rule of 72*) es un atajo mental: el capital se duplica en unos $72/(100\,i)$ años, o $72/6=12$ años al 6 %. Se explica con el desarrollo del logaritmo: $\ln(1+i)=i-\frac{i^2}2+\frac{i^3}3-\cdots\approx i\bigl(1-\frac i2\bigr)$, así que

$$
n=\frac{\ln2}{\ln(1+i)}\approx\frac{0{,}693}{i}\Bigl(1+\frac i2\Bigr)=\frac{0{,}693}i+0{,}347.
$$

La regla compensa ese $0{,}347$: $0{,}72/i$ y $0{,}693/i+0{,}347$ coinciden cuando $0{,}027/i=0{,}347$, es decir, cerca de $i=8\,\%$. Por eso funciona mejor entre 6 % y 10 %. Con tasas bajas sobrestima (al 2 %, regla 36 contra exacto 35,00); con tasas altas subestima (al 24 %, regla 3 contra exacto 3,22). Se usa 72 y no 69,3 porque 72 tiene muchos divisores (2, 3, 4, 6, 8, 9, 12), y eso facilita la cuenta mental.

*Diagrama: **La regla del 72 frente al valor exacto.** Años para duplicar según la tasa efectiva de 2 % a 24 %: la curva azul es $\ln2/\ln(1+i)$ y los puntos naranjas, $72/i$. Al 6 %, exacto 11,896 y regla 12. Los puntos caen casi sobre la curva entre 6 % y 10 %.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-diagrama-10))

> **Laboratorio interactivo: Regla del 72: predice en cuántos años se duplica un capital y compáralo con el valor exacto para varias tasas**
>
> Elige una tasa y escribe tu predicción de años para duplicar; «Comprobar» compara con el valor exacto. La gráfica muestra la curva exacta y la regla del 72, y una tabla da el error de la regla en ocho tasas. Con 6 %: exacto 11,896, regla 12.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#03-lab-5

Un último comentario sobre el vocabulario. El **valor actual** y la **tasa de descuento** (*discount rate*) se explican con interés compuesto en el [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html), donde aparece la otra tasa, $d$, y las identidades $d=iv$ y $d=1-v$; aquí basta el factor $v$.

> **En la práctica.** **Dónde vive esta idea.** Las hojas de cálculo traen las funciones de este capítulo: `VF(0,06; 10; 0; -10000)` da 17 908,48; `INT.EFECTIVO(0,058; 12)` convierte una nominal mensual en efectiva (5,9567 %) y `TASA.NOMINAL(0,06; 12)` hace el camino inverso (5,8411 %); en inglés, `FV`, `EFFECT` y `NOMINAL`. En Python, `numpy_financial.fv`, `pv` y `rate`. Los simuladores de ahorro y de crédito de la banca en línea calculan con esas fórmulas, y la **tasa efectiva anual** es el dato que las normas de protección al consumidor financiero suelen exigir que se muestre junto a la nominal, precisamente para que se puedan comparar ofertas como las de Emilia. El **core bancario** (*core banking*) acredita el interés de una cuenta cada día con la nominal dividida entre 365 o 360, y por eso una cuenta «a 5,8 % nominal» rinde en la práctica casi la efectiva de $m=365$. Las convenciones de días (actual/365, 30/360) de los sistemas de tesorería son las que fijan qué es un «período» en cada contrato. QuantLib ofrece `ql.InterestRate` con la capitalización elegida (anual, mensual, continua) y la convierte a otra equivalente.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Emilia deja 10 000 dólares siete años al 6 % efectivo anual. ¿Cuánto tiene al final y cuánto es interés sobre interés?

**Pista.** $A=C(1+i)^7$. Compara con el simple, $C(1+7i)$.

**Solución.** $A=10\,000\cdot1{,}06^7=15\,036{,}30$ dólares. A interés simple tendría $10\,000(1+0{,}42)=14\,200$. El interés sobre interés es $15\,036{,}30-14\,200=836{,}30$ dólares.

**Ejercicio 3.2** ★☆☆. Halla la tasa efectiva anual equivalente a un 9 % nominal convertible trimestralmente.

**Pista.** Cada trimestre se gana $9/4=2{,}25\,\%$. Aplica la [(3.5)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-conversion).

**Solución.** $i=(1{,}0225)^4-1=9{,}3083\,\%$.

**Ejercicio 3.3** ★★☆. ¿Cuánto debe depositar hoy Emilia para tener 25 000 dólares dentro de 8 años, si le pagan 6 % efectivo anual?

**Pista.** Es el valor actual [(3.6)](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#eq:mf03-va) de 25 000 con $n=8$.

**Solución.** $VA=25\,000\cdot1{,}06^{-8}=25\,000/1{,}593848=15\,685{,}31$ dólares.

**Ejercicio 3.4** ★★☆. ¿A qué tasa efectiva anual se duplica un capital en 8 años? Compara con lo que da la regla del 72.

**Pista.** Usa $i=2^{1/8}-1$.

**Solución.** $i=2^{1/8}-1=9{,}0508\,\%$. La regla da $72/8=9\,\%$: una aproximación excelente.

**Ejercicio 3.5** ★★☆. Banco Ejemplo ofrece a Emilia un depósito a 6 % nominal convertible mensualmente, y otro a 6,1 % efectivo anual. ¿Cuál conviene?

**Pista.** Convierte el primero a efectiva con $m=12$.

**Solución.** $(1+0{,}06/12)^{12}-1=1{,}005^{12}-1=6{,}1678\,\%>6{,}1\,\%$: conviene el nominal mensual aunque su número sea menor.

**Ejercicio 3.6** ★★☆. Demuestra que la nominal semestral equivalente a la efectiva $i$ es $i^{(2)}=\dfrac{2i}{1+\sqrt{1+i}}$ y calcúlala para $i=6\,\%$.

**Pista.** Parte de $i^{(2)}=2(\sqrt{1+i}-1)$ y multiplica y divide por $\sqrt{1+i}+1$.

**Solución.** $2(\sqrt{1+i}-1)=2\dfrac{(\sqrt{1+i}-1)(\sqrt{1+i}+1)}{\sqrt{1+i}+1}=\dfrac{2\,i}{1+\sqrt{1+i}}$. Con $i=0{,}06$: $\sqrt{1{,}06}=1{,}029563$ y $i^{(2)}=0{,}12/2{,}029563=5{,}9126\,\%$.

**Ejercicio 3.7** ★★★. Demuestra que si $a$ es una función de acumulación **derivable** con $a(s+t)=a(s)\,a(t)$, entonces $a'(t)=a'(0)\,a(t)$ y $a(t)=(1+i)^t$ con $\ln(1+i)=a'(0)$.

**Pista.** Deriva la ecuación respecto de $s$ y evalúa en $s=0$. Luego resuelve $y'=ky$ con $y(0)=1$ (el [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html) lo hace con la fuerza de interés).

**Solución.** Derivando respecto de $s$: $a'(s+t)=a'(s)\,a(t)$. Con $s=0$, $a'(t)=a'(0)\,a(t)$. Sea $k=a'(0)$. Entonces $\dfrac{d}{dt}\bigl(a(t)e^{-kt}\bigr)=a'(t)e^{-kt}-k\,a(t)e^{-kt}=0$, así que $a(t)e^{-kt}$ es constante, igual a su valor en 0, que es 1. De aquí, $a(t)=e^{kt}=(e^k)^t$, y $1+i=a(1)=e^k$ da $k=\ln(1+i)$.

**Ejercicio 3.8** ★★★. Demuestra que $f(i)=100\,i\cdot n(i)$, con $n(i)=\ln2/\ln(1+i)$ los años para duplicar, es creciente en $i$, que tiende a $69{,}3$ cuando $i\to0$, y halla la tasa para la que vale exactamente 72.

**Pista.** $f(i)=100\ln2\cdot i/\ln(1+i)$. Basta ver que $g(i)=\ln(1+i)/i$ es decreciente. Deriva y usa $\ln(1+i)>i/(1+i)$.

**Solución.** $g'(i)=\dfrac{\frac i{1+i}-\ln(1+i)}{i^2}<0$ porque $\ln(1+i)>\frac i{1+i}$ (por ejemplo, porque $\ln(1+i)=\int_0^i\frac{dx}{1+x}>\frac i{1+i}$). Por tanto $g$ decrece y $f$ crece. Como $g(i)\to1$ cuando $i\to0$ (derivada del logaritmo en 1), $f\to100\ln2=69{,}31$. La condición $f(i)=72$ equivale a $i/\ln(1+i)=72/69{,}31=1{,}0387$, que se resuelve numéricamente: $i\approx7{,}85\,\%$.

## Con la IA

### Prompt para la IA: Convierte y compara ofertas

```
Te voy a dar cuatro ofertas de ahorro, algunas con tasa nominal y otras con tasa efectiva, con distintas capitalizaciones. Pídeme que yo calcule la tasa efectiva anual de cada una antes de decirme la tuya, ordena las ofertas de mejor a peor y señala si confundí la tasa del período con la anual. Corrígeme con la fórmula $(1+i^{(m)}/m)^m-1$ cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a pegarte mi demostración de que una función de acumulación monótona con $a(s+t)=a(s)\,a(t)$ y $a(1)=1+i$ es $(1+i)^t$. Revisa si cubro los enteros, los inversos de enteros, los racionales y los reales, y dónde uso la monotonía. Dime el primer paso que no se justifica, sin escribirme la demostración completa.
```

## La idea clave

El interés compuesto suma el interés ganado al capital: $A(n)=C(1+i)^n$ y, para todo plazo, $a(t)=(1+i)^t$. Su propiedad $a(s+t)=a(s)\,a(t)$ dice que reinvertir en cualquier fecha no cambia el resultado, y el [Teorema 3.6](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html#mf03-unicidad) demuestra que solo la exponencial la cumple. Un banco anuncia una tasa nominal $i^{(m)}$, que se aplica en $m$ partes iguales, y la efectiva sale de $1+i=(1+i^{(m)}/m)^m$: capitalizar más seguido rinde más y se aplana hacia un límite. Frente al simple, el compuesto va por debajo en el primer período, coincide en $t=1$ y gana siempre después. El valor actual es el camino inverso, con el factor $v=1/(1+i)$. **Una función de acumulación con $a(s+t)=a(s)\,a(t)$ es necesariamente exponencial: eso es el interés compuesto.**

## Pruébate

### Pruébate

- **¿Qué dice la propiedad $a(s+t)=a(s)\,a(t)$ en palabras?**
  Respuesta: Que invertir $s+t$ años seguidos da lo mismo que invertir $s$ años, cobrar todo y reinvertir $t$ años más.
- **¿En qué se diferencian la tasa efectiva y la nominal convertible $m$ veces?**
  Respuesta: La nominal es anunciada y se divide entre $m$ para cada período; la efectiva es lo que realmente se gana en el año: $(1+i^{(m)}/m)^m-1$.
- **¿Cuál es la efectiva de un 5,8 % nominal mensual?**
  Respuesta: $5{,}9567\,\%$, porque $(1+0{,}058/12)^{12}-1=0{,}059567$.
- **¿Quién gana a los seis meses, el simple o el compuesto?**
  Respuesta: El simple, por poco: $(1+i)^{1/2}<1+i/2$ por la convexidad de la exponencial. Después del primer año gana siempre el compuesto.
- **¿Por qué la nominal baja al capitalizar más seguido, para una misma efectiva?**
  Respuesta: Porque $i^{(m)}$ es la pendiente de una secante de una función convexa, y esa pendiente decrece al acercar el extremo al origen.
- **¿Cuánto vale hoy una promesa de 10 000 dólares dentro de 10 años al 6 %?**
  Respuesta: $5\,583{,}95$ dólares, es decir, $10\,000\cdot v^{10}$ con $v=1/1{,}06$.
- **¿En cuánto tiempo se duplica un capital al 6 % efectivo y qué da la regla del 72?**
  Respuesta: En $11{,}896$ años; la regla da $72/6=12$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre el APR y el APY que se anuncian en Estados Unidos, y cuál corresponde a la tasa efectiva de este capítulo?
   Pista: busca «APR vs APY compound interest».
2. ¿Cómo se construye una base de Hamel de los reales sobre los racionales?
   Pista: busca «Hamel basis construction Zorn's lemma».
3. ¿Qué diferencia hay entre «actual/actual» y «actual/365» cuando el año es bisiesto, y por qué importa en un crédito de varios años?
   Pista: busca «actual/actual vs actual/365 leap year day count».
4. ¿Por qué el interés compuesto se llama a veces «la octava maravilla del mundo» y de quién es la cita?
   Pista: busca «compound interest eighth wonder of the world quote origin».
5. ¿Qué es la tasa de costo efectivo o el costo financiero total que obliga a informar la normativa de protección al consumidor financiero?
   Pista: busca «tasa de costo efectivo anual regulación consumidor financiero».

## Para saber más

### Para saber más

- [Compound interest](https://en.wikipedia.org/wiki/Compound_interest) · el interés compuesto, la fórmula, la tasa efectiva y la nominal y la regla del 72, en inglés
- [Rule of 72](https://en.wikipedia.org/wiki/Rule_of_72) · la regla, su error según la tasa y la variante del 69,3, en inglés
- [Cauchy's functional equation](https://en.wikipedia.org/wiki/Cauchy%27s_functional_equation) · la ecuación f(x+y)=f(x)f(y) y las condiciones que fuerzan la exponencial, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/api.html) · la referencia de fv, pv, rate y las demás funciones financieras, y su convención de signos, en inglés
- [Función INT.EFECTIVO (EFFECT)](https://support.microsoft.com/en-us/office/effect-function-910d4e4c-79e2-4009-95e6-507e04f11bc4) · la conversión de nominal a efectiva en una hoja de cálculo, en inglés
- [Cálculo: límites](https://aaramirez.github.io/mate-calculo/02-limites.html) · el límite del que depende la sección de m\to\infty, en el [cap. 4](04-fuerza-de-interes.html)
- [Sucesiones y series: el número e](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) · la sucesión (1+1/m)^m y su límite

---

# Interés continuo y la fuerza de interés

*¿Qué pasa si un banco capitaliza cada mes, cada día, cada segundo? La tasa efectiva sube con cada recorte del período, pero no sin tope: se acerca a $e^{j}-1$, donde $j$ es la nominal. Ese límite define la tasa continua, y su versión instantánea, la fuerza de interés $\delta(t)=a'(t)/a(t)$, mide a qué ritmo relativo crece el dinero en cada momento. El capítulo demuestra el límite (con una desigualdad que da la monotonía y el cálculo del logaritmo que da el valor), define $\delta$ como derivada logarítmica, demuestra el teorema central $a(t)=\exp\int_0^t\delta(s)\,ds$ y lo usa para valorar capitales con fuerzas variables, incluida la que sube un punto por año. Con fuerza constante sale el interés compuesto; con cualquier otra, el valor del dinero depende de las dos fechas y no solo de su distancia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) dejó una pregunta abierta: capitalizar con más frecuencia sube la **tasa efectiva** (*effective rate*), pero cada paso agrega menos. ¿Hay un techo? Sí, y se llama **interés continuo** (*continuous compounding*). Este capítulo lo demuestra, lo lleva de una tasa constante a una **fuerza de interés** (*force of interest*) que puede cambiar en cada instante y deduce que toda función de acumulación se recupera de su fuerza integrándola.

**Observación 4.1** (Las finanzas de Emilia). **Emilia Tobar** lee la letra pequeña de una cuenta de inversión de **Banco Ejemplo**, cuyo rendimiento «se capitaliza continuamente» y sube con el tiempo: la tasa instantánea es $\delta(t)=0{,}05+0{,}01\,t$ por año (5 % hoy, 6 % dentro de un año, 10 % en cinco). Quiere saber en cuánto convierte esa cuenta sus 10 000 dólares. La respuesta, al final del capítulo, es 14 549,91 en 5 años y 27 182,82 en 10. En el camino necesita lo que sigue: qué es capitalizar continuamente, qué es una fuerza de interés y cómo se integra.

## El límite de (1 + i/m)ᵐ (el cálculo del límite está en Cálculo en una variable)

Si un banco acredita un interés de $j/m$ cada $1/m$ de año, el factor anual es $(1+j/m)^m$. Con $j=12\,\%$ el cap. 3 calculó $m=1,2,4,12,365$ y $10^6$: 12 %, 12,36 %, 12,5509 %, 12,6825 %, 12,7475 % y 12,7497 %. La sucesión de factores crece y parece detenerse. Dos preguntas la describen: ¿crece siempre? ¿A qué número se acerca?

> **Imagínalo así.** Cortas un pastel en $m$ pedazos y repartes uno cada $1/m$ de año. Con pocos pedazos, el interés queda sin trabajar largo rato; con muchos, cada pedazo se reinvierte casi al instante. Pero un pedazo cortado en la mitad no aporta el doble: la ganancia por reinvertir más seguido existe y se achica hasta casi desaparecer.

**Teorema 4.2** (el límite de (1 + x/m)^m). Para todo número real $x$,

$$
\lim_{m\to\infty}\Bigl(1+\frac xm\Bigr)^{m}=e^{x}.\tag{4.1}
$$

Además, si $x>0$, la sucesión $\bigl(1+x/m\bigr)^m$ es **estrictamente creciente** en $m$, así que $e^x$ es su **supremo** (*supremum*, la menor de las cotas superiores).

La idea: el logaritmo vuelve el exponente un factor, $m\ln(1+x/m)$, y ese producto tiene límite porque $\ln$ tiene derivada 1 en el punto 1. La monotonía sale de comparar medias.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-limite).** **El valor del límite.** Sea $x\neq0$ y $m>|x|$, de modo que $1+x/m>0$. Entonces

$$
\Bigl(1+\frac xm\Bigr)^m=\exp\Bigl(m\ln\bigl(1+\tfrac xm\bigr)\Bigr)=\exp\Bigl(x\cdot\frac{\ln(1+h)}{h}\Bigr),\qquad h=\frac xm.
$$

Cuando $m\to\infty$, $h\to0$ y $\ln(1+h)/h\to1$, porque ese cociente es el cociente incremental de $\ln$ en el punto 1, donde la derivada vale $1/1=1$ ([Cálculo, cap. 4](https://aaramirez.github.io/mate-calculo/04-derivada.html)). El exponente tiende a $x$ y, por la continuidad de la exponencial, el límite es $e^x$. Con $x=0$ la sucesión es constante, 1.

**La monotonía.** Sea $x>0$ y $m\ge1$. Se aplica la desigualdad entre la media geométrica y la aritmética a los $m+1$ números positivos formados por $m$ copias de $1+x/m$ y un 1:

$$
\Bigl[\Bigl(1+\frac xm\Bigr)^m\cdot1\Bigr]^{1/(m+1)}\le\frac{m\bigl(1+\frac xm\bigr)+1}{m+1}=\frac{m+1+x}{m+1}=1+\frac x{m+1}.
$$

Al elevar a la $m+1$ queda $\bigl(1+\frac xm\bigr)^m\le\bigl(1+\frac x{m+1}\bigr)^{m+1}$. La igualdad exige que los $m+1$ números sean iguales, es decir, $1+x/m=1$, y eso es imposible con $x>0$: la desigualdad es estricta. $\blacksquare$

∎

Las dos pruebas usan hechos del curso de [Cálculo](https://aaramirez.github.io/mate-calculo/02-limites.html) (el límite $\ln(1+h)/h$) y de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html), donde el número $e$ aparece como límite de $(1+1/m)^m$ por el mismo camino de monotonía y cota. Aquí lo que importa es la consecuencia financiera.

*Diagrama: **La sucesión $(1+1/m)^m$.** Con $x=1$ y $m$ en escala logarítmica de 1 a 10 000: vale $2$ con $m=1$, $2{,}25$ con $m=2$, $2{,}6130$ con $m=12$, $2{,}7146$ con $m=365$ y $2{,}71815$ con $m=10\,000$. Sube sin cruzar la línea punteada, $e=2{,}718282$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-1))

*Diagrama: **Por qué la sucesión tiene límite y vale $e^x$.** Cuatro pasos: crece con $m$ (media geométrica menor que aritmética), el logaritmo convierte el exponente en $m\ln(1+x/m)$, ese producto tiende a $x$ y la exponencial es continua. Abajo, los primeros términos de $x=1$: $2$, $2{,}25$, $2{,}3704$, $2{,}4414$, y $m=12$: $2{,}6130$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-2))

**Corolario 4.3** (la efectiva de una nominal tiene techo). Para una nominal $j>0$ y todo $m\ge1$, la tasa efectiva $\bigl(1+j/m\bigr)^m-1$ crece con $m$ y es menor que $e^{j}-1$; y se acerca a $e^j-1$ tanto como se quiera para $m$ grande.

**Demostración · [Corolario 4.3](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-tope).** Es el [Teorema 4.2](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-limite) con $x=j$: la sucesión es estrictamente creciente con supremo $e^j$. Restando 1 queda el enunciado. $\blacksquare$

∎

Con $j=12\,\%$, el techo es $e^{0{,}12}-1=12{,}7497\,\%$. Capitalizar cada segundo ($m=31\,536\,000$) ya da $12{,}7497\,\%$, el techo hasta el cuarto decimal, y capitalizar cada día da $12{,}7475\,\%$: entre uno y otro hay 0,002 puntos. Por eso capitalizar «continuamente» no regala nada espectacular al cliente; lo que sí da es una fórmula limpia.

> **Laboratorio interactivo: El límite en vivo: aumenta m y mira (1 + i/m)ᵐ acercarse a la exponencial, con los dígitos que se van estabilizando**
>
> Elige la tasa $i$ (por defecto 12 %) y mueve $m$ de 1 a 1 000 000 en escala logarítmica, o usa los botones. La lectura muestra $(1+i/m)^m$ con diez decimales; los dígitos en verde son los que ya coinciden con $e^i$, y los naranjas, los que todavía no. La gráfica sube hacia la línea punteada. Con $i=12\,\%$ y $m=12$ sale $1{,}126825$, el $12{,}6825\,\%$ efectivo del capítulo anterior.
>
> El deslizador de m recorre 1 a 1 000 000 en escala logarítmica. Los dígitos en verde ya coinciden con e^i; los naranjas todavía no.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-lab-2

## La tasa continua y la equivalencia entre tasas efectivas, nominales y continua

**Definición 4.4** (capitalización continua y tasa continua). La **capitalización continua** (*continuous compounding*) es el límite de capitalizar $m$ veces al año cuando $m\to\infty$. Una nominal $\delta$ **capitalizada continuamente** (*nominal rate compounded continuously*), o **tasa continua**, hace crecer 1 dólar durante $t$ años hasta

$$
a(t)=e^{\delta t}.\tag{4.2}
$$

Para un año, $a(1)=e^\delta$. Si la tasa efectiva anual es $i$, entonces $1+i=e^\delta$:

$$
\delta=\ln(1+i),\qquad i=e^{\delta}-1.\tag{4.3}
$$

La tasa continua equivalente a una efectiva de 6 % es $\delta=\ln1{,}06=0{,}058269$, es decir, $5{,}8269\,\%$. Y con una nominal continua del 12 %, la efectiva es $e^{0{,}12}-1=12{,}7497\,\%$.

La equivalencia con las nominales de $m$ conversiones, que el cap. 3 demostró decrecientes en $m$, tiene aquí su extremo:

**Proposición 4.5** (las nominales bajan hasta la continua). Sea $i>0$. Para $m\ge1$ la nominal equivalente $i^{(m)}=m\bigl[(1+i)^{1/m}-1\bigr]$ cumple

$$
i=i^{(1)}>i^{(2)}>i^{(4)}>\cdots>i^{(m)}>\cdots>\delta,\qquad\lim_{m\to\infty}i^{(m)}=\delta=\ln(1+i).
$$

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-escalera).** La sucesión $i^{(m)}$ es estrictamente decreciente en $m$ por la [proposición del cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) (pendiente de la secante de una función convexa). Su límite es la derivada en 0 de $\varphi(u)=(1+i)^u=e^{u\ln(1+i)}$, porque

$$
i^{(m)}=\frac{\varphi(1/m)-\varphi(0)}{1/m-0}\xrightarrow[m\to\infty]{}\varphi'(0)=\ln(1+i)=\delta.
$$

Una sucesión estrictamente decreciente queda siempre por encima de su límite, así que $i^{(m)}>\delta$ para todo $m$. $\blacksquare$

∎

Con la tasa de referencia, $i=6\,\%$:

| $m$ | $i^{(m)}$ |
|---|---|
| 1 | 6,0000 % |
| 2 | 5,9126 % |
| 4 | 5,8695 % |
| 12 | 5,8411 % |
| 365 | 5,8274 % |
| $\infty$ | $\delta=5{,}8269\,\%$ |

*Diagrama: **La escalera de tasas para un 6 % efectivo.** De arriba abajo: efectiva 6,0000; nominal semestral 5,9126; trimestral 5,8695; mensual 5,8411; diaria 5,8274 y la tasa continua $\delta=5{,}8269$. El eje empieza en 5,80: las seis tasas dicen lo mismo, solo cambia cómo se anuncian.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-3))

**Ejemplo 4.6** (la misma nominal, dos capitalizaciones). Un depósito a «5,8 % nominal» da, capitalizado mensualmente, $5{,}9567\,\%$ efectivo (cap. 3). Si se capitaliza continuamente, $e^{0{,}058}-1=5{,}9715\,\%$: apenas 0,015 puntos más. La diferencia entre capitalizar cada mes y hacerlo sin pausa es menor que la que hay entre dos bancos que redondean distinto.

El resumen práctico es una tabla de tres lenguajes para la misma realidad: efectiva ($i$), nominal convertible $m$ veces ($i^{(m)}$) y continua ($\delta$). Se pasa de una a otra con $1+i=(1+i^{(m)}/m)^m=e^{\delta}$. La cadena completa, que incluye la **tasa de descuento** $d$, se cierra en el [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html).

## La fuerza de interés como derivada logarítmica

La tasa continua $\delta$ es constante. Pero el rendimiento de una cuenta puede cambiar con el tiempo, y entonces hace falta una tasa que valga en un instante. Se obtiene midiendo cuánto crece el capital en un intervalo muy corto, en proporción a lo que había.

**Definición 4.7** (fuerza de interés). Sea $a$ una función de acumulación derivable, con $a(t)>0$. La **fuerza de interés** (*force of interest*) en el instante $t$ es

$$
\delta(t)=\frac{a'(t)}{a(t)}.\tag{4.4}
$$

Como $A(t)=A(0)\,a(t)$, también $\delta(t)=A'(t)/A(t)$: no depende del capital inicial.

Para ver por qué es una tasa instantánea, se mide la tasa efectiva de un intervalo corto y se la expresa por unidad de tiempo:

$$
\frac1h\Bigl(\frac{a(t+h)}{a(t)}-1\Bigr)=\frac{a(t+h)-a(t)}{h\,a(t)}\xrightarrow[h\to0]{}\frac{a'(t)}{a(t)}=\delta(t).
$$

Es la nominal $i^{(m)}$ con $h=1/m$, calculada en el instante $t$, cuando $m\to\infty$: la tasa nominal con capitalización continua en ese momento.

**Proposición 4.8** (la derivada logarítmica). Si $a$ es derivable y positiva, entonces $\ln a$ es derivable y $\delta(t)=\dfrac{d}{dt}\ln a(t)$.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-logaritmo).** Por la regla de la cadena, $\dfrac{d}{dt}\ln a(t)=\dfrac1{a(t)}\,a'(t)=\delta(t)$. $\blacksquare$

∎

La fuerza de interés es la **derivada logarítmica** (*logarithmic derivative*) de $a$, es decir, la **pendiente de $\ln a(t)$**. Es la razón por la que $\delta$ se llama también tasa de crecimiento relativo: si $\ln a$ sube con pendiente 0,10, el capital crece un 10 % por año en ese instante, en el sentido de la derivada.

*Diagrama: **La fuerza es la pendiente de $\ln a(t)$.** Para $\delta(t)=0{,}05+0{,}01t$, $\ln a(t)=0{,}05t+0{,}005t^2$. En $t=5$ la curva vale $0{,}375$ y su tangente tiene pendiente $0{,}10=\delta(5)$: el triángulo de base 1 tiene altura $0{,}10$. En $t=0$ la pendiente es $0{,}05$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-4))

**Ejemplo 4.9** (tres funciones, tres fuerzas). (a) **Interés compuesto**, $a(t)=(1+i)^t$: $a'(t)=\ln(1+i)\,(1+i)^t$ y $\delta(t)=\ln(1+i)$, **constante**. Con 6 % efectivo, $\delta=0{,}058269$.

(b) **Interés simple**, $a(t)=1+it$: $a'(t)=i$ y $\delta(t)=\dfrac i{1+it}$, que **decrece**. Con $i=6\,\%$: $\delta(0)=6\,\%$, $\delta(1)=5{,}66\,\%$, $\delta(5)=4{,}62\,\%$ y $\delta(10)=3{,}75\,\%$. La explicación es esta: el interés simple paga siempre los mismos 600 dólares, pero el saldo crece, así que cada año esos 600 son una fracción menor del dinero que hay.

(c) $a(t)=e^{0{,}05t+0{,}005t^2}$: $a'(t)=(0{,}05+0{,}01t)\,a(t)$ y $\delta(t)=0{,}05+0{,}01\,t$, **creciente**.

*Diagrama: **De $a(t)$ a $\delta(t)$ y de vuelta.** Derivar el logaritmo de $a$ da la fuerza; integrar la fuerza y aplicar la exponencial devuelve $a$. Las tres filas son los ejemplos: $(1+i)^t\leftrightarrow\ln(1+i)$; $1+it\leftrightarrow i/(1+it)$; $e^{0{,}05t+0{,}005t^2}\leftrightarrow0{,}05+0{,}01t$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-5))

Una consecuencia inmediata: $a$ es creciente si y solo si $\delta\ge0$, porque $a>0$ y $a'=\delta a$. Y $\delta$ se mide en **años elevado a menos uno**: si el tiempo se mide en meses, $\delta$ se divide entre 12.

## Teorema: a(t) = exp(∫ δ(s) ds) (demostración)

La definición va de $a$ a $\delta$. El teorema va en sentido contrario, y es el resultado central del capítulo.

**Teorema 4.10** (a(t) = exp ∫ δ). Sea $a:[0,\infty)\to(0,\infty)$ derivable, con $a(0)=1$ y $\delta=a'/a$ continua. Entonces para todo $t\ge0$

$$
a(t)=\exp\Bigl(\int_0^t\delta(s)\,ds\Bigr).\tag{4.5}
$$

Recíprocamente, si $\delta:[0,\infty)\to\mathbb R$ es continua, la función definida por [(4.5)](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#eq:mf04-exp-int) es derivable, cumple $a(0)=1$, $a>0$ y su fuerza de interés es $\delta$.

La idea: $\delta$ es la derivada de $\ln a$ (proposición anterior), así que $\ln a$ es una primitiva de $\delta$, y el teorema fundamental del cálculo las recupera.

**Demostración · [Teorema 4.10](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-exp-int).** Por el [Proposición 4.8](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-logaritmo), $\ln a$ es derivable con derivada $\delta$, continua por hipótesis. Entonces $\ln a$ es de clase $C^1$ y el teorema fundamental del cálculo ([Cálculo, cap. 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html)) da

$$
\ln a(t)-\ln a(0)=\int_0^t\delta(s)\,ds.
$$

Como $a(0)=1$, $\ln a(0)=0$, y aplicando la exponencial a los dos lados queda [(4.5)](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#eq:mf04-exp-int).

Recíprocamente, sea $G(t)=\int_0^t\delta(s)\,ds$. Por el teorema fundamental, $G$ es derivable con $G'=\delta$ (porque $\delta$ es continua) y $G(0)=0$. Entonces $a=e^{G}$ cumple $a(0)=1$, $a>0$ y, por la regla de la cadena, $a'=G'e^G=\delta\,a$, es decir, $a'/a=\delta$. $\blacksquare$

∎

*Diagrama: **Esquema de la demostración.** $\delta=a'/a$ → $(\ln a)'=\delta$ por la regla de la cadena → $\ln a(t)-\ln a(0)=\int_0^t\delta$ por el teorema fundamental → $a(t)=\exp\int_0^t\delta$ porque $a(0)=1$. Solo hace falta que $\delta$ sea continua.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-6))

Dos corolarios que se usan en todo el curso.

**Corolario 4.11** (acumulación entre dos fechas). Si $s\le t$, un capital $C$ invertido en $s$ vale en $t$

$$
C\,\frac{a(t)}{a(s)}=C\exp\Bigl(\int_s^t\delta(u)\,du\Bigr).
$$

**Demostración · [Corolario 4.11](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-entre-fechas).** Por la [(4.5)](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#eq:mf04-exp-int), $\dfrac{a(t)}{a(s)}=\exp\Bigl(\int_0^t\delta-\int_0^s\delta\Bigr)=\exp\int_s^t\delta$. El capital $C$ en $s$ equivale a $C/a(s)$ en $0$, que crece a $C\,a(t)/a(s)$ en $t$. $\blacksquare$

∎

Este cociente se usa tanto que merece nombre: $a(s,t):=a(t)/a(s)$ es el **factor de acumulación** (*accumulation factor*) de la fecha $s$ a la fecha $t$, de modo que $a(0,t)=a(t)$ y un capital $C$ en $s$ vale $C\,a(s,t)$ en $t$.

**Corolario 4.12** (fuerza constante y interés compuesto). Sea $a>0$ derivable con $a(0)=1$ y $\delta$ continua. Son equivalentes: (a) $a(s+t)=a(s)\,a(t)$ para todo $s,t\ge0$; (b) $\delta$ es constante; (c) $a(t)=e^{\delta t}=(1+i)^t$ con $1+i=e^\delta$.

**Demostración · [Corolario 4.12](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-constante).** (a)$\Rightarrow$(b): derivando $a(s+t)=a(s)a(t)$ respecto de $s$, $a'(s+t)=a'(s)a(t)$; con $s=0$, $a'(t)=a'(0)a(t)$, es decir, $\delta(t)=a'(0)=\delta(0)$ para todo $t$. (b)$\Rightarrow$(c): con $\delta$ constante, $\int_0^t\delta=\delta t$ y el [Teorema 4.10](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-exp-int) da $a(t)=e^{\delta t}$. (c)$\Rightarrow$(a): $e^{\delta(s+t)}=e^{\delta s}e^{\delta t}$. $\blacksquare$

∎

El [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) había demostrado (a)$\Rightarrow$(c) sin derivar, solo con monotonía. Este corolario muestra la razón de fondo: la propiedad $a(s+t)=a(s)a(t)$ es exactamente la de una **fuerza de interés que no cambia con el tiempo**. Cuando $\delta$ cambia, la rentabilidad de un tramo depende de en qué fecha está.

> **Laboratorio interactivo: La integral paso a paso: suma rectángulos bajo δ(t) y mira la exponencial de esa suma alcanzar a(t)**
>
> Con $\delta(t)=0{,}05+0{,}01t$, elige hasta qué año integrar y cuántos rectángulos usar (y si su altura se toma a la izquierda, a la derecha o en el punto medio). Arriba, los rectángulos bajo $\delta$; abajo, la curva exacta $a(t)$ y el punto $\exp(\text{suma})$. Con 5 rectángulos a la izquierda la suma es $0{,}35$ y $e^{0{,}35}=1{,}4191$; a la derecha, $0{,}40$ y $1{,}4918$; en el punto medio, $0{,}375$ exactamente y $e^{0{,}375}=1{,}454991$.
>
> δ(t) = 0,05 + 0,01 t. La suma de las áreas de los rectángulos aproxima ∫ δ; su exponencial aproxima a(t). Con el punto medio, δ es una recta y el resultado ya es exacto con un solo rectángulo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-lab-3

## Fuerzas de interés variables

Con el teorema, basta dar $\delta(t)$ para conocer todo.

**Ejemplo 4.13** (la fuerza que sube un punto por año). Con $\delta(t)=0{,}05+0{,}01\,t$ (la cuenta de Emilia):

$$
\int_0^t(0{,}05+0{,}01s)\,ds=0{,}05\,t+0{,}005\,t^2\quad\Longrightarrow\quad a(t)=e^{0{,}05t+0{,}005t^2}.
$$

A los 5 años, $0{,}25+0{,}125=0{,}375$ y $a(5)=e^{0{,}375}=1{,}454991$: 10 000 dólares se convierten en $14\,549{,}91$. A los 10, $0{,}50+0{,}50=1$ y $a(10)=e=2{,}718282$: 27 182,82 dólares.

*Diagrama: **Tres fuerzas de interés.** De 0 a 10 años: la constante del 6 % efectivo, $\ln1{,}06=5{,}8269\,\%$ (verde); la del interés simple, $0{,}06/(1+0{,}06t)$, que baja de 6 % a 3,75 % (naranja); y la creciente $5+t$ por ciento (azul). El área sombreada bajo la creciente entre 0 y 5 es $0{,}375$ y da $a(5)=e^{0{,}375}$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-7))

Una fuerza variable tiene una **tasa efectiva distinta cada año**. La del año $n$ es $i_n=a(n)/a(n-1)-1=\exp\int_{n-1}^n\delta-1$. Para la cuenta de Emilia, $\int_{n-1}^{n}\delta=0{,}045+0{,}01\,n$, y por tanto $i_n=e^{0{,}045+0{,}01n}-1$: $5{,}65\,\%$ el primer año, $6{,}72\,\%$ el segundo, $7{,}79\,\%$, $8{,}87\,\%$, $9{,}97\,\%$ y así hasta $15{,}60\,\%$ el décimo. La tasa del primer año, $5{,}65\,\%$, es la que la cuenta «anuncia» al abrirla; el $10{,}52\,\%$ que equivale a todo el período, $e^{0{,}10}-1$, no coincide con la tasa de ningún año en particular.

*Diagrama: **La tasa efectiva de cada año.** Con $\delta(t)=0{,}05+0{,}01t$, la efectiva del año $n$ es $e^{0{,}045+0{,}01n}-1$: de $5{,}65\,\%$ en el año 1 a $15{,}60\,\%$ en el año 10. La línea punteada, $10{,}52\,\%$, es la tasa constante que da el mismo valor final en 10 años.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-8))

Hay otras formas de comparar. La **fuerza media** en $[0,T]$ es $\bar\delta=\frac1T\int_0^T\delta$, y es la fuerza constante que da el mismo valor final: para $T=5$, $\bar\delta=0{,}075$ y $a(5)=e^{0{,}075\cdot5}$; para $T=10$, $\bar\delta=0{,}10$ y $a(10)=e^{0{,}10\cdot10}=e$. Y una fuerza puede ser discontinua: con $\delta=4\,\%$ hasta el año 5 y $8\,\%$ después, $\int_0^{10}\delta=0{,}20+0{,}40=0{,}60$ y $a(10)=e^{0{,}6}=1{,}8221$. El teorema se aplica tramo a tramo: en cada tramo $\delta$ es continua y vale $a(t)=a(s)\exp\int_s^t\delta$; los tramos se empalman porque $a$ es continua en el salto (el dinero no salta, solo cambia la pendiente de $\ln a$).

Para comparar con una cuenta de rendimiento constante: la fuerza $\ln1{,}06=0{,}058269$ es el 6 % efectivo de referencia. La cuenta de Emilia empieza **por debajo** de esa fuerza (5 %), la supera antes de cumplir el primer año ($0{,}05+0{,}01t=0{,}058269$ en $t\approx0{,}83$) y termina mucho más arriba.

> **Laboratorio interactivo: Dibuja una fuerza de interés δ(t) con el ratón y mira la función de acumulación que produce**
>
> Arrastra sobre el gráfico de arriba para cambiar $\delta(t)$ en los 11 puntos de 0 a 10 años (con el ratón, con el dedo o con los dos deslizadores). La página integra la línea quebrada y dibuja $a(t)=\exp\int_0^t\delta$. Los modelos de partida incluyen la fuerza del capítulo, la constante de 6 %, la del interés simple y un escalón (con 11 puntos, el escalón queda como una rampa corta). La lectura da $a(5)$, $a(10)$ y los 10 000 dólares convertidos.
>
> Arrastra sobre el gráfico de arriba, o elige un año y mueve su valor con los deslizadores. La página integra δ entre los puntos (línea recta de un punto al siguiente) y dibuja a(t) = exp ∫ δ.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-lab-1

> **Laboratorio interactivo: Fuerza constante frente a fuerza creciente con el mismo valor final: compara las dos trayectorias de acumulación**
>
> La fuerza constante $\delta=0{,}10$ y la variable $\delta_0+bt$ tienen el mismo promedio en 10 años y llegan a $a(10)=e$. Mueve la pendiente $b$ y el instante $t$. Con $b=0{,}01$ ($\delta_0=0{,}05$), en $t=5$ la constante vale $1{,}648721$ y la variable $1{,}454991$: la variable va por debajo todo el camino hasta alcanzarla en $t=10$. Con $b<0$ ocurre lo contrario.
>
> Las dos fuerzas tienen el mismo promedio en 10 años, δ̄ = 0,10, así que las dos llegan a a(10) = e. Con pendiente positiva, la fuerza variable empieza más baja y termina más alta: durante el camino va por debajo de la constante.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-lab-4

*Diagrama: **Dos caminos al mismo valor final.** Las dos trayectorias llegan a $a(10)=e=2{,}7183$. La de fuerza constante $0{,}10$ pasa por $1{,}6487$ en el año 5; la de fuerza creciente $0{,}05+0{,}01t$, por $1{,}4550$. El área entre las curvas es lo que la fuerza constante va ganando de más hasta que la creciente la alcanza.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-9))

## Valor final y valor actual a fuerza de interés

**Definición 4.14** (valor de un capital en otra fecha). El **valor en la fecha $t$** de un capital $C$ que está en la fecha $s$ es

$$
V_t=C\,\frac{a(t)}{a(s)}=C\exp\Bigl(\int_s^t\delta(u)\,du\Bigr).\tag{4.6}
$$

Si $t>s$ es el **valor final** (*accumulated value*); si $t<s$, la integral va hacia atrás y es el **valor actual** (*present value*): el de un capital $C$ que vence en $T$ vale hoy $C\exp\bigl(-\int_0^T\delta\bigr)$.

**Ejemplo 4.15** (valor final y valor actual de la cuenta de Emilia). Con $\delta(t)=0{,}05+0{,}01t$: 10 000 dólares hoy valen $14\,549{,}91$ dentro de 5 años y $27\,182{,}82$ dentro de 10. En sentido contrario, una promesa de 10 000 dólares que vence en el año 5 vale hoy $10\,000\,e^{-0{,}375}=6\,872{,}89$.

*Diagrama: **Valor final y valor actual con $\delta(t)=0{,}05+0{,}01t$.** Línea de tiempo de 0 a 10 años: 10 000 en el año 0 pasan a 14 549,91 en el año 5 (factor $1{,}454991$) y a 27 182,82 en el año 10 (otro factor $1{,}868$). Abajo, 10 000 del año 5 equivalen a $6\,872{,}89$ hoy (se divide entre $1{,}454991$).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#04-diagrama-10))

Con **fuerza constante** el valor de $C$ en otra fecha depende solo de la **distancia** $t-s$: $e^{\delta(t-s)}$. Con fuerza variable no. Es una trampa fácil de olvidar:

**Ejemplo 4.16** (el mismo plazo, otra fecha). Con la cuenta de Emilia, invertir 10 000 dólares **hoy** y esperar 5 años da $10\,000\cdot a(5)=14\,549{,}91$. Invertir los mismos 10 000 en el **año 5** y esperar otros 5 años da

$$
10\,000\cdot\frac{a(10)}{a(5)}=10\,000\cdot\frac{2{,}718282}{1{,}454991}=18\,682{,}46.
$$

Mismo plazo, 5 años; resultados muy distintos, porque la fuerza es más alta en los años 5 a 10. Con fuerza constante las dos cantidades serían iguales.

Una **ecuación de valor** (*equation of value*) con fuerza de interés trabaja igual que a tasa fija: cada pago se lleva a la fecha focal con el factor $\exp\int\delta$. Con flujos de 5 000 dólares en $t=2$ y 7 000 en $t=5$, el valor actual es la suma de los dos descontados desde su fecha:

$$
VA=5\,000\,e^{-0{,}12}+7\,000\,e^{-0{,}375}=4\,434{,}60+4\,811{,}02\approx9\,245{,}63,
$$

con $\int_0^2\delta=0{,}10+0{,}02=0{,}12$ y $\int_0^5\delta=0{,}375$. Como $a(t)/a(s)$ es multiplicativo, plantear la ecuación en otra fecha focal solo multiplica los dos lados por $a$ de esa fecha: la incógnita sale igual (el [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html) lo demuestra con interés compuesto, y el argumento es el mismo). Los flujos de pagos continuos (una renta que se paga todo el tiempo) se integran de la misma manera y son tema del [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html).

### Práctica (en la terminal): La fuerza de interés con SymPy y con integración numérica

Vas a integrar $\delta(t)=0{,}05+0{,}01t$ con SymPy para obtener $a(t)$ en forma cerrada, compararla con una integración numérica de `scipy.integrate.quad` y graficarla contra la fuerza constante equivalente. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `fuerza_de_interes.py` dentro de `matematica-financiera`.

```
"""Fuerza de interés δ(t) = 0,05 + 0,01 t: a(t) con SymPy y con integración numérica.

Uso: python fuerza_de_interes.py
"""
import numpy as np
import sympy as sp
from scipy.integrate import quad
import matplotlib.pyplot as plt

t, s = sp.symbols("t s", positive=True)
delta = sp.Rational(5, 100) + sp.Rational(1, 100) * t          # δ(t) = 0,05 + 0,01 t
integral = sp.integrate(delta.subs(t, s), (s, 0, t))           # ∫ de 0 a t de δ(s) ds
a = sp.exp(integral)                                           # a(t) = exp ∫ δ
print("integral de delta de 0 a t =", sp.expand(integral))
print("a(t) =", a)

d = sp.lambdify(t, delta, "numpy")
for T in (5, 10):
    simbolico = float(a.subs(t, T))
    numerico = float(np.exp(quad(d, 0, T)[0]))
    print(f"a({T}): simbólico {simbolico:.6f} · numérico {numerico:.6f} · diferencia {abs(simbolico - numerico):.1e}")

print("10 000 dólares a 5 años:", round(10000 * float(a.subs(t, 5)), 2))
print("fuerza constante equivalente a 6 % efectivo:", round(float(np.log(1.06)), 6))
print("a(5, 10) = a(10)/a(5) =", round(float(a.subs(t, 10) / a.subs(t, 5)), 6))

ts = np.linspace(0, 10, 200)
af = sp.lambdify(t, a, "numpy")
plt.figure(figsize=(7, 4.2))
plt.plot(ts, af(ts), label="δ(t) = 0,05 + 0,01 t")
plt.plot(ts, np.exp(0.10 * ts), "--", label="constante δ = 0,10")
plt.xlabel("t (años)")
plt.ylabel("a(t)")
plt.legend()
plt.tight_layout()
plt.savefig("fuerza_de_interes.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python fuerza_de_interes.py
```

3. Mira la terminal y la figura `fuerza_de_interes.png`.

**Qué observar:** SymPy devuelve la integral $t^2/200+t/20$, que es $0{,}005t^2+0{,}05t$, y $a(t)=e^{t^2/200+t/20}$. Con $T=5$ y $T=10$, el valor simbólico y el de `quad` coinciden en las seis cifras impresas (la diferencia es menor que $10^{-15}$): $a(5)=1{,}454991$ y $a(10)=2{,}718282$. La fuerza constante equivalente a 6 % es $0{,}058269$, y $a(5,10)=1{,}868246$, mayor que $a(0,5)=1{,}454991$. En la figura, la curva de fuerza creciente queda por debajo de la de fuerza constante $0{,}10$ y las dos se juntan en $t=10$.

> **En la práctica.** **Dónde vive el interés continuo.** En finanzas cuantitativas, las tasas de las curvas de descuento se expresan casi siempre con capitalización continua, y el factor de descuento de un plazo $T$ es $e^{-rT}$: el mismo $\exp(-\int\delta)$ de este capítulo, con $\delta(t)$ la **tasa instantánea** (se verá en [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html)). Los modelos de valoración de opciones también la usan. QuantLib trae `ql.InterestRate(0.06, ql.Actual365Fixed(), ql.Continuous, ql.Annual)`, y el método `equivalentRate` convierte una tasa de un tipo de capitalización a otro. Las hojas de cálculo no tienen una función propia de interés continuo; se escribe con `EXP(tasa*t)` y `LN(1+i)`. En Python, `np.exp`, `np.log` y `scipy.integrate.quad` hacen lo mismo cuando la fuerza es una función arbitraria. En la banca, el **core bancario** (*core banking*, el sistema central que lleva las cuentas) acredita un interés diario sobre el saldo, que equivale en la práctica a una capitalización casi continua. Las ecuaciones $y'=ky$ del crecimiento exponencial, de la desintegración radiactiva o de una población sin límites tienen la misma estructura que $a'=\delta a$.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Una cuenta tiene fuerza de interés constante $\delta=0{,}05$. Halla $a(10)$ y la tasa efectiva anual equivalente.

**Pista.** $a(t)=e^{\delta t}$ y $i=e^\delta-1$.

**Solución.** $a(10)=e^{0{,}5}=1{,}648721$. $i=e^{0{,}05}-1=5{,}1271\,\%$.

**Ejercicio 4.2** ★☆☆. Un banco paga 8 % efectivo anual. ¿Cuál es su tasa nominal continua $\delta$ y a cuánto equivale con un 8 % nominal convertible mensual?

**Pista.** $\delta=\ln1{,}08$. La nominal mensual da $(1+0{,}08/12)^{12}-1$.

**Solución.** $\delta=\ln1{,}08=7{,}6961\,\%$. Un 8 % nominal mensual da $1{,}006667^{12}-1=8{,}3000\,\%$ efectivo, que es más que el 8 % efectivo.

**Ejercicio 4.3** ★★☆. Demuestra que $\delta(t)=\dfrac{0{,}06}{1+0{,}06t}$ corresponde al interés simple al 6 %, y calcula a qué tasa efectiva anual equivale la fuerza media de los primeros 10 años.

**Pista.** $\int\dfrac{0{,}06}{1+0{,}06s}ds=\ln(1+0{,}06s)$. La fuerza media es $\ln a(10)/10$.

**Solución.** $\int_0^t\delta=\ln(1+0{,}06t)$, así que $a(t)=1+0{,}06t$. En $t=10$, $a=1{,}6$ y $\bar\delta=\ln1{,}6/10=4{,}7000\,\%$; la efectiva anual equivalente es $1{,}6^{1/10}-1=4{,}8122\,\%$. Es menor que 6 %: el simple rinde menos y menos.

**Ejercicio 4.4** ★★☆. Halla la función de acumulación cuya fuerza de interés es $\delta(t)=\dfrac{2t}{100+t^2}$ y calcula en cuánto se convierten 1 000 dólares en 10 años.

**Pista.** $\dfrac{2t}{100+t^2}=\dfrac d{dt}\ln(100+t^2)$.

**Solución.** $\int_0^t\delta=\ln(100+t^2)-\ln100=\ln(1+t^2/100)$, así que $a(t)=1+t^2/100$. Con $t=10$, $a=2$ y 1 000 dólares se convierten en 2 000.

**Ejercicio 4.5** ★★☆. Con la fuerza de la cuenta de Emilia, ¿cuánto vale hoy una promesa de 20 000 dólares que vence dentro de 8 años?

**Pista.** Calcula $\int_0^8(0{,}05+0{,}01s)\,ds$ y descuenta con $\exp(-\cdot)$.

**Solución.** $\int_0^8\delta=0{,}40+0{,}32=0{,}72$. $VA=20\,000\,e^{-0{,}72}=9\,735{,}05$ dólares.

**Ejercicio 4.6** ★★☆. Demuestra con la desigualdad $\ln(1+y)\le y$ que $\bigl(1+j/m\bigr)^m\le e^j$ para todo $j>0$ y $m\ge1$.

**Pista.** Toma logaritmos: $m\ln(1+j/m)\le j$.

**Solución.** Con $y=j/m>0$, $\ln(1+j/m)\le j/m$, y multiplicando por $m$, $m\ln(1+j/m)\le j$. Aplicando la exponencial, $(1+j/m)^m\le e^j$. (La desigualdad $\ln(1+y)\le y$ es la concavidad del logaritmo: la recta tangente en 1 queda arriba.)

**Ejercicio 4.7** ★★★. Sea $\delta$ derivable y no decreciente. Demuestra que lo que gana un capital en un plazo fijo $h$ crece con la fecha de inicio: $s\mapsto a(s+h)/a(s)$ es no decreciente. Interpreta con la cuenta de Emilia.

**Pista.** Por el [Corolario 4.11](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-entre-fechas), $a(s+h)/a(s)=\exp\int_s^{s+h}\delta$. Deriva el exponente respecto de $s$.

**Solución.** $\dfrac d{ds}\int_s^{s+h}\delta(u)\,du=\delta(s+h)-\delta(s)\ge0$ si $\delta$ es no decreciente, así que el exponente y su exponencial no decrecen en $s$. Con la cuenta de Emilia, $\delta(s+h)-\delta(s)=0{,}01h>0$: invertir más tarde rinde más por el mismo plazo, como mostró el [Ejemplo 4.16](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html#mf04-ej-fechas) (14 549,91 contra 18 682,46).

**Ejercicio 4.8** ★★★. Demuestra que si $\delta$ es continua y $\delta(t)>0$ para todo $t$, la función $a$ es estrictamente creciente, y que $a(t)\ge1+\int_0^t\delta(s)\,ds$.

**Pista.** $a'=\delta a>0$. Para la desigualdad, usa $e^x\ge1+x$.

**Solución.** $a(t)>0$ y $\delta>0$ dan $a'(t)=\delta(t)a(t)>0$: $a$ es estrictamente creciente. Con $x=\int_0^t\delta$, la desigualdad $e^x\ge1+x$ (convexidad de la exponencial: la tangente en 0 queda por debajo) da $a(t)=e^{x}\ge1+x$.

## Con la IA

### Prompt para la IA: Derivar y recuperar

```
Dame cinco funciones de acumulación $a(t)$ (simple, compuesta, con exponentes cuadráticos, con raíces) y pídeme que halle la fuerza de interés $\delta(t)$ de cada una. Después dame cinco $\delta(t)$ y pídeme recuperar $a(t)$. Corrígeme cuando olvide que $\delta=\dfrac{d}{dt}\ln a$ o cuando integre mal el exponente, y comprueba cada resultado evaluando $a(0)=1$.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a pegar mi demostración de que $a(t)=\exp\int_0^t\delta(s)\,ds$. Dime qué hipótesis uso (derivabilidad de $a$, positividad, continuidad de $\delta$) y en qué paso, y si la dirección recíproca (dada $\delta$, construir $a$) está justificada. No me des el texto correcto: señala el primer salto sin justificar.
```

## La idea clave

Capitalizar $m$ veces al año con una nominal $j$ da $(1+j/m)^m$, una sucesión creciente que tiende a $e^{j}$: la **capitalización continua** es el techo de todas las capitalizaciones. La tasa continua equivalente a una efectiva $i$ es $\delta=\ln(1+i)$, y las nominales $i^{(m)}$ bajan hasta ella. Si la tasa puede cambiar con el tiempo, la **fuerza de interés** $\delta(t)=a'(t)/a(t)=\frac d{dt}\ln a(t)$ es la tasa en cada instante, y el teorema fundamental del cálculo la integra de vuelta: $a(t)=\exp\int_0^t\delta$. Fuerza constante es exactamente interés compuesto; cualquier otra fuerza hace que el valor del dinero dependa de las fechas y no solo de su distancia. **Toda función de acumulación se describe por su fuerza de interés, y se recupera integrándola.**

## Pruébate

### Pruébate

- **¿Qué pasa con $(1+j/m)^m$ cuando $m$ crece y a qué valor tiende?**
  Respuesta: Crece siempre (estrictamente) y tiende a $e^{j}$, que es su supremo.
- **¿Cuál es la tasa continua equivalente a un 6 % efectivo anual?**
  Respuesta: $\delta=\ln1{,}06=0{,}058269$, es decir, $5{,}8269\,\%$.
- **¿Qué relación hay entre $i$, $i^{(m)}$ y $\delta$?**
  Respuesta: $i>i^{(m)}>\delta$ para $m>1$, con $i^{(m)}\to\delta$ cuando $m\to\infty$, y $1+i=(1+i^{(m)}/m)^m=e^\delta$.
- **¿Cuánto vale la fuerza de interés del interés simple?**
  Respuesta: $\delta(t)=i/(1+it)$, que decrece con el tiempo.
- **¿Qué enuncia el teorema central y qué hipótesis pide?**
  Respuesta: $a(t)=\exp\int_0^t\delta(s)\,ds$, con $a$ derivable, positiva, $a(0)=1$ y $\delta$ continua.
- **Con $\delta(t)=0{,}05+0{,}01t$, ¿en cuánto se convierten 10 000 dólares en 5 años?**
  Respuesta: $\int_0^5\delta=0{,}375$ y $10\,000\,e^{0{,}375}=14\,549{,}91$.
- **¿Por qué con fuerza variable el mismo plazo rinde distinto según la fecha?**
  Respuesta: Porque el valor entre $s$ y $t$ es $\exp\int_s^t\delta$, que depende de las dos fechas; solo con $\delta$ constante depende de $t-s$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se relaciona el número $e$ con el interés compuesto en la historia, y quién planteó primero el problema de capitalizar cada instante?
   Pista: busca «Jacob Bernoulli 1683 compound interest e».
2. ¿Qué es la tasa corta (*short rate*) y qué modelos la describen con una ecuación diferencial estocástica?
   Pista: busca «short rate model Vasicek CIR».
3. ¿Qué es la tasa a plazo instantánea (*instantaneous forward rate*) y cómo se relaciona con una curva de factores de descuento?
   Pista: busca «instantaneous forward rate discount factor derivative».
4. ¿Por qué la valoración de opciones de Black–Scholes descuenta con $e^{-rT}$ y no con $(1+r)^{-T}$?
   Pista: busca «Black-Scholes continuously compounded risk-free rate».
5. ¿Cómo se anualiza el rendimiento de un fondo del mercado de dinero (*money market fund*) que acredita intereses todos los días, y qué diferencia hay entre su rendimiento a 7 días y su rendimiento efectivo?
   Pista: busca «money market fund 7-day yield vs effective yield compounded».

## Para saber más

### Para saber más

- [Compound interest: continuous compounding](https://en.wikipedia.org/wiki/Compound_interest#Continuous_compounding) · la sección del límite m\to\infty y su fórmula, en inglés
- [e (mathematical constant)](https://en.wikipedia.org/wiki/E_(mathematical_constant)) · el número e y sus definiciones, una de ellas el límite de este capítulo, en inglés
- [Force of interest](https://en.wikipedia.org/wiki/Force_of_interest) · la fuerza de interés y su relación con las demás tasas, en inglés
- [sympy.integrals](https://docs.sympy.org/latest/modules/integrals/integrals.html) · integrales simbólicas con SymPy, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · integración numérica de una función de una variable, en inglés
- [QuantLib-Python](https://quantlib-python-docs.readthedocs.io/en/latest/) · documentación de QuantLib en Python, incluida la clase InterestRate que convierte entre capitalizaciones, en inglés

---

# Descuento compuesto y equivalencia de capitales a interés compuesto

*Hay dos maneras de cobrar el precio del dinero: al final, sobre lo que se recibió (la tasa de interés), o al principio, sobre lo que se devolverá (la tasa de descuento). Un préstamo de 10 000 dólares a un año que entrega 9 433,96 y pide 10 000 de vuelta cobra el 6 % como interés y el 5,6604 % como descuento: es la misma operación con dos nombres. Este capítulo define la tasa de descuento compuesta $d$ y sus versiones nominal $d^{(m)}$ y continua, demuestra las identidades $d=iv$, $d=1-v$ y $\delta=-\ln v$, prueba la cadena $i>i^{(m)}>\delta>d^{(m)}>d$, y termina con lo que hace especial al interés compuesto: una ecuación de valor da el mismo resultado en cualquier fecha focal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) midió el precio del tiempo con la tasa de interés efectiva $i$, y el [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html) llevó la idea al límite continuo con la **fuerza de interés** (*force of interest*) $\delta$. Falta la otra cara de la moneda. El [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html) mostró que un banco puede cobrar su precio **por adelantado**, descontando del capital lo que será el interés; aquí se hace lo mismo a interés compuesto. Con eso se tienen cuatro formas de decir lo mismo, $i$, $d$, $v$ y $\delta$, y tres versiones de cada tasa según el período de capitalización. El capítulo las ordena y las conecta, y cierra con el resultado que sostiene todo el curso: a interés compuesto, comparar flujos en una fecha o en otra da siempre la misma respuesta.

**Observación 5.1** (Las finanzas de Emilia). **Emilia Tobar** (34 años, diseñadora independiente, clienta de Banco Ejemplo, con una hija, Lara, de 8 años en 2027) mantiene su ahorro al 6 % efectivo anual, la tasa de referencia del curso. En este capítulo aparece la otra manera de hablar de esa tasa: un préstamo a un año de 10 000 dólares que Banco Ejemplo entrega con el interés descontado, y las tres deudas de su estudio que quiere sustituir por un solo pago. Todo en dólares.

## La tasa de descuento d y el descuento a una tasa de interés

> **Imagínalo así.** Piensa en dos maneras de pagar el alquiler de un local. En la primera pagas al final del mes, sobre lo que usaste. En la segunda pagas al comienzo del mes, y la cuota es una fracción de lo que vale el mes completo. Si en ambos casos el propietario gana lo mismo, las dos cuotas son equivalentes, pero la fracción no es la misma: la del pago adelantado se calcula sobre una base mayor (el valor del mes al final) y por eso es menor. La tasa de interés es la fracción del primer esquema; la tasa de descuento, la del segundo.

Una cuenta de ahorro paga el interés al final del período y lo calcula sobre el capital que había al inicio. Un préstamo con **descuento** (*discount*) hace lo contrario: entrega hoy el capital menos el interés y exige devolver el capital completo. La tasa de interés mide el interés respecto del capital que se tenía al principio del período; la tasa de descuento lo mide respecto del capital al final.

**Definición 5.2** (tasa efectiva de descuento). Sea $A(t)$ la **función de monto** (*amount function*). La **tasa efectiva de descuento** (*effective rate of discount*) del período $n$ es el interés ganado en el período dividido por el monto **al final** del período:

$$
d_n=\frac{A(n)-A(n-1)}{A(n)}=\frac{I_n}{A(n)}.\tag{5.1}
$$

Compárala con la tasa efectiva de interés, $i_n=I_n/A(n-1)$: el mismo numerador, sobre el monto al **inicio**.

Con interés simple, $d_n$ cambia de un período a otro (la tasa efectiva de interés $i_n$ decrece, como se vio en el [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html)). Con interés compuesto es constante.

**Proposición 5.3** (la tasa de descuento compuesta es constante). Si $A(t)=A(0)(1+i)^t$, entonces para todo $n\ge1$

$$
d_n=\frac{i}{1+i}=:d.\tag{5.2}
$$

**Demostración · [Proposición 5.3](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-d-const).** $I_n=A(n)-A(n-1)=A(0)(1+i)^{n-1}\,[(1+i)-1]=A(0)(1+i)^{n-1}\,i$, y $A(n)=A(0)(1+i)^{n}$. El cociente es $\dfrac{i}{1+i}$, que no depende de $n$. $\blacksquare$

∎

Esa constante se llama simplemente $d$, la **tasa efectiva de descuento anual** (*effective annual discount rate*). Se escribe también $v=(1+i)^{-1}$, el **factor de descuento** (*discount factor*): lo que vale hoy un dólar pagadero dentro de un período. La relación entre las dos se ve en el primer caso de Emilia.

**Ejemplo 5.4** (el préstamo con interés descontado). Banco Ejemplo ofrece a Emilia un préstamo a un año con $d=5{,}6604\,\%$: ella firma por 10 000 dólares y el banco le entrega el capital menos el descuento, $10\,000(1-0{,}056604)=9\,433{,}96$ dólares. Dentro de un año paga 10 000. El interés total es $566{,}04$, y se puede leer de dos maneras:

$$
\text{sobre lo recibido:}\ \frac{566{,}04}{9\,433{,}96}=6\,\%=i,\qquad \text{sobre lo pagado:}\ \frac{566{,}04}{10\,000}=5{,}6604\,\%=d.
$$

La operación es la misma que un préstamo al 6 % de interés efectivo; solo cambia la base sobre la que se expresa la tasa. Un cartel con «5,66 %» suena más barato que uno con «6 %», y no lo es.

*Diagrama: **Interés frente a descuento.** Línea de tiempo de un año del préstamo de Emilia: recibe $9\,433{,}96$ hoy (flecha hacia arriba, lo que se recibe) y paga $10\,000$ dentro de un año (flecha hacia abajo, lo que se paga). El mismo interés de $566{,}04$ es el $6\,\%$ de lo recibido y el $5{,}6604\,\%$ de lo pagado.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-1))

La tasa de descuento permite también descontar un pago futuro de varios años. Si $1$ dólar hoy se acumula a $(1+i)^t$, entonces $(1+i)^{-t}=v^{t}$ es lo que vale hoy un dólar pagadero en $t$ años. Como $v=1-d$ (se demuestra en la sección tercera), el **valor actual** (*present value*) a **descuento compuesto** (*compound discount*) es

$$
a^{-1}(t)=(1-d)^t=v^t,\tag{5.3}
$$

es decir, se descuenta $d$ de lo que queda cada período, no del monto original. Es la diferencia con el **descuento comercial** (*bank discount*) simple del [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html), $a^{-1}(t)=1-dt$, que descuenta $d$ del monto original cada período y se anula en $t=1/d$.

*Diagrama: **Acumulación y descuento, curvas inversas.** A $i=6\,\%$, la curva de acumulación $a(t)=1{,}06^t$ sube de 1 a $1{,}7908$ en diez años; la de descuento, $v^t=1{,}06^{-t}$, baja de 1 a $0{,}5584$. Una es la inversa de la otra: $a(t)\,v^t=1$. A diferencia del descuento simple, la curva de descuento compuesto nunca llega a cero.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-2))

**Ejemplo 5.5** (descontar tres años). El valor actual de 10 000 dólares pagaderos en 3 años es, con $d=5{,}6604\,\%$ por período, $10\,000\,(1-d)^3=10\,000\cdot0{,}943396^3=8\,396{,}19$. El **descuento** (*discount*) total es $D=10\,000-8\,396{,}19=1\,603{,}81$ dólares. Se llega al mismo número con la tasa de interés: $10\,000\,(1{,}06)^{-3}=8\,396{,}19$.

Para un capital $C$ pagadero dentro de $n$ períodos, el descuento a la tasa de interés $i$ es la diferencia entre lo que se paga y lo que vale hoy:

$$
D=C-Cv^n=C\,(1-v^n),\tag{5.4}
$$

y el cociente $D/C=1-v^n$ es la fracción del nominal que se pierde por esperar $n$ períodos. Con $n=1$ es la tasa de descuento: $1-v=d$, como se demuestra en la sección tercera.

## Tasa nominal de descuento d⁽ᵐ⁾ y tasa continua

En la práctica el descuento puede cobrarse más de una vez por año: cada mes, cada trimestre. Igual que con el interés en el [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html), se publica una tasa anual **nominal** y se aplica la fracción $1/m$ en cada subperíodo.

**Definición 5.6** (tasa nominal de descuento). La **tasa nominal de descuento convertible $m$ veces al año** (*nominal rate of discount convertible $m$ times a year*), $d^{(m)}$, es la que descuenta $d^{(m)}/m$ del monto al final de cada $m$-ésima parte del año. Equivale a la tasa efectiva $d$ cuando

$$
\Bigl(1-\frac{d^{(m)}}{m}\Bigr)^{m}=1-d=v,\qquad\text{es decir}\qquad d^{(m)}=m\,\bigl(1-v^{1/m}\bigr)=m\,\bigl(1-(1+i)^{-1/m}\bigr).\tag{5.5}
$$

Con $m=1$ se recupera $d^{(1)}=d$.

Con $i=6\,\%$ y $m=12$, $d^{(12)}=12\,(1-1{,}06^{-1/12})=0{,}058128$, es decir, $5{,}8128\,\%$ nominal convertible mensualmente. Es una forma de decir el mismo 6 % efectivo: descontar $0{,}4844\,\%$ cada mes ($d^{(12)}/12$) da, en doce meses, $1-0{,}943396$. Para comparar, la tasa nominal de **interés** equivalente (*equivalent rate*) es $i^{(12)}=12\,(1{,}06^{1/12}-1)=0{,}058411$: la de descuento queda por debajo, y las dos rodean a la fuerza de interés $\delta=0{,}058269$.

**Proposición 5.7** (la tasa continua). Si se aumenta $m$ sin límite, las dos tasas nominales convergen al mismo valor:

$$
\lim_{m\to\infty}d^{(m)}=\lim_{m\to\infty}i^{(m)}=\delta=\ln(1+i)=-\ln v.\tag{5.6}
$$

La idea: escribir $d^{(m)}$ como $\delta$ por un cociente que tiende a 1, igual que se hizo con $i^{(m)}$ en el cap. 4.

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-limite).** El límite de $i^{(m)}$ ya se demostró en el [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html). Falta el de $d^{(m)}$. Sea $\delta=\ln(1+i)$, de modo que $v^{1/m}=e^{-\delta/m}$. Entonces $d^{(m)}=m\,(1-e^{-\delta/m})=\delta\cdot\dfrac{1-e^{-x}}{x}$ con $x=\delta/m$. Cuando $m\to\infty$, $x\to0^+$ y, por la definición de la derivada de $e^{-x}$ en 0, $\dfrac{1-e^{-x}}{x}\to1$ (límite que se calcula en [Cálculo, cap. 2](https://aaramirez.github.io/mate-calculo/02-limites.html) y [cap. 4](https://aaramirez.github.io/mate-calculo/04-derivada.html)). Luego $d^{(m)}\to\delta$. Con el del cap. 4, las dos nominales tienen el mismo límite. $\blacksquare$

∎

La demostración deja a la vista algo más: las dos tasas nominales (la de interés, con la misma cuenta que en el cap. 4) son $\delta$ multiplicado por dos funciones de $x=\delta/m$, $h(x)=(e^x-1)/x$ y $g(x)=(1-e^{-x})/x$. La sección cuarta usa esa forma para ordenarlas.

*Diagrama: **Las nominales se cierran sobre $\delta$.** Al 6 % efectivo, la curva azul $i^{(m)}$ baja de $6\,\%$ ($m=1$) a $5{,}8411\,\%$ ($m=12$) y sigue bajando; la roja $d^{(m)}$ sube de $5{,}6604\,\%$ a $5{,}8128\,\%$ y sigue subiendo. La línea verde es $\delta=5{,}8269\,\%$. Con $m=365$ ya son $5{,}8274\,\%$ y $5{,}8264\,\%$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-4))

> **Laboratorio interactivo: Mueve i y mira en una misma gráfica i, i⁽ᵐ⁾, δ, d⁽ᵐ⁾ y d ordenados de mayor a menor**
>
> El deslizador mueve la tasa efectiva $i$ entre $0{,}5\,\%$ y $40\,\%$ y el selector cambia $m$. Arriba, las cinco curvas en función de $i$ con una línea vertical en el valor elegido; abajo, una ampliación de la escalera de las cinco tasas con sus valores. Con el valor inicial, $i=6\,\%$ y $m=12$, la lectura da exactamente $0{,}058411$, $0{,}058269$, $0{,}058128$ y $0{,}056604$. Sube $i$ al $40\,\%$: la escalera se abre y $\delta$ queda siempre entre $i^{(m)}$ y $d^{(m)}$. Sube $m$ a $365$: las nominales se pegan a $\delta$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-lab-1

## Las identidades d = iv, d = 1 − v y δ = −ln v

Las cuatro medidas $i$, $d$, $v$ y $\delta$ no son independientes: cada una determina a las otras tres.

**Teorema 5.8** (identidades fundamentales). Para $i>-1$, $i\ne0$ y $v=(1+i)^{-1}$:

(a) $d=iv=\dfrac{i}{1+i}$. (b) $d=1-v$. (c) $\delta=\ln(1+i)=-\ln v$, y $v=e^{-\delta}$. (d) $i-d=id$ y $\dfrac1d-\dfrac1i=1$. (e) $i=\dfrac{d}{1-d}=e^{\delta}-1$.

La idea: (a) y (b) son álgebra de fracciones con denominador $1+i$; (c) es la definición de $\delta$ más la propiedad del logaritmo de un inverso; (d) y (e) salen de las anteriores.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-identidades).** (a) Es la [Proposición 5.3](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-d-const), escrita con $v$: $\dfrac{i}{1+i}=i\cdot\dfrac1{1+i}=iv$. (b) $1-v=1-\dfrac1{1+i}=\dfrac{(1+i)-1}{1+i}=\dfrac{i}{1+i}=d$. (c) $\delta=\ln(1+i)$ por definición, y $\ln v=\ln(1+i)^{-1}=-\ln(1+i)$, de donde $\delta=-\ln v$ y, al exponenciar, $v=e^{-\delta}$. (d) Por (a), $i-d=i-iv=i(1-v)=id$ usando (b). Dividiendo $i-d=id$ por $id$ resulta $\dfrac1d-\dfrac1i=1$. (e) De (b), $v=1-d$, así que $1+i=1/v=1/(1-d)$ y $i=\dfrac1{1-d}-1=\dfrac{d}{1-d}$. Y $1+i=e^{\delta}$ por (c). $\blacksquare$

∎

Dos lecturas útiles. Primera: $d=iv$ es el interés $i$ del período, **descontado** un período, porque se cobra al final y $d$ se cobra al principio; y $i-d=id$ dice que la diferencia entre cobrar al final o al principio es el interés del interés adelantado. Segunda: $1-v=d$ dice que la fracción que un dólar futuro pierde en un período es exactamente $d$.

> **Laboratorio interactivo: Identidades a la vista: mueve i y mira d = iv, d = 1 − v y δ = −ln v cumplirse a la vez en tres medidores**
>
> Tres medidores, cada uno con dos barras que se comparan: $d$ calculada como $iv$ frente a $i/(1+i)$, $d$ calculada como $1-v$ frente a la misma, y $\delta$ calculada como $-\ln v$ frente a $\ln(1+i)$. Arriba, una barra de longitud 1 dividida en $v$ y $d$. Abajo, la hipérbola $y=1/x$ con dos áreas sombreadas, la de $v$ a 1 y la de 1 a $1+i$: valen lo mismo, $\delta$. Con $i=6\,\%$ la lectura muestra $v=0{,}943396$, $d=0{,}056604$ y $\delta=0{,}058269$. Lleva $i$ al $60\,\%$ y las identidades siguen valiendo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-lab-3

*Diagrama: **El mapa de conversión.** Con $i$ en el centro, cada flecha lleva la fórmula para pasar a otra medida: $d=i/(1+i)=iv$, $v=1/(1+i)$, $\delta=\ln(1+i)$, y las inversas $i=d/(1-d)$, $i=1/v-1$, $i=e^\delta-1$. Debajo, el arco entre $d$ y $v$: $d=1-v$. Con $d$, $v$ y $\delta$ se llega a $i$ y de ahí a cualquier otra.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-5))

Hay además un orden entre las tres tasas, que se demuestra con una sola desigualdad.

**Proposición 5.9** (orden entre d, δ e i). Para $i>0$, $\;0<d<\delta<i$.

**Demostración · [Proposición 5.9](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-orden).** La función exponencial queda por encima de su tangente en 0: $e^{x}>1+x$ para todo $x\ne0$ (la segunda derivada $e^{x}$ es positiva, [Cálculo, cap. 7](https://aaramirez.github.io/mate-calculo/07-taylor.html)). Con $x=\delta>0$: $1+i=e^{\delta}>1+\delta$, de donde $\delta<i$. Con $x=-\delta$: $v=e^{-\delta}>1-\delta$, es decir, $1-d>1-\delta$ y $d<\delta$. $\blacksquare$

∎

**Ejemplo 5.10** (el 6 % en cuatro idiomas). Con $i=0{,}06$: $v=1/1{,}06=0{,}943396$; $d=0{,}06\cdot0{,}943396=0{,}056604$, que es también $1-0{,}943396$; y $\delta=\ln1{,}06=0{,}058269$, con $e^{-0{,}058269}=0{,}943396$. Comprobación de (d): $1/d-1/i=17{,}6667-16{,}6667=1$. El orden de la proposición se cumple: $0{,}056604<0{,}058269<0{,}06$.

## Equivalencia entre tasas de interés y de descuento compuestos

Dos tasas son **equivalentes** si producen la misma función de acumulación. Cada tasa de las anteriores, efectiva, nominal o continua, de interés o de descuento, define $a(t)$; basta pedir que $a(1)$ sea igual para que lo sean todas, porque a interés compuesto $a(t)=a(1)^t$. Eso da la **ecuación maestra de equivalencia** (*master equation of equivalence*): para cualesquiera $p,q\ge1$,

$$
\Bigl(1+\frac{i^{(p)}}{p}\Bigr)^{p}=\Bigl(1-\frac{d^{(q)}}{q}\Bigr)^{-q}=e^{\delta}=1+i.\tag{5.7}
$$

De la ecuación [(5.7)](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#eq:mf05-maestra) se despeja cualquier tasa en función de otra: para pasar de $i^{(p)}$ a $d^{(q)}$ se calcula primero $1+i$ y luego se despeja la que se busca. Falta saber cómo se ordenan.

**Teorema 5.11** (la cadena de tasas equivalentes). Sea $i>0$ y $m>1$. Entonces

$$
i>i^{(m)}>\delta>d^{(m)}>d.\tag{5.8}
$$

Además $i^{(m)}$ decrece con $m$, $d^{(m)}$ crece con $m$, y ambas tienden a $\delta$.

La idea: las dos tasas nominales son $\delta$ multiplicado por una función monótona de $x=\delta/m$, que vale 1 en el límite $x\to0$. Si una crece y la otra decrece, quedan a lados opuestos de $\delta$.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-cadena).** Con $x=\delta/m$ se vio que $i^{(m)}=\delta\,h(x)$ y $d^{(m)}=\delta\,g(x)$, con $h(x)=\dfrac{e^x-1}{x}$ y $g(x)=\dfrac{1-e^{-x}}{x}$ para $x>0$.

*La función $h$ crece.* Es lo que demuestra el [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html): $i^{(m)}$ decrece con $m$ y tiende a $\delta$, o sea $h$ es creciente con $h(x)\to1$ cuando $x\to0^{+}$, y por tanto $h(x)>1$ para $x>0$.

*La función $g$ decrece.* $g'(x)=\dfrac{xe^{-x}-(1-e^{-x})}{x^{2}}=\dfrac{e^{-x}\,(x+1-e^{x})}{x^{2}}$, negativa porque $e^{x}>1+x$. Como $g(x)\to1$ cuando $x\to0^{+}$, resulta $g(x)<1$ para $x>0$.

Ahora $m\mapsto x=\delta/m$ es decreciente. Como $h$ crece, $i^{(m)}=\delta h(\delta/m)$ decrece con $m$ y es mayor que $\delta$ (pues $h>1$). Como $g$ decrece, $d^{(m)}=\delta g(\delta/m)$ crece con $m$ y es menor que $\delta$ (pues $g<1$). Con $m=1$ se tiene $i^{(1)}=i$ y $d^{(1)}=d$, así que para $m>1$ queda $i>i^{(m)}$ y $d<d^{(m)}$. Juntando todo, vale [(5.8)](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#eq:mf05-cadena). $\blacksquare$

∎

*Diagrama: **Cómo se arma la demostración de la cadena.** Todo parte de $e^{x}>1+x$. Con $x=\delta$ sale $\delta<i$; con $x=-\delta$, $d<\delta$. Las funciones $h$ y $g$ ordenan las nominales: $h$ crece, así que $i^{(m)}$ baja hacia $\delta$ al crecer $m$; $g$ decrece, así que $d^{(m)}$ sube hacia $\delta$. El resultado es la cadena completa.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-6))

Con la cadena en la mano conviene mirar las siete tasas de un mismo 6 % efectivo: se publican con cifras distintas y ninguna es «más barata».

*Diagrama: **La escalera de las tasas al 6 %.** Una recta numérica entre $5{,}60\,\%$ y $6{,}00\,\%$ con las siete tasas equivalentes: $d=5{,}6604\,\%$, $d^{(4)}=5{,}7847\,\%$, $d^{(12)}=5{,}8128\,\%$, $\delta=5{,}8269\,\%$, $i^{(12)}=5{,}8411\,\%$, $i^{(4)}=5{,}8695\,\%$ e $i=6\,\%$. Arriba, la cadena $d<d^{(4)}<d^{(12)}<\delta<i^{(12)}<i^{(4)}<i$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-3))

*Diagrama: **Tabla de equivalencias al 6 %.** Cada fila es una tasa: su símbolo, su nombre, la fórmula que la obtiene desde $i$, su valor y una barra proporcional (la escala va de $5{,}60\,\%$ a $6{,}00\,\%$, ampliada para que se vean las diferencias). Azul, tasas de interés; verde, la fuerza $\delta$; naranja, tasas de descuento.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-7))

Una consecuencia sencilla de la ecuación maestra es una versión de la identidad $1/d-1/i=1$ para tasas nominales.

**Corolario 5.12** (reciprocidad nominal). Para todo $m\ge1$, $\;\dfrac1{d^{(m)}}-\dfrac1{i^{(m)}}=\dfrac1m$.

**Demostración · [Corolario 5.12](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-recipr).** Sea $u=(1+i)^{1/m}$, de modo que $i^{(m)}/m=u-1$ y $d^{(m)}/m=1-1/u=(u-1)/u$. Entonces $\dfrac m{d^{(m)}}=\dfrac u{u-1}$ y $\dfrac m{i^{(m)}}=\dfrac1{u-1}$, y su diferencia es $\dfrac{u-1}{u-1}=1$. Dividiendo por $m$ queda el resultado. $\blacksquare$

∎

Con $m=12$ y $i=6\,\%$: $1/0{,}058128-1/0{,}058411=17{,}2036-17{,}1203=0{,}0833=1/12$. Con $m=1$ es la identidad (d) del [Teorema 5.8](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-identidades).

**Ejemplo 5.13** (una oferta con descuento). Banco Ejemplo ofrece a Emilia un préstamo con interés descontado «5,8 % nominal convertible trimestralmente», $d^{(4)}=0{,}058$. ¿Es mejor que el 6 % efectivo? La ecuación maestra da el efectivo equivalente: $1+i=(1-0{,}058/4)^{-4}=1{,}060165$, o sea $i=6{,}0165\,\%$. El préstamo cuesta $6{,}0165\,\%$ efectivo: más que un crédito al 6 % de interés efectivo, aunque el cartel diga «5,8 %». Una tasa de descuento nominal es de las más bajas de la escalera y por eso parece barata. La normativa de protección al consumidor financiero existe para eso: obliga a informar un costo único y comparable, la tasa efectiva anual.

Las hojas de cálculo ofrecen `INT.EFECTIVO` y `TASA.NOMINAL` para la conversión entre efectiva y nominal de interés, y las librerías de renta fija modelan la equivalencia entre convenciones con objetos tasa; el apartado «En la práctica» las nombra.

### Práctica (en la terminal): Comprueba la cadena de tasas en Python

Vas a calcular las cinco tasas para varias tasas de interés, comprobar $i>i^{(m)}>\delta>d^{(m)}>d$ y ver cómo convergen cuando $i\to0$. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `descuento_compuesto.py` dentro de `matematica-financiera`. Usa `expm1` para que el cálculo siga siendo exacto con tasas muy pequeñas.

```
"""Comprueba la cadena i > i(m) > delta > d(m) > d para varias tasas de interés.

Uso: python descuento_compuesto.py
"""
import numpy as np
import matplotlib.pyplot as plt

M = 12  # períodos por año de las tasas nominales

def cinco_tasas(i, m=M):
    """Devuelve i, i(m), delta, d(m) y d para una tasa efectiva anual i."""
    v = 1 / (1 + i)
    delta = np.log1p(i)
    im = m * np.expm1(delta / m)        # m[(1+i)^(1/m) - 1], estable para i pequeño
    dm = m * -np.expm1(-delta / m)      # m[1 - v^(1/m)]
    d = i * v
    return i, im, delta, dm, d

print(f"{'i':>8} {'i(12)':>10} {'delta':>10} {'d(12)':>10} {'d':>10}   cadena")
for i in [0.001, 0.01, 0.06, 0.20, 0.50]:
    t = cinco_tasas(i)
    ok = all(a > b for a, b in zip(t, t[1:]))
    print(f"{t[0]:8.4f} {t[1]:10.6f} {t[2]:10.6f} {t[3]:10.6f} {t[4]:10.6f}   {'se cumple' if ok else 'NO'}")

# El caso del curso: 6 % efectivo anual
i, im, delta, dm, d = cinco_tasas(0.06)
print("\nAl 6 %: d =", round(d, 6), " v =", round(1 / 1.06, 6), " delta =", round(delta, 6),
      " i(12) =", round(im, 6), " d(12) =", round(dm, 6))
print("1/d(12) - 1/i(12) =", round(1 / dm - 1 / im, 6), " frente a 1/12 =", round(1 / 12, 6))

# Cuando i tiende a cero, las cinco convergen a delta: el cociente tasa/delta tiende a 1
print("\ni -> 0: cociente de cada tasa entre delta")
grilla = np.logspace(-4, np.log10(0.5), 200)
for i in [0.1, 0.01, 0.001, 0.0001]:
    t = np.array(cinco_tasas(i))
    print(f"i = {i:<7} ", np.round(t / t[2], 6))

# Figura: distancia relativa de cada tasa a delta en función de i
t = np.array(cinco_tasas(grilla))
plt.figure(figsize=(7, 4.2))
for fila, nombre in zip([t[0], t[1], t[3], t[4]], ["i", "i(12)", "d(12)", "d"]):
    plt.loglog(grilla, np.abs(fila / t[2] - 1), label=nombre)
plt.xlabel("i (efectiva anual)")
plt.ylabel("|tasa / delta - 1|")
plt.title("Las cinco tasas convergen a delta cuando i tiende a cero")
plt.legend()
plt.tight_layout()
plt.savefig("descuento_compuesto.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python descuento_compuesto.py
```

3. Mira la tabla en la terminal y la figura `descuento_compuesto.png`.

**Qué observar:** la columna «cadena» dice «se cumple» en las cinco filas, también con $i=50\,\%$. Al $6\,\%$ salen $\delta=0{,}058269$, $i^{(12)}=0{,}058411$, $d^{(12)}=0{,}058128$ y $d=0{,}056604$, y $1/d^{(12)}-1/i^{(12)}=0{,}083333=1/12$. En la tabla de cocientes, las cinco tasas divididas entre $\delta$ se acercan a 1 cuando $i$ baja: con $i=0{,}0001$ la peor, $i/\delta$, vale $1{,}00005$. En la figura, las cuatro curvas bajan juntas en escala logarítmica; las nominales con $m=12$ quedan muy por debajo de $i$ y de $d$, porque su distancia a $\delta$ es del orden de $i/m$ y no de $i$.

## Vencimiento común y vencimiento medio a interés compuesto

Una deuda es un flujo de pagos con fechas. A veces conviene sustituir varios pagos por uno solo: refinanciar, consolidar deudas o pactar un pago único. Hay dos preguntas distintas.

**Definición 5.14** (vencimiento común y vencimiento medio). Sean pagos $C_1,\dots,C_k$ en los tiempos $t_1,\dots,t_k$ (en años), y sea $i$ la tasa efectiva anual. Para una fecha $t_c$ dada, el **vencimiento común** (*common due date*) es el pago único $X$ en $t_c$ que los sustituye con equivalencia financiera:

$$
X\,v^{t_c}=\sum_{j=1}^{k}C_j\,v^{t_j}.\tag{5.9}
$$

Si el pago único es la suma $C=\sum C_j$ de los pagos, la fecha $\bar t$ que cumple la equivalencia se llama **vencimiento medio** (*equated time*, *average due date*): $C\,v^{\bar t}=\sum C_jv^{t_j}$.

De la definición se despeja el tiempo, usando que $v^{t}=e^{-\delta t}$:

$$
\bar t=\frac{1}{\delta}\,\ln\frac{\sum C_j}{\sum C_j\,v^{t_j}}=\frac{\ln(\sum C_j)-\ln(\sum C_j v^{t_j})}{\ln(1+i)}.\tag{5.10}
$$

Hay una tentación natural: promediar los plazos con los montos como pesos, $\bar t_a=\sum C_jt_j/\sum C_j$, como hace el [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html) con el vencimiento medio a interés simple. A interés compuesto ese promedio **no** es el vencimiento medio, y siempre se equivoca en el mismo sentido.

**Teorema 5.15** (el vencimiento medio exacto es menor que el aritmético). Con $\bar t_a=\sum C_jt_j/\sum C_j$ y $i>0$, se tiene $\bar t\le\bar t_a$, con igualdad si y solo si todos los $t_j$ son iguales.

La idea: los valores $v^{t_j}$ están sobre una curva **convexa** (*convex*, que se curva hacia arriba). El promedio ponderado de los puntos de una curva convexa queda por encima de la curva, así que se alcanza antes que en el promedio de los plazos.

**Demostración · [Teorema 5.15](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-jensen).** Sean $w_j=C_j/\sum C_j$ los pesos (suman 1) y $\phi(t)=v^{t}=e^{-\delta t}$, que es convexa porque $\phi''(t)=\delta^2e^{-\delta t}>0$. Una función convexa queda por encima de su tangente en cualquier punto $t_0$: $\phi(t)\ge\phi(t_0)+\phi'(t_0)(t-t_0)$. Toma $t_0=\bar t_a=\sum w_jt_j$, multiplica cada desigualdad $\phi(t_j)\ge\phi(\bar t_a)+\phi'(\bar t_a)(t_j-\bar t_a)$ por $w_j$ y suma:

$$
\sum_jw_j\,\phi(t_j)\ \ge\ \phi(\bar t_a)+\phi'(\bar t_a)\sum_jw_j(t_j-\bar t_a)=\phi(\bar t_a),
$$

porque $\sum w_j(t_j-\bar t_a)=0$. Por la definición de $\bar t$, el lado izquierdo es $\phi(\bar t)$. Luego $v^{\bar t}\ge v^{\bar t_a}$, y como $v^t$ es estrictamente decreciente, $\bar t\le\bar t_a$. La convexidad es estricta, así que hay igualdad solo si todos los $t_j$ coinciden. $\blacksquare$

∎

**Ejemplo 5.16** (las tres deudas del estudio de Emilia). Emilia debe a un proveedor 2 000 dólares dentro de 1 año, 3 000 dentro de 3 años y 5 000 dentro de 5 años, y quiere un solo pago por 10 000 dólares. Al 6 % efectivo:

$$
\sum C_jv^{t_j}=2000\cdot0{,}943396+3000\cdot0{,}839619+5000\cdot0{,}747258=1\,886{,}79+2\,518{,}86+3\,736{,}29=8\,141{,}94.
$$

Por [(5.10)](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#eq:mf05-medio), $\bar t=\ln(10\,000/8\,141{,}94)/\ln1{,}06=0{,}2056/0{,}058269=3{,}5277$ años, unos 3 años, 6 meses y 10 días. El promedio aritmético da $(2000\cdot1+3000\cdot3+5000\cdot5)/10\,000=3{,}6$ años. La diferencia es $0{,}072$ años (cerca de 26 días): si Emilia pactara el pago único a $3{,}6$ años, el acreedor recibiría en valor actual $10\,000\,v^{3{,}6}=8\,107{,}72$ en vez de $8\,141{,}94$, es decir, $34{,}22$ dólares menos. Para un vencimiento común en el año 4, el pago único es $X=8\,141{,}94\cdot1{,}06^{4}=10\,279{,}01$.

*Diagrama: **Por qué el vencimiento medio exacto es menor.** La curva $v^t$ con los tres pagos del estudio de Emilia (el tamaño del punto es el monto). El promedio ponderado de los valores $v^{t_j}$ es $0{,}8142$ y la curva lo alcanza en $t=3{,}5277$ (naranja). El promedio aritmético de los plazos, $3{,}6$, cae sobre la curva en $0{,}8108$, más abajo: la convexidad de $v^t$ hace que el promedio de la curva quede por encima de la curva en el promedio.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-8))

> **Laboratorio interactivo: Vencimiento medio: compara la aproximación aritmética con el valor exacto a interés compuesto**
>
> Tres pagos con sus plazos, la tasa $i$ y una fecha para el pago único. La línea de tiempo muestra los pagos de Emilia como flechas que cuelgan bajo el eje, el vencimiento medio exacto (verde) y el aritmético (negro punteado) y, en azul punteado, el pago único de la fecha elegida, que puedes arrastrar con el ratón o con el dedo además de usar el deslizador. Abajo, la curva $v^t$ del [Teorema 5.15](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-jensen). Con los valores iniciales (los tres pagos del estudio de Emilia, $6\,\%$) la lectura da $\bar t=3{,}5277$ frente a $3{,}6000$, y un pago único de $10\,279{,}01$ en el año 4. Pon los tres plazos iguales: los dos promedios coinciden. Sube la tasa o separa los plazos: la brecha crece.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-lab-2

## La ecuación de valor a interés compuesto y su independencia de la fecha focal (demostración)

El [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html) planteó la **ecuación de valor** (*equation of value*): igualar, en una **fecha focal** (*focal date*), el valor de lo que se debe y el de lo que se paga. A interés simple el resultado dependió de esa fecha: las deudas de Emilia de 2 000 a 3 meses y 3 000 a 9 meses, sustituidas por un pago único a 6 meses, dieron $4\,971{,}17$ con la fecha focal en 0, $4\,966{,}57$ en 6 y $4\,965{,}12$ en 12. Eso es un problema: dos personas razonables plantean la misma operación y llegan a pagos distintos. A interés compuesto no ocurre.

**Teorema 5.17** (independencia de la fecha focal). Sean pagos $C_1,\dots,C_k$ (positivos si se reciben, negativos si se pagan) en los tiempos $t_1,\dots,t_k$, y sea $\mathrm{V}(f)=\sum_jC_j(1+i)^{\,f-t_j}$ su valor en la fecha focal $f$. Entonces $\mathrm{V}(f)=(1+i)^{f}\,\mathrm{V}(0)$ para todo $f$. En particular, $\mathrm{V}(f_0)=0$ para una fecha $f_0$ si y solo si $\mathrm{V}(f)=0$ para todas.

La idea: el exponente $f-t_j$ se parte en un factor que solo depende de la fecha focal y otro que solo depende de cada pago.

**Demostración · [Teorema 5.17](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-focal).** Por la propiedad de los exponentes, $(1+i)^{f-t_j}=(1+i)^{f}\,(1+i)^{-t_j}$. Sacando de la suma el factor común $(1+i)^f$, que no depende de $j$,

$$
\mathrm{V}(f)=(1+i)^{f}\sum_jC_j\,(1+i)^{-t_j}=(1+i)^{f}\,\mathrm{V}(0).\tag{5.11}
$$

Como $(1+i)^{f}>0$, $\mathrm{V}(f)=0$ equivale a $\mathrm{V}(0)=0$, sea cual sea $f$. $\blacksquare$

∎

Plantear la ecuación de valor en otra fecha focal multiplica todos sus términos por el mismo número positivo, $(1+i)^{f}$, y una igualdad no cambia si se multiplican ambos lados por lo mismo. Por eso la incógnita sale igual.

**Ejemplo 5.18** (el pago único de Emilia). Emilia debe 2 000 dólares dentro de 1 año y 3 000 dentro de 3 años, y propone un solo pago $x$ dentro de 2 años, al 6 % efectivo. Con la fecha focal en 0: $2000v+3000v^{3}=x\,v^{2}$, y $x=2000(1{,}06)+3000/1{,}06=2\,120{,}00+2\,830{,}19=4\,950{,}19$. Con la fecha focal en 2: $2000\cdot1{,}06+3000\cdot1{,}06^{-1}=x$, el mismo número. Con la fecha focal en 4: $2000\cdot1{,}06^{3}+3000\cdot1{,}06=x\cdot1{,}06^{2}$, de nuevo $4\,950{,}19$. A interés simple al 6 %, el mismo problema da $4\,960{,}67$ con la fecha focal en 0, $4\,950{,}19$ en 2 y $4\,946{,}43$ en 4.

*Diagrama: **La misma operación en tres fechas focales.** Arriba, las dos deudas (2 000 en el año 1 y 3 000 en el 3) y el pago único $x$ del año 2. Abajo, el valor de $x$ según la fecha focal: a interés compuesto, $4\,950{,}19$ siempre; a interés simple, $4\,960{,}67$; $4\,950{,}19$; $4\,946{,}43$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-diagrama-9))

La independencia no es un detalle técnico: caracteriza al interés compuesto.

**Proposición 5.19** (la independencia implica el interés compuesto). Se suponen dos hipótesis sobre la equivalencia entre capitales. **(H1) Independencia de la fecha focal**, que equivale a que la equivalencia sea transitiva: si dos capitales son equivalentes a un tercero en una fecha, lo son entre sí en cualquier otra. **(H2) Estacionariedad**: un capital invertido en la fecha $s$ crece por el factor $a(t)$ en el tiempo $t$, sea cual sea $s$. Entonces la función de acumulación cumple $a(s+t)=a(s)\,a(t)$.

La idea: se lleva el mismo dólar de hoy a $s+t$ por dos caminos y se exige, por la independencia de la fecha focal, que lleguen al mismo número.

**Demostración · [Proposición 5.19](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-caracteriza).** Un dólar en 0 equivale, por definición de $a$, a $a(s+t)$ dólares en $s+t$. También equivale a $a(s)$ dólares en $s$, y por (H2) esos $a(s)$ dólares, invertidos en $s$, equivalen a $a(s)\,a(t)$ en $s+t$. Los dos montos en $s+t$ son equivalentes al mismo dólar de 0, así que por (H1) son iguales: $a(s+t)=a(s)\,a(t)$. $\blacksquare$

∎

Esa ecuación funcional, con $a$ continua, solo la cumplen las exponenciales $a(t)=(1+i)^t$: es el teorema del [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html): **el interés compuesto es el único régimen de acumulación coherente en este sentido**. Con interés simple, $a(1+1)=1+2i\ne(1+i)^2=a(1)a(1)$, y por eso la fecha focal importa.

> **Laboratorio interactivo: Fecha focal a interés compuesto: arrastra la fecha y comprueba que la ecuación de valor da la misma incógnita en cualquier punto**
>
> Dos deudas (2 000 en el año 1 y 3 000 en el año 3) y un pago único $x$ en la fecha que elijas (por defecto, el año 2). Arrastra la línea vertical, que es la fecha focal, sobre la línea de tiempo (con el ratón o con el dedo) o usa el deslizador: la lectura traslada cada término a esa fecha y despeja $x$. Con interés compuesto al $6\,\%$ siempre sale $4\,950{,}19$. Cambia el selector a interés simple y arrastra de nuevo: $x$ sale $4\,960{,}67$ con la fecha focal en 0 y $4\,946{,}43$ en 4. La gráfica de abajo muestra $x$ en función de la fecha focal: una recta horizontal o una curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#05-lab-4

La ecuación de valor también sirve para despejar la fecha. Como la fecha focal no importa, conviene elegir la que simplifique las cuentas, por ejemplo la del pago desconocido. El caso más simple es el plazo en que una suma se convierte en otra: $8\,000\,(1+i)^{t}=10\,000$ da $t=\ln1{,}25/\ln1{,}06=3{,}83$ años. El mismo cálculo se hace con la tasa de descuento: $8\,000=10\,000(1-d)^t$ con $d=5{,}6604\,\%$ da el mismo $3{,}83$, porque $1-d=v$.

> **En la práctica.** **Dónde vive el descuento compuesto.** El core bancario guarda cada tasa con su base: «efectiva anual» o «nominal», de interés o de descuento, y la **convención de capitalización** (*compounding convention*), de modo que dos productos con tasas aparentemente distintas se puedan comparar en una sola columna, la efectiva anual que obliga a informar la normativa de protección al consumidor financiero. En una hoja de cálculo, `INT.EFECTIVO(tasa_nominal; periodos)` y `TASA.NOMINAL(tasa_efectiva; periodos)` convierten entre efectiva y nominal de interés; el descuento a un factor $v^t$ es la función `(1+tasa)^-t`. Los sistemas de tesorería construyen una **curva de factores de descuento** (*discount factor curve*) $t\mapsto v^t$ y valoran cualquier flujo multiplicando cada pago por su factor: es el vencimiento medio y la ecuación de valor aplicados a miles de pagos a la vez, y la independencia de la fecha focal es la razón de que la curva pueda construirse en una sola fecha de valoración. En QuantLib, `ql.InterestRate(0.06, ql.Actual365Fixed(), ql.Compounded, ql.Annual)` tiene el método `equivalentRate` que convierte a otra capitalización, incluida la continua, y `discountFactor(t)` da $v^t$. Las letras del tesoro de varios países se cotizan con una tasa de descuento (simple, como en el [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html)), y la tabla de equivalencias de este capítulo es la que se usa para compararlas con un depósito.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Una tasa de descuento efectiva anual es $d=4\,\%$. Halla $i$, $v$ y $\delta$.

**Pista.** Usa $i=d/(1-d)$ y $v=1-d$.

**Solución.** $i=0{,}04/0{,}96=4{,}1667\,\%$; $v=0{,}96$; $\delta=-\ln0{,}96=0{,}040822$, que queda entre $d=0{,}04$ e $i=0{,}041667$, como pide la [Proposición 5.9](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-orden).

**Ejercicio 5.2** ★☆☆. Emilia necesita saber cuánto valen hoy 1 000 dólares pagaderos dentro de 5 años a descuento compuesto con $d=8\,\%$ por año. Compara con el interés $i=8\,\%$.

**Pista.** Con $d$: $(1-d)^5$. Con $i$: $(1+i)^{-5}$.

**Solución.** Con $d=8\,\%$: $1000\cdot0{,}92^{5}=659{,}08$. Con $i=8\,\%$: $1000\cdot1{,}08^{-5}=680{,}58$. La tasa de descuento del $8\,\%$ descuenta más, porque equivale a un interés de $8{,}696\,\%$.

**Ejercicio 5.3** ★★☆. Banco Ejemplo ofrece un préstamo a descuento con $d^{(12)}=6\,\%$ nominal mensual. Halla la tasa efectiva de interés equivalente y la de descuento efectiva.

**Pista.** De [(5.5)](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#eq:mf05-dm), $v=(1-d^{(12)}/12)^{12}$.

**Solución.** $v=(1-0{,}005)^{12}=0{,}941623$, así que $i=1/v-1=6{,}1996\,\%$ y $d=1-v=5{,}8377\,\%$. Un «6 % nominal mensual de descuento» cuesta 6,20 % efectivo, más que un 6 % de interés efectivo.

**Ejercicio 5.4** ★★☆. Demuestra que $d^{(m)}<i^{(m)}$ para todo $m\ge1$ y que $i^{(m)}-d^{(m)}=\dfrac{i^{(m)}d^{(m)}}{m}$.

**Pista.** Es el [Corolario 5.12](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-recipr): pasa todo a un común denominador.

**Solución.** De $1/d^{(m)}-1/i^{(m)}=1/m>0$ se sigue $1/d^{(m)}>1/i^{(m)}$, es decir, $d^{(m)}<i^{(m)}$ (ambas positivas). Y $\dfrac{i^{(m)}-d^{(m)}}{i^{(m)}d^{(m)}}=\dfrac1{d^{(m)}}-\dfrac1{i^{(m)}}=\dfrac1m$, de donde $i^{(m)}-d^{(m)}=i^{(m)}d^{(m)}/m$.

**Ejercicio 5.5** ★★☆. Calcula el vencimiento medio de dos pagos, 3 000 dólares en 2 años y 4 000 en 6 años, a $i=5\,\%$ efectivo, y compáralo con el promedio aritmético.

**Pista.** Usa [(5.10)](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#eq:mf05-medio). El valor actual es $3000\,v^{2}+4000\,v^{6}$.

**Solución.** $3000\cdot0{,}907029+4000\cdot0{,}746215=2\,721{,}09+2\,984{,}86=5\,705{,}95$. $\bar t=\ln(7000/5705{,}95)/\ln1{,}05=4{,}1894$ años. El promedio aritmético es $(6000+24000)/7000=4{,}2857$. El exacto es menor, como asegura el [Teorema 5.15](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-jensen).

**Ejercicio 5.6** ★★☆. Emilia debe 5 000 dólares dentro de 2 años y 5 000 dentro de 6 años. Quiere pagar todo en un pago único dentro de 4 años, al 6 % efectivo. Halla el pago. ¿Es 10 000?

**Pista.** Plantea la ecuación en el año 4: cada deuda se traslada con $(1{,}06)^{4-t}$.

**Solución.** $x=5000\cdot1{,}06^{2}+5000\cdot1{,}06^{-2}=5\,618{,}00+4\,449{,}98=10\,067{,}98$. No es 10 000: la fecha media aritmética (4 años) no es el vencimiento medio, que es menor que 4 ($\bar t=3{,}8837$ años). Por eso el pago de 4 años debe ser algo mayor que la suma.

**Ejercicio 5.7** ★★★. Demuestra que si $C_j>0$ y todos los $t_j$ son iguales a $\tau$, el vencimiento medio es $\tau$. Y que si $t_1<t_2$ con $C_1,C_2>0$, entonces $t_1<\bar t<t_2$.

**Pista.** En el primer caso, $\sum C_jv^{\tau}=(\sum C_j)v^{\tau}$. En el segundo, $v^{t_2}<\frac{C_1v^{t_1}+C_2v^{t_2}}{C_1+C_2}<v^{t_1}$ por ser promedio ponderado de dos números.

**Solución.** Primer caso: $C\,v^{\bar t}=\sum C_jv^{\tau}=C\,v^{\tau}$, y $v^t$ es inyectiva, así que $\bar t=\tau$. Segundo caso: el promedio ponderado de $v^{t_1}$ y $v^{t_2}$ está estrictamente entre ellos, y $v^{\bar t}$ es ese promedio; como $v^t$ es estrictamente decreciente y continua, existe un único $\bar t$ entre $t_1$ y $t_2$ con ese valor.

**Ejercicio 5.8** ★★★. Demuestra que $\displaystyle\lim_{m\to\infty}m\bigl(i^{(m)}-\delta\bigr)=\tfrac12\,\delta^{2}$. ¿Qué dice sobre la rapidez de la convergencia de $i^{(m)}$ a $\delta$?

**Pista.** $i^{(m)}-\delta=\delta\,(h(x)-1)$ con $x=\delta/m$, y $h(x)=1+x/2+x^2/6+\cdots$ (serie de $e^x$).

**Solución.** $m\,(i^{(m)}-\delta)=m\delta\,(h(x)-1)=m\delta\,(x/2+x^2/6+\cdots)$ con $x=\delta/m$, es decir, $\delta\cdot\dfrac{\delta}{2}+O(1/m)\to\dfrac{\delta^{2}}2$. La diferencia $i^{(m)}-\delta$ es de orden $1/m$: al duplicar $m$ se reduce a la mitad. Con $i=6\,\%$, $\delta^2/2=0{,}0017$: para $m=12$ la diferencia es $0{,}000142$, cerca de $0{,}0017/12$.

**Ejercicio 5.9** ★★☆. Emilia sustituye 4 000 dólares pagaderos en 1 año y 6 000 pagaderos en 4 años por un pago único dentro de 3 años, al 6 % efectivo. Plantea la ecuación con la fecha focal en 0 y con la fecha focal en 3, y comprueba que dan lo mismo.

**Pista.** Con la fecha focal en 0, $x\,v^{3}=4000\,v+6000\,v^{4}$. Con la fecha focal en 3, cada deuda se traslada con $1{,}06^{3-t}$.

**Solución.** Fecha focal en 0: $4000\cdot0{,}943396+6000\cdot0{,}792094=3\,773{,}58+4\,752{,}56=8\,526{,}15$, y $x=8\,526{,}15\cdot1{,}06^{3}=10\,154{,}78$. Fecha focal en 3: $x=4000\cdot1{,}06^{2}+6000\cdot1{,}06^{-1}=4\,494{,}40+5\,660{,}38=10\,154{,}78$. Es el [Teorema 5.17](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html#mf05-focal): las dos ecuaciones difieren en el factor $1{,}06^{3}$.

**Ejercicio 5.10** ★☆☆. Con $i=6\,\%$, completa: $d^{(4)}$ es $5{,}7847\,\%$ y $i^{(4)}$ es $5{,}8695\,\%$. Comprueba con ellas $1/d^{(4)}-1/i^{(4)}=1/4$.

**Pista.** Calcula los dos recíprocos con cuatro decimales.

**Solución.** $1/0{,}057847=17{,}2870$ y $1/0{,}058695=17{,}0372$; la resta es $0{,}2498\approx0{,}25$. La diferencia con $0{,}25$ es redondeo de las tasas a seis decimales.

## Con la IA

### Prompt para la IA: Conviérteme una oferta

```
Dame cinco ofertas de crédito con tasas escritas de maneras distintas (efectiva anual, nominal mensual de interés, nominal trimestral de descuento, descuento anual, fuerza de interés continua), sin decirme cuál es la más barata. Yo las convertiré a tasa efectiva anual con la ecuación maestra de equivalencia y las ordenaré; corrígeme si confundo una tasa de descuento con una de interés o si olvido que $d^{(m)}$ y $i^{(m)}$ no son lo mismo.
```

### Prompt para la IA: Revisa mi demostración de la cadena

```
Te voy a pasar mi demostración de que $i>i^{(m)}>\delta>d^{(m)}>d$. Revisa que use bien las funciones $h(x)=(e^x-1)/x$ y $g(x)=(1-e^{-x})/x$, que justifique la monotonía con la derivada y no solo con valores numéricos, y que trate aparte el caso $m=1$. Señala el primer paso que falte, sin darme la demostración completa.
```

## La idea clave

La tasa de descuento $d=i/(1+i)$ mide el mismo interés que $i$ pero sobre el monto final; con $v=1-d$ y $\delta=-\ln v$ se tienen cuatro formas equivalentes de hablar del precio del tiempo, las dos nominales se acercan a la continua cuando $m$ crece, y las siete tasas publicadas del $6\,\%$ quedan ordenadas: $d<d^{(m)}<\delta<i^{(m)}<i$. El vencimiento medio exacto $\bar t=\ln(\sum C/\sum Cv^{t})/\delta$ es menor que el aritmético por la convexidad de $v^t$. Y el interés compuesto tiene una propiedad que ningún otro régimen tiene: el valor de un flujo en la fecha $f$ es $(1+i)^f$ por su valor en 0. **A interés compuesto, una ecuación de valor da el mismo resultado sea cual sea la fecha focal.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre $i$ y $d$ en un préstamo de 10 000 a un año que entrega 9 433,96?**
  Respuesta: Los dos miden el interés de $566{,}04$: $i=6\,\%$ lo divide entre lo recibido y $d=5{,}6604\,\%$ entre lo pagado.
- **¿Por qué $d=iv$?**
  Respuesta: Porque $d=i/(1+i)$, y $v=1/(1+i)$: el interés de un período, descontado un período.
- **¿Qué orden tienen $d$, $d^{(m)}$, $\delta$, $i^{(m)}$ e $i$ para $m>1$?**
  Respuesta: $d<d^{(m)}<\delta<i^{(m)}<i$.
- **¿Qué valor común tienen $i^{(m)}$ y $d^{(m)}$ cuando $m\to\infty$?**
  Respuesta: La fuerza de interés $\delta=\ln(1+i)=-\ln v$.
- **¿Qué relación hay entre $1/d^{(m)}$ y $1/i^{(m)}$?**
  Respuesta: Su diferencia es $1/m$.
- **¿Por qué el vencimiento medio exacto es menor que el aritmético?**
  Respuesta: Porque $v^t$ es convexa: el promedio ponderado de $v^{t_j}$ queda por encima de $v$ en el promedio de los $t_j$.
- **¿Por qué a interés compuesto no importa la fecha focal?**
  Respuesta: Porque trasladar todos los pagos a otra fecha $f$ los multiplica a todos por el mismo factor $(1+i)^{f}$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué componentes (comisiones, seguros, cargos) entran en el costo financiero total de un crédito además de la tasa, y cómo se calcula?
   Pista: busca «APR total cost of credit fees insurance included».
2. ¿Por qué el rendimiento equivalente en bono de una letra del tesoro no coincide con su tasa de descuento?
   Pista: busca «Treasury bill discount yield bond equivalent yield formula».
3. ¿Qué es un bono cupón cero y qué relación tiene su precio con el factor de descuento $v^t$?
   Pista: busca «zero coupon bond price discount factor curve».
4. ¿Qué diferencia hay entre `ql.Compounded` y `ql.SimpleThenCompounded` en QuantLib, y para qué producto sirve la segunda?
   Pista: busca «QuantLib SimpleThenCompounded InterestRate».
5. ¿Qué convención de conteo de días usan los sistemas de tesorería para convertir plazos en fracciones de año?
   Pista: busca «day count convention actual/365 30/360 actual/actual ISDA».

## Para saber más

### Para saber más

- [Discounting](https://en.wikipedia.org/wiki/Discounting) · el descuento de flujos, factores de descuento y tasa de descuento, en inglés
- [Nominal interest rate](https://en.wikipedia.org/wiki/Nominal_interest_rate) · tasa nominal frente a efectiva y la capitalización, en inglés
- [Force of interest](https://en.wikipedia.org/wiki/Force_of_interest) · la fuerza de interés como límite de las tasas nominales, en inglés
- [Compound interest](https://en.wikipedia.org/wiki/Compound_interest) · interés compuesto, periodicidad y equivalencia, en inglés
- [QuantLib-Python](https://quantlib-python-docs.readthedocs.io/en/latest/) · documentación de QuantLib en Python, con el objeto de tasa y sus conversiones, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · funciones financieras de Python con la convención de signos de flujo de caja, en inglés

---

# Rentas ciertas constantes

*Un plan de ahorro de 3 600 dólares al año durante diez años, una cuota de préstamo, el alquiler de un local, una pensión: todas son **rentas**, sucesiones de pagos iguales en fechas regulares. ¿Cuánto vale hoy el plan de Emilia? ¿Cuánto habrá acumulado al final? ¿Y si deposita al comienzo de cada año, o si empieza a ahorrar dentro de cinco, o si el pago no termina nunca? Cada pregunta es una serie geométrica de valores actuales, y su suma es una fórmula cerrada: $a_{\overline{n}|}=(1-v^n)/i$, $s_{\overline{n}|}=((1+i)^n-1)/i$, $\ddot a_{\overline{n}|}=(1+i)\,a_{\overline{n}|}$, $_{k|}a_{\overline{n}|}=v^ka_{\overline{n}|}$ y $a_{\overline{\infty}|}=1/i$. Este capítulo las demuestra todas, las clasifica y enseña a leerlas en una línea de tiempo: valorar una renta es elegir la fecha.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta ahora el curso trabajó con un pago a la vez: un capital que se acumula, una deuda que se descuenta. Casi ningún producto financiero real es así. Un préstamo se paga en cuotas, un plan de ahorro se alimenta con depósitos regulares, un arrendamiento paga una mensualidad. Este capítulo valora esas sucesiones de pagos cuando los pagos son **iguales** y **seguros** (de ahí «ciertas»), y la tasa no cambia. Los capítulos siguientes relajan una condición a la vez: el [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html) los pagos que no coinciden con el período de la tasa, el [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html) los pagos que crecen y el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) el uso de las rentas en un préstamo.

**Observación 6.1** (Las finanzas de Emilia). **Emilia Tobar** (34 años, diseñadora independiente, clienta de Banco Ejemplo) abre un plan de ahorro para los estudios de su hija Lara, de 8 años en 2027: **3 600 dólares al año durante 10 años**, a la tasa de referencia del curso, 6 % efectivo anual. Las preguntas del capítulo son las suyas: cuánto vale el plan hoy y cuánto acumula, qué cambia si deposita al comienzo de cada año, qué valdría un plan que empieza dentro de cinco años, y qué capital produciría 3 600 dólares al año para siempre. Todo en dólares.

## Definición y clasificación de las rentas

> **Imagínalo así.** Piensa en una escalera de pagos iguales. Cada peldaño es un pago de la misma altura, uno por período, y todos están a distinta distancia de la fecha en que quieres medir. Valorar la renta es llevar cada peldaño a esa fecha y sumar: los peldaños lejanos pesan menos si miras hacia atrás (se descuentan) y más si miras hacia adelante (se acumulan). La fecha que elijas decide el nombre: $a$, $s$, $\ddot a$, $\ddot s$.

**Definición 6.2** (renta cierta). Una **renta cierta** (*annuity certain*) es una sucesión de pagos en fechas determinadas de antemano. Cada pago es un **término** (*payment*); el tiempo entre dos pagos consecutivos es el **período de renta** (*payment period*); el tiempo desde el comienzo del primer período hasta el final del último es el **plazo** (*term*). Es **constante** si todos los términos son iguales. En este capítulo el período de la renta coincide con el de la tasa efectiva $i$, que es fija, y se toma por unidad de tiempo el año.

Las rentas se clasifican por tres preguntas independientes.

- **¿Cuándo se paga cada término?** Si al final de cada período, la renta es **vencida** u ordinaria (*annuity-immediate*, *ordinary annuity*); si al comienzo, **anticipada** (*annuity-due*).
- **¿Cuándo empieza?** Si el primer período arranca hoy, es **inmediata**; si hay $k$ períodos de espera antes, es **diferida** (*deferred*).
- **¿Cuánto dura?** Si el número de términos $n$ es finito, es **temporal**; si no termina, **perpetua** (*perpetuity*).

Las tres respuestas se combinan, y eso da ocho tipos. El árbol de la figura los ordena; el resto del capítulo los valora uno a uno.

*Diagrama: **Cómo se clasifica una renta cierta constante.** Tres preguntas, dos respuestas cada una: vencida o anticipada, inmediata o diferida, temporal o perpetua. Las ocho combinaciones tienen valor actual y valor final (salvo las perpetuas, que no tienen valor final). Las rentas variables y las fraccionadas se estudian en los capítulos 8 y 7.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-1))

El plan de Emilia es una renta temporal, inmediata y, según cuándo deposite, vencida o anticipada. Para valorar cualquiera de ellas hace falta una **fecha de valoración** (*valuation date*) y la tasa. Las dos fechas naturales son un período antes del primer pago, donde se obtiene el **valor actual** (*present value*), y la del último pago, donde se obtiene el **valor final** o **monto** (*accumulated value*).

## Valor actual y final de la renta vencida: aₙ y sₙ (la suma geométrica está en Sucesiones y series)

Con pagos de 1 al final de cada uno de $n$ períodos, el valor actual es la suma de los valores actuales de cada pago, y el valor final es la suma de lo que cada pago acumula hasta el último.

**Definición 6.3** (aₙ y sₙ). Con $v=(1+i)^{-1}$, el **valor actual de la renta unitaria vencida** (*present value of an annuity-immediate*) y su **valor final** (*accumulated value*) son

$$
a_{\overline{n}|}=v+v^2+\cdots+v^n,\qquad s_{\overline{n}|}=(1+i)^{n-1}+(1+i)^{n-2}+\cdots+(1+i)+1.\tag{6.1}
$$

Para una renta de término $R$, el valor actual es $R\,a_{\overline{n}|}$ y el valor final es $R\,s_{\overline{n}|}$. Se lee «a ángulo $n$» y «s ángulo $n$». Con la tasa explícita, $a_{\overline{10}|0{,}06}$.

Cada término de $a_{\overline n|}$ es lo que vale hoy un pago del final del año $k$; cada término de $s_{\overline n|}$ es lo que un pago del año $k$ vale en el año $n$, $(1+i)^{n-k}$. Las dos sumas son geométricas, y su fórmula cerrada es la que hace útiles a los símbolos.

**Teorema 6.4** (fórmulas cerradas de aₙ y sₙ). Para $i>0$,

$$
a_{\overline{n}|}=\frac{1-v^{n}}{i},\qquad s_{\overline{n}|}=\frac{(1+i)^{n}-1}{i},\qquad s_{\overline{n}|}=(1+i)^{n}\,a_{\overline{n}|}.\tag{6.2}
$$

La idea: multiplicar la suma por $1+i$ desplaza cada término un lugar; al restar, casi todo se cancela. Es la suma de una **serie geométrica** (*geometric series*) finita, que el curso de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html) demuestra con la misma técnica; se repite aquí para tenerla a mano.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas).** Sea $A=a_{\overline n|}=v+v^2+\cdots+v^n$. Como $(1+i)v=1$, multiplicar por $1+i$ da

$$
(1+i)A=1+v+v^2+\cdots+v^{n-1}.
$$

Restar $A$ de $(1+i)A$ cancela los términos de $v$ a $v^{n-1}$ y deja $iA=1-v^{n}$, de donde $A=(1-v^n)/i$.

Para $s_{\overline n|}$, cada término es $(1+i)^{n}$ por el término de $a_{\overline n|}$ del mismo año: $(1+i)^{n}v^{k}=(1+i)^{n-k}$, y la suma de $k=1$ a $n$ de $(1+i)^{n-k}$ es $s_{\overline n|}$. Así $s_{\overline n|}=(1+i)^{n}a_{\overline n|}=\dfrac{(1+i)^{n}-1}{i}$, porque $(1+i)^{n}(1-v^{n})=(1+i)^{n}-1$. $\blacksquare$

∎

*Diagrama: **La demostración en una imagen.** Con $n=5$: arriba, $a_{\overline5|}=v+v^2+v^3+v^4+v^5$; abajo, $(1+i)\,a_{\overline5|}=1+v+v^2+v^3+v^4$, con cada término desplazado. Las líneas punteadas unen los términos que se cancelan al restar. Sobran $1$ abajo y $v^5$ arriba: $i\,a_{\overline5|}=1-v^5$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-4))

**Ejemplo 6.5** (el plan de ahorro de Emilia). Con $i=0{,}06$ y $n=10$: $v^{10}=0{,}558395$, $a_{\overline{10}|}=(1-0{,}558395)/0{,}06=7{,}360087$ y $s_{\overline{10}|}=1{,}790848\cdot7{,}360087=13{,}180795$. Con depósitos de 3 600 dólares al final de cada año:

$$
\text{valor actual: }3600\cdot7{,}360087=26\,496{,}31,\qquad\text{valor final: }3600\cdot13{,}180795=47\,450{,}86.
$$

Emilia deposita 36 000 en total; los intereses suman $11\,450{,}86$. Si un banco le prestara hoy 26 496,31 dólares al 6 %, se daría por pagado con esos diez depósitos: ese es el sentido de «valor actual».

*Diagrama: **El plan de Emilia en la línea de tiempo.** Diez pagos de 3 600 dólares en los años 1 a 10. Valorado en el año 0 (una vez antes del primer pago) vale $3600\,a_{\overline{10}|}=26\,496{,}31$; valorado en el año 10 (en el último pago) vale $3600\,s_{\overline{10}|}=47\,450{,}86$, que es $1{,}06^{10}$ veces más.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-2))

*Diagrama: **La renta como suma geométrica.** A la izquierda, las barras de $v^k$ para $k=1,\dots,10$ al $6\,\%$, de $0{,}943$ a $0{,}558$; cada una es lo que vale hoy un dólar del año $k$. A la derecha, las mismas barras apiladas forman una torre de altura $7{,}360087=a_{\overline{10}|}$, igual a $(1-v^{10})/i$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-3))

Una relación entre $a$ y $s$ explica por qué un préstamo con cuota constante y un fondo de ahorro para pagarlo cuestan lo mismo.

**Proposición 6.6** (1/aₙ = 1/sₙ + i). Para todo $n\ge1$, $\dfrac1{a_{\overline n|}}=\dfrac1{s_{\overline n|}}+i$.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-recip).** Por el [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas), $\dfrac1{a_{\overline n|}}=\dfrac{i}{1-v^n}$ y $\dfrac1{s_{\overline n|}}=\dfrac{i}{(1+i)^n-1}=\dfrac{i\,v^{n}}{1-v^{n}}$ (se multiplica numerador y denominador por $v^n$). Restando, $\dfrac1{a_{\overline n|}}-\dfrac1{s_{\overline n|}}=\dfrac{i(1-v^n)}{1-v^n}=i$. $\blacksquare$

∎

Con los números de Emilia, $1/7{,}360087=0{,}135868$ y $1/13{,}180795=0{,}075868$, que difieren en $0{,}06$. La lectura económica es clara: la cuota $R$ que amortiza una deuda de $1$ en $n$ años ($1/a_{\overline n|}$) es la cuota $1/s_{\overline n|}$ de un fondo que reúne $1$ en $n$ años, más el interés $i$ sobre lo adeudado. El [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) usa esto en el fondo de amortización.

> **Laboratorio interactivo: La renta como suma geométrica: mira los términos vᵏ apilarse uno a uno y la fórmula cerrada de aₙ aparecer al lado**
>
> Los términos $v^k$ como barras decrecientes y, a la derecha, apilados en una torre. Agrega o quita términos con los botones (o pulsa «Reproducir» para verlos sumarse), mueve $n$ y la tasa $i$. La torre crece hasta una altura que coincide con la fórmula cerrada $(1-v^n)/i$ y se acerca a $1/i$. La lectura da la suma término a término, la fórmula cerrada y su diferencia (ceros de redondeo); con $n=10$ e $i=6\,\%$ sale $7{,}360087$. También muestra el truco de la demostración: $1-i\,a_{\overline n|}=v^n$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-3

Dos preguntas inversas aparecen siempre: dada la renta, ¿cuánto vale cada pago?, y dado el pago, ¿cuántos pagos hacen falta? La primera es una división.

**Ejemplo 6.7** (la cuota de una renta de valor actual 30 000). Un crédito de 30 000 dólares al 6 % efectivo, pagadero en 10 cuotas anuales vencidas iguales, tiene cuota $R=30\,000/a_{\overline{10}|}=30\,000/7{,}360087=4\,076{,}04$ dólares. En total se pagan $40\,760{,}40$, y los intereses son $10\,760{,}40$.

La segunda es un logaritmo. De $R\,a_{\overline n|}=A$ se despeja $v^{n}=1-iA/R$ y, tomando logaritmos,

$$
n=\frac{-\ln\bigl(1-iA/R\bigr)}{\ln(1+i)}.\tag{6.3}
$$

Solo existe si $iA<R$: la cuota debe cubrir al menos el interés del primer año. Si Emilia quisiera pagar los 30 000 con cuotas de 3 600, $iA/R=0{,}5$, y $n=-\ln0{,}5/\ln1{,}06=11{,}8957$ años: 11 cuotas de 3 600 y un último pago menor, de $3\,234{,}11$ en el año 12, que completa la deuda. En cambio, la tasa $i$ no se puede despejar con fórmula cerrada; el [cap. 14](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html) la calcula por métodos numéricos.

> **Laboratorio interactivo: Calculadora con pasos: fija el valor actual, la tasa y el plazo y mira cómo se despeja la cuota**
>
> Elige la incógnita: la cuota $R$ (dados $A$, $i$ y $n$) o el plazo $n$ (dados $A$, $i$ y $R$), y si los pagos son vencidos o anticipados. La lectura escribe cada paso: $v$, $v^n$, $1-v^n$, $a_{\overline n|}$ y la división final, y comprueba que $R\,a_{\overline n|}=A$. Con los valores iniciales, $30\,000$ al $6\,\%$ en 10 años, sale $a_{\overline{10}|}=7{,}360087$ y $R=4\,076{,}04$. Cambia la incógnita al plazo con $R=3\,600$: sale $11{,}8957$ años. Baja $R$ hasta $1\,800$: ya no alcanza ni para los intereses y la página lo avisa.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-4

### Práctica (en la terminal): Compara numpy_financial con la fórmula cerrada

Vas a programar $a_{\overline n|}$ y $s_{\overline n|}$ a mano, compararlos con `numpy_financial.pv` y `fv`, y ver cómo $a_{\overline n|}$ se acerca a $1/i$. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `rentas_ciertas.py` dentro de `matematica-financiera`. Ojo con los signos: `numpy_financial` usa la convención de signos del flujo de caja, en la que lo que se **paga** es negativo; por eso `pmt` es `-R` y el valor actual sale positivo.

```
"""Valor actual y final de una renta cierta: fórmulas cerradas frente a numpy_financial.

Uso: python rentas_ciertas.py
"""
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt

i, n, R = 0.06, 10, 3600.0          # el plan de ahorro de Emilia
v = 1 / (1 + i)
d = i * v

def a_vencida(n, i):
    """a_n = (1 - v^n) / i, programada a mano."""
    return (1 - (1 + i) ** -n) / i

def s_vencida(n, i):
    """s_n = ((1 + i)^n - 1) / i."""
    return ((1 + i) ** n - 1) / i

a, s = a_vencida(n, i), s_vencida(n, i)
a_dd = a * (1 + i)           # a con dos puntos: la renta anticipada
s_dd = s * (1 + i)

print(f"a_10 = {a:.6f}   s_10 = {s:.6f}   a_10 anticipada = {a_dd:.6f}")
print(f"a mano:  valor actual R*a = {R * a:.2f}   valor final R*s = {R * s:.2f}")

# numpy_financial usa la convención de signos de flujo de caja: lo que se paga es negativo.
# Con pmt = -3600 (Emilia paga), pv y fv salen positivos: lo que vale el plan.
print("pv  vencida   :", round(float(npf.pv(i, n, -R)), 2))
print("fv  vencida   :", round(float(npf.fv(i, n, -R, 0)), 2))
print("pv  anticipada:", round(float(npf.pv(i, n, -R, 0, when="begin")), 2))
print("fv  anticipada:", round(float(npf.fv(i, n, -R, 0, when="begin")), 2))

# Con un pmt positivo (se recibe) el valor actual sale negativo: es lo que habría que pagar hoy
print("pv con pmt = +3600:", round(float(npf.pv(i, n, R)), 2))

# Despejar la cuota y el plazo
print("cuota de una renta de valor actual 30 000:", round(float(-npf.pmt(i, n, 30000)), 2), "=", round(30000 / a, 2))
print("plazo con cuota 3 600 y valor actual 30 000:", round(float(npf.nper(i, -R, 30000)), 4), "años")

# Perpetuidad: a_n se acerca a 1/i
for m in (10, 20, 40, 80, 200):
    print(f"n = {m:3d}   a_n = {a_vencida(m, i):.6f}   1/i = {1 / i:.6f}")

# Figura: a_n frente a n con la asíntota 1/i
ns = np.arange(0, 121)
plt.figure(figsize=(7, 4.2))
plt.plot(ns, a_vencida(ns, i), label="a_n (vencida)")
plt.plot(ns, a_vencida(ns, i) * (1 + i), "--", label="a_n anticipada")
plt.axhline(1 / i, color="tab:red", linestyle=":", label="1/i = 16,67")
plt.xlabel("n (pagos)")
plt.ylabel("valor actual de la renta unitaria")
plt.legend()
plt.tight_layout()
plt.savefig("rentas_ciertas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python rentas_ciertas.py
```

3. Mira la terminal y la figura `rentas_ciertas.png`.

**Qué observar:** la fórmula a mano da $a_{10}=7{,}360087$, $s_{10}=13{,}180795$ y $3600\,a_{10}=26\,496{,}31$, y `npf.pv` da exactamente $26\,496{,}31$, y `npf.fv`, $47\,450{,}86$: con `pmt=-3600` los dos salen positivos, porque en la convención de signos Emilia **paga** y lo que valen sus depósitos es una entrada. Con `pmt=+3600` el valor actual sale $-26\,496{,}31$: el signo siempre es el opuesto al del pago. Con `when="begin"` salen $28\,086{,}09$ y $50\,297{,}91$, los valores de la renta anticipada de la próxima sección. `pmt` devuelve la cuota $4\,076{,}04$ y `nper`, $11{,}8957$ años, igual que la fórmula [(6.3)](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#eq:mf06-n). En la tabla final, $a_n$ pasa de $7{,}3601$ ($n=10$) a $16{,}5091$ ($n=80$) y se pega a $1/i=16{,}6667$; la figura muestra la curva aplanándose.

## La renta anticipada: äₙ = (1 + i) aₙ

Si Emilia deposita al **comienzo** de cada año en vez de al final, cada depósito gana un año más de intereses. La renta anticipada es la vencida con todos los pagos adelantados un período.

**Definición 6.8** (renta anticipada). El **valor actual de la renta unitaria anticipada** (*present value of an annuity-due*) $\ddot a_{\overline n|}$ es la suma de los valores actuales de $n$ pagos de 1 hechos en las fechas $0,1,\dots,n-1$, y el **valor final** $\ddot s_{\overline n|}$ es lo que acumulan los mismos pagos en la fecha $n$ (un período después del último):

$$
\ddot a_{\overline n|}=1+v+\cdots+v^{n-1},\qquad \ddot s_{\overline n|}=(1+i)^{n}+(1+i)^{n-1}+\cdots+(1+i).\tag{6.4}
$$

**Teorema 6.9** (la renta anticipada). Para $i>0$,

$$
\ddot a_{\overline n|}=(1+i)\,a_{\overline n|}=\frac{1-v^{n}}{d},\qquad \ddot s_{\overline n|}=(1+i)\,s_{\overline n|}=\frac{(1+i)^{n}-1}{d},\qquad \ddot a_{\overline n|}=1+a_{\overline{n-1}|}.\tag{6.5}
$$

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-ant).** Cada término de $\ddot a_{\overline n|}$ es el de $a_{\overline n|}$ del mismo lugar multiplicado por $(1+i)$: $1=(1+i)v$, $v=(1+i)v^2$, …, $v^{n-1}=(1+i)v^{n}$. Sumando, $\ddot a_{\overline n|}=(1+i)a_{\overline n|}$, y con el [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas), $(1+i)\dfrac{1-v^n}{i}=\dfrac{1-v^n}{iv}=\dfrac{1-v^n}{d}$, porque $d=iv$ ([cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html)). Igual, $(1+i)^{n-k+1}=(1+i)\,(1+i)^{n-k}$ da $\ddot s_{\overline n|}=(1+i)s_{\overline n|}$. Por último, el primer término de $\ddot a_{\overline n|}$ es $1$ y los $n-1$ restantes, $v+\cdots+v^{n-1}$, son $a_{\overline{n-1}|}$. $\blacksquare$

∎

Estas expresiones tienen la misma forma que las vencidas con $d$ en lugar de $i$ en el denominador: la renta anticipada es la que usa la **tasa de descuento** (*discount rate*), porque cada pago se hace **antes** de que se genere el interés que lo compensa.

**Ejemplo 6.10** (depositar al comienzo del año). Con depósitos de 3 600 dólares al comienzo de cada uno de los 10 años: $\ddot a_{\overline{10}|}=1{,}06\cdot7{,}360087=7{,}801692$ y $\ddot s_{\overline{10}|}=1{,}06\cdot13{,}180795=13{,}971643$. El valor actual es $3600\cdot7{,}801692=28\,086{,}09$ y el valor final, $3600\cdot13{,}971643=50\,297{,}91$. Contra los $47\,450{,}86$ del plan vencido, Emilia gana $2\,847{,}05$ dólares más con los mismos 36 000 de depósitos, solo por depositar un año antes. Para reunir los mismos $47\,450{,}86$ le bastaría depositar $47\,450{,}86/13{,}971643=3\,396{,}23$ al comienzo de cada año.

*Diagrama: **Vencida y anticipada, una al lado de otra.** Dos líneas de tiempo con diez pagos: años 1 a 10 (vencida) y años 0 a 9 (anticipada). Cada pago se adelanta un año, y vale $(1+i)$ veces más en cualquier fecha posterior. Abajo, los valores por unidad: $a=7{,}360087$, $s=13{,}180795$, $\ddot a=7{,}801692$ y $\ddot s=13{,}971643$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-5))

## Rentas diferidas

Emilia podría no empezar a depositar hoy. O el banco podría ofrecerle un plan que empieza a pagarle dentro de unos años. En una renta **diferida** (*deferred annuity*) los $n$ pagos empiezan después de $k$ períodos de espera.

**Definición 6.11** (renta diferida). La **renta diferida** $k$ períodos, de $n$ pagos de 1 al final de los períodos $k+1,k+2,\dots,k+n$, tiene valor actual

$$
{}_{k|}a_{\overline n|}=v^{k+1}+v^{k+2}+\cdots+v^{k+n}.
$$

Se lee «a diferida $k$ de ángulo $n$».

**Teorema 6.12** (valor actual de la renta diferida). ${}_{k|}a_{\overline n|}=v^{k}\,a_{\overline n|}=a_{\overline{k+n}|}-a_{\overline k|}$. Con pagos anticipados, ${}_{k|}\ddot a_{\overline n|}=v^k\ddot a_{\overline n|}=\ddot a_{\overline{k+n}|}-\ddot a_{\overline k|}$.

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-dif).** Sacando $v^k$ de factor común, $v^{k+1}+\cdots+v^{k+n}=v^{k}(v+\cdots+v^{n})=v^k a_{\overline n|}$. Por otro lado, $a_{\overline{k+n}|}=v+\cdots+v^k+v^{k+1}+\cdots+v^{k+n}=a_{\overline k|}+{}_{k|}a_{\overline n|}$, de donde la segunda igualdad. La demostración con $\ddot a$ es la misma, con $1,v,\dots$ en lugar de $v,v^2,\dots$ $\blacksquare$

∎

Se lee de dos maneras: valorar la renta **al llegar** a la fecha $k$, donde es una renta inmediata normal de valor $a_{\overline n|}$, y descontar ese valor $k$ años; o imaginar los $k+n$ pagos y restar los $k$ que no se pagan.

**Ejemplo 6.13** (un plan que empieza dentro de cinco años). Banco Ejemplo ofrece a Emilia un plan que paga 3 600 dólares al año durante 10 años, con el primer pago dentro de 6 años (diferido 5). Su valor actual es ${}_{5|}a_{\overline{10}|}=v^5a_{\overline{10}|}=0{,}747258\cdot7{,}360087=5{,}499885$. Con pagos de 3 600, vale $3600\cdot5{,}499885=19\,799{,}59$ dólares hoy, frente a $26\,496{,}31$ si empezara ya: cinco años de espera le quitan una cuarta parte. También se obtiene como $a_{\overline{15}|}-a_{\overline5|}=9{,}712249-4{,}212364=5{,}499885$.

*Diagrama: **La renta diferida.** Diez pagos que Banco Ejemplo hace a Emilia (flechas hacia arriba) en los años 6 a 15, con cinco años de espera. Abajo, la misma cantidad leída como diferencia: $a_{\overline{15}|}=9{,}712249$ menos $a_{\overline5|}=4{,}212364$ deja ${}_{5|}a_{\overline{10}|}=5{,}499885$, que es $v^5a_{\overline{10}|}$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-7))

## Perpetuidades

¿Cuánto vale una renta que no termina nunca? La suma infinita converge, porque cada pago futuro vale cada vez menos.

**Definición 6.14** (perpetuidad). Una **perpetuidad** (*perpetuity*) es una renta con infinitos pagos de 1. Su valor actual, si la renta es vencida, es $a_{\overline\infty|}=\sum_{k=1}^{\infty}v^{k}$; si es anticipada, $\ddot a_{\overline\infty|}=\sum_{k=0}^{\infty}v^{k}$.

**Teorema 6.15** (valor de las perpetuidades). Para $i>0$, $a_{\overline\infty|}=\dfrac1i$, $\ddot a_{\overline\infty|}=\dfrac1d$ y, diferida $k$ períodos, ${}_{k|}a_{\overline\infty|}=\dfrac{v^{k}}{i}$.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-perp).** Como $0<v<1$, $v^{n}\to0$ cuando $n\to\infty$. Por el [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas), $a_{\overline n|}=(1-v^{n})/i\to1/i$, y por definición ese límite es $a_{\overline\infty|}$ (la serie geométrica de razón $v<1$ converge; [Sucesiones y series, cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)). Igual, $\ddot a_{\overline n|}=(1-v^{n})/d\to1/d$. La diferida es $v^k$ por la perpetuidad inmediata, por el [Teorema 6.12](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-dif). $\blacksquare$

∎

La lectura económica es simple: $a_{\overline\infty|}=1/i$ es el capital que, invertido a la tasa $i$, produce 1 de interés por año sin tocar el capital. Un fondo con $R/i$ dólares paga $R$ cada año para siempre. La renta vencida de $1$ vale $1/i$ y la anticipada $1/d=1/i+1$: la diferencia es el primer pago, que se hace hoy.

**Ejemplo 6.16** (un capital que paga 3 600 para siempre). ¿Qué capital debe depositar Emilia al 6 % para que produzca 3 600 dólares al año, sin fin, con el primer pago dentro de un año? $3600/0{,}06=60\,000$ dólares. Si el primer pago fuera hoy, valdría $60\,000+3\,600=63\,600$. Si empezara dentro de 6 años, $60\,000\,v^{5}=44\,835{,}49$ (la misma cifra que $3600\,{}_{5|}a_{\overline\infty|}$ con diferimiento 5). Una beca anual de 5 000 dólares costaría $5000/0{,}06=83\,333{,}33$.

Una renta temporal larga es casi una perpetuidad. La diferencia entre las dos, $a_{\overline\infty|}-a_{\overline n|}=v^n/i$, es el valor de los pagos que no se harán. Para que la temporal llegue al $99\,\%$ de la perpetuidad hace falta $v^n/i\le0{,}01/i$, es decir, $v^n\le0{,}01$:

$$
n\ge\frac{\ln100}{\ln(1+i)}=79{,}03\quad(i=6\,\%).\tag{6.6}
$$

Con diez pagos, $a_{\overline{10}|}=7{,}3601$ es solo el $44{,}2\,\%$ de $16{,}6667$; con veinte, $11{,}4699$ (el $68{,}8\,\%$); con cuarenta, $15{,}0463$ (el $90{,}3\,\%$).

*Diagrama: **De la renta temporal a la perpetuidad.** La curva de $a_{\overline n|}$ al $6\,\%$, de 0 a 120 pagos, se pega a la asíntota $1/i=16{,}6667$. La anticipada se pega a $1/d=17{,}6667$. Marcas en $n=10$, $20$ y $40$, y en $n=79{,}03$, donde se llega al $99\,\%$ de la perpetuidad.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-6))

> **Laboratorio interactivo: Alarga n y mira cómo aₙ se acerca a la perpetuidad 1/i**
>
> El deslizador de $n$ va de 1 a 200 pagos. La curva azul es $a_{\overline n|}$, la verde discontinua es la anticipada y la naranja es $1/i$. La lectura da $a_{\overline n|}$, el porcentaje de la perpetuidad que ya se alcanzó, el valor de lo que falta ($v^n/i$ multiplicado por $R$) y el $n$ que lleva al $99\,\%$. Con $i=6\,\%$ y $n=10$ sale $7{,}360087$ frente a $16{,}666667$. Baja la tasa al $1\,\%$: la perpetuidad sube a $100$ y hacen falta cientos de pagos para acercarse.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-2

## Relaciones entre los símbolos y su lectura en la línea de tiempo

Los cuatro símbolos $a$, $\ddot a$, $s$ y $\ddot s$ no son cuatro fórmulas distintas. Son **el mismo flujo valorado en cuatro fechas**, y esa es la lectura que no se olvida.

**Teorema 6.17** (el valor de una renta en cualquier fecha). Sea una renta de $n$ pagos de $R$ en las fechas $t_1,t_1+1,\dots,t_1+n-1$, con $t_1$ un entero. Su valor en la fecha $f$ es

$$
V(f)=R\,a_{\overline n|}\,(1+i)^{\,f-(t_1-1)}.\tag{6.7}
$$

En particular, $V$ es $R\,a_{\overline n|}$ un período antes del primer pago ($f=t_1-1$), $R\,\ddot a_{\overline n|}$ en el primer pago ($f=t_1$), $R\,s_{\overline n|}$ en el último ($f=t_1+n-1$) y $R\,\ddot s_{\overline n|}$ un período después del último ($f=t_1+n$).

**Demostración · [Teorema 6.17](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-fecha).** El pago de la fecha $t_1+k-1$ ($k=1,\dots,n$) vale en $f$ lo mismo que en $t_1-1$ multiplicado por $(1+i)^{f-(t_1-1)}$, por el teorema de independencia de la fecha focal del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html): una misma operación en otra fecha se multiplica por una potencia de $1+i$. En $t_1-1$, el pago $k$ está $k$ períodos adelante y vale $Rv^k$; la suma es $Ra_{\overline n|}$. Sustituir $f$ da los cuatro casos: $(1+i)^{0}=1$; $(1+i)^1$ da $\ddot a=(1+i)a$; $(1+i)^{n}$ da $s_{\overline n|}=(1+i)^{n}a_{\overline n|}$; y $(1+i)^{n+1}a_{\overline n|}=(1+i)s_{\overline n|}=\ddot s_{\overline n|}$. $\blacksquare$

∎

Esta es la regla que reemplaza memorizar: **dónde está la fecha de valoración respecto de los pagos**. La anticipada o la diferida no cambian la fórmula, solo mueven los pagos, y el [Teorema 6.17](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-fecha) corre la fecha con ellos. El plan vencido de Emilia, valorado un año antes del primer pago, es $a$; en el primer pago, $\ddot a$; en el último, $s$; un año después, $\ddot s$.

*Diagrama: **El valor de la renta según la fecha de valoración.** Diez pagos de 1 dólar en los años 1 a 10 al 6 %. La curva es una exponencial: cada año que se desplaza la fecha multiplica el valor por $1{,}06$. Los cuatro puntos notables son $a_{\overline{10}|}=7{,}360087$ ($f=0$), $\ddot a_{\overline{10}|}=7{,}801692$ ($f=1$), $s_{\overline{10}|}=13{,}180795$ ($f=10$) y $\ddot s_{\overline{10}|}=13{,}971643$ ($f=11$).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-10))

> **Laboratorio interactivo: Línea de tiempo de pagos: arrastra la fecha de valoración y mira pasar de aₙ a äₙ, a sₙ y a una renta diferida**
>
> La línea de tiempo muestra los pagos de la renta. Arrastra la línea vertical (con el ratón, con el dedo o con el deslizador) y mira cómo cambia el valor de la renta en esa fecha: cada año hacia adelante lo multiplica por $1+i$. Cuando la fecha cae en una de las notables, la lectura nombra el símbolo: $a_{\overline n|}$, $\ddot a_{\overline n|}$, $s_{\overline n|}$ o $\ddot s_{\overline n|}$. Los botones «Ir a…» colocan la fecha donde corresponde. Con los valores iniciales (plan de Emilia: 10 pagos de 3 600, $6\,\%$, vencidos) y $f=0$ sale $26\,496{,}31=3600\cdot7{,}360087$. Cambia a pagos anticipados, o difiere la renta 5 años, y mira el valor en $f=0$: $\,{}_{5|}a_{\overline{10}|}$, $19\,799{,}59$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-1

Del teorema salen, por sustitución, las identidades que se usan para pasar de un símbolo a otro:

**Proposición 6.18** (relaciones entre los símbolos). Para $m,n\ge1$:

(a) $\ddot a_{\overline n|}-a_{\overline n|}=1-v^{n}$ y $\ddot s_{\overline n|}-s_{\overline n|}=(1+i)^{n}-1$.

(b) $\ddot s_{\overline n|}=s_{\overline{n+1}|}-1$ y $\ddot a_{\overline n|}=1+a_{\overline{n-1}|}$.

(c) $a_{\overline{m+n}|}=a_{\overline m|}+v^{m}a_{\overline n|}$ y $s_{\overline{m+n}|}=s_{\overline m|}(1+i)^{n}+s_{\overline n|}$.

(d) $\dfrac1{a_{\overline n|}}=\dfrac1{s_{\overline n|}}+i$ (la [Proposición 6.6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-recip)).

**Demostración · [Proposición 6.18](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-relaciones).** (a) $\ddot a-a=(1+i)a-a=i\,a_{\overline n|}=1-v^{n}$ por [(6.2)](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#eq:mf06-cerradas); igual para $s$ con $i\,s_{\overline n|}=(1+i)^{n}-1$. (b) $\ddot s_{\overline n|}=(1+i)\,s_{\overline n|}=\dfrac{(1+i)^{n+1}-(1+i)}{i}=\dfrac{(1+i)^{n+1}-1}{i}-\dfrac ii=s_{\overline{n+1}|}-1$. La segunda es la última afirmación del [Teorema 6.9](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-ant). (c) Los $m+n$ pagos se separan en los primeros $m$, que valen $a_{\overline m|}$, y los últimos $n$, que son una renta diferida $m$ períodos y valen $v^{m}a_{\overline n|}$ ([Teorema 6.12](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-dif)). Para $s$, los primeros $m$ pagos valen $s_{\overline m|}$ en la fecha $m$ y se acumulan $n$ períodos más; los últimos $n$ valen $s_{\overline n|}$ en la fecha $m+n$. (d) Es la [Proposición 6.6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-recip). $\blacksquare$

∎

**Ejemplo 6.19** (el plan de Emilia en el año 4). ¿Cuánto vale el plan de Emilia (10 depósitos de 3 600 vencidos) a mitad del camino, en el año 4, justo después del cuarto depósito? Por el [Teorema 6.17](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-fecha), $V(4)=3600\,a_{\overline{10}|}\,1{,}06^{4}=26\,496{,}31\cdot1{,}262477=33\,450{,}98$ dólares. Se comprueba con las dos mitades: lo ya depositado, $3600\,s_{\overline4|}=3600\cdot4{,}374616=15\,748{,}62$, y lo que falta por pagar, $3600\,a_{\overline6|}=3600\cdot4{,}917324=17\,702{,}36$, suman $33\,450{,}98$, el mismo valor. Fecha por fecha, la renta es siempre la misma cantidad llevada de un lugar a otro.

*Diagrama: **El mapa de las cuatro rentas.** $a_{\overline n|}$, $\ddot a_{\overline n|}$, $s_{\overline n|}$ y $\ddot s_{\overline n|}$ en las esquinas de un rectángulo con $n=10$ al $6\,\%$. Horizontalmente, multiplicar por $1+i$ pasa de vencida a anticipada; verticalmente, multiplicar por $(1+i)^n$ pasa del valor actual al final. En el centro, $1/a_{\overline n|}=1/s_{\overline n|}+i$: $0{,}135868=0{,}075868+0{,}06$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-8))

*Diagrama: **El plan de Emilia año por año.** Barras apiladas del saldo al final de cada año con depósitos vencidos de 3 600 al 6 %: la parte azul son los depósitos acumulados y la naranja los intereses ganados. Al año 10, $47\,450{,}86$ en total: $36\,000$ de depósitos y $11\,450{,}86$ de intereses. Los intereses crecen más rápido que los depósitos, porque cada año ganan sobre un saldo mayor.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-9))

> **En la práctica.** **Dónde viven las rentas.** Las hojas de cálculo traen las rentas ya programadas: `VA` (valor actual), `VF` (valor final), `PAGO` (la cuota), `NPER` (el plazo) y `TASA` (la tasa), todas con un argumento «tipo» que vale 0 para pagos vencidos y 1 para anticipados, y con la convención de signos del flujo de caja. `numpy_financial` las espeja con `pv`, `fv`, `pmt`, `nper` y `rate`, y el argumento `when="end"` o `"begin"`. El core bancario las usa a diario: la cuota de cada crédito es $A/a_{\overline n|}$ con la tasa y el plazo del contrato, y la cuenta de ahorro programado de un banco calcula el saldo final con $s_{\overline n|}$ o $\ddot s_{\overline n|}$. Los simuladores de crédito de la banca en línea piden monto, tasa y plazo, y devuelven $R=A/a_{\overline n|}$ (el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) arma el cuadro completo). Las perpetuidades aparecen en la valoración de acciones con dividendo constante y en las rentas de fundaciones y becas. En QuantLib, `ql.FixedRateBond` y sus calendarios generan el flujo de una renta con fechas reales (el [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) lo usa); para una renta con fechas arbitrarias, `ql.Leg` y `ql.CashFlows.npv` descuentan cada pago.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Calcula $a_{\overline{5}|}$ y $s_{\overline{5}|}$ al 6 % y comprueba que $s_{\overline5|}=1{,}06^5\,a_{\overline5|}$.

**Pista.** $v^5=0{,}747258$ y $1{,}06^{5}=1{,}338226$.

**Solución.** $a_{\overline5|}=(1-0{,}747258)/0{,}06=4{,}212364$ y $s_{\overline5|}=(1{,}338226-1)/0{,}06=5{,}637093$. Además $1{,}338226\cdot4{,}212364=5{,}637093$.

**Ejercicio 6.2** ★☆☆. Emilia contrata un crédito de 30 000 dólares al 6 % efectivo con 10 cuotas anuales **anticipadas**. Halla la cuota y compárala con la de las cuotas vencidas, $4\,076{,}04$.

**Pista.** $R=A/\ddot a_{\overline{10}|}$ con $\ddot a_{\overline{10}|}=7{,}801692$.

**Solución.** $R=30\,000/7{,}801692=3\,845{,}32$ dólares, igual a $4\,076{,}04/1{,}06$: pagar un año antes cada cuota permite que sea $1{,}06$ veces menor.

**Ejercicio 6.3** ★★☆. Demuestra que $a_{\overline{m+n}|}=a_{\overline m|}+v^{m}a_{\overline n|}$ usando las fórmulas cerradas, sin recurrir a la lectura de los pagos.

**Pista.** Calcula $a_{\overline m|}+v^m\dfrac{1-v^n}{i}$ con denominador común $i$.

**Solución.** $a_{\overline m|}+v^{m}a_{\overline n|}=\dfrac{1-v^{m}}i+\dfrac{v^{m}-v^{m+n}}i=\dfrac{1-v^{m+n}}i=a_{\overline{m+n}|}$.

**Ejercicio 6.4** ★★☆. Emilia paga un crédito de 30 000 dólares con cuotas de 3 600 al final de cada año, al 6 %. ¿Cuántas cuotas completas y cuánto vale el último pago, menor, que se hace un año después de la última completa?

**Pista.** Con [(6.3)](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#eq:mf06-n), $n=11{,}8957$: caben 11 cuotas completas. Valora esas 11 cuotas en el año 0, réstalas de 30 000 y lleva lo que falta al año 12, un año después de la última cuota completa: ese es el último pago.

**Solución.** $3600\,a_{\overline{11}|}=3600\cdot7{,}886875=28\,392{,}75$. Falta $30\,000-28\,392{,}75=1\,607{,}25$ (valor del año 0), que en el año 12 vale $1\,607{,}25\cdot1{,}06^{12}=3\,234{,}11$. El último pago es 3 234,11, menor que 3 600, como indica $n=11{,}9<12$.

**Ejercicio 6.5** ★★☆. ¿Cuánto vale hoy un plan que paga 3 600 dólares al **comienzo** de cada año durante 10 años, con el primer pago dentro de 5 años? Exprésalo con $\ddot a$ y calcula.

**Pista.** Es una renta anticipada diferida 5: ${}_{5|}\ddot a_{\overline{10}|}=v^{5}\ddot a_{\overline{10}|}$.

**Solución.** $v^{5}\ddot a_{\overline{10}|}=0{,}747258\cdot7{,}801692=5{,}829878$ y el valor es $3600\cdot5{,}829878=20\,987{,}56$ dólares. Es $1{,}06$ veces el del plan vencido con el mismo diferimiento, $19\,799{,}59$.

**Ejercicio 6.6** ★★☆. ¿Qué capital produce una renta perpetua de 5 000 dólares al año al 6 % con el primer pago dentro de 3 años?

**Pista.** Es una perpetuidad vencida diferida 2: ${}_{2|}a_{\overline\infty|}=v^{2}/i$.

**Solución.** $5000\,v^{2}/i=5000\cdot0{,}889996/0{,}06=74\,166{,}37$ dólares. Se llega igual como $83\,333{,}33\cdot v^{2}$.

**Ejercicio 6.7** ★★★. Demuestra que $\ddot a_{\overline n|}-a_{\overline n|}=1-v^{n}$ y que, por tanto, $\ddot a_{\overline\infty|}-a_{\overline\infty|}=1$.

**Pista.** $\ddot a=(1+i)a$, así que la diferencia es $i\,a_{\overline n|}$.

**Solución.** $\ddot a_{\overline n|}-a_{\overline n|}=(1+i)a_{\overline n|}-a_{\overline n|}=i\,a_{\overline n|}=1-v^{n}$. Cuando $n\to\infty$, $1-v^{n}\to1$. Con los números: $1/d-1/i=17{,}6667-16{,}6667=1$, la identidad $1/d-1/i=1$ del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html).

**Ejercicio 6.8** ★★★. Demuestra que $s_{\overline{m+n}|}=s_{\overline m|}(1+i)^{n}+s_{\overline n|}$ y úsalo para calcular $s_{\overline{12}|}$ al 6 % a partir de $s_{\overline7|}$ y $s_{\overline5|}$.

**Pista.** Parte de $s_{\overline{m+n}|}=\dfrac{(1+i)^{m+n}-1}{i}$ y suma y resta $(1+i)^{n}$ en el numerador.

**Solución.** $\dfrac{(1+i)^{m+n}-1}{i}=\dfrac{(1+i)^{n}\bigl((1+i)^{m}-1\bigr)+\bigl((1+i)^{n}-1\bigr)}{i}=(1+i)^{n}s_{\overline m|}+s_{\overline n|}$. Con $s_{\overline7|}=8{,}393838$, $s_{\overline5|}=5{,}637093$ y $1{,}06^{5}=1{,}338226$: $8{,}393838\cdot1{,}338226+5{,}637093=11{,}2329+5{,}6371=16{,}8699$, que es $s_{\overline{12}|}=16{,}869941$.

**Ejercicio 6.9** ★★★. Demuestra que $a_{\overline n|}$ es estrictamente creciente en $n$, que $a_{\overline n|}<1/i$ y que $a_{\overline n|}<n$. Con $i=6\,\%$, ¿cuál de las dos cotas, $n$ o $1/i$, es la mejor para $n=10$ y para $n=40$?

**Pista.** $a_{\overline{n+1}|}-a_{\overline n|}=v^{n+1}>0$; y cada uno de los $n$ términos $v^{k}$ es menor que 1.

**Solución.** La diferencia $v^{n+1}$ es positiva, así que crece. Acotada: $a_{\overline n|}=(1-v^{n})/i<1/i$. Y $a_{\overline n|}=v+\cdots+v^{n}<n$ porque cada término es menor que 1. Con $n=10$: $7{,}3601<10$ y $7{,}3601<16{,}6667$, la mejor es $n$ (aunque ninguna es ajustada). Con $n=40$: $15{,}0463<16{,}6667<40$, la mejor es $1/i$.

**Ejercicio 6.10** ★☆☆. Una cuenta de ahorro programado paga 6 % efectivo. ¿Cuánto debe depositar Emilia al final de cada año durante 10 años para reunir 47 450,86 dólares? ¿Y cuánto si deposita al comienzo?

**Pista.** Divide entre $s_{\overline{10}|}$ o entre $\ddot s_{\overline{10}|}$.

**Solución.** Vencida: $47\,450{,}86/13{,}180795=3\,600{,}00$. Anticipada: $47\,450{,}86/13{,}971643=3\,396{,}23$.

## Con la IA

### Prompt para la IA: ¿Qué símbolo uso?

```
Dame ocho situaciones financieras cortas (un préstamo, un plan de ahorro, un alquiler pagado por adelantado, una beca perpetua, un seguro que paga después de cinco años) sin decirme el símbolo. Para cada una yo diré si es vencida o anticipada, inmediata o diferida, temporal o perpetua, y qué símbolo ($a$, $\ddot a$, $s$, $\ddot s$, ${}_{k|}a$, $a_{\overline\infty|}$) y qué fecha de valoración le corresponde. Corrígeme dibujando la línea de tiempo con pagos y fecha.
```

### Prompt para la IA: Revisa mi demostración de la fórmula cerrada

```
Te voy a pasar mi demostración de que $a_{\overline n|}=(1-v^n)/i$. Revisa que el desplazamiento de términos al multiplicar por $1+i$ quede bien escrito, que los términos que se cancelan sean los correctos y que no confunda $a_{\overline n|}$ con $s_{\overline n|}$. Señala el primer paso débil sin darme la demostración.
```

## La idea clave

Una renta es una serie geométrica de valores actuales: con $v=1/(1+i)$, $a_{\overline n|}=(1-v^{n})/i$, y de ahí salen todas las demás. La anticipada es $(1+i)$ veces la vencida y usa $d$ en el denominador; la diferida es $v^k$ por la inmediata, o la diferencia $a_{\overline{k+n}|}-a_{\overline k|}$; la perpetuidad vale $1/i$. Los cuatro símbolos $a$, $\ddot a$, $s$ y $\ddot s$ son el mismo flujo valorado en cuatro fechas distintas, y por eso se resuelven con una línea de tiempo y no de memoria. **Una renta es una serie geométrica de valores actuales, y casi todas sus fórmulas salen de sumarla.**

## Pruébate

### Pruébate

- **¿Qué es una renta vencida y qué una anticipada?**
  Respuesta: Vencida: el pago se hace al final de cada período; anticipada: al comienzo.
- **¿Cuánto vale $a_{\overline{10}|}$ al 6 % y cuánto vale hoy el plan de Emilia de 3 600 al año?**
  Respuesta: $a_{\overline{10}|}=7{,}360087$; el plan vale $3600\cdot7{,}360087=26\,496{,}31$ dólares.
- **¿Cómo se relacionan $\ddot a_{\overline n|}$ y $a_{\overline n|}$?**
  Respuesta: $\ddot a_{\overline n|}=(1+i)\,a_{\overline n|}$: cada pago se adelanta un período.
- **¿Qué vale ${}_{k|}a_{\overline n|}$ y de qué dos maneras se obtiene?**
  Respuesta: $v^{k}a_{\overline n|}=a_{\overline{k+n}|}-a_{\overline k|}$.
- **¿Cuánto vale una perpetuidad vencida de 1 y por qué converge?**
  Respuesta: $1/i$; porque $v^{n}\to0$, la serie geométrica de razón $v<1$ converge.
- **¿Qué relación hay entre $1/a_{\overline n|}$ y $1/s_{\overline n|}$?**
  Respuesta: $1/a_{\overline n|}=1/s_{\overline n|}+i$.
- **¿Qué fecha de valoración da $s_{\overline n|}$ y cuál $\ddot s_{\overline n|}$?**
  Respuesta: $s_{\overline n|}$, la del último pago; $\ddot s_{\overline n|}$, un período después del último.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una anualidad en el lenguaje de los seguros de vida y cómo cambia $a_{\overline n|}$ cuando el pago depende de que la persona esté viva?
   Pista: busca «life annuity actuarial present value».
2. ¿Por qué la valoración de una acción con dividendo constante usa la fórmula de la perpetuidad?
   Pista: busca «dividend discount model Gordon growth perpetuity».
3. ¿En qué se parecen y en qué se diferencian `TASA` y `TIR` en una hoja de cálculo cuando los pagos son iguales?
   Pista: busca «Excel RATE vs IRR difference equal payments».
4. ¿Por qué la ecuación $a_{\overline n|}=A/R$ no tiene una fórmula cerrada para $i$ y qué método usa `numpy_financial.rate` para resolverla?
   Pista: busca «numpy_financial.rate Newton iterations convergence».
5. ¿Qué es una renta con pagos al final de cada mes y tasa anual, y cómo se convierte la tasa?
   Pista: busca «monthly payments annual nominal rate effective monthly».

## Para saber más

### Para saber más

- [Annuity](https://en.wikipedia.org/wiki/Annuity) · rentas vencidas y anticipadas, fórmulas y variantes, en inglés
- [Perpetuity](https://en.wikipedia.org/wiki/Perpetuity) · la perpetuidad y su valor actual, en inglés
- [Geometric series](https://en.wikipedia.org/wiki/Geometric_series) · la suma geométrica que sostiene todas las fórmulas, en inglés
- [numpy-financial: pv](https://numpy.org/numpy-financial/latest/_api_stubs/numpy_financial.pv.html) · el valor actual en Python y su convención de signos, en inglés
- [numpy-financial: fv](https://numpy.org/numpy-financial/latest/_api_stubs/numpy_financial.fv.html) · el valor final en Python, en inglés
- [Present value](https://en.wikipedia.org/wiki/Present_value) · el valor presente de un flujo y de una renta, en inglés

---

# Rentas fraccionadas y rentas continuas

*El banco no cobra una vez al año: cobra cada mes, y la tasa viene en años. ¿Cuánto vale un plan de ahorro de 300 dólares mensuales si el banco promete «6 %»? Depende de qué significa ese 6 %, y esa diferencia es de cientos de dólares. Este capítulo extiende las rentas del capítulo 6 a pagos que llegan $m$ veces al año: define $a^{(m)}_{\overline{n}|}$ y $\ddot a^{(m)}_{\overline{n}|}$, demuestra que son $a_{\overline{n}|}$ multiplicada por una razón de tasas, resuelve el caso en que pagos y capitalización tienen distinta frecuencia y lleva $m$ al infinito: un flujo que corre sin interrupción es una integral, $\bar a_{\overline{n}|}=\int_0^n v^t\,dt$, y vale $(i/\delta)\,a_{\overline{n}|}$.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html) cada pago llegaba una vez por período de la tasa: una cuota al año con una tasa anual. La vida real no es así. Las cuotas del banco, el alquiler, la cuota de un seguro y el sueldo son mensuales; las tasas se publican en años. Este capítulo resuelve ese desajuste, y después empuja la idea hasta el límite en que los pagos son tan frecuentes que forman un flujo continuo, que se calcula con una integral del [curso de Cálculo](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html) en lugar de una suma.

## Pagos m veces al año con tasa anual efectiva o nominal

> **Imagínalo así.** Pagar un alquiler de 1 200 dólares al año o de 100 dólares al mes no es lo mismo para quien cobra: con la cuota mensual, el dueño recibe y reinvierte la plata varios meses antes. La suma de lo pagado es igual; el valor del dinero en el tiempo, no. Una **renta fraccionada** hace esa diferencia visible: el mismo total anual, repartido en más pagos, vale más.

Una **renta fraccionada** (*annuity payable $m$ thly*, *fractional annuity*) es una renta cuyos pagos llegan $m$ veces por año con $m>1$: $m=2$ semestral, $m=4$ trimestral, $m=12$ mensual. El período de pago dura $1/m$ de año, y la pregunta es cuál es la tasa que corresponde a ese período.

**Observación 7.1** (Las finanzas de Emilia). **Emilia Tobar**, la diseñadora independiente que recorre el curso, tiene en **Banco Ejemplo** un plan de ahorro para la universidad de su hija Lara: $3\,600$ dólares al año durante 10 años, con una tasa de referencia del 6 % efectivo anual. En el [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html) los depositaba de una vez, al final de cada año, y acumulaba $47\,450{,}86$. Ahora Banco Ejemplo le permite depositar $300$ dólares cada mes: el total anual es el mismo, $12\times300=3\,600$, pero ¿cuánto acumula en 10 años? Y si el contrato dice «6 % nominal convertible mensualmente», ¿es la misma tasa?

La respuesta depende de qué dice el banco con su «6 %». El [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) distingue la tasa **efectiva** (*effective rate*), la que rinde un año completo, de la **nominal convertible** $m$ veces (*nominal rate convertible $m$ times a year*), que se divide en $m$ partes iguales. Recordemos solo lo que se usa aquí: una tasa efectiva anual $i$ equivale a la tasa por período $j=(1+i)^{1/m}-1$, y una nominal $i^{(m)}$ da $j=i^{(m)}/m$ por período, con $(1+i^{(m)}/m)^m=1+i$.

*Diagrama: **El mismo plan, anual y mensual.** Arriba, los diez depósitos anuales de 3 600 dólares de [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html); abajo, los 120 depósitos mensuales de 300. Los dos suman 36 000 dólares, pero el mensual deposita cada pedazo de año antes: el recuadro naranja amplía el primer año, con 12 depósitos que juntan los mismos 3 600.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-1))

**Ejemplo 7.2** (el plan mensual de Emilia). Con $6\,\%$ efectivo, la tasa mensual es $j=1{,}06^{1/12}-1=0{,}486755\,\%$. Los 120 depósitos de 300 son una renta de 120 pagos a esa tasa, y su valor final es

$$
300\cdot s_{\overline{120}|j}=300\cdot\frac{(1+j)^{120}-1}{j}=48\,742{,}03\ \text{dólares}.\tag{7.1}
$$

Es $1\,291{,}17$ más que con depósitos anuales ($47\,450{,}86$), y lo único que cambió fue la frecuencia. Si el banco hubiera dicho «6 % nominal convertible mensualmente», la tasa mensual sería $0{,}06/12=0{,}5\,\%$ y la acumulación, $300\cdot s_{\overline{120}|0{,}005}=49\,163{,}80$: otros $421{,}77$. La tasa efectiva de esa oferta no es 6 %, sino $1{,}005^{12}-1=6{,}1678\,\%$.

*Diagrama: **Dos lecturas de «6 %».** El banco dice 6 % y hay que preguntar si es efectivo o nominal. Por la izquierda: tasa efectiva, tasa mensual $0{,}486755\,\%$ y $48\,742{,}03$. Por la derecha: nominal mensual, tasa mensual $0{,}5\,\%$ y $49\,163{,}80$. La diferencia, $421{,}77$ dólares en 10 años, sale solo de leer una palabra del contrato.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-2))

*Diagrama: **Cómo se acumula el plan.** A la izquierda, el saldo de los 10 años bajo las tres reglas (depósito anual, mensual con 6 % efectivo y mensual con 6 % nominal): casi no se distinguen. A la derecha, la ampliación de los años 8 a 10: la curva de arriba es la nominal, la del medio la efectiva y la discontinua el depósito anual.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-3))

> **Laboratorio interactivo: Pagos mensuales con tasa efectiva o nominal: cambia la convención y mira la cuota mensual y la tasa mensual equivalente**
>
> Elige si el banco dice «6 % efectivo anual» o «6 % nominal convertible mensualmente», y mueve la tasa, la cuota, los años y la meta. La gráfica muestra el saldo mes a mes bajo las dos convenciones, junto con el plan de depositar los 12 meses juntos al final del año; la línea naranja es la fecha de valoración (arrástrala con el ratón o el dedo, o usa el deslizador). La lectura da la tasa mensual de cada convención, lo acumulado, la diferencia y la cuota mensual que se necesita para llegar a la meta.
>
> Arrastra la línea naranja para valorar el plan en otra fecha. La recta punteada es la meta: la curva que la cruza antes llega antes.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-lab-2

> **En la práctica.** **«Tasa nominal» y «tasa efectiva anual» en el simulador del banco.** Los simuladores de crédito y de ahorro de la banca en línea convierten la tasa que se publica en la tasa por período de pago con las dos fórmulas de arriba; muchas normativas de protección al consumidor financiero obligan a publicar la tasa efectiva anual junto a la nominal justamente porque «6 %» puede significar dos cosas. Una hoja de cálculo hace la cuenta con `VF(tasa; nper; pago)`, donde `tasa` es la tasa **mensual** y `nper` es 120; en Python, `numpy_financial.fv(j, 120, -300, 0)` hace lo mismo. Las dos usan la **convención de signos de flujo de caja**: lo que se paga es negativo y lo que se recibe es positivo, por eso el pago se escribe $-300$ y el resultado sale positivo.

## Los símbolos a⁽ᵐ⁾ y ä⁽ᵐ⁾ y su relación con aₙ

Es cómodo medir las rentas fraccionadas en una unidad común: una renta cuyo **total anual** es 1, repartido en $m$ pagos iguales de $1/m$. Así se comparan con $a_{\overline{n}|}$, que paga 1 al año.

**Definición 7.3** (renta fraccionada unitaria). Con $n$ años y $m$ pagos por año, $a^{(m)}_{\overline{n}|}$ es el valor actual de $mn$ pagos de $1/m$ hechos al final de cada $m$-ésimo de año, y $\ddot a^{(m)}_{\overline{n}|}$ el de los mismos pagos al comienzo de cada $m$-ésimo de año. Sus valores finales son $s^{(m)}_{\overline{n}|}$ y $\ddot s^{(m)}_{\overline{n}|}$. Así, la renta de Emilia de 300 al mes es $3\,600\cdot s^{(12)}_{\overline{10}|}$.

El símbolo $m$ arriba entre paréntesis es el mismo de $i^{(m)}$ y $d^{(m)}$ del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html): la fórmula de la renta lleva la tasa nominal que corresponde.

**Teorema 7.4** (fórmulas de la renta fraccionada). Si $i^{(m)}$ y $d^{(m)}$ son las tasas nominales de interés y de descuento convertibles $m$ veces al año equivalentes a $i$, entonces

$$
a^{(m)}_{\overline{n}|}=\frac{1-v^n}{i^{(m)}},\qquad \ddot a^{(m)}_{\overline{n}|}=\frac{1-v^n}{d^{(m)}},\tag{7.2}
$$

$$
s^{(m)}_{\overline{n}|}=\frac{(1+i)^n-1}{i^{(m)}},\qquad \ddot s^{(m)}_{\overline{n}|}=\frac{(1+i)^n-1}{d^{(m)}}.
$$

**Demostración · [Teorema 7.4](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-teo-am).** Sea $j=i^{(m)}/m$ la tasa por $m$-ésimo de año, que cumple $(1+j)^m=1+i$, de modo que $(1+j)^{-mn}=v^n$. Los $mn$ pagos de $1/m$ al final de cada período forman una renta unitaria constante de $mn$ períodos a la tasa $j$, multiplicada por $1/m$:

$$
a^{(m)}_{\overline{n}|}=\frac1m\,a_{\overline{mn}|j}=\frac1m\cdot\frac{1-(1+j)^{-mn}}{j}=\frac{1-v^n}{m\,j}=\frac{1-v^n}{i^{(m)}}.
$$

Para la anticipada, la tasa de descuento por período es $d_j=j/(1+j)$, y $d^{(m)}=m\,d_j$ cumple $(1-d^{(m)}/m)^m=v$; la renta anticipada vale $\frac1m\ddot a_{\overline{mn}|j}=\frac1m\cdot\frac{1-(1+j)^{-mn}}{d_j}=\frac{1-v^n}{d^{(m)}}$. Los valores finales salen de multiplicar por $(1+i)^n$: $s^{(m)}_{\overline{n}|}=(1+i)^n a^{(m)}_{\overline{n}|}$ y $(1+i)^n(1-v^n)=(1+i)^n-1$. $\blacksquare$

∎

*Diagrama: **De dónde sale la fórmula.** Una renta de $m$ pagos de $1/m$ al año es una renta ordinaria de $mn$ pagos a la tasa $j=i^{(m)}/m$, dividida entre $m$. Como $(1+j)^{-mn}=v^n$, queda $(1-v^n)/i^{(m)}$. Como $1-v^n=i\,a_{\overline{n}|}$, aparece la razón $i/i^{(m)}$; la rama de la derecha hace lo mismo con la anticipada y $d^{(m)}$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-4))

De esa fórmula sale la relación con $a_{\overline{n}|}$, que es lo que más se usa: no hace falta una tabla nueva, solo multiplicar por una razón de tasas.

**Corolario 7.5** (relación con la renta anual)

$$
a^{(m)}_{\overline{n}|}=\frac{i}{i^{(m)}}\,a_{\overline{n}|},\qquad \ddot a^{(m)}_{\overline{n}|}=\frac{i}{d^{(m)}}\,a_{\overline{n}|}=(1+i)^{1/m}\,a^{(m)}_{\overline{n}|},\qquad s^{(m)}_{\overline{n}|}=\frac{i}{i^{(m)}}\,s_{\overline{n}|}.\tag{7.3}
$$

**Demostración · [Corolario 7.5](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-cor-razon).** Como $a_{\overline{n}|}=(1-v^n)/i$, se tiene $1-v^n=i\,a_{\overline{n}|}$, y al dividir entre $i^{(m)}$ o $d^{(m)}$ sale la razón. Para el factor $(1+i)^{1/m}$: $\ddot a^{(m)}_{\overline{n}|}/a^{(m)}_{\overline{n}|}=i^{(m)}/d^{(m)}$, y como $d^{(m)}=m(1-v^{1/m})$ e $i^{(m)}=m((1+i)^{1/m}-1)$, el cociente es $\dfrac{(1+i)^{1/m}-1}{1-(1+i)^{-1/m}}=(1+i)^{1/m}$. La tercera igualdad es $s^{(m)}=(1+i)^na^{(m)}$ con $s_{\overline{n}|}=(1+i)^na_{\overline{n}|}$. $\blacksquare$

∎

Dicho en palabras: pagar anticipado en $m$-ésimos cuesta un $m$-ésimo de año de interés más que pagar vencido. Con los datos de Emilia ($i=6\,\%$, $n=10$, $m=12$):

**Ejemplo 7.6** (a⁽¹²⁾ con los datos de Emilia). Con $i^{(12)}=0{,}058411$ y $d^{(12)}=0{,}058128$ (valores de la tabla del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html)),

$$
a^{(12)}_{\overline{10}|}=\frac{0{,}441605}{0{,}058411}\approx7{,}560360\approx\frac{0{,}06}{0{,}058411}\cdot7{,}360087,
$$

y $i/i^{(12)}=1{,}027211$. El valor actual de los depósitos de 300 al mes es $3\,600\cdot7{,}560360=27\,217{,}30$ dólares, frente a $26\,496{,}31$ de los depósitos anuales, y el valor final es $3\,600\cdot s^{(12)}_{\overline{10}|}=3\,600\cdot1{,}027211\cdot13{,}180795\approx48\,742{,}03$: la misma cifra de la [Ejemplo 7.2](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-ej-plan), por otro camino. Si los 300 se depositaran al inicio de cada mes, la renta sería anticipada: $\ddot a^{(12)}_{\overline{10}|}=7{,}597161$ y el valor final, $48\,979{,}29$.

**Observación 7.7** (una regla de bolsillo). Para $i$ pequeña, $i^{(m)}=i-\frac{m-1}{2m}i^2+\cdots$, de modo que $i/i^{(m)}\approx1+\frac{m-1}{2m}\,i$. Con $m=12$ e $i=0{,}06$ da $1+\frac{11}{24}\cdot0{,}06=1{,}0275$, contra $1{,}027211$ exacto. En palabras: pagar en $m$ partes durante el año es casi como pagar todo a mitad de año, cuando el factor sería $\approx1+i/2$.

Dos consecuencias inmediatas. Primero, la perpetuidad fraccionada: haciendo $n\to\infty$, $v^n\to0$ y $a^{(m)}_{\overline{\infty}|}=1/i^{(m)}$ y $\ddot a^{(m)}_{\overline{\infty}|}=1/d^{(m)}$. Segundo, la diferencia entre la renta anticipada y la vencida es constante y simple: como $\dfrac1{d^{(m)}}-\dfrac1{i^{(m)}}=\dfrac1m$ (de la identidad $i^{(m)}-d^{(m)}=i^{(m)}d^{(m)}/m$ del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html)), resulta $\ddot a^{(m)}_{\overline{n}|}-a^{(m)}_{\overline{n}|}=(1-v^n)/m$; con los datos de arriba, $0{,}441605/12=0{,}036800$, que es $7{,}597161-7{,}560360$.

*Diagrama: **Cinco rentas, el mismo total anual.** El valor actual de una renta de 1 al año durante 10 años al 6 % efectivo, de menor a mayor: anual vencida ($7{,}360087$), mensual vencida ($7{,}560360$), continua ($7{,}578745$, que se define más abajo), mensual anticipada ($7{,}597161$) y anual anticipada ($7{,}801692$). El eje empieza en 7,2 para que se vean las diferencias.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-5))

## Pagos y capitalización de distinta frecuencia

Hasta ahora el pago y la capitalización iban a la par: pagos mensuales con tasa mensual. Pero un contrato puede decir «pagos trimestrales con una tasa nominal del 6 % convertible mensualmente»: el pago llega $p$ veces al año y los intereses se capitalizan $m$ veces, con $p\ne m$. La regla es siempre la misma: **reducir todo a una tasa por período de pago** y usar la renta constante de $np$ pagos.

**Teorema 7.8** (tasa por período de pago). Sea $J$ una tasa nominal anual convertible $m$ veces al año, y los pagos se hacen $p$ veces al año. La tasa efectiva por período de pago es

$$
j=\Bigl(1+\frac Jm\Bigr)^{m/p}-1,\tag{7.4}
$$

y la renta de $np$ pagos de $R$ vale $R\,a_{\overline{np}|j}$ (o $R\,s_{\overline{np}|j}$ al final). Si se da la tasa efectiva anual $i$, entonces $j=(1+i)^{1/p}-1$.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-teo-frec).** En un año los intereses se capitalizan $m$ veces, y un dólar crece hasta $(1+J/m)^m=1+i$. Un período de pago dura $1/p$ de año; en ese tiempo ocurren $m/p$ capitalizaciones (un número no necesariamente entero: la fórmula de interés compuesto vale para exponentes reales), así que el factor de crecimiento entre dos pagos consecutivos es $(1+J/m)^{m/p}$. Esa es $1+j$. Con la tasa efectiva, $(1+j)^p=1+i$. Una vez conocida $j$, los $np$ pagos forman una renta constante cuyos valores salen del [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html). $\blacksquare$

∎

Es la misma idea de las **tasas equivalentes** (*equivalent rates*) del [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html): dos tasas son equivalentes si en el mismo tiempo producen el mismo crecimiento. Lo nuevo es aplicarla a cada período de pago.

**Ejemplo 7.9** (tres combinaciones de frecuencias). Con el plan de 3 600 dólares al año durante 10 años, un nominal del 6 % convertible mensualmente ($m=12$, $J/m=0{,}005$):

- **Pagos mensuales** ($p=12$): $j=0{,}5\,\%$ y el valor final es $300\cdot s_{\overline{120}|0{,}005}=49\,163{,}80$.
- **Pagos trimestrales** de $900$ ($p=4$): $j=1{,}005^3-1=1{,}5075\,\%$, con 40 pagos: $900\cdot s_{\overline{40}|0{,}015075}=48\,918{,}80$. Menos que el mensual, porque cada depósito llega más tarde.
- **Pagos anuales** de $3\,600$ ($p=1$): $j=1{,}005^{12}-1=6{,}1678\,\%$ y $3\,600\cdot s_{\overline{10}|0{,}061678}=47\,826{,}41$.

Y con pagos semestrales y una tasa nominal del 8 % convertible trimestralmente ($m=4$, $p=2$), la tasa por semestre es $1{,}02^2-1=4{,}04\,\%$ (figura siguiente).

*Diagrama: **Dos capitalizaciones por cada pago.** Línea de tiempo de 2 años con $i^{(4)}=8\,\%$: cada trimestre se capitaliza 2 % (marcas naranja, sobre el eje) y los pagos de Emilia son semestrales (flechas azules, bajo el eje). Entre dos pagos hay $m/p=2$ capitalizaciones, así que el factor es $1{,}02\cdot1{,}02=1{,}0404$ y la tasa por semestre, $4{,}04\,\%$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-7))

Cuando $m/p$ no es entero, por ejemplo pagos cada 2 meses con capitalización trimestral, el exponente es fraccionario y la fórmula sigue valiendo, siempre que la capitalización sea compuesta. Algunos bancos usan interés simple entre capitalizaciones; en ese caso la regla ya no es la de este capítulo y hay que leer el contrato.

*Diagrama: **Qué tasa uso.** Según la tasa que da el contrato (efectiva anual, nominal convertible o **fuerza de interés**, *force of interest*, la tasa continua $\delta$), se calcula siempre un solo número, la tasa $j$ por período de pago, y con él se aplican las fórmulas de la renta constante. El último paso, con $p$ creciendo sin límite, lleva a la renta continua.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-8))

> **Laboratorio interactivo: Frecuencias distintas: elige la frecuencia de pago y la de capitalización y mira la tasa equivalente que las concilia en la línea de tiempo**
>
> Con la tasa anual $J$, elige cuántos pagos hay por año ($p$) y cuántas capitalizaciones ($m$). La línea de tiempo muestra los pagos de Emilia como líneas azules bajo el eje y las capitalizaciones como marcas naranja sobre él; la línea verde es la fecha de valoración (arrástrala o usa el deslizador). La lectura da la tasa por período de pago $j=(1+J/m)^{m/p}-1$, la tasa efectiva anual, el acumulado y el valor actual. El valor inicial ($p=12$, $m=1$, $J=6\,\%$) es el plan de Emilia con 6 % efectivo.
>
> J es la tasa nominal anual con m capitalizaciones; con m = 1 es una tasa efectiva anual. La línea de tiempo muestra los primeros 3 años (o menos si n es menor).
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-lab-3

## La renta continua āₙ como integral

> **Imagínalo así.** Una llave que gotea una vez por segundo y una llave que corre sin parar llenan el balde casi igual: la segunda es el límite de la primera cuando las gotas se hacen más y más chicas y más y más seguidas. Una **renta continua** (*continuously payable annuity*) es el límite de una renta fraccionada cuando $m\to\infty$: el dinero no llega en pagos sino en un flujo, como los ingresos de un negocio que vende a toda hora.

Supón que se paga a una **tasa de flujo** (*rate of flow*) de 1 dólar por año, de modo que en el instante $t$ el pago diferencial es $dt$. Cada pedacito $dt$ vale hoy $v^t\,dt$, y la suma de todos es una integral.

**Definición 7.10** (renta continua). El valor actual de una renta continua de tasa de flujo 1 por año durante $n$ años es

$$
\bar a_{\overline{n}|}=\int_0^n v^t\,dt,\tag{7.5}
$$

y su valor final, $\bar s_{\overline{n}|}=\int_0^n(1+i)^{n-t}\,dt=(1+i)^n\bar a_{\overline{n}|}$.

**Proposición 7.11** (fórmula de la renta continua). Sea $\delta=\ln(1+i)$ la fuerza de interés del [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html). Entonces

$$
\bar a_{\overline{n}|}=\frac{1-v^n}{\delta},\qquad \bar s_{\overline{n}|}=\frac{(1+i)^n-1}{\delta},\qquad \bar a_{\overline{\infty}|}=\frac1\delta.\tag{7.6}
$$

**Demostración · [Proposición 7.11](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-prop-abar).** Como $v^t=e^{-\delta t}$, el teorema fundamental del cálculo ([Cálculo, cap. 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html)) da $\int_0^ne^{-\delta t}\,dt=\bigl[-e^{-\delta t}/\delta\bigr]_0^n=(1-e^{-\delta n})/\delta=(1-v^n)/\delta$. El valor final es $(1+i)^n$ veces eso, $((1+i)^n-1)/\delta$. Para $n\to\infty$, $v^n\to0$ (integral impropia, [Cálculo, cap. 12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html)) y queda $1/\delta$. $\blacksquare$

∎

Es la fórmula de $a_{\overline{n}|}$ con $\delta$ en el lugar de $i$. El teorema siguiente justifica la palabra «límite» y ordena todas las rentas de este capítulo.

**Lema 7.12** (i⁽ᵐ⁾ y d⁽ᵐ⁾ tienden a δ). $\displaystyle\lim_{m\to\infty}i^{(m)}=\lim_{m\to\infty}d^{(m)}=\delta$.

**Demostración · [Lema 7.12](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-lema-lim).** Es la proposición de la tasa continua del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html), que demuestra los dos límites con la derivada de la exponencial en 0. $\blacksquare$

∎

**Teorema 7.13** (la renta continua es el límite). Para $i>0$ y $m>1$:

$$
a_{\overline{n}|}<a^{(m)}_{\overline{n}|}<\bar a_{\overline{n}|}<\ddot a^{(m)}_{\overline{n}|}<\ddot a_{\overline{n}|},\qquad \lim_{m\to\infty}a^{(m)}_{\overline{n}|}=\lim_{m\to\infty}\ddot a^{(m)}_{\overline{n}|}=\bar a_{\overline{n}|}.\tag{7.7}
$$

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-teo-orden).** La cadena $i>i^{(m)}>\delta>d^{(m)}>d$ del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html) y la positividad de $1-v^n$ dan, al invertir y multiplicar por $1-v^n$: $\dfrac{1-v^n}{i}<\dfrac{1-v^n}{i^{(m)}}<\dfrac{1-v^n}{\delta}<\dfrac{1-v^n}{d^{(m)}}<\dfrac{1-v^n}{d}$, que es la cadena de las cinco rentas por las [(7.2)](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#eq:mf07-am), [(7.6)](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#eq:mf07-abar) y las fórmulas de $a_{\overline{n}|}$ y $\ddot a_{\overline{n}|}$. Los límites salen del [Lema 7.12](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-lema-lim): $a^{(m)}_{\overline{n}|}=(1-v^n)/i^{(m)}\to(1-v^n)/\delta=\bar a_{\overline{n}|}$, e igual la anticipada. $\blacksquare$

∎

Hay otra lectura, geométrica. Como $v^t$ decrece, $a^{(m)}_{\overline{n}|}=\sum_{k=1}^{mn}\frac1m v^{k/m}$ es una **suma de Riemann** (*Riemann sum*) con altura en el extremo derecho de cada subintervalo de ancho $1/m$, y $\ddot a^{(m)}_{\overline{n}|}=\sum_{k=0}^{mn-1}\frac1m v^{k/m}$ la de altura en el extremo izquierdo. La integral queda entre las dos, y las dos se aprietan contra ella: es la definición de la integral de Riemann ([Cálculo, cap. 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html)).

*Diagrama: **Las rentas como sumas de Riemann.** La curva $v^t$ (con una tasa ilustrativa del 30 % para que se vea) y rectángulos de ancho $1/4$. Los azules, de altura en el extremo derecho, suman $a^{(4)}$; el contorno naranja añade lo que falta para llegar a $\ddot a^{(4)}$. El área bajo la curva, $\bar a$, queda entre las dos; con $m$ mayor los escalones se pegan a la curva.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-6))

*Diagrama: **La razón $i/i^{(m)}$ crece hacia $i/\delta$.** Con eje logarítmico en $m$: la razón de la renta vencida sube desde 1 (con $m=1$) y la de la anticipada, $i/d^{(m)}$, baja desde $1{,}06$ (con $m=1$, $\ddot a_{\overline{n}|}/a_{\overline{n}|}=1+i$); las dos se encuentran en $i/\delta=1{,}029709$. Con $m=12$ valen $1{,}027211$ y $1{,}032211$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-9))

> **Laboratorio interactivo: Mueve m y mira el valor de la renta fraccionada acercarse a la continua**
>
> Elige cuántos pagos por año ($m$ de 1 a 365) y mueve la tasa, los años y el total anual. La línea de tiempo muestra los $mn$ pagos de $R/m$ y la fecha de valoración, que arrastras con el ratón o el dedo; abajo, la curva de $a^{(m)}_{\overline{n}|}$ en función de $m$ queda siempre entre $a_{\overline{n}|}$ y $\ddot a_{\overline{n}|}$ y se acerca a la recta de $\bar a_{\overline{n}|}$. Con $m=12$, $i=6\,\%$ y $n=10$ la lectura da $7{,}560360$ contra $7{,}578745$.
>
> Arrastra la línea naranja de la línea de tiempo (o usa el deslizador) para cambiar la fecha de valoración: el valor en t es el valor actual multiplicado por (1 + i)^t, porque los pagos ya hechos se acumulan y los futuros se descuentan.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-lab-1

La fuerza de interés puede variar con el tiempo, y entonces ya no hay fórmula cerrada simple. Lo que sigue valiendo es la definición como integral, con el factor de descuento general del [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html), $v(t)=\exp\bigl(-\int_0^t\delta(s)\,ds\bigr)$.

**Ejemplo 7.14** (fuerza de interés que sube). Con la fuerza $\delta(t)=0{,}05+0{,}01t$ del [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html), $v(t)=e^{-0{,}05t-0{,}005t^2}$ y

$$
\bar a_{\overline{10}|}=\int_0^{10}e^{-0{,}05t-0{,}005t^2}\,dt=6{,}866065,\tag{7.8}
$$

calculado numéricamente (no hay primitiva elemental: es una integral de error). Es menor que los $7{,}578745$ de la fuerza constante $\ln1{,}06$ porque el descuento crece más rápido.

*Diagrama: **Rentas continuas con fuerza constante y variable.** Las dos curvas de descuento de 0 a 10 años; el área bajo cada una es $\bar a_{\overline{10}|}$. La constante da $7{,}578745$ y la creciente, $6{,}866065$. En ambos casos $\bar a=\int_0^n\exp(-\int_0^t\delta)\,dt$; la fórmula $(1-v^n)/\delta$ sirve solo si $\delta$ es constante.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-diagrama-10))

Si el flujo no es constante sino una función $\rho(t)$ de dólares por año, el valor actual es $\int_0^n\rho(t)\,v^t\,dt$. El [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html) calcula los casos $\rho(t)=t$ y similares. Para integrar numéricamente cuando no hay primitiva, la herramienta es `scipy.integrate.quad`.

### Práctica (en la terminal): La renta continua como integral con SciPy

Vas a integrar $v^t$ de 0 a $n$ con `scipy.integrate.quad`, a compararla con $(1-v^n)/\delta$ y con las rentas fraccionadas, y a calcular con `numpy-financial` el plan mensual de Emilia. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `rentas_continuas.py` dentro de `matematica-financiera`.

```
"""La renta continua como integral, las rentas fraccionadas y el plan de Emilia.

Uso: python rentas_continuas.py
"""
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt
from scipy.integrate import quad

i = 0.06
n = 10
v = 1 / (1 + i)
delta = np.log(1 + i)

# 1. La renta continua como integral de v^t, contra la fórmula cerrada
integral, error = quad(lambda t: v**t, 0, n)
cerrada = (1 - v**n) / delta
a_n = (1 - v**n) / i
print(f"quad: {integral:.6f}  (error estimado {error:.1e})")
print(f"(1 - v^n)/delta: {cerrada:.6f}")
print(f"a_n: {a_n:.6f}   i/delta: {i / delta:.6f}   a_n * i/delta: {a_n * i / delta:.6f}")

# 2. Las rentas fraccionadas se acercan a la continua
ms = [1, 2, 4, 12, 52, 365]
am = []
for m in ms:
    im = m * ((1 + i) ** (1 / m) - 1)
    am.append((1 - v**n) / im)
    print(f"m = {m:3d}  a^(m) = {am[-1]:.6f}  i/i^(m) = {i / im:.6f}")

# 3. El plan de Emilia: 300 al mes. numpy-financial usa signos de flujo de caja:
# lo que se paga es negativo, así que pmt = -300 y el resultado sale positivo.
j = (1 + i) ** (1 / 12) - 1
print(f"j mensual = {100 * j:.6f} %  fv = {npf.fv(j, 120, -300, 0):.2f}")
print(f"nominal mensual: fv = {npf.fv(0.06 / 12, 120, -300, 0):.2f}")

# 4. Figura
plt.figure(figsize=(7, 4.2))
plt.semilogx(ms, am, "o-", label="a^(m)")
plt.axhline(cerrada, color="green", linestyle="--", label="renta continua")
plt.axhline(a_n, color="gray", linestyle=":", label="a_n (anual)")
plt.xlabel("m (pagos por año)")
plt.ylabel("valor actual de una renta de 1 al año")
plt.title("a^(m) tiende a la renta continua (i = 6 %, n = 10)")
plt.legend()
plt.tight_layout()
plt.savefig("rentas_continuas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python rentas_continuas.py
```

3. Mira la terminal y la figura `rentas_continuas.png`.

**Qué observar:** `quad` da $7{,}578745$ con un error estimado del orden de $10^{-13}$, el mismo valor de $(1-v^n)/\delta$, y $a_{\overline{10}|}\cdot i/\delta=7{,}360087\cdot1{,}029709$ vuelve a dar $7{,}578745$. Las rentas fraccionadas suben con $m$: $7{,}360087$ para $m=1$, $7{,}560360$ para 12 y $7{,}578141$ para 365, siempre por debajo de la continua, y la razón $i/i^{(m)}$ pasa de $1$ a $1{,}029626$ sin llegar a $i/\delta=1{,}029709$. Las dos últimas líneas confirman el plan de Emilia: $48\,742{,}03$ con 6 % efectivo y $49\,163{,}80$ con 6 % nominal mensual. En la figura, la curva de $a^{(m)}$ se pega a la recta verde.

## Relación āₙ = (i/δ) aₙ y su lectura

**Proposición 7.15** (la renta continua es aₙ por i/δ)

$$
\bar a_{\overline{n}|}=\frac i\delta\,a_{\overline{n}|}=\frac d\delta\,\ddot a_{\overline{n}|},\qquad \bar s_{\overline{n}|}=\frac i\delta\,s_{\overline{n}|}.\tag{7.9}
$$

La razón $i/\delta=i/\ln(1+i)$ cumple $i/\delta=1+\frac i2-\frac{i^2}{12}+\cdots>1$.

**Demostración · [Proposición 7.15](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-prop-razon).** De $\bar a_{\overline{n}|}=(1-v^n)/\delta$ y $1-v^n=i\,a_{\overline{n}|}=d\,\ddot a_{\overline{n}|}$ salen las dos primeras igualdades; la del valor final se obtiene multiplicando por $(1+i)^n$. Para el desarrollo, con $x=i$: $\ln(1+x)=x-\frac{x^2}2+\frac{x^3}3-\cdots$, así que $\dfrac{\ln(1+x)}x=1-\frac x2+\frac{x^2}3-\cdots$ y su inverso es $1+\frac x2-\frac{x^2}{12}+\cdots$ (se verifica multiplicando las dos series término a término). $\blacksquare$

∎

Lo que dice la razón $i/\delta$: con $i=6\,\%$, $\delta=0{,}058269$ y $i/\delta=1{,}029709$. Un flujo continuo de 1 dólar al año por 10 años vale $2{,}97\,\%$ más que el mismo dólar pagado al final de cada año: $\bar a_{\overline{10}|}=7{,}578745$ contra $a_{\overline{10}|}=7{,}360087$. Como $1+i/2$ es el factor de pagar a mitad de año, **un flujo continuo se comporta casi como un pago anual hecho a mitad de cada año**: $a_{\overline{10}|}(1+i)^{1/2}=7{,}5777$, a $0{,}001$ del valor exacto. Esa es la regla práctica: si un ingreso llega parejo todo el año, se puede descontar como si llegara a mitad de año.

**Ejemplo 7.16** (el plan de Emilia como flujo). Si los $3\,600$ dólares anuales se depositaran sin interrupción durante 10 años (como un descuento diario del sueldo), el valor actual sería $3\,600\cdot7{,}578745=27\,283{,}48$ y el valor final, $3\,600\cdot\bar s_{\overline{10}|}=3\,600\cdot\frac{0{,}06}{0{,}058269}\cdot13{,}180795=48\,860{,}56$. Quedan en orden: anual $47\,450{,}86$, mensual $48\,742{,}03$, continuo $48\,860{,}56$. De mensual a continuo hay $118{,}53$ dólares; de anual a mensual, $1\,291{,}17$. Pasar de 12 pagos por año a infinitos aporta casi 11 veces menos que pasar de 1 a 12.

> **Laboratorio interactivo: āₙ = (i/δ) aₙ: mueve i y mira el cociente i/δ y la distancia entre la renta continua y la anual**
>
> Mueve la tasa $i$ (de 0,5 % a 40 %) y los años $n$. Arriba, la curva $v^t$, el área bajo ella ($\bar a_{\overline{n}|}$) y los rectángulos de la renta fraccionada con el $m$ que elijas. Abajo, las razones $i/\delta$ y $d/\delta$ en función de $i$, con un punto en la tasa elegida. La lectura da $i/\delta$, $\bar a$, $a_{\overline{n}|}$ y la distancia entre ellas. Con $i=6\,\%$ y $n=10$: $1{,}029709$, $7{,}578745$ y $7{,}360087$.
>
> Con tasas bajas i/δ es casi 1: la renta continua casi no se distingue de la anual. Con tasas altas la diferencia es notable.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#07-lab-4

> **En la práctica.** **Flujos continuos en la tesorería y en las hojas de cálculo.** Los ingresos de un comercio, los intereses que devenga una cuenta cada día o el consumo de un servicio de suscripción se modelan como flujo continuo cuando el período de pago es muy chico frente al horizonte; el [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html) muestra que el **devengo diario** (*daily accrual*, el interés que se va causando cada día) de un core bancario es, en la práctica, una fuerza de interés. Las hojas de cálculo no tienen una función para la renta continua, pero la regla $\bar a_{\overline{n}|}=(i/\delta)\,a_{\overline{n}|}$ la reduce a una multiplicación: `VA(tasa; nper; -1)*tasa/LN(1+tasa)`. Los sistemas de tesorería valoran los flujos con convenciones de conteo de días (actual/365, 30/360, actual/actual) que cambian $j$ en las cifras decimales: el motivo por el que el mismo contrato da diferencias de centavos entre dos sistemas. En Python, `scipy.integrate.quad` hace la integral cuando la fuerza de interés es una función cualquiera, y `numpy_financial.fv` y `pv` resuelven las rentas fraccionadas con la tasa por período.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Emilia deposita $250$ dólares cada mes durante 8 años en una cuenta de $5\,\%$ efectivo anual. ¿Cuánto acumula? Compáralo con depositar $3\,000$ al final de cada año.

**Pista.** La tasa mensual es $1{,}05^{1/12}-1$ y hay 96 depósitos. Usa $s_{\overline{n}|}$.

**Solución.** $j=1{,}05^{1/12}-1=0{,}407412\,\%$, y $250\cdot s_{\overline{96}|j}=29\,298{,}04$ dólares. Con $3\,000$ anuales: $3\,000\cdot s_{\overline{8}|0{,}05}=28\,647{,}33$. Pagar mensual da $650{,}71$ más.

**Ejercicio 7.2** ★☆☆. Demuestra que $\ddot a^{(m)}_{\overline{n}|}=(1+i)^{1/m}\,a^{(m)}_{\overline{n}|}$ sin usar fórmulas cerradas, solo mirando los pagos.

**Pista.** Cada pago de la renta anticipada llega un $m$-ésimo de año antes que el de la vencida.

**Solución.** Los pagos de la anticipada están en $0,\frac1m,\dots,n-\frac1m$ y los de la vencida en $\frac1m,\dots,n$: cada uno de la anticipada es el de la vencida adelantado $1/m$ de año. Valer algo un $m$-ésimo de año antes lo multiplica por $(1+i)^{1/m}$. Por lo tanto el valor de la anticipada es $(1+i)^{1/m}$ por el de la vencida. $\blacksquare$

**Ejercicio 7.3** ★★☆. Un banco ofrece una renta de $200$ dólares al mes durante 3 años con una tasa nominal del $8\,\%$ convertible trimestralmente. Calcula su valor actual y su valor final.

**Pista.** La capitalización es trimestral y el pago, mensual: $j=(1+0{,}08/4)^{4/12}-1=1{,}02^{1/3}-1$.

**Solución.** $j=0{,}662271\,\%$ por mes. Valor actual: $200\cdot a_{\overline{36}|j}=6\,387{,}32$; valor final: $200\cdot s_{\overline{36}|j}=8\,100{,}67$ dólares. Comprobación: $6\,387{,}32\cdot1{,}02^{12}=8\,100{,}67$.

**Ejercicio 7.4** ★★☆. Demuestra que $\bar s_{\overline{n}|}=\frac i\delta s_{\overline{n}|}$ y calcula cuánto acumula Emilia si deposita $3\,600$ al año en flujo continuo durante 10 años al $6\,\%$ efectivo.

**Pista.** Parte de $\bar s=(1+i)^n\bar a$ y de la [(7.9)](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#eq:mf07-razon-cont).

**Solución.** $\bar s_{\overline{n}|}=(1+i)^n\bar a_{\overline{n}|}=(1+i)^n\frac i\delta a_{\overline{n}|}=\frac i\delta s_{\overline{n}|}$. Con $n=10$: $\bar s_{\overline{10}|}=1{,}029709\cdot13{,}180795=13{,}572379$ y $3\,600\cdot13{,}572379=48\,860{,}56$ dólares.

**Ejercicio 7.5** ★★☆. Un contrato con tasa nominal del $6\,\%$ convertible trimestralmente permite depositar $300$ mensuales durante 10 años. Calcula el valor final y compáralo con el de la oferta de $6\,\%$ nominal mensual ($49\,163{,}80$).

**Pista.** $j=1{,}015^{1/3}-1$. Hay 120 depósitos.

**Solución.** $j=0{,}497521\,\%$ por mes y $300\cdot s_{\overline{120}|j}=49\,084{,}50$. Menos que el nominal mensual ($49\,163{,}80$) porque la efectiva del trimestral, $6{,}1364\,\%$, es menor que la del mensual, $6{,}1678\,\%$.

**Ejercicio 7.6** ★★★. Demuestra que $\ddot a^{(m)}_{\overline{n}|}-a^{(m)}_{\overline{n}|}=\dfrac{1-v^n}m$ y deduce la cota $0<\bar a_{\overline{n}|}-a^{(m)}_{\overline{n}|}<\dfrac{1-v^n}m$. ¿Qué $m$ garantiza un error menor que $0{,}001$ con $i=6\,\%$ y $n=10$? ¿Es la cota ajustada?

**Pista.** Para la primera parte, $\dfrac1{d^{(m)}}-\dfrac1{i^{(m)}}=\dfrac{i^{(m)}-d^{(m)}}{i^{(m)}d^{(m)}}$ y la identidad $i^{(m)}-d^{(m)}=i^{(m)}d^{(m)}/m$. Para la cota, usa el [Teorema 7.13](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-teo-orden).

**Solución.** De $(1+i^{(m)}/m)(1-d^{(m)}/m)=1$ se obtiene $i^{(m)}-d^{(m)}=i^{(m)}d^{(m)}/m$, así que $\frac1{d^{(m)}}-\frac1{i^{(m)}}=\frac1m$ y multiplicando por $1-v^n$ sale la igualdad. Por el [Teorema 7.13](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-teo-orden), $a^{(m)}<\bar a<\ddot a^{(m)}$, luego $0<\bar a-a^{(m)}<\ddot a^{(m)}-a^{(m)}=(1-v^n)/m$. Con $1-v^{10}=0{,}441605$ la cota exige $m>441{,}6$, es decir $m\ge442$. No es ajustada: con $m=12$ la cota es $0{,}0368$ y el error real es $0{,}018385$; la cota es del orden del doble, porque $\bar a$ queda casi en la mitad entre $a^{(m)}$ y $\ddot a^{(m)}$ (y la regla del punto medio acierta mucho más).

**Ejercicio 7.7** ★★☆. Un negocio recibe ingresos de $2\,000$ dólares al año de manera continua durante 5 años. Con una fuerza de interés constante $\delta=5\,\%$, calcula su valor actual, y el de una perpetuidad continua del mismo flujo.

**Pista.** Con $\delta$ dada no hace falta $i$: $\bar a_{\overline{n}|}=(1-e^{-\delta n})/\delta$.

**Solución.** $2\,000\cdot\dfrac{1-e^{-0{,}25}}{0{,}05}=8\,847{,}97$ dólares. La perpetuidad vale $2\,000/0{,}05=40\,000$: los primeros 5 años aportan el $22{,}1\,\%$.

**Ejercicio 7.8** ★★★. Demuestra que $a^{(m)}_{\overline{n}|}$ es creciente en $m$ y que $\ddot a^{(m)}_{\overline{n}|}$ es decreciente en $m$, y que ambas convergen a $\bar a_{\overline{n}|}$. Puedes usar que $i^{(m)}$ decrece en $m$ ([cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html)).

**Pista.** $a^{(m)}=(1-v^n)/i^{(m)}$. Para la anticipada, $\ddot a^{(m)}=a^{(m)}+(1-v^n)/m$ y recuerda el [Lema 7.12](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-lema-lim).

**Solución.** Si $i^{(m)}$ decrece, $1/i^{(m)}$ crece, y $a^{(m)}=(1-v^n)/i^{(m)}$ crece con $m$. Para la anticipada, $d^{(m)}$ crece con $m$ (por la cadena del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html), $d^{(m)}\uparrow\delta$), así que $1/d^{(m)}$ decrece, y también $\ddot a^{(m)}$. Los dos límites valen $(1-v^n)/\delta=\bar a_{\overline{n}|}$ por el [Lema 7.12](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html#mf07-lema-lim). Como $a^{(m)}\uparrow$ y $\ddot a^{(m)}\downarrow$ con la misma diferencia $(1-v^n)/m\to0$, se aprietan sobre $\bar a$ como una sucesión de intervalos encajados. $\blacksquare$

## Con la IA

### Prompt para la IA: Revisa mi tasa por período de pago

```
Te voy a dar un contrato con una tasa nominal $J$ convertible $m$ veces al año y pagos $p$ veces al año. Dime cuál es la tasa por período de pago y revisa que yo no haya dividido $J$ entre $p$ cuando debía usar $(1+J/m)^{m/p}-1$. Después calcula el valor final con la fórmula de la renta y con una tabla mes a mes, y señala el primer paso en que mis números se separan de los tuyos.
```

### Prompt para la IA: De suma a integral

```
Explícame con un ejemplo distinto del de Emilia por qué una renta con pagos cada vez más frecuentes se convierte en una integral. Muéstrame la suma de Riemann de la renta vencida y la de la anticipada, y qué pasa con el error cuando $m$ se duplica. Pídeme que yo calcule con $m=2,4,8$ antes de darme las respuestas.
```

## La idea clave

Cuando los pagos son más frecuentes que la tasa, se convierte la tasa a una tasa por período de pago, $j=(1+J/m)^{m/p}-1$, y se usa la renta constante. Medida en una unidad común (1 al año), la renta de $m$ pagos vale $a^{(m)}_{\overline{n}|}=(i/i^{(m)})\,a_{\overline{n}|}$, siempre más que la anual, y la anticipada, $(i/d^{(m)})\,a_{\overline{n}|}$, más aún. Al crecer $m$ las dos se aprietan sobre el valor de un flujo continuo, $\bar a_{\overline{n}|}=\int_0^nv^t\,dt=(1-v^n)/\delta=(i/\delta)\,a_{\overline{n}|}$. Con la tasa de referencia del 6 %, la razón es $1{,}029709$: pagar parejo todo el año equivale a pagar anualmente a mitad de año. **Una renta continua es una integral, y la mayoría de sus fórmulas son las discretas con i cambiada por δ.**

## Pruébate

### Pruébate

- **¿Por qué «6 % nominal mensual» y «6 % efectivo» dan acumulados distintos para los mismos depósitos de 300 al mes?**
  Respuesta: Porque la tasa mensual es $0{,}5\,\%$ en la primera ($49\,163{,}80$ en 10 años) y $0{,}486755\,\%$ en la segunda ($48\,742{,}03$): la nominal equivale a una efectiva de $6{,}1678\,\%$.
- **¿Qué relaciona $a^{(m)}_{\overline{n}|}$ con $a_{\overline{n}|}$?**
  Respuesta: La razón $i/i^{(m)}$: $a^{(m)}_{\overline{n}|}=(i/i^{(m)})\,a_{\overline{n}|}$ y es mayor que 1.
- **¿Cuál es la tasa por período de pago si se paga $p$ veces al año y la tasa nominal $J$ se capitaliza $m$ veces?**
  Respuesta: $j=(1+J/m)^{m/p}-1$.
- **¿Qué integral define la renta continua y cuánto vale?**
  Respuesta: $\bar a_{\overline{n}|}=\int_0^nv^t\,dt=(1-v^n)/\delta$.
- **¿Cómo se ordenan $a_{\overline{n}|}$, $a^{(m)}_{\overline{n}|}$, $\bar a_{\overline{n}|}$, $\ddot a^{(m)}_{\overline{n}|}$ y $\ddot a_{\overline{n}|}$?**
  Respuesta: De menor a mayor, en ese orden, porque $i>i^{(m)}>\delta>d^{(m)}>d$.
- **¿Cuánto vale $i/\delta$ con $i=6\,\%$ y cómo se lee?**
  Respuesta: $1{,}029709$: el flujo continuo vale $2{,}97\,\%$ más que el pago anual vencido, casi como pagar a mitad de año.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significan y en qué se diferencian las siglas TNA, TEA, TAE, APR y APY, y cuáles de ellas incluyen comisiones?
   Pista: busca «TNA TEA TAE APR APY difference fees included».
2. ¿Qué son las convenciones de conteo de días actual/365, actual/360 y 30/360 y cuál se usa en cada mercado?
   Pista: busca «day count convention ISDA 30/360 actual/365».
3. ¿Qué es la integral de Riemann–Stieltjes y por qué permite tratar pagos discretos y flujos continuos en una sola fórmula?
   Pista: busca «Riemann–Stieltjes integral cash flow discrete and continuous».
4. ¿Qué dice la fórmula de Euler–Maclaurin sobre el error de aproximar una integral con una suma de Riemann?
   Pista: busca «Euler–Maclaurin formula midpoint rule error».
5. ¿Cómo se calcula el rendimiento de una cuenta con capitalización diaria y por qué las tarjetas de crédito usan 365 o 360 días?
   Pista: busca «daily compounding APR credit card 365 360 day year».

## Para saber más

### Para saber más

- [Annuity](https://en.wikipedia.org/wiki/Annuity) · rentas ciertas, fraccionadas y continuas, con las fórmulas y la notación actuarial, en inglés
- [Force of interest](https://en.wikipedia.org/wiki/Force_of_interest) · la fuerza de interés \delta y su relación con la capitalización continua, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · la integración numérica adaptativa de SciPy, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · las funciones fv, pv, pmt y rate con la convención de signos de flujo de caja, en inglés
- [Nominal interest rate](https://en.wikipedia.org/wiki/Nominal_interest_rate) · tasa nominal y efectiva, con ejemplos de capitalización, en inglés
- [Riemann sum](https://en.wikipedia.org/wiki/Riemann_sum) · las sumas de Riemann por la izquierda y por la derecha que acotan la renta continua, en inglés

---

# Rentas variables y el cálculo de diferencias finitas

*Los sueldos suben, los depósitos de un plan de ahorro se reajustan y las cuotas de algunos créditos crecen con el tiempo. ¿Cuánto vale hoy una renta cuyos pagos no son iguales? Si los pagos crecen en una cantidad fija, son una progresión aritmética y su valor es $(Ia)_{\overline{n}|}=(\ddot a_{\overline{n}|}-nv^n)/i$; si crecen en un porcentaje fijo, son geométricos y bastan una renta constante y una tasa ajustada. Este capítulo deduce las dos familias, las lleva a pagos fraccionados y continuos y da la herramienta que las explica a todas: el cálculo de diferencias finitas, con los operadores $\Delta$ y $E$ y la suma por partes, que es la integración por partes de las sumas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html) sumó pagos iguales y el [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html) los repartió en el año. Aquí los pagos cambian de un período al siguiente, lo que da una **renta variable** (*varying annuity*). Hay dos formas de cambio que se repiten en la vida real: **sumar** una cantidad fija (el sueldo sube 100 dólares por año), que es una **progresión aritmética** (*arithmetic progression*), y **multiplicar** por un factor fijo (sube 3 % por año), que es una **progresión geométrica** (*geometric progression*). Las dos tienen fórmula cerrada. Y debajo de las dos hay una herramienta, el cálculo de **diferencias finitas** (*finite differences*), que es el análogo discreto del cálculo diferencial e integral del [curso de Cálculo](https://aaramirez.github.io/mate-calculo/).

## Rentas en progresión aritmética: (Ia)ₙ y (Da)ₙ

> **Imagínalo así.** Subir una escalera es sumar el mismo escalón una y otra vez. Una renta en progresión aritmética es una escalera de pagos: el primero vale $P$, el segundo $P+Q$, el tercero $P+2Q$. Para sumar lo que vale hoy cada peldaño hace falta un truco: cortar la escalera en capas horizontales, y cada capa es una renta constante, que ya sabemos valorar.

**Observación 8.1** (Las finanzas de Emilia). **Emilia Tobar** decide que su aporte al plan de la universidad de **Lara** suba 100 dólares cada año: 100 dólares al final del primer año, 200 al final del segundo, y así hasta 1 000 al final del décimo, con la tasa de referencia del 6 % efectivo anual (cuenta de **Banco Ejemplo**). Son $100,\,200,\dots,\,1\,000$. ¿Cuánto vale hoy ese plan, y cuánto acumula? Y si en lugar de subir bajara, de 1 000 a 100, ¿cuánto valdría?

**Definición 8.2** (renta creciente y decreciente). La **renta creciente** (*increasing annuity*) $(Ia)_{\overline{n}|}$ es el valor actual de $n$ pagos al final de cada año de $1,2,\dots,n$:

$$
(Ia)_{\overline{n}|}=\sum_{k=1}^nk\,v^k.\tag{8.1}
$$

La **renta decreciente** (*decreasing annuity*) $(Da)_{\overline{n}|}$ paga $n,n-1,\dots,1$: $(Da)_{\overline{n}|}=\sum_{k=1}^n(n+1-k)\,v^k$. Sus valores finales son $(Is)_{\overline{n}|}=(1+i)^n(Ia)_{\overline{n}|}$ y $(Ds)_{\overline{n}|}=(1+i)^n(Da)_{\overline{n}|}$, y las versiones anticipadas, $(I\ddot a)_{\overline{n}|}=(1+i)(Ia)_{\overline{n}|}$.

**Teorema 8.3** (valor actual de la renta creciente)

$$
(Ia)_{\overline{n}|}=\frac{\ddot a_{\overline{n}|}-n\,v^n}{i},\qquad (Da)_{\overline{n}|}=\frac{n-a_{\overline{n}|}}{i}.\tag{8.2}
$$

**Demostración · [Teorema 8.3](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-teo-ia).** **Rebanadas para $(Ia)$.** El pago $k$ es la suma de $k$ unos. Reparte los unos en $n$ capas: la capa $j$ (para $j=1,\dots,n$) paga 1 en cada fecha desde $j$ hasta $n$, es decir, $n-j+1$ pagos de 1. Así el pago de la fecha $k$ es la suma de las capas $j=1,\dots,k$, que son $k$ unos. Cada capa es una renta unitaria de $n-j+1$ pagos que vale $a_{\overline{n-j+1}|}$ **un año antes de su primer pago**, esto es, en el año $j-1$; llevada a hoy, $v^{j-1}a_{\overline{n-j+1}|}$. Como $a_{\overline{m}|}=(1-v^m)/i$,

$$
v^{j-1}\,a_{\overline{n-j+1}|}=v^{j-1}\cdot\frac{1-v^{n-j+1}}{i}=\frac{v^{j-1}-v^n}{i}.
$$

Sumando las $n$ capas, $\sum_{j=1}^nv^{j-1}=\ddot a_{\overline{n}|}$ y se resta $n$ veces $v^n$:

$$
(Ia)_{\overline{n}|}=\frac{\ddot a_{\overline{n}|}-n\,v^n}{i}.
$$

**Rebanadas para $(Da)$.** Ahora la capa $j$ ($j=1,\dots,n$) paga 1 en las fechas $1,\dots,j$, de modo que en la fecha $k$ hay una capa por cada $j\ge k$: $n-k+1$ unos, como pide la renta. La capa $j$ vale $a_{\overline{j}|}=(1-v^j)/i$ y

$$
(Da)_{\overline{n}|}=\sum_{j=1}^n\frac{1-v^j}{i}=\frac{n-a_{\overline{n}|}}{i}.\ \blacksquare
$$

∎

*Diagrama: **La escalera en capas.** Los pagos $1,2,3,4,5$ son una escalera de bloques. Cada capa horizontal (un color) es una renta de 1 que empieza en un año distinto y termina en $n$. Cada una vale $(v^{j-1}-v^n)/i$ hoy, y la suma es $(\ddot a_{\overline{n}|}-nv^n)/i$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-2))

Una consecuencia directa:

**Corolario 8.4** (creciente más decreciente). $(Ia)_{\overline{n}|}+(Da)_{\overline{n}|}=(n+1)\,a_{\overline{n}|}$. Además, para una renta aritmética $P,\,P+Q,\dots,P+(n-1)Q$,

$$
\text{VA}=P\,a_{\overline{n}|}+Q\,\frac{a_{\overline{n}|}-n\,v^n}{i},\tag{8.3}
$$

y la perpetuidad creciente vale $(Ia)_{\overline{\infty}|}=1/(i\,d)$.

**Demostración · [Corolario 8.4](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-cor-suma).** En la fecha $k$ los pagos de las dos rentas suman $k+(n+1-k)=n+1$: son $n+1$ pagos iguales, una renta constante de $n+1$. Para la aritmética, $P+(k-1)Q=P+Q(k-1)$ y $\sum_{k=1}^n(k-1)v^k=(Ia)_{\overline{n}|}-a_{\overline{n}|}=\dfrac{\ddot a_{\overline{n}|}-nv^n-i\,a_{\overline{n}|}}{i}=\dfrac{a_{\overline{n}|}-nv^n}{i}$, pues $\ddot a_{\overline{n}|}=(1+i)a_{\overline{n}|}$. Para la perpetuidad, $v^n\to0$ y $nv^n\to0$ (el factor geométrico gana al lineal, [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)), y $\ddot a_{\overline{\infty}|}=1/d$ da $(Ia)_{\overline{\infty}|}=1/(id)$. $\blacksquare$

∎

*Diagrama: **Creciente más decreciente.** Las dos escaleras ($1,\dots,5$ y $5,\dots,1$) encajan y forman un rectángulo de altura $n+1=6$: cada año suman $n+1$. Por eso $(Ia)+(Da)=(n+1)a_{\overline{n}|}$. A la derecha, la demostración de $(Da)$ por capas y los valores con $i=6\,\%$, $n=10$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-3))

**Ejemplo 8.5** (los depósitos que suben 100). Al 6 %, $(Ia)_{\overline{10}|}=36{,}962408$ y $(Da)_{\overline{10}|}=43{,}998549$. Los depósitos $100,200,\dots,1\,000$ son $100\,(Ia)_{\overline{10}|}$: su valor actual es $3\,696{,}24$ dólares y su valor final, $100\,(Is)_{\overline{10}|}=100\cdot66{,}194044=6\,619{,}40$. Si bajaran, de 1 000 a 100, valdrían $100\,(Da)_{\overline{10}|}=4\,399{,}85$: más, porque los pagos grandes llegan antes y se descuentan menos. Con la regla de la [(8.3)](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#eq:mf08-aritmetica), depósitos que empiezan en $200$ y suben $50$ cada año valen $200\cdot7{,}360087+50\cdot\frac{7{,}360087-5{,}583948}{0{,}06}=2\,952{,}13$.

*Diagrama: **Los depósitos crecientes de Emilia.** Arriba, los depósitos $100,200,\dots,1\,000$ en la línea de tiempo (hacia abajo, porque Emilia paga). Abajo, el valor actual de cada uno, $100\,k\,v^k$, que sube de 94 a 558 y se frena porque el descuento crece: suman $3\,696{,}24$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-1))

## Rentas en progresión geométrica y la tasa ajustada

Cuando los pagos suben un porcentaje fijo, la progresión es geométrica. Es el caso de un sueldo que se ajusta por inflación o de un aporte que se reajusta con el ingreso.

**Definición 8.6** (renta geométrica). Una **renta geométrica** (*geometric annuity*) de primer pago $P$ y **tasa de crecimiento** $g$ (*growth rate*) paga $P(1+g)^{k-1}$ al final del año $k$, para $k=1,\dots,n$.

**Teorema 8.7** (la tasa ajustada). Si $i\ne g$, defínase la **tasa ajustada** (*adjusted rate*)

$$
i'=\frac{i-g}{1+g}.\tag{8.4}
$$

El valor actual de la renta geométrica es

$$
\text{VA}=\frac{P}{1+g}\,a_{\overline{n}|i'}=\frac{P}{1+g}\cdot\frac{1-(1+i')^{-n}}{i'},\tag{8.5}
$$

y el valor final es $\text{VA}\,(1+i)^n$. Si $g=i$, $i'=0$ y $\text{VA}=nPv=nP/(1+i)$. Si $g<i$, la perpetuidad geométrica vale $P/(i-g)$.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-teo-geo)**

$$
\text{VA}=\sum_{k=1}^nP(1+g)^{k-1}v^k=\frac P{1+g}\sum_{k=1}^n\Bigl(\frac{1+g}{1+i}\Bigr)^k.
$$

La razón de la serie es $r=\dfrac{1+g}{1+i}$. Se define $i'$ por $r=\dfrac1{1+i'}$, es decir $1+i'=\dfrac{1+i}{1+g}$, de donde $i'=\dfrac{1+i}{1+g}-1=\dfrac{i-g}{1+g}$. Entonces $\sum_{k=1}^nr^k=\sum_{k=1}^n(1+i')^{-k}=a_{\overline{n}|i'}$, y sale la fórmula. Esto vale aunque $i'$ sea negativa, mientras $1+i'>0$, porque la suma geométrica finita no pide $|r|<1$. Si $g=i$, $r=1$ y la suma es $n$, así que $\text{VA}=nP/(1+g)$. Para la perpetuidad, con $g<i$ se tiene $0<r<1$ y la serie converge a $r/(1-r)=\dfrac{1+g}{i-g}$, de donde $\text{VA}=\dfrac P{1+g}\cdot\dfrac{1+g}{i-g}=\dfrac P{i-g}$. $\blacksquare$

∎

**Ejemplo 8.8** (el aporte que crece 3 %). Emilia aporta 3 600 dólares el primer año, y cada año reajusta el aporte 3 %: $3\,600,\ 3\,708,\ 3\,819{,}24,\dots$ durante 10 años, con la tasa del 6 %. La tasa ajustada es $i'=\frac{0{,}06-0{,}03}{1{,}03}=2{,}912621\,\%$ y

$$
\text{VA}=\frac{3\,600}{1{,}03}\,a_{\overline{10}|0{,}02912621}=29\,947{,}69,\qquad \text{VF}=29\,947{,}69\cdot1{,}06^{10}=53\,631{,}76.\tag{8.6}
$$

Con aporte constante de 3 600, el valor actual era $26\,496{,}31$ y el final $47\,450{,}86$: el reajuste del 3 % suma $3\,451{,}38$ al valor actual. Si el aporte se reajustara al 6 %, igual que la tasa, todos los pagos valdrían lo mismo hoy, $3\,600/1{,}06$, y la renta valdría $10\cdot3\,396{,}23=33\,962{,}26$.

*Diagrama: **Una renta geométrica es una constante con otra tasa.** Los pagos $3\,600\cdot1{,}03^{k-1}$ (arriba) y la cadena de la demostración: el factor de crecimiento por el de descuento da $(1+g)/(1+i)=1/(1+i')$, con $i'=2{,}912621\,\%$; así la renta equivale a una constante a esa tasa, dividida entre $1+g$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-4))

*Diagrama: **Qué pasa cuando $g$ se acerca a $i$.** A la izquierda, el valor actual de la renta geométrica de 3 600 en función de $g$ (con $i=6\,\%$): crece con $g$ y pasa por $33\,962{,}26$ cuando $g=i$. A la derecha, la tasa ajustada, que baja en línea casi recta y cruza el cero en $g=i$. Con $g>i$ la tasa ajustada es negativa y la fórmula sigue valiendo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-5))

La razón $(1+g)/(1+i)$ es lo que cuenta: dice si cada pago pesa hoy más o menos que el anterior. La perpetuidad $P/(i-g)$, con su restricción $g<i$, es la base del **modelo de descuento de dividendos** de Gordon (*Gordon growth model*): el precio de una acción que paga un dividendo que crece a $g$ para siempre. Su valoración completa es de [Finanzas](https://aaramirez.github.io/finanzas/temario.html), en preparación.

> **Laboratorio interactivo: Elige pagos crecientes, decrecientes o geométricos y mira las barras de pagos y su valor actual**
>
> Elige el tipo de renta (creciente aritmética, decreciente aritmética o geométrica) y mueve el primer pago $P$, el paso $Q$ o la tasa de crecimiento $g$, los años y la tasa de interés. Arriba, los pagos como barras en la línea de tiempo, con una línea naranja de fecha de valoración que arrastras (o usas el deslizador); abajo, el valor actual de cada pago. La lectura da el valor actual por la fórmula cerrada y por la suma pago a pago (coinciden), el valor final y el valor en la fecha. Con $P=Q=100$, $n=10$ y $i=6\,\%$ da $3\,696{,}24$; con 3 600 y $g=3\,\%$, $29\,947{,}69$.
>
> Cada pago de arriba tiene su valor actual debajo: es el pago por v^k. La suma de las barras verdes es el valor actual de la renta. Arrastra la línea naranja para valorar en otra fecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-lab-1

> **Laboratorio interactivo: Renta geométrica: sube la tasa de crecimiento hasta igualar la de interés y mira la tasa ajustada llegar a cero**
>
> Mueve la tasa de crecimiento $g$, la tasa de interés $i$, los años y el primer pago. Arriba, los pagos que crecen y su valor actual; abajo, la tasa ajustada $i'=(i-g)/(1+g)$ en función de $g$, con un punto en el valor elegido y una línea en $g=i$. El botón «Llevar g hasta i» pone $g=i$: la tasa ajustada vale cero, todos los pagos valen lo mismo hoy y la renta vale $nP/(1+i)$. Si pasas de $i$, la tasa ajustada es negativa y la fórmula sigue valiendo. Con $g=3\,\%$, $i=6\,\%$, $n=10$ y 3 600, la lectura da $i'=2{,}912621\,\%$ y $29\,947{,}69$.
>
> Con g = i cada pago vale lo mismo hoy: P/(1+i), y la renta vale n·P/(1+i). Con g > i la tasa ajustada es negativa y la fórmula sigue valiendo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-lab-3

## Rentas variables fraccionadas

Si los pagos varían y además se reparten en $m$ partes dentro de cada año, aparecen dos modelos. En el primero, el pago anual $k$ se paga en $m$ cuotas iguales de $k/m$ (el monto sube en escalones de año en año). En el segundo, la cuota misma sube cada $m$-ésimo de año.

**Definición 8.9** (rentas variables fraccionadas). $(Ia)^{(m)}_{\overline{n}|}$ es el valor actual de una renta que paga, en el año $k$, $m$ cuotas de $k/m$ al final de cada $m$-ésimo de año. $(I^{(m)}a)^{(m)}_{\overline{n}|}$ paga, al final del $r$-ésimo $m$-ésimo de año contado desde 0, la cuota $r/m^2$: la tasa anual de pago, $r/m$, sube un $m$-ésimo cada período y llega a $k$ al final del año $k$. $(Da)^{(m)}_{\overline{n}|}$ es el análogo decreciente de $(Ia)^{(m)}_{\overline{n}|}$: el año $k$ paga $n+1-k$ en $m$ cuotas iguales.

**Proposición 8.10** (fórmulas de las rentas variables fraccionadas)

$$
(Ia)^{(m)}_{\overline{n}|}=\frac{\ddot a_{\overline{n}|}-nv^n}{i^{(m)}},\qquad (I^{(m)}a)^{(m)}_{\overline{n}|}=\frac{\ddot a^{(m)}_{\overline{n}|}-nv^n}{i^{(m)}},\qquad (Da)^{(m)}_{\overline{n}|}=\frac{n-a_{\overline{n}|}}{i^{(m)}}.\tag{8.7}
$$

**Demostración · [Proposición 8.10](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-prop-iam).** (1) En el año $k$ las $m$ cuotas de $k/m$ valen, en el comienzo del año, $k\,a^{(m)}_{\overline{1}|}=k\,(1-v)/i^{(m)}$, y llevadas a hoy, $k\,v^{k-1}(1-v)/i^{(m)}=k\,v^{k}\,\frac{i}{i^{(m)}}$, porque $1-v=iv$. Sumando, $(Ia)^{(m)}_{\overline{n}|}=\frac i{i^{(m)}}(Ia)_{\overline{n}|}=\frac{\ddot a_{\overline{n}|}-nv^n}{i^{(m)}}$. (3) es igual con $(Da)$. (2) Con $j=i^{(m)}/m$, las $mn$ cuotas $r/m^2$ en $r=1,\dots,mn$ son $\frac1{m^2}$ veces la renta creciente de $mn$ pagos a la tasa $j$, cuyo valor es, por el [Teorema 8.3](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-teo-ia), $\frac1{m^2}\cdot\frac{\ddot a_{\overline{mn}|j}-mn(1+j)^{-mn}}{j}$. Como $\ddot a_{\overline{mn}|j}=m\,\ddot a^{(m)}_{\overline{n}|}$ (la renta fraccionada de la sección anterior), $(1+j)^{-mn}=v^n$ y $j=i^{(m)}/m$, queda $\frac1{m^2}\cdot\frac{m(\ddot a^{(m)}_{\overline{n}|}-nv^n)}{i^{(m)}/m}=\frac{\ddot a^{(m)}_{\overline{n}|}-nv^n}{i^{(m)}}$. $\blacksquare$

∎

**Ejemplo 8.11** (los depósitos de Emilia, pagados cada mes). Si Emilia deposita $100\,k$ dólares **en el año $k$**, pero repartidos en 12 cuotas mensuales iguales, su valor actual es $100\,(Ia)^{(12)}_{\overline{10}|}=100\cdot37{,}968181=3\,796{,}82$ dólares, que es $\frac{i}{i^{(12)}}=1{,}027211$ veces los $3\,696{,}24$ del depósito anual (porque la razón vale igual para toda la renta). Si en cambio la cuota mensual sube cada mes, con la misma regla de subida de 1 al año, $(I^{(12)}a)^{(12)}_{\overline{10}|}=34{,}466562$ y el valor actual con unidad de 100 dólares por año es $3\,446{,}66$: menos que arriba, porque las primeras cuotas son pequeñas (la tasa anual de pago parte de $100/12$ y solo llega a $100\,k$ al final del año $k$).

El principio general: **si el patrón anual de los pagos es el mismo y solo se reparten en $m$ partes dentro de cada año, el valor se multiplica por $i/i^{(m)}$** (o por $i/d^{(m)}$ si son anticipados). La razón es la misma del [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html).

## Rentas variables continuas: (Īā)ₙ

Cuando el flujo cambia de manera continua, el pago por unidad de tiempo es una función $\rho(t)$ y el valor actual es $\int_0^n\rho(t)\,v^t\,dt$. Dos casos dan fórmula cerrada.

**Definición 8.12** (rentas continuas variables). $(I\bar a)_{\overline{n}|}$ es el valor actual de una renta continua cuya tasa de pago es $k$ durante el año $k$ ($\rho(t)=\lceil t\rceil$, un escalón por año). $(\bar I\bar a)_{\overline{n}|}$ es el de una renta cuya tasa de pago en el instante $t$ es $t$ ($\rho(t)=t$, crece continuamente):

$$
(I\bar a)_{\overline{n}|}=\int_0^n\lceil t\rceil\,v^t\,dt,\qquad(\bar I\bar a)_{\overline{n}|}=\int_0^nt\,v^t\,dt.
$$

**Proposición 8.13** (fórmulas de las rentas variables continuas)

$$
\begin{gathered}
(I\bar a)_{\overline{n}|}=\frac{\ddot a_{\overline{n}|}-nv^n}{\delta},\qquad(\bar I\bar a)_{\overline{n}|}=\frac{\bar a_{\overline{n}|}-nv^n}{\delta},\\[4pt]
(\bar D\bar a)_{\overline{n}|}=\int_0^n(n-t)v^t\,dt=\frac{n-\bar a_{\overline{n}|}}{\delta}.
\end{gathered}\tag{8.8}
$$

La idea: la tasa en escalón vale $k$ durante todo el año $k$, así que se integra año por año; la tasa lineal $t$ se integra por partes; y la tercera fórmula sale de restar la segunda a $n\bar a_{\overline{n}|}$.

**Demostración · [Proposición 8.13](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-prop-ibar).** (1) En el año $k$, $\int_{k-1}^kk\,v^t\,dt=k\,v^{k-1}\cdot\dfrac{1-v}\delta=k\,v^k\,\dfrac i\delta$, y sumando, $(I\bar a)_{\overline{n}|}=\frac i\delta(Ia)_{\overline{n}|}=\dfrac{\ddot a_{\overline{n}|}-nv^n}{\delta}$. (2) Integrando por partes ([Cálculo, cap. 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)) con $u=t$ y $dw=e^{-\delta t}dt$, $w=-e^{-\delta t}/\delta=-v^t/\delta$:

$$
\int_0^nt\,v^t\,dt=\Bigl[-\frac{t\,v^t}\delta\Bigr]_0^n+\frac1\delta\int_0^nv^t\,dt=-\frac{nv^n}\delta+\frac{\bar a_{\overline{n}|}}\delta.
$$

(3) $\int_0^n(n-t)v^t\,dt=n\bar a_{\overline{n}|}-(\bar I\bar a)_{\overline{n}|}=n\,\bar a_{\overline{n}|}-\frac{\bar a_{\overline{n}|}-nv^n}{\delta}$, y con $\bar a_{\overline{n}|}=(1-v^n)/\delta$ resulta $\dfrac{n-\bar a_{\overline{n}|}}{\delta}$ tras simplificar ($n\delta\bar a_{\overline{n}|}=n(1-v^n)$). $\blacksquare$

∎

Con $i=6\,\%$ y $n=10$: $(I\bar a)_{\overline{10}|}=38{,}060512$ y $(\bar I\bar a)_{\overline{10}|}=34{,}234341$, que `scipy.integrate.quad` confirma integrando $t\,v^t$. El escalón da más que la recta porque la tasa $\lceil t\rceil\ge t$. Los dos son límites de las rentas fraccionadas: cuando $m\to\infty$, $i^{(m)}\to\delta$ y $\ddot a^{(m)}_{\overline{n}|}\to\bar a_{\overline{n}|}$, de modo que $(Ia)^{(m)}\to(I\bar a)$ y $(I^{(m)}a)^{(m)}\to(\bar I\bar a)$ (los dos primeros términos del [(8.7)](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#eq:mf08-iam) pasan a los del [(8.8)](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#eq:mf08-ibar)).

*Diagrama: **Dos tasas de pago.** A la izquierda, la tasa en escalón $\lceil t\rceil$ y la recta $t$ durante 5 años. A la derecha, su valor actual por año, $\rho(t)v^t$: el área bajo cada curva es $(I\bar a)$ y $(\bar I\bar a)$. Abajo, las fórmulas y los valores a 10 años y 6 %: la diferencia es $(\ddot a_{\overline{n}|}-\bar a_{\overline{n}|})/\delta=3{,}826171$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-10))

**Ejemplo 8.14** (aporte continuo que sube). Si Emilia pudiera aportar sin interrupción a una tasa de $100\,t$ dólares por año en el instante $t$ (nada al principio, 1 000 por año al final del décimo año), el valor actual sería $100\,(\bar I\bar a)_{\overline{10}|}=3\,423{,}43$ dólares: menos que los depósitos anuales $100,200,\dots,1\,000$ ($3\,696{,}24$), porque el aporte continuo de $100\,t$ entrega en promedio $100\,(k-\tfrac12)$ durante el año $k$.

## Diferencias finitas: los operadores Δ y E y la suma por partes

Los pagos de una renta son una **sucesión** $f(0),f(1),f(2),\dots$ Lo que sigue es un cálculo de sucesiones, análogo discreto al de funciones: la **diferencia** hace de derivada y la **suma** hace de integral. Con ellas se obtiene la **suma por partes** (*summation by parts*), el análogo de la integración por partes.

**Definición 8.15** (los operadores Δ, E y la identidad). Para una sucesión $f$, el **operador de desplazamiento** (*shift operator*) es $Ef(k)=f(k+1)$ y el **operador de diferencia** (*forward difference operator*) es $\Delta f(k)=f(k+1)-f(k)$. La **identidad** es $1\cdot f=f$. Los operadores se componen: $\Delta^2f=\Delta(\Delta f)$, $E^2f(k)=f(k+2)$.

**Proposición 8.16** (propiedades de Δ y E). (a) $E=1+\Delta$. (b) $\Delta$ y $E$ son lineales y conmutan. (c) $\Delta^nf(k)=\sum_{r=0}^n(-1)^{n-r}\binom nr f(k+r)$. (d) **Fórmula de Newton**: $f(k)=\sum_{r=0}^k\binom kr\Delta^rf(0)$. (e) Suma telescópica: $\sum_{k=a}^{b-1}\Delta f(k)=f(b)-f(a)$. (f) Regla del producto: $\Delta(fg)(k)=f(k+1)\Delta g(k)+g(k)\Delta f(k)$.

La idea: $E$ y $\Delta$ son desplazar y restar, y el binomio de Newton vale para operadores que conmutan; todo sale de $E=1+\Delta$.

**Demostración · [Proposición 8.16](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-prop-delta).** (a) $(1+\Delta)f(k)=f(k)+f(k+1)-f(k)=f(k+1)$. (b) La linealidad es la de la suma, y $\Delta Ef(k)=f(k+2)-f(k+1)=E\Delta f(k)$. (c) Como $E$ y $1$ conmutan, el binomio de Newton vale para $(E-1)^n$: $\Delta^n=(E-1)^n=\sum_r\binom nr(-1)^{n-r}E^r$, y $E^rf(k)=f(k+r)$. (d) $f(k)=E^kf(0)=(1+\Delta)^kf(0)=\sum_r\binom kr\Delta^rf(0)$, de nuevo por el binomio. (e) Los términos $f(k+1)-f(k)$ se cancelan de dos en dos, y queda $f(b)-f(a)$. (f) $f(k+1)g(k+1)-f(k)g(k)=f(k+1)[g(k+1)-g(k)]+g(k)[f(k+1)-f(k)]$. $\blacksquare$

∎

*Diagrama: **Los operadores sobre una sucesión.** Arriba, una sucesión de seis valores: $E$ lleva cada $f(k)$ a $f(k+1)$ y $\Delta$ es la diferencia entre dos vecinos; de ahí $E=1+\Delta$. Abajo, la tabla de reglas que se usan en todo el capítulo: la diferencia de una exponencial, de $v^k$, de un factorial descendente y de un producto, y la suma telescópica.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-7))

Dos sucesiones juegan el papel de $e^x$ y de $x^r$:

**Proposición 8.17** (diferencias de las sucesiones básicas). (a) $\Delta c^k=(c-1)c^k$; en particular $\Delta v^k=-d\,v^k$. (b) Con el **factorial descendente** (*falling factorial*) $k^{(r)}=k(k-1)\cdots(k-r+1)$, $\Delta k^{(r)}=r\,k^{(r-1)}$. (c) Todo polinomio de grado $r$ tiene $\Delta^rf$ constante y $\Delta^{r+1}f=0$.

La idea: la diferencia de $c^k$ y de $k^{(r)}$ sale de factorizar; para (c) se usa que $k^{(r)}$ tiene grado exacto $r$ y que $\Delta$ lo baja a $r-1$.

**Demostración · [Proposición 8.17](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-prop-reglas).** (a) $c^{k+1}-c^k=(c-1)c^k$; con $c=v$, $v-1=-(1-v)=-d$. (b) $(k+1)^{(r)}=(k+1)\,k^{(r-1)}$ y $k^{(r)}=k^{(r-1)}(k-r+1)$, así que $\Delta k^{(r)}=k^{(r-1)}[(k+1)-(k-r+1)]=r\,k^{(r-1)}$. (c) Los $k^{(r)}$ para $r=0,\dots,\deg f$ forman una base de los polinomios: $k^{(r)}$ tiene grado exacto $r$ (su coeficiente principal es 1), así que la matriz que expresa $1,k^{(1)},\dots,k^{(r)}$ en las potencias $1,k,\dots,k^{r}$ es triangular con unos en la diagonal y, por tanto, invertible. $\Delta$ baja un grado cada vez y la diferencia de orden $r$ de $k^{(r)}$ es $r!$, constante. $\blacksquare$

∎

*Diagrama: **La tabla de diferencias.** Para $f(k)=k^2$, con $k=0,\dots,5$: valores $0,1,4,9,16,25$; primeras diferencias $1,3,5,7,9$; segundas, todas 2; terceras, 0. Es la señal de un polinomio de grado 2. La diagonal izquierda $(0,1,2,0)$ reconstruye $k^2=k+2\binom k2$ por la fórmula de Newton.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-6))

El resultado que usan todas las rentas variables es el análogo de la integración por partes.

**Teorema 8.18** (suma por partes)

$$
\sum_{k=a}^{b-1}f(k)\,\Delta g(k)=f(b)g(b)-f(a)g(a)-\sum_{k=a}^{b-1}g(k+1)\,\Delta f(k).\tag{8.9}
$$

**Demostración · [Teorema 8.18](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-teo-partes).** De la regla del producto, $f(k+1)g(k+1)-f(k)g(k)=f(k)\Delta g(k)+g(k+1)\Delta f(k)$ (se reordena $f(k+1)g(k+1)-f(k)g(k)=f(k)[g(k+1)-g(k)]+g(k+1)[f(k+1)-f(k)]$). Se suma de $k=a$ a $b-1$: el lado izquierdo es telescópico y vale $f(b)g(b)-f(a)g(a)$. Se pasa la segunda suma del lado derecho al izquierdo. $\blacksquare$

∎

*Diagrama: **La suma por partes en áreas.** Los puntos $(g(k),f(k))$ forman una escalera. Las franjas verticales azules suman $\sum f(k)\Delta g(k)$ y las horizontales naranja suman $\sum g(k+1)\Delta f(k)$. Juntas cubren el rectángulo de $f(b)g(b)$ menos el rectángulo inicial $f(a)g(a)$: esa es la identidad, y es la integración por partes de $\int f\,dg$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-8))

El paralelismo con el cálculo es casi una traducción:

| Cálculo | Diferencias finitas |
|---|---|
| $D=d/dx$ | $\Delta$ |
| $x^r$, con $D\,x^r=rx^{r-1}$ | $k^{(r)}$, con $\Delta k^{(r)}=rk^{(r-1)}$ |
| $e^{ax}$, con $D\,e^{ax}=ae^{ax}$ | $c^k$, con $\Delta c^k=(c-1)c^k$ |
| $\int_a^bDf=f(b)-f(a)$ | $\sum_{k=a}^{b-1}\Delta f(k)=f(b)-f(a)$ |
| $\int f\,dg=fg-\int g\,df$ | suma por partes |
| Taylor: $f(x)=\sum f^{(r)}(0)x^r/r!$ | Newton: $f(k)=\sum\Delta^rf(0)\binom kr$ |

> **Laboratorio interactivo: Operadores Δ y E: aplícalos a una sucesión que escribes y mira formarse la tabla de diferencias**
>
> Escribe una sucesión (por ejemplo, los pagos de una renta) o elige una de las de ejemplo, y mueve $k$. La página arma la tabla de diferencias hasta el orden que alcance, dibuja los puntos y el polinomio de Newton que pasa por ellos, y muestra $Ef(k)$, $\Delta f(k)$ y que $E=1+\Delta$ con los números. Si alguna diferencia se anula, te dice el grado del polinomio. Con $k^2$ ves las segundas diferencias constantes; con $v^k$, que $\Delta$ es multiplicar por $-d$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-lab-4

## Calcular rentas variables con diferencias finitas (demostración de (Ia)ₙ)

La suma por partes explica por qué las fórmulas de las secciones anteriores tienen la forma que tienen. Para $(Ia)_{\overline{n}|}=\sum_{k=1}^nkv^k$ se escoge qué factor se «deriva» (el que baja de grado, $k$) y cuál se «integra» (el exponencial $v^k$).

**Demostración · [Teorema 8.3](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-teo-ia).** **Segunda demostración de $(Ia)_{\overline{n}|}$, con $\Delta$ y $E$.** Sea $f(k)=k$, de modo que $\Delta f(k)=1$, y sea $g(k)=-v^k/d$, que cumple $\Delta g(k)=-\frac{v^{k+1}-v^k}d=\frac{v^k(1-v)}d=v^k$, pues $\Delta v^k=-dv^k$. Entonces, con $a=1$ y $b=n+1$ en el [Teorema 8.18](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-teo-partes),

$$
\sum_{k=1}^nk\,v^k=\bigl[(n+1)g(n+1)-g(1)\bigr]-\sum_{k=1}^ng(k+1)\cdot1=\frac{v-(n+1)v^{n+1}}d+\frac vd\sum_{k=1}^nv^k.
$$

Como $d=iv$, $\dfrac vd=\dfrac1i$ y $\dfrac{v^{n+1}}d=\dfrac{v^n}i$, y como $\sum_{k=1}^nv^k=a_{\overline{n}|}$,

$$
(Ia)_{\overline{n}|}=\frac{1-(n+1)v^n+a_{\overline{n}|}}i=\frac{\ddot a_{\overline{n}|}-nv^n}i,
$$

porque $\ddot a_{\overline{n}|}=1+a_{\overline{n}|}-v^n$ (se cambia el primer pago de la vencida al instante 0 y se quita el último). $\blacksquare$

∎

> **Laboratorio interactivo: Suma por partes: mira cómo la fórmula de (Ia)ₙ se arma paso a paso**
>
> Elige la demostración (por rebanadas o por partes con $\Delta$ y $E$) y avanza con «Siguiente paso». Por rebanadas: la escalera de pagos, su corte en $n$ capas de rentas de 1, el valor de cada capa y la suma. Por partes: los términos $k\,v^k$, la elección $f(k)=k$ y $\Delta g=v^k$, la frontera y el resto. En cada paso la lectura compara la suma directa con $(\ddot a_{\overline{n}|}-nv^n)/i$. Con $n=10$ y $i=6\,\%$ llegan a $36{,}962408$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-lab-2

El método sirve para pagos que son un polinomio en $k$. Cada vez que se aplica, baja un grado.

**Ejemplo 8.19** (pagos que crecen como k²). Los pagos $k^2$ en el año $k$ suman $\sum_{k=1}^nk^2v^k$. Se escribe $k^2=k^{(2)}+k$, con $k^{(2)}=k(k-1)$, y se aplica la suma por partes a $k^{(2)}$ con $\Delta k^{(2)}=2k$ y el mismo $g$:

$$
\sum_{k=1}^nk(k-1)v^k=\frac{-(n+1)n\,v^{n+1}}d+\frac vd\sum_{k=1}^n2k\,v^k=\frac{2\,(Ia)_{\overline{n}|}-n(n+1)\,v^n}{i},
$$

pues $f(1)=1\cdot0=0$ y no hay término de frontera inferior. Con $n=10$ e $i=6\,\%$: $\dfrac{2\cdot36{,}962408-110\cdot0{,}558395}{0{,}06}=208{,}3565$, y sumando $(Ia)_{\overline{10}|}=36{,}9624$ se obtiene $\sum k^2v^k=245{,}3189$.

*Diagrama: **Qué fórmula uso.** Según cómo varían los pagos: aritmética, que lleva a $(Ia)$ y $(Da)$; geométrica, que lleva a la tasa ajustada; o cualquier otra, que se resuelve con la suma por partes. Si además los pagos se fraccionan en $m$ partes o son continuos, se cambia $i$ por $i^{(m)}$ o por $\delta$ en el denominador.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#08-diagrama-9))

### Práctica (en la terminal): Deducir (Ia)ₙ con SymPy

Vas a pedirle a SymPy que sume $\sum k\,v^k$ de forma simbólica, que la simplifique con $v=1/(1+i)$, que la compare con la fórmula del capítulo y que calcule los valores de Emilia. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `renta_creciente.py` dentro de `matematica-financiera`.

```
"""Deduce (Ia)_n con SymPy y la compara con la fórmula del capítulo.

Uso: python renta_creciente.py
"""
import sympy as sp
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt

k, n = sp.symbols("k n", positive=True, integer=True)
v, i = sp.symbols("v i", positive=True)

# 1. La suma Σ k v^k con SymPy
suma = sp.summation(k * v**k, (k, 1, n))
print("summation:", suma)
Ia = sp.simplify(suma.subs(v, 1 / (1 + i)))
print("(Ia)_n con v = 1/(1+i):", Ia)

# 2. La fórmula del capítulo: (ä_n - n v^n)/i, con ä_n = (1 - v^n)/d y d = i v
vv = 1 / (1 + i)
a_dd = (1 - vv**n) / (i * vv)
capitulo = (a_dd - n * vv**n) / i
print("diferencia con la fórmula del capítulo:", sp.simplify(Ia - capitulo))

# 3. Valores numéricos al 6 % y n = 10
val = Ia.subs({i: sp.Rational(6, 100), n: 10})
print("(Ia)_10 =", float(val))
print("(Da)_10 =", float((10 - (1 - (1 / 1.06) ** 10) / 0.06) / 0.06))

# 4. Los depósitos de Emilia 100, 200, ..., 1 000 con numpy-financial
# (convención de signos de flujo de caja: lo que se paga es negativo)
flujos = [0] + [-100 * t for t in range(1, 11)]
print("VAN de los depósitos:", round(float(npf.npv(0.06, flujos)), 2))

# 5. Figura: la suma crece con n y tiende a la perpetuidad 1/(i d)
ns = np.arange(1, 31)
y = [float(Ia.subs({i: sp.Rational(6, 100), n: int(m)})) for m in ns]
plt.figure(figsize=(7, 4.2))
plt.plot(ns, y, "o-")
plt.axhline(1 / (0.06 * (0.06 / 1.06)), color="gray", linestyle="--", label="perpetuidad 1/(i d)")
plt.xlabel("n")
plt.ylabel("(Ia)_n")
plt.title("Valor actual de pagos 1, 2, ..., n al 6 %")
plt.legend()
plt.tight_layout()
plt.savefig("renta_creciente.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python renta_creciente.py
```

3. Mira la terminal y la figura `renta_creciente.png`.

**Qué observar:** `summation` devuelve una rama `Piecewise`: para $v=1$ la suma es $n(n+1)/2$, y para $v\neq1$ es $v\,(nv^{n+1}-nv^n-v^n+1)/(v-1)^2$, que con $v=1/(1+i)$ se simplifica a una fracción con $(i+1)^n$. La diferencia con $(\ddot a_{\overline{n}|}-nv^n)/i$ da exactamente 0: es la misma fórmula escrita de otra manera. Los valores son $(Ia)_{\overline{10}|}=36{,}962408$ y $(Da)_{\overline{10}|}=43{,}998549$. `npf.npv` da $-3\,696{,}24$ (negativo, porque son pagos de Emilia), igual a $100\,(Ia)_{\overline{10}|}$ con el signo cambiado. En la figura, $(Ia)_{\overline{n}|}$ crece sin pasarse de la perpetuidad $1/(id)=294{,}44$.

> **En la práctica.** **Cuotas que crecen y flujos que se reajustan.** Las cuotas de algunos créditos hipotecarios crecen por diseño en los primeros años (hipotecas de pago graduado) y los planes de ahorro programado reajustan el aporte con la inflación o el ingreso: ambos son rentas aritméticas o geométricas y el core bancario las calcula con la tasa ajustada. Una hoja de cálculo valora una renta geométrica con `VA(tasa_ajustada; n; -P/(1+g))` y una aritmética con una columna de pagos y `VNA`; en Python, `numpy_financial.npv(tasa, flujos)` suma $\sum f(k)v^k$ para cualquier sucesión, con el primer flujo en $t=0$. El modelo de descuento de dividendos (la perpetuidad geométrica $P/(i-g)$) es la base de la valoración de acciones; la regla de «crecimiento perpetuo» de los modelos de flujo de caja descontado usa la misma fórmula con $g$ menor que la tasa. Y las diferencias finitas están por debajo de los esquemas numéricos para ecuaciones diferenciales, de los filtros digitales (la diferencia es el filtro más simple) y de la contabilidad de series de tiempo: cada vez que se calcula la «variación de un período a otro», se aplica $\Delta$.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Emilia deposita $200$ dólares al final del primer año y sube $50$ cada año durante 10 años, con la tasa del 6 %. Calcula el valor actual y el valor final con la [(8.3)](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#eq:mf08-aritmetica).

**Pista.** $a_{\overline{10}|}=7{,}360087$ y $nv^n=10\cdot0{,}558395$.

**Solución.** $\text{VA}=200\cdot7{,}360087+50\cdot\dfrac{7{,}360087-5{,}583948}{0{,}06}=1\,472{,}02+1\,480{,}12=2\,952{,}13$ dólares, y $\text{VF}=2\,952{,}13\cdot1{,}06^{10}=5\,286{,}82$. Es la suma de la renta constante de 200 y la creciente $50,100,\dots,450$ (que vale $50\cdot((Ia)_{\overline{10}|}-a_{\overline{10}|})$).

**Ejercicio 8.2** ★☆☆. Demuestra con capas que $(Da)_{\overline{n}|}=(n-a_{\overline{n}|})/i$ y calcula el valor actual de los depósitos $500,400,300,200,100$ al 6 %.

**Pista.** Escribe $500,\dots,100$ como $100\,(Da)_{\overline{5}|}$ y usa $a_{\overline{5}|}=4{,}212364$.

**Solución.** La capa $j$ paga 1 en las fechas $1,\dots,j$ y vale $a_{\overline{j}|}=(1-v^j)/i$; la suma de las capas es $(n-a_{\overline{n}|})/i$ (demostración del [Teorema 8.3](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-teo-ia)). Con $n=5$: $(Da)_{\overline{5}|}=(5-4{,}212364)/0{,}06=13{,}127270$ y $100\,(Da)_{\overline{5}|}=1\,312{,}73$ dólares.

**Ejercicio 8.3** ★★☆. Demuestra que $(Is)_{\overline{n}|}=(\ddot s_{\overline{n}|}-n)/i$ y calcula el valor final de los depósitos $100,200,\dots,1\,000$ de Emilia.

**Pista.** $(Is)=(1+i)^n(Ia)$ y $(1+i)^n\ddot a_{\overline{n}|}=\ddot s_{\overline{n}|}$.

**Solución.** $(1+i)^n\dfrac{\ddot a_{\overline{n}|}-nv^n}{i}=\dfrac{\ddot s_{\overline{n}|}-n}{i}$. Con $\ddot s_{\overline{10}|}=13{,}971643$ el cálculo da $(13{,}971643-10)/0{,}06=66{,}194$, y $100\cdot66{,}194044=6\,619{,}40$ dólares.

**Ejercicio 8.4** ★★☆. Emilia imagina un aporte perpetuo de $3\,600$ dólares el primer año que se reajusta $3\,\%$ cada año, con la tasa del 6 %. Calcula su valor actual con la fórmula de la perpetuidad y demuestra esa fórmula desde la tasa ajustada.

**Pista.** $\text{VA}=\frac P{1+g}\,a_{\overline{\infty}|i'}$ y $a_{\overline{\infty}|i'}=1/i'$.

**Solución.** $\dfrac P{1+g}\cdot\dfrac1{i'}=\dfrac P{1+g}\cdot\dfrac{1+g}{i-g}=\dfrac P{i-g}=\dfrac{3\,600}{0{,}03}=120\,000$ dólares (la serie converge porque $i'>0$ si $g<i$). Es el doble del valor de la perpetuidad sin reajuste, $60\,000$.

**Ejercicio 8.5** ★★☆. Demuestra la regla del producto $\Delta(fg)=Ef\,\Delta g+g\,\Delta f$ y úsala para calcular $\Delta(k\,v^k)$. Comprueba con $k=3$ e $i=6\,\%$.

**Pista.** $\Delta(k\,v^k)=(k+1)\Delta v^k+v^k\Delta k$, y $\Delta v^k=-dv^k$.

**Solución.** $\Delta(kv^k)=(k+1)(-d\,v^k)+v^k\cdot1=v^k(1-d(k+1))$. Con $k=3$: $v^3=0{,}839619$ y $d=0{,}056604$, así que $\Delta(3v^3)=0{,}839619\,(1-0{,}226415)=0{,}649517$. Directo: $4v^4-3v^3=4\cdot0{,}792094-3\cdot0{,}839619=3{,}168374-2{,}518857=0{,}649517$.

**Ejercicio 8.6** ★★★. Deduce $(Ia)_{\overline{n}|}$ derivando: parte de $\sum_{k=1}^nx^k=\dfrac{x-x^{n+1}}{1-x}$, deriva en $x$, multiplica por $x$ y evalúa en $x=v$.

**Pista.** Si $S(x)=\sum x^k$, entonces $x\,S'(x)=\sum k\,x^k$. Deriva el cociente.

**Solución.** $S'(x)=\dfrac{(1-(n+1)x^n)(1-x)+(x-x^{n+1})}{(1-x)^2}=\dfrac{1-(n+1)x^n+nx^{n+1}}{(1-x)^2}$, así que $\sum kx^k=\dfrac{x\,[1-(n+1)x^n+nx^{n+1}]}{(1-x)^2}$. Con $x=v$, $1-v=d=iv$ y el denominador es $i^2v^2$; queda $\dfrac{1-(n+1)v^n+nv^{n+1}}{i^2v}$. Por otro lado, $(\ddot a_{\overline{n}|}-nv^n)/i=\dfrac{1-v^n-n\,iv\cdot v^n}{i^2v}$ y $iv=1-v$ da el mismo numerador, $1-(n+1)v^n+nv^{n+1}$. $\blacksquare$ (La suma de potencias se deriva término a término porque es finita.)

**Ejercicio 8.7** ★★☆. Un aporte continuo de $100\,t$ dólares por año en el instante $t$, durante 10 años al 6 % efectivo, ¿cuánto vale hoy? Demuestra además la fórmula $(\bar I\bar a)_{\overline{n}|}=(\bar a_{\overline{n}|}-nv^n)/\delta$.

**Pista.** Integra por partes con $u=t$ y $dw=v^t\,dt$.

**Solución.** La demostración está en la [Proposición 8.13](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-prop-ibar). Con $\delta=0{,}058269$, $\bar a_{\overline{10}|}=7{,}578745$ y $10v^{10}=5{,}583948$ se obtiene $(\bar I\bar a)_{\overline{10}|}=(7{,}578745-5{,}583948)/0{,}058269=34{,}234341$, y el aporte vale $3\,423{,}43$ dólares.

**Ejercicio 8.8** ★★★. Demuestra con la suma por partes que $\sum_{k=1}^nk(k-1)v^k=\dfrac{2(Ia)_{\overline{n}|}-n(n+1)v^n}{i}$ y calcula $\sum_{k=1}^{10}k^2v^k$ al 6 %.

**Pista.** Toma $f(k)=k(k-1)=k^{(2)}$, con $\Delta f(k)=2k$, y $g(k)=-v^k/d$ como en la demostración de $(Ia)$.

**Solución.** $\sum f\Delta g=[(n+1)n\,g(n+1)-f(1)g(1)]-\sum g(k+1)\cdot2k$, con $f(1)=0$. Como $g(n+1)=-v^{n+1}/d$ y $-g(k+1)=v^{k+1}/d$, queda $-\dfrac{n(n+1)v^{n+1}}d+\dfrac{2v}d\sum kv^k=\dfrac{2(Ia)-n(n+1)v^n}i$. Con $n=10$, $i=6\,\%$: $\dfrac{73{,}924817-61{,}423}{0{,}06}=208{,}3565$, y $\sum k^2v^k=208{,}3565+36{,}9624=245{,}3189$.

**Ejercicio 8.9** ★★☆. Emilia deposita $100\,k$ dólares en el año $k$, pero en 12 cuotas mensuales iguales. Calcula el valor actual con la [Proposición 8.10](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html#mf08-prop-iam) y explica por qué es $1{,}027211$ veces el del depósito anual.

**Pista.** $(Ia)^{(12)}_{\overline{10}|}=(\ddot a_{\overline{10}|}-10v^{10})/i^{(12)}$ con $i^{(12)}=0{,}058411$.

**Solución.** $(7{,}801692-5{,}583948)/0{,}058411=37{,}968181$ y $100\cdot37{,}968181=3\,796{,}82$ dólares. Es $\frac i{i^{(12)}}\cdot3\,696{,}24=1{,}027211\cdot3\,696{,}24=3\,796{,}82$: cada año, las 12 cuotas valen $\frac i{i^{(12)}}$ veces el pago único del fin de año, y esa razón no depende del año ni de $k$.

## Con la IA

### Prompt para la IA: Revisa mi renta creciente

```
Te voy a dar una renta cuyos pagos suben una cantidad fija o un porcentaje fijo. Dime si es aritmética o geométrica, qué fórmula corresponde y si el primer pago está al final o al comienzo del año. Después calcula su valor actual con la fórmula y con la suma pago a pago, y señala el primer paso donde nuestros números se separan.
```

### Prompt para la IA: Suma por partes con otro ejemplo

```
Explícame la suma por partes con un ejemplo distinto de $\sum k\,v^k$, por ejemplo $\sum k\,2^k$. Pídeme que yo elija $f$ y $g$ antes de seguir, y corrígeme si escojo $\Delta g=k$ en lugar de $\Delta g=2^k$. Muéstrame la analogía con la integración por partes del curso de Cálculo.
```

## La idea clave

Una renta cuyos pagos crecen una cantidad fija se corta en capas de rentas constantes y vale $(Ia)_{\overline{n}|}=(\ddot a_{\overline{n}|}-nv^n)/i$; una cuyos pagos crecen un porcentaje fijo es una renta constante a la tasa ajustada $i'=(i-g)/(1+g)$, con perpetuidad $P/(i-g)$ mientras $g<i$. Fraccionar los pagos cambia $i$ por $i^{(m)}$ en el denominador, y hacerlos continuos lo cambia por $\delta$. Debajo de todo hay un cálculo de sucesiones: $\Delta$ es la derivada, la suma es la integral, $\Delta v^k=-dv^k$ y $k^{(r)}$ hace de $x^r$. **Una renta variable se reduce a rentas constantes con la suma por partes, como una integral por partes discreta.**

## Pruébate

### Pruébate

- **¿Cuánto vale hoy el plan de Emilia con depósitos $100,200,\dots,1\,000$ al 6 %?**
  Respuesta: $100\,(Ia)_{\overline{10}|}=3\,696{,}24$ dólares.
- **¿Qué fórmula da $(Ia)_{\overline{n}|}$ y cómo se prueba?**
  Respuesta: $(\ddot a_{\overline{n}|}-nv^n)/i$; cortando la escalera de pagos en $n$ rentas de 1 que empiezan en años distintos.
- **¿Por qué $(Ia)+(Da)=(n+1)a_{\overline{n}|}$?**
  Respuesta: Porque en cada fecha $k$ los dos pagos suman $k+(n+1-k)=n+1$.
- **¿Cuál es la tasa ajustada de una renta geométrica y qué pasa si $g=i$?**
  Respuesta: $i'=(i-g)/(1+g)$; si $g=i$, $i'=0$ y la renta vale $nP/(1+i)$.
- **¿Qué fórmula tiene la perpetuidad geométrica y cuándo existe?**
  Respuesta: $P/(i-g)$, solo si $g<i$.
- **¿Qué es el operador $E$ y qué relación tiene con $\Delta$?**
  Respuesta: $Ef(k)=f(k+1)$ y $E=1+\Delta$.
- **¿Qué dice la suma por partes?**
  Respuesta: $\sum f\,\Delta g=[fg]-\sum g(k+1)\Delta f$: la integración por partes de las sumas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una hipoteca de pago graduado y por qué la amortización negativa puede hacer que la deuda crezca al principio?
   Pista: busca «graduated payment mortgage negative amortization».
2. ¿Qué dicen las fórmulas de Faulhaber sobre la suma de las potencias $1^r+2^r+\dots+n^r$ y qué relación tienen con los números de Bernoulli?
   Pista: busca «Faulhaber's formula Bernoulli numbers sums of powers».
3. ¿Cómo se calcula el precio de una acción con el modelo de Gordon cuando la tasa de crecimiento cambia por etapas?
   Pista: busca «two-stage dividend discount model».
4. ¿Qué es la transformada Z y por qué convierte la diferencia $\Delta$ en una multiplicación?
   Pista: busca «Z-transform difference equation».
5. ¿Qué relación hay entre las diferencias finitas y las derivadas numéricas que usan las hojas de cálculo y la ciencia de datos?
   Pista: busca «finite difference approximation derivative forward central».

## Para saber más

### Para saber más

- [Finite difference](https://en.wikipedia.org/wiki/Finite_difference) · diferencias finitas, la fórmula de Newton y el paralelismo con el cálculo, en inglés
- [Summation by parts](https://en.wikipedia.org/wiki/Summation_by_parts) · la fórmula de Abel y su relación con la integración por partes, en inglés
- [Gordon growth model](https://en.wikipedia.org/wiki/Gordon_growth_model) · la perpetuidad geométrica aplicada a una acción, en inglés
- [Annuity](https://en.wikipedia.org/wiki/Annuity) · rentas constantes y variables con la notación actuarial, en inglés
- [SymPy: sumas y productos](https://docs.sympy.org/latest/modules/concrete.html) · summation y el resto de las herramientas para sumas simbólicas, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · npv, pv y fv con la convención de signos de flujo de caja, en inglés

---

# Sistemas de amortización

*Un préstamo se paga con cuotas, y cada cuota hace dos cosas: paga el interés que la deuda generó y, con lo que sobra, reduce la deuda. El **sistema de amortización** es la regla que fija cuánto se paga en cada fecha. Este capítulo parte del saldo, el interés y la amortización de cada período, y construye los cuatro sistemas clásicos: la cuota nivelada o francesa, el capital constante o alemán, la cuota que crece en progresión aritmética y el fondo de amortización. Demuestra que el saldo se puede calcular mirando hacia adelante o hacia atrás con el mismo resultado, arma el cuadro de amortización y decide qué pasa con un abono extraordinario. Todo con la hipoteca de Emilia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí el curso valoró flujos sueltos y rentas completas. Un préstamo es una renta vista desde el lado del que debe: el banco entrega hoy un capital y recibe una serie de cuotas. El [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html) dio el valor actual de una renta constante y el [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html), el de las que crecen; este capítulo les pone una pregunta distinta: en cada cuota, ¿cuánto de lo que se paga es interés y cuánto reduce la deuda? De la respuesta depende cuánto se debe en cada fecha, y eso decide qué pasa si el deudor abona de más, vende la casa o cambia de banco.

**Observación 9.1** (Las finanzas de Emilia). Emilia Tobar, la diseñadora independiente que recorre el curso, quiere comprar un apartamento. Banco Ejemplo le presta **US$ 120 000** al **9 % nominal convertible mensualmente** (*nominal rate compounded monthly*) a **20 años**, en 240 cuotas mensuales, con el sistema francés y a partir del 1 de abril de 2027. La tasa mensual es $j=0{,}09/12=0{,}0075$. Todo el capítulo mira esta hipoteca, y un préstamo pequeño de US$ 10 000 al 10 % en cinco años para ver el cuadro completo.

## Saldo, interés y amortización en cada período

> **Imagínalo así.** Una deuda es una cubeta que se llena sola: cada período el nivel sube un poco, lo que cobra el prestamista por tener su dinero ocupado. La cuota es un balde que se saca. La primera parte del balde se va en tapar lo que la cubeta subió; solo lo que sobra baja el nivel. Si el balde es muy chico, el nivel no baja: la cubeta se llena más rápido de lo que se vacía.

**Definición 9.2** (saldo, interés y amortización). Un préstamo de $S_0$ se paga con cuotas $c_1,\dots,c_n$ al final de cada período, a la tasa efectiva $i$ por período. Se define, para $k=1,\dots,n$:

- el **saldo** (*outstanding balance*) $S_k$, lo que se debe justo después de pagar la cuota $k$, con $S_0$ lo prestado;
- el **interés** del período (*interest*) $I_k=i\,S_{k-1}$, lo que genera el saldo vigente;
- la **amortización de capital** (*principal repayment*) $Q_k=c_k-I_k$, la parte de la cuota que reduce la deuda;

y el saldo cumple la **recurrencia**

$$
S_k=S_{k-1}(1+i)-c_k=S_{k-1}-Q_k.\tag{9.1}
$$

*Diagrama: **Anatomía de un período.** El saldo $S_{k-1}$ genera el interés $I_k=iS_{k-1}$, y la cuota $c_k$ se reparte: primero cubre el interés y lo que sobra, $Q_k$, baja el saldo. Con los números de Emilia en el primer mes: saldo 120 000, interés 900,00, cuota 1 079,67, amortización 179,67, saldo final 119 820,33.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-3))

Un préstamo está **totalmente amortizado** cuando $S_n=0$. La condición no es una regla más: es la ecuación de valor del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html) puesta en el momento del préstamo.

**Proposición 9.3** (el préstamo se cierra cuando las cuotas valen lo prestado). Con la recurrencia [(9.1)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-recurrencia), $S_n=0$ si y solo si

$$
S_0=\sum_{k=1}^{n}c_k\,v^k,\qquad v=(1+i)^{-1},\tag{9.2}
$$

y entonces $\sum_{k=1}^nQ_k=S_0$.

**Demostración · [Proposición 9.3](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#mf09-prop-cierre).** Multiplica la recurrencia por $v^k$: $S_kv^k=S_{k-1}v^{k-1}-c_kv^k$. Sumando de $k=1$ a $n$ se cancelan los términos del medio, y queda $S_nv^n=S_0-\sum_{k=1}^nc_kv^k$. Entonces $S_n=0$ equivale a [(9.2)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-cierre). Para la segunda afirmación, $S_n=S_0-\sum Q_k$ por la segunda forma de la recurrencia, así que $S_n=0$ equivale a $\sum Q_k=S_0$. $\blacksquare$

∎

Hay una consecuencia útil: **cualquier** lista de cuotas cuyo valor actual sea $S_0$ amortiza el préstamo. Los sistemas de este capítulo son cuatro formas de elegir esa lista.

*Diagrama: **La escalera de saldos.** El préstamo pequeño de US$ 10 000 al 10 % en cinco años con cuota nivelada. El saldo baja en cada fecha un escalón igual a la amortización $Q_k$ de la cuota: 1 637,97; 1 801,77; 1 981,95; 2 180,14 y 2 398,16. Los escalones crecen: se amortiza cada año más capital que el anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-1))

## Cuota financiera nivelada (sistema francés)

El sistema **francés** (*level-payment* o *annuity loan*, también «cuota nivelada») fija todas las cuotas iguales. Es el de las hipotecas, los créditos de consumo y la mayoría de los simuladores de la banca en línea. Por [(9.2)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-cierre) y el [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html),

$$
c=\frac{S_0}{a_{\overline{n}|}},\qquad a_{\overline{n}|}=\frac{1-v^n}{i}.\tag{9.3}
$$

**Ejemplo 9.4** (la cuota de la hipoteca). Con $j=0{,}0075$ y $n=240$: $a_{\overline{240}|}=(1-1{,}0075^{-240})/0{,}0075=111{,}144954$, y la cuota es $c=120\,000/111{,}144954=1\,079{,}67$. En 240 cuotas Emilia paga $240\cdot1\,079{,}67=259\,121{,}08$, de los cuales $139\,121{,}08$ son intereses: el banco cobra, en intereses, un 116 % de lo prestado.

La forma de las cuotas es lo interesante. El interés es $I_1=0{,}0075\cdot120\,000=900{,}00$ y la amortización es $Q_1=1\,079{,}67-900{,}00=179{,}67$: de la primera cuota, solo el 16,6 % baja la deuda. Y cada amortización siguiente es un 0,75 % mayor que la anterior.

**Teorema 9.5** (el cuadro del sistema francés). Con cuota constante $c=S_0/a_{\overline{n}|}$ se cumple, para $k=1,\dots,n$:

(a) $Q_1=c\,v^n$ y $Q_{k+1}=Q_k(1+i)$, es decir, $Q_k=c\,v^{\,n-k+1}$.

(b) $I_k=c\,(1-v^{\,n-k+1})$.

(c) $S_k=c\,a_{\overline{n-k}|}$.

(d) Los intereses totales son $nc-S_0$.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#mf09-teo-frances).** (a) $Q_1=c-iS_0=c-ic\,a_{\overline{n}|}=c-c(1-v^n)=c\,v^n$, porque $i\,a_{\overline{n}|}=1-v^n$. Para el paso, $I_{k+1}=iS_k=i(S_{k-1}-Q_k)=I_k-iQ_k$, y como la cuota es constante, $Q_{k+1}=c-I_{k+1}=c-I_k+iQ_k=Q_k+iQ_k$. Por inducción, $Q_k=Q_1(1+i)^{k-1}=c\,v^n(1+i)^{k-1}=c\,v^{n-k+1}$.

(b) $I_k=c-Q_k=c(1-v^{n-k+1})$.

(c) Las amortizaciones hasta $k$ son una suma geométrica: $\sum_{m=1}^kQ_m=c\,v^n\sum_{m=1}^k(1+i)^{m-1}=c\,v^n\,s_{\overline{k}|}$. Entonces $S_k=S_0-c\,v^ns_{\overline{k}|}$. Como $v^n s_{\overline{k}|}=v^n\frac{(1+i)^k-1}{i}=\frac{v^{n-k}-v^n}{i}$ y $S_0=c\,\frac{1-v^n}{i}$, resulta $S_k=c\,\frac{1-v^{n-k}}{i}=c\,a_{\overline{n-k}|}$.

(d) Suma de $I_k=c-Q_k$ sobre $k$, con $\sum Q_k=S_0$. $\blacksquare$

∎

**Ejemplo 9.6** (la cuota 60 de la hipoteca). Con el teorema: $Q_{60}=1\,079{,}67\cdot1{,}0075^{-181}=279{,}21$ e $I_{60}=1\,079{,}67-279{,}21=800{,}46$. El saldo tras 60 cuotas, cinco años, es $S_{60}=c\,a_{\overline{180}|}=1\,079{,}67\cdot98{,}593409=106\,448{,}46$: Emilia ha pagado $64\,780{,}27$ y apenas ha reducido la deuda en $13\,551{,}54$, el 11,3 %. En la mitad del plazo, $S_{120}=c\,a_{\overline{120}|}=85\,231{,}07$.

*Diagrama: **Interés y capital en cada cuota.** Las 240 cuotas de la hipoteca de Emilia, apiladas: la altura total es siempre 1 079,67, el capital crece geométricamente y el interés cae. Recién en la cuota 149, a los 12 años y 5 meses, la amortización supera al interés.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-2))

La tasa de la hipoteca es nominal. Su equivalente efectivo anual es $(1+0{,}0075)^{12}-1=9{,}3807\,\%$, que es lo que Emilia paga en realidad si se mira cada año ([cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html)).

> **Laboratorio interactivo: Mueve tasa, plazo y sistema y mira el cuadro de amortización y el reparto entre interés y capital en cada cuota**
>
> El préstamo es siempre de US$ 120 000, con cuotas mensuales. Elige el sistema, la tasa nominal y el plazo; en la progresión aritmética mueve también la razón $d$. Cada barra es una cuota: abajo el capital, arriba el interés. Con el francés, 9 % y 20 años aparece la hipoteca de Emilia: cuota 1 079,67, primera cuota con 900,00 de interés y 179,67 de capital, intereses totales 139 121,08. El deslizador de $k$ mueve una línea y la lectura da el renglón de esa cuota del cuadro. Baja el plazo a 10 años: la cuota sube a 1 520,11 y los intereses bajan a 62 413,11.
>
> Préstamo fijo de US$ 120 000, cuotas mensuales. Con el sistema francés y 9 % nominal a 20 años sale la hipoteca de Emilia.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-lab-1

## Cuota variable con amortización constante (sistema alemán)

El sistema **alemán** (*constant principal repayment*) fija la amortización: $Q_k=S_0/n$ en cada período. Como el saldo baja siempre lo mismo, es fácil calcularlo todo.

**Proposición 9.7** (el cuadro del sistema alemán). Con $Q_k=S_0/n$: (a) $S_k=S_0\,\dfrac{n-k}{n}$; (b) $I_k=\dfrac{iS_0}{n}(n-k+1)$; (c) $c_k=\dfrac{S_0}{n}\bigl(1+i(n-k+1)\bigr)$, que forman una progresión aritmética decreciente de razón $-iS_0/n$; (d) los intereses totales son $\dfrac{iS_0(n+1)}{2}$.

**Demostración · [Proposición 9.7](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#mf09-prop-aleman).** (a) Es $S_0$ menos $k$ veces $S_0/n$. (b) $I_k=iS_{k-1}=iS_0\frac{n-k+1}{n}$. (c) $c_k=Q_k+I_k$, y $c_{k+1}-c_k=I_{k+1}-I_k=-iS_0/n$. (d) $\sum_{k=1}^n(n-k+1)=\frac{n(n+1)}2$. $\blacksquare$

∎

El préstamo pequeño (US$ 10 000, 10 %, cinco años) da las cuotas 3 000; 2 800; 2 600; 2 400 y 2 200, con la amortización de 2 000 en todas, y los intereses 1 000; 800; 600; 400 y 200, que suman 3 000. Con la fórmula (d): $0{,}1\cdot10\,000\cdot6/2=3\,000$. El francés paga en total 3 189,87 de intereses: **más** que el alemán.

**Ejemplo 9.8** (la hipoteca de Emilia a la alemana). Con $S_0=120\,000$ y 240 cuotas: $Q=500$ al mes. La primera cuota es $500+900=1\,400{,}00$; la última, $500+0{,}0075\cdot500=503{,}75$. Los intereses totales son $0{,}0075\cdot120\,000\cdot241/2=108\,450{,}00$, contra 139 121,08 del francés: 30 671,08 menos. A cambio, la cuota inicial es casi un 30 % más alta, y Emilia necesitaría ingresos para sostenerla desde el primer mes.

¿Por qué el alemán paga menos interés? Porque amortiza capital más temprano: en cada fecha su saldo es menor o igual que el del francés, y el interés es proporcional al saldo. Esa desigualdad se demuestra con la forma del saldo francés, $S^{\text{fr}}_k=S_0\,\dfrac{1-v^{n-k}}{1-v^n}$ (teorema del cuadro francés, parte (c), y ejercicio 6). Como $v^{n-k}=v^n(1+i)^k$ es convexa en $k$, el saldo francés es **cóncavo** en $k$; vale $S_0$ en $k=0$ y $0$ en $k=n$, así que queda por encima de la cuerda que une esos dos puntos, que es justo el saldo alemán $S_0(n-k)/n$. Con saldos alemanes menores o iguales en cada fecha, los intereses $iS_{k-1}$ también lo son, y la suma de intereses del alemán es menor.

## Cuota variable en progresión aritmética

Una persona con ingresos que crecen, como una diseñadora independiente que espera más clientes cada año, puede preferir cuotas bajas al inicio y mayores después. Una forma sencilla es la **progresión aritmética** (*arithmetic progression*): $c_k=c_1+(k-1)d$. Con $d>0$ las cuotas crecen; con $d<0$ decrecen, y el alemán es el caso $d=-iS_0/n$.

**Teorema 9.9** (la cuota inicial de la progresión aritmética). Para que las cuotas $c_k=c_1+(k-1)d$ amorticen $S_0$ en $n$ períodos a la tasa $i$ se necesita

$$
S_0=(c_1-d)\,a_{\overline{n}|}+d\,\frac{\ddot a_{\overline{n}|}-nv^n}{i},\qquad\text{es decir}\qquad c_1=\frac{S_0-d\Bigl(\dfrac{\ddot a_{\overline{n}|}-nv^n}{i}-a_{\overline{n}|}\Bigr)}{a_{\overline{n}|}}.\tag{9.4}
$$

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#mf09-teo-progresion).** Por [(9.2)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-cierre), $S_0=\sum_kc_kv^k=c_1\,a_{\overline{n}|}+d\sum_{k=1}^n(k-1)v^k$. Aparece la renta creciente $(Ia)_{\overline{n}|}=\sum_kk\,v^k$ del [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html), que vale $(\ddot a_{\overline{n}|}-nv^n)/i$. Como $\sum(k-1)v^k=(Ia)_{\overline{n}|}-a_{\overline{n}|}$, queda $S_0=c_1a_{\overline{n}|}+d\bigl((Ia)_{\overline{n}|}-a_{\overline{n}|}\bigr)$, que es la primera igualdad. Despejar $c_1$ da la segunda. $\blacksquare$

∎

**Ejemplo 9.10** (cuotas que suben 100 por año). Para US$ 10 000 al 10 % en cinco años, con $d=100$: $a_{\overline{5}|}=3{,}790787$, $\ddot a_{\overline{5}|}=4{,}169865$, $nv^n=3{,}104607$, y $(Ia)_{\overline{5}|}=(4{,}169865-3{,}104607)/0{,}1=10{,}652588$. Entonces $c_1=(10\,000-100\cdot(10{,}652588-3{,}790787))/3{,}790787=2\,456{,}96$ y las cuotas son 2 456,96; 2 556,96; 2 656,96; 2 756,96 y 2 856,96. Los intereses son 1 000,00; 854,30; 684,04; 486,75 y 259,72: suman 3 284,81. La cuota inicial es unos 181 menos que la francesa (2 637,97), pero se paga más interés en total, porque se amortiza más tarde.

*Diagrama: **Tres sistemas para el mismo préstamo.** US$ 10 000 al 10 % en cinco años: francés (cuota constante), alemán (cuota decreciente, capital constante) y progresión aritmética creciente. Cada barra es una cuota con su interés arriba y su capital abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-4))

*Diagrama: **Intereses totales por sistema.** Alemán 3 000,00; progresión decreciente (razón −100) 3 094,94; francés 3 189,87; progresión creciente (razón +100) 3 284,81; y, al final, el fondo de amortización con depósitos al 7 %, que se verá en la próxima sección, 3 694,53. Mientras más tarde se paga el capital, más interés se acumula.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-5))

> **Laboratorio interactivo: Mismo préstamo, tres sistemas: compara el total de intereses pagados**
>
> Elige el préstamo, la tasa efectiva anual y el plazo en años. Arriba, la cuota de cada año en el francés (recta), el alemán (decreciente) y la progresión aritmética (con la razón que mueves). Abajo, las barras de intereses totales. Con US$ 10 000, 10 % y cinco años salen 3 189,87; 3 000,00 y 3 284,81. Pon $d=-200$: la progresión se vuelve alemana y la tercera barra iguala a la segunda.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-lab-2

*Diagrama: **Elegir el sistema de amortización.** Cuatro caminos según lo que el deudor necesita: cuota estable, menos intereses, cuotas que acompañan ingresos crecientes o ahorrar por su cuenta con un fondo. Todos amortizan el mismo préstamo a la misma tasa; solo cambia el calendario.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-6))

## Método del fondo de amortización

En el **método del fondo de amortización** (*sinking fund method*) el deudor no devuelve capital en cada cuota: paga **solo el interés** $iS_0$ y, aparte, deposita cada período una cantidad $D$ en un fondo que rinde la tasa $i'$, de modo que al final el fondo valga justo $S_0$.

**Proposición 9.11** (el fondo de amortización). El depósito es $D=S_0/s_{\overline{n}|i'}$ y el desembolso periódico total es $iS_0+S_0/s_{\overline{n}|i'}$. Si $i'=i$, el desembolso es exactamente la cuota del sistema francés. Si $i'<i$ es mayor, y si $i'>i$, menor.

**Demostración · [Proposición 9.11](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#mf09-prop-fondo).** Los depósitos $D$ al final de cada período acumulan $D\,s_{\overline{n}|i'}$, y esto debe ser $S_0$. Para comparar, a la misma tasa $i$ se cumple $s_{\overline{n}|}=(1+i)^na_{\overline{n}|}$, de modo que

$$
\frac1{a_{\overline{n}|}}-\frac1{s_{\overline{n}|}}=\frac1{a_{\overline{n}|}}\bigl(1-v^n\bigr)=\frac{i\,a_{\overline{n}|}}{a_{\overline{n}|}}=i.
$$

Multiplicando por $S_0$: $S_0/a_{\overline{n}|}=iS_0+S_0/s_{\overline{n}|}$. Para $i'$ distinto, $s_{\overline{n}|i'}$ es creciente en $i'$ (cada término $(1+i')^m$ lo es), así que $D$ decrece al subir $i'$. $\blacksquare$

∎

**Ejemplo 9.12** (el fondo al 7 %). Con US$ 10 000 al 10 % en cinco años y un fondo al 7 %: $s_{\overline{5}|0{,}07}=5{,}750739$, el depósito es $D=10\,000/5{,}750739=1\,738{,}91$ y el desembolso anual es $1\,000+1\,738{,}91=2\,738{,}91$, contra 2 637,97 del francés: 100,94 más cada año, o 504,70 en total. El fondo no se justifica por costo, sino cuando el deudor no puede o no quiere pagar capital durante el préstamo, y consigue una inversión que rinda más que la deuda. Los intereses totales «de bolsillo» son 3 694,53 (la suma de los desembolsos menos lo prestado).

*Diagrama: **El fondo de amortización.** Cada año el deudor paga 1 000,00 de interés y deposita 1 738,91 en un fondo al 7 %. El fondo crece a 1 738,91; 3 599,54; 5 590,41; 7 720,65 y 10 000,00, y con él se paga el capital de golpe al final del año 5.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-7))

*Diagrama: **El desembolso del fondo en función de su tasa.** Con $i'=0$ el deudor guarda el dinero «en el colchón» y paga 3 000 al año; con $i'=7\,\%$, 2 738,91; con $i'=i=10\,\%$ iguala al francés; por encima del 10 % es más barato. El sistema francés es el fondo cuyo ahorro rinde exactamente la tasa de la deuda.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-10))

> **Laboratorio interactivo: Fondo de amortización frente a sistema francés: cambia la tasa del fondo y mira cuándo conviene cada uno**
>
> Elige préstamo, tasa y plazo, y mueve la tasa $i'$ del fondo. La curva es el desembolso anual (interés más depósito) en función de $i'$; la recta, la cuota francesa; el punto naranja, tu tasa. Con 10 000, 10 %, cinco años y fondo al 7 % sale 2 738,91 contra 2 637,97. Lleva $i'$ al 10 %: los dos coinciden. Súbela: el fondo gana. La lectura dice cuánto cuesta o ahorra cada año y en total.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-lab-4

## Saldo prospectivo y retrospectivo: dos fórmulas que coinciden (demostración)

Cuando el deudor quiere cancelar la deuda, o el banco la vende, hace falta el saldo en una fecha cualquiera, sin construir el cuadro entero. Hay dos maneras de calcularlo, y mirarlas juntas muestra qué es un saldo.

**Definición 9.13** (saldo retrospectivo y prospectivo). El **saldo retrospectivo** (*retrospective balance*) en $k$ es lo prestado acumulado menos lo pagado acumulado, ambos llevados a $k$:

$$
S_k^{\text{retro}}=S_0(1+i)^k-\sum_{m=1}^kc_m(1+i)^{k-m}.\tag{9.5}
$$

El **saldo prospectivo** (*prospective balance*) es el valor actual en $k$ de las cuotas que faltan:

$$
S_k^{\text{pro}}=\sum_{m=k+1}^nc_m\,v^{\,m-k}.\tag{9.6}
$$

**Teorema 9.14** (el saldo prospectivo es el retrospectivo). Si las cuotas amortizan el préstamo, para $k=0,1,\dots,n$ el saldo de la recurrencia [(9.1)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-recurrencia) es

$$
S_k=S_k^{\text{retro}}=S_k^{\text{pro}}.
$$

**Demostración · [Teorema 9.14](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#mf09-teo-saldo).** *Retrospectivo.* Desarrolla la recurrencia: $S_1=S_0(1+i)-c_1$, $S_2=S_1(1+i)-c_2=S_0(1+i)^2-c_1(1+i)-c_2$, y por inducción $S_k=S_0(1+i)^k-\sum_{m\le k}c_m(1+i)^{k-m}$. Esto no usa que el préstamo cierre.

*Prospectivo.* Despeja la recurrencia hacia atrás: $S_{k-1}=(S_k+c_k)v$. Con $S_n=0$ por inducción hacia atrás, $S_{n-1}=c_nv$, $S_{n-2}=(c_nv+c_{n-1})v=c_{n-1}v+c_nv^2$, y en general $S_k=\sum_{m=k+1}^nc_mv^{m-k}$.

*Que coincidan.* Multiplica la ecuación de cierre [(9.2)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-cierre) por $(1+i)^k$:

$$
S_0(1+i)^k=\sum_{m\le k}c_m(1+i)^{k-m}+\sum_{m>k}c_mv^{m-k}.
$$

Pasa la primera suma al otro lado: es exactamente $S_k^{\text{retro}}=S_k^{\text{pro}}$. $\blacksquare$

∎

La igualdad es la ecuación de valor con **fecha focal en $k$**: lo prestado, llevado a $k$, vale lo mismo que las cuotas pagadas y las por pagar, todas en $k$. Como la fecha focal no importa a interés compuesto ([cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html)), se puede elegir $k$.

*Diagrama: **Dos caminos al mismo saldo.** La línea vertical es la fecha de valoración $k$. A la izquierda, el camino retrospectivo acumula hasta $k$ el préstamo y las cuotas ya pagadas; a la derecha, el prospectivo descuenta hasta $k$ las cuotas que faltan. Los dos dan $S_k$ porque el préstamo es el valor actual de todas las cuotas.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-8))

**Ejemplo 9.15** (el saldo de Emilia, de las dos maneras). Prospectivo: $S_{60}=c\,a_{\overline{180}|}=1\,079{,}67\cdot98{,}593409=106\,448{,}46$. Retrospectivo: $120\,000\cdot1{,}0075^{60}=187\,881{,}72$ menos las 60 cuotas acumuladas, $c\,s_{\overline{60}|}=1\,079{,}67\cdot75{,}424137=81\,433{,}26$, que deja $106\,448{,}46$. Para un banco, el prospectivo es el natural: el sistema central solo necesita la tasa y las cuotas que faltan. Para el deudor que revisa su estado de cuenta, el retrospectivo es el que reconstruye con sus recibos.

Con la cuota nivelada la fórmula se simplifica: $S_k=c\,a_{\overline{n-k}|}$, y dividiendo entre $S_0=c\,a_{\overline{n}|}$, $S_k=S_0\,\dfrac{1-v^{n-k}}{1-v^n}$, la fracción de lo prestado que aún se debe.

> **Laboratorio interactivo: Saldo prospectivo y retrospectivo: elige un período y mira las dos fórmulas llegar al mismo saldo**
>
> La línea de tiempo muestra un préstamo francés: arriba, lo recibido en 0; abajo, cada cuota como una flecha, naranja si ya se pagó y verde si falta. Arrastra la línea vertical, o usa el deslizador, para elegir la fecha $k$. La lectura calcula el saldo retrospectivo, con lo prestado acumulado menos las cuotas acumuladas, y el prospectivo, con las cuotas que faltan descontadas. Cambia tasa, plazo y monto: las dos cifras coinciden siempre, y la diferencia es cero salvo el redondeo del computador. Con $k=0$ el saldo es lo prestado; con $k=n$, cero.
>
> Arrastra la línea vertical, o usa el deslizador, para elegir k. Verde: lo que falta pagar (prospectivo). Naranja: lo ya pagado (retrospectivo).
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-lab-3

## El cuadro de amortización

El **cuadro de amortización** (*amortization schedule*) es la tabla que lista, período a período, la cuota, el interés, la amortización y el saldo. Es la salida de cualquiera de los sistemas, y el documento que el banco entrega al cliente.

| $k$ | cuota $c_k$ | interés $I_k$ | amortización $Q_k$ | saldo $S_k$ |
|---|---|---|---|---|
| 0 |  |  |  | 120 000,00 |
| 1 | 1 079,67 | 900,00 | 179,67 | 119 820,33 |
| 2 | 1 079,67 | 898,65 | 181,02 | 119 639,31 |
| 3 | 1 079,67 | 897,29 | 182,38 | 119 456,93 |
| … |  |  |  |  |
| 60 | 1 079,67 | 800,46 | 279,21 | 106 448,46 |
| … |  |  |  |  |
| 240 | 1 079,67 | 8,04 | 1 071,63 | 0,00 |

Un cuadro bien armado se verifica con cuatro controles: el saldo inicial es lo prestado; cada saldo es el anterior menos la amortización; la suma de las amortizaciones es $S_0$ y el último saldo es cero; y la suma de las cuotas es la suma de los intereses más $S_0$. En un banco real las cuotas se redondean al centavo, y la última se ajusta para que el saldo final sea exactamente cero.

**Observación 9.16** (el primer año de Emilia). En los 12 primeros meses Emilia paga $12\cdot1\,079{,}67=12\,956{,}05$, de los cuales $10\,708{,}80$ son intereses y solo $2\,247{,}25$ amortizan: el saldo baja a $117\,752{,}75$. Esto importa al comparar bancos: con una cuota casi idéntica, una diferencia pequeña en la tasa se nota casi toda en el interés de los primeros años, porque el saldo todavía es grande.

### El abono extraordinario

Si Emilia recibe un pago grande de un cliente, puede **abonar** de más a su hipoteca, un **abono extraordinario** (*prepayment*) $A$ justo después de la cuota $m$. El saldo baja a $S_m-A$ y el banco ofrece, en general, dos caminos:

1. **Reducir la cuota** y mantener la fecha final: la nueva cuota es la de un préstamo de $S_m-A$ a $n-m$ períodos, $c'=(S_m-A)/a_{\overline{n-m}|}$.
2. **Reducir el plazo** y mantener la cuota: el plazo restante $n'$ resuelve $c\,a_{\overline{n'}|}=S_m-A$, de donde $v^{n'}=1-j(S_m-A)/c$ y

$$
n'=\frac{-\ln\bigl(1-j(S_m-A)/c\bigr)}{\ln(1+j)}.\tag{9.7}
$$

**Ejemplo 9.17** (10 000 dólares extra tras la cuota 60). El saldo es $S_{60}=106\,448{,}46$ y el abono lo baja a $96\,448{,}46$.

- **Reducir la cuota:** $c'=96\,448{,}46/a_{\overline{180}|}=978{,}24$ hasta la cuota 240. Intereses totales: $130\,864{,}28$, un ahorro de $8\,256{,}80$.
- **Reducir el plazo:** con [(9.7)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-plazo), $v^{n'}=1-0{,}0075\cdot96\,448{,}46/1\,079{,}67=0{,}330$ y $n'=148{,}37$ meses restantes tras la cuota 60: 148 cuotas completas de $1\,079{,}67$ (hasta la cuota 208, es decir, el «mes 208,37» del cuadro) y una última, parcial, de $399{,}59$, la cuota 209. Termina 31 meses antes, y los intereses totales son $114\,971{,}18$: un ahorro de $24\,149{,}89$.

*Diagrama: **Tres calendarios para la hipoteca de Emilia.** Sin abono; con el abono de 10 000 tras la cuota 60 y la misma fecha final (cuota de 978,24); y con el abono y la misma cuota (148,37 meses restantes tras la cuota 60). Las barras grises son las 60 cuotas ya pagadas.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-diagrama-9))

Reducir el plazo ahorra casi el triple de interés, porque cada cuota sigue pagando tanto capital como antes y el saldo se vacía antes. Reducir la cuota ahorra menos pero libera 101,43 al mes, que puede ser lo que Emilia necesita si sus ingresos son irregulares. La decisión es de presupuesto, no de matemática: la matemática dice cuánto cuesta cada una.

> **Laboratorio interactivo: Abono extraordinario: adelanta un pago y compara reducir la cuota con reducir el plazo**
>
> Elige la tasa, la cuota después de la cual abonas, el monto del abono y qué reduces. La curva gris es el saldo sin abono; la azul, con abono: cae de golpe en la cuota elegida y después, si reduces el plazo, baja más rápido; si reduces la cuota, baja más despacio pero llega a cero en la misma fecha. Con 9 %, abono de 10 000 tras la cuota 60: cuota nueva 978,24 o plazo de 148,37 meses más, con intereses totales de 130 864,28 y de 114 971,18. Prueba abonar muy temprano y muy tarde: el ahorro es mucho mayor cuando se abona al principio.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#09-lab-5

### Práctica (en la terminal): El cuadro de amortización con `pandas` y `numpy-financial`

Vas a construir el cuadro de la hipoteca de Emilia con `npf.pmt`, `npf.ipmt` y `npf.ppmt`, y a comprobar que el saldo final es cero. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `cuadro_amortizacion.py`. `numpy_financial` usa la convención de signos de flujo de caja: lo que se paga es negativo y lo que se recibe, positivo; por eso `pmt` devuelve la cuota con signo menos.

```
"""Cuadro de amortización de la hipoteca de Emilia (sistema francés) con numpy-financial y pandas.

Uso: python cuadro_amortizacion.py
numpy_financial usa la convención de signos de flujo de caja: lo que se paga es negativo.
"""
import numpy as np
import numpy_financial as npf
import pandas as pd
import matplotlib.pyplot as plt

capital = 120_000          # lo prestado, US$
tasa_nominal = 0.09        # nominal anual convertible mensual
n = 240                    # cuotas mensuales
j = tasa_nominal / 12      # tasa por mes

cuota = npf.pmt(j, n, capital)             # negativo: es un pago
k = np.arange(1, n + 1)
interes = npf.ipmt(j, k, n, capital)       # interés de cada cuota (negativo)
amortizacion = npf.ppmt(j, k, n, capital)  # amortización de cada cuota (negativa)

cuadro = pd.DataFrame({
    "cuota": -np.full(n, cuota),
    "interes": -interes,
    "amortizacion": -amortizacion,
})
cuadro.index = k
cuadro.index.name = "k"
cuadro["saldo"] = capital - cuadro["amortizacion"].cumsum()

print(cuadro.round(2).head(3))
print(cuadro.round(2).iloc[[59, 239]])
print(f"cuota = {-cuota:.2f}")
print(f"suma de las amortizaciones = {cuadro['amortizacion'].sum():.2f}")
print(f"saldo final = {cuadro['saldo'].iloc[-1]:.6f}")
print(f"intereses totales = {cuadro['interes'].sum():.2f}")

# el saldo tras 60 cuotas por la fórmula prospectiva: cuota * a_{180}
saldo_60 = -cuota * (1 - (1 + j) ** -(n - 60)) / j
print(f"saldo tras 60 cuotas (prospectivo) = {saldo_60:.2f}")

ax = cuadro[["amortizacion", "interes"]].plot.area(stacked=True, figsize=(7, 4.2), color=["#2a4fd6", "#d4492f"])
ax.set_xlabel("cuota k")
ax.set_ylabel("US$ por cuota")
ax.set_title("Interés y capital en cada cuota")
plt.tight_layout()
plt.savefig("cuadro_amortizacion.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python cuadro_amortizacion.py
```

3. Mira la terminal y la figura `cuadro_amortizacion.png`.

**Qué observar:** la cuota es 1 079,67; las tres primeras filas muestran el interés bajando de 900,00 a 898,65 y la amortización subiendo de 179,67 a 181,02; la fila 60 muestra el saldo 106 448,46 y la 240 un interés de solo 8,04. La suma de las amortizaciones es 120 000,00, el saldo final es cero y los intereses totales son 139 121,08. El saldo de la fila 60 coincide con el prospectivo $c\,a_{\overline{180}|}$. En la figura, el área roja (interés) se encoge y la azul (capital) crece mientras la suma, la cuota, queda plana.

> **En la práctica.** **El saldo de cada noche.** El **core bancario** (*core banking*), el sistema que lleva las cuentas del banco, guarda por cada crédito la tasa, el plazo y el sistema, y cada noche calcula el interés del día, actualiza el saldo y genera la cuota del mes: el saldo que ve el cliente en la banca en línea es el prospectivo o el retrospectivo, que coinciden. Los **simuladores de crédito** de las páginas de los bancos hacen exactamente esta tabla antes de que el cliente firme. En una hoja de cálculo, `PAGO` da la cuota, `PAGOINT` el interés y `PAGOPRIN` la amortización de la cuota $k$, y `VA` el saldo prospectivo; en Python, los espejos son `npf.pmt`, `npf.ipmt`, `npf.ppmt` y `npf.pv`. Los reguladores de protección al consumidor financiero exigen informar el costo total del crédito con comisiones y seguros, que es el cálculo del [cap. 14](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html). Cuando el cliente adelanta pagos, el core aplica el abono y recalcula, con las dos opciones de la sección anterior. El sistema alemán se usa sobre todo en créditos comerciales, por la facilidad de gestionar un capital fijo.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Emilia pide un crédito para equipos: US$ 20 000 al 12 % nominal convertible mensualmente, en 36 cuotas, sistema francés. Calcula la cuota y el saldo tras la cuota 12.

**Pista.** $j=0{,}01$. Usa [(9.3)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-cuota) y luego $S_{12}=c\,a_{\overline{24}|}$.

**Solución.** $a_{\overline{36}|}=30{,}107505$, así que $c=20\,000/30{,}107505=664{,}29$. $S_{12}=664{,}29\,a_{\overline{24}|}=664{,}29\cdot21{,}243387=14\,111{,}69$. Con el retrospectivo: $20\,000\cdot1{,}01^{12}-664{,}29\,s_{\overline{12}|}=22\,536{,}50-8\,424{,}81=14\,111{,}69$.

**Ejercicio 9.2** ★☆☆. En la hipoteca de Emilia, ¿cuánto vale la amortización de la cuota 2 y cuánto el interés de la cuota 2? Verifícalo con el teorema del sistema francés.

**Pista.** $Q_2=Q_1(1+j)$ y $I_2=c-Q_2$.

**Solución.** $Q_2=179{,}67\cdot1{,}0075=181{,}02$ e $I_2=1\,079{,}67-181{,}02=898{,}65$. Directo: $I_2=0{,}0075\cdot119\,820{,}33=898{,}65$.

**Ejercicio 9.3** ★★☆. Demuestra que en un préstamo amortizado con cuota constante, la amortización de capital es creciente, y que si la cuota fuera menor que $iS_0$ el saldo crecería.

**Pista.** Usa $Q_{k+1}=Q_k(1+i)$ y el signo de $Q_1=c-iS_0$.

**Solución.** Con cuota constante $c$, $Q_{k+1}-Q_k=iQ_k$ (teorema francés, o directamente $I_k-I_{k+1}=iQ_k$). Si $Q_1>0$, todas las $Q_k$ son positivas y crecen. Si $c<iS_0$, $Q_1<0$, y entonces $Q_k=Q_1(1+i)^{k-1}$ es negativa y cada vez más: el saldo sube sin límite, y el préstamo no se amortiza nunca.

**Ejercicio 9.4** ★★☆. Calcula, para la hipoteca de Emilia con sistema alemán, la cuota 120 y la cuota 121, y verifica que difieren en $iS_0/n=3{,}75$.

**Pista.** $c_k=\frac{S_0}{n}\bigl(1+i(n-k+1)\bigr)$ con $S_0/n=500$ e $i=0{,}0075$.

**Solución.** $c_{120}=500(1+0{,}0075\cdot121)=500\cdot1{,}9075=953{,}75$ y $c_{121}=500(1+0{,}0075\cdot120)=950{,}00$. La diferencia es $3{,}75=0{,}0075\cdot500$.

**Ejercicio 9.5** ★★☆. Con el abono de 10 000 tras la cuota 60 de la hipoteca de Emilia, comprueba la cuota nueva de 978,24 con la fórmula del abono y calcula cuánto menos paga cada mes que antes.

**Pista.** $c'=(S_{60}-10\,000)/a_{\overline{180}|}$, con $a_{\overline{180}|}=98{,}5934$.

**Solución.** $c'=96\,448{,}46/98{,}5934=978{,}24$. Paga $1\,079{,}67-978{,}24=101{,}43$ menos al mes durante 180 meses, $18\,256{,}80$ en cuotas; como el abono fue de 10 000, el ahorro neto en intereses es $8\,256{,}80$.

**Ejercicio 9.6** ★★★. Demuestra que en el sistema francés $S_k=S_0\,\dfrac{1-v^{n-k}}{1-v^n}$, y deduce que a mitad del plazo se debe más de la mitad del préstamo.

**Pista.** $S_k=c\,a_{\overline{n-k}|}$ y $S_0=c\,a_{\overline{n}|}$; luego compara $v^{n/2}$ con $v^n$.

**Solución.** Dividiendo, $S_k/S_0=a_{\overline{n-k}|}/a_{\overline{n}|}=(1-v^{n-k})/(1-v^n)$. Para $k=n/2$, la fracción es $(1-v^{n/2})/(1-v^n)=1/(1+v^{n/2})>1/2$ porque $1-v^n=(1-v^{n/2})(1+v^{n/2})$ y $v^{n/2}<1$. Con la hipoteca: $S_{120}/S_0=85\,231{,}07/120\,000=71{,}0\,\%$.

**Ejercicio 9.7** ★★★. Demuestra que si $i'=i$, el fondo de amortización tiene el mismo costo que el sistema francés y que el saldo «neto» $S_0-D\,s_{\overline{k}|}$ coincide con el saldo francés $S_k$ en cada fecha.

**Pista.** Con $i'=i$, $D=c-iS_0$ es la amortización $Q_1$ del francés. ¿Qué es $D\,s_{\overline{k}|}$?

**Solución.** Por la proposición del fondo, $D+iS_0=c$, así que $D=c-iS_0=Q_1$. El fondo acumula $Q_1s_{\overline{k}|}=Q_1\sum_{m=1}^k(1+i)^{m-1}$ hasta $k$, y esa suma es exactamente $\sum_{m\le k}Q_m$ por el teorema francés (a). Entonces la deuda neta es $S_0-Q_1s_{\overline{k}|}=S_0-\sum_{m\le k}Q_m=S_k$.

**Ejercicio 9.8** ★★★. Comprueba con $S_0=10\,000$, $i=0{,}1$ y $n=5$ que la ecuación [(9.4)](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html#eq:mf09-progresion) con $d=-iS_0/n$ devuelve la primera cuota del sistema alemán, $c_1=\frac{S_0}{n}(1+in)$.

**Pista.** Aquí $d=-200$. Evalúa $\bigl((\ddot a_{\overline{5}|}-5v^5)/i-a_{\overline{5}|}\bigr)$ con los valores del ejemplo de la progresión.

**Solución.** La primera cuota del alemán es $2\,000\cdot1{,}5=3\,000$. Con la fórmula, $(Ia)_{\overline{5}|}-a_{\overline{5}|}=10{,}652588-3{,}790787=6{,}861801$, y $c_1=(10\,000+200\cdot6{,}861801)/3{,}790787=11\,372{,}36/3{,}790787=3\,000{,}00$. Coincide.

## Con la IA

### Prompt para la IA: Revisa mi cuadro de amortización

```
Te voy a pasar las primeras filas de un cuadro de amortización de un préstamo en sistema francés, con la tasa y el plazo. Revisa que cada interés sea la tasa por el saldo anterior, que la amortización sea la cuota menos el interés, que el saldo baje en la amortización y que la última fila deje saldo cero. Señala la primera fila donde algo falla sin darme el cuadro corregido, y dime si el error es de redondeo o de concepto.
```

### Prompt para la IA: Elige el sistema por mí

```
Te describo a una persona con sus ingresos, su estabilidad y cuánto puede pagar al mes. Pídeme las preguntas que necesites para elegir entre francés, alemán, progresión aritmética y fondo de amortización, y luego dame un cuadro para cada uno con un préstamo de 10 000 a 10 %. Explica con el interés total y con la primera cuota por qué uno conviene más, sin recomendar nada sobre un banco real.
```

## La idea clave

Cada cuota paga primero el interés $I_k=iS_{k-1}$ y con lo que sobra reduce el saldo; el préstamo se cierra cuando el valor actual de las cuotas es lo prestado. Con cuota constante (francés) el capital amortizado crece geométricamente y la mayor parte de las primeras cuotas es interés; con capital constante (alemán) las cuotas bajan en progresión aritmética y el interés total es el menor; con cuotas crecientes se paga más interés; y el fondo de amortización iguala al francés solo si el fondo rinde la tasa de la deuda. El saldo se calcula igual mirando atrás o adelante, y un abono extraordinario se destina a reducir la cuota o el plazo. **El saldo de una deuda es el valor actual de lo que falta pagar, o lo prestado acumulado menos lo pagado acumulado.**

## Pruébate

### Pruébate

- **¿Qué parte de la primera cuota de la hipoteca de Emilia baja la deuda?**
  Respuesta: 179,67 de 1 079,67: el resto, 900,00, paga el interés del primer mes.
- **¿Cómo crece la amortización de capital en el sistema francés?**
  Respuesta: En progresión geométrica de razón $1+i$: $Q_{k+1}=Q_k(1+i)$.
- **¿Qué sistema paga menos intereses y por qué?**
  Respuesta: El alemán: amortiza más capital al comienzo y el interés es proporcional al saldo.
- **¿Cuándo el fondo de amortización cuesta lo mismo que el francés?**
  Respuesta: Cuando el fondo rinde la misma tasa que el préstamo, $i'=i$.
- **¿Por qué coinciden el saldo prospectivo y el retrospectivo?**
  Respuesta: Porque lo prestado vale lo mismo que todas las cuotas, y esa ecuación de valor se puede plantear con cualquier fecha focal a interés compuesto.
- **¿Qué ahorra más, reducir la cuota o el plazo tras un abono?**
  Respuesta: Reducir el plazo (24 149,89 contra 8 256,80 en el ejemplo de Emilia), a costa de seguir pagando la misma cuota.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calculan el interés y la cuota de un crédito cuando las fechas de pago no son exactamente mensuales y el banco cuenta los días con actual/360?
   Pista: busca «loan amortization day count actual/360 interest accrual».
2. ¿Qué es un crédito con cuota balón (*balloon payment*) y cómo cambia la fórmula de la cuota?
   Pista: busca «balloon loan payment formula residual value».
3. ¿Qué es la indexación de un crédito a la inflación y qué pasa con el cuadro de amortización?
   Pista: busca «inflation indexed mortgage amortization».
4. ¿Cómo se calcula la tasa efectiva de un crédito con comisión de apertura y seguros incluidos?
   Pista: busca «annual percentage rate APR calculation fees» (el [cap. 14](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html) lo calcula).
5. ¿Cómo regulan los supervisores las hipotecas de tasa variable para evitar que la cuota quede por debajo del interés (topes de cuota, recálculo periódico)?
   Pista: busca «adjustable-rate mortgage payment cap recast regulation».

## Para saber más

### Para saber más

- [Amortization schedule](https://en.wikipedia.org/wiki/Amortization_schedule) · el cuadro de amortización y sus variantes, en inglés
- [Sinking fund](https://en.wikipedia.org/wiki/Sinking_fund) · el fondo de amortización y su historia, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · documentación de pmt, ipmt, ppmt y pv, en inglés
- [pandas: documentación](https://pandas.pydata.org/docs/) · tablas y gráficos para el cuadro, en inglés

---

# Empréstitos y bonos: precio, rendimiento y fórmula de Makeham

*Un banco que necesita mucho dinero no se lo pide a un solo prestamista: divide la deuda en miles de títulos iguales y se los vende a muchos. Cada título es un **bono**, y su precio es el valor actual de los cupones que pagará y del reembolso final, descontados con la tasa que el mercado exige. Este capítulo deduce esa fórmula y la reescribe como la **fórmula de Makeham**, que separa el precio en dos piezas; muestra cómo una prima o un descuento se amortizan cupón a cupón; distingue el precio sucio del limpio entre fechas de cupón; calcula el rendimiento a partir del precio; reparte el bono entre nuda propiedad y usufructo, y suma todo en el precio de una emisión. El hilo es el bono de Banco Ejemplo que compra Emilia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El capítulo anterior amortizaba un préstamo entre un deudor y un banco. Aquí el deudor es una institución grande y los prestamistas son muchos. Lo que se compra y se vende ya no es un contrato, sino un título que se negocia y cuyo valor cambia con la tasa del mercado: de todo el curso, es la aplicación en que el valor actual se ve con más claridad, porque el precio se publica y se mueve todos los días.

**Observación 10.1** (Las finanzas de Emilia). Emilia Tobar, la diseñadora que recorre el curso, ya tiene algo ahorrado y quiere invertirlo con menos riesgo que su negocio. Compra **10 bonos de Banco Ejemplo 2032**: nominal de 1 000 cada uno, **cupón del 8 % anual pagado por semestres** (40 cada seis meses), cinco años (10 cupones) y reembolso a la par al vencimiento. Para el mercado, lo que importa es el **rendimiento nominal anual pagadero por semestres** que exige un inversionista: con 7 %, el bono cuesta 1 041,58; con 8 %, 1 000,00; con 9 %, 960,44. El resto del capítulo explica de dónde salen esos números.

## Préstamos y empréstitos: públicos y privados

Un **préstamo** (*loan*) es un contrato entre un prestamista y un prestatario: las condiciones se negocian a la medida, el prestamista no suele cambiar y el contrato no se puede vender fácilmente. Un **empréstito** (*bond issue* o *debenture issue*) es un préstamo dividido en muchas partes iguales, los **títulos** o **bonos** (*bonds*), que se colocan entre muchos inversionistas. Cada título es un contrato de deuda estandarizado y negociable: su dueño, el **tenedor** (*bondholder*), cobra los cupones y el reembolso, y puede vender el título a otro sin pedir permiso al emisor.

Según quién emite, el empréstito es **público** (lo emite un gobierno, un municipio o una entidad estatal) o **privado** (lo emite una empresa o un banco, como Banco Ejemplo). Los datos que definen un bono son:

- el **nominal** o **valor facial** $F$ (*face value*), la cantidad que sirve de base al cálculo del cupón;
- la **tasa de cupón** $r$ (*coupon rate*) por período, de modo que el **cupón** (*coupon*) es $Fr$ y se paga cada período hasta el vencimiento;
- el **valor de reembolso** $C$ (*redemption value*), lo que paga el emisor al vencimiento; casi siempre es $C=F$, a la par (*at par*);
- la **fecha de vencimiento** (*maturity*) y el número $n$ de cupones restantes.

Hay empréstitos que se reembolsan de una vez al final, como el bono de Emilia, y otros que se van amortizando durante su vida, por sorteo o por series; estos últimos son el tema del [cap. 11](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html). Aquí se estudia el bono de reembolso único.

*Diagrama: **Cómo se arma una emisión.** Banco Ejemplo, el emisor, necesita fondos. Un banco colocador ofrece los bonos a los inversionistas y el precio vuelve al emisor; después, cada semestre, el emisor paga cupones a los tenedores y, al final, el reembolso. En el **mercado primario** (*primary market*) el emisor recibe el precio de colocación; en el **mercado secundario** (*secondary market*) los tenedores se venden bonos entre sí.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-1))

*Diagrama: **La línea de tiempo del bono de Banco Ejemplo 2032.** Para el tenedor, diez cupones de 40 hacia arriba, en los semestres 1 a 10, y el reembolso de 1 000 junto al último. El precio, hacia abajo en el semestre 0, es el valor actual de todo eso.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-2))

## El precio de un bono como valor actual de cupones y reembolso

> **Imagínalo así.** Comprar un bono es comprar la promesa de una renta: dentro de seis meses, 40; dentro de doce, otros 40; y así hasta que, junto con el último, vuelven los 1 000. Lo que uno está dispuesto a pagar hoy por esa promesa depende de cuánto podría ganar con el mismo dinero en otra parte, que es lo que el mercado llama la tasa de rendimiento.

**Definición 10.2** (precio y rendimiento de un bono). Un bono paga cupones $Fr$ al final de cada uno de $n$ períodos y el reembolso $C$ junto con el último. Su **precio** (*price*) a la **tasa de rendimiento** $j$ por período (*yield to maturity*, rendimiento al vencimiento) es el valor actual de esos flujos:

$$
P=Fr\,a_{\overline{n}|j}+C\,v_j^{\,n},\qquad v_j=(1+j)^{-1}.\tag{10.1}
$$

Se llama **tasa modificada** (*modified coupon rate*) a $g=Fr/C$, el cupón como fracción del reembolso, y $K=C\,v_j^n$ al valor actual del reembolso.

La renta $a_{\overline{n}|j}$ es la del [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html). El período de la fórmula es el de pago del cupón: si el bono paga por semestres, $j$ es la tasa **semestral**. Las tasas se publican en términos nominales anuales, y la conversión es la de los capítulos [3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) y [5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html): un rendimiento de 7 % nominal pagadero por semestres es $j=3{,}5\,\%$ por semestre, y equivale a $(1{,}035)^2-1=7{,}1225\,\%$ efectivo anual.

**Ejemplo 10.3** (los tres precios del bono de Emilia). Con $F=C=1\,000$, $Fr=40$ y $n=10$:

- $j=3{,}5\,\%$ (7 % nominal): $P=40\,a_{\overline{10}|0{,}035}+1\,000\cdot1{,}035^{-10}=40\cdot8{,}316605+708{,}92=332{,}66+708{,}92=1\,041{,}58$.
- $j=4\,\%$ (8 %): $P=40\cdot8{,}110896+675{,}56=1\,000{,}00$.
- $j=4{,}5\,\%$ (9 %): $P=40\cdot7{,}912718+643{,}93=316{,}51+643{,}93=960{,}44$.

Los diez bonos de Emilia cuestan $10\,415{,}83$; $10\,000{,}00$ o $9\,604{,}36$ según el rendimiento. Si el rendimiento es menor que el cupón, el bono se vende **con prima** (*at a premium*, por encima del reembolso); si es mayor, **con descuento** (*at a discount*, por debajo); y con el rendimiento igual al cupón vale su nominal: es la **par**.

El precio baja cuando sube el rendimiento, y por eso el valor de un bono es «sensible» a la tasa. Es un hecho general.

**Proposición 10.4** (el precio decrece con el rendimiento). Si $Fr>0$ o $C>0$, el precio $P(j)=\sum_{t=1}^nFr(1+j)^{-t}+C(1+j)^{-n}$ es continuo y estrictamente decreciente en $j>-1$, con $P\to Fr\cdot n+C$ cuando $j\to0$ por la derecha y $P\to0$ cuando $j\to\infty$.

**Demostración · [Proposición 10.4](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#mf10-prop-monotonia).** Cada término $(1+j)^{-t}$, con $t\ge1$, es continuo y estrictamente decreciente en $j$; una suma de ellos con coeficientes positivos lo es también. Con $j=0$ todos valen 1, y la suma es $nFr+C$; cuando $j\to\infty$ cada término tiende a cero. $\blacksquare$

∎

*Diagrama: **Precio y rendimiento.** La curva decreciente y convexa del precio del bono de Emilia en función del rendimiento nominal anual, con tres puntos: con 7 %, 1 041,58 (con prima); con 8 %, 1 000,00 (a la par); con 9 %, 960,44 (con descuento). La horizontal en 1 000 es el valor de reembolso.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-3))

*Diagrama: **¿Prima, par o descuento?** Se compara el rendimiento por período $j$ con la tasa de cupón $g=Fr/C$: si $j<g$ el bono se vende con prima, si $j=g$ a la par y si $j>g$ con descuento. La demostración está en la próxima sección.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-7))

> **Laboratorio interactivo: Mueve la tasa de mercado alrededor de la tasa de cupón y mira el bono pasar de prima a descuento**
>
> Mueve el rendimiento nominal anual, el plazo y el cupón. Arriba, la curva del precio frente al rendimiento con la recta del reembolso en 1 000 y un punto en tu rendimiento; abajo, la línea de tiempo del bono con los cupones y el reembolso hacia arriba y el precio hacia abajo. La lectura da el precio, lo que cuestan los 10 bonos de Emilia y si el bono está con prima, a la par o con descuento. Con 7 %, cupón de 8 % y cinco años sale 1 041,58; con 8 %, exactamente 1 000,00. Alarga el plazo a 10 años: la misma baja de tasa produce una prima mayor.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-lab-1

## La fórmula de Makeham (demostración)

La fórmula del precio tiene dos términos de aspecto distinto: una renta y una potencia. William Makeham, actuario inglés, mostró en el siglo XIX que se pueden escribir con una sola pieza, $K$, y un factor.

**Teorema 10.5** (fórmula de Makeham). Con $K=C\,v_j^n$, $g=Fr/C$ y $j>0$,

$$
P=K+\frac gj\,(C-K).\tag{10.2}
$$

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#mf10-teo-makeham).** Por la fórmula de la renta, $a_{\overline{n}|j}=\dfrac{1-v_j^n}{j}$. Como $Fr=gC$, el valor actual de los cupones es

$$
Fr\,a_{\overline{n}|j}=gC\,\frac{1-v_j^n}{j}=\frac gj\,\bigl(C-Cv_j^n\bigr)=\frac gj\,(C-K).
$$

Sumando el valor actual del reembolso, $K$, a [(10.1)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-precio), sale [(10.2)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-makeham). $\blacksquare$

∎

Hay tres cosas útiles en la fórmula. Una: el precio es $K$ más un múltiplo de $C-K$, el aumento que tendría el reembolso por esperar $n$ períodos. Otra: si no hay cupones, $g=0$ y $P=K$ (un bono cupón cero vale solo su reembolso descontado). Y la tercera, la que usa la sección siguiente: $P-C=\dfrac{g-j}{j}(C-K)$, y como $C-K>0$, el signo de $P-C$ es el de $g-j$.

**Corolario 10.6** (prima, par y descuento). Si $j>0$: $P>C$ si y solo si $g>j$ (el bono se vende **con prima**); $P=C$ si y solo si $g=j$ (**a la par**); $P<C$ si y solo si $g<j$ (**con descuento**).

**Demostración · [Corolario 10.6](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#mf10-cor-prima).** De [(10.2)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-makeham), $P-C=K+\frac gj(C-K)-C=(C-K)\bigl(\frac gj-1\bigr)=\frac{g-j}{j}(C-K)$, y $C-K=C(1-v_j^n)>0$. $\blacksquare$

∎

**Ejemplo 10.7** (Makeham con el bono de Emilia). Con $j=3{,}5\,\%$: $K=1\,000\cdot1{,}035^{-10}=708{,}92$, $g=40/1\,000=0{,}04$ y $C-K=291{,}08$. Entonces $P=708{,}92+\dfrac{0{,}04}{0{,}035}\cdot291{,}08=708{,}92+332{,}66=1\,041{,}58$, el mismo valor que con la renta. Con $j=4{,}5\,\%$: $K=643{,}93$ y $P=643{,}93+\dfrac{0{,}04}{0{,}045}\cdot356{,}07=960{,}44$. En ambos casos el cálculo se hace con un solo número financiero, $v_j^{10}$, y no hay que calcular la renta.

*Diagrama: **Makeham armado por piezas.** Al 7 % nominal, el precio de 1 041,58 se parte en $K=708{,}92$ (valor actual del reembolso) y 332,66 (valor actual de los cupones, $\frac gj(C-K)$). El factor $g/j=1{,}142857$ multiplica a $C-K=291{,}08$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-4))

> **Laboratorio interactivo: Makeham paso a paso: descompón el precio en el valor actual del reembolso y el de los cupones y mira armarse la fórmula**
>
> Elige el rendimiento y el plazo y pulsa «Siguiente paso». Primero aparece $K=Cv^n$; luego $C-K$; luego el factor $g/j$; después su producto, el valor actual de los cupones; y por último $P=K+\frac gj(C-K)$. Debajo, otra barra con la suma de cada cupón y del reembolso descontado uno por uno: las dos barras terminan en el mismo número, con una diferencia de cero salvo el redondeo. Con 7 % y cinco años: $K=708{,}92$, cupones $332{,}66$, $P=1\,041{,}58$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-lab-3

## Bonos con prima y con descuento: la amortización de la prima

Si Emilia paga 1 041,58 por un bono que al final le devolverá 1 000, pierde 41,58 en el reembolso. No pierde ese dinero de golpe: cada cupón de 40 contiene un poco de intereses y un poco de devolución de esa prima. Es la misma lógica de la amortización de un préstamo del [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html), vista desde el lado del acreedor.

**Definición 10.8** (valor en libros y amortización de la prima). El **valor en libros** (*book value*) $B_k$ del bono tras cobrar el cupón $k$ es el valor actual, a la tasa de compra $j$, de los flujos que faltan: $B_0=P$, $B_n=C$ y

$$
B_k=B_{k-1}(1+j)-Fr.\tag{10.3}
$$

El **interés ganado** en el período $k$ es $jB_{k-1}$, y la **amortización de la prima** (*premium amortization*) es $A_k=Fr-jB_{k-1}$, positiva si el bono se compró con prima y negativa, un **acumulo de descuento** (*discount accretion*), si se compró con descuento.

**Proposición 10.9** (la prima se amortiza completa y en progresión geométrica). (a) $A_{k+1}=A_k(1+j)$, con $A_1=Fr-jP$. (b) $\sum_{k=1}^nA_k=P-C$.

**Demostración · [Proposición 10.9](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#mf10-prop-prima).** (a) $A_{k+1}-A_k=-j(B_k-B_{k-1})$ y, por [(10.3)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-libro), $B_k-B_{k-1}=jB_{k-1}-Fr=-A_k$; luego $A_{k+1}-A_k=jA_k$. (b) De $B_k=B_{k-1}-A_k$ se obtiene $B_n=B_0-\sum A_k$, es decir, $C=P-\sum A_k$. $\blacksquare$

∎

**Ejemplo 10.10** (la prima de 41,58 y el descuento de 39,56). Con $j=3{,}5\,\%$: el primer cupón de 40 contiene 36,46 de interés ($0{,}035\cdot1\,041{,}58$) y amortiza 3,54 de prima, de modo que $B_1=1\,038{,}04$; el segundo, 36,33 y 3,67 ($B_2=1\,034{,}37$); y así hasta $B_{10}=1\,000{,}00$. Las diez amortizaciones, 3,54; 3,67; 3,80; 3,93; 4,07; 4,21; 4,36; 4,51; 4,67 y 4,83, suman 41,58. Con $j=4{,}5\,\%$ pasa lo contrario: el primer cupón cubre menos que el interés de 43,22 del libro, y el valor sube de 960,44 a 963,66; así hasta 1 000,00 en el cupón 10, con descuento acumulado de 39,56.

*Diagrama: **El valor en libros del bono.** Con rendimiento de 7 % (prima), baja de 1 041,58 a 1 000,00; con 9 % (descuento), sube de 960,44 a 1 000,00. En los dos casos, el bono converge al reembolso en el cupón 10.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-5))

> **Laboratorio interactivo: Amortización de la prima: mira el valor en libros del bono acercarse cupón a cupón al valor de reembolso**
>
> Mueve el rendimiento nominal anual y arrastra la línea vertical, o usa el deslizador, para elegir el cupón $k$. La escalera es el valor en libros $B_k$; las flechas de abajo, los cupones ya cobrados (naranja) y los que faltan (verde). La lectura da el interés del libro, la prima amortizada en ese cupón y la que falta. Con 7 %, el cupón 1 amortiza 3,54 y el valor en libros baja a 1 038,04; con 9 % el valor sube. Con 8 % el valor en libros queda plano en 1 000: no hay prima que amortizar.
>
> Arrastra la línea vertical o usa el deslizador. Con rendimiento menor que 8 % el valor en libros baja hacia 1 000; con mayor, sube.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-lab-4

## Precio entre fechas de cupón: precio sucio y precio limpio

La fórmula de los bonos vale justo tras pagar un cupón. Pero los bonos se compran cualquier día. Si Emilia compra a mitad de un semestre, el cupón siguiente se pagará completo al tenedor del día del pago, aunque ella solo lo haya sido la mitad del período. Ese cupón hay que repartirlo entre el vendedor y el comprador.

**Definición 10.11** (precio sucio, interés corrido y precio limpio). Sea $f\in[0,1)$ la fracción del período transcurrida desde el último cupón. El **precio sucio** (*dirty price*, *full price*) es lo que paga el comprador: el valor del bono con el interés ya ganado,

$$
P_{\text{sucio}}=B_k\,(1+j)^f.
$$

El **interés corrido** (*accrued interest*) es la parte del próximo cupón que pertenece al vendedor, que se calcula en proporción al tiempo, $\mathrm{IC}=Fr\cdot f$. El **precio limpio** (*clean price*) es el que se publica:

$$
P_{\text{limpio}}=P_{\text{sucio}}-\mathrm{IC}.\tag{10.4}
$$

La razón del precio limpio es práctica. El precio sucio sube todos los días, porque el bono gana intereses, y cae de golpe cuando se paga el cupón. Una pantalla de precios con un diente de sierra no dice nada sobre el mercado; en cambio, restando el interés corrido, el limpio no tiene el diente de sierra: solo deriva suavemente hacia la par, a medida que se amortiza la prima o se acumula el descuento, y salta cuando cambia la tasa de mercado.

**Ejemplo 10.12** (a mitad del semestre). Con $j=3{,}5\,\%$ y $B_0=1\,041{,}58$, a mitad del primer semestre ($f=0{,}5$, unos 90 días): $P_{\text{sucio}}=1\,041{,}58\cdot1{,}035^{0{,}5}=1\,059{,}65$, el interés corrido es $40\cdot0{,}5=20{,}00$ y el limpio es $1\,039{,}65$. Al llegar el cupón ($f=1$) el sucio es $1\,078{,}04$, y tras pagar los 40 vuelve a $B_1=1\,038{,}04$. El limpio en $f=1$ es $1\,078{,}04-40=1\,038{,}04=B_1$: el limpio no tiene salto, porque la fórmula del interés corrido hace que coincida con el valor tras el cupón.

El cálculo exacto depende de la **convención de conteo de días** (*day count*): el interés corrido usa los días reales o supone meses de 30 días, y los años de 360 o 365. Las más comunes son actual/365, 30/360 y actual/actual; se verán en los sistemas de tesorería de la banca como parte de la descripción de cada bono.

*Diagrama: **El diente de sierra del precio sucio.** A lo largo de un año con dos cupones: el sucio, en naranja, sube cada día y cae 40 en el cupón; el limpio, en azul, es el sucio menos el interés corrido y apenas se mueve, bajando suavemente de 1 041,58 a 1 034,37.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-6))

> **Laboratorio interactivo: Precio sucio y limpio a lo largo de un año: mira el diente de sierra del sucio**
>
> Mueve el rendimiento y el día del año (cada semestre tiene 180 días). La curva naranja es el precio sucio, con su caída de 40 en cada cupón; la azul, el limpio; el segmento verde entre las dos es el interés corrido, que crece de 0 a 40 durante el semestre y vuelve a 0. La lectura da los tres números del día elegido. Llévalo al día 179 y al 180: el sucio cae 40 en un día, y el limpio casi no cambia. Cambia el rendimiento: las dos curvas se desplazan, pero la forma de los dientes no.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-lab-2

## Determinación de la tasa de rendimiento

A veces se conoce el precio y se busca el rendimiento. Si Emilia ve el bono cotizado a 980, ¿cuál es el rendimiento que le da? La proposición de monotonía dice que hay una solución y solo una.

**Teorema 10.13** (existe un único rendimiento). Si $0<P<nFr+C$, la ecuación $P(j)=P$ tiene una única solución $j>0$.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#mf10-teo-rendimiento).** Por la [Proposición 10.4](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#mf10-prop-monotonia), $P(j)$ es continua y estrictamente decreciente en $(0,\infty)$, con límites $nFr+C$ en $0^+$ y $0$ en $\infty$. Por el teorema del valor intermedio toma cada valor intermedio, y por ser estrictamente decreciente lo toma una sola vez. $\blacksquare$

∎

No hay fórmula cerrada para $j$ cuando $n>4$; se resuelve con un método numérico. La **bisección** parte de un intervalo $[a,b]$ donde $P(a)>P>P(b)$, lo parte por la mitad y se queda con la mitad donde sigue cruzando; el [cap. 14](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html) explica los métodos con detalle y [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html) demuestra su convergencia. Una **aproximación inicial** muy usada es

$$
j\approx\frac{Fr+(C-P)/n}{(C+P)/2}.\tag{10.5}
$$

**Ejemplo 10.14** (el rendimiento del bono a 980). Para $P=980$: la aproximación [(10.5)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-aprox) da $j\approx(40+20/10)/990=4{,}2424\,\%$ por semestre. La bisección en $[3\,\%,6\,\%]$ parte en 4,5 % (precio 960,44, menos de 980), luego en 3,75 % (precio 1 020,53, más de 980) y en 4,125 % (989,92, todavía más) y converge a $j=4{,}2497\,\%$ semestral: el rendimiento nominal anual es $2j=8{,}4993\,\%$ y el efectivo anual, $(1{,}042497)^2-1=8{,}6799\,\%$. Emilia compró a 980 un bono de cupón 8 %: el rendimiento supera el cupón porque, además de los 40 semestrales, recibirá 20 de ganancia en el reembolso.

*Diagrama: **Buscar el rendimiento de un precio de 980.** La curva precio-rendimiento por semestre corta la recta de altura 980 una sola vez, en $j=4{,}2497\,\%$. Las barras verdes de abajo muestran los intervalos de la bisección, cada uno la mitad del anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-8))

## Nuda propiedad y usufructo

Un bono se puede dividir en dos derechos y vender cada uno por separado. El **usufructo** (*usufruct*) es el derecho a cobrar los cupones durante la vida del bono; la **nuda propiedad** (*bare ownership*) es el derecho al reembolso final. Es la misma figura jurídica que separa, en una casa, a quien la habita de quien es el dueño de fondo.

**Proposición 10.15** (el precio es nuda propiedad más usufructo). Al rendimiento $j$, el usufructo vale $U=Fr\,a_{\overline{n}|j}=\dfrac gj(C-K)$ y la nuda propiedad vale $N=K=C\,v_j^n$. Su suma es el precio: $P=N+U$.

**Demostración · [Proposición 10.15](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#mf10-prop-nuda).** Es la fórmula del precio [(10.1)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-precio) y la de Makeham [(10.2)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-makeham), leídas como dos sumandos: el valor actual de los cupones y el valor actual del reembolso. $\blacksquare$

∎

**Ejemplo 10.16** (el bono de Emilia partido en dos). Con $j=3{,}5\,\%$: $N=708{,}92$ y $U=332{,}66$, con suma $1\,041{,}58$. Al subir el rendimiento a 4 %: $N=675{,}56$ y $U=324{,}44$ (suma 1 000,00); a 5 %: $N=613{,}91$ y $U=308{,}87$ (suma 922,78); a 3 %: $N=744{,}09$ y $U=341{,}21$ (suma 1 085,30). Cuando sube la tasa, la nuda propiedad pierde más que el usufructo en términos relativos, porque el reembolso está más lejos que el cupón medio. Si Emilia vendiera el usufructo de sus 10 bonos con rendimiento de 7 %, recibiría $3\,326{,}64$ y se quedaría con una nuda propiedad que vale $7\,089{,}19$.

*Diagrama: **Nuda propiedad y usufructo según el rendimiento.** Para rendimientos semestrales de 3 %, 3,5 %, 4 % y 5 %, cada barra es el precio, partido en la nuda propiedad (abajo, azul) y el usufructo (arriba, verde). La suma da el precio en cada caso, y la nuda propiedad es la parte que más cambia con la tasa.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-9))

> **Laboratorio interactivo: Nuda propiedad y usufructo: mueve la tasa y mira cómo se reparte el precio entre los dos**
>
> Mueve el rendimiento y el plazo. La barra de arriba parte el precio entre la nuda propiedad (azul) y el usufructo (verde); abajo, las curvas de cada parte y de su suma frente al rendimiento, con un punto en tu rendimiento. La lectura da la parte de cada derecho, el valor con los 10 bonos de Emilia y cuánto cae cada uno si el rendimiento semestral sube 0,05 puntos. Con 7 % y cinco años: 708,92 y 332,66. Alarga el plazo: la nuda propiedad pesa cada vez menos del precio y es más sensible a la tasa.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-lab-5

## Precio de una emisión de bonos

Banco Ejemplo no emite 10 bonos: emite **20 000** de 1 000 cada uno, un empréstito de US$ 20 millones. El **precio de la emisión** es el de un bono por el número de bonos, y la fecha de colocación puede ser a un precio distinto del nominal.

**Ejemplo 10.17** (cuánto recibe el emisor). Con 20 000 bonos del ejemplo: a un rendimiento de 7 % nominal el mercado paga $20\,000\cdot1\,041{,}58=20\,831\,660{,}53$ (**sobre la par**, con prima); a 8 %, $20\,000\,000{,}00$ (**a la par**); y a 9 %, $19\,208\,728{,}18$ (**bajo la par**, con descuento). El emisor paga siempre los mismos cupones, $20\,000\cdot40=800\,000$ por semestre, y el reembolso de $20$ millones al final; lo que cambia es cuánto recibe hoy. Para el emisor, el rendimiento que exige el mercado es su **costo financiero**.

**Ejemplo 10.18** (el costo con gastos de colocación). Si los gastos de colocación (comisión del colocador, registro, imprenta) son el 1 % del nominal, el emisor recibe 990 por bono, no 1 000, aunque el bono se coloque a la par. Su costo es el rendimiento que cumple $990=40\,a_{\overline{10}|j}+1\,000\,v^{10}$: $j=4{,}1241\,\%$ por semestre, $8{,}2481\,\%$ nominal y $8{,}4182\,\%$ efectivo anual, contra el 8 % nominal que se ve en el cupón. Los gastos añaden 0,25 puntos al costo anual.

*Diagrama: **Lo que paga Emilia y lo que cuesta al emisor.** A la izquierda, el precio de 10 bonos con rendimientos de 7 %, 8 % y 9 %: 10 415,83; 10 000,00 y 9 604,36. A la derecha, el costo del emisor con gastos de colocación del 1 %: recibe 990 por bono y paga un rendimiento de 8,2481 % nominal.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#10-diagrama-10))

La sección cierra la fórmula del precio: dada la descripción de un bono, el precio, el rendimiento, la prima, el valor en libros y las dos mitades se calculan con las piezas de este capítulo. La sensibilidad del precio a la tasa, que aquí se ve como la pendiente de la curva, se mide con la **duración** y la **convexidad** del [cap. 12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html).

### Práctica (en la terminal): El rendimiento de un bono con `scipy.optimize.brentq`

Vas a calcular el precio del bono de Banco Ejemplo, hallar su rendimiento a partir de un precio de 980 con `brentq` y comprobar que al reponer ese rendimiento en la fórmula se recupera el precio. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `rendimiento_bono.py`. `numpy_financial` usa la convención de signos de flujo de caja: lo que se paga es negativo y lo que se recibe, positivo; por eso `npf.pv` devuelve el precio con signo menos.

```
"""Precio, Makeham y rendimiento del bono Banco Ejemplo 2032 (nominal 1000, cupón 8 % anual en semestres, 5 años).

Uso: python rendimiento_bono.py
numpy_financial usa la convención de signos de flujo de caja: lo que se paga es negativo.
"""
import numpy as np
import numpy_financial as npf
from scipy.optimize import brentq
import matplotlib.pyplot as plt

F, C, n, cupon = 1000.0, 1000.0, 10, 40.0   # nominal, reembolso, cupones, cupón por semestre

def precio(j):
    """Valor actual de los cupones y del reembolso a la tasa j por semestre."""
    return cupon * (1 - (1 + j) ** -n) / j + C * (1 + j) ** -n

def makeham(j):
    K = C * (1 + j) ** -n
    g = cupon / C
    return K + g / j * (C - K)

for rend in (0.07, 0.08, 0.09):
    j = rend / 2
    # npf.pv devuelve el precio con signo negativo (es lo que se paga)
    print(f"rendimiento {rend:.0%}: precio {precio(j):.2f}  Makeham {makeham(j):.2f}  npf.pv {-npf.pv(j, n, cupon, C):.2f}  (10 bonos: {10 * precio(j):.2f})")

# rendimiento para un precio de 980
j = brentq(lambda x: precio(x) - 980, 1e-6, 0.5)
print(f"j semestral = {j:.6f}  nominal anual = {2 * j:.4%}  efectivo anual = {(1 + j) ** 2 - 1:.4%}")
print(f"precio con ese rendimiento = {precio(j):.4f}")

# nuda propiedad y usufructo al 7 % nominal
j7 = 0.035
nuda = C * (1 + j7) ** -n
print(f"nuda propiedad = {nuda:.2f}  usufructo = {precio(j7) - nuda:.2f}")

# curva precio-rendimiento
r = np.linspace(0.02, 0.14, 200)
plt.figure(figsize=(7, 4.2))
plt.plot(r * 100, [precio(x / 2) for x in r])
plt.axhline(1000, linestyle="--", color="gray")
plt.axhline(980, linestyle=":", color="red")
plt.axvline(2 * j * 100, linestyle=":", color="red")
plt.xlabel("rendimiento nominal anual (%)")
plt.ylabel("precio (US$)")
plt.title("Precio del bono según el rendimiento")
plt.tight_layout()
plt.savefig("rendimiento_bono.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python rendimiento_bono.py
```

3. Mira la terminal y la figura `rendimiento_bono.png`.

**Qué observar:** los precios son 1 041,58; 1 000,00 y 960,44, y las tres columnas (la fórmula directa, la de Makeham y `npf.pv`) coinciden. Para el precio 980, `brentq` devuelve $j=0{,}042497$ por semestre, 8,4993 % nominal anual y 8,6799 % efectivo anual, y al reponerlo, el precio vuelve a salir 980. La nuda propiedad es 708,92 y el usufructo 332,66. En la figura, la curva baja y es convexa: la recta de 1 000 la corta en 8 %, y la de 980, en 8,4993 %.

> **En la práctica.** **Cada pantalla de precios.** En las pantallas de las mesas de dinero, los bonos se cotizan en **precio limpio** y el sistema de liquidación suma el interés corrido para el pago. Las funciones de hoja de cálculo `PRECIO` (precio limpio dado el rendimiento), `RENDTO` (rendimiento dado el precio) e `INT.ACUM` (interés corrido, *ACCRINT*) hacen estas cuentas, con las convenciones de conteo de días como parámetro; en Python, `numpy_financial` ofrece `pv` para el precio y `rate` para el rendimiento de bonos sin fracción de período, y QuantLib (`ql.FixedRateBond`, `ql.BondFunctions.cleanPrice` y `ql.BondFunctions.bondYield`) maneja calendarios, convenciones y fracciones. Los bonos se emiten con un **prospecto** (*prospectus*) que fija nominal, cupón, vencimiento y calendario; el registro de los títulos lo lleva un **depósito centralizado de valores** (*central securities depository*), y los mensajes de la operación circulan con formatos como ISO 20022. Un estado de cuenta de inversiones muestra, para cada bono, el valor nominal, el precio limpio, el interés corrido y el rendimiento al vencimiento: son las piezas de este capítulo.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula el precio del bono de Banco Ejemplo (cupón 40, reembolso 1 000, 10 semestres) con rendimiento nominal de 6 %, y lo que costarían los 10 bonos de Emilia.

**Pista.** $j=3\,\%$ por semestre; usa [(10.1)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-precio) o Makeham con $K=1\,000\cdot1{,}03^{-10}$.

**Solución.** $K=744{,}09$ y $P=744{,}09+\frac{0{,}04}{0{,}03}\cdot255{,}91=744{,}09+341{,}21=1\,085{,}30$. Los diez bonos cuestan $10\,853{,}02$. Es con prima, porque $j=3\,\%<g=4\,\%$.

**Ejercicio 10.2** ★☆☆. A Emilia le quedan 3 años (6 cupones semestrales) a un bono idéntico. ¿Cuánto debería pagar con rendimiento nominal de 9 %?

**Pista.** $n=6$, $j=4{,}5\,\%$, $K=1\,000\cdot1{,}045^{-6}$.

**Solución.** $K=767{,}90$ y $P=767{,}90+\frac{0{,}04}{0{,}045}\cdot232{,}10=767{,}90+206{,}31=974{,}21$. Menos descuento que con 10 cupones, porque con menos tiempo, la diferencia entre cupón y rendimiento pesa menos.

**Ejercicio 10.3** ★★☆. Demuestra que si $j>0$ y $g>0$, el precio es una función convexa de $j$.

**Pista.** Deriva dos veces $P(j)=\sum Fr(1+j)^{-t}+C(1+j)^{-n}$.

**Solución.** $P''(j)=\sum_{t=1}^nFr\,t(t+1)(1+j)^{-t-2}+C\,n(n+1)(1+j)^{-n-2}>0$. Una función con segunda derivada positiva es convexa. Esto explica la curvatura de la figura: una baja de la tasa sube el precio más de lo que una alza igual lo baja.

**Ejercicio 10.4** ★★☆. Usa la fórmula de Makeham para demostrar que, a la tasa $j$, el precio del bono con cupón $g=j$ es exactamente $C$, y que al duplicar el plazo manteniendo $g>j$ la prima aumenta.

**Pista.** $P-C=\frac{g-j}{j}(C-K)$, y mira cómo cambia $K=Cv^n$ cuando crece $n$.

**Solución.** Con $g=j$ el factor $(g-j)/j$ es cero y $P=C$. Si $g>j$ y $n$ crece, $K=Cv^n$ decrece, $C-K$ crece y la prima $P-C=\frac{g-j}{j}(C-K)$ crece: a más plazo, más cupones por encima de lo que exige el mercado, y más prima.

**Ejercicio 10.5** ★★☆. Con la aproximación [(10.5)](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html#eq:mf10-aprox), estima el rendimiento nominal anual para un precio de 1 020 del bono de Emilia (10 semestres, cupón 40, reembolso 1 000) y compáralo con el valor exacto, 7,5128 % nominal anual.

**Pista.** $j\approx(40+(1\,000-1\,020)/10)/((1\,000+1\,020)/2)$.

**Solución.** $j\approx(40-2)/1\,010=3{,}7624\,\%$ por semestre, es decir, 7,5248 % nominal anual. El valor exacto, con `brentq`, es $j=3{,}7564\,\%$, es decir 7,5128 % nominal anual: la aproximación se equivoca en 0,012 puntos porcentuales.

**Ejercicio 10.6** ★★★. Demuestra que las amortizaciones de la prima forman una progresión geométrica de razón $1+j$ y que su suma es $P-C$. Verifícalo con las cifras de Emilia: $A_1=3{,}54$, $A_{10}=4{,}83$.

**Pista.** $A_{k+1}-A_k=-j(B_k-B_{k-1})$, y $B_k-B_{k-1}=-A_k$. Compara $A_1(1+j)^9$ con $A_{10}$.

**Solución.** La demostración está en la proposición de la sección de la prima: $A_{k+1}=A_k(1+j)$ y $\sum A_k=P-C$. Numéricamente, $A_1=40-0{,}035\cdot1\,041{,}58=3{,}5446$ y $A_{10}=3{,}5446\cdot1{,}035^9=4{,}8309$; la suma es $A_1s_{\overline{10}|0{,}035}=3{,}5446\cdot11{,}7314=41{,}58=P-C$.

**Ejercicio 10.7** ★★☆. Emilia vende a un amigo el usufructo de sus 10 bonos por los primeros 4 cupones (dos años), con rendimiento nominal de 7 %. ¿Cuánto vale?

**Pista.** El usufructo de $k$ cupones es $Fr\,a_{\overline{k}|j}$ por bono; $a_{\overline{4}|0{,}035}=3{,}673079$.

**Solución.** Por bono, $40\cdot3{,}673079=146{,}92$; por los 10 bonos, $1\,469{,}23$. Es una parte del usufructo total de $3\,326{,}64$ de los 10 bonos: el 44 %.

**Ejercicio 10.8** ★★★. Para el bono de Emilia con $j=3{,}5\,\%$, demuestra que el precio sucio a mitad del primer semestre no es la media entre el valor inicial y el valor antes del cupón, y calcula la diferencia.

**Pista.** El sucio crece como $(1+j)^f$, que es convexa en $f$: compara con la interpolación lineal entre $1\,041{,}58$ y $1\,078{,}04$.

**Solución.** El sucio en $f=1/2$ es $1\,059{,}65$; la media de $1\,041{,}58$ y $1\,078{,}04$ es $1\,059{,}81$. El exponencial $(1+j)^f$ es convexo y queda por debajo de la cuerda: la diferencia es $0{,}16$. Por eso, restar el interés corrido lineal $Fr\cdot f$ del sucio exponencial deja un limpio que no coincide exactamente con la interpolación entre fechas: la diferencia es de centavos.

## Con la IA

### Prompt para la IA: Revisa mi precio de un bono

```
Te voy a pasar la descripción de un bono (nominal, cupón, frecuencia, plazo, reembolso) y el rendimiento que supongo. Revisa que yo use la tasa por período (el nominal anual dividido por las veces que se paga el cupón), que el número de períodos sea el de cupones y que el reembolso se descuente con el mismo exponente que el último cupón. Dime si el resultado debe ser prima, par o descuento y verifica con la fórmula de Makeham, sin darme el precio.
```

### Prompt para la IA: Explícame el precio limpio

```
Dame tres ejemplos de compra de un bono en días distintos de un semestre, con su precio sucio, interés corrido y precio limpio, y pregúntame cuál es cuál antes de decírmelo. Luego muéstrame cómo cambia el limpio si la tasa de mercado sube un punto, y por qué el sucio cae de golpe el día del cupón aunque el bono no haya perdido valor.
```

## La idea clave

El precio de un bono es el valor actual de sus cupones y de su reembolso a la tasa de rendimiento: $P=Fr\,a_{\overline{n}|j}+Cv^n$, y la fórmula de Makeham, $P=K+\frac gj(C-K)$, lo escribe con una sola potencia. El precio baja cuando el rendimiento sube; es mayor que el reembolso (prima) cuando el cupón supera al rendimiento, y menor (descuento) cuando es menor; y la prima o el descuento se amortizan cupón a cupón hasta que el valor en libros llega al reembolso. Entre cupones, el precio sucio incluye el interés corrido y el limpio lo resta; el rendimiento de un precio dado es único y se halla con un método numérico; el bono se parte en nuda propiedad (el reembolso) y usufructo (los cupones), y una emisión vale lo que vale cada bono por el número de bonos. **El precio de un bono y su rendimiento son la misma información: uno es el valor actual, el otro la tasa que lo produce.**

## Pruébate

### Pruébate

- **¿Cuánto cuesta el bono de Emilia con rendimiento de 7 %, 8 % y 9 % nominal?**
  Respuesta: 1 041,58; 1 000,00 y 960,44, con 40 de cupón semestral y reembolso de 1 000 en diez semestres.
- **¿Qué dice la fórmula de Makeham?**
  Respuesta: $P=K+\frac gj(C-K)$, con $K=Cv^n$ y $g=Fr/C$: el precio es el valor actual del reembolso más una fracción de lo que gana el reembolso por esperar.
- **¿Cuándo un bono se vende con prima?**
  Respuesta: Cuando la tasa de cupón $g$ supera al rendimiento $j$; entonces $P-C=\frac{g-j}{j}(C-K)>0$.
- **¿Cómo se amortiza la prima?**
  Respuesta: En progresión geométrica de razón $1+j$: cada cupón paga el interés del libro y el resto reduce la prima, hasta que el valor en libros es $C$.
- **¿Por qué se publica el precio limpio?**
  Respuesta: Porque el sucio sube todos los días y cae con el cupón; al restar el interés corrido no tiene diente de sierra y solo deriva suavemente hacia la par (amortización de la prima), además de reaccionar a la tasa del mercado.
- **¿Existe un único rendimiento para un precio dado?**
  Respuesta: Sí, mientras el precio esté entre 0 y $nFr+C$: el precio es continuo y estrictamente decreciente en $j$.
- **¿Qué son la nuda propiedad y el usufructo del bono?**
  Respuesta: La nuda propiedad es el valor actual del reembolso y el usufructo el de los cupones; suman el precio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los *strips* (bonos cupón cero fabricados separando los cupones y el principal de un bono del tesoro) y quién los arma?
   Pista: busca «treasury STRIPS how they are created».
2. ¿Qué significa «actual/actual» de la ISDA frente a actual/actual de los bonos del tesoro y por qué da otro interés corrido en un año bisiesto?
   Pista: busca «ISDA actual/actual vs ICMA actual/actual bond accrued interest leap year».
3. ¿Qué es un bono rescatable (*callable bond*) y cómo afecta al precio y al rendimiento?
   Pista: busca «callable bond yield to call».
4. ¿Qué es la curva de rendimientos y por qué cada bono se descuenta con tasas distintas según el plazo de cada flujo?
   Pista: busca «yield curve spot rates bond pricing» (es tema de [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html)).
5. ¿Qué es la calificación crediticia de un emisor y cómo se refleja en el rendimiento que exige el mercado?
   Pista: busca «credit spread bond rating yield».

## Para saber más

### Para saber más

- [Bond valuation](https://en.wikipedia.org/wiki/Bond_valuation) · el precio de un bono como valor actual, en inglés
- [Day count convention](https://en.wikipedia.org/wiki/Day_count_convention) · cómo se cuentan los días para el interés corrido, en inglés
- [Accrued interest](https://en.wikipedia.org/wiki/Accrued_interest) · el interés corrido y los precios limpio y sucio, en inglés
- [Usufruct](https://en.wikipedia.org/wiki/Usufruct) · la figura jurídica que separa uso y propiedad, en inglés
- [scipy.optimize.brentq](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.brentq.html) · el método numérico de la práctica, en inglés
- [QuantLib](https://www.quantlib.org/) · biblioteca libre de cálculo financiero con bonos, calendarios y convenciones, en inglés

---

# Empréstitos seriados y con sorteo: cuadros de amortización y vida de un bono

*Un banco no pide prestado a una sola persona: emite 10 000 títulos de 1 000 dólares y los reparte entre miles de ahorradores, y devuelve el dinero poco a poco, sorteando cada año qué títulos se reembolsan. ¿Cuántos títulos salen en cada sorteo? ¿Cuándo, en promedio, recuperará su dinero quien compró uno? Este capítulo construye el cuadro de amortización de un empréstito con anualidad constante y demuestra que los títulos reembolsados crecen un $i$ % cada año; calcula la probabilidad de que un título salga en cada sorteo, que es la fracción $a_k/N$; y define las tres vidas de un título, la probable, la media y la matemática, con la fórmula cerrada de la media y la sorpresa de que la matemática no depende de la tasa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) el prestamista era uno solo: el banco prestaba a Emilia y la cuota amortizaba una deuda con un nombre y apellido. En el [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) apareció el otro lado, el del banco que se endeuda emitiendo bonos. Este capítulo mira esa emisión desde adentro cuando no es un bono sino miles de títulos iguales que se devuelven en tramos: cuántos se reembolsan cada año, cómo se eligen y cuánto vive, en promedio, uno de ellos. La matemática es la del préstamo, con una novedad: la deuda es una cantidad de títulos que baja, y cuál título sale cada año lo decide el azar.

## Empréstitos seriados y con lotes

**Observación 11.1** (Las finanzas de Emilia). Emilia Tobar, la diseñadora independiente que recorre el curso, tiene ahorros que no quiere dejar en una cuenta. **Banco Ejemplo** anuncia un empréstito: emite **10 000 títulos de 1 000 dólares** a 10 años, con un **cupón del 6 % anual** y devolución por sorteo. Emilia suscribe **10 títulos**, o sea 10 000 dólares. El banco recibe 10 millones de dólares hoy y se compromete a pagar una **anualidad constante** cada año; Emilia no sabe en qué año le devolverán cada título, y ese «no sabe» es el tema del capítulo. Es otra emisión de Banco Ejemplo, distinta del bono 2032 y de la emisión de 20 000 bonos del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html).

> **Imagínalo así.** Piensa en una rifa al revés. Diez mil personas prestaron mil dólares cada una a la misma deuda; cada diciembre se sacan unas cuantas papeletas de una urna y a esas se les devuelve el dinero. Las demás siguen cobrando su cupón. Nadie sabe cuál es la suya hasta el sorteo, pero todos saben cuántas papeletas salen cada año y cuántas tuvo la urna.

Un **empréstito** (*bond issue*, *loan issue*) es una deuda que un emisor divide en muchos **títulos** (*bonds*, *certificates*) iguales, cada uno con su valor nominal $F$, y coloca entre muchos prestamistas. Quien compra un título cobra el **cupón** (*coupon*), un interés de $iF$ por año mientras el título está vivo, y recibe el reembolso de $F$ cuando el título se **amortiza** (*is redeemed*). Con $N$ títulos emitidos, la deuda es $NF$ y el emisor la devuelve en $n$ años.

*Diagrama: **La emisión en la línea de tiempo.** En el año 0 Banco Ejemplo recibe 10 000 000 de dólares (flecha hacia arriba); en cada uno de los años 1 a 10 paga una anualidad constante de $1\,358\,679{,}58$ dólares (flechas hacia abajo, todas iguales). Cada anualidad reúne el cupón del 6 % de los títulos que siguen vivos y el reembolso de los que salen en el sorteo de ese año.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-1))

La forma del reembolso distingue varios tipos de empréstito. En el **sorteo de títulos** se extraen números individuales: cada título es una bola. En el empréstito **seriado** (*serial issue*) los títulos se agrupan en **series** (*series*) y cada año se reembolsa una serie completa, en un orden fijado de antemano o sorteado entre las series; no hay que sacar un número por título, sino uno por serie, y la administración es más simple. En el empréstito **con lotes** (*lottery bond*, *prize bond*), además del reembolso, cada sorteo reparte **premios**, los lotes, entre los títulos vivos; a cambio, el cupón es más bajo, porque parte del interés se paga como posibilidad de ganar.

*Diagrama: **Tres formas de reembolsar.** A la izquierda, sorteo de títulos sueltos: cada título es una bola y cada año se extrae una cantidad $a_k$. En el centro, empréstito seriado: se agrupan en series y sale una completa. A la derecha, con lotes: sorteo de amortización y, aparte, un sorteo de premios entre los títulos vivos (las estrellas).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-2))

Los tres comparten el mecanismo financiero: la deuda baja por tramos y la anualidad paga interés más capital. Lo que cambia es **qué se sortea**. En todos, desde el punto de vista del dueño de un título, el año en que le devuelven su dinero es una variable aleatoria, y entenderla es el objetivo del capítulo.

## Formas de reembolso y sorteos

El cuadro de amortización de un empréstito se parece al de un préstamo ([cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html)): cada año hay un interés, una amortización y un saldo, solo que el saldo se cuenta en títulos. Las tres formas básicas de reembolsar son las del préstamo con otro nombre.

- **Anualidad constante** (*level payments*): cupón más reembolso suman lo mismo cada año. Es el sistema francés aplicado a títulos, y el del empréstito de Banco Ejemplo.
- **Amortización constante** (*equal redemptions*): sale la misma cantidad de títulos cada año, $N/n$; la anualidad baja con el interés.
- **Reembolso único** (*bullet*): todos los títulos salen en el último año.

El sorteo se hace ante un notario o un funcionario público, con las bolas numeradas del 1 al $N$ o con un programa que recibe una **semilla** pública (*seed*, el número inicial que fija toda la secuencia de azar). Cada año se repiten siete pasos, que el diagrama de flujo detalla: contar los títulos vivos, calcular el interés, restarlo de la anualidad, convertir lo que queda en un número entero de títulos, sortear, publicar y pagar, y actualizar.

*Diagrama: **El sorteo de cada año.** Uno: contar los títulos vivos $N_{k-1}$. Dos: calcular el interés $I=Fi\,N_{k-1}$. Tres: restarlo de la anualidad $A$. Cuatro: dividir lo que queda entre $F$ y redondear a un entero, $a_k$. Cinco: extraer $a_k$ números entre los vivos. Seis: publicar la lista y pagar. Siete: actualizar $N_k=N_{k-1}-a_k$ y repetir al año siguiente. El último año se reembolsa lo que quede.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-3))

Los títulos de un empréstito se anotan hoy en un registro electrónico de valores (un **depósito central de valores**, *central securities depository*) y no en papel, y el sorteo lo hace un programa auditable; el principio es el mismo que hace más de un siglo, y la mezcla de los números es una **permutación aleatoria** (*random shuffle*) de los $N$ títulos, que NumPy da con `rng.permutation(N)`.

### Los lotes y el premio esperado

En un empréstito con lotes hay un segundo sorteo. Supón que el emisor reparte cada año $p$ premios iguales, que suman un **fondo de lotes** $L$, entre los títulos vivos al empezar el año. Cada premio cae en un título elegido al azar. El valor de un lote para quien tiene un título es aleatorio, pero su esperanza es muy simple.

**Proposición 11.2** (premio esperado por título). Sea $N_{k-1}$ la cantidad de títulos vivos al empezar el año $k$ y $L$ el fondo de lotes que se reparte ese año entre ellos, un premio por título como máximo. Para un título cualquiera de los $N$ emitidos, el premio esperado del año $k$ es $L/N$, para todo $k=1,\dots,n$, aunque la cantidad de vivos baje con los años.

**Demostración · [Proposición 11.2](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-premio).** El título participa del sorteo de lotes del año $k$ si estaba vivo al empezar el año, y eso ocurre con probabilidad $N_{k-1}/N$ (lo demuestra la [Proposición 11.6](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-prob-sale) más adelante: es la probabilidad de no haber salido antes). Si participa, gana en promedio $L/N_{k-1}$, porque el fondo $L$ se reparte entre $N_{k-1}$ títulos con la misma probabilidad. El premio esperado es el producto,

$$
\frac{N_{k-1}}{N}\cdot\frac{L}{N_{k-1}}=\frac LN.\qquad\blacksquare
$$

∎

Con ese resultado, el precio de un título con lotes se calcula descontando el flujo esperado. Sea $j$ el rendimiento anual que exige quien compra. Un título entrega, en el año $k$, el cupón $iF$ si estaba vivo al empezar el año (probabilidad $N_{k-1}/N$), el reembolso $F$ si sale en ese sorteo (probabilidad $a_k/N$) y el premio esperado $L/N$. Por linealidad de la esperanza, el precio es

$$
P(j)=\sum_{k=1}^{n}\Bigl(iF\,\frac{N_{k-1}}{N}+F\,\frac{a_k}{N}+\frac LN\Bigr)(1+j)^{-k}.\tag{11.1}
$$

Los dos primeros términos son el valor de un empréstito sin lotes; el tercero suma el valor actual de una renta de $L/N$ por año, $\dfrac LN\,a_{\overline{n}|j}$.

**Ejemplo 11.3** (un empréstito con lotes de Banco Ejemplo). Banco Ejemplo estudia una segunda emisión de 10 000 títulos de 1 000 dólares a 10 años, pero con **cupón del 4 %** y un fondo de **50 000 dólares por año**, repartido en 10 premios de 5 000 dólares. Cada título espera $L/N=5$ dólares de premio por año. La anualidad se calcula con el cupón del 4 %. Para un comprador que exige el 6 %, el empréstito sin lotes valdría $907{,}43$ dólares por título, y los lotes aportan $5\,a_{\overline{10}|0{,}06}=5\cdot7{,}360087=36{,}80$, así que

$$
P(0{,}06)=907{,}43+36{,}80=944{,}23\ \text{dólares}.
$$

Quien compra a la par, 1 000 dólares, gana un rendimiento esperado de $4{,}8066\,\%$, la tasa $j$ que hace $P(j)=1\,000$. Como el precio queda bajo la par para el comprador que pide 6 %, el banco tendría que subir el cupón o el fondo para colocar la emisión a 1 000.

*Diagrama: **El dinero de un empréstito con lotes.** Banco Ejemplo paga tres cosas cada año: el cupón del 4 % a todos los títulos vivos, el reembolso de los $a_k$ títulos del sorteo de amortización y un fondo de lotes de 50 000 dólares en un sorteo aparte. El recuadro de abajo resume el flujo esperado de un título: cupón por la probabilidad de estar vivo, más 1 000 por la probabilidad de salir, más $L/N=5$ dólares.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-4))

> **Laboratorio interactivo: Empréstito con lotes: agrega premios a los sorteos y mira cambiar el precio de emisión y el rendimiento**
>
> Mueve el cupón $i$, el fondo anual de lotes $L$ y el rendimiento $j$ que exige quien compra. La curva azul es el precio de un título de 1 000 dólares en función del rendimiento exigido; la punteada gris es la del mismo empréstito sin lotes, y la línea naranja es la par. La lectura da el precio, lo que aportan los lotes y el rendimiento de quien compra a la par. Con cupón 4 %, fondo 50 000 y rendimiento 6 %, el precio es 944,23 y el rendimiento a la par 4,8066 %.
>
> Empréstito de 10 000 títulos de 1 000 a 10 años, con anualidad constante al cupón c. Cada título espera cobrar cada año L / 10 000 de premios, haya o no sido amortizado ese año antes.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-lab-4

El motivo económico del lote es el de una apuesta con valor esperado: quien compra paga un cupón menor a cambio de un premio que, para el conjunto de los suscriptores, vale lo mismo en promedio. Para el emisor, el costo esperado es el mismo que el de un cupón mayor; para el suscriptor, la incertidumbre es mayor. Una versión famosa y todavía vigente es la de los bonos del Estado de algunos países, que no pagan intereses y reparten un fondo de premios por sorteo mensual, y que se describen entre los enlaces del final.

## Construcción del cuadro de amortización de títulos

Con anualidad constante, el cuadro se construye con una sola idea, la que se vio en el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) para el sistema francés: el interés es un porcentaje de lo que se debe, y lo que sobra de la anualidad amortiza. Solo hay que escribirlo en títulos.

Sea $N$ la cantidad de títulos, $F$ su valor nominal (reembolsable a la par), $i$ el cupón anual, $n$ los años y $A$ la anualidad. Llama $N_k$ a los títulos vivos tras el sorteo del año $k$ (con $N_0=N$) y $a_k=N_{k-1}-N_k$ a los que salen en ese sorteo. Aquí $A$ es la anualidad del empréstito, no la función de monto del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html). El año $k$ el banco paga el cupón de los vivos al empezar el año, $iF\,N_{k-1}$, más el reembolso de los que salen, $F\,a_k$.

**Teorema 11.4** (cuadro de títulos con anualidad constante). En un empréstito de $N$ títulos de valor $F$ reembolsables a la par en $n$ años, con cupón $i>0$ y anualidad constante $A$, los títulos que salen en el sorteo del año $k$ son

$$
a_k=a_1\,(1+i)^{k-1},\qquad a_1=\frac{N}{s_{\overline{n}|}},\qquad A=\frac{NF}{a_{\overline{n}|}},\tag{11.2}
$$

con $s_{\overline{n}|}$ y $a_{\overline{n}|}$ calculados a la tasa $i$. Los títulos vivos tras el sorteo $k$ son $N_k=N\,a_{\overline{n-k}|}/a_{\overline{n}|}$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-cuadro).** El año $k$ la anualidad es $A=iF\,N_{k-1}+F\,a_k$, y el año $k+1$ es $A=iF\,N_k+F\,a_{k+1}$. Restando, $0=iF(N_k-N_{k-1})+F(a_{k+1}-a_k)$. Como $N_k-N_{k-1}=-a_k$, queda $a_{k+1}-a_k=i\,a_k$, es decir $a_{k+1}=(1+i)a_k$ y por inducción $a_k=a_1(1+i)^{k-1}$.

Todos los títulos se reembolsan, así que $\sum_{k=1}^na_k=N$, y la suma geométrica del [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html) da $a_1\sum_{k=1}^n(1+i)^{k-1}=a_1\,s_{\overline{n}|}=N$, de donde $a_1=N/s_{\overline{n}|}$. En el año 1, $A=iFN+Fa_1=FN\bigl(i+1/s_{\overline{n}|}\bigr)$. La identidad $\dfrac1{a_{\overline{n}|}}=\dfrac1{s_{\overline{n}|}}+i$ (se comprueba con $s_{\overline{n}|}=(1+i)^na_{\overline{n}|}$ y $i\,s_{\overline{n}|}=(1+i)^n-1$, o con la cuota de una renta) da $A=NF/a_{\overline{n}|}$.

Los vivos tras $k$ sorteos son $N_k=N-a_1s_{\overline{k}|}=N\bigl(1-s_{\overline{k}|}/s_{\overline{n}|}\bigr)$. Como $s_{\overline{n}|}-s_{\overline{k}|}=(1+i)^k s_{\overline{n-k}|}$ y $s_{\overline{m}|}=(1+i)^ma_{\overline{m}|}$,

$$
N_k=N\,\frac{(1+i)^ks_{\overline{n-k}|}}{s_{\overline{n}|}}=N\,\frac{(1+i)^{n}a_{\overline{n-k}|}}{(1+i)^na_{\overline{n}|}}=N\,\frac{a_{\overline{n-k}|}}{a_{\overline{n}|}}.\qquad\blacksquare
$$

∎

El resultado dice algo de sentido común: como cada año el interés baja (hay menos títulos vivos) y la anualidad no cambia, lo que sobra para amortizar sube, y sube exactamente al ritmo del cupón. Además, $F\,N_k=A\,a_{\overline{n-k}|}$: el saldo de la deuda es el valor actual de las anualidades que faltan, el **saldo prospectivo** del [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html).

**Ejemplo 11.5** (el cuadro de Banco Ejemplo). Con $N=10\,000$, $F=1\,000$, $i=6\,\%$ y $n=10$: $a_{\overline{10}|}=7{,}360087$ y $s_{\overline{10}|}=13{,}180795$, así que la anualidad es $A=10\,000\,000/7{,}360087=1\,358\,679{,}58$ dólares y el primer sorteo reembolsa $a_1=10\,000/13{,}180795=758{,}68$ títulos. Los siguientes crecen un 6 %:

$$
758{,}68;\ 804{,}20;\ 852{,}45;\ 903{,}60;\ 957{,}82;\ 1\,015{,}28;\ 1\,076{,}20;\ 1\,140{,}77;\ 1\,209{,}22;\ 1\,281{,}77,
$$

que suman $10\,000$. Los vivos al empezar el año 6 son $N_5=10\,000\cdot a_{\overline{5}|}/a_{\overline{10}|}=5\,723{,}25$.

*Diagrama: **Interés y capital en cada anualidad.** Cada barra mide $1\,358\,679{,}58$ dólares. La parte azul, el interés, baja de $600\,000$ en el año 1 a $76\,906{,}39$ en el año 10 porque hay menos títulos vivos; la verde, el capital que se reembolsa, sube de $758\,679{,}58$ a $1\,281\,773{,}19$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-5))

*Diagrama: **Títulos amortizados por año y su acumulado.** Las barras verdes son los $a_k$ teóricos, que crecen un 6 % al año de $758{,}68$ a $1\,281{,}77$. La curva azul es lo reembolsado hasta cada año; cruza la mitad de la emisión, $5\,000$ títulos, durante el año 6, que cierra con $5\,292{,}03$: ese año es la vida probable.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-6))

### El redondeo: un título no se parte

Los $a_k$ del teorema tienen decimales, y un título no se parte. El cuadro real **redondea** a enteros, y eso obliga a decidir cómo. Hay varios procedimientos y el prospecto de la emisión dice cuál se usa.

1. **Redondear el acumulado teórico**: con $S_k=a_1+\dots+a_k$, los títulos enteros del año $k$ son $\operatorname{red}(S_k)-\operatorname{red}(S_{k-1})$. Garantiza que el total sea $N$ y que ningún año se aparte más de un título del valor teórico. Es el procedimiento de la figura.
2. **Redondear cada año por separado**, y que el último año se lleve lo que quede.
3. **Parte entera con remanente**: se sortean tantos títulos como alcance el dinero ($\lfloor\cdot\rfloor$), y lo que sobra, menos de $F$, pasa al año siguiente.

En el empréstito de Banco Ejemplo, con el procedimiento 1, salen 759, 804, 852, 904, 958, 1 015, 1 076, 1 141, 1 209 y 1 282 títulos, que suman 10 000. Pero ahora el interés de cada año se calcula sobre los títulos vivos de verdad, no sobre los teóricos, y la anualidad ya no es exactamente constante: oscila entre $1\,358\,220$ y $1\,359\,100$ dólares, menos del $0{,}07\,\%$ de diferencia. Hay emisiones que corrigen la diferencia con un **fondo de regulación** (*equalization fund*) que guarda lo que sobra y cubre lo que falta; otras la dejan como está.

*Diagrama: **El cuadro real.** Para cada año: títulos vivos al empezar, títulos teóricos con dos decimales, títulos enteros que se sortean, la anualidad real que se paga y su diferencia con la teórica. La anualidad oscila alrededor de $1\,358\,679{,}58$ por el redondeo, de $-459{,}58$ a $+420{,}42$ dólares.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-7))

> **Laboratorio interactivo: Cuadro de amortización de títulos: cambia el número de títulos y la anualidad y mira cuántos se sortean cada año con el redondeo**
>
> Cambia el número de títulos $N$ y la anualidad $A$ (o elige la anualidad exacta para un plazo de 8, 10, 12 o 15 años) y el procedimiento de redondeo. La gráfica compara, para cada año, los títulos teóricos (contorno) con los enteros que se sortean (relleno), y abajo muestra cuánto se aparta la anualidad real de $A$. La tabla da el cuadro completo. Con 10 000 títulos y $1\,358\,679{,}58$ dólares sale el cuadro de Banco Ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-lab-2

## Probabilidad de que un título se amortice en cada sorteo

Falta lo más importante para quien tiene un título: ¿qué probabilidad tiene de que le toque en cada sorteo? Sea $K$ el año en que se reembolsa un título dado (por ejemplo, el número 7 349). Es una variable aleatoria con valores $1,\dots,n$.

**Proposición 11.6** (la probabilidad de salir en el sorteo k). En un sorteo en que cada año se extraen $a_k$ títulos al azar entre los vivos, un título cualquiera sale en el año $k$ con probabilidad

$$
P(K=k)=\frac{a_k}{N},\tag{11.3}
$$

y la probabilidad de salir en el sorteo $k$ sabiendo que vivía al empezar el año es $a_k/N_{k-1}$.

**Demostración · [Proposición 11.6](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-prob-sale).** **Por simetría.** El conjunto de los sorteos equivale a una permutación aleatoria de los $N$ títulos: los primeros $a_1$ de la lista salen en el año 1, los siguientes $a_2$ en el año 2, y así. Una permutación uniforme pone a cada título en cada posición con la misma probabilidad $1/N$, y el año $k$ ocupa $a_k$ posiciones, así que $P(K=k)=a_k/N$.

**Por probabilidades condicionales.** Dado que el título vive al empezar el año $k$, salir en ese sorteo es una elección de $a_k$ entre $N_{k-1}$ vivos, con probabilidad $a_k/N_{k-1}$. Sobrevivir a los sorteos $1,\dots,k-1$ tiene probabilidad

$$
\Bigl(1-\frac{a_1}{N_0}\Bigr)\Bigl(1-\frac{a_2}{N_1}\Bigr)\cdots\Bigl(1-\frac{a_{k-1}}{N_{k-2}}\Bigr)=\frac{N_1}{N_0}\cdot\frac{N_2}{N_1}\cdots\frac{N_{k-1}}{N_{k-2}}=\frac{N_{k-1}}{N},
$$

porque cada factor $1-a_j/N_{j-1}$ es $N_j/N_{j-1}$ y el producto se cancela en cadena. Multiplicando por la probabilidad condicional de salir en $k$, $\dfrac{N_{k-1}}{N}\cdot\dfrac{a_k}{N_{k-1}}=\dfrac{a_k}{N}$. $\blacksquare$

∎

La proposición tiene una consecuencia práctica llamativa: aunque la probabilidad de salir **sabiendo que sigues vivo** crece con los años (de $7{,}59\,\%$ en el primer sorteo a $100\,\%$ en el último), la probabilidad **vista desde el principio** es la fracción $a_k/N$, que crece mucho más despacio, de $7{,}59\,\%$ a $12{,}82\,\%$. Un título del último año no es «más probable» que uno del primero por la lotería, sino porque el cuadro pone más títulos en los años tardíos.

*Diagrama: **La tira de probabilidad.** La tira de longitud uno se reparte en diez tramos cuyo ancho es $a_k/N$, la probabilidad de salir en el sorteo $k$ ($7{,}59\,\%$ en el año 1, $12{,}82\,\%$ en el año 10). Debajo de cada tramo, la probabilidad condicional de salir en ese sorteo habiendo sobrevivido a los anteriores, $a_k/N_{k-1}$: de $7{,}59\,\%$ a $100\,\%$. El producto de las condicionales se cancela en cadena y deja el ancho del tramo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-8))

> **Laboratorio interactivo: Simula los sorteos de una emisión y mira la distribución del año de reembolso de un título**
>
> Cada emisión se simula sorteo a sorteo, con semilla 2026 y el generador `mulberry32` (un generador de números pseudoaleatorios muy pequeño: dada la semilla, produce siempre la misma lista de números entre 0 y 1): en el sorteo $k$, el título, si vive, sale con probabilidad $a_k/N_{k-1}$. Las barras son la frecuencia de salir cada año entre las emisiones simuladas; los puntos naranjas son la teoría $a_k/N$. Cambia la tasa, el plazo y el número de emisiones, y usa «Otra semilla». La lectura compara la vida media simulada con la teórica y lista los años en que salió tu título en las primeras diez emisiones.
>
> Cada emisión se simula sorteo a sorteo: en el sorteo k, el título, si sigue vivo, sale con probabilidad a_k dividido entre los títulos vivos. Todo con el generador mulberry32 y semilla 2026.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-lab-1

Con esto se responde la pregunta de varios títulos a la vez. Si Emilia tiene $m$ títulos y el sorteo del año $k$ extrae $a_k$ de los $N$, la cantidad $X_k$ de sus títulos que salen es una **hipergeométrica** (*hypergeometric*): $P(X_k=x)=\binom{a_k}{x}\binom{N-a_k}{m-x}\big/\binom Nm$, con esperanza $m\,a_k/N$ (el [cap. 8 de Probabilidad](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) la demuestra).

**Ejemplo 11.7** (los 10 títulos de Emilia). Con $m=10$ y $a_1=759$ títulos enteros del primer sorteo, Emilia espera recuperar $10\cdot759/10\,000=0{,}759$ títulos en el año 1. La probabilidad de que al menos uno de sus diez títulos salga ya en el primer sorteo es

$$
1-\frac{\binom{9\,241}{10}}{\binom{10\,000}{10}}=0{,}5460.
$$

Más de la mitad de las veces, Emilia recupera al menos un título el primer año aunque cada uno tenga solo $7{,}59\,\%$: con diez boletos, la probabilidad de algún premio se acerca a $1-(1-0{,}0759)^{10}=0{,}5459$, y la hipergeométrica casi la iguala porque $10\ll N$.

## Vida probable, vida media y vida matemática de un bono

El año en que sale un título es aleatorio, y se resume de tres maneras. Con $p_k=a_k/N$ la masa de $K$ y $v=(1+i)^{-1}$:

**Definición 11.8** (las tres vidas de un título). La **vida probable** (*probable life*) es el menor año $k$ en que lo reembolsado alcanza la mitad de la emisión, $\sum_{j\le k}a_j\ge N/2$: la mediana de $K$. La **vida media** (*average life*, *expected life*) es la esperanza de $K$,

$$
\bar k=E(K)=\sum_{k=1}^nk\,\frac{a_k}{N}.
$$

La **vida matemática** (*mathematical life*) es la vida media con cada año ponderado por su valor actual,

$$
\tilde k=\frac{\sum_k k\,a_kv^k}{\sum_ka_kv^k},
$$

el plazo medio de lo que se reembolsa visto desde hoy: la duración de Macaulay del capital que se devuelve (el [cap. 12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html) la define para cualquier flujo).

Estas tres palabras no son universales: los textos de habla hispana las usan con matices distintos, y aquí se fijan con estas definiciones. En el empréstito de Banco Ejemplo, al acumular $758{,}68+804{,}20+\dots$ se ve que el año 5 cierra con $4\,276{,}75$ títulos y el año 6 con $5\,292{,}03$: la **vida probable es 6 años**.

**Proposición 11.9** (la vida media y la vida matemática con anualidad constante). Con anualidad constante,

$$
\bar k=\frac1i\Bigl(\frac{n}{a_{\overline{n}|}}-1\Bigr),\qquad \tilde k=\frac{n+1}2.\tag{11.4}
$$

La primera vale para $i>0$ y no depende de $F$ ni de $N$; la segunda no depende de la tasa de cupón $i$ siempre que se descuente a esa misma tasa, la del cupón.

**Demostración · [Proposición 11.9](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-vidas).** **La vida media.** Con $a_k/N=(1+i)^{k-1}/s_{\overline{n}|}$, $\bar k=\dfrac1{s_{\overline{n}|}}\sum_{k=1}^nk\,q^{k-1}$ con $q=1+i$. Derivando la suma geométrica $\sum_{k=0}^{n-1}q^k=(q^n-1)/(q-1)$ respecto de $q$ y sumando el término $k=n$:

$$
\sum_{k=1}^nk\,q^{k-1}=\frac{nq^{n-1}}{q-1}-\frac{q^n-1}{(q-1)^2}+nq^{n-1}=\frac{nq^n-s_{\overline{n}|}}{i},
$$

porque $\dfrac{nq^{n-1}}{i}+nq^{n-1}=\dfrac{nq^{n-1}(1+i)}{i}$ y $\dfrac{q^n-1}{i^2}=\dfrac{s_{\overline{n}|}}i$. Entonces

$$
\bar k=\frac{nq^n-s_{\overline{n}|}}{i\,s_{\overline{n}|}}=\frac1i\Bigl(\frac{n\,q^n}{s_{\overline{n}|}}-1\Bigr)=\frac1i\Bigl(\frac n{a_{\overline{n}|}}-1\Bigr),
$$

usando $q^n/s_{\overline{n}|}=1/a_{\overline{n}|}$.

**La vida matemática.** Aquí se descuenta a la misma tasa $i$ del cupón, con $v=(1+i)^{-1}$. Por [(11.2)](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#eq:mf11-ak), $a_kv^k=a_1(1+i)^{k-1}(1+i)^{-k}=a_1v$ no depende de $k$. Los pesos de la ponderación por valor actual son todos iguales y $\tilde k$ es el promedio simple de $1,\dots,n$, $(n+1)/2$. $\blacksquare$

∎

**Ejemplo 11.10** (las vidas de Banco Ejemplo). Con $n=10$ e $i=6\,\%$: $\bar k=\dfrac1{0{,}06}\Bigl(\dfrac{10}{7{,}360087}-1\Bigr)=\dfrac{0{,}358680}{0{,}06}=5{,}978$ años; $\tilde k=5{,}5$ años; la probable es 6. Las tres son parecidas pero distintas, y la matemática es la menor, como explica la proposición siguiente.

Es una propiedad curiosa que la vida matemática, con anualidad constante, valga siempre $(n+1)/2$, sin importar el valor de la tasa, mientras se descuente a la misma tasa del cupón: el cuadro está construido para que $a_kv^k$ sea constante. En cambio, la vida media **sí** depende de la tasa: cuanto más alto es el cupón, más se carga el reembolso hacia los últimos años. En el límite $i\to0$, la vida media tiende también a $(n+1)/2$, porque con tasa cero el reparto es parejo, $a_k=N/n$.

**Proposición 11.11** (la vida matemática no supera la media). Para cualquier reparto $\{a_k\}$ y cualquier tasa $i\ge0$, $\tilde k\le\bar k$.

**Demostración · [Proposición 11.11](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-orden).** Sea $K'$ una copia independiente de $K$ con la misma ley. Entonces $\tilde k=E(Kv^K)/E(v^K)$ y la afirmación $\tilde k\le\bar k=E(K)$ equivale a $E(Kv^K)\le E(K)E(v^K)$, es decir, a $\operatorname{Cov}(K,v^K)\le0$. Pero

$$
2\operatorname{Cov}(K,v^K)=E\bigl[(K-K')(v^K-v^{K'})\bigr]\le0,
$$

porque $K\mapsto K$ crece y $K\mapsto v^K$ decrece (si $i\ge0$ y $v\le1$), así que los dos factores tienen signos opuestos o son cero. La igualdad sale de desarrollar el producto y usar que $K$ y $K'$ son independientes. $\blacksquare$

∎

*Diagrama: **Las tres vidas sobre la distribución.** Barras de $P(K=k)=a_k/N$. Tres marcas verticales: la vida matemática en $5{,}5$, la vida media en $5{,}978$ y la vida probable en 6. Las dos últimas están casi juntas porque el reparto es suave; la matemática queda más a la izquierda porque el descuento resta peso a los años lejanos.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-9))

*Diagrama: **Qué sale de qué.** Anualidad constante y títulos vivos que bajan dan $a_{k+1}=(1+i)a_k$; de ahí, $a_k=N(1+i)^{k-1}/s_{\overline{n}|}$. Con la simetría del sorteo, $P(K=k)=a_k/N$. De esa distribución salen la vida media, $\tfrac1i(n/a_{\overline{n}|}-1)=5{,}978$, y la vida matemática, que vale $(n+1)/2$ porque $a_kv^k$ es constante.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-diagrama-10))

> **Laboratorio interactivo: Vida probable, media y matemática: mira las tres sobre la distribución del año de reembolso y cuál de ellas depende de la tasa**
>
> Elige cómo se reparte el reembolso (anualidad constante, capital igual, capital creciente 15 % o todo al final) y mueve la tasa $i$ y el plazo $n$. Arriba, la distribución $a_k/N$ con las tres vidas marcadas; abajo, cada vida como función de la tasa de 0 % a 15 %. La lectura dice cuál se mueve con la tasa: con anualidad constante la que no depende es la matemática; con capital igual, la que no depende es la media.
>
> La vida matemática pondera cada año por el factor de descuento v^k: es la vida media «a valor actual». Mira cuál de las tres líneas de abajo se mueve con la tasa según el reparto.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#11-lab-3

### Práctica (en la terminal): Diez mil emisiones con sorteo: la vida media de un título

Vas a simular con NumPy 10 000 emisiones del empréstito de Banco Ejemplo, en cada una mezclar los 10 000 títulos y registrar el año en que sale el título número 0, para estimar su vida media y compararla con la fórmula cerrada. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `emprestito_sorteo.py` dentro de `matematica-financiera`. `numpy_financial` usa la convención de signos de flujo de caja, en la que lo que se paga es negativo: por eso `npf.pmt` devuelve la anualidad con signo negativo y el programa la cambia de signo.

```
"""Empréstito por sorteo de Banco Ejemplo: cuadro de amortización y simulación de la vida de un título.

Uso: python emprestito_sorteo.py
"""
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt

N, C, i, n = 10_000, 1_000, 0.06, 10

# numpy_financial usa la convención de signos de flujo de caja: lo que se paga es negativo.
anualidad = -npf.pmt(i, n, N * C)           # pmt devuelve -1 358 679,58 porque el banco "paga"
print(f"anualidad = {anualidad:,.2f}")

# Cuadro teórico: títulos amortizados cada año
vivos, teorico = float(N), []
for k in range(1, n + 1):
    interes = C * i * vivos
    a_k = (anualidad - interes) / C
    teorico.append(a_k)
    vivos -= a_k
teorico = np.array(teorico)
print("teóricos:", np.round(teorico, 2), " suma =", round(teorico.sum(), 2))

# Cuadro entero: redondeo del acumulado teórico
acum = np.round(np.cumsum(teorico)).astype(int)
entero = np.diff(np.concatenate(([0], acum)))
print("enteros :", entero, " suma =", entero.sum())

# Vida media del cuadro y fórmula cerrada
anios = np.arange(1, n + 1)
vida_cuadro = (anios * entero).sum() / N
a_n = npf.pv(i, n, -1)                       # a_{n|} al 6 %
vida_formula = (n / a_n - 1) / i
print(f"vida media del cuadro = {vida_cuadro:.4f}   fórmula (1/i)(n/a_n - 1) = {vida_formula:.4f}")

# Simulación: 10 000 emisiones; en cada una se mezclan los 10 000 títulos y el título número 0 cae en un año
rng = np.random.default_rng(2026)
anio_de_posicion = np.repeat(anios, entero)  # la posición j del sorteo recibe ese año
M = 10_000
anio_del_titulo = np.empty(M, dtype=int)
for e in range(M):
    orden = rng.permutation(N)               # orden de salida de los títulos
    posicion_del_titulo0 = np.argmax(orden == 0)
    anio_del_titulo[e] = anio_de_posicion[posicion_del_titulo0]
print(f"vida media simulada ({M} emisiones) = {anio_del_titulo.mean():.4f} ± {anio_del_titulo.std() / np.sqrt(M):.4f}")

frecuencia = np.bincount(anio_del_titulo, minlength=n + 1)[1:] / M
print("frecuencia simulada:", np.round(frecuencia, 4))
print("a_k / N            :", np.round(entero / N, 4))

plt.figure(figsize=(7, 4))
plt.bar(anios - 0.2, frecuencia, 0.4, label="simulación")
plt.bar(anios + 0.2, entero / N, 0.4, label="a_k / N del cuadro")
plt.xlabel("año de reembolso del título")
plt.ylabel("probabilidad")
plt.xticks(anios)
plt.legend()
plt.tight_layout()
plt.savefig("emprestito_sorteo.png", dpi=120)
plt.show()
```

2. Ejecútalo (tarda unos segundos):

```
python emprestito_sorteo.py
```

3. Mira la terminal y la figura `emprestito_sorteo.png`.

**Qué observar:** el programa imprime la anualidad `1,358,679.58` y los títulos teóricos `758.68 804.2 852.45 …` que suman 10 000, y el cuadro entero `759 804 852 904 958 1015 1076 1141 1209 1282`. La vida media del cuadro, $5{,}9780$, coincide con la fórmula $(1/i)(n/a_{\overline{n}|}-1)$. La simulación da una vida media de $5{,}95\pm0{,}03$ (con la semilla 2026 salió $5{,}9519\pm0{,}0284$), a menos de una desviación estándar del valor teórico, y las frecuencias simuladas `0.0766 0.0783 0.0851 …` siguen a $a_k/N$ (`0.0759 0.0804 0.0852 …`) con un error del orden de $1/\sqrt{10\,000}=0{,}01$. Cambia la semilla y comprueba que la media baila alrededor de $5{,}978$.

> **En la práctica.** **El sorteo y la vida media hoy.** Los empréstitos por sorteo clásicos casi no existen, pero su mecánica sigue viva. Los **bonos con amortización programada** y los **fondos de amortización** (*sinking funds*) de la deuda municipal y corporativa reembolsan tramos de la emisión cada año, y cuando el tramo es parcial, el depósito central de valores y el agente de pagos eligen **qué títulos se reembolsan** por sorteo o a prorrata entre los tenedores. Los **bonos con premios** (*lottery bonds*, *premium bonds*) de algunos Estados no pagan interés y reparten un fondo de premios por sorteo, justo el caso de los lotes de este capítulo, con el premio esperado $L/N$ como interés equivalente. La **vida media ponderada** (*weighted average life*, WAL) es la medida estándar de cuánto dura una emisión que se amortiza por tramos, y la usan las agencias calificadoras y los sistemas de gestión de activos y pasivos (ALM, *asset-liability management*) para comparar emisiones: es la vida media de este capítulo, con el flujo de capital como reparto. En una hoja de cálculo, el cuadro entero es una columna de `REDONDEAR` aplicada al acumulado; en Python, `numpy.random.Generator.permutation` mezcla los títulos y `numpy_financial.pmt` da la anualidad. En un core bancario, el sorteo debe ser reproducible: se publica la semilla o se hace ante notario, para que cualquier auditor pueda repetirlo.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Un empréstito de 5 000 títulos de 1 000 dólares a 8 años, con cupón del 5 % y anualidad constante. Calcula la anualidad, los títulos del primer sorteo y los del último.

**Pista.** $A=NF/a_{\overline{8}|0{,}05}$ y $a_1=N/s_{\overline{8}|0{,}05}$. El último es $a_8=a_1(1{,}05)^7$.

**Solución.** $a_{\overline{8}|0{,}05}=6{,}463213$ y $s_{\overline{8}|0{,}05}=9{,}549109$. La anualidad es $5\,000\,000/6{,}463213=773\,609{,}07$ dólares; el primer sorteo, $5\,000/9{,}549109=523{,}61$ títulos; el último, $523{,}61\cdot1{,}05^7=736{,}77$ títulos.

**Ejercicio 11.2** ★☆☆. En el empréstito de Banco Ejemplo, ¿cuántos títulos están vivos al empezar el año 4 y qué interés paga el banco ese año?

**Pista.** Los vivos al empezar el año 4 son $N_3=N\,a_{\overline{7}|}/a_{\overline{10}|}$. El interés es $0{,}06\cdot1\,000\cdot N_3$.

**Solución.** $a_{\overline{7}|}=5{,}582381$, así que $N_3=10\,000\cdot5{,}582381/7{,}360087=7\,584{,}67$ títulos. El interés del año 4 es $0{,}06\cdot1\,000\cdot7\,584{,}67=455\,080{,}06$ dólares, y el capital que se reembolsa es $1\,358\,679{,}58-455\,080{,}06=903\,599{,}52$, o sea $903{,}60$ títulos.

**Ejercicio 11.3** ★★☆. Demuestra que en un empréstito con amortización constante ($a_k=N/n$ para todo $k$), la vida media es $(n+1)/2$ para cualquier tasa, y que la vida matemática, en cambio, depende de la tasa.

**Pista.** La vida media es el promedio de $1,\dots,n$. La matemática pesa cada $k$ por $v^k$.

**Solución.** $\bar k=\frac1n\sum_{k=1}^nk=\frac{n+1}2$. La matemática es $\tilde k=\sum kv^k\big/\sum v^k$. Con $n=3$ e $i=0$ vale $2$; con $i=50\,\%$ ($v=2/3$), $\tilde k=\frac{2/3+2\cdot4/9+3\cdot8/27}{2/3+4/9+8/27}=\frac{(18+24+24)/27}{(18+12+8)/27}=\frac{66}{38}=1{,}737<2$. Depende de la tasa y es menor que la media, como dice la [Proposición 11.11](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-orden).

**Ejercicio 11.4** ★★☆. Verifica con los números de Banco Ejemplo que $\sum_ka_kv^k$ es constante, con $a_k=758{,}68\cdot1{,}06^{k-1}$ y $v=1/1{,}06$. ¿Cuánto vale esa constante $a_1v$?

**Pista.** $a_kv^k=a_1\cdot1{,}06^{k-1}\cdot1{,}06^{-k}$.

**Solución.** $a_kv^k=a_1/1{,}06=758{,}68/1{,}06\approx715{,}74$ para cada $k=1,\dots,10$: por ejemplo, $a_{10}v^{10}=1\,281{,}77/1{,}790848=715{,}74$. Los diez términos son iguales (suman $7\,157{,}4$), así que la ponderación por valor actual da el mismo peso a cada año y $\tilde k=5{,}5$.

**Ejercicio 11.5** ★★☆. Un empréstito con lotes de 20 000 títulos reparte un fondo de 120 000 dólares al año durante 6 años. ¿Cuál es el premio esperado de un título cada año y en total? ¿Cuánto vale ese premio esperado, hoy, para un comprador que exige 5 %?

**Pista.** Aplica la [Proposición 11.2](https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html#mf11-premio) y $a_{\overline{6}|0{,}05}=5{,}075692$.

**Solución.** Cada año, $120\,000/20\,000=6$ dólares; en 6 años, 36 dólares. Su valor actual es $6\,a_{\overline{6}|0{,}05}=6\cdot5{,}075692=30{,}45$ dólares por título.

**Ejercicio 11.6** ★★☆. Emilia tiene 10 títulos del empréstito de Banco Ejemplo. Calcula la probabilidad de que **ninguno** de sus diez títulos salga en los dos primeros sorteos, con la aproximación binomial.

**Pista.** Cada título evita los dos primeros sorteos con probabilidad $1-(a_1+a_2)/N$.

**Solución.** $(a_1+a_2)/N=1\,562{,}88/10\,000=0{,}156288$ y $(1-0{,}156288)^{10}=0{,}8437^{10}=0{,}1828$ (la binomial aproxima a la hipergeométrica porque son solo 10 de 10 000). Hay 18 % de probabilidad de que ninguno de sus títulos salga en los dos primeros años.

**Ejercicio 11.7** ★★★. Demuestra que en un empréstito con anualidad constante la vida media $\bar k$ crece con la tasa $i$ y que tiende a $(n+1)/2$ cuando $i\to0$.

**Pista.** Para el límite, desarrolla $a_{\overline{n}|}$ en potencias de $i$: $a_{\overline{n}|}=n-\frac{n(n+1)}2\,i+\dots$ Para el crecimiento, observa que $a_k/N$ pasa de uniforme a más cargado en los últimos años cuando $i$ sube.

**Solución.** Con $a_k/N=q^{k-1}/s_{\overline{n}|}$, la razón $p_{k+1}/p_k=q$ crece con $q$, así que la ley de $K$ con $q'>q$ domina a la de $q$ en razón de verosimilitudes monótona, y la esperanza de una función creciente ($k$) es mayor. Para el límite: $a_{\overline{n}|}=\sum_{k=1}^n(1+i)^{-k}=n-i\sum k+O(i^2)=n-\frac{n(n+1)}2i+O(i^2)$, así que $\dfrac n{a_{\overline{n}|}}=1+\frac{n+1}2i+O(i^2)$ y $\bar k=\dfrac1i\Bigl(\dfrac n{a_{\overline{n}|}}-1\Bigr)\to\dfrac{n+1}2$.

**Ejercicio 11.8** ★★★. Si el empréstito reembolsa con **prima de reembolso** $p$ (*redemption premium*: cada título sorteado recibe $F(1+p)$ en vez de $F$), con cupón $i$ y anualidad constante, ¿qué recurrencia cumplen los $a_k$?

**Pista.** Repite la resta de dos anualidades consecutivas del teorema, pero con el reembolso $F(1+p)\,a_k$.

**Solución.** $A=iF\,N_{k-1}+F(1+p)a_k=iF\,N_k+F(1+p)a_{k+1}$, y $N_k-N_{k-1}=-a_k$ da $(1+p)(a_{k+1}-a_k)=i\,a_k$, o sea $a_{k+1}=\bigl(1+\dfrac i{1+p}\bigr)a_k$. Con prima, los $a_k$ crecen a una tasa menor que el cupón.

## Con la IA

### Prompt para la IA: Revisa mi cuadro de títulos

```
Te voy a pasar el cuadro de amortización de un empréstito con anualidad constante, con $N$ títulos, valor $F$, cupón $i$ y $n$ años. Revisa que los títulos del año siguiente sean $(1+i)$ veces los del año anterior, que sumen $N$ y que el interés de cada año sea $iF$ por los títulos vivos al empezar el año. Señala el primer error sin darme el cuadro correcto.
```

### Prompt para la IA: Otra vida, otra tasa

```
Dame cuatro empréstitos distintos (anualidad constante, capital igual, capital creciente y reembolso único) y para cada uno pídeme que calcule a mano las tres vidas con una tasa que tú elijas. Corrígeme con la fórmula $\bar k$ y con la ponderación por $v^k$ cuando me equivoque, y dime cuál de las tres vidas no se movió con la tasa.
```

## La idea clave

Un empréstito por sorteo devuelve la deuda en tramos de títulos, y con anualidad constante los títulos reembolsados crecen a la tasa del cupón: $a_k=a_1(1+i)^{k-1}$, con $a_1=N/s_{\overline{n}|}$. El año en que sale un título dado es aleatorio, con probabilidad $a_k/N$ en cada año, y se resume con tres números: la vida probable, la mediana; la vida media, $\frac1i(n/a_{\overline{n}|}-1)$; y la vida matemática, ponderada por valor actual, que con anualidad constante vale $(n+1)/2$ sin importar la tasa. **En un empréstito por sorteo, el plazo de cada título es aleatorio y sus vidas probable, media y matemática lo resumen.**

## Pruébate

### Pruébate

- **¿Qué distingue un empréstito seriado de uno de sorteo de títulos?**
  Respuesta: En el seriado se agrupan los títulos en series y cada año se reembolsa una serie completa; en el de sorteo de títulos se extraen números individuales.
- **¿Cuánto vale el premio esperado por título y año en un empréstito con lotes de fondo $L$ y $N$ títulos?**
  Respuesta: $L/N$, el mismo todos los años aunque bajen los títulos vivos.
- **¿Qué cumplen los títulos amortizados con anualidad constante?**
  Respuesta: Crecen a la tasa del cupón: $a_{k+1}=(1+i)\,a_k$, con $a_1=N/s_{\overline{n}|}$.
- **¿Qué probabilidad tiene un título de salir en el sorteo $k$?**
  Respuesta: $a_k/N$, y la condicional de salir sabiendo que sigue vivo es $a_k/N_{k-1}$.
- **¿Por qué la vida matemática vale $(n+1)/2$ con anualidad constante?**
  Respuesta: Porque $a_kv^k$ es constante, así que la ponderación por valor actual da pesos iguales.
- **¿Cuál es la vida probable del empréstito de Banco Ejemplo?**
  Respuesta: 6 años: el año 5 acumula $4\,276{,}75$ títulos y el 6, $5\,292{,}03$, que pasa la mitad de la emisión.
- **¿Por qué un cuadro real no tiene anualidad exactamente constante?**
  Respuesta: Porque los títulos son enteros: el redondeo hace que el interés, calculado sobre los vivos reales, varíe unos dólares.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los *premium bonds* de algunos Estados y cómo se determina la «tasa» de su fondo de premios?
   Pista: busca «premium bonds prize fund rate monthly draw».
2. ¿En qué se diferencia la vida media ponderada (WAL) de la duración cuando los deudores pueden prepagar, y qué es un modelo de prepago, con su tasa de prepago condicional (*conditional prepayment rate*)?
   Pista: busca «WAL versus duration prepayment CPR PSA mortgage-backed».
3. ¿Cómo se puede auditar un sorteo cuya semilla es pública: qué fuentes de azar verificables evitan que alguien escoja la semilla a su favor?
   Pista: busca «verifiable randomness public beacon lottery audit seed».
4. ¿Qué es el algoritmo de Fisher-Yates y por qué sirve para sortear sin sesgo?
   Pista: busca «Fisher-Yates shuffle uniform permutation».
5. ¿Qué diferencia hay entre un *sinking fund* obligatorio y uno opcional, y cómo cambia lo que gana o pierde el tenedor?
   Pista: busca «mandatory vs optional sinking fund provision bond indenture».

## Para saber más

### Para saber más

- [Premium Bond](https://en.wikipedia.org/wiki/Premium_Bond) · el bono del Estado británico que paga premios por sorteo en vez de intereses, en inglés
- [Lottery bond](https://en.wikipedia.org/wiki/Lottery_bond) · bonos que combinan reembolso y premios por sorteo, y su historia, en inglés
- [Sinking fund](https://en.wikipedia.org/wiki/Sinking_fund) · el fondo de amortización que reembolsa una emisión por tramos, en inglés
- [Weighted-average life](https://en.wikipedia.org/wiki/Weighted-average_life) · la vida media de una emisión que se amortiza por tramos, en inglés
- [Fisher–Yates shuffle](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle) · el algoritmo para mezclar sin sesgo, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · las funciones pmt, pv y fv de la práctica, en inglés
- [numpy.random.Generator.permutation](https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.permutation.html) · la mezcla que hace el sorteo, en inglés

---

# Duración, convexidad e inmunización

*Emilia necesita 50 000 dólares dentro de 10 años para la universidad de Lara. Si compra un bono a 10 años y las tasas bajan, ¿gana o pierde? Y si compra dos bonos, uno a 5 y otro a 20 años, ¿puede arreglárselas para que no le importe lo que hagan las tasas? Este capítulo mide cuánto cambia el valor de un flujo cuando cambia la tasa: la derivada da la duración, la segunda derivada da la convexidad, y con las dos se aproxima el precio de un bono con un error que se calcula. Después demuestra el teorema de Redington: un balance con el mismo valor y la misma duración, y activos más dispersos que los pasivos, no pierde ante un cambio pequeño de tasas, y con un pasivo único y activos a los dos lados, no pierde ante ninguno. Termina con el límite del resultado: solo vale si la curva se mueve en paralelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) el precio de un bono salía de una fórmula con el rendimiento adentro, y se vio que si el rendimiento sube, el precio baja. Aquí se pregunta cuánto baja y se contesta con una derivada. La respuesta tiene un nombre, la **duración**, que se volvió la medida de riesgo de tasa de bancos, aseguradoras y fondos; y tiene una aplicación, la **inmunización**: armar un balance cuyo valor neto no se mueva cuando se mueve la tasa. Las demostraciones usan lo que se vio en [Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html) sobre derivadas y el desarrollo de Taylor.

## Sensibilidad del valor actual a la tasa: la derivada

> **Imagínalo así.** Una subasta de bonos es como un balancín. De un lado están los pagos futuros, del otro la tasa. Cuando la tasa sube, los pagos lejanos se hunden más que los cercanos, porque se descuentan durante más tiempo. La derivada dice qué tan inclinado queda el balancín por cada punto de tasa; la segunda derivada, qué tan curvo es el camino por el que se inclina.

**Observación 12.1** (Las finanzas de Emilia). **Emilia Tobar** quiere tener **50 000 dólares** dentro de 10 años para la universidad de **Lara**. Con la tasa plana de referencia del curso, 6 % efectivo anual, eso vale hoy $50\,000\,(1{,}06)^{-10}=27\,919{,}74$ dólares. Pero la tasa no se queda quieta: ¿qué pasa con ese valor si baja o sube un punto? Y si Emilia comprara bonos para tener la meta cubierta, ¿qué conviene comprar para que el cambio de la tasa no la dañe? Las dos preguntas tienen la misma herramienta, la derivada del valor actual respecto de la tasa.

Un **flujo** (*cash flow*) es una lista de pagos $F_t\ge0$ en los instantes $t$ (años, no necesariamente enteros). Su **valor actual** (*present value*) a la tasa efectiva anual $i>-1$ es

$$
V(i)=\sum_tF_t\,(1+i)^{-t}.\tag{12.1}
$$

Cada término es una función derivable de $i$. Como la suma es finita, se deriva término a término ([Cálculo, cap. 4](https://aaramirez.github.io/mate-calculo/04-derivada.html)):

$$
V'(i)=-\sum_tt\,F_t\,(1+i)^{-t-1},\qquad V''(i)=\sum_tt(t+1)\,F_t\,(1+i)^{-t-2}.\tag{12.2}
$$

**Proposición 12.2** (el valor baja y es convexo). Si todos los pagos son no negativos y alguno es positivo con $t>0$, para cada $i>-1$ se tiene $V'(i)<0$ y $V''(i)>0$: el valor actual **decrece y es convexo** como función de la tasa.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-V).** Por [(12.2)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-derivadas), $V'$ es la suma, cambiada de signo, de términos $tF_t(1+i)^{-t-1}\ge0$, de los cuales alguno es positivo (el del pago positivo con $t>0$); y $V''$ es la suma de términos $t(t+1)F_t(1+i)^{-t-2}\ge0$, y ese mismo término es positivo. Una función con segunda derivada positiva es convexa. $\blacksquare$

∎

*Diagrama: **El precio de un bono contra el rendimiento.** La curva azul es el precio del bono de Banco Ejemplo 2032 (cupón 8 % semestral, 5 años, el del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html)) para rendimientos nominales de 2 % a 14 %: decrece y se curva hacia arriba. En el 8 % el precio es $1\,000{,}00$. La recta punteada naranja es la tangente en ese punto y la parábola verde agrega el término de segundo orden. A cada lado se marca el precio exacto en 5 % y 11 %.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-1))

Dos consecuencias se leen en la figura. Primera: la recta tangente queda **por debajo** de la curva en todas partes, porque la curva es convexa: aproximar el precio con la tangente subestima. Segunda: la pendiente de la tangente, $V'(i)$, mide cuánto cambia el precio por unidad de tasa, y depende de cuánto valga el bono. Para comparar instrumentos de tamaños distintos conviene dividir por el precio, y eso lleva a la duración.

*Diagrama: **De la fórmula a la aproximación.** El valor $V(i)=\sum F_t(1+i)^{-t}$ se deriva una vez para dar $V'$ y la duración modificada $D^*=-V'/V$, y otra vez para dar $V''$ y la convexidad $\operatorname{Conv}=V''/V$. La duración de Macaulay es $D=D^*(1+i)$. Con las dos se aproxima el cambio relativo del precio: $\Delta V/V\approx-D^*\Delta i+\tfrac12\operatorname{Conv}\Delta i^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-2))

## Duración de Macaulay y duración modificada

**Definición 12.3** (duración modificada y duración de Macaulay). La **duración modificada** (*modified duration*) es la sensibilidad relativa del valor a la tasa,

$$
D^*(i)=-\frac{V'(i)}{V(i)}=\frac{\sum_ttF_t(1+i)^{-t-1}}{V(i)}.
$$

La **duración de Macaulay** (*Macaulay duration*), que Frederick Macaulay definió en 1938, es el **plazo medio ponderado** de los pagos, con pesos proporcionales a su valor actual:

$$
D(i)=\sum_tt\,w_t,\qquad w_t=\frac{F_t(1+i)^{-t}}{V(i)}.\tag{12.3}
$$

Los pesos son positivos y suman 1.

**Proposición 12.4** (relaciones de la duración). (a) $D^*(i)=D(i)/(1+i)$.

(b) $\min_tt\le D\le\max_tt$, y $D=n$ para un solo pago al plazo $n$ (un cupón cero).

(c) Con la **fuerza de interés** $\delta=\ln(1+i)$ del [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html), $V(\delta)=\sum F_te^{-\delta t}$ y $D=-\dfrac1V\dfrac{dV}{d\delta}$ **exactamente**: la duración de Macaulay es la semielasticidad del valor respecto de $\delta$.

(d) $\dfrac{dD}{d\delta}=-\operatorname{Var}_w(t)\le0$: la duración **baja** cuando la tasa sube.

**Demostración · [Proposición 12.4](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-relaciones).** (a) $D^*=\dfrac{\sum_ttF_t(1+i)^{-t}}{V}\cdot\dfrac1{1+i}=\dfrac D{1+i}$, por [(12.3)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-macaulay) y [(12.2)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-derivadas).

(b) $D$ es un promedio de los $t$ con pesos positivos que suman 1, así que queda entre el mínimo y el máximo; con un solo pago en $n$ todos los pesos están en $t=n$.

(c) $\dfrac{dV}{d\delta}=-\sum_ttF_te^{-\delta t}$, y dividiendo por $V$ y cambiando de signo sale $\sum tw_t=D$. En términos de $i$, por la regla de la cadena $\frac{dV}{di}=\frac{dV}{d\delta}\frac{d\delta}{di}=\frac1{1+i}\frac{dV}{d\delta}$, que es (a).

(d) $D=-V_\delta/V$ y $\dfrac{dD}{d\delta}=-\dfrac{V_{\delta\delta}V-V_\delta^2}{V^2}=-\Bigl(\dfrac{V_{\delta\delta}}V-D^2\Bigr)$. Pero $V_{\delta\delta}/V=\sum t^2w_t=E_w(t^2)$, así que el paréntesis es $E_w(t^2)-E_w(t)^2=\operatorname{Var}_w(t)$, que no es negativa. $\blacksquare$

∎

Con (b) y (d) se leen las propiedades que usan los gestores: el cupón cero tiene duración igual a su plazo; un bono con cupones tiene duración menor que su plazo, porque devuelve algo antes; y a mayor rendimiento, menor duración (estrictamente, salvo con un solo pago, cuya duración es su plazo para cualquier tasa).

**Ejemplo 12.5** (la duración del bono de Banco Ejemplo). El bono 2032 del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) paga 40 dólares cada semestre y 1 000 más al final del semestre 10. Con el rendimiento nominal semestral del 8 % (4 % por semestre) vale $1\,000{,}00$. Los valores actuales de los diez pagos son $38{,}46;\ 36{,}98;\ \dots;\ 702{,}59$, y sus plazos, $0{,}5;\ 1;\ \dots;\ 5$ años. La media ponderada es

$$
D=\sum t\,w_t=4{,}2177\ \text{años},\qquad D^*=\frac{4{,}2177}{1{,}04}=4{,}0554.
$$

(El divisor es $1+j=1{,}04$, con $j$ el rendimiento por período del bono, porque la tasa se mide en el período de pago.) Un cupón cero que durara 4,2177 años reaccionaría igual a un cambio pequeño de la tasa.

*Diagrama: **La duración como centro de gravedad.** Cada barra es el valor actual de un pago del bono 2032 al 8 %: de $38{,}46$ en el semestre 1 a $702{,}59$ en el semestre 10 (el último pago, 1 040). Sobre una regla de años, el punto donde se equilibra es la duración, $4{,}2177$ años, a la derecha de la mitad porque el último pago pesa un 70 % del valor (702,59 de 1 000).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-3))

> **Laboratorio interactivo: La duración como centro de gravedad: mira los flujos como pesos sobre la línea de tiempo y el punto de equilibrio moverse con la tasa**
>
> Elige un instrumento (el bono 2032, un cupón cero a 10 años o el plan de ahorro de Emilia) y arrastra el triángulo de apoyo a lo largo de la regla, con el ratón, el dedo o el deslizador. La regla se inclina hacia donde pesa más el valor actual de los pagos; en equilibrio, el apoyo está en la duración de Macaulay. Sube el rendimiento y los pagos lejanos pesan menos: la duración baja. Con el bono al 8 %, la duración es 4,2177 años.
>
> Arrastra el triángulo (o usa el deslizador). La regla se inclina hacia donde está el peso. Sube el rendimiento: los pagos lejanos pesan menos y la duración baja.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-3

*Diagrama: **La duración de seis instrumentos.** Cupón cero a 5 años: 5. Plan de ahorro de Emilia (10 pagos anuales iguales al 6 %): $5{,}0220$. Bono 2032 al 8 %: $4{,}2177$. Cupón cero a 10 años: 10. Perpetuidad al 6 %: $17{,}6667$. Cupón cero a 20 años: 20. Solo el cupón cero tiene duración igual a su plazo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-4))

Dos duraciones se calculan con fórmulas cerradas de capítulos anteriores. Para una **renta constante** de $n$ pagos al final de cada año, $\sum tv^t=(Ia)_{\overline{n}|}$ del [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html), y

$$
D=\frac{(Ia)_{\overline{n}|}}{a_{\overline{n}|}}=\frac{\ddot a_{\overline{n}|}-nv^n}{i\,a_{\overline{n}|}}.
$$

Para el plan de ahorro de Emilia al 6 %, $D=36{,}962408/7{,}360087=5{,}0220$ años. Para una **perpetuidad** de 1 al final de cada año, $\sum tv^t=(1+i)/i^2$ y $V=1/i$, así que $D=(1+i)/i$, que al 6 % es $17{,}6667$ años. Esta es una serie infinita, y se deriva término a término porque es una serie de potencias en $v$ con $|v|<1$: dentro de su radio de convergencia una serie de potencias se puede derivar término a término. Por eso $\sum tv^t=v/(1-v)^2$.

## Convexidad y la aproximación de segundo orden

La duración es la primera derivada y da una **recta**. Como $V$ es convexa, la recta se queda corta. El segundo término del desarrollo de Taylor repara el error, y su coeficiente es la convexidad.

**Definición 12.6** (convexidad). La **convexidad** (*convexity*) es la segunda derivada relativa del valor,

$$
\operatorname{Conv}(i)=\frac{V''(i)}{V(i)}=\frac{\sum_tt(t+1)F_t(1+i)^{-t-2}}{V(i)}.\tag{12.4}
$$

El **desarrollo de Taylor** de segundo orden de $V$ alrededor de $i$ ([Cálculo, cap. 7](https://aaramirez.github.io/mate-calculo/07-taylor.html)), dividido por $V(i)$, da la aproximación que sirve en la práctica:

$$
\frac{V(i+\Delta)-V(i)}{V(i)}\approx-D^*\,\Delta+\tfrac12\operatorname{Conv}\,\Delta^2.\tag{12.5}
$$

El primer término es la aproximación por duración; el segundo, la corrección por convexidad.

**Proposición 12.7** (la convexidad mide la dispersión). Con $D$ la duración de Macaulay y $\operatorname{Var}_w(t)=\sum w_t(t-D)^2$ la varianza de los plazos con los pesos de [(12.3)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-macaulay),

$$
\operatorname{Conv}=\frac{D^2+D+\operatorname{Var}_w(t)}{(1+i)^2}.\tag{12.6}
$$

A igual duración, más dispersión de los plazos significa más convexidad.

**Demostración · [Proposición 12.7](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-conv-disp).** Como $t(t+1)=t^2+t$, [(12.4)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-conv) da $\operatorname{Conv}=(1+i)^{-2}\sum w_t(t^2+t)=(1+i)^{-2}\bigl(E_w(t^2)+E_w(t)\bigr)$. Con $E_w(t)=D$ y $E_w(t^2)=D^2+\operatorname{Var}_w(t)$ sale la fórmula. $\blacksquare$

∎

Para un cupón cero a $n$ años, la varianza es cero y $\operatorname{Conv}=n(n+1)/(1+i)^2$. Para los bonos del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html), con pagos en el período $1/m$ de año, las fórmulas son las mismas con el tiempo medido en períodos, y al volver a años se divide $D$ entre $m$ y $\operatorname{Conv}$ entre $m^2$.

**Ejemplo 12.8** (duración y convexidad del bono 2032). Con el rendimiento 8 % nominal semestral, el bono vale $1\,000{,}00$, su duración de Macaulay es $4{,}2177$ años, la modificada $4{,}0554$ y la convexidad, en años al cuadrado, $20{,}1886$. Si el rendimiento sube 1 punto, la aproximación por duración da $1\,000(1-0{,}040554)=959{,}45$; con convexidad, $959{,}45+\tfrac12\cdot1\,000\cdot20{,}1886\cdot0{,}0001\approx960{,}45$; el precio exacto es $960{,}44$. Si sube 3 puntos: $878{,}34$ y $887{,}42$ contra $886{,}94$ exacto.

**Proposición 12.9** (el signo del error). Con flujos no negativos: (a) la aproximación por duración **siempre subestima** el precio, para cualquier $\Delta\ne0$; (b) la aproximación de segundo orden **subestima** si la tasa baja ($\Delta<0$) y **sobrestima** si sube ($\Delta>0$).

**Demostración · [Proposición 12.9](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-error).** (a) $V$ es convexa por la [Proposición 12.2](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-V), así que queda por encima de su tangente. (b) Por Taylor con resto de Lagrange, $V(i+\Delta)=V+V'\Delta+\tfrac12V''\Delta^2+\tfrac16V'''(\xi)\Delta^3$ para algún $\xi$ entre $i$ y $i+\Delta$. Derivando [(12.2)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-derivadas) otra vez, $V'''=-\sum t(t+1)(t+2)F_t(1+i)^{-t-3}<0$. Entonces el error, definido siempre como **aproximación menos exacto**, es $-\tfrac16V'''(\xi)\Delta^3$: negativo si $\Delta<0$ (la aproximación subestima) y positivo si $\Delta>0$ (sobrestima). En (a), ese error es menos la distancia de la curva a su tangente, y es negativo. $\blacksquare$

∎

*Diagrama: **Los errores de las dos aproximaciones.** Para cambios del rendimiento de $-3$ puntos, $-1$ punto, $+1$ punto y $+3$ puntos, el error en dólares, siempre aproximación menos exacto, de la aproximación por duración (naranja: $-9{,}62$; $-1{,}03$; $-0{,}99$; $-8{,}60$) y el de duración y convexidad (verde: $-0{,}53$; $-0{,}02$; $+0{,}02$; $+0{,}49$). El de la duración es siempre negativo (subestima); el de la convexidad cambia de signo: subestima si el rendimiento baja y sobrestima si sube.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-5))

> **Laboratorio interactivo: Mueve la tasa y compara el precio exacto con la aproximación de duración y con la de duración y convexidad**
>
> Elige el instrumento y mueve el cambio del rendimiento $\Delta y$ de $-6$ a $+6$ puntos. La curva azul es el precio exacto, la recta naranja punteada usa solo la duración y la parábola verde agrega la convexidad. La lectura da los tres precios, los errores y, en el punto de partida, el precio, la duración de Macaulay, la modificada y la convexidad. Con el bono 2032 al 8 %, $\Delta y=+3$ puntos: exacto $886{,}94$, duración $878{,}34$, con convexidad $887{,}42$.
>
> El punto de partida es el rendimiento de la etiqueta. La recta usa solo la duración modificada; la parábola agrega la convexidad. Nota: la tasa es nominal anual convertible en el período del instrumento (semestral para el bono, anual para los otros).
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-1

### Práctica (en la terminal): La duración y la convexidad de un bono con NumPy

Vas a calcular la duración, la modificada y la convexidad del bono 2032 a partir de sus flujos, a comprobar que $-P'/P$ coincide con la duración modificada y a comparar la aproximación con el precio exacto para cambios de $\pm1\,\%$ y $\pm3\,\%$. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `duracion_bono.py` dentro de `matematica-financiera`. `numpy_financial` usa la convención de signos de flujo de caja, en la que lo que se paga es negativo: por eso en el control con `npf.pv` los pagos van con signo negativo y el resultado sale positivo.

```
"""Duración y convexidad del bono Banco Ejemplo 2032 y el error de las aproximaciones.

Uso: python duracion_bono.py
"""
import numpy as np
import numpy_financial as npf
import pandas as pd
import matplotlib.pyplot as plt

# 10 cupones semestrales de 40 y el reembolso de 1 000 en el último
flujos = np.full(10, 40.0)
flujos[-1] += 1000.0
t = np.arange(1, 11)                 # semestres

def precio(y):
    """Precio con rendimiento nominal anual y, convertible semestralmente."""
    return (flujos / (1 + y / 2) ** t).sum()

y0 = 0.08
j = y0 / 2
P0 = precio(y0)
vp = flujos / (1 + j) ** t

macaulay = (t * vp).sum() / P0 / 2                      # en años
modificada = macaulay / (1 + j)
convexidad = (flujos * t * (t + 1) / (1 + j) ** (t + 2)).sum() / P0 / 4   # en años²
print(f"precio {P0:.2f}  Macaulay {macaulay:.4f}  modificada {modificada:.4f}  convexidad {convexidad:.4f}")

# numpy_financial usa la convención de signos de flujo de caja: lo que se paga es negativo
print("control con npf.pv:", round(npf.pv(j, 10, -40, -1000), 2))

# la derivada numérica de P respecto de y debe ser -P·D*
h = 1e-6
print("-P'/P numérica:", round(-(precio(y0 + h) - precio(y0 - h)) / (2 * h) / P0, 4))

filas = []
for dy in (-0.03, -0.01, 0.01, 0.03):
    exacto = precio(y0 + dy)
    lineal = P0 * (1 - modificada * dy)
    cuadratica = P0 * (1 - modificada * dy + 0.5 * convexidad * dy ** 2)
    filas.append({"dy": f"{dy:+.0%}", "exacto": exacto, "duración": lineal, "dur.+conv.": cuadratica,
                  "error dur.": lineal - exacto, "error dur.+conv.": cuadratica - exacto})
tabla = pd.DataFrame(filas).set_index("dy")
print(tabla.round(2).to_string())

ys = np.linspace(0.02, 0.14, 200)
plt.figure(figsize=(7, 4.2))
plt.plot(ys, [precio(y) for y in ys], label="exacto")
plt.plot(ys, P0 * (1 - modificada * (ys - y0)), "--", label="duración")
plt.plot(ys, P0 * (1 - modificada * (ys - y0) + 0.5 * convexidad * (ys - y0) ** 2), ":", label="duración y convexidad")
plt.ylim(700, 1400)
plt.xlabel("rendimiento nominal anual")
plt.ylabel("precio")
plt.legend()
plt.tight_layout()
plt.savefig("duracion_bono.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python duracion_bono.py
```

3. Mira la terminal y la figura `duracion_bono.png`.

**Qué observar:** la terminal imprime `precio 1000.00 Macaulay 4.2177 modificada 4.0554 convexidad 20.1886`, y el control con `npf.pv` da `1000.0`. La derivada numérica `-P'/P` da `4.0554`, igual a la duración modificada. En la tabla, el error de la aproximación por duración es siempre negativo y crece rápido con el cambio: `-1.03` y `-0.99` para $\pm1\,\%$, pero `-9.62` y `-8.60` para $\pm3\,\%$ (unas nueve veces más para un cambio tres veces mayor, porque el error crece como $\Delta^2$). Con convexidad, los errores son `-0.02` y `0.02` para $\pm1\,\%$ y `-0.53` y `0.49` para $\pm3\,\%$: la recta deja de servir a partir de uno o dos puntos, y la parábola aguanta hasta tres. En la figura se ve la recta debajo de la curva y la parábola pegada a ella.

> **En la práctica.** **Duración y convexidad en las mesas de dinero y en las hojas de cálculo.** Las hojas de cálculo traen `DURACION` (duración de Macaulay) y `DURACION.MODIF` (la modificada) para un bono con fecha de liquidación, vencimiento, cupón, rendimiento y frecuencia, y `PRECIO` para el precio; el mismo cálculo con los flujos de la práctica se hace en una columna con `SUMAPRODUCTO`. En Python, `numpy-financial` valora el flujo (`pv`, `npv`), y QuantLib calcula `ql.BondFunctions.duration` con la convención que se elija (Macaulay, modificada, simple) y `ql.BondFunctions.convexity`. Las mesas de dinero y los sistemas de riesgo de bancos y fondos reportan, para cada cartera, el **valor de un punto básico** (*DV01* o *PV01*, el cambio en dólares por un **punto básico**, *basis point*, es decir 0,01 puntos porcentuales de tasa), que es $V\cdot D^*\cdot0{,}0001$: la duración modificada en dólares. La normativa prudencial de bancos y aseguradoras exige medir el riesgo de tasa de interés de la cartera bancaria (IRRBB, *interest rate risk in the banking book*) con estas sensibilidades y con escenarios de choque, y los sistemas de gestión de activos y pasivos (ALM, *asset-liability management*) los calculan cada noche sobre toda la cartera.

## Inmunización de Redington: activos y pasivos con igual duración y mayor convexidad (demostración)

Un banco o una aseguradora tiene **activos** (lo que cobrará) y **pasivos** (lo que debe), con sus propias curvas de valor. Su patrimonio es la diferencia, y cuando la tasa cambia, las dos curvas se mueven. **Inmunizar** (*to immunize*) es construir la cartera para que el patrimonio no sufra, o dicho de otro modo, para que el **excedente** (*surplus*) $S(i)=V_A(i)-V_L(i)$ no sea negativo cerca de la tasa actual. El actuario inglés Frank Redington formuló las condiciones en 1952.

**Teorema 12.10** (Redington). Sean $V_A$ y $V_L$ los valores actuales de activos y pasivos, derivables dos veces, y $i_0$ la tasa actual. Si 1. $V_A(i_0)=V_L(i_0)$ (mismo valor), 2. $V_A'(i_0)=V_L'(i_0)$ (misma duración modificada, dado lo anterior), 3. $V_A''(i_0)>V_L''(i_0)$ (los activos tienen más convexidad),

entonces $S(i)=V_A(i)-V_L(i)$ tiene un mínimo local estricto en $i_0$ con $S(i_0)=0$: existe $\varepsilon>0$ tal que $S(i)>0$ para $0<|i-i_0|<\varepsilon$. Es decir, el excedente no es negativo ante un cambio pequeño de la tasa, hacia arriba o hacia abajo.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-redington).** $S$ es derivable dos veces y, por las tres condiciones, $S(i_0)=0$, $S'(i_0)=0$ y $S''(i_0)>0$. El desarrollo de Taylor con resto de Peano da

$$
S(i)=S(i_0)+S'(i_0)(i-i_0)+\tfrac12S''(i_0)(i-i_0)^2+o\bigl((i-i_0)^2\bigr)=(i-i_0)^2\Bigl(\tfrac12S''(i_0)+o(1)\Bigr).
$$

Como $S''(i_0)>0$, existe $\varepsilon>0$ tal que $\tfrac12S''(i_0)+o(1)>0$ para $0<|i-i_0|<\varepsilon$, y entonces $S(i)>0$. $\blacksquare$

∎

Las condiciones 2 y 3 se leen con las medidas de este capítulo. Como $V_A(i_0)=V_L(i_0)=V$, dividir entre $V$ da: (2) $D^*_A=D^*_L$, es decir, igual duración; (3) $\operatorname{Conv}_A>\operatorname{Conv}_L$. Por la [Proposición 12.7](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-conv-disp), con igual duración eso quiere decir que los **plazos de los activos están más dispersos que los de los pasivos**. Es la intuición del teorema: dos fuerzas se compensan en primer orden (la duración), y en segundo orden la convexidad inclina la balanza a favor de quien tiene más.

**Ejemplo 12.11** (la meta de Emilia con dos bonos cupón cero). El pasivo de Emilia es un pago de 50 000 dólares en $t=10$, con valor actual $27\,919{,}74$ y duración 10. Los activos son dos bonos cupón cero, a 5 y a 20 años. Para que la duración sea 10 hacen falta pesos $w$ y $1-w$ con $5w+20(1-w)=10$, o sea $w=2/3$: dos tercios del valor actual en el bono a 5 años, $18\,613{,}16$ dólares, y un tercio en el de 20, $9\,306{,}58$. Esos valores actuales dan los nominales $18\,613{,}16\cdot1{,}06^5=24\,908{,}61$ y $9\,306{,}58\cdot1{,}06^{20}=29\,847{,}46$. La convexidad de los activos es $\dfrac{\frac23\cdot5\cdot6+\frac13\cdot20\cdot21}{1{,}06^2}=142{,}40$ y la del pasivo, $\dfrac{10\cdot11}{1{,}06^2}=97{,}90$: se cumplen las tres condiciones. El excedente es

$$
S(i)=24\,908{,}61\,(1+i)^{-5}+29\,847{,}46\,(1+i)^{-20}-50\,000\,(1+i)^{-10},
$$

y vale $70{,}08$ al 5 %, $0{,}00$ al 6 %, $55{,}18$ al 7 % y $196{,}42$ al 8 %: nunca negativo.

*Diagrama: **El balance de Emilia en la línea de tiempo.** Abajo, el pasivo: 50 000 dólares en el año 10 (valor actual $27\,919{,}74$). Arriba, los dos activos: un cupón cero a 5 años con nominal $24\,908{,}61$ (valor actual $18\,613{,}16$, dos tercios) y otro a 20 años con nominal $29\,847{,}46$ (valor actual $9\,306{,}58$, un tercio). El centro de gravedad de los valores actuales de los activos es $5\cdot\frac23+20\cdot\frac13=10$, el plazo del pasivo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-6))

*Diagrama: **El excedente en función de la tasa.** La curva verde es la cartera de dos bonos (5 y 20 años): toca cero en el 6 % y sube a los dos lados como una parábola. Si Emilia comprara solo el bono a 5 años (naranja punteada), el excedente cruzaría el cero y sería negativo si la tasa baja; solo el de 20 años (azul punteada), negativo si sube. Casar el valor y la duración es lo que asegura el mínimo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-7))

*Diagrama: **Cómo inmunizar en la tasa actual.** Tres preguntas, en orden. ¿Valen lo mismo los activos y los pasivos? Si no, ajustar los montos. ¿Tienen la misma duración? Si no, mover plazos o pesos. ¿Los activos tienen más convexidad? Si no, repartirlos en plazos más dispersos. Con los tres «sí», el excedente tiene un mínimo local en cero en la tasa actual.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-8))

> **Laboratorio interactivo: Ajusta dos activos para cubrir un pasivo y mira si el excedente queda positivo ante cualquier cambio de tasa**
>
> El pasivo es la meta de Emilia: 50 000 dólares en el año 10. Los activos son dos bonos cupón cero en los plazos $t_1$ y $t_2$ que tú eliges, con un reparto del valor actual que puedes igualar automáticamente a la duración del pasivo o fijar tú. Arriba, la línea de tiempo con el pasivo como flecha hacia abajo y los dos bonos hacia arriba; abajo, el excedente en función de la tasa, con un punto en la tasa que elijas. Con $t_1=5$, $t_2=20$ y reparto automático se obtiene la cartera del capítulo: excedente $70{,}08$; $0{,}00$; $55{,}18$ y $196{,}42$ a 5 %, 6 %, 7 % y 8 %.
>
> El pasivo es la meta de Emilia: 50 000 dólares dentro de 10 años, con valor actual 27 919,74 al 6 %. Los dos activos son bonos cupón cero que valen hoy lo mismo que el pasivo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-2

La segunda condición no es un detalle. Si la duración de los activos no coincide con la del pasivo, el excedente cruza el cero con pendiente distinta de cero, y un lado del cambio de tasa daña. La tercera tampoco: con igual duración pero menos convexidad, $S''<0$ y el mínimo se vuelve **máximo**; el excedente es negativo a ambos lados (el ejercicio 7 lo pide). El teorema de Redington es una condición suficiente, no necesaria, y solo da una protección **local**: no dice hasta dónde. Esa pregunta se responde en la sección siguiente.

## Inmunización completa

El teorema de Redington asegura el excedente en un vecindario de $i_0$, de tamaño desconocido. Para un pasivo **único** hay una versión que lo asegura para **cualquier** tasa y se demuestra con una desigualdad de convexidad.

**Teorema 12.12** (inmunización completa con un pasivo único). Sea un pasivo $L$ que vence en $t_0$ y activos con pagos $A_j\ge0$ en los plazos $t_j$ (no todos iguales a $t_0$). Si a la tasa $i_0$ 1. $V_A(i_0)=V_L(i_0)=V$, y 2. la duración de Macaulay de los activos es $t_0$, la del pasivo,

entonces $S(i)=V_A(i)-V_L(i)\ge0$ para **todo** $i>-1$, y $S(i)=0$ solo en $i=i_0$.

**Demostración · [Teorema 12.12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-completa).** Sea $r=(1+i_0)/(1+i)>0$ y $w_j=A_j(1+i_0)^{-t_j}/V$, pesos positivos que suman 1 por (1). Entonces

$$
V_A(i)=\sum_jA_j(1+i)^{-t_j}=\sum_jA_j(1+i_0)^{-t_j}\,r^{t_j}=V\sum_jw_j\,r^{t_j},\qquad V_L(i)=L(1+i)^{-t_0}=V\,r^{t_0},
$$

porque $L(1+i_0)^{-t_0}=V$. La condición (2) dice $\sum_jw_jt_j=t_0$. La función $g(x)=r^x=e^{x\ln r}$ es convexa en $x$ para cualquier $r>0$, y estrictamente convexa si $r\ne1$. La **desigualdad de Jensen** ([Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)) para esta media ponderada da

$$
\sum_jw_j\,g(t_j)\ \ge\ g\Bigl(\sum_jw_jt_j\Bigr)=g(t_0)=r^{t_0}.
$$

Multiplicando por $V$, $V_A(i)\ge V_L(i)$ para todo $i>-1$. La igualdad exige $r=1$ (es decir $i=i_0$) o que todos los $t_j$ sean iguales, que se excluyó. $\blacksquare$

∎

Dos cosas llaman la atención. Primero, **no hace falta pedir convexidad**: la tercera condición de Redington queda incluida, porque con un pasivo en un solo punto, los activos con la misma duración pero a los dos lados del pasivo ($t_j<t_0$ y $t_j>t_0$) tienen necesariamente más dispersión. Segundo, **vale para cualquier cambio de tasa plana**, no solo para los pequeños. La cartera de Emilia lo ilustra: con activos a 5 y 20 años, el excedente es positivo en 4 % (316,84), en 8 % (196,42) y hasta en 10 % (625,76).

*Diagrama: **El excedente de la cartera de Emilia.** Barras del excedente en dólares con la tasa plana en 4 %, 5 %, 6 %, 7 %, 8 % y 10 %: $316{,}84$; $70{,}08$; $0{,}00$; $55{,}18$; $196{,}42$ y $625{,}76$. Es cero solo en la tasa de partida y positivo en todas las demás.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-9))

Con varios pasivos, la idea se extiende por pares: se **cubre cada pasivo $L_s$ con su propio par de activos** que lo rodean, con el mismo valor y la misma duración; el excedente total es la suma de excedentes no negativos, y por tanto no es negativo. La cartera resultante es más cara de armar (tiene más flujos de los que parece necesitar), y por eso en la práctica se usan los resultados locales y se rebalancea. La alternativa más estricta es el **casamiento de flujos** (*cash-flow matching*): para cada pasivo, un activo que paga justo ese monto en esa fecha. El excedente es cero para cualquier tasa, sin condiciones, pero rara vez hay activos que calcen exactos.

**Observación 12.13** (la inmunización envejece). La duración de una cartera cambia con el paso del tiempo (cada día que pasa, los plazos son un día más cortos) y con cada cambio de tasa (por la [Proposición 12.4](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-relaciones), parte (d), la duración baja si la tasa sube). La cartera inmunizada hoy deja de estarlo mañana, y por eso se **rebalancea** periódicamente: se recalculan duraciones y convexidades y se compran o venden activos para volver a igualarlas.

## Los límites: tasa plana y desplazamientos paralelos (las curvas de tasas están en Finanzas cuantitativas)

Todo lo anterior descontó cada pago con **la misma tasa**, sea cual fuera su plazo: una **curva plana**. Y los cambios de tasa fueron **paralelos**: todos los plazos se mueven lo mismo. Es lo que permite resumir el riesgo en un solo número, la duración. En la realidad, cada plazo tiene su propia **tasa al contado** (*spot rate*), la **curva de tasas** (*yield curve*), y los plazos cortos y largos se mueven distinto: la curva se **inclina** o se **aplana** (*twist*). El estudio de la curva, sus modelos y sus derivados es de [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html); la medición del riesgo de tasa de una cartera, de [Matemática del riesgo financiero](https://aaramirez.github.io/mate-riesgo-financiero/temario.html). Aquí alcanza con ver que **el teorema falla** si el cambio no es paralelo.

**Ejemplo 12.14** (un giro de la curva y la cartera de Emilia). La tasa al contado es $r(t)=6\,\%+s+\tau\,(t-10)/10$: un desplazamiento paralelo $s$ más un **giro** $\tau$ alrededor del año 10, que deja fija la tasa a 10 años, baja $\tau/2$ en el año 5 y sube $\tau$ en el año 20. Con la cartera de Emilia (bonos a 5 y 20 años): - paralelo $s=+1$ punto, $\tau=0$: excedente $+55{,}18$ dólares, el de siempre; - giro $\tau=+1$ punto, $s=0$: la tasa a 5 años pasa a 5,5 %, a 10 años queda en 6 % y a 20 años sube a 7 %. Excedente **$-1\,148{,}16$** dólares.

Igualar duraciones no bastó: el bono a 5 años gana un poco porque su tasa baja, pero el de 20 años pierde mucho más porque su tasa sube y pesa 20 años por un tercio del valor, y el pasivo (con $t-10=0$) no cambia. En primer orden, $\Delta S\approx-\dfrac{\tau}{10(1+i)}\sum_tt(t-10)(A_t-L_t)v^t=-131\,697\,\tau$ dólares, que con $\tau=0{,}01$ da $-1\,317$.

*Diagrama: **Tres curvas de tasas.** La plana del 6 %, la desplazada en paralelo un punto (7 %) y la girada: 5,5 % a 5 años, 6 % a 10 y 7 % a 20. Con el paralelo, el excedente de la cartera de Emilia es $+55{,}18$ y Redington funciona; con el giro es $-1\,148{,}16$ y falla. Las marcas verticales señalan los plazos de los flujos.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-10))

> **Laboratorio interactivo: Contraejemplo de Redington: con un cambio de tasas que no es paralelo, mira el excedente inmunizado volverse negativo**
>
> La cartera es la de Emilia (bonos a 5 y 20 años contra una meta de 50 000 dólares a 10 años). Mueve el desplazamiento paralelo $s$ y el giro $\tau$ de la curva. Arriba, la curva de tasas al contado frente a la plana del 6 %, con marcas en los plazos 5, 10 y 20; abajo, el excedente en función del giro. Con $\tau=0$ el excedente nunca es negativo; con $\tau=+1$ punto es $-1\,148{,}16$.
>
> La tasa al contado a t años es r(t) = 6 % + s + τ·(t − 10)/10: el giro pivota en el año 10 (la tasa del pasivo no se mueve con τ), baja τ/2 en el año 5 y sube τ en el año 20.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-4

Hay más límites que el giro:

- **Pagos que dependen de la tasa.** Una hipoteca se paga por adelantado cuando la tasa baja, y un bono rescatable (*callable*) lo rescata el emisor; los flujos cambian con la tasa, y la convexidad puede volverse **negativa**: ni la duración ni la fórmula de este capítulo describen eso, y se usa la **duración efectiva** (*effective duration*), que se calcula repreciando el instrumento con un modelo.
- **Riesgo de crédito y de liquidez.** Un bono puede perder valor sin que cambie la tasa libre de riesgo, y vender un activo para rebalancear cuesta.
- **Los costos de rebalancear.** Rebalancear a menudo es caro; rebalancear poco deja la cartera desprotegida.
- **La duración por tramos.** Para que un giro no sorprenda, los gestores miden la sensibilidad a la tasa de **cada plazo clave** por separado (*key rate durations*, por ejemplo 2, 5, 10 y 30 años) en lugar de una sola duración, y la cartera se cubre en cada tramo. Es la extensión natural, y el tema de Finanzas cuantitativas.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula la duración de Macaulay del plan de ahorro de Emilia (10 pagos anuales de 3 600 dólares, al final de cada año, al 6 %) y su duración modificada.

**Pista.** $D=(Ia)_{\overline{10}|}/a_{\overline{10}|}$, con $(Ia)_{\overline{10}|}=36{,}962408$ y $a_{\overline{10}|}=7{,}360087$ del [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html) y el [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html).

**Solución.** $D=36{,}962408/7{,}360087=5{,}0220$ años y $D^*=5{,}0220/1{,}06=4{,}7377$. (La duración no depende de los 3 600: el monto se cancela en el cociente.)

**Ejercicio 12.2** ★☆☆. Un cupón cero a 10 años de 1 000 dólares se valora al 6 %. Estima con la duración y con la duración y convexidad el cambio de su precio si la tasa sube a 7 %, y compáralo con el exacto.

**Pista.** $D^*=10/1{,}06$ y $\operatorname{Conv}=10\cdot11/1{,}06^2$. El exacto es $(1{,}06/1{,}07)^{10}-1$.

**Solución.** $D^*=9{,}4340$ y $\operatorname{Conv}=97{,}8996$. Por duración: $-9{,}4340\cdot0{,}01=-9{,}434\,\%$. Con convexidad: $-9{,}434\,\%+\tfrac12\cdot97{,}8996\cdot0{,}0001=-8{,}944\,\%$. Exacto: $(1{,}06/1{,}07)^{10}-1=-8{,}962\,\%$. La convexidad corrige casi todo el error (queda $0{,}018$ puntos), y como la tasa sube, la segunda aproximación sobrestima ([Proposición 12.9](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-error)).

**Ejercicio 12.3** ★★☆. Demuestra que $\operatorname{Conv}\ge(D^2+D)/(1+i)^2$ y que la igualdad vale si y solo si todos los pagos caen en el mismo plazo.

**Pista.** Usa la [Proposición 12.7](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-conv-disp) y la varianza de los plazos con pesos $w_t$.

**Solución.** De [(12.6)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-conv-var), $\operatorname{Conv}=\bigl(D^2+D+\operatorname{Var}_w(t)\bigr)/(1+i)^2$ con $\operatorname{Var}_w(t)\ge0$, y la varianza es cero exactamente cuando todos los $t$ con peso positivo son iguales, es decir, cuando hay un solo plazo (un cupón cero).

**Ejercicio 12.4** ★★☆. Calcula la duración de una perpetuidad que paga 1 al final de cada año con tasa $i$, y comprueba con la [Proposición 12.4](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-relaciones) que $D$ baja cuando $i$ sube.

**Pista.** $\sum_{t\ge1}tv^t=v/(1-v)^2$ y $\sum_{t\ge1}v^t=v/(1-v)=1/i$.

**Solución.** $\sum tv^t=\dfrac v{(1-v)^2}=\dfrac{(1+i)^{-1}}{i^2/(1+i)^2}=\dfrac{1+i}{i^2}$, y $V=1/i$, así que $D=(1+i)/i=1+1/i$. Decrece con $i$, como dice la parte (d): al 6 %, $17{,}6667$ años; al 12 %, $9{,}3333$.

**Ejercicio 12.5** ★★☆. Emilia prefiere una cartera con dos bonos cupón cero a 4 y a 16 años en lugar de 5 y 20. Halla los pesos, los valores nominales, y el excedente a 5 % y a 8 %. Compáralo con el de la cartera de 5 y 20 años.

**Pista.** Duración: $4w+16(1-w)=10$. Cada valor actual es $w\cdot27\,919{,}74$ y el nominal es el valor actual por $1{,}06^t$.

**Solución.** $w=\tfrac12$: $13\,959{,}87$ dólares de valor actual en cada uno, con nominales $17\,624{,}01$ (a 4 años) y $35\,462{,}98$ (a 16 años). El excedente es $49{,}66$ al 5 % y $145{,}81$ al 8 %, menores que los $70{,}08$ y $196{,}42$ de la cartera 5 y 20: los plazos están menos dispersos, la convexidad de los activos es $129{,}94$ en lugar de $142{,}40$, y el excedente crece más despacio.

**Ejercicio 12.6** ★★★. Demuestra que $\dfrac{dD}{d\delta}=-\operatorname{Var}_w(t)$ derivando directamente los pesos $w_t(\delta)=F_te^{-\delta t}/V(\delta)$.

**Pista.** $D=\sum tw_t$ y $\dfrac{dw_t}{d\delta}=w_t\bigl(-t+D\bigr)$.

**Solución.** $\dfrac{d}{d\delta}\ln w_t=-t-\dfrac{V'}V=-t+D$, así que $\dfrac{dw_t}{d\delta}=w_t(D-t)$. Entonces $\dfrac{dD}{d\delta}=\sum tw_t(D-t)=D\sum tw_t-\sum t^2w_t=D^2-E_w(t^2)=-\operatorname{Var}_w(t)$.

**Ejercicio 12.7** ★★★. Demuestra que si $V_A=V_L$ y $V_A'=V_L'$ en $i_0$ pero $V_A''<V_L''$, entonces $S$ tiene un máximo local estricto en $i_0$ y $S(i)<0$ cerca de $i_0$. Da un ejemplo: un pasivo con pagos de igual valor actual en los años 1 y 19, y un activo que es un cupón cero a 10 años.

**Pista.** El mismo desarrollo de Taylor del [Teorema 12.10](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-redington) con $S''(i_0)<0$. Para el ejemplo, la desigualdad de Jensen de la [Teorema 12.12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-completa) con los papeles cambiados.

**Solución.** Si $S(i_0)=S'(i_0)=0$ y $S''(i_0)<0$, entonces $S(i)=(i-i_0)^2\bigl(\tfrac12S''(i_0)+o(1)\bigr)<0$ cerca de $i_0$, y $i_0$ es un máximo local estricto. En el ejemplo, los pesos del pasivo son $\tfrac12$ y $\tfrac12$ en $t=1$ y $t=19$, con duración $\tfrac12\cdot1+\tfrac12\cdot19=10$, la del activo. Con $r=(1+i_0)/(1+i)$ y $V$ el valor común, $V_L(i)=V\bigl(\tfrac12r+\tfrac12r^{19}\bigr)\ge V\,r^{10}=V_A(i)$ por Jensen, con desigualdad estricta si $r\ne1$: el excedente es negativo para toda tasa distinta de $i_0$. El activo está menos disperso que el pasivo, y por eso pierde.

**Ejercicio 12.8** ★★★. Con $r(t)=6\,\%+\tau(t-10)/10$ y la cartera de Emilia, demuestra que el cambio del excedente es, en primer orden, $\Delta S\approx-\dfrac{\tau}{10(1+i)}\sum_tt(t-10)\bigl(A_t-L_t\bigr)v^t$, donde $A_t$ son los pagos de los activos y $L_t$ los del pasivo, y calcúlalo.

**Pista.** $\partial V_t/\partial r_t=-t\,F_t(1+r_t)^{-t-1}$ para el pago al plazo $t$. El pasivo tiene $t-10=0$.

**Solución.** El valor del pago en $t$ cambia $\Delta V_t\approx-tF_tv^t\,\Delta r_t/(1+i)$ y $\Delta r_t=\tau(t-10)/10$. Sumando sobre activos y restando los pasivos sale la fórmula. Solo cuentan los activos (el pasivo tiene $t-10=0$): $5\cdot(-5)\cdot18\,613{,}16+20\cdot10\cdot9\,306{,}58=1\,395\,987$, y $\Delta S\approx-\dfrac{\tau}{10\cdot1{,}06}\cdot1\,395\,987=-131\,697\,\tau$, que con $\tau=0{,}01$ es $-1\,317$ (el exacto, $-1\,148{,}16$, difiere por los términos de segundo orden).

## Con la IA

### Prompt para la IA: Revisa mi duración

```
Te voy a pasar los pagos de un bono (cupón, plazo, rendimiento y frecuencia) y mi cálculo de la duración de Macaulay, la modificada y la convexidad. Revisa que use los valores actuales como pesos, que el plazo esté en años, que divida la modificada entre $1+j$ con $j$ el rendimiento por período y que la convexidad tenga las unidades correctas. Señala el primer error sin darme el resultado.
```

### Prompt para la IA: ¿Está inmunizado?

```
Dame tres balances sencillos (un pasivo y dos activos cupón cero, con montos y plazos) y para cada uno pídeme que diga, sin calcular la curva completa, si cumple las tres condiciones de Redington. Después dime en cuáles el excedente es negativo ante un giro de la curva, y corrígeme con la fórmula de primer orden.
```

## La idea clave

La derivada del valor actual respecto de la tasa, dividida por el valor, es la duración modificada: cuánto cambia el valor, en porcentaje, por unidad de tasa. La duración de Macaulay es el plazo medio ponderado por valor actual, y la segunda derivada es la convexidad, que mide la dispersión de los plazos. Con las dos se aproxima el precio de un bono con un error que se calcula. Un balance con activos y pasivos del mismo valor y la misma duración, y activos más convexos, tiene un excedente que no baja de cero ante un cambio pequeño de la tasa (Redington); y con un pasivo único y activos a los dos lados, ante cualquier cambio de la tasa plana. El resultado depende de la tasa plana y de los cambios paralelos: un giro de la curva puede dañar el balance inmunizado. **La duración es la elasticidad del valor respecto a la tasa, y casar duraciones protege contra cambios pequeños.**

## Pruébate

### Pruébate

- **¿Qué es la duración modificada de un flujo?**
  Respuesta: $D^*=-V'(i)/V(i)$, el cambio relativo del valor por unidad de tasa.
- **¿Cómo se relacionan la duración de Macaulay y la modificada?**
  Respuesta: $D^*=D/(1+i)$, con $i$ el rendimiento por período del instrumento.
- **¿Cuál es la duración de un cupón cero a 10 años?**
  Respuesta: 10 años, igual a su plazo; la de un bono con cupones es menor que su plazo.
- **¿Por qué la aproximación por duración siempre subestima el precio?**
  Respuesta: Porque el valor es convexo en la tasa y la recta tangente queda por debajo de la curva.
- **¿Cuáles son las tres condiciones de Redington?**
  Respuesta: Igual valor actual, igual duración y mayor convexidad de los activos que de los pasivos.
- **¿Qué más dice la inmunización completa que la de Redington?**
  Respuesta: Que con un pasivo único y activos a ambos lados, el excedente es no negativo para todas las tasas, no solo cerca de la actual.
- **¿Qué cambio de la curva no protege la inmunización de Redington?**
  Respuesta: Un cambio no paralelo, como un giro: los plazos largos y cortos se mueven distinto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue lo que descubrió Frederick Macaulay en 1938 con la «duración» y por qué lo midió en años?
   Pista: busca «Macaulay duration 1938 Some theoretical problems suggested by the movements of interest rates».
2. ¿Cuántos contratos de futuros de bonos hacen falta para cubrir una cartera, y cómo sale esa razón de cobertura de los DV01 de la cartera y del futuro?
   Pista: busca «DV01 PV01 hedge ratio bond futures».
3. ¿Qué es la **duración de spread** (*spread duration*) y por qué un bono corporativo puede perder valor aunque la tasa libre de riesgo no se mueva?
   Pista: busca «spread duration credit spread DV01 corporate bond».
4. ¿Cómo se calcula la duración efectiva repreciando el instrumento con un modelo de prepago, con choques de tasa hacia arriba y hacia abajo?
   Pista: busca «effective duration formula prepayment model option-adjusted».
5. ¿Qué escenarios de choque de tasa prescribe el Comité de Basilea para medir el IRRBB y qué mide el cambio en el valor económico del capital (*economic value of equity*)?
   Pista: busca «Basel IRRBB prescribed interest rate shock scenarios EVE».

## Para saber más

### Para saber más

- [Bond duration](https://en.wikipedia.org/wiki/Bond_duration) · la duración de Macaulay, la modificada y su historia, en inglés
- [Convexity (finance)](https://en.wikipedia.org/wiki/Convexity_(finance)) · la convexidad de un bono y de una cartera, en inglés
- [Immunization (finance)](https://en.wikipedia.org/wiki/Immunization_(finance)) · la inmunización de Redington y sus variantes, en inglés
- [Key rate duration](https://en.wikipedia.org/wiki/Key_rate_duration) · la sensibilidad a cada plazo de la curva, en inglés
- [QuantLib](https://www.quantlib.org/) · la biblioteca de código abierto que calcula duración y convexidad de bonos, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · las funciones pv, npv y pmt de la práctica, en inglés

---

# Títulos de capitalización: primas, reservas y rescate

*Un título de capitalización es un ahorro con fecha: tú pagas primas periódicas y la entidad te promete un capital al final del plazo. ¿Cuánto debe cobrar cada año para cumplir? ¿Cuánto dinero debe tener guardado hoy para no fallar mañana, y qué te devuelve si cancelas a la mitad? Las respuestas salen de las rentas del [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html): la prima pura nace de igualar lo que se paga con lo que se promete, la **reserva matemática** se calcula mirando hacia adelante o hacia atrás, y la demostración de que los dos caminos coinciden es el corazón del capítulo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html), el saldo de un préstamo se calculaba de dos maneras: mirando lo que falta pagar y mirando lo que ya se pagó. Aquí aparece la misma dualidad en un contrato de ahorro, solo que ahora el deudor es la entidad y lo que debe es un capital futuro. Se usan las rentas anticipadas del [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html), las fraccionadas del [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html) y la tasa de descuento del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html). La parte de los seguros donde el plazo depende de quién sigue con vida es de [Matemática actuarial](https://aaramirez.github.io/mate-matematica-actuarial/temario.html); aquí el plazo es cierto.

## Qué es un título de capitalización

> **Imagínalo así.** Imagina una alcancía con candado y fecha de apertura. Cada año metes la misma cantidad, la entidad guarda el dinero y lo hace rendir, y el día fijado te entrega un capital redondo. Si quieres abrirla antes, te devuelven una parte de lo que hay dentro. La entidad, mientras tanto, tiene una obligación: la alcancía debe contener siempre lo necesario para llegar a la meta sin que nadie ponga más.

**Observación 13.1** (Las finanzas de Emilia). Emilia Tobar quiere tener asegurados 10 000 dólares dentro de 10 años para los estudios de Lara, y no confía en su propia disciplina de ahorro. En Seguros Ejemplo contrata un título de capitalización: **capital 10 000, plazo 10 años, primas anuales anticipadas** e interés técnico del 4 %. Todo el capítulo calcula ese título.

**Definición 13.2** (título de capitalización). Un **título de capitalización** (*capitalization bond*; en otros mercados, *ahorro programado* o *seguro de ahorro a plazo cierto*) es un contrato por el que el suscriptor paga a una entidad primas periódicas durante $n$ períodos y la entidad se obliga a pagarle un **capital** $C$ al final del plazo. La entidad invierte las primas con un **interés técnico** (*technical interest rate*) $i$, la tasa con la que calcula todo el contrato.

El nombre y las reglas cambian de un país a otro, y algunos productos del mercado agregan sorteos de premios o un seguro de vida. El curso estudia solo el núcleo de ahorro con plazo cierto, que es lo que determina las primas y las reservas. Hay tres cantidades que no se deben confundir:

- la **prima** (*premium*), lo que paga el suscriptor en cada fecha;
- la **reserva** (*reserve*), lo que la entidad debe tener separado en cada fecha para poder cumplir;
- el **rescate** (*surrender value*), lo que la entidad devuelve si el suscriptor cancela antes del plazo.

*Diagrama: **El título de capitalización.** Emilia paga una prima al comienzo de cada año; Seguros Ejemplo las invierte en la reserva matemática al 4 % técnico y, al final del año 10, le entrega el capital de 10 000. Si Emilia cancela antes, la flecha punteada la lleva al valor de rescate, que es una parte de la reserva.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-1))

La línea de tiempo del título es la de cualquier renta anticipada: $n$ pagos al comienzo de cada año, en los instantes $0,1,\dots,n-1$, y un cobro al final del año $n$.

*Diagrama: **La línea de tiempo del título de Emilia.** Diez primas de 800,87 dólares, flechas hacia abajo en los años 0 a 9, y el capital de 10 000, flecha hacia arriba, en el año 10. Las primas suman 8 008,74; los 1 991,26 de diferencia los ponen los intereses técnicos.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-2))

## Primas anuales y fraccionadas, puras y comerciales

La **prima pura** (*net premium*) es la que hace justo el contrato por sí solo: la que, acumulada con el interés técnico, forma exactamente el capital. No incluye gastos ni ganancia de la entidad.

**Definición 13.3** (prima pura anual). Con primas anuales anticipadas, la **prima pura** $P$ cumple la **ecuación de equivalencia** (*equivalence principle*): el valor de las $n$ primas en el año $n$ es el capital,

$$
P\,\ddot s_{\overline{n}|}=C,\qquad\text{es decir,}\qquad P=\frac{C}{\ddot s_{\overline n|}}=\frac{C\,d}{(1+i)^n-1}.\tag{13.1}
$$

Llevada al año 0, la misma igualdad dice $P\,\ddot a_{\overline n|}=C\,v^n$: el valor actual de las primas es el valor actual del capital.

En el título de Emilia, $\ddot a_{\overline{10}|}=8{,}435332$ y $\ddot s_{\overline{10}|}=\ddot a_{\overline{10}|}(1{,}04)^{10}=12{,}486351$, así que

$$
P=\frac{10\,000}{12{,}486351}=800{,}87\ \text{dólares}.
$$

Emilia paga 10 veces 800,87, o sea 8 008,74, y cobra 10 000: la diferencia, 1 991,26, es el interés que la entidad promete.

### Primas fraccionadas

Muchos suscriptores prefieren pagar cada mes: es la **prima fraccionada** (*premium payable in instalments*). Con $m$ cuotas iguales por año, cada una de $P^{(m)}/m$ y anticipadas, la ecuación de equivalencia usa la renta fraccionada del [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html): $P^{(m)}\,\ddot s^{(m)}_{\overline n|}=C$.

**Proposición 13.4** (prima fraccionada). La prima anual pagada en $m$ cuotas anticipadas es

$$
P^{(m)}=\frac{C}{\ddot s^{(m)}_{\overline n|}}=P\,\frac{d^{(m)}}{d},\tag{13.2}
$$

donde $d^{(m)}=m\,(1-v^{1/m})$ es la tasa nominal de descuento del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html). Como $d^{(m)}>d$ cuando $m>1$, pagar más seguido cuesta, en total, más por año.

**Demostración · [Proposición 13.4](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-fracc).** Por el [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html), $\ddot a^{(m)}_{\overline n|}=(1-v^n)/d^{(m)}$, mientras que $\ddot a_{\overline n|}=(1-v^n)/d$. Llevar cada renta al año $n$ multiplica por el mismo factor $(1+i)^n$, así que $\ddot s^{(m)}_{\overline n|}=(1-v^n)(1+i)^n/d^{(m)}$ y $\ddot s_{\overline n|}=(1-v^n)(1+i)^n/d$. Dividir $C$ por cada una da

$$
\frac{P^{(m)}}{P}=\frac{\ddot s_{\overline n|}}{\ddot s^{(m)}_{\overline n|}}=\frac{d^{(m)}}{d}.
$$

La desigualdad $d^{(m)}>d$ es la cadena $i>i^{(m)}>\delta>d^{(m)}>d$ del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html), donde $d=d^{(1)}$ es el primer valor de una sucesión que crece con $m$ hacia $\delta$. $\blacksquare$

∎

**Ejemplo 13.5** (pagar por semestre, trimestre o mes). Con $d=0{,}038462$: para $m=2$, $d^{(2)}=0{,}038839$ y $P^{(2)}=808{,}73$ (dos cuotas de 404,36); para $m=4$, $d^{(4)}=0{,}039029$ y $P^{(4)}=812{,}69$ (cuotas de 203,17); para $m=12$, $d^{(12)}=0{,}039157$ y $P^{(12)}=815{,}35$ (cuotas de 67,95). Pagar cada mes cuesta 14,48 dólares más al año que pagar de una vez, un 1,8 %, porque cada cuota llega más tarde en promedio y la entidad necesita compensarlo.

### Prima pura y prima comercial

La entidad no vive de la prima pura: tiene gastos de venderla, de administrarla y de cobrarla, y busca una utilidad. La **prima comercial** (*gross premium*) $P'$ agrega esos **recargos** (*loadings*). Si el recargo es una fracción $r$ de la prima comercial, la parte que queda para el ahorro es el resto:

$$
P'(1-r)=P\qquad\Longrightarrow\qquad P'=\frac{P}{1-r}.\tag{13.3}
$$

**Ejemplo 13.6** (la prima comercial de Emilia). Con un recargo del 8 % sobre la prima comercial, $P'=800{,}8745/0{,}92=870{,}52$ dólares, de los cuales 69,64 son recargo (los redondeos hacen que la suma salga un centavo distinta). Si el 8 % se aplicara sobre la prima *pura*, sería $P\cdot1{,}08=864{,}94$: la base del porcentaje importa, y por eso el contrato debe decir sobre cuál se calcula. Con recargo del 10 % sobre la comercial: $P'=889{,}86$.

*Diagrama: **Prima pura, comercial y fraccionada.** A la izquierda, la prima comercial de 870,52 como barra apilada: 800,87 de prima pura y 69,64 de recargo (el 8 % de la comercial). A la derecha, el total anual de la prima pura según se pague en 1, 2, 4 o 12 cuotas: 800,87, 808,73, 812,69 y 815,35. El eje de la derecha no parte de cero.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-3))

> **Laboratorio interactivo: Prima pura y comercial: agrega los recargos y mira la diferencia acumularse en la línea de tiempo**
>
> Arriba, las diez primas como barras que cuelgan de la línea de tiempo: la parte pura en azul y el recargo en naranja. Abajo, el valor acumulado a cada fecha de las primas puras y de las comerciales, con la diferencia sombreada. Mueve el recargo (de 0 a 20 %) y el plazo, y arrastra la línea vertical, la fecha de valoración, con el ratón o el dedo, o con el deslizador. La lectura da las dos primas, lo acumulado a la fecha y los recargos pagados.
>
> Arrastra la línea vertical o usa el deslizador. A la fecha elegida se llevan, con el 4 % técnico, las primas pagadas antes de esa fecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-lab-2

Fíjate en que el recargo no financia el capital: lo que se acumula en la reserva es la prima pura. El recargo paga los costos y la utilidad, de modo que la reserva de la sección siguiente se calcula siempre con $P$ y no con $P'$.

## La reserva matemática: método prospectivo

Después de pagar $k$ primas, Emilia está a mitad de camino. ¿Cuánto debe tener Seguros Ejemplo guardado para poder cumplir? La respuesta natural mira hacia adelante: la entidad debe entregar $C$ en el año $n$ y todavía cobrará las primas que faltan. Lo que le falta poner de su bolsillo, llevado al año $k$, es la reserva.

**Definición 13.7** (reserva prospectiva). La **reserva matemática prospectiva** (*prospective reserve*) al final del año $k$, justo antes de que venza la prima siguiente, es el valor actual en $k$ de lo prometido menos el valor actual en $k$ de lo que falta por cobrar:

$$
{}_kV=C\,v^{\,n-k}-P\,\ddot a_{\overline{n-k}|},\qquad k=0,1,\dots,n.\tag{13.4}
$$

La prima que vence en el instante $k$ cuenta entre las que faltan: por eso aparece $\ddot a_{\overline{n-k}|}$, que tiene $n-k$ pagos, el primero en $k$. Dos valores extremos se leen en seguida. Para $k=0$, la ecuación de equivalencia [Definición 13.3](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-pura) dice $C\,v^n=P\,\ddot a_{\overline n|}$, así que ${}_0V=0$: un título justo empieza sin reserva. Para $k=n$ no faltan primas y ${}_nV=C$: al final la reserva es el capital que se paga.

**Ejemplo 13.8** (la reserva de Emilia en el año 3). Con $n-k=7$: $v^7=0{,}759918$ y $\ddot a_{\overline7|}=6{,}242137$. Entonces

$$
{}_3V=10\,000\cdot0{,}759918-800{,}87\cdot6{,}242137=7\,599{,}18-4\,999{,}17=2\,600{,}01.
$$

Seguros Ejemplo debe tener 2 600,01 dólares apartados por el título de Emilia al final del año 3, aunque ella haya puesto solo $3\cdot800{,}87=2\,402{,}62$.

Calculada año tras año, la reserva de Emilia (con $P$ sin redondear) es

| año $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ${}_kV$ | 0 | 832,91 | 1 699,14 | 2 600,01 | 3 536,92 | 4 511,31 | 5 524,67 | 6 578,56 | 7 674,62 | 8 814,51 | 10 000 |

*Diagrama: **La reserva año a año.** Barras apiladas de ${}_kV$ de 0 a 10: abajo, las primas acumuladas $kP$; arriba, los intereses ganados. La altura total es la reserva. Los intereses pesan cada vez más: en el año 10 son 1 991,26 de 10 000, casi el 20 %.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-4))

La reserva es la distancia entre dos curvas que se mueven en sentido contrario: el valor actual del capital que falta, que crece hacia $C$, y el valor actual de las primas que faltan, que cae hacia 0.

*Diagrama: **El método prospectivo, visto como una diferencia.** En verde, el valor actual del capital que falta cobrar, $C\,v^{n-k}$, que sube de 6 755,64 a 10 000; en azul, el valor actual de las primas que faltan, $P\,\ddot a_{\overline{n-k}|}$, que baja de 6 755,64 a 0. La reserva, en naranja, es la distancia entre las dos: en el año 4 es 3 536,92.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-7))

## Método retrospectivo y su equivalencia con el prospectivo (demostración)

Hay otra manera de contar lo que la entidad tiene en el año $k$: mirar hacia atrás. Ha cobrado $k$ primas y las ha invertido al interés técnico.

**Definición 13.9** (reserva retrospectiva). La **reserva retrospectiva** (*retrospective reserve*) al final del año $k$ es el valor acumulado en $k$ de las primas cobradas hasta entonces:

$$
{}_kV^{\text{retro}}=P\,\ddot s_{\overline{k}|}.\tag{13.5}
$$

Con $k=3$ para Emilia: $\ddot s_{\overline3|}=3{,}246464$ y $800{,}87\cdot3{,}246464=2\,600{,}01$, el mismo número del método prospectivo. No es casualidad.

El [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) demuestra esta igualdad para el saldo de un préstamo; aquí es su versión para la reserva con primas anticipadas, y la demostración usa las rentas anticipadas en lugar de las vencidas.

**Teorema 13.10** (prospectivo = retrospectivo). Si la prima es la pura, $P\,\ddot s_{\overline n|}=C$, entonces para todo $k=0,1,\dots,n$

$$
C\,v^{\,n-k}-P\,\ddot a_{\overline{n-k}|}=P\,\ddot s_{\overline k|}.\tag{13.6}
$$

**Demostración · [Teorema 13.10](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-equivalencia).** Hay que comprobar que el lado izquierdo es $P\,\ddot s_{\overline k|}$. Se usan dos hechos de las rentas anticipadas. El primero es que llevar una renta al final multiplica su valor actual por $(1+i)^m$: $\ddot s_{\overline m|}=\ddot a_{\overline m|}(1+i)^m$, es decir, $\ddot a_{\overline m|}=v^m\,\ddot s_{\overline m|}$. El segundo es que una renta de $n$ pagos se parte en la de los primeros $k$, llevada $n-k$ años más adelante, y la de los últimos $n-k$ pagos:

$$
\ddot s_{\overline n|}=\ddot s_{\overline k|}\,(1+i)^{n-k}+\ddot s_{\overline{n-k}|},
$$

porque los primeros $k$ pagos, ya acumulados en $k$, siguen ganando interés $n-k$ años, y los otros $n-k$ pagos forman una renta anticipada que termina en $n$.

Ahora reemplaza $C=P\,\ddot s_{\overline n|}$, escribe $\ddot a_{\overline{n-k}|}=v^{\,n-k}\,\ddot s_{\overline{n-k}|}$ y saca factor común $v^{n-k}$:

$$
\begin{aligned}C\,v^{n-k}-P\,\ddot a_{\overline{n-k}|}&=v^{n-k}\Bigl(P\,\ddot s_{\overline n|}-P\,\ddot s_{\overline{n-k}|}\Bigr)\\&=v^{n-k}\,P\,\ddot s_{\overline k|}(1+i)^{n-k}=P\,\ddot s_{\overline k|}.\end{aligned}
$$

En el segundo paso se sustituyó $\ddot s_{\overline n|}-\ddot s_{\overline{n-k}|}=\ddot s_{\overline k|}(1+i)^{n-k}$, que es la partición anterior; en el tercero, $v^{n-k}(1+i)^{n-k}=1$. $\blacksquare$

∎

*Diagrama: **Por qué coinciden los dos métodos, con $k=4$.** A la izquierda del año 4, lo cobrado hasta ahí llevado al año 4 da 3 536,92 ($P\,\ddot s_{\overline4|}$). A la derecha, el capital prometido traído al año 4, 7 903,15, menos las primas que faltan, 4 366,23, da el mismo 3 536,92. La igualdad descansa en un solo hecho: $P\,\ddot s_{\overline n|}=C$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-5))

El teorema depende de la hipótesis de que la prima sea la pura. Si no lo es, los dos métodos se separan, y la diferencia tiene nombre.

**Proposición 13.11** (si la prima no es la pura). Con una prima $P'$ cualquiera, la diferencia entre la reserva prospectiva y la retrospectiva es

$$
\begin{aligned}&\bigl(C\,v^{n-k}-P'\,\ddot a_{\overline{n-k}|}\bigr)-P'\,\ddot s_{\overline k|}\\&\qquad=v^{\,n-k}\bigl(C-P'\,\ddot s_{\overline n|}\bigr),\end{aligned}
$$

que mide cuánto le falta (o le sobra) a la prima para formar el capital, traído al año $k$.

La demostración es el mismo cálculo del teorema sin reemplazar $C$ por $P\,\ddot s_{\overline n|}$: los demás pasos no usan la hipótesis (el [Ejercicio 13.8](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-ejr-8) la pide completa). Un caso concreto: una prima de 850 para el capital de 10 000 acumula $850\cdot12{,}486351=10\,613{,}40$, que sobra por 613,40; en el año 5 la diferencia es $v^5(10\,000-10\,613{,}40)=-504{,}17$.

> **Laboratorio interactivo: Mueve la prima y el plazo y mira crecer la reserva año a año por los dos métodos**
>
> Las curvas son la reserva prospectiva, naranja y punteada, y la retrospectiva, azul. Con la prima pura (100 %), las dos son la misma: el teorema. Cambia la prima, el plazo $n$ o el interés técnico y las curvas se separan; la zona sombreada es la diferencia $v^{n-k}(C-P'\,\ddot s_{\overline n|})$ de la proposición. El deslizador del año marca un $k$ y la lectura da las dos reservas.
>
> Capital fijo de 10 000 dólares, primas anuales anticipadas. Con la prima pura, las dos curvas son la misma. Si cambias la prima, el título deja de ser justo y los dos métodos dan números distintos.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-lab-1

## Método de recurrencia

Calcular la reserva con una renta cada vez es lento: un sistema de cómputo la necesita para cada título cada fin de mes. Hay una forma mucho más barata, que avanza un año a la vez.

**Proposición 13.12** (recurrencia de la reserva). Con la prima pura, para $k=0,1,\dots,n-1$,

$$
{}_{k+1}V=\bigl({}_kV+P\bigr)(1+i),\qquad {}_0V=0.\tag{13.7}
$$

En palabras: la reserva del año siguiente es la actual más la prima que se cobra al empezar el año, y todo gana el interés técnico de un año.

**Demostración · [Proposición 13.12](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-recurrencia).** Por el teorema [Teorema 13.10](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-equivalencia), ${}_kV=P\,\ddot s_{\overline k|}$. Si se saca un factor $(1+i)$ de $\ddot s_{\overline{k+1}|}=\sum_{j=1}^{k+1}(1+i)^j$, queda

$$
\ddot s_{\overline{k+1}|}=(1+i)\Bigl(1+\sum_{j=1}^{k}(1+i)^{j}\Bigr)=(1+i)\bigl(1+\ddot s_{\overline k|}\bigr).
$$

Multiplicando por $P$, ${}_{k+1}V=(P+P\,\ddot s_{\overline k|})(1+i)=({}_kV+P)(1+i)$. La condición inicial es ${}_0V=P\,\ddot s_{\overline 0|}=0$. $\blacksquare$

∎

Con la recurrencia se obtiene la tabla de reservas de Emilia sin usar una sola fórmula cerrada: $(0+800{,}87)\cdot1{,}04=832{,}91$; $(832{,}91+800{,}87)\cdot1{,}04=1\,699{,}14$; $(1\,699{,}14+800{,}87)\cdot1{,}04=2\,600{,}01$, y así hasta llegar a 10 000 en el año 10. Es la forma en que lo hace el programa de reservas de una aseguradora: una suma y una multiplicación por título y por año.

*Diagrama: **La recurrencia, tres años.** Cada columna parte de la reserva del año anterior, le suma la prima de 800,87, multiplica por 1,04 y obtiene la reserva siguiente: 832,91; 1 699,14; 2 600,01. Se repite hasta llegar a 10 000 en el año 10.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-6))

Una consecuencia inmediata es que la reserva crece cada año en $P(1+i)+i\,{}_kV$: la prima capitalizada más el interés de la reserva ya formada. Como ${}_kV$ crece con $k$, los aumentos son cada vez mayores y la curva es convexa, como se ve en la figura de la reserva año a año (el [Ejercicio 13.5](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-ejr-5) lo demuestra).

> **Laboratorio interactivo: Recurrencia de la reserva: avanza año a año y mira la reserva anterior más la prima, con su interés, dar la reserva siguiente**
>
> La barra del año $k$ se descompone en tres colores: la reserva anterior (azul), la prima del año (verde) y el interés ganado sobre las dos (naranja). Con «Avanzar un año» o con el deslizador, la barra siguiente se arma sobre la anterior; las que faltan se ven con borde punteado. Cambia el interés técnico y la prima pura se recalcula. La lectura compara la recurrencia con la fórmula cerrada $P\,\ddot s_{\overline k|}$: la diferencia es 0,00.
>
> Capital 10 000, plazo 10 años, prima pura. La barra del año k se arma con la reserva anterior, la prima y su interés: reserva(k) = (reserva(k−1) + P)(1 + i).
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-lab-3

### Práctica (en la terminal): La reserva de un título por recurrencia y por el método prospectivo

Vas a calcular con NumPy y `numpy_financial` la prima pura del título de Emilia, su reserva año a año por recurrencia y por el método prospectivo, y a comparar ambas. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `titulo_capitalizacion.py` dentro de `matematica-financiera`. `numpy_financial` usa la convención de signos del flujo de caja: lo que se paga es negativo, por eso la prima se obtiene como `-npf.pmt(...)`, y `when="begin"` dice que los pagos son anticipados.

```
"""Reserva de un título de capitalización por recurrencia y por el método prospectivo.

Uso: python titulo_capitalizacion.py
"""
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt

C, n, i = 10_000, 10, 0.04          # capital, plazo en años, interés técnico
v = 1 / (1 + i)

# numpy_financial usa signos de flujo de caja: lo que se paga es negativo.
# pmt(..., when="begin") es la prima anticipada que acumula C al final.
P = -npf.pmt(i, n, 0, C, when="begin")
print(f"Prima pura P = {P:.2f}")

# Método de recurrencia: reserva(k+1) = (reserva(k) + P) (1 + i)
rec = [0.0]
for k in range(n):
    rec.append((rec[-1] + P) * (1 + i))

# Método prospectivo: C v^(n-k) menos el valor actual de las primas que faltan
def a_anticipada(m):
    """ä(m): valor actual de m pagos de 1 al comienzo de cada año."""
    return npf.pv(i, m, -1, 0, when="begin") if m > 0 else 0.0

pro = [C * v ** (n - k) - P * a_anticipada(n - k) for k in range(n + 1)]

print(" k   recurrencia   prospectivo   diferencia")
for k in range(n + 1):
    print(f"{k:2d}  {rec[k]:11.2f}  {pro[k]:11.2f}  {rec[k] - pro[k]:11.2e}")
print("Máxima diferencia:", f"{max(abs(a - b) for a, b in zip(rec, pro)):.2e}")

ks = np.arange(n + 1)
plt.figure(figsize=(7, 4.2))
plt.plot(ks, rec, "o-", label="reserva (recurrencia)")
plt.plot(ks, pro, "x--", label="reserva (prospectivo)")
plt.plot(ks, [P * k for k in range(n + 1)], ":", label="primas pagadas")
plt.xlabel("año k")
plt.ylabel("dólares")
plt.legend()
plt.tight_layout()
plt.savefig("reserva_titulo.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python titulo_capitalizacion.py
```

3. Mira la terminal y el archivo `reserva_titulo.png`.

**Qué observar:** la prima es 800,87 y las dos columnas de reservas coinciden en cada año (832,91; 1 699,14; 2 600,01; …; 10 000,00), con una diferencia de orden $10^{-12}$, que es solo el error de redondeo del computador: el método de recurrencia y el prospectivo son el mismo número. En la figura, la reserva (recurrencia) y las `x` del prospectivo se superponen, y la recta punteada de las primas pagadas queda por debajo de la reserva en todos los años: la diferencia son los intereses. El rescate se agrega en la sección siguiente.

## Valores de rescate y de rescisión

Emilia puede necesitar el dinero antes de tiempo. Si cancela el título en el año $k$, la entidad no le devuelve la reserva completa: ese dinero se invirtió para sostener el contrato, y salir antes obliga a la entidad a deshacer inversiones, a perder las primas futuras que contaba cobrar y a cubrir los gastos de emitir el título. Por eso el contrato fija un **valor de rescate** (*surrender value*) menor que la reserva.

**Definición 13.13** (valor de rescate). El **valor de rescate** al final del año $k$ es $R_k=\rho_k\,{}_kV$, donde $\rho_k\in[0,1]$ es un porcentaje pactado que crece con $k$ y llega a 1 en $n$. Siempre se cumple $R_k\le{}_kV$: devolver más que la reserva sería regalar dinero que la entidad necesita para cumplir con los demás suscriptores.

En el título de Emilia se usa una regla sencilla: $\rho_k=50\,\%+5\,\%\cdot k$. En el año 1 se devuelve el 55 % de la reserva y en el año 10, el 100 %.

| año $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| reserva | 832,91 | 1 699,14 | 2 600,01 | 3 536,92 | 4 511,31 | 5 524,67 | 6 578,56 | 7 674,62 | 8 814,51 | 10 000 |
| rescate | 458,10 | 1 019,48 | 1 690,01 | 2 475,84 | 3 383,48 | 4 419,73 | 5 591,78 | 6 907,15 | 8 373,78 | 10 000 |
| pagado $kP$ | 800,87 | 1 601,75 | 2 402,62 | 3 203,50 | 4 004,37 | 4 805,25 | 5 606,12 | 6 407,00 | 7 207,87 | 8 008,74 |

La tabla cuenta una historia que los folletos no destacan. Quien cancela en los primeros siete años recibe **menos de lo que pagó**: en el año 5, Emilia habría puesto 4 004,37 y recibiría 3 383,48, una pérdida de 620,89. Solo desde el año 8 el rescate supera a las primas pagadas. Es el precio de la liquidez, y el motivo de que un título de capitalización sea un ahorro para esperar y no para retirar.

**Observación 13.14** (Segundo paso de la práctica). Para comprobar la tabla en la terminal, agrega esto al final de `titulo_capitalizacion.py` del apartado anterior y vuelve a ejecutarlo (usa las listas `rec` y `P` que ya existen):

```
# Valor de rescate: 50 % de la reserva más 5 puntos por año cumplido
resc = [0.0] + [rec[k] * (0.5 + 0.05 * k) for k in range(1, n + 1)]
pagado = [P * k for k in range(n + 1)]
primer = next(k for k in range(1, n + 1) if resc[k] >= pagado[k])
print(f"El rescate supera a lo pagado desde el año {primer}: {resc[primer]:.2f} frente a {pagado[primer]:.2f}")
```

La última línea de la salida dice que el rescate supera a las primas pagadas desde el año 8, con 6 907,15 frente a 6 407,00, como en la tabla.

*Diagrama: **Reserva y valor de rescate.** Las dos curvas del año 1 al 10: la reserva, en azul, y el rescate, en naranja. En el año 5, la reserva es 4 511,31 y el rescate 3 383,48; la zona entre las dos, 1 127,83 en ese año, es lo que la entidad retiene. En el año 10 se juntan en 10 000.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-8))

El rescate no es la única salida. Emilia puede dejar de pagar y mantener el título con un capital menor, sin cobrar nada ahora.

**Definición 13.15** (valor reducido). Si el suscriptor deja de pagar primas al final del año $k$ y mantiene el título, el **capital reducido** (*paid-up value*) $C_k$ es el que la reserva ${}_kV$, sin primas futuras, forma al final del plazo. Como ya no hay primas que falten, el método prospectivo da $C_k\,v^{\,n-k}={}_kV$, es decir,

$$
C_k={}_kV\,(1+i)^{\,n-k}.\tag{13.8}
$$

La reserva simplemente se deja crecer. Para Emilia en el año 5, $C_5=4\,511{,}31\cdot1{,}04^5=5\,488{,}69$, y en el año 7, $C_7=6\,578{,}56\cdot1{,}04^3=7\,399{,}99$.

Con el rescate y la reducción se llega a la terminología de la rescisión. Los nombres cambian según el país y el contrato: en este curso, el **rescate** es la cancelación voluntaria con devolución inmediata, y la **rescisión** (*lapse*) es la terminación del contrato por falta de pago, en cuyo caso el contrato dice si se devuelve el valor de rescate o se deja el título con el capital reducido. Lo que importa es la regla de fondo: lo que se devuelve nunca supera la reserva, y el contrato lo anuncia en una tabla de **valores garantizados** (*guaranteed values*).

*Diagrama: **Tres caminos al final del año 5.** Si Emilia ya no puede pagar la prima, puede rescatar y cobrar 3 383,48 hoy, dejar el título reducido y cobrar 5 488,69 en el año 10, o seguir pagando las otras 5 primas y cobrar 10 000 en el año 10.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-diagrama-9))

> **Laboratorio interactivo: Rescate: cancela el título en el año que elijas y compara el valor de rescate con la reserva**
>
> Elige el año $k$ en que Emilia cancela y mueve la regla del rescate: el porcentaje de la reserva que se devuelve al empezar y los puntos que sube cada año. La gráfica muestra la reserva, el rescate, la zona de castigo y lo que Emilia ha pagado en primas. La lectura da el castigo, si recibe más o menos de lo que puso, el capital reducido que tendría en el año 10 y el primer año en que el rescate supera lo pagado.
>
> Valor de rescate = reserva × (porcentaje base + puntos por año cumplido), con tope del 100 %. Capital 10 000, prima pura 800,87, interés técnico 4 %.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#13-lab-4

> **En la práctica.** **Dónde vive esto hoy.** En una hoja de cálculo, la prima pura del título de Emilia es `=PAGO(4%;10;0;10000;1)` (el 1 final indica pagos al comienzo y el resultado sale negativo por la convención de signos), y la reserva al final del año $k$ es `=VF(4%;k;PAGO(4%;10;0;10000;1);0;1)`. En el sistema de una aseguradora, el módulo de reservas aplica la recurrencia a millones de contratos al cierre de cada mes y compara el total con los activos que respaldan esas obligaciones; la normativa de cada país exige que la reserva esté respaldada por inversiones y la supervisa, con reglas propias sobre la tasa técnica máxima. La tabla de valores garantizados de rescate que se entrega al contratar sale del mismo cálculo.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Calcula la prima pura anual anticipada de un título de capital 20 000 a 5 años con interés técnico del 4 %.

**Pista.** Usa $P=C/\ddot s_{\overline n|}$ con $\ddot s_{\overline5|}=\ddot a_{\overline5|}(1{,}04)^5$.

**Solución.** $\ddot s_{\overline5|}=5{,}632975$, así que $P=20\,000/5{,}632975=3\,550{,}52$ dólares al año. Las cinco primas suman 17 752,61.

**Ejercicio 13.2** ★☆☆. Calcula la reserva del título de Emilia al final del año 3 por los dos métodos y comprueba que coinciden.

**Pista.** Prospectivo: $C v^7-P\,\ddot a_{\overline7|}$, con $\ddot a_{\overline7|}=6{,}242137$. Retrospectivo: $P\,\ddot s_{\overline3|}$, con $\ddot s_{\overline3|}=3{,}246464$.

**Solución.** $10\,000\cdot0{,}759918-800{,}87\cdot6{,}242137=7\,599{,}18-4\,999{,}17=2\,600{,}01$, y $800{,}87\cdot3{,}246464=2\,600{,}01$. Coinciden, como dice el [Teorema 13.10](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-equivalencia).

**Ejercicio 13.3** ★☆☆. La aseguradora de Emilia sube el recargo al 10 % sobre la prima comercial. ¿Cuánto es ahora la prima comercial y cuánto de ella es recargo?

**Pista.** $P'=P/(1-r)$, y el recargo es $rP'$.

**Solución.** $P'=800{,}8745/0{,}90=889{,}86$ dólares; el recargo es $0{,}10\cdot889{,}86=88{,}99$. Emilia paga 19,34 dólares más al año que con el 8 %.

**Ejercicio 13.4** ★★☆. Demuestra $P^{(m)}=P\,d^{(m)}/d$ y calcula la prima anual de Emilia pagada por trimestres, y la cuota de cada trimestre.

**Pista.** La demostración es la del [Proposición 13.4](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-fracc). Para el número, $d^{(4)}=4(1-1{,}04^{-1/4})$.

**Solución.** $d^{(4)}=0{,}039029$ y $d=0{,}038462$, así que $P^{(4)}=800{,}87\cdot1{,}014746=812{,}69$ al año, en cuatro cuotas de 203,17 dólares. El suscriptor paga 11,82 dólares más al año que con prima anual.

**Ejercicio 13.5** ★★☆. Demuestra que la reserva del título crece cada año y que lo hace cada vez más rápido (que la sucesión ${}_kV$ es creciente y convexa).

**Pista.** Con la recurrencia, ${}_{k+1}V-{}_kV=P(1+i)+i\,{}_kV$. Si ${}_kV$ crece, ¿qué pasa con esa diferencia?

**Solución.** De la recurrencia, ${}_{k+1}V-{}_kV=P(1+i)+i\,{}_kV$. Como ${}_0V=0$ y todos los términos son positivos, por inducción ${}_kV\ge0$ y la diferencia es positiva: la sucesión crece. La diferencia $P(1+i)+i\,{}_kV$ crece con ${}_kV$, así que la segunda diferencia ${}_{k+2}V-2\,{}_{k+1}V+{}_kV=i\,({}_{k+1}V-{}_kV)>0$ y la sucesión es convexa. Con Emilia, los aumentos anuales son 832,91; 866,23; 900,87; …; 1 185,49 (de 8 814,51 a 10 000 en el último año).

**Ejercicio 13.6** ★★☆. Emilia deja de pagar el título al final del año 7 y lo mantiene reducido. ¿Qué capital cobra en el año 10? Compáralo con el rescate de ese momento llevado al año 10 al 4 %.

**Pista.** $C_7={}_7V\,(1+i)^3$; el rescate es $\rho_7\,{}_7V$ con $\rho_7=0{,}85$.

**Solución.** ${}_7V=6\,578{,}56$ y $C_7=6\,578{,}56\cdot1{,}124864=7\,399{,}99$ dólares en el año 10. El rescate de hoy es $0{,}85\cdot6\,578{,}56=5\,591{,}78$, que invertido al 4 % durante tres años llega a $5\,591{,}78\cdot1{,}124864=6\,289{,}99$. Reducir da 1 110,00 dólares más en el año 10, porque el rescate descuenta un 15 % de la reserva que el título reducido sigue aprovechando.

**Ejercicio 13.7** ★★☆. Con la regla $\rho_k=50\,\%+5\,\%\cdot k$, ¿desde qué año el rescate supera a las primas pagadas, $kP$? Verifícalo con los años 7 y 8.

**Pista.** Compara $\rho_k\,P\,\ddot s_{\overline k|}$ con $kP$ año por año; $P$ se cancela.

**Solución.** La condición es $\rho_k\,\ddot s_{\overline k|}\ge k$. Para $k=7$: $0{,}85\cdot8{,}214226=6{,}98<7$, no alcanza (5 591,78 contra 5 606,12). Para $k=8$: $0{,}90\cdot9{,}582795=8{,}62\ge8$, sí (6 907,15 contra 6 407,00). El primer año es el 8.

**Ejercicio 13.8** ★★★. Demuestra la [Proposición 13.11](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-separacion) y calcula, para una prima de 850 con capital 10 000 a 10 años al 4 %, la diferencia entre las reservas prospectiva y retrospectiva en el año 5.

**Pista.** Repite la demostración del [Teorema 13.10](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html#mf13-equivalencia) sin reemplazar $C$; al final queda $v^{n-k}(C-P'\ddot s_{\overline n|})$.

**Solución.** Sin reemplazar $C$: $C\,v^{n-k}-P'\,\ddot a_{\overline{n-k}|}-P'\,\ddot s_{\overline k|}=v^{n-k}\bigl(C-P'\,\ddot s_{\overline{n-k}|}-P'\,\ddot s_{\overline k|}(1+i)^{n-k}\bigr)=v^{n-k}\bigl(C-P'\,\ddot s_{\overline n|}\bigr)$, por la partición de $\ddot s_{\overline n|}$. Con $P'=850$: $850\cdot12{,}486351=10\,613{,}40$ y $v^5(10\,000-10\,613{,}40)=0{,}821927\cdot(-613{,}40)=-504{,}17$. La reserva prospectiva (4 283,86) queda 504,17 por debajo de la retrospectiva (4 788,03).

**Ejercicio 13.9** ★★★. Seguros Ejemplo promete el 4 % técnico y cobra las primas puras de Emilia, pero invierte solo al 3 % efectivo anual. ¿Cuánto tiene en el año 10 y cuánto le falta para pagar los 10 000?

**Pista.** Acumula las diez primas de 800,87 con $\ddot s_{\overline{10}|}$ calculada al 3 %.

**Solución.** Al 3 %, $d=0{,}029126$ y $\ddot s_{\overline{10}|}=(1{,}03^{10}-1)/d=11{,}807796$. Las primas valen $800{,}87\cdot11{,}807796=9\,456{,}56$ en el año 10 y le faltan $10\,000-9\,456{,}56=543{,}44$ dólares. El interés técnico es una promesa: si el mercado rinde menos, la diferencia sale del capital de la entidad. Por eso los reguladores limitan la tasa técnica que se puede usar para calcular las reservas.

## Con la IA

### Prompt para la IA: Revisa mi tabla de reservas

```
Te voy a pasar el cuadro de reservas de un título de capitalización: capital, plazo, interés técnico, prima y la reserva de cada año. Comprueba que la recurrencia ${}_{k+1}V=({}_kV+P)(1+i)$ se cumple en cada fila, que la reserva del año 0 es 0 y la del año $n$ es el capital, y que la prima es la pura. Señala la primera fila donde algo no cuadra sin darme el resultado correcto.
```

### Prompt para la IA: Explícame el rescate como si fuera un cliente

```
Soy el cliente de un título de capitalización y quiero cancelar en el año 5. Pídeme el capital, el plazo, la prima y la regla del rescate, y luego dime con números cuánto recibiría, cuánto pagué, cuánto perdí y qué pasaría si en vez de rescatar dejara el título reducido. Si olvido una condición del contrato, avísame qué dato falta.
```

## La idea clave

Un título de capitalización se calcula con una sola ecuación de equivalencia, $P\,\ddot s_{\overline n|}=C$, que fija la prima pura. La reserva es lo que la entidad debe tener en cada fecha: lo prometido menos lo que falta cobrar si se mira hacia adelante, o lo cobrado y acumulado si se mira hacia atrás; las dos coinciden cuando la prima es la pura, y la recurrencia ${}_{k+1}V=({}_kV+P)(1+i)$ la calcula año a año. Las primas comerciales agregan recargos y las fraccionadas cuestan algo más. El rescate devuelve una parte de la reserva, y el título reducido deja crecer la reserva sin más primas. **La reserva es lo que la entidad debe tener hoy para cumplir mañana: lo prometido menos lo que falta cobrar.**

## Pruébate

### Pruébate

- **¿Qué dice la ecuación de equivalencia para la prima pura?**
  Respuesta: Que el valor de las primas en el año $n$ es el capital: $P\,\ddot s_{\overline n|}=C$, o, en el año 0, $P\,\ddot a_{\overline n|}=C\,v^n$.
- **¿Cuánto es la prima pura del título de Emilia y cuánto cobra la entidad en total?**
  Respuesta: 800,87 al año; 8 008,74 en primas, y los intereses completan los 10 000.
- **¿Qué cuenta el método prospectivo y qué el retrospectivo?**
  Respuesta: El prospectivo, el valor actual de lo prometido menos lo que falta cobrar; el retrospectivo, el valor acumulado de lo cobrado hasta hoy.
- **¿Cuándo coinciden los dos métodos y cuánto se separan si no?**
  Respuesta: Coinciden si la prima es la pura; si no, la diferencia es $v^{n-k}(C-P'\,\ddot s_{\overline n|})$.
- **¿Cómo se pasa de la reserva de un año a la del siguiente?**
  Respuesta: Con la recurrencia: se suma la prima y se multiplica por $1+i$.
- **¿Por qué el rescate es menor que la reserva, y hasta qué año devuelve menos de lo pagado en el título de Emilia?**
  Respuesta: Porque la entidad retiene el costo de cancelar antes; devuelve menos de lo pagado hasta el año 7.
- **¿Qué es el capital reducido y cuánto vale en el año 5?**
  Respuesta: El capital que la reserva forma sin más primas, ${}_kV(1+i)^{n-k}$; 5 488,69 en el año 10.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la prima nivelada y por qué los seguros de vida usan reservas aun cuando el riesgo de morir es bajo al principio?
   Pista: busca «net level premium reserve life insurance».
2. ¿Qué pasó con las aseguradoras que habían prometido una tasa técnica alta cuando las tasas de mercado cayeron muy por debajo, y qué hicieron los reguladores?
   Pista: busca «guaranteed interest rate insurers low interest rates Solvency II».
3. ¿Por qué los contratos suelen permitir rescatar solo después de cierto plazo, y qué regla de rescate usan los productos de ahorro del mercado, donde no es una escala lineal?
   Pista: busca «surrender charge schedule savings policy».
4. ¿Cómo se valora el derecho a rescatar como una opción, y por qué los rescates en masa son un riesgo para una aseguradora?
   Pista: busca «surrender option policyholder lapse risk life insurers».
5. ¿Qué diferencia hay entre un título de capitalización, un depósito a plazo y un fondo de inversión con aportes periódicos?
   Pista: busca «capitalization bond vs term deposit vs savings plan».

## Para saber más

### Para saber más

- [Time value of money](https://en.wikipedia.org/wiki/Time_value_of_money) · el valor del dinero en el tiempo, base de todo el capítulo, en inglés
- [Actuarial present value](https://en.wikipedia.org/wiki/Actuarial_present_value) · el valor actual de pagos futuros, con rentas y reservas, en inglés
- [Actuarial reserve](https://en.wikipedia.org/wiki/Actuarial_reserve) · qué son las reservas de una aseguradora y cómo se calculan, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · pmt, pv y fv con la convención de signos del flujo de caja, en inglés
- [pandas: DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html) · para armar el cuadro de reservas con una columna por método, en inglés

---

# Depreciación, intereses variables y el cálculo de la tasa

*Un equipo pierde valor cada año, una tasa cambia a mitad de un crédito, una línea de crédito se usa unos días sí y otros no, y un banco anuncia 9 % pero el cliente termina pagando más. Todas son preguntas sobre el mismo objeto, un flujo de dinero en el tiempo. Este capítulo reparte el desgaste de un activo con cuatro métodos, acumula con tasas que cambian, calcula intereses sobre saldos diarios y, sobre todo, despeja la **tasa** de una operación: es la raíz de un polinomio, puede ser una, ninguna o varias, y se halla por bisección o por Newton-Raphson. Con ella se mide el costo real de un crédito con comisiones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos anteriores partían de la tasa: dada $i$, se calculaba un monto, una cuota o un precio. Este último capítulo reparte el desgaste de un activo, acumula con tasas que cambian y, después, da la vuelta al problema: dado el flujo, ¿cuál es la tasa? El análisis de convergencia de los métodos numéricos es de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html); aquí se usan y se ven fallar.

## Depreciación: línea recta, suma de dígitos, saldo decreciente y fondo de amortización

> **Imagínalo así.** Un tubo de pasta de dientes dura cinco semanas. Puedes contar que cada semana gastas lo mismo, o que gastas más al principio, cuando está lleno. El tubo es el mismo; lo que eliges es el calendario con que contabilizas el desgaste. La depreciación es ese calendario para un equipo.

**Observación 14.1** (Las finanzas de Emilia). Emilia compra para su estudio una computadora, una cámara y una impresora por **25 000 dólares**. Calcula que en 5 años podrá venderlas por **5 000** (su valor residual) y quiere saber cuánto cargar cada año como desgaste. En este capítulo también ve cuánto cuesta realmente su hipoteca.

**Definición 14.2** (depreciación). La **depreciación** (*depreciation*) es el reparto, entre los $n$ años de vida útil de un activo, de su **base depreciable** $V-S$, donde $V$ es el costo y $S$ el **valor residual** (*salvage value*). El cargo del año $k$ es $D_k$, y el **valor en libros** (*book value*) al final del año $k$ es $B_k=V-\sum_{j\le k}D_j$, con $B_0=V$ y $B_n=S$. Un método es una regla para elegir los $D_k$.

Cuatro reglas cubren lo que usa el cálculo financiero:

- **línea recta** (*straight line*): el mismo cargo cada año, $D_k=(V-S)/n$ y $B_k=V-k\,(V-S)/n$;
- **suma de dígitos** (*sum of the years' digits*): cargos que bajan en escalones iguales, $D_k=(V-S)\,\dfrac{n-k+1}{T}$ con $T=1+2+\dots+n=\dfrac{n(n+1)}2$;
- **saldo decreciente** (*declining balance*): un porcentaje fijo $r$ del valor en libros cada año, $D_k=r\,B_{k-1}$;
- **fondo de amortización** (*sinking fund*): se hacen depósitos iguales a una tasa $i$ de modo que el fondo reúna $V-S$, y el valor en libros es $V$ menos lo que lleva el fondo.

**Proposición 14.3** (fórmulas de los cuatro métodos). Con $V$, $S>0$, $n$ y, para el fondo, la tasa $i$:

(a) Suma de dígitos: $B_k=V-(V-S)\,\dfrac{k\,(2n-k+1)}{n(n+1)}$.

(b) Saldo decreciente: $B_k=V(1-r)^k$, y para que $B_n=S$ se necesita $r=1-(S/V)^{1/n}$.

(c) Fondo de amortización: el depósito anual es $D=(V-S)/s_{\overline n|}$, el valor en libros es $B_k=V-D\,s_{\overline k|}$ y el cargo del año $k$ es $D\,(1+i)^{k-1}$, que **crece** con el tiempo.

**Demostración · [Proposición 14.3](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-metodos).** (a) La suma de los primeros $k$ cargos es $(V-S)\sum_{j=1}^{k}(n-j+1)/T$, y $\sum_{j=1}^k(n-j+1)=kn-\frac{k(k+1)}{2}+k=\frac{k(2n-k+1)}2$. Dividida por $T=n(n+1)/2$ da la fracción de la fórmula.

(b) Si $D_k=rB_{k-1}$, entonces $B_k=B_{k-1}-rB_{k-1}=(1-r)B_{k-1}$, de donde $B_k=V(1-r)^k$ por inducción. La condición $B_n=S$ es $(1-r)^n=S/V$. Se necesita $S>0$: con $S=0$ habría que tomar $r=1$ y el activo se acabaría el primer año.

(c) Un depósito de $D$ al final de cada año forma $D\,s_{\overline k|}$ al final del año $k$ (el [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html)); la condición $D\,s_{\overline n|}=V-S$ da $D$. El aumento del fondo en el año $k$ es $D\,(s_{\overline k|}-s_{\overline{k-1}|})=D\,(1+i)^{k-1}$, porque $s_{\overline k|}=\sum_{j=0}^{k-1}(1+i)^j$. Es el depósito más el interés que ganan los anteriores. $\blacksquare$

∎

**Ejemplo 14.4** (el equipo de Emilia con los cuatro métodos). $V=25\,000$, $S=5\,000$, $n=5$; para el fondo, $i=6\,\%$.

- **Línea recta:** $20\,000/5=4\,000$ por año; libros 21 000; 17 000; 13 000; 9 000; 5 000.
- **Suma de dígitos:** $T=15$; cargos 6 666,67; 5 333,33; 4 000; 2 666,67 y 1 333,33.
- **Saldo decreciente:** $r=1-0{,}2^{1/5}=27{,}522\,\%$; cargos 6 880,51; 4 986,85; 3 614,37; 2 619,62 y 1 898,65, y libros 18 119,49; 13 132,64; 9 518,27; 6 898,65 y 5 000.
- **Fondo al 6 %:** $s_{\overline5|}=5{,}637093$ y $D=3\,547{,}93$; los cargos crecen: 3 547,93; 3 760,80; 3 986,45; 4 225,64 y 4 479,18.

Los cuatro suman 20 000. Cambia cuánto se carga cada año, no el total.

*Diagrama: **El valor en libros del equipo de Emilia.** Cinco puntos por método: línea recta (azul), suma de dígitos (naranja), saldo decreciente (verde) y fondo de amortización (negro punteado). Todos parten de 25 000 y terminan en 5 000; los dos métodos acelerados quedan por debajo de la recta, y el fondo, por encima.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-1))

*Diagrama: **El cargo de cada año.** Barras agrupadas por año: línea recta, suma de dígitos, saldo decreciente y fondo. Los dos métodos acelerados cargan más al principio (6 667 y 6 881 en el año 1) y menos al final; el fondo hace lo contrario (3 548 en el año 1 y 4 479 en el 5). Cada serie suma 20 000.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-2))

El orden de los valores en libros de la figura no es casualidad: se demuestra con convexidad.

**Proposición 14.5** (quién queda por encima y quién por debajo). Para $0\le k\le n$, los valores en libros cumplen

$$
\begin{gathered}B_k^{\text{saldo}}\le B_k^{\text{recta}}\le B_k^{\text{fondo}},\\ B_k^{\text{dígitos}}\le B_k^{\text{recta}}.\end{gathered}
$$

Es decir, los dos métodos acelerados nunca quedan por encima de la línea recta, y el fondo nunca queda por debajo.

**Demostración · [Proposición 14.5](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-orden).** La línea recta es el segmento que une $(0,V)$ con $(n,S)$. *Saldo decreciente:* $k\mapsto V(1-r)^k$ es convexa (es una exponencial) y vale $V$ en 0 y $S$ en $n$; una función convexa queda por debajo de su cuerda, que es la recta. *Suma de dígitos:* por la proposición [Proposición 14.3](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-metodos), $B^{\text{dígitos}}_k\le B^{\text{recta}}_k$ equivale a $\dfrac{k(2n-k+1)}{n(n+1)}\ge\dfrac kn$, es decir, $2n-k+1\ge n+1$, que es $k\le n$. *Fondo:* $k\mapsto(1+i)^k-1$ es convexa y nula en 0, así que $(1+i)^k-1\le\frac kn\bigl((1+i)^n-1\bigr)$, o sea $s_{\overline k|}\le\frac kn s_{\overline n|}$. Entonces $D\,s_{\overline k|}\le\frac kn(V-S)$ y $B^{\text{fondo}}_k=V-D\,s_{\overline k|}\ge V-\frac kn(V-S)$. $\blacksquare$

∎

Elegir el método es una decisión de contabilidad e impuestos: los acelerados concentran el gasto al inicio; el fondo, que carga más al final, sirve para planear la reposición de equipos.

*Diagrama: **Cómo elegir el método de depreciación.** Se parte de cómo rinde el equipo: parejo, línea recta; cada vez menos en escalones iguales, suma de dígitos; con un porcentaje fijo menos cada año, saldo decreciente; y si hay que juntar el dinero para reponerlo, fondo de amortización. En el año 1 del equipo de Emilia los cargos son 4 000, 6 666,67, 6 880,51 y 3 547,93.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-3))

*Diagrama: **El fondo de amortización del equipo.** Cada año Emilia deposita 3 547,93 al 6 %: los depósitos acumulados (azul) y los intereses del fondo (verde) forman 3 548; 7 309; 11 295; 15 521 y 20 000. Encima, con borde punteado, lo que falta por depreciar: el valor en libros 21 452; 17 691; 13 705; 9 479 y 5 000. El fondo más el valor en libros siempre suma 25 000.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-4))

> **Laboratorio interactivo: Compara los cuatro métodos de depreciación sobre el mismo activo: mira el valor en libros año a año**
>
> Cambia el valor del activo, el residual, la vida útil y la tasa del fondo. Las cuatro curvas de valor en libros parten del mismo punto y terminan en el mismo; la línea vertical marca el año que inspeccionas y la lectura da, para cada método, el cargo del año y el valor al cierre, además de la tasa fija del saldo decreciente. Fíjate en cuáles quedan por encima de la recta y cuáles por debajo.
>
> Todas las curvas empiezan en V y terminan en S. La línea recta es la referencia: las que quedan por debajo cargan más depreciación al principio.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-lab-1

## Intereses variables a lo largo de la operación

Hasta ahora la tasa era la misma en toda la operación. Muchos productos ajustan la tasa: un depósito que se renueva a la tasa vigente, un crédito de tasa variable que se revisa cada trimestre. En el [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html), la fuerza de interés $\delta(t)$ daba el caso continuo, $a(t)=\exp\int_0^t\delta$. Aquí está el caso por tramos.

**Proposición 14.6** (acumulación por tramos). Si la tasa efectiva del tramo $j$ es $i_j$, con $j=1,\dots,n$ y cada tramo de un año, un capital $C$ vale al final

$$
A(n)=C\prod_{j=1}^{n}(1+i_j).\tag{14.1}
$$

La **tasa constante equivalente** (*equivalent constant rate*) es la media geométrica de los factores, $i_{\text{eq}}=\bigl(\prod(1+i_j)\bigr)^{1/n}-1$, y nunca supera al promedio aritmético de las tasas: $i_{\text{eq}}\le\frac1n\sum i_j$, con igualdad solo si todas las tasas son iguales.

**Demostración · [Proposición 14.6](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-tramos).** La función de acumulación es continua y, al terminar el tramo $j$, el saldo se multiplica por $(1+i_j)$; encadenar los $n$ tramos da el producto. Para la comparación, el logaritmo es una función cóncava (su segunda derivada, $-1/x^2$, es negativa; [cap. 4 de Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html)), de modo que, por la desigualdad de Jensen (una función cóncava toma en la media de los puntos un valor al menos igual a la media de sus valores; el [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html) la demuestra para una convexa con la recta tangente, y con una cóncava se invierte), $\frac1n\sum\ln(1+i_j)\le\ln\bigl(\frac1n\sum(1+i_j)\bigr)$. Tomando exponencial, la media geométrica de los factores es a lo sumo su media aritmética, $1+i_{\text{eq}}\le1+\frac1n\sum i_j$. La igualdad en Jensen exige que todos los factores coincidan. $\blacksquare$

∎

**Ejemplo 14.7** (un depósito que se renueva a la tasa del momento). Emilia coloca 10 000 dólares en un depósito a un año que renueva cuatro veces, con tasas de 6 %, 7 %, 5 % y 6 %. Al final del año 4 tiene $10\,000\cdot1{,}06\cdot1{,}07\cdot1{,}05\cdot1{,}06=12\,623{,}65$ dólares, o sea una tasa equivalente del 5,9976 % anual. Si usara el promedio de las tasas, 6 %, calcularía $10\,000\cdot1{,}06^4=12\,624{,}77$: sobrestima en 1,12 dólares.

*Diagrama: **La acumulación por trozos.** Cuatro escalones, uno por año, con las tasas 6 %, 7 %, 5 % y 6 %: el monto sube a 10 600; 11 342; 11 909,10 y 12 623,65. La línea punteada es la tasa constante equivalente, 5,9976 %, que llega al mismo punto final.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-5))

Cuando la tasa de un crédito cambia, el banco no cambia el plazo: recalcula la cuota con el saldo del momento, la tasa nueva y las cuotas que faltan (el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html)). Si a la hipoteca de Emilia, después de 60 cuotas, le suben la tasa del 9 % al 11 % nominal mensual, el saldo de 106 448,46 queda por pagar en 180 cuotas a $0{,}11/12$ por mes, y la cuota pasa de 1 079,67 a

$$
c=106\,448{,}46\cdot\frac{0{,}11/12}{1-(1+0{,}11/12)^{-180}}=1\,209{,}89\ \text{dólares}.
$$

Subir la tasa sin cambiar el plazo encarece 130,22 dólares cada mes.

> **Laboratorio interactivo: Intereses variables: dibuja una tasa distinta por tramo y mira la acumulación por trozos**
>
> Elige una tasa para cada uno de los cuatro años y el capital. Cada escalón es un año y su altura, el monto al final de ese año. La lectura da el monto final, la tasa constante equivalente y lo que acumularías si usaras por error el promedio de las tasas. El selector cambia entre interés compuesto por tramos (los intereses se reinvierten) y simple (se pagan aparte).
>
> Cada escalón es un año con su tasa. A interés compuesto se multiplican los factores (1 + iⱼ) de cada tramo; a interés simple se suman los intereses de cada año sobre el capital original.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-lab-4

## Créditos a corto plazo y operaciones de fideicomiso

Los créditos de menos de un año suelen calcularse con el año comercial de 360 días y con intereses simples sobre el saldo de cada día. Dos modalidades son comunes en la banca.

**Intereses sobre saldos diarios.** En una línea de crédito rotativa o una cuenta con sobregiro, el saldo cambia varias veces al mes. Se calcula el interés de cada tramo de saldo constante $S_j$ durante $d_j$ días a la tasa anual $i$ y se suman. Si se acumulan los **numerales** (*interest numbers*) $N_j=S_jd_j$, el interés total es

$$
I=\sum_j S_j\,d_j\,\frac i{360}=\frac{\sum_jN_j}{360/i}=\frac{\sum_jN_j}{\text{divisor fijo}},\tag{14.2}
$$

y el **divisor fijo** (*fixed divisor*) $360/i$ es el mismo todos los meses mientras la tasa no cambie. Es el cálculo de los sistemas de cuentas corrientes, a veces llamado **método hamburgués** (*Hamburg method*).

**Ejemplo 14.8** (la línea de crédito de Emilia). Durante 30 días Emilia usa una línea de crédito al 18 % anual (año de 360): 2 000 dólares los días 1 a 10, 3 500 los días 11 a 22 y 1 200 los días 23 a 30. Los numerales son $2\,000\cdot10=20\,000$; $3\,500\cdot12=42\,000$ y $1\,200\cdot8=9\,600$, que suman 71 600. El divisor fijo es $360/0{,}18=2\,000$, así que el interés del mes es $71\,600/2\,000=35{,}80$ dólares.

*Diagrama: **Saldos diarios.** El saldo de la línea de crédito de Emilia en 30 días: 2 000 durante 10 días, 3 500 durante 12 y 1 200 durante 8. Cada rectángulo es un numeral (saldo por días): 20 000, 42 000 y 9 600; su suma, 71 600, dividida por el divisor fijo 2 000, da 35,80 dólares de interés.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-6))

**Interés cobrado por adelantado.** En un crédito a 90 días con intereses descontados, el banco entrega el capital menos el interés. Si Emilia pide 10 000 al 18 % anual descontado (año de 360), paga $10\,000\cdot0{,}18\cdot90/360=450$ de interés por adelantado y recibe 9 550. En 90 días devuelve 10 000, así que la tasa del período es $450/9\,550=4{,}7120\,\%$ y la tasa efectiva anual, con año de 360 días, es $(1{,}047120)^4-1=20{,}22\,\%$, mayor que el 18 % de la etiqueta. Es el descuento comercial del [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html).

**Fideicomisos.** Un **fideicomiso** (*trust*) es un contrato por el cual una persona transfiere dinero a una entidad fiduciaria para que lo administre en beneficio de un tercero. Para las finanzas, el de ahorro o inversión es un fondo con aportes periódicos, un rendimiento y una **comisión fiduciaria** (*trustee fee*) sobre el saldo. Si el fondo rinde $i$ al año y cada año se descuenta la fracción $c$ del saldo, el factor anual neto es $(1+i)(1-c)$ y la tasa neta

$$
i_{\text{neta}}=(1+i)(1-c)-1.\tag{14.3}
$$

El fondo con aportes $a$ al comienzo de cada año sigue la recurrencia $F_k=(F_{k-1}+a)(1+i)(1-c)$, la misma del [cap. 13](https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html) con una tasa menor.

**Ejemplo 14.9** (el fideicomiso de Lara). Emilia aporta 3 600 dólares al comienzo de cada año, durante 10 años, a un fideicomiso para los estudios de Lara, un vehículo distinto del plan de ahorro de Banco Ejemplo del [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html), con los mismos aportes. El fondo rinde 6 % y la fiduciaria cobra 0,5 % del saldo al final de cada año. La tasa neta es $1{,}06\cdot0{,}995-1=5{,}47\,\%$ y el fondo al final del año 10 es $48\,818{,}08$ dólares, contra $50\,297{,}91$ del plan sin comisión: la comisión, que parece mínima, le cuesta 1 479,83 dólares.

## La tasa interna de retorno como raíz de un polinomio

Si se conoce el flujo y se busca la tasa, aparece la **tasa interna de retorno** (*internal rate of return*, TIR).

**Definición 14.10** (valor actual neto y tasa interna). Un **flujo** $F_0,F_1,\dots,F_n$ coloca el pago o cobro $F_k$ en el instante $k$ (positivo si se cobra, negativo si se paga). Su **valor actual neto** (*net present value*, VAN) a la tasa $i>-1$ es

$$
\operatorname{VAN}(i)=\sum_{k=0}^{n}F_k\,(1+i)^{-k}.\tag{14.4}
$$

Una **tasa interna** $i^*$ es una tasa que anula el valor actual neto: $\operatorname{VAN}(i^*)=0$.

Con $v=1/(1+i)$ el valor actual neto es el polinomio $p(v)=\sum_{k}F_kv^k$, de grado $n$. Como $i\mapsto v$ lleva $(-1,\infty)$ sobre $(0,\infty)$ de manera biyectiva y decreciente, **las tasas internas son las raíces reales positivas del polinomio** $p$. Es una ecuación polinómica, y de grado alto no se resuelve con fórmula: por eso hace falta un método numérico.

**Ejemplo 14.11** (los flujos de Emilia: dos tasas). Con el flujo $-1\,000$, $+2\,300$, $-1\,320$, el polinomio es $p(v)=-1\,000+2\,300v-1\,320v^2$. Sus raíces salen de la ecuación de segundo grado:

$$
v=\frac{2\,300\pm\sqrt{2\,300^2-4\cdot1\,320\cdot1\,000}}{2\cdot1\,320}=\frac{2\,300\pm100}{2\,640},
$$

es decir, $v=0{,}9091$ y $v=0{,}8333$, o sea $i^*=10\,\%$ y $i^*=20\,\%$. Entre las dos tasas el valor actual neto es positivo (máximo, unos 2 dólares, en $i=14{,}78\,\%$), y fuera de ellas, negativo. Es una operación con un gasto de cierre: preguntar «¿cuál es su rendimiento?» no tiene una sola respuesta.

**Ejemplo 14.12** (el rendimiento del bono: una sola tasa). Un bono del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) de nominal 1 000 y cupón semestral de 40 que cuesta 980 tiene el flujo $-980,\,40,\dots,40,\,1\,040$ (nueve cupones y, al final, el décimo más el nominal). Su tasa interna semestral es 4,2497 %, el rendimiento nominal anual de 8,4993 % que se halló allí. Aquí el polinomio es de grado 10 y no se resuelve a mano.

*Diagrama: **El valor actual neto como función de la tasa.** La curva del flujo $-1\,000$, $+2\,300$, $-1\,320$ cruza el eje en 10 % y en 20 %: dos tasas internas. Entre ellas el valor actual neto es positivo (un máximo de unos 2 dólares), y en 0 % vale $-20$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-7))

`TIR` en una hoja de cálculo y `numpy_financial.irr` resuelven este problema; la segunda calcula las raíces del polinomio con `numpy.roots` y devuelve la tasa más cercana a cero. Una sola respuesta puede esconder las otras.

> **Laboratorio interactivo: Flujos con varios cambios de signo: mira aparecer dos tasas internas**
>
> Cinco flujos, de $F_0$ a $F_4$, que mueves con deslizadores o eliges con los botones. La curva es el valor actual neto de $-50\,\%$ a $150\,\%$ y cada cruce con el eje es una tasa interna. La lectura cuenta los cambios de signo del flujo y de sus sumas acumuladas y dice qué conclusión permiten la regla de Descartes y el criterio de Norstrøm, que vienen en la sección siguiente.
>
> Cada flujo es el pago o cobro del año 0 al 4 (positivo si Emilia cobra, negativo si paga). Mueve los deslizadores y cuenta los cruces con el eje: son las tasas internas con i entre −50 % y 150 %.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-lab-3

## Existencia y unicidad: la regla de los signos de Descartes y el criterio de Norstrøm

¿Cuántas tasas internas puede tener un flujo? Una pista está en la forma de la sucesión de signos de los $F_k$. Se llama $\nu$ al número de **cambios de signo** de una sucesión: los pares consecutivos no nulos con signo opuesto, saltando los ceros.

**Teorema 14.13** (regla de los signos de Descartes). Sea $p(x)=a_0+a_1x+\dots+a_Nx^N$ un polinomio real con $a_0\ne0$ y $a_N\ne0$. Si $Z$ es el número de raíces positivas de $p$ contadas con su multiplicidad y $\nu$ el número de cambios de signo de $(a_0,a_1,\dots,a_N)$, entonces

$$
Z\le \nu\qquad\text{y}\qquad \nu-Z\ \text{es par}.\tag{14.5}
$$

La idea: la paridad sale de mirar cómo se comporta $p$ en $0$ y en $\infty$, y la cota de que al derivar se pierde a lo sumo un cambio de signo, mientras que el teorema de Rolle dice que al derivar se pierde a lo sumo una raíz.

**Demostración · [Teorema 14.13](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-descartes).** **Paridad.** Cerca de $0$, $p$ tiene el signo de $a_0$ y, para $x$ grande, el de $a_N$. En $(0,\infty)$ el signo de $p$ solo cambia en una raíz de multiplicidad impar, y una raíz de multiplicidad par lo deja igual; por tanto $Z$ es impar exactamente cuando $a_0a_N<0$. Por otro lado, la sucesión de signos de los coeficientes empieza con el de $a_0$, termina con el de $a_N$ y cada cambio invierte el signo, así que $\nu$ es impar exactamente cuando $a_0a_N<0$. Luego $Z\equiv \nu\pmod 2$.

**Cota, por inducción en $N$.** Si $N=0$, $Z=\nu=0$. Sea $N\ge1$ y supón el resultado para los grados menores. La derivada es $p'(x)=a_1+2a_2x+\dots+Na_Nx^{N-1}$. Escribe $p'=x^mq$ con $q(0)\ne0$ y $\deg q<N$; las raíces positivas de $p'$ son las de $q$, con la misma multiplicidad, y los coeficientes de $q$ son los de $p'$ sin los ceros iniciales, así que $\nu(q)$ es el número de cambios de signo de $(a_1,\dots,a_N)$ (los factores $2,3,\dots,N$ son positivos). Quitar el primer término de una sucesión no puede aumentar sus cambios de signo, de modo que $\nu(q)\le \nu(p)$.

Por el teorema de Rolle (entre dos ceros de una función derivable hay un cero de su derivada; [Cálculo](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)), si $p$ tiene raíces positivas distintas $x_1<\dots<x_r$ de multiplicidades $m_1,\dots,m_r$, entonces $p'$ se anula en cada $x_j$ con multiplicidad $m_j-1$ y, además, en al menos un punto de cada intervalo $(x_j,x_{j+1})$: hay $r-1$ de esos intervalos. Así $Z(p')\ge\sum(m_j-1)+(r-1)=Z(p)-1$, es decir, $Z(p)\le Z(q)+1$. Con la hipótesis de inducción, $Z(p)\le \nu(q)+1\le \nu(p)+1$. Como $Z(p)\equiv \nu(p)\pmod 2$, $Z(p)\le \nu(p)+1$ obliga a $Z(p)\le \nu(p)$. $\blacksquare$

∎

Aplicada al polinomio $p(v)=\sum F_kv^k$ de un flujo (quitando los ceros extremos, que no cambian las raíces positivas), la regla da lo que se necesita.

**Corolario 14.14** (flujo convencional). Si el flujo $F_0,\dots,F_n$ tiene un solo cambio de signo (una inversión inicial seguida de cobros, o al revés), tiene **exactamente una** tasa interna. Si no tiene ningún cambio de signo (solo cobros o solo pagos), no tiene tasa interna. Con $\nu\ge2$ cambios, tiene a lo sumo $\nu$ tasas internas, y el número de ellas, contando multiplicidades, tiene la misma paridad que $\nu$.

**Demostración · [Corolario 14.14](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-convencional).** Con $\nu=0$, la cota $Z\le \nu$ da $Z=0$. Con $\nu=1$, $Z\le1$ y $\nu-Z$ es par, así que $Z=1$. Para $\nu\ge2$ se aplica el teorema. Las raíces $v>0$ corresponden una a una con las tasas $i=1/v-1>-1$. $\blacksquare$

∎

La regla cuenta, pero no decide con varios cambios: el flujo de Emilia tiene $\nu=2$ y $Z=2$, y el de cobrar 1 000, pagar 1 500 y cobrar 1 000 tiene $\nu=2$ y $Z=0$ (el discriminante de $1\,000-1\,500v+1\,000v^2$ es negativo). Mirar las sumas acumuladas da un criterio suficiente de unicidad.

**Teorema 14.15** (criterio de Norstrøm). Sea $F_0,\dots,F_n$ un flujo y $\Sigma_k=F_0+\dots+F_k$ sus sumas acumuladas, con $\Sigma_n\ne0$. Si la sucesión $(\Sigma_0,\dots,\Sigma_n)$ tiene **exactamente un** cambio de signo, el flujo tiene exactamente una tasa interna positiva ($i^*>0$), y $i=0$ no es raíz.

**Demostración · [Teorema 14.15](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-norstrom).** En $v=1$, $p(1)=\sum F_k=\Sigma_n\ne0$, así que $i=0$ no es raíz. Las tasas positivas corresponden a $v\in(0,1)$. Sea $\tilde\Sigma_k=\Sigma_k$ para $k\le n$ y $\tilde\Sigma_k=\Sigma_n$ para $k>n$. Para $0<v<1$,

$$
(1-v)\sum_{k\ge0}\tilde\Sigma_kv^k=\sum_{k\ge0}(\tilde\Sigma_k-\tilde\Sigma_{k-1})v^k=\sum_{k=0}^nF_kv^k=p(v),
$$

con $\tilde\Sigma_{-1}=0$, porque $\tilde\Sigma_k-\tilde\Sigma_{k-1}=0$ para $k>n$. Entonces $p$ y $g(v)=\sum_{k\ge0}\tilde\Sigma_kv^k$ tienen las mismas raíces en $(0,1)$, y la sucesión $\tilde\Sigma$ tiene también exactamente un cambio de signo (la cola repite $\Sigma_n$).

Supón que el cambio es de $-$ a $+$ (el otro caso es el de $-p$). Sea $m$ el primer índice con $\tilde\Sigma_m>0$: los $\tilde\Sigma_k$ con $k<m$ son $\le0$ (y alguno es $<0$) y los de $k\ge m$ son $\ge0$. Define

$$
h(v)=\frac{g(v)}{v^m}=-\sum_{k<m}|\tilde\Sigma_k|\,v^{k-m}+\sum_{k\ge m}\tilde\Sigma_k\,v^{k-m},\qquad 0<v<1.
$$

En la primera suma, cada término $-|\tilde\Sigma_k|v^{k-m}$ tiene exponente negativo y es creciente en $v$ (estrictamente si $\tilde\Sigma_k\ne0$); en la segunda, cada término tiene exponente $\ge0$ y es no decreciente. Así $h$ es estrictamente creciente. Cuando $v\to0^+$, los términos negativos tienden a $-\infty$ y los demás quedan acotados, así que $h\to-\infty$. Cuando $v\to1^-$, la segunda suma es al menos $\Sigma_n\sum_{k>n}v^{k-m}=\Sigma_nv^{n+1-m}/(1-v)\to+\infty$, mientras que el resto queda acotado: $h\to+\infty$. Una función continua, estrictamente creciente, de $-\infty$ a $+\infty$ se anula exactamente una vez. $\blacksquare$

∎

**Ejemplo 14.16** (tres cambios de signo y una sola tasa). El flujo $-1\,000$, $+600$, $-200$, $+900$, $+900$ tiene tres cambios de signo, así que Descartes dice solo «1 o 3». Sus sumas acumuladas son $-1\,000$, $-400$, $-600$, $+300$, $+1\,200$: **un** cambio de signo. Por Norstrøm hay una única tasa positiva, y numéricamente es 33,44 %. El flujo de Emilia tiene sumas $-1\,000$, $+1\,300$, $-20$: dos cambios, el criterio calla, y hay dos tasas.

*Diagrama: **Cuántas tasas internas tiene un flujo.** Se cuentan los cambios de signo del flujo: 0 cambios, ninguna tasa; 1 cambio, una; 2 o más, Descartes acota por $V$ y se miran las sumas acumuladas: con un solo cambio y $\Sigma_n\ne0$, Norstrøm da una única tasa positiva; en otro caso puede haber 0, 1 o varias y se buscan numéricamente.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-8))

## Bisección y Newton-Raphson para la tasa (el análisis de convergencia está en Análisis numérico)

Saber que hay una raíz no la da. Hay dos métodos clásicos para hallarla. Ambos se aplican a la función $f(i)=\operatorname{VAN}(i)$; la comparación fina de su rapidez es de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

**Bisección** (*bisection method*). Si $f(a)$ y $f(b)$ tienen signo opuesto, hay una raíz en $[a,b]$ por el teorema del valor intermedio (una función continua que cambia de signo en $[a,b]$ se anula en algún punto; [Cálculo](https://aaramirez.github.io/mate-calculo/03-continuidad.html)). Se toma el punto medio $m$ y se conserva la mitad donde el signo sigue cambiando. Tras $k$ pasos la raíz queda en un intervalo de ancho $(b-a)/2^k$, de modo que para un error menor que $\varepsilon$ bastan $k\ge\log_2\frac{b-a}\varepsilon$ pasos. Siempre converge, pero lento.

**Newton-Raphson** (*Newton's method*). Se reemplaza la curva por su tangente en el punto actual $i_k$ y se toma como siguiente aproximación el punto donde la tangente corta el eje:

$$
i_{k+1}=i_k-\frac{\operatorname{VAN}(i_k)}{\operatorname{VAN}'(i_k)},\qquad \operatorname{VAN}'(i)=-\sum_{k\ge1}k\,F_k\,(1+i)^{-k-1}.\tag{14.6}
$$

Es muy rápido cerca de la raíz, pero depende del punto de partida: con la derivada cercana a cero el salto es enorme, y con varias raíces se llega a una u otra.

**Ejemplo 14.17** (los dos métodos sobre el bono). Para el bono a 980 del [Ejemplo 14.12](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-ej-bono), Newton desde $j_0=2\,\%$ da 4,0121 %; 4,2469 %; 4,2497 % y 4,249656 %: en cuatro pasos tiene seis cifras. La bisección en $[3\,\%,6\,\%]$ da 4,5 %; 3,75 %; 4,125 %; 4,3125 %; … y necesita 16 pasos para que el intervalo mida menos de una millonésima. En el flujo de Emilia, Newton desde 2 %, 5 % o 12 % llega al 10 %, y desde 25 % llega al 20 %: el máximo de la curva, en 14,78 %, separa los dos lados.

*Diagrama: **Newton-Raphson y bisección sobre el bono a 980.** A la izquierda, las tangentes llevan la tasa de 2 % a 4,0121 %, 4,2469 % y 4,2497 %. A la derecha, el intervalo entre 3 % y 6 % se parte por la mitad en cada paso: tras 5 pasos mide 0,094 % (el primer renglón es el intervalo inicial), y hacen falta 16 para bajar de una millonésima.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-9))

En un flujo convencional, Newton se porta bien: el VAN de una inversión seguida de cobros es decreciente y convexo, y el [Ejercicio 14.9](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-ejr-9) demuestra que desde la izquierda de la raíz la sucesión sube hasta ella.

> **Laboratorio interactivo: Newton-Raphson en vivo sobre el valor actual neto: mueve el punto de partida y mira las iteraciones**
>
> Elige un flujo y el punto de partida. «Un paso» dibuja la tangente en el punto actual y lleva la aproximación adonde la tangente corta el eje; «Hasta converger» repite hasta que el cambio sea menor que $10^{-10}$. La lectura lista las últimas iteraciones con el valor actual neto y su derivada. Con el flujo de Emilia prueba partir a la izquierda y a la derecha de 14,8 %, el máximo de la curva, y mira a cuál de las dos tasas llegas.
>
> Cada paso reemplaza la curva por su tangente en el punto actual y salta adonde la tangente corta el eje: i(k+1) = i(k) − VAN(i(k)) / VAN′(i(k)).
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-lab-2

### Práctica (en la terminal): La tasa interna con `numpy_financial.irr`, con Newton de SciPy y por bisección

Vas a calcular las tasas internas del bono a 980 y del flujo de Emilia de tres maneras y a ver que, con dos cambios de signo, el resultado depende del punto de partida. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `tasa_interna.py` dentro de `matematica-financiera`. `numpy_financial` usa la convención de signos del flujo de caja: lo que se paga es negativo y lo que se cobra, positivo.

```
"""Tasa interna de retorno: numpy_financial.irr, Newton-Raphson de SciPy y bisección propia.

Uso: python tasa_interna.py
"""
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt
from scipy.optimize import newton

# Convención de numpy_financial: lo que se paga es negativo, lo que se cobra es positivo.
flujos = {
    "bono a 980 (por semestre)": [-980] + [40] * 9 + [1040],
    "Emilia: -1000, +2300, -1320 (por año)": [-1000, 2300, -1320],
}

def van(i, f):
    """Valor actual neto a la tasa i (por período)."""
    return sum(c / (1 + i) ** t for t, c in enumerate(f))

def dvan(i, f):
    """Derivada del VAN respecto de i: -sum t F_t (1+i)^(-t-1)."""
    return sum(-t * c / (1 + i) ** (t + 1) for t, c in enumerate(f))

def biseccion(f, a, b, tol=1e-8):
    """Bisección de VAN en [a, b]; devuelve la raíz y el número de pasos."""
    fa = van(a, f)
    assert fa * van(b, f) < 0, "el intervalo no encierra un cambio de signo"
    pasos = 0
    while b - a > tol:
        m = (a + b) / 2
        pasos += 1
        if fa * van(m, f) <= 0:
            b = m
        else:
            a, fa = m, van(m, f)
    return (a + b) / 2, pasos

for nombre, f in flujos.items():
    print("\n==", nombre)
    # Las tasas internas son las raíces reales positivas del polinomio en v = 1/(1+i)
    raices = np.roots(f[::-1])
    reales = sorted(1 / r.real - 1 for r in raices if abs(r.imag) < 1e-9 and r.real > 0)
    print("raíces del polinomio ->", ", ".join(f"{x:.6%}" for x in reales))
    print("numpy_financial.irr   ->", f"{npf.irr(f):.6%}", "(la raíz más cercana a cero)")
    for x0 in (0.02, 0.05, 0.12, 0.25):
        try:
            print(f"newton desde {x0:.0%}    ->", f"{newton(van, x0, fprime=dvan, args=(f,)):.6%}")
        except RuntimeError:
            print(f"newton desde {x0:.0%}    -> no convergió")
    if len(reales) == 1:
        r, p = biseccion(f, 0.03, 0.06)
        print(f"bisección en [3 %, 6 %] -> {r:.6%} en {p} pasos")
    else:
        r1, p1 = biseccion(f, 0.0, 0.15)
        r2, p2 = biseccion(f, 0.15, 0.40)
        print(f"bisección en [0, 15 %] -> {r1:.6%} ({p1} pasos); en [15 %, 40 %] -> {r2:.6%} ({p2} pasos)")

# Curva del VAN de los flujos de Emilia
x = np.linspace(0, 0.30, 301)
f2 = flujos["Emilia: -1000, +2300, -1320 (por año)"]
plt.figure(figsize=(7, 4.2))
plt.plot(x * 100, [van(i, f2) for i in x])
plt.axhline(0, color="gray", lw=1)
plt.xlabel("tasa i (%)")
plt.ylabel("VAN")
plt.title("Dos tasas internas: 10 % y 20 %")
plt.tight_layout()
plt.savefig("van_dos_raices.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python tasa_interna.py
```

3. Mira la terminal y el archivo `van_dos_raices.png`.

**Qué observar:** para el bono hay una sola raíz, 4,249656 % por semestre, y los tres métodos coinciden desde cualquier punto de partida (la bisección en $[3\,\%,6\,\%]$ usa 22 pasos porque aquí la tolerancia es $10^{-8}$; el texto contaba 16 pasos para una millonésima, $10^{-6}$). Para el flujo de Emilia el polinomio tiene dos raíces, 10 % y 20 %, y cada método devuelve una distinta según cómo se use: `npf.irr` entrega 10 % (la más cercana a cero), Newton llega al 10 % desde 2 %, 5 % y 12 %, pero al 20 % desde 25 %, y la bisección da una u otra según el intervalo. Una sola tasa interna no basta para decidir si una operación es buena.

## La tasa de costo efectivo de un crédito con comisiones

Cuando un banco anuncia «9 % anual», ese número es la tasa del contrato, y el cliente suele pagar además una comisión de apertura, gastos de estudio de título o un seguro. Lo que el cliente recibe en la mano es menos que lo que se le presta, mientras que las cuotas se calculan sobre el monto completo. La tasa que mide el costo real es la tasa interna del flujo que ve el cliente.

**Definición 14.18** (tasa de costo efectivo). La **tasa de costo efectivo** (*effective cost of credit*; en la normativa de protección al consumidor financiero de cada país, la «tasa efectiva anual» o el «costo financiero total») de un crédito es la tasa interna del flujo del cliente: $+$ lo que recibe realmente en el instante 0, y $-$ cada pago que hace, incluidas las comisiones y los seguros que forman parte del costo del crédito.

**Proposición 14.19** (recibir menos encarece la tasa). Si las cuotas son positivas y el cliente recibe $0<R<L$, donde $L$ es el monto sobre el que se calcularon las cuotas a la tasa del contrato $t_0$, entonces el costo efectivo por período $t^*$ cumple $t^*>t_0$, y es único.

**Demostración · [Proposición 14.19](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-costo-mayor).** El valor actual de las cuotas, $\Pi(t)=\sum_k c_k(1+t)^{-k}$ con $c_k>0$, es estrictamente decreciente en $t>-1$, porque cada término lo es. La tasa del contrato cumple $\Pi(t_0)=L$ y el costo efectivo $\Pi(t^*)=R$. Como $R<L$ y $\Pi$ es estrictamente decreciente, $t^*>t_0$; y como es estrictamente monótona, la solución es única. $\blacksquare$

∎

**Ejemplo 14.20** (la hipoteca de Emilia con comisión y gastos). La hipoteca de 120 000 dólares al 9 % nominal mensual a 20 años (el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html)) tiene cuota de 1 079,67 y una tasa mensual de $0{,}09/12=0{,}75\,\%$, es decir, una efectiva anual de $1{,}0075^{12}-1=9{,}3807\,\%$. Pero el banco cobra una comisión de apertura del 1 % (1 200 dólares) y gastos de 800: Emilia recibe $120\,000-1\,200-800=118\,000$ y paga 240 cuotas de 1 079,67. La tasa mensual que iguala $118\,000=1\,079{,}67\,a_{\overline{240}|t}$ es $t^*=0{,}769687\,\%$, de modo que el costo efectivo anual es

$$
(1{,}00769687)^{12}-1=9{,}6374\,\%,
$$

frente a 9,3807 %: las comisiones suman 0,2567 puntos de tasa. En dólares, Emilia paga en total 259 121,08 por los 118 000 que recibe.

*Diagrama: **El costo efectivo de la hipoteca.** Arriba, la línea de tiempo: Emilia recibe 118 000 (120 000 menos 1 200 de comisión y 800 de gastos) y paga 240 cuotas de 1 079,67. Abajo, tres barras: nominal 9 %, efectiva sin comisiones 9,3807 % y costo efectivo con comisiones 9,6374 %.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-diagrama-10))

> **Laboratorio interactivo: Costo efectivo: agrega comisiones y gastos iniciales a un crédito y mira la tasa de costo efectivo separarse de la nominal**
>
> Mueve el préstamo, la tasa nominal, el plazo, la comisión de apertura, los gastos iniciales y un seguro mensual. La curva es el valor actual de las cuotas en función de la tasa mensual: cruza la línea de lo prestado en la tasa del contrato y la línea de lo recibido en el costo efectivo, siempre más a la derecha, como dice la proposición. Con los valores iniciales sale 0,769687 % mensual y 9,6374 % anual.
>
> La curva es el valor actual de todas las cuotas a cada tasa mensual. Donde cruza la línea de lo prestado está la tasa del contrato; donde cruza la línea de lo recibido está el costo efectivo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#14-lab-5

> **En la práctica.** **Dónde vive esto hoy.** `TIR`, `TIR.NO.PER` (flujos con fechas) y `TASA` en las hojas de cálculo, y `numpy_financial.irr` y `scipy.optimize.newton` en Python, buscan la tasa con un método iterativo que parte de una estimación inicial, el punto de partida de Newton. Los simuladores de crédito muestran la tasa efectiva con comisiones, y los reguladores obligan a informar un costo total del crédito que sale de la misma tasa interna. Los sistemas de activos fijos calculan cada mes la depreciación de cada equipo.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Un equipo de 12 000 dólares con valor residual de 2 000 y vida de 4 años. Calcula el cargo del año 1 por línea recta, por suma de dígitos y por saldo decreciente.

**Pista.** Suma de dígitos: $T=1+2+3+4=10$. Saldo decreciente: $r=1-(2\,000/12\,000)^{1/4}$.

**Solución.** Línea recta: $10\,000/4=2\,500$. Suma de dígitos: $10\,000\cdot4/10=4\,000$. Saldo decreciente: $r=1-(1/6)^{1/4}=36{,}11\,\%$ y el cargo es $12\,000\cdot0{,}3611=4\,332{,}68$.

**Ejercicio 14.2** ★☆☆. Una cuenta tiene 3 000 dólares durante 7 días, 800 durante 15 días y 4 500 durante 8 días, a una tasa del 24 % anual (año de 360). Calcula los numerales, el divisor fijo y el interés.

**Pista.** Numerales $S_jd_j$; divisor fijo $360/0{,}24$.

**Solución.** Numerales: 21 000; 12 000 y 36 000, que suman 69 000. Divisor fijo: $360/0{,}24=1\,500$. Interés: $69\,000/1\,500=46{,}00$ dólares.

**Ejercicio 14.3** ★☆☆. Un capital de 5 000 dólares se renueva tres años a las tasas de 5 %, 6 % y 7 %. Calcula el monto final y la tasa constante equivalente. Compárala con el promedio de las tres tasas.

**Pista.** Multiplica los tres factores; la tasa equivalente es la raíz cúbica de su producto menos 1.

**Solución.** $5\,000\cdot1{,}05\cdot1{,}06\cdot1{,}07=5\,954{,}55$ dólares. La tasa equivalente es $(1{,}05\cdot1{,}06\cdot1{,}07)^{1/3}-1=5{,}9969\,\%$, apenas menor que el promedio, 6 %: con 6 % constante acumularía $5\,955{,}08$.

**Ejercicio 14.4** ★★☆. Demuestra la fórmula del valor en libros de la suma de dígitos y aplícala al equipo de Emilia para obtener el valor al final del año 3.

**Pista.** Es la proposición [Proposición 14.3](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-metodos) (a): suma $\sum_{j\le k}(n-j+1)$.

**Solución.** Con $V=25\,000$, $S=5\,000$, $n=5$ y $k=3$: $B_3=25\,000-20\,000\cdot\dfrac{3\cdot(10-3+1)}{5\cdot6}=25\,000-20\,000\cdot0{,}8=9\,000$ dólares, por debajo de los 13 000 que daría la línea recta en el mismo año.

**Ejercicio 14.5** ★★☆. Emilia usa el método del fondo de amortización al 6 %. Demuestra que el cargo anual es $D(1+i)^{k-1}$ y calcula el del año 5.

**Pista.** El fondo del año $k$ es $D\,s_{\overline k|}$, y $s_{\overline k|}-s_{\overline{k-1}|}$ se calcula con la suma geométrica.

**Solución.** Es el [Proposición 14.3](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-metodos) (c): $s_{\overline k|}-s_{\overline{k-1}|}=(1+i)^{k-1}$. Con $D=3\,547{,}93$ el cargo del año 5 es $3\,547{,}93\cdot1{,}06^4=4\,479{,}18$ dólares, y los cinco cargos suman $3\,547{,}93\cdot5{,}637093=20\,000$.

**Ejercicio 14.6** ★★☆. Halla las tasas internas del flujo $-1\,000$, $+600$, $+600$.

**Pista.** Resuelve $600v^2+600v-1\,000=0$ y recuerda que $i=1/v-1$.

**Solución.** $v=\dfrac{-600+\sqrt{600^2+4\cdot600\cdot1\,000}}{1\,200}=\dfrac{-600+1\,661{,}3}{1\,200}=0{,}88442$ (la otra raíz es negativa). Una sola tasa positiva, $i^*=1/0{,}88442-1=13{,}07\,\%$, como dice el [Corolario 14.14](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-convencional) para un flujo con un solo cambio de signo.

**Ejercicio 14.7** ★★☆. Después de 60 cuotas, a Emilia le suben la tasa de su hipoteca del 9 % al 11 % nominal mensual. Con saldo de 106 448,46 y 180 cuotas por pagar, calcula la cuota nueva y el aumento.

**Pista.** Cuota de una deuda de $S$ a $n$ períodos con tasa $j=0{,}11/12$: $S\,j/(1-(1+j)^{-n})$.

**Solución.** $c=106\,448{,}46\cdot0{,}0091667/(1-1{,}0091667^{-180})=1\,209{,}89$ dólares. La cuota anterior era 1 079,67, así que sube 130,22 dólares por mes, un 12,1 %.

**Ejercicio 14.8** ★★★. Demuestra con Descartes que el flujo $+1\,000$, $-1\,500$, $+1\,000$ no puede tener más de dos tasas internas, y demuestra directamente que no tiene ninguna. Después halla cuántas tasas positivas tiene el flujo $-1\,000$, $+600$, $-200$, $+900$, $+900$ y cuál es.

**Pista.** Para la primera parte, el discriminante de $1\,000-1\,500v+1\,000v^2$. Para la segunda, mira las sumas acumuladas y usa el [Teorema 14.15](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html#mf14-norstrom).

**Solución.** El flujo tiene dos cambios de signo, así que $Z\le2$. Pero $1\,000v^2-1\,500v+1\,000$ tiene discriminante $1\,500^2-4\cdot1\,000^2=-1\,750\,000<0$, así que no tiene raíces reales: ninguna tasa interna (la paridad de Descartes se cumple con $Z=0$). Para el segundo flujo, las sumas acumuladas son $-1\,000,-400,-600,300,1\,200$: un cambio, y $\Sigma_4\ne0$; Norstrøm garantiza una sola tasa positiva, que numéricamente es 33,44 %.

**Ejercicio 14.9** ★★★. Sea $F_0<0$ y $F_k\ge0$ para $k\ge1$ con algún $F_k>0$. Demuestra que $\operatorname{VAN}$ es estrictamente decreciente y convexa en $i>-1$, y que, si $i_0$ está a la izquierda de la raíz $i^*$, la sucesión de Newton $i_k$ es creciente y converge a $i^*$.

**Pista.** $\operatorname{VAN}'<0$ y $\operatorname{VAN}''>0$ término a término. La tangente de una función convexa queda por debajo de la curva.

**Solución.** $\operatorname{VAN}'(i)=-\sum_{k\ge1}kF_k(1+i)^{-k-1}<0$ y $\operatorname{VAN}''(i)=\sum_{k\ge1}k(k+1)F_k(1+i)^{-k-2}>0$: decreciente y convexa, y hay una única raíz $i^*$. Si $i_0<i^*$, entonces $\operatorname{VAN}(i_0)>0$ y $i_1=i_0-\operatorname{VAN}(i_0)/\operatorname{VAN}'(i_0)>i_0$. Como la tangente en $i_0$ queda por debajo de la curva, en $i_1$ vale $0\le\operatorname{VAN}(i_1)$, y como $\operatorname{VAN}$ decrece, $i_1\le i^*$. Repitiendo el argumento, $(i_k)$ es creciente y acotada por $i^*$; converge a un límite $\ell$ con $\ell=\ell-\operatorname{VAN}(\ell)/\operatorname{VAN}'(\ell)$, o sea $\operatorname{VAN}(\ell)=0$, y por la unicidad $\ell=i^*$. Desde la derecha, un solo paso cae a la izquierda de $i^*$ (por el mismo argumento de la tangente) y sigue lo anterior.

## Con la IA

### Prompt para la IA: Elige el método de depreciación

```
Voy a describirte un activo (costo, valor residual, vida útil y cómo rinde). Propón el método de depreciación que mejor refleja ese patrón entre los cuatro del capítulo, calcula el cuadro de cargos y valores en libros y verifica que los cargos suman el costo menos el residual.
```

### Prompt para la IA: Revisa mi cálculo del costo efectivo

```
Te voy a pasar un crédito: monto, tasa, plazo, comisión, gastos y seguros, con mi resultado. Plantea la ecuación del costo efectivo con el flujo que recibe el cliente, comprueba mi cálculo y dime si la tasa mensual y la anual cumplen $(1+t)^{12}-1$.
```

## La idea clave

La depreciación reparte el desgaste de un activo con una regla que cambia el calendario, no el total. Con tasas por tramos, los factores se multiplican y la tasa equivalente es su media geométrica; con saldos diarios, los intereses se suman por numerales. Despejar la tasa de un flujo es hallar una raíz positiva del polinomio $\sum F_kv^k$: Descartes acota cuántas puede haber por los cambios de signo, y Norstrøm da unicidad cuando las sumas acumuladas cambian de signo una sola vez. Bisección y Newton la hallan, y la tasa de costo efectivo de un crédito con comisiones es la raíz del flujo que de verdad recibe el cliente. **Despejar la tasa es resolver una ecuación polinómica, y no siempre tiene una sola solución.**

## Pruébate

### Pruébate

- **¿Qué cambia entre los métodos de depreciación?**
  Respuesta: El cargo de cada año; el total, $V-S$, no cambia.
- **¿Por qué el saldo decreciente queda por debajo de la línea recta?**
  Respuesta: Porque $V(1-r)^k$ es convexa y la recta es su cuerda.
- **¿Por qué la media de las tasas sobrestima el monto con tasas que cambian?**
  Respuesta: Porque la media geométrica de los factores es menor o igual que la aritmética (Jensen con el logaritmo).
- **¿Qué son los numerales y el divisor fijo?**
  Respuesta: Numerales: saldo por días. Divisor fijo: $360/i$; el interés es la suma de numerales entre el divisor.
- **¿Por qué las tasas internas son raíces de un polinomio?**
  Respuesta: Porque con $v=1/(1+i)$ el VAN es el polinomio $\sum F_kv^k$.
- **¿Qué dice la regla de Descartes y qué agrega Norstrøm?**
  Respuesta: Que las raíces positivas son a lo sumo los cambios de signo, con su paridad; y que con un solo cambio en las sumas acumuladas hay una única tasa positiva.
- **¿Por qué el costo efectivo supera a la tasa del contrato?**
  Respuesta: Porque el cliente recibe menos de lo que financia y el valor actual de las cuotas decrece con la tasa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la tasa interna de retorno modificada y qué problema de la TIR clásica pretende resolver?
   Pista: busca «modified internal rate of return MIRR reinvestment rate assumption».
2. ¿Qué métodos de depreciación aceptan las normas internacionales de información financiera y cuál es el principio para elegirlos?
   Pista: busca «IAS 16 depreciation methods straight-line diminishing balance units of production».
3. ¿Qué es el método de Brent y por qué se prefiere a la bisección y a Newton en las bibliotecas?
   Pista: busca «Brent method root finding scipy brentq».
4. ¿Por qué el mismo crédito puede dar un costo efectivo distinto según el país: qué cargos (impuestos, seguros opcionales, comisiones por mora) quedan fuera y qué año base se usa?
   Pista: busca «APR vs effective interest rate European consumer credit directive fees excluded».
5. ¿Cómo se calcula la TIR cuando los flujos no son periódicos (`XIRR`, `TIR.NO.PER`)?
   Pista: busca «XIRR actual/365 day count convention formula».

## Para saber más

### Para saber más

- [Depreciation](https://en.wikipedia.org/wiki/Depreciation) · los métodos de depreciación y su uso contable, en inglés
- [Internal rate of return](https://en.wikipedia.org/wiki/Internal_rate_of_return) · la TIR, sus múltiples soluciones y sus críticas, en inglés
- [Descartes' rule of signs](https://en.wikipedia.org/wiki/Descartes%27_rule_of_signs) · el enunciado y la historia de la regla, en inglés
- [Newton's method](https://en.wikipedia.org/wiki/Newton%27s_method) · el método, su convergencia y sus fallos, en inglés
- [Annual percentage rate](https://en.wikipedia.org/wiki/Annual_percentage_rate) · la tasa de costo efectivo de un crédito, en inglés
- [scipy.optimize.newton](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.newton.html) · Newton-Raphson y secante en SciPy, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/index.html) · irr, npv y rate en numpy-financial, en inglés
