---
titulo: "Rentas variables y el cálculo de diferencias finitas"
curso: "Matemática financiera"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
