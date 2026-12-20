---
titulo: "Sistemas de amortización"
curso: "Matemática financiera"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
