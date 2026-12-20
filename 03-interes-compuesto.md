---
titulo: "Interés compuesto: tasas efectivas y nominales"
curso: "Matemática financiera"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
