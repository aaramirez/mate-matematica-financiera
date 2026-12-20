---
titulo: "Títulos de capitalización: primas, reservas y rescate"
curso: "Matemática financiera"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/13-titulos-de-capitalizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
