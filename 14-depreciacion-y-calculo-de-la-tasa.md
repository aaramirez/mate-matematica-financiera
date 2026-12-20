---
titulo: "Depreciación, intereses variables y el cálculo de la tasa"
curso: "Matemática financiera"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
