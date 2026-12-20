---
titulo: "Descuento compuesto y equivalencia de capitales a interés compuesto"
curso: "Matemática financiera"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
