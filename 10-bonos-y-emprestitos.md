---
titulo: "Empréstitos y bonos: precio, rendimiento y fórmula de Makeham"
curso: "Matemática financiera"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
