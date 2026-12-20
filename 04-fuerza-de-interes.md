---
titulo: "Interés continuo y la fuerza de interés"
curso: "Matemática financiera"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
