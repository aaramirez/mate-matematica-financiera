---
titulo: "Rentas fraccionadas y rentas continuas"
curso: "Matemática financiera"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
