---
titulo: "Empréstitos seriados y con sorteo: cuadros de amortización y vida de un bono"
curso: "Matemática financiera"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/11-emprestitos-por-sorteo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
