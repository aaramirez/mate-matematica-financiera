---
titulo: "Rentas ciertas constantes"
curso: "Matemática financiera"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Rentas ciertas constantes

*Un plan de ahorro de 3 600 dólares al año durante diez años, una cuota de préstamo, el alquiler de un local, una pensión: todas son **rentas**, sucesiones de pagos iguales en fechas regulares. ¿Cuánto vale hoy el plan de Emilia? ¿Cuánto habrá acumulado al final? ¿Y si deposita al comienzo de cada año, o si empieza a ahorrar dentro de cinco, o si el pago no termina nunca? Cada pregunta es una serie geométrica de valores actuales, y su suma es una fórmula cerrada: $a_{\overline{n}|}=(1-v^n)/i$, $s_{\overline{n}|}=((1+i)^n-1)/i$, $\ddot a_{\overline{n}|}=(1+i)\,a_{\overline{n}|}$, $_{k|}a_{\overline{n}|}=v^ka_{\overline{n}|}$ y $a_{\overline{\infty}|}=1/i$. Este capítulo las demuestra todas, las clasifica y enseña a leerlas en una línea de tiempo: valorar una renta es elegir la fecha.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta ahora el curso trabajó con un pago a la vez: un capital que se acumula, una deuda que se descuenta. Casi ningún producto financiero real es así. Un préstamo se paga en cuotas, un plan de ahorro se alimenta con depósitos regulares, un arrendamiento paga una mensualidad. Este capítulo valora esas sucesiones de pagos cuando los pagos son **iguales** y **seguros** (de ahí «ciertas»), y la tasa no cambia. Los capítulos siguientes relajan una condición a la vez: el [cap. 7](https://aaramirez.github.io/mate-matematica-financiera/07-rentas-fraccionadas-y-continuas.html) los pagos que no coinciden con el período de la tasa, el [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html) los pagos que crecen y el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) el uso de las rentas en un préstamo.

**Observación 6.1** (Las finanzas de Emilia). **Emilia Tobar** (34 años, diseñadora independiente, clienta de Banco Ejemplo) abre un plan de ahorro para los estudios de su hija Lara, de 8 años en 2027: **3 600 dólares al año durante 10 años**, a la tasa de referencia del curso, 6 % efectivo anual. Las preguntas del capítulo son las suyas: cuánto vale el plan hoy y cuánto acumula, qué cambia si deposita al comienzo de cada año, qué valdría un plan que empieza dentro de cinco años, y qué capital produciría 3 600 dólares al año para siempre. Todo en dólares.

## Definición y clasificación de las rentas

> **Imagínalo así.** Piensa en una escalera de pagos iguales. Cada peldaño es un pago de la misma altura, uno por período, y todos están a distinta distancia de la fecha en que quieres medir. Valorar la renta es llevar cada peldaño a esa fecha y sumar: los peldaños lejanos pesan menos si miras hacia atrás (se descuentan) y más si miras hacia adelante (se acumulan). La fecha que elijas decide el nombre: $a$, $s$, $\ddot a$, $\ddot s$.

**Definición 6.2** (renta cierta). Una **renta cierta** (*annuity certain*) es una sucesión de pagos en fechas determinadas de antemano. Cada pago es un **término** (*payment*); el tiempo entre dos pagos consecutivos es el **período de renta** (*payment period*); el tiempo desde el comienzo del primer período hasta el final del último es el **plazo** (*term*). Es **constante** si todos los términos son iguales. En este capítulo el período de la renta coincide con el de la tasa efectiva $i$, que es fija, y se toma por unidad de tiempo el año.

Las rentas se clasifican por tres preguntas independientes.

- **¿Cuándo se paga cada término?** Si al final de cada período, la renta es **vencida** u ordinaria (*annuity-immediate*, *ordinary annuity*); si al comienzo, **anticipada** (*annuity-due*).
- **¿Cuándo empieza?** Si el primer período arranca hoy, es **inmediata**; si hay $k$ períodos de espera antes, es **diferida** (*deferred*).
- **¿Cuánto dura?** Si el número de términos $n$ es finito, es **temporal**; si no termina, **perpetua** (*perpetuity*).

Las tres respuestas se combinan, y eso da ocho tipos. El árbol de la figura los ordena; el resto del capítulo los valora uno a uno.

*Diagrama: **Cómo se clasifica una renta cierta constante.** Tres preguntas, dos respuestas cada una: vencida o anticipada, inmediata o diferida, temporal o perpetua. Las ocho combinaciones tienen valor actual y valor final (salvo las perpetuas, que no tienen valor final). Las rentas variables y las fraccionadas se estudian en los capítulos 8 y 7.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-1))

El plan de Emilia es una renta temporal, inmediata y, según cuándo deposite, vencida o anticipada. Para valorar cualquiera de ellas hace falta una **fecha de valoración** (*valuation date*) y la tasa. Las dos fechas naturales son un período antes del primer pago, donde se obtiene el **valor actual** (*present value*), y la del último pago, donde se obtiene el **valor final** o **monto** (*accumulated value*).

## Valor actual y final de la renta vencida: aₙ y sₙ (la suma geométrica está en Sucesiones y series)

Con pagos de 1 al final de cada uno de $n$ períodos, el valor actual es la suma de los valores actuales de cada pago, y el valor final es la suma de lo que cada pago acumula hasta el último.

**Definición 6.3** (aₙ y sₙ). Con $v=(1+i)^{-1}$, el **valor actual de la renta unitaria vencida** (*present value of an annuity-immediate*) y su **valor final** (*accumulated value*) son

$$
a_{\overline{n}|}=v+v^2+\cdots+v^n,\qquad s_{\overline{n}|}=(1+i)^{n-1}+(1+i)^{n-2}+\cdots+(1+i)+1.\tag{6.1}
$$

Para una renta de término $R$, el valor actual es $R\,a_{\overline{n}|}$ y el valor final es $R\,s_{\overline{n}|}$. Se lee «a ángulo $n$» y «s ángulo $n$». Con la tasa explícita, $a_{\overline{10}|0{,}06}$.

Cada término de $a_{\overline n|}$ es lo que vale hoy un pago del final del año $k$; cada término de $s_{\overline n|}$ es lo que un pago del año $k$ vale en el año $n$, $(1+i)^{n-k}$. Las dos sumas son geométricas, y su fórmula cerrada es la que hace útiles a los símbolos.

**Teorema 6.4** (fórmulas cerradas de aₙ y sₙ). Para $i>0$,

$$
a_{\overline{n}|}=\frac{1-v^{n}}{i},\qquad s_{\overline{n}|}=\frac{(1+i)^{n}-1}{i},\qquad s_{\overline{n}|}=(1+i)^{n}\,a_{\overline{n}|}.\tag{6.2}
$$

La idea: multiplicar la suma por $1+i$ desplaza cada término un lugar; al restar, casi todo se cancela. Es la suma de una **serie geométrica** (*geometric series*) finita, que el curso de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html) demuestra con la misma técnica; se repite aquí para tenerla a mano.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas).** Sea $A=a_{\overline n|}=v+v^2+\cdots+v^n$. Como $(1+i)v=1$, multiplicar por $1+i$ da

$$
(1+i)A=1+v+v^2+\cdots+v^{n-1}.
$$

Restar $A$ de $(1+i)A$ cancela los términos de $v$ a $v^{n-1}$ y deja $iA=1-v^{n}$, de donde $A=(1-v^n)/i$.

Para $s_{\overline n|}$, cada término es $(1+i)^{n}$ por el término de $a_{\overline n|}$ del mismo año: $(1+i)^{n}v^{k}=(1+i)^{n-k}$, y la suma de $k=1$ a $n$ de $(1+i)^{n-k}$ es $s_{\overline n|}$. Así $s_{\overline n|}=(1+i)^{n}a_{\overline n|}=\dfrac{(1+i)^{n}-1}{i}$, porque $(1+i)^{n}(1-v^{n})=(1+i)^{n}-1$. $\blacksquare$

∎

*Diagrama: **La demostración en una imagen.** Con $n=5$: arriba, $a_{\overline5|}=v+v^2+v^3+v^4+v^5$; abajo, $(1+i)\,a_{\overline5|}=1+v+v^2+v^3+v^4$, con cada término desplazado. Las líneas punteadas unen los términos que se cancelan al restar. Sobran $1$ abajo y $v^5$ arriba: $i\,a_{\overline5|}=1-v^5$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-4))

**Ejemplo 6.5** (el plan de ahorro de Emilia). Con $i=0{,}06$ y $n=10$: $v^{10}=0{,}558395$, $a_{\overline{10}|}=(1-0{,}558395)/0{,}06=7{,}360087$ y $s_{\overline{10}|}=1{,}790848\cdot7{,}360087=13{,}180795$. Con depósitos de 3 600 dólares al final de cada año:

$$
\text{valor actual: }3600\cdot7{,}360087=26\,496{,}31,\qquad\text{valor final: }3600\cdot13{,}180795=47\,450{,}86.
$$

Emilia deposita 36 000 en total; los intereses suman $11\,450{,}86$. Si un banco le prestara hoy 26 496,31 dólares al 6 %, se daría por pagado con esos diez depósitos: ese es el sentido de «valor actual».

*Diagrama: **El plan de Emilia en la línea de tiempo.** Diez pagos de 3 600 dólares en los años 1 a 10. Valorado en el año 0 (una vez antes del primer pago) vale $3600\,a_{\overline{10}|}=26\,496{,}31$; valorado en el año 10 (en el último pago) vale $3600\,s_{\overline{10}|}=47\,450{,}86$, que es $1{,}06^{10}$ veces más.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-2))

*Diagrama: **La renta como suma geométrica.** A la izquierda, las barras de $v^k$ para $k=1,\dots,10$ al $6\,\%$, de $0{,}943$ a $0{,}558$; cada una es lo que vale hoy un dólar del año $k$. A la derecha, las mismas barras apiladas forman una torre de altura $7{,}360087=a_{\overline{10}|}$, igual a $(1-v^{10})/i$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-3))

Una relación entre $a$ y $s$ explica por qué un préstamo con cuota constante y un fondo de ahorro para pagarlo cuestan lo mismo.

**Proposición 6.6** (1/aₙ = 1/sₙ + i). Para todo $n\ge1$, $\dfrac1{a_{\overline n|}}=\dfrac1{s_{\overline n|}}+i$.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-recip).** Por el [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas), $\dfrac1{a_{\overline n|}}=\dfrac{i}{1-v^n}$ y $\dfrac1{s_{\overline n|}}=\dfrac{i}{(1+i)^n-1}=\dfrac{i\,v^{n}}{1-v^{n}}$ (se multiplica numerador y denominador por $v^n$). Restando, $\dfrac1{a_{\overline n|}}-\dfrac1{s_{\overline n|}}=\dfrac{i(1-v^n)}{1-v^n}=i$. $\blacksquare$

∎

Con los números de Emilia, $1/7{,}360087=0{,}135868$ y $1/13{,}180795=0{,}075868$, que difieren en $0{,}06$. La lectura económica es clara: la cuota $R$ que amortiza una deuda de $1$ en $n$ años ($1/a_{\overline n|}$) es la cuota $1/s_{\overline n|}$ de un fondo que reúne $1$ en $n$ años, más el interés $i$ sobre lo adeudado. El [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) usa esto en el fondo de amortización.

> **Laboratorio interactivo: La renta como suma geométrica: mira los términos vᵏ apilarse uno a uno y la fórmula cerrada de aₙ aparecer al lado**
>
> Los términos $v^k$ como barras decrecientes y, a la derecha, apilados en una torre. Agrega o quita términos con los botones (o pulsa «Reproducir» para verlos sumarse), mueve $n$ y la tasa $i$. La torre crece hasta una altura que coincide con la fórmula cerrada $(1-v^n)/i$ y se acerca a $1/i$. La lectura da la suma término a término, la fórmula cerrada y su diferencia (ceros de redondeo); con $n=10$ e $i=6\,\%$ sale $7{,}360087$. También muestra el truco de la demostración: $1-i\,a_{\overline n|}=v^n$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-3

Dos preguntas inversas aparecen siempre: dada la renta, ¿cuánto vale cada pago?, y dado el pago, ¿cuántos pagos hacen falta? La primera es una división.

**Ejemplo 6.7** (la cuota de una renta de valor actual 30 000). Un crédito de 30 000 dólares al 6 % efectivo, pagadero en 10 cuotas anuales vencidas iguales, tiene cuota $R=30\,000/a_{\overline{10}|}=30\,000/7{,}360087=4\,076{,}04$ dólares. En total se pagan $40\,760{,}40$, y los intereses son $10\,760{,}40$.

La segunda es un logaritmo. De $R\,a_{\overline n|}=A$ se despeja $v^{n}=1-iA/R$ y, tomando logaritmos,

$$
n=\frac{-\ln\bigl(1-iA/R\bigr)}{\ln(1+i)}.\tag{6.3}
$$

Solo existe si $iA<R$: la cuota debe cubrir al menos el interés del primer año. Si Emilia quisiera pagar los 30 000 con cuotas de 3 600, $iA/R=0{,}5$, y $n=-\ln0{,}5/\ln1{,}06=11{,}8957$ años: 11 cuotas de 3 600 y un último pago menor, de $3\,234{,}11$ en el año 12, que completa la deuda. En cambio, la tasa $i$ no se puede despejar con fórmula cerrada; el [cap. 14](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html) la calcula por métodos numéricos.

> **Laboratorio interactivo: Calculadora con pasos: fija el valor actual, la tasa y el plazo y mira cómo se despeja la cuota**
>
> Elige la incógnita: la cuota $R$ (dados $A$, $i$ y $n$) o el plazo $n$ (dados $A$, $i$ y $R$), y si los pagos son vencidos o anticipados. La lectura escribe cada paso: $v$, $v^n$, $1-v^n$, $a_{\overline n|}$ y la división final, y comprueba que $R\,a_{\overline n|}=A$. Con los valores iniciales, $30\,000$ al $6\,\%$ en 10 años, sale $a_{\overline{10}|}=7{,}360087$ y $R=4\,076{,}04$. Cambia la incógnita al plazo con $R=3\,600$: sale $11{,}8957$ años. Baja $R$ hasta $1\,800$: ya no alcanza ni para los intereses y la página lo avisa.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-4

### Práctica (en la terminal): Compara numpy_financial con la fórmula cerrada

Vas a programar $a_{\overline n|}$ y $s_{\overline n|}$ a mano, compararlos con `numpy_financial.pv` y `fv`, y ver cómo $a_{\overline n|}$ se acerca a $1/i$. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `rentas_ciertas.py` dentro de `matematica-financiera`. Ojo con los signos: `numpy_financial` usa la convención de signos del flujo de caja, en la que lo que se **paga** es negativo; por eso `pmt` es `-R` y el valor actual sale positivo.

```
"""Valor actual y final de una renta cierta: fórmulas cerradas frente a numpy_financial.

Uso: python rentas_ciertas.py
"""
import numpy as np
import numpy_financial as npf
import matplotlib.pyplot as plt

i, n, R = 0.06, 10, 3600.0          # el plan de ahorro de Emilia
v = 1 / (1 + i)
d = i * v

def a_vencida(n, i):
    """a_n = (1 - v^n) / i, programada a mano."""
    return (1 - (1 + i) ** -n) / i

def s_vencida(n, i):
    """s_n = ((1 + i)^n - 1) / i."""
    return ((1 + i) ** n - 1) / i

a, s = a_vencida(n, i), s_vencida(n, i)
a_dd = a * (1 + i)           # a con dos puntos: la renta anticipada
s_dd = s * (1 + i)

print(f"a_10 = {a:.6f}   s_10 = {s:.6f}   a_10 anticipada = {a_dd:.6f}")
print(f"a mano:  valor actual R*a = {R * a:.2f}   valor final R*s = {R * s:.2f}")

# numpy_financial usa la convención de signos de flujo de caja: lo que se paga es negativo.
# Con pmt = -3600 (Emilia paga), pv y fv salen positivos: lo que vale el plan.
print("pv  vencida   :", round(float(npf.pv(i, n, -R)), 2))
print("fv  vencida   :", round(float(npf.fv(i, n, -R, 0)), 2))
print("pv  anticipada:", round(float(npf.pv(i, n, -R, 0, when="begin")), 2))
print("fv  anticipada:", round(float(npf.fv(i, n, -R, 0, when="begin")), 2))

# Con un pmt positivo (se recibe) el valor actual sale negativo: es lo que habría que pagar hoy
print("pv con pmt = +3600:", round(float(npf.pv(i, n, R)), 2))

# Despejar la cuota y el plazo
print("cuota de una renta de valor actual 30 000:", round(float(-npf.pmt(i, n, 30000)), 2), "=", round(30000 / a, 2))
print("plazo con cuota 3 600 y valor actual 30 000:", round(float(npf.nper(i, -R, 30000)), 4), "años")

# Perpetuidad: a_n se acerca a 1/i
for m in (10, 20, 40, 80, 200):
    print(f"n = {m:3d}   a_n = {a_vencida(m, i):.6f}   1/i = {1 / i:.6f}")

# Figura: a_n frente a n con la asíntota 1/i
ns = np.arange(0, 121)
plt.figure(figsize=(7, 4.2))
plt.plot(ns, a_vencida(ns, i), label="a_n (vencida)")
plt.plot(ns, a_vencida(ns, i) * (1 + i), "--", label="a_n anticipada")
plt.axhline(1 / i, color="tab:red", linestyle=":", label="1/i = 16,67")
plt.xlabel("n (pagos)")
plt.ylabel("valor actual de la renta unitaria")
plt.legend()
plt.tight_layout()
plt.savefig("rentas_ciertas.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python rentas_ciertas.py
```

3. Mira la terminal y la figura `rentas_ciertas.png`.

**Qué observar:** la fórmula a mano da $a_{10}=7{,}360087$, $s_{10}=13{,}180795$ y $3600\,a_{10}=26\,496{,}31$, y `npf.pv` da exactamente $26\,496{,}31$, y `npf.fv`, $47\,450{,}86$: con `pmt=-3600` los dos salen positivos, porque en la convención de signos Emilia **paga** y lo que valen sus depósitos es una entrada. Con `pmt=+3600` el valor actual sale $-26\,496{,}31$: el signo siempre es el opuesto al del pago. Con `when="begin"` salen $28\,086{,}09$ y $50\,297{,}91$, los valores de la renta anticipada de la próxima sección. `pmt` devuelve la cuota $4\,076{,}04$ y `nper`, $11{,}8957$ años, igual que la fórmula [(6.3)](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#eq:mf06-n). En la tabla final, $a_n$ pasa de $7{,}3601$ ($n=10$) a $16{,}5091$ ($n=80$) y se pega a $1/i=16{,}6667$; la figura muestra la curva aplanándose.

## La renta anticipada: äₙ = (1 + i) aₙ

Si Emilia deposita al **comienzo** de cada año en vez de al final, cada depósito gana un año más de intereses. La renta anticipada es la vencida con todos los pagos adelantados un período.

**Definición 6.8** (renta anticipada). El **valor actual de la renta unitaria anticipada** (*present value of an annuity-due*) $\ddot a_{\overline n|}$ es la suma de los valores actuales de $n$ pagos de 1 hechos en las fechas $0,1,\dots,n-1$, y el **valor final** $\ddot s_{\overline n|}$ es lo que acumulan los mismos pagos en la fecha $n$ (un período después del último):

$$
\ddot a_{\overline n|}=1+v+\cdots+v^{n-1},\qquad \ddot s_{\overline n|}=(1+i)^{n}+(1+i)^{n-1}+\cdots+(1+i).\tag{6.4}
$$

**Teorema 6.9** (la renta anticipada). Para $i>0$,

$$
\ddot a_{\overline n|}=(1+i)\,a_{\overline n|}=\frac{1-v^{n}}{d},\qquad \ddot s_{\overline n|}=(1+i)\,s_{\overline n|}=\frac{(1+i)^{n}-1}{d},\qquad \ddot a_{\overline n|}=1+a_{\overline{n-1}|}.\tag{6.5}
$$

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-ant).** Cada término de $\ddot a_{\overline n|}$ es el de $a_{\overline n|}$ del mismo lugar multiplicado por $(1+i)$: $1=(1+i)v$, $v=(1+i)v^2$, …, $v^{n-1}=(1+i)v^{n}$. Sumando, $\ddot a_{\overline n|}=(1+i)a_{\overline n|}$, y con el [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas), $(1+i)\dfrac{1-v^n}{i}=\dfrac{1-v^n}{iv}=\dfrac{1-v^n}{d}$, porque $d=iv$ ([cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html)). Igual, $(1+i)^{n-k+1}=(1+i)\,(1+i)^{n-k}$ da $\ddot s_{\overline n|}=(1+i)s_{\overline n|}$. Por último, el primer término de $\ddot a_{\overline n|}$ es $1$ y los $n-1$ restantes, $v+\cdots+v^{n-1}$, son $a_{\overline{n-1}|}$. $\blacksquare$

∎

Estas expresiones tienen la misma forma que las vencidas con $d$ en lugar de $i$ en el denominador: la renta anticipada es la que usa la **tasa de descuento** (*discount rate*), porque cada pago se hace **antes** de que se genere el interés que lo compensa.

**Ejemplo 6.10** (depositar al comienzo del año). Con depósitos de 3 600 dólares al comienzo de cada uno de los 10 años: $\ddot a_{\overline{10}|}=1{,}06\cdot7{,}360087=7{,}801692$ y $\ddot s_{\overline{10}|}=1{,}06\cdot13{,}180795=13{,}971643$. El valor actual es $3600\cdot7{,}801692=28\,086{,}09$ y el valor final, $3600\cdot13{,}971643=50\,297{,}91$. Contra los $47\,450{,}86$ del plan vencido, Emilia gana $2\,847{,}05$ dólares más con los mismos 36 000 de depósitos, solo por depositar un año antes. Para reunir los mismos $47\,450{,}86$ le bastaría depositar $47\,450{,}86/13{,}971643=3\,396{,}23$ al comienzo de cada año.

*Diagrama: **Vencida y anticipada, una al lado de otra.** Dos líneas de tiempo con diez pagos: años 1 a 10 (vencida) y años 0 a 9 (anticipada). Cada pago se adelanta un año, y vale $(1+i)$ veces más en cualquier fecha posterior. Abajo, los valores por unidad: $a=7{,}360087$, $s=13{,}180795$, $\ddot a=7{,}801692$ y $\ddot s=13{,}971643$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-5))

## Rentas diferidas

Emilia podría no empezar a depositar hoy. O el banco podría ofrecerle un plan que empieza a pagarle dentro de unos años. En una renta **diferida** (*deferred annuity*) los $n$ pagos empiezan después de $k$ períodos de espera.

**Definición 6.11** (renta diferida). La **renta diferida** $k$ períodos, de $n$ pagos de 1 al final de los períodos $k+1,k+2,\dots,k+n$, tiene valor actual

$$
{}_{k|}a_{\overline n|}=v^{k+1}+v^{k+2}+\cdots+v^{k+n}.
$$

Se lee «a diferida $k$ de ángulo $n$».

**Teorema 6.12** (valor actual de la renta diferida). ${}_{k|}a_{\overline n|}=v^{k}\,a_{\overline n|}=a_{\overline{k+n}|}-a_{\overline k|}$. Con pagos anticipados, ${}_{k|}\ddot a_{\overline n|}=v^k\ddot a_{\overline n|}=\ddot a_{\overline{k+n}|}-\ddot a_{\overline k|}$.

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-dif).** Sacando $v^k$ de factor común, $v^{k+1}+\cdots+v^{k+n}=v^{k}(v+\cdots+v^{n})=v^k a_{\overline n|}$. Por otro lado, $a_{\overline{k+n}|}=v+\cdots+v^k+v^{k+1}+\cdots+v^{k+n}=a_{\overline k|}+{}_{k|}a_{\overline n|}$, de donde la segunda igualdad. La demostración con $\ddot a$ es la misma, con $1,v,\dots$ en lugar de $v,v^2,\dots$ $\blacksquare$

∎

Se lee de dos maneras: valorar la renta **al llegar** a la fecha $k$, donde es una renta inmediata normal de valor $a_{\overline n|}$, y descontar ese valor $k$ años; o imaginar los $k+n$ pagos y restar los $k$ que no se pagan.

**Ejemplo 6.13** (un plan que empieza dentro de cinco años). Banco Ejemplo ofrece a Emilia un plan que paga 3 600 dólares al año durante 10 años, con el primer pago dentro de 6 años (diferido 5). Su valor actual es ${}_{5|}a_{\overline{10}|}=v^5a_{\overline{10}|}=0{,}747258\cdot7{,}360087=5{,}499885$. Con pagos de 3 600, vale $3600\cdot5{,}499885=19\,799{,}59$ dólares hoy, frente a $26\,496{,}31$ si empezara ya: cinco años de espera le quitan una cuarta parte. También se obtiene como $a_{\overline{15}|}-a_{\overline5|}=9{,}712249-4{,}212364=5{,}499885$.

*Diagrama: **La renta diferida.** Diez pagos que Banco Ejemplo hace a Emilia (flechas hacia arriba) en los años 6 a 15, con cinco años de espera. Abajo, la misma cantidad leída como diferencia: $a_{\overline{15}|}=9{,}712249$ menos $a_{\overline5|}=4{,}212364$ deja ${}_{5|}a_{\overline{10}|}=5{,}499885$, que es $v^5a_{\overline{10}|}$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-7))

## Perpetuidades

¿Cuánto vale una renta que no termina nunca? La suma infinita converge, porque cada pago futuro vale cada vez menos.

**Definición 6.14** (perpetuidad). Una **perpetuidad** (*perpetuity*) es una renta con infinitos pagos de 1. Su valor actual, si la renta es vencida, es $a_{\overline\infty|}=\sum_{k=1}^{\infty}v^{k}$; si es anticipada, $\ddot a_{\overline\infty|}=\sum_{k=0}^{\infty}v^{k}$.

**Teorema 6.15** (valor de las perpetuidades). Para $i>0$, $a_{\overline\infty|}=\dfrac1i$, $\ddot a_{\overline\infty|}=\dfrac1d$ y, diferida $k$ períodos, ${}_{k|}a_{\overline\infty|}=\dfrac{v^{k}}{i}$.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-perp).** Como $0<v<1$, $v^{n}\to0$ cuando $n\to\infty$. Por el [Teorema 6.4](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-cerradas), $a_{\overline n|}=(1-v^{n})/i\to1/i$, y por definición ese límite es $a_{\overline\infty|}$ (la serie geométrica de razón $v<1$ converge; [Sucesiones y series, cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)). Igual, $\ddot a_{\overline n|}=(1-v^{n})/d\to1/d$. La diferida es $v^k$ por la perpetuidad inmediata, por el [Teorema 6.12](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-dif). $\blacksquare$

∎

La lectura económica es simple: $a_{\overline\infty|}=1/i$ es el capital que, invertido a la tasa $i$, produce 1 de interés por año sin tocar el capital. Un fondo con $R/i$ dólares paga $R$ cada año para siempre. La renta vencida de $1$ vale $1/i$ y la anticipada $1/d=1/i+1$: la diferencia es el primer pago, que se hace hoy.

**Ejemplo 6.16** (un capital que paga 3 600 para siempre). ¿Qué capital debe depositar Emilia al 6 % para que produzca 3 600 dólares al año, sin fin, con el primer pago dentro de un año? $3600/0{,}06=60\,000$ dólares. Si el primer pago fuera hoy, valdría $60\,000+3\,600=63\,600$. Si empezara dentro de 6 años, $60\,000\,v^{5}=44\,835{,}49$ (la misma cifra que $3600\,{}_{5|}a_{\overline\infty|}$ con diferimiento 5). Una beca anual de 5 000 dólares costaría $5000/0{,}06=83\,333{,}33$.

Una renta temporal larga es casi una perpetuidad. La diferencia entre las dos, $a_{\overline\infty|}-a_{\overline n|}=v^n/i$, es el valor de los pagos que no se harán. Para que la temporal llegue al $99\,\%$ de la perpetuidad hace falta $v^n/i\le0{,}01/i$, es decir, $v^n\le0{,}01$:

$$
n\ge\frac{\ln100}{\ln(1+i)}=79{,}03\quad(i=6\,\%).\tag{6.6}
$$

Con diez pagos, $a_{\overline{10}|}=7{,}3601$ es solo el $44{,}2\,\%$ de $16{,}6667$; con veinte, $11{,}4699$ (el $68{,}8\,\%$); con cuarenta, $15{,}0463$ (el $90{,}3\,\%$).

*Diagrama: **De la renta temporal a la perpetuidad.** La curva de $a_{\overline n|}$ al $6\,\%$, de 0 a 120 pagos, se pega a la asíntota $1/i=16{,}6667$. La anticipada se pega a $1/d=17{,}6667$. Marcas en $n=10$, $20$ y $40$, y en $n=79{,}03$, donde se llega al $99\,\%$ de la perpetuidad.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-6))

> **Laboratorio interactivo: Alarga n y mira cómo aₙ se acerca a la perpetuidad 1/i**
>
> El deslizador de $n$ va de 1 a 200 pagos. La curva azul es $a_{\overline n|}$, la verde discontinua es la anticipada y la naranja es $1/i$. La lectura da $a_{\overline n|}$, el porcentaje de la perpetuidad que ya se alcanzó, el valor de lo que falta ($v^n/i$ multiplicado por $R$) y el $n$ que lleva al $99\,\%$. Con $i=6\,\%$ y $n=10$ sale $7{,}360087$ frente a $16{,}666667$. Baja la tasa al $1\,\%$: la perpetuidad sube a $100$ y hacen falta cientos de pagos para acercarse.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-2

## Relaciones entre los símbolos y su lectura en la línea de tiempo

Los cuatro símbolos $a$, $\ddot a$, $s$ y $\ddot s$ no son cuatro fórmulas distintas. Son **el mismo flujo valorado en cuatro fechas**, y esa es la lectura que no se olvida.

**Teorema 6.17** (el valor de una renta en cualquier fecha). Sea una renta de $n$ pagos de $R$ en las fechas $t_1,t_1+1,\dots,t_1+n-1$, con $t_1$ un entero. Su valor en la fecha $f$ es

$$
V(f)=R\,a_{\overline n|}\,(1+i)^{\,f-(t_1-1)}.\tag{6.7}
$$

En particular, $V$ es $R\,a_{\overline n|}$ un período antes del primer pago ($f=t_1-1$), $R\,\ddot a_{\overline n|}$ en el primer pago ($f=t_1$), $R\,s_{\overline n|}$ en el último ($f=t_1+n-1$) y $R\,\ddot s_{\overline n|}$ un período después del último ($f=t_1+n$).

**Demostración · [Teorema 6.17](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-fecha).** El pago de la fecha $t_1+k-1$ ($k=1,\dots,n$) vale en $f$ lo mismo que en $t_1-1$ multiplicado por $(1+i)^{f-(t_1-1)}$, por el teorema de independencia de la fecha focal del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html): una misma operación en otra fecha se multiplica por una potencia de $1+i$. En $t_1-1$, el pago $k$ está $k$ períodos adelante y vale $Rv^k$; la suma es $Ra_{\overline n|}$. Sustituir $f$ da los cuatro casos: $(1+i)^{0}=1$; $(1+i)^1$ da $\ddot a=(1+i)a$; $(1+i)^{n}$ da $s_{\overline n|}=(1+i)^{n}a_{\overline n|}$; y $(1+i)^{n+1}a_{\overline n|}=(1+i)s_{\overline n|}=\ddot s_{\overline n|}$. $\blacksquare$

∎

Esta es la regla que reemplaza memorizar: **dónde está la fecha de valoración respecto de los pagos**. La anticipada o la diferida no cambian la fórmula, solo mueven los pagos, y el [Teorema 6.17](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-fecha) corre la fecha con ellos. El plan vencido de Emilia, valorado un año antes del primer pago, es $a$; en el primer pago, $\ddot a$; en el último, $s$; un año después, $\ddot s$.

*Diagrama: **El valor de la renta según la fecha de valoración.** Diez pagos de 1 dólar en los años 1 a 10 al 6 %. La curva es una exponencial: cada año que se desplaza la fecha multiplica el valor por $1{,}06$. Los cuatro puntos notables son $a_{\overline{10}|}=7{,}360087$ ($f=0$), $\ddot a_{\overline{10}|}=7{,}801692$ ($f=1$), $s_{\overline{10}|}=13{,}180795$ ($f=10$) y $\ddot s_{\overline{10}|}=13{,}971643$ ($f=11$).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-10))

> **Laboratorio interactivo: Línea de tiempo de pagos: arrastra la fecha de valoración y mira pasar de aₙ a äₙ, a sₙ y a una renta diferida**
>
> La línea de tiempo muestra los pagos de la renta. Arrastra la línea vertical (con el ratón, con el dedo o con el deslizador) y mira cómo cambia el valor de la renta en esa fecha: cada año hacia adelante lo multiplica por $1+i$. Cuando la fecha cae en una de las notables, la lectura nombra el símbolo: $a_{\overline n|}$, $\ddot a_{\overline n|}$, $s_{\overline n|}$ o $\ddot s_{\overline n|}$. Los botones «Ir a…» colocan la fecha donde corresponde. Con los valores iniciales (plan de Emilia: 10 pagos de 3 600, $6\,\%$, vencidos) y $f=0$ sale $26\,496{,}31=3600\cdot7{,}360087$. Cambia a pagos anticipados, o difiere la renta 5 años, y mira el valor en $f=0$: $\,{}_{5|}a_{\overline{10}|}$, $19\,799{,}59$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-lab-1

Del teorema salen, por sustitución, las identidades que se usan para pasar de un símbolo a otro:

**Proposición 6.18** (relaciones entre los símbolos). Para $m,n\ge1$:

(a) $\ddot a_{\overline n|}-a_{\overline n|}=1-v^{n}$ y $\ddot s_{\overline n|}-s_{\overline n|}=(1+i)^{n}-1$.

(b) $\ddot s_{\overline n|}=s_{\overline{n+1}|}-1$ y $\ddot a_{\overline n|}=1+a_{\overline{n-1}|}$.

(c) $a_{\overline{m+n}|}=a_{\overline m|}+v^{m}a_{\overline n|}$ y $s_{\overline{m+n}|}=s_{\overline m|}(1+i)^{n}+s_{\overline n|}$.

(d) $\dfrac1{a_{\overline n|}}=\dfrac1{s_{\overline n|}}+i$ (la [Proposición 6.6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-recip)).

**Demostración · [Proposición 6.18](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-relaciones).** (a) $\ddot a-a=(1+i)a-a=i\,a_{\overline n|}=1-v^{n}$ por [(6.2)](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#eq:mf06-cerradas); igual para $s$ con $i\,s_{\overline n|}=(1+i)^{n}-1$. (b) $\ddot s_{\overline n|}=(1+i)\,s_{\overline n|}=\dfrac{(1+i)^{n+1}-(1+i)}{i}=\dfrac{(1+i)^{n+1}-1}{i}-\dfrac ii=s_{\overline{n+1}|}-1$. La segunda es la última afirmación del [Teorema 6.9](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-ant). (c) Los $m+n$ pagos se separan en los primeros $m$, que valen $a_{\overline m|}$, y los últimos $n$, que son una renta diferida $m$ períodos y valen $v^{m}a_{\overline n|}$ ([Teorema 6.12](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-dif)). Para $s$, los primeros $m$ pagos valen $s_{\overline m|}$ en la fecha $m$ y se acumulan $n$ períodos más; los últimos $n$ valen $s_{\overline n|}$ en la fecha $m+n$. (d) Es la [Proposición 6.6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-recip). $\blacksquare$

∎

**Ejemplo 6.19** (el plan de Emilia en el año 4). ¿Cuánto vale el plan de Emilia (10 depósitos de 3 600 vencidos) a mitad del camino, en el año 4, justo después del cuarto depósito? Por el [Teorema 6.17](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#mf06-fecha), $V(4)=3600\,a_{\overline{10}|}\,1{,}06^{4}=26\,496{,}31\cdot1{,}262477=33\,450{,}98$ dólares. Se comprueba con las dos mitades: lo ya depositado, $3600\,s_{\overline4|}=3600\cdot4{,}374616=15\,748{,}62$, y lo que falta por pagar, $3600\,a_{\overline6|}=3600\cdot4{,}917324=17\,702{,}36$, suman $33\,450{,}98$, el mismo valor. Fecha por fecha, la renta es siempre la misma cantidad llevada de un lugar a otro.

*Diagrama: **El mapa de las cuatro rentas.** $a_{\overline n|}$, $\ddot a_{\overline n|}$, $s_{\overline n|}$ y $\ddot s_{\overline n|}$ en las esquinas de un rectángulo con $n=10$ al $6\,\%$. Horizontalmente, multiplicar por $1+i$ pasa de vencida a anticipada; verticalmente, multiplicar por $(1+i)^n$ pasa del valor actual al final. En el centro, $1/a_{\overline n|}=1/s_{\overline n|}+i$: $0{,}135868=0{,}075868+0{,}06$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-8))

*Diagrama: **El plan de Emilia año por año.** Barras apiladas del saldo al final de cada año con depósitos vencidos de 3 600 al 6 %: la parte azul son los depósitos acumulados y la naranja los intereses ganados. Al año 10, $47\,450{,}86$ en total: $36\,000$ de depósitos y $11\,450{,}86$ de intereses. Los intereses crecen más rápido que los depósitos, porque cada año ganan sobre un saldo mayor.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#06-diagrama-9))

> **En la práctica.** **Dónde viven las rentas.** Las hojas de cálculo traen las rentas ya programadas: `VA` (valor actual), `VF` (valor final), `PAGO` (la cuota), `NPER` (el plazo) y `TASA` (la tasa), todas con un argumento «tipo» que vale 0 para pagos vencidos y 1 para anticipados, y con la convención de signos del flujo de caja. `numpy_financial` las espeja con `pv`, `fv`, `pmt`, `nper` y `rate`, y el argumento `when="end"` o `"begin"`. El core bancario las usa a diario: la cuota de cada crédito es $A/a_{\overline n|}$ con la tasa y el plazo del contrato, y la cuenta de ahorro programado de un banco calcula el saldo final con $s_{\overline n|}$ o $\ddot s_{\overline n|}$. Los simuladores de crédito de la banca en línea piden monto, tasa y plazo, y devuelven $R=A/a_{\overline n|}$ (el [cap. 9](https://aaramirez.github.io/mate-matematica-financiera/09-sistemas-de-amortizacion.html) arma el cuadro completo). Las perpetuidades aparecen en la valoración de acciones con dividendo constante y en las rentas de fundaciones y becas. En QuantLib, `ql.FixedRateBond` y sus calendarios generan el flujo de una renta con fechas reales (el [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) lo usa); para una renta con fechas arbitrarias, `ql.Leg` y `ql.CashFlows.npv` descuentan cada pago.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Calcula $a_{\overline{5}|}$ y $s_{\overline{5}|}$ al 6 % y comprueba que $s_{\overline5|}=1{,}06^5\,a_{\overline5|}$.

**Pista.** $v^5=0{,}747258$ y $1{,}06^{5}=1{,}338226$.

**Solución.** $a_{\overline5|}=(1-0{,}747258)/0{,}06=4{,}212364$ y $s_{\overline5|}=(1{,}338226-1)/0{,}06=5{,}637093$. Además $1{,}338226\cdot4{,}212364=5{,}637093$.

**Ejercicio 6.2** ★☆☆. Emilia contrata un crédito de 30 000 dólares al 6 % efectivo con 10 cuotas anuales **anticipadas**. Halla la cuota y compárala con la de las cuotas vencidas, $4\,076{,}04$.

**Pista.** $R=A/\ddot a_{\overline{10}|}$ con $\ddot a_{\overline{10}|}=7{,}801692$.

**Solución.** $R=30\,000/7{,}801692=3\,845{,}32$ dólares, igual a $4\,076{,}04/1{,}06$: pagar un año antes cada cuota permite que sea $1{,}06$ veces menor.

**Ejercicio 6.3** ★★☆. Demuestra que $a_{\overline{m+n}|}=a_{\overline m|}+v^{m}a_{\overline n|}$ usando las fórmulas cerradas, sin recurrir a la lectura de los pagos.

**Pista.** Calcula $a_{\overline m|}+v^m\dfrac{1-v^n}{i}$ con denominador común $i$.

**Solución.** $a_{\overline m|}+v^{m}a_{\overline n|}=\dfrac{1-v^{m}}i+\dfrac{v^{m}-v^{m+n}}i=\dfrac{1-v^{m+n}}i=a_{\overline{m+n}|}$.

**Ejercicio 6.4** ★★☆. Emilia paga un crédito de 30 000 dólares con cuotas de 3 600 al final de cada año, al 6 %. ¿Cuántas cuotas completas y cuánto vale el último pago, menor, que se hace un año después de la última completa?

**Pista.** Con [(6.3)](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html#eq:mf06-n), $n=11{,}8957$: caben 11 cuotas completas. Valora esas 11 cuotas en el año 0, réstalas de 30 000 y lleva lo que falta al año 12, un año después de la última cuota completa: ese es el último pago.

**Solución.** $3600\,a_{\overline{11}|}=3600\cdot7{,}886875=28\,392{,}75$. Falta $30\,000-28\,392{,}75=1\,607{,}25$ (valor del año 0), que en el año 12 vale $1\,607{,}25\cdot1{,}06^{12}=3\,234{,}11$. El último pago es 3 234,11, menor que 3 600, como indica $n=11{,}9<12$.

**Ejercicio 6.5** ★★☆. ¿Cuánto vale hoy un plan que paga 3 600 dólares al **comienzo** de cada año durante 10 años, con el primer pago dentro de 5 años? Exprésalo con $\ddot a$ y calcula.

**Pista.** Es una renta anticipada diferida 5: ${}_{5|}\ddot a_{\overline{10}|}=v^{5}\ddot a_{\overline{10}|}$.

**Solución.** $v^{5}\ddot a_{\overline{10}|}=0{,}747258\cdot7{,}801692=5{,}829878$ y el valor es $3600\cdot5{,}829878=20\,987{,}56$ dólares. Es $1{,}06$ veces el del plan vencido con el mismo diferimiento, $19\,799{,}59$.

**Ejercicio 6.6** ★★☆. ¿Qué capital produce una renta perpetua de 5 000 dólares al año al 6 % con el primer pago dentro de 3 años?

**Pista.** Es una perpetuidad vencida diferida 2: ${}_{2|}a_{\overline\infty|}=v^{2}/i$.

**Solución.** $5000\,v^{2}/i=5000\cdot0{,}889996/0{,}06=74\,166{,}37$ dólares. Se llega igual como $83\,333{,}33\cdot v^{2}$.

**Ejercicio 6.7** ★★★. Demuestra que $\ddot a_{\overline n|}-a_{\overline n|}=1-v^{n}$ y que, por tanto, $\ddot a_{\overline\infty|}-a_{\overline\infty|}=1$.

**Pista.** $\ddot a=(1+i)a$, así que la diferencia es $i\,a_{\overline n|}$.

**Solución.** $\ddot a_{\overline n|}-a_{\overline n|}=(1+i)a_{\overline n|}-a_{\overline n|}=i\,a_{\overline n|}=1-v^{n}$. Cuando $n\to\infty$, $1-v^{n}\to1$. Con los números: $1/d-1/i=17{,}6667-16{,}6667=1$, la identidad $1/d-1/i=1$ del [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html).

**Ejercicio 6.8** ★★★. Demuestra que $s_{\overline{m+n}|}=s_{\overline m|}(1+i)^{n}+s_{\overline n|}$ y úsalo para calcular $s_{\overline{12}|}$ al 6 % a partir de $s_{\overline7|}$ y $s_{\overline5|}$.

**Pista.** Parte de $s_{\overline{m+n}|}=\dfrac{(1+i)^{m+n}-1}{i}$ y suma y resta $(1+i)^{n}$ en el numerador.

**Solución.** $\dfrac{(1+i)^{m+n}-1}{i}=\dfrac{(1+i)^{n}\bigl((1+i)^{m}-1\bigr)+\bigl((1+i)^{n}-1\bigr)}{i}=(1+i)^{n}s_{\overline m|}+s_{\overline n|}$. Con $s_{\overline7|}=8{,}393838$, $s_{\overline5|}=5{,}637093$ y $1{,}06^{5}=1{,}338226$: $8{,}393838\cdot1{,}338226+5{,}637093=11{,}2329+5{,}6371=16{,}8699$, que es $s_{\overline{12}|}=16{,}869941$.

**Ejercicio 6.9** ★★★. Demuestra que $a_{\overline n|}$ es estrictamente creciente en $n$, que $a_{\overline n|}<1/i$ y que $a_{\overline n|}<n$. Con $i=6\,\%$, ¿cuál de las dos cotas, $n$ o $1/i$, es la mejor para $n=10$ y para $n=40$?

**Pista.** $a_{\overline{n+1}|}-a_{\overline n|}=v^{n+1}>0$; y cada uno de los $n$ términos $v^{k}$ es menor que 1.

**Solución.** La diferencia $v^{n+1}$ es positiva, así que crece. Acotada: $a_{\overline n|}=(1-v^{n})/i<1/i$. Y $a_{\overline n|}=v+\cdots+v^{n}<n$ porque cada término es menor que 1. Con $n=10$: $7{,}3601<10$ y $7{,}3601<16{,}6667$, la mejor es $n$ (aunque ninguna es ajustada). Con $n=40$: $15{,}0463<16{,}6667<40$, la mejor es $1/i$.

**Ejercicio 6.10** ★☆☆. Una cuenta de ahorro programado paga 6 % efectivo. ¿Cuánto debe depositar Emilia al final de cada año durante 10 años para reunir 47 450,86 dólares? ¿Y cuánto si deposita al comienzo?

**Pista.** Divide entre $s_{\overline{10}|}$ o entre $\ddot s_{\overline{10}|}$.

**Solución.** Vencida: $47\,450{,}86/13{,}180795=3\,600{,}00$. Anticipada: $47\,450{,}86/13{,}971643=3\,396{,}23$.

## Con la IA

### Prompt para la IA: ¿Qué símbolo uso?

```
Dame ocho situaciones financieras cortas (un préstamo, un plan de ahorro, un alquiler pagado por adelantado, una beca perpetua, un seguro que paga después de cinco años) sin decirme el símbolo. Para cada una yo diré si es vencida o anticipada, inmediata o diferida, temporal o perpetua, y qué símbolo ($a$, $\ddot a$, $s$, $\ddot s$, ${}_{k|}a$, $a_{\overline\infty|}$) y qué fecha de valoración le corresponde. Corrígeme dibujando la línea de tiempo con pagos y fecha.
```

### Prompt para la IA: Revisa mi demostración de la fórmula cerrada

```
Te voy a pasar mi demostración de que $a_{\overline n|}=(1-v^n)/i$. Revisa que el desplazamiento de términos al multiplicar por $1+i$ quede bien escrito, que los términos que se cancelan sean los correctos y que no confunda $a_{\overline n|}$ con $s_{\overline n|}$. Señala el primer paso débil sin darme la demostración.
```

## La idea clave

Una renta es una serie geométrica de valores actuales: con $v=1/(1+i)$, $a_{\overline n|}=(1-v^{n})/i$, y de ahí salen todas las demás. La anticipada es $(1+i)$ veces la vencida y usa $d$ en el denominador; la diferida es $v^k$ por la inmediata, o la diferencia $a_{\overline{k+n}|}-a_{\overline k|}$; la perpetuidad vale $1/i$. Los cuatro símbolos $a$, $\ddot a$, $s$ y $\ddot s$ son el mismo flujo valorado en cuatro fechas distintas, y por eso se resuelven con una línea de tiempo y no de memoria. **Una renta es una serie geométrica de valores actuales, y casi todas sus fórmulas salen de sumarla.**

## Pruébate

### Pruébate

- **¿Qué es una renta vencida y qué una anticipada?**
  Respuesta: Vencida: el pago se hace al final de cada período; anticipada: al comienzo.
- **¿Cuánto vale $a_{\overline{10}|}$ al 6 % y cuánto vale hoy el plan de Emilia de 3 600 al año?**
  Respuesta: $a_{\overline{10}|}=7{,}360087$; el plan vale $3600\cdot7{,}360087=26\,496{,}31$ dólares.
- **¿Cómo se relacionan $\ddot a_{\overline n|}$ y $a_{\overline n|}$?**
  Respuesta: $\ddot a_{\overline n|}=(1+i)\,a_{\overline n|}$: cada pago se adelanta un período.
- **¿Qué vale ${}_{k|}a_{\overline n|}$ y de qué dos maneras se obtiene?**
  Respuesta: $v^{k}a_{\overline n|}=a_{\overline{k+n}|}-a_{\overline k|}$.
- **¿Cuánto vale una perpetuidad vencida de 1 y por qué converge?**
  Respuesta: $1/i$; porque $v^{n}\to0$, la serie geométrica de razón $v<1$ converge.
- **¿Qué relación hay entre $1/a_{\overline n|}$ y $1/s_{\overline n|}$?**
  Respuesta: $1/a_{\overline n|}=1/s_{\overline n|}+i$.
- **¿Qué fecha de valoración da $s_{\overline n|}$ y cuál $\ddot s_{\overline n|}$?**
  Respuesta: $s_{\overline n|}$, la del último pago; $\ddot s_{\overline n|}$, un período después del último.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una anualidad en el lenguaje de los seguros de vida y cómo cambia $a_{\overline n|}$ cuando el pago depende de que la persona esté viva?
   Pista: busca «life annuity actuarial present value».
2. ¿Por qué la valoración de una acción con dividendo constante usa la fórmula de la perpetuidad?
   Pista: busca «dividend discount model Gordon growth perpetuity».
3. ¿En qué se parecen y en qué se diferencian `TASA` y `TIR` en una hoja de cálculo cuando los pagos son iguales?
   Pista: busca «Excel RATE vs IRR difference equal payments».
4. ¿Por qué la ecuación $a_{\overline n|}=A/R$ no tiene una fórmula cerrada para $i$ y qué método usa `numpy_financial.rate` para resolverla?
   Pista: busca «numpy_financial.rate Newton iterations convergence».
5. ¿Qué es una renta con pagos al final de cada mes y tasa anual, y cómo se convierte la tasa?
   Pista: busca «monthly payments annual nominal rate effective monthly».

## Para saber más

### Para saber más

- [Annuity](https://en.wikipedia.org/wiki/Annuity) · rentas vencidas y anticipadas, fórmulas y variantes, en inglés
- [Perpetuity](https://en.wikipedia.org/wiki/Perpetuity) · la perpetuidad y su valor actual, en inglés
- [Geometric series](https://en.wikipedia.org/wiki/Geometric_series) · la suma geométrica que sostiene todas las fórmulas, en inglés
- [numpy-financial: pv](https://numpy.org/numpy-financial/latest/_api_stubs/numpy_financial.pv.html) · el valor actual en Python y su convención de signos, en inglés
- [numpy-financial: fv](https://numpy.org/numpy-financial/latest/_api_stubs/numpy_financial.fv.html) · el valor final en Python, en inglés
- [Present value](https://en.wikipedia.org/wiki/Present_value) · el valor presente de un flujo y de una renta, en inglés
