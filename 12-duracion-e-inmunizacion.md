---
titulo: "Duración, convexidad e inmunización"
curso: "Matemática financiera"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Duración, convexidad e inmunización

*Emilia necesita 50 000 dólares dentro de 10 años para la universidad de Lara. Si compra un bono a 10 años y las tasas bajan, ¿gana o pierde? Y si compra dos bonos, uno a 5 y otro a 20 años, ¿puede arreglárselas para que no le importe lo que hagan las tasas? Este capítulo mide cuánto cambia el valor de un flujo cuando cambia la tasa: la derivada da la duración, la segunda derivada da la convexidad, y con las dos se aproxima el precio de un bono con un error que se calcula. Después demuestra el teorema de Redington: un balance con el mismo valor y la misma duración, y activos más dispersos que los pasivos, no pierde ante un cambio pequeño de tasas, y con un pasivo único y activos a los dos lados, no pierde ante ninguno. Termina con el límite del resultado: solo vale si la curva se mueve en paralelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) el precio de un bono salía de una fórmula con el rendimiento adentro, y se vio que si el rendimiento sube, el precio baja. Aquí se pregunta cuánto baja y se contesta con una derivada. La respuesta tiene un nombre, la **duración**, que se volvió la medida de riesgo de tasa de bancos, aseguradoras y fondos; y tiene una aplicación, la **inmunización**: armar un balance cuyo valor neto no se mueva cuando se mueve la tasa. Las demostraciones usan lo que se vio en [Cálculo](https://aaramirez.github.io/mate-calculo/04-derivada.html) sobre derivadas y el desarrollo de Taylor.

## Sensibilidad del valor actual a la tasa: la derivada

> **Imagínalo así.** Una subasta de bonos es como un balancín. De un lado están los pagos futuros, del otro la tasa. Cuando la tasa sube, los pagos lejanos se hunden más que los cercanos, porque se descuentan durante más tiempo. La derivada dice qué tan inclinado queda el balancín por cada punto de tasa; la segunda derivada, qué tan curvo es el camino por el que se inclina.

**Observación 12.1** (Las finanzas de Emilia). **Emilia Tobar** quiere tener **50 000 dólares** dentro de 10 años para la universidad de **Lara**. Con la tasa plana de referencia del curso, 6 % efectivo anual, eso vale hoy $50\,000\,(1{,}06)^{-10}=27\,919{,}74$ dólares. Pero la tasa no se queda quieta: ¿qué pasa con ese valor si baja o sube un punto? Y si Emilia comprara bonos para tener la meta cubierta, ¿qué conviene comprar para que el cambio de la tasa no la dañe? Las dos preguntas tienen la misma herramienta, la derivada del valor actual respecto de la tasa.

Un **flujo** (*cash flow*) es una lista de pagos $F_t\ge0$ en los instantes $t$ (años, no necesariamente enteros). Su **valor actual** (*present value*) a la tasa efectiva anual $i>-1$ es

$$
V(i)=\sum_tF_t\,(1+i)^{-t}.\tag{12.1}
$$

Cada término es una función derivable de $i$. Como la suma es finita, se deriva término a término ([Cálculo, cap. 4](https://aaramirez.github.io/mate-calculo/04-derivada.html)):

$$
V'(i)=-\sum_tt\,F_t\,(1+i)^{-t-1},\qquad V''(i)=\sum_tt(t+1)\,F_t\,(1+i)^{-t-2}.\tag{12.2}
$$

**Proposición 12.2** (el valor baja y es convexo). Si todos los pagos son no negativos y alguno es positivo con $t>0$, para cada $i>-1$ se tiene $V'(i)<0$ y $V''(i)>0$: el valor actual **decrece y es convexo** como función de la tasa.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-V).** Por [(12.2)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-derivadas), $V'$ es la suma, cambiada de signo, de términos $tF_t(1+i)^{-t-1}\ge0$, de los cuales alguno es positivo (el del pago positivo con $t>0$); y $V''$ es la suma de términos $t(t+1)F_t(1+i)^{-t-2}\ge0$, y ese mismo término es positivo. Una función con segunda derivada positiva es convexa. $\blacksquare$

∎

*Diagrama: **El precio de un bono contra el rendimiento.** La curva azul es el precio del bono de Banco Ejemplo 2032 (cupón 8 % semestral, 5 años, el del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html)) para rendimientos nominales de 2 % a 14 %: decrece y se curva hacia arriba. En el 8 % el precio es $1\,000{,}00$. La recta punteada naranja es la tangente en ese punto y la parábola verde agrega el término de segundo orden. A cada lado se marca el precio exacto en 5 % y 11 %.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-1))

Dos consecuencias se leen en la figura. Primera: la recta tangente queda **por debajo** de la curva en todas partes, porque la curva es convexa: aproximar el precio con la tangente subestima. Segunda: la pendiente de la tangente, $V'(i)$, mide cuánto cambia el precio por unidad de tasa, y depende de cuánto valga el bono. Para comparar instrumentos de tamaños distintos conviene dividir por el precio, y eso lleva a la duración.

*Diagrama: **De la fórmula a la aproximación.** El valor $V(i)=\sum F_t(1+i)^{-t}$ se deriva una vez para dar $V'$ y la duración modificada $D^*=-V'/V$, y otra vez para dar $V''$ y la convexidad $\operatorname{Conv}=V''/V$. La duración de Macaulay es $D=D^*(1+i)$. Con las dos se aproxima el cambio relativo del precio: $\Delta V/V\approx-D^*\Delta i+\tfrac12\operatorname{Conv}\Delta i^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-2))

## Duración de Macaulay y duración modificada

**Definición 12.3** (duración modificada y duración de Macaulay). La **duración modificada** (*modified duration*) es la sensibilidad relativa del valor a la tasa,

$$
D^*(i)=-\frac{V'(i)}{V(i)}=\frac{\sum_ttF_t(1+i)^{-t-1}}{V(i)}.
$$

La **duración de Macaulay** (*Macaulay duration*), que Frederick Macaulay definió en 1938, es el **plazo medio ponderado** de los pagos, con pesos proporcionales a su valor actual:

$$
D(i)=\sum_tt\,w_t,\qquad w_t=\frac{F_t(1+i)^{-t}}{V(i)}.\tag{12.3}
$$

Los pesos son positivos y suman 1.

**Proposición 12.4** (relaciones de la duración). (a) $D^*(i)=D(i)/(1+i)$.

(b) $\min_tt\le D\le\max_tt$, y $D=n$ para un solo pago al plazo $n$ (un cupón cero).

(c) Con la **fuerza de interés** $\delta=\ln(1+i)$ del [cap. 4](https://aaramirez.github.io/mate-matematica-financiera/04-fuerza-de-interes.html), $V(\delta)=\sum F_te^{-\delta t}$ y $D=-\dfrac1V\dfrac{dV}{d\delta}$ **exactamente**: la duración de Macaulay es la semielasticidad del valor respecto de $\delta$.

(d) $\dfrac{dD}{d\delta}=-\operatorname{Var}_w(t)\le0$: la duración **baja** cuando la tasa sube.

**Demostración · [Proposición 12.4](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-relaciones).** (a) $D^*=\dfrac{\sum_ttF_t(1+i)^{-t}}{V}\cdot\dfrac1{1+i}=\dfrac D{1+i}$, por [(12.3)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-macaulay) y [(12.2)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-derivadas).

(b) $D$ es un promedio de los $t$ con pesos positivos que suman 1, así que queda entre el mínimo y el máximo; con un solo pago en $n$ todos los pesos están en $t=n$.

(c) $\dfrac{dV}{d\delta}=-\sum_ttF_te^{-\delta t}$, y dividiendo por $V$ y cambiando de signo sale $\sum tw_t=D$. En términos de $i$, por la regla de la cadena $\frac{dV}{di}=\frac{dV}{d\delta}\frac{d\delta}{di}=\frac1{1+i}\frac{dV}{d\delta}$, que es (a).

(d) $D=-V_\delta/V$ y $\dfrac{dD}{d\delta}=-\dfrac{V_{\delta\delta}V-V_\delta^2}{V^2}=-\Bigl(\dfrac{V_{\delta\delta}}V-D^2\Bigr)$. Pero $V_{\delta\delta}/V=\sum t^2w_t=E_w(t^2)$, así que el paréntesis es $E_w(t^2)-E_w(t)^2=\operatorname{Var}_w(t)$, que no es negativa. $\blacksquare$

∎

Con (b) y (d) se leen las propiedades que usan los gestores: el cupón cero tiene duración igual a su plazo; un bono con cupones tiene duración menor que su plazo, porque devuelve algo antes; y a mayor rendimiento, menor duración (estrictamente, salvo con un solo pago, cuya duración es su plazo para cualquier tasa).

**Ejemplo 12.5** (la duración del bono de Banco Ejemplo). El bono 2032 del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html) paga 40 dólares cada semestre y 1 000 más al final del semestre 10. Con el rendimiento nominal semestral del 8 % (4 % por semestre) vale $1\,000{,}00$. Los valores actuales de los diez pagos son $38{,}46;\ 36{,}98;\ \dots;\ 702{,}59$, y sus plazos, $0{,}5;\ 1;\ \dots;\ 5$ años. La media ponderada es

$$
D=\sum t\,w_t=4{,}2177\ \text{años},\qquad D^*=\frac{4{,}2177}{1{,}04}=4{,}0554.
$$

(El divisor es $1+j=1{,}04$, con $j$ el rendimiento por período del bono, porque la tasa se mide en el período de pago.) Un cupón cero que durara 4,2177 años reaccionaría igual a un cambio pequeño de la tasa.

*Diagrama: **La duración como centro de gravedad.** Cada barra es el valor actual de un pago del bono 2032 al 8 %: de $38{,}46$ en el semestre 1 a $702{,}59$ en el semestre 10 (el último pago, 1 040). Sobre una regla de años, el punto donde se equilibra es la duración, $4{,}2177$ años, a la derecha de la mitad porque el último pago pesa un 70 % del valor (702,59 de 1 000).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-3))

> **Laboratorio interactivo: La duración como centro de gravedad: mira los flujos como pesos sobre la línea de tiempo y el punto de equilibrio moverse con la tasa**
>
> Elige un instrumento (el bono 2032, un cupón cero a 10 años o el plan de ahorro de Emilia) y arrastra el triángulo de apoyo a lo largo de la regla, con el ratón, el dedo o el deslizador. La regla se inclina hacia donde pesa más el valor actual de los pagos; en equilibrio, el apoyo está en la duración de Macaulay. Sube el rendimiento y los pagos lejanos pesan menos: la duración baja. Con el bono al 8 %, la duración es 4,2177 años.
>
> Arrastra el triángulo (o usa el deslizador). La regla se inclina hacia donde está el peso. Sube el rendimiento: los pagos lejanos pesan menos y la duración baja.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-3

*Diagrama: **La duración de seis instrumentos.** Cupón cero a 5 años: 5. Plan de ahorro de Emilia (10 pagos anuales iguales al 6 %): $5{,}0220$. Bono 2032 al 8 %: $4{,}2177$. Cupón cero a 10 años: 10. Perpetuidad al 6 %: $17{,}6667$. Cupón cero a 20 años: 20. Solo el cupón cero tiene duración igual a su plazo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-4))

Dos duraciones se calculan con fórmulas cerradas de capítulos anteriores. Para una **renta constante** de $n$ pagos al final de cada año, $\sum tv^t=(Ia)_{\overline{n}|}$ del [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html), y

$$
D=\frac{(Ia)_{\overline{n}|}}{a_{\overline{n}|}}=\frac{\ddot a_{\overline{n}|}-nv^n}{i\,a_{\overline{n}|}}.
$$

Para el plan de ahorro de Emilia al 6 %, $D=36{,}962408/7{,}360087=5{,}0220$ años. Para una **perpetuidad** de 1 al final de cada año, $\sum tv^t=(1+i)/i^2$ y $V=1/i$, así que $D=(1+i)/i$, que al 6 % es $17{,}6667$ años. Esta es una serie infinita, y se deriva término a término porque es una serie de potencias en $v$ con $|v|<1$: dentro de su radio de convergencia una serie de potencias se puede derivar término a término. Por eso $\sum tv^t=v/(1-v)^2$.

## Convexidad y la aproximación de segundo orden

La duración es la primera derivada y da una **recta**. Como $V$ es convexa, la recta se queda corta. El segundo término del desarrollo de Taylor repara el error, y su coeficiente es la convexidad.

**Definición 12.6** (convexidad). La **convexidad** (*convexity*) es la segunda derivada relativa del valor,

$$
\operatorname{Conv}(i)=\frac{V''(i)}{V(i)}=\frac{\sum_tt(t+1)F_t(1+i)^{-t-2}}{V(i)}.\tag{12.4}
$$

El **desarrollo de Taylor** de segundo orden de $V$ alrededor de $i$ ([Cálculo, cap. 7](https://aaramirez.github.io/mate-calculo/07-taylor.html)), dividido por $V(i)$, da la aproximación que sirve en la práctica:

$$
\frac{V(i+\Delta)-V(i)}{V(i)}\approx-D^*\,\Delta+\tfrac12\operatorname{Conv}\,\Delta^2.\tag{12.5}
$$

El primer término es la aproximación por duración; el segundo, la corrección por convexidad.

**Proposición 12.7** (la convexidad mide la dispersión). Con $D$ la duración de Macaulay y $\operatorname{Var}_w(t)=\sum w_t(t-D)^2$ la varianza de los plazos con los pesos de [(12.3)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-macaulay),

$$
\operatorname{Conv}=\frac{D^2+D+\operatorname{Var}_w(t)}{(1+i)^2}.\tag{12.6}
$$

A igual duración, más dispersión de los plazos significa más convexidad.

**Demostración · [Proposición 12.7](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-conv-disp).** Como $t(t+1)=t^2+t$, [(12.4)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-conv) da $\operatorname{Conv}=(1+i)^{-2}\sum w_t(t^2+t)=(1+i)^{-2}\bigl(E_w(t^2)+E_w(t)\bigr)$. Con $E_w(t)=D$ y $E_w(t^2)=D^2+\operatorname{Var}_w(t)$ sale la fórmula. $\blacksquare$

∎

Para un cupón cero a $n$ años, la varianza es cero y $\operatorname{Conv}=n(n+1)/(1+i)^2$. Para los bonos del [cap. 10](https://aaramirez.github.io/mate-matematica-financiera/10-bonos-y-emprestitos.html), con pagos en el período $1/m$ de año, las fórmulas son las mismas con el tiempo medido en períodos, y al volver a años se divide $D$ entre $m$ y $\operatorname{Conv}$ entre $m^2$.

**Ejemplo 12.8** (duración y convexidad del bono 2032). Con el rendimiento 8 % nominal semestral, el bono vale $1\,000{,}00$, su duración de Macaulay es $4{,}2177$ años, la modificada $4{,}0554$ y la convexidad, en años al cuadrado, $20{,}1886$. Si el rendimiento sube 1 punto, la aproximación por duración da $1\,000(1-0{,}040554)=959{,}45$; con convexidad, $959{,}45+\tfrac12\cdot1\,000\cdot20{,}1886\cdot0{,}0001\approx960{,}45$; el precio exacto es $960{,}44$. Si sube 3 puntos: $878{,}34$ y $887{,}42$ contra $886{,}94$ exacto.

**Proposición 12.9** (el signo del error). Con flujos no negativos: (a) la aproximación por duración **siempre subestima** el precio, para cualquier $\Delta\ne0$; (b) la aproximación de segundo orden **subestima** si la tasa baja ($\Delta<0$) y **sobrestima** si sube ($\Delta>0$).

**Demostración · [Proposición 12.9](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-error).** (a) $V$ es convexa por la [Proposición 12.2](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-V), así que queda por encima de su tangente. (b) Por Taylor con resto de Lagrange, $V(i+\Delta)=V+V'\Delta+\tfrac12V''\Delta^2+\tfrac16V'''(\xi)\Delta^3$ para algún $\xi$ entre $i$ y $i+\Delta$. Derivando [(12.2)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-derivadas) otra vez, $V'''=-\sum t(t+1)(t+2)F_t(1+i)^{-t-3}<0$. Entonces el error, definido siempre como **aproximación menos exacto**, es $-\tfrac16V'''(\xi)\Delta^3$: negativo si $\Delta<0$ (la aproximación subestima) y positivo si $\Delta>0$ (sobrestima). En (a), ese error es menos la distancia de la curva a su tangente, y es negativo. $\blacksquare$

∎

*Diagrama: **Los errores de las dos aproximaciones.** Para cambios del rendimiento de $-3$ puntos, $-1$ punto, $+1$ punto y $+3$ puntos, el error en dólares, siempre aproximación menos exacto, de la aproximación por duración (naranja: $-9{,}62$; $-1{,}03$; $-0{,}99$; $-8{,}60$) y el de duración y convexidad (verde: $-0{,}53$; $-0{,}02$; $+0{,}02$; $+0{,}49$). El de la duración es siempre negativo (subestima); el de la convexidad cambia de signo: subestima si el rendimiento baja y sobrestima si sube.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-5))

> **Laboratorio interactivo: Mueve la tasa y compara el precio exacto con la aproximación de duración y con la de duración y convexidad**
>
> Elige el instrumento y mueve el cambio del rendimiento $\Delta y$ de $-6$ a $+6$ puntos. La curva azul es el precio exacto, la recta naranja punteada usa solo la duración y la parábola verde agrega la convexidad. La lectura da los tres precios, los errores y, en el punto de partida, el precio, la duración de Macaulay, la modificada y la convexidad. Con el bono 2032 al 8 %, $\Delta y=+3$ puntos: exacto $886{,}94$, duración $878{,}34$, con convexidad $887{,}42$.
>
> El punto de partida es el rendimiento de la etiqueta. La recta usa solo la duración modificada; la parábola agrega la convexidad. Nota: la tasa es nominal anual convertible en el período del instrumento (semestral para el bono, anual para los otros).
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-1

### Práctica (en la terminal): La duración y la convexidad de un bono con NumPy

Vas a calcular la duración, la modificada y la convexidad del bono 2032 a partir de sus flujos, a comprobar que $-P'/P$ coincide con la duración modificada y a comparar la aproximación con el precio exacto para cambios de $\pm1\,\%$ y $\pm3\,\%$. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `duracion_bono.py` dentro de `matematica-financiera`. `numpy_financial` usa la convención de signos de flujo de caja, en la que lo que se paga es negativo: por eso en el control con `npf.pv` los pagos van con signo negativo y el resultado sale positivo.

```
"""Duración y convexidad del bono Banco Ejemplo 2032 y el error de las aproximaciones.

Uso: python duracion_bono.py
"""
import numpy as np
import numpy_financial as npf
import pandas as pd
import matplotlib.pyplot as plt

# 10 cupones semestrales de 40 y el reembolso de 1 000 en el último
flujos = np.full(10, 40.0)
flujos[-1] += 1000.0
t = np.arange(1, 11)                 # semestres

def precio(y):
    """Precio con rendimiento nominal anual y, convertible semestralmente."""
    return (flujos / (1 + y / 2) ** t).sum()

y0 = 0.08
j = y0 / 2
P0 = precio(y0)
vp = flujos / (1 + j) ** t

macaulay = (t * vp).sum() / P0 / 2                      # en años
modificada = macaulay / (1 + j)
convexidad = (flujos * t * (t + 1) / (1 + j) ** (t + 2)).sum() / P0 / 4   # en años²
print(f"precio {P0:.2f}  Macaulay {macaulay:.4f}  modificada {modificada:.4f}  convexidad {convexidad:.4f}")

# numpy_financial usa la convención de signos de flujo de caja: lo que se paga es negativo
print("control con npf.pv:", round(npf.pv(j, 10, -40, -1000), 2))

# la derivada numérica de P respecto de y debe ser -P·D*
h = 1e-6
print("-P'/P numérica:", round(-(precio(y0 + h) - precio(y0 - h)) / (2 * h) / P0, 4))

filas = []
for dy in (-0.03, -0.01, 0.01, 0.03):
    exacto = precio(y0 + dy)
    lineal = P0 * (1 - modificada * dy)
    cuadratica = P0 * (1 - modificada * dy + 0.5 * convexidad * dy ** 2)
    filas.append({"dy": f"{dy:+.0%}", "exacto": exacto, "duración": lineal, "dur.+conv.": cuadratica,
                  "error dur.": lineal - exacto, "error dur.+conv.": cuadratica - exacto})
tabla = pd.DataFrame(filas).set_index("dy")
print(tabla.round(2).to_string())

ys = np.linspace(0.02, 0.14, 200)
plt.figure(figsize=(7, 4.2))
plt.plot(ys, [precio(y) for y in ys], label="exacto")
plt.plot(ys, P0 * (1 - modificada * (ys - y0)), "--", label="duración")
plt.plot(ys, P0 * (1 - modificada * (ys - y0) + 0.5 * convexidad * (ys - y0) ** 2), ":", label="duración y convexidad")
plt.ylim(700, 1400)
plt.xlabel("rendimiento nominal anual")
plt.ylabel("precio")
plt.legend()
plt.tight_layout()
plt.savefig("duracion_bono.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python duracion_bono.py
```

3. Mira la terminal y la figura `duracion_bono.png`.

**Qué observar:** la terminal imprime `precio 1000.00 Macaulay 4.2177 modificada 4.0554 convexidad 20.1886`, y el control con `npf.pv` da `1000.0`. La derivada numérica `-P'/P` da `4.0554`, igual a la duración modificada. En la tabla, el error de la aproximación por duración es siempre negativo y crece rápido con el cambio: `-1.03` y `-0.99` para $\pm1\,\%$, pero `-9.62` y `-8.60` para $\pm3\,\%$ (unas nueve veces más para un cambio tres veces mayor, porque el error crece como $\Delta^2$). Con convexidad, los errores son `-0.02` y `0.02` para $\pm1\,\%$ y `-0.53` y `0.49` para $\pm3\,\%$: la recta deja de servir a partir de uno o dos puntos, y la parábola aguanta hasta tres. En la figura se ve la recta debajo de la curva y la parábola pegada a ella.

> **En la práctica.** **Duración y convexidad en las mesas de dinero y en las hojas de cálculo.** Las hojas de cálculo traen `DURACION` (duración de Macaulay) y `DURACION.MODIF` (la modificada) para un bono con fecha de liquidación, vencimiento, cupón, rendimiento y frecuencia, y `PRECIO` para el precio; el mismo cálculo con los flujos de la práctica se hace en una columna con `SUMAPRODUCTO`. En Python, `numpy-financial` valora el flujo (`pv`, `npv`), y QuantLib calcula `ql.BondFunctions.duration` con la convención que se elija (Macaulay, modificada, simple) y `ql.BondFunctions.convexity`. Las mesas de dinero y los sistemas de riesgo de bancos y fondos reportan, para cada cartera, el **valor de un punto básico** (*DV01* o *PV01*, el cambio en dólares por un **punto básico**, *basis point*, es decir 0,01 puntos porcentuales de tasa), que es $V\cdot D^*\cdot0{,}0001$: la duración modificada en dólares. La normativa prudencial de bancos y aseguradoras exige medir el riesgo de tasa de interés de la cartera bancaria (IRRBB, *interest rate risk in the banking book*) con estas sensibilidades y con escenarios de choque, y los sistemas de gestión de activos y pasivos (ALM, *asset-liability management*) los calculan cada noche sobre toda la cartera.

## Inmunización de Redington: activos y pasivos con igual duración y mayor convexidad (demostración)

Un banco o una aseguradora tiene **activos** (lo que cobrará) y **pasivos** (lo que debe), con sus propias curvas de valor. Su patrimonio es la diferencia, y cuando la tasa cambia, las dos curvas se mueven. **Inmunizar** (*to immunize*) es construir la cartera para que el patrimonio no sufra, o dicho de otro modo, para que el **excedente** (*surplus*) $S(i)=V_A(i)-V_L(i)$ no sea negativo cerca de la tasa actual. El actuario inglés Frank Redington formuló las condiciones en 1952.

**Teorema 12.10** (Redington). Sean $V_A$ y $V_L$ los valores actuales de activos y pasivos, derivables dos veces, y $i_0$ la tasa actual. Si 1. $V_A(i_0)=V_L(i_0)$ (mismo valor), 2. $V_A'(i_0)=V_L'(i_0)$ (misma duración modificada, dado lo anterior), 3. $V_A''(i_0)>V_L''(i_0)$ (los activos tienen más convexidad),

entonces $S(i)=V_A(i)-V_L(i)$ tiene un mínimo local estricto en $i_0$ con $S(i_0)=0$: existe $\varepsilon>0$ tal que $S(i)>0$ para $0<|i-i_0|<\varepsilon$. Es decir, el excedente no es negativo ante un cambio pequeño de la tasa, hacia arriba o hacia abajo.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-redington).** $S$ es derivable dos veces y, por las tres condiciones, $S(i_0)=0$, $S'(i_0)=0$ y $S''(i_0)>0$. El desarrollo de Taylor con resto de Peano da

$$
S(i)=S(i_0)+S'(i_0)(i-i_0)+\tfrac12S''(i_0)(i-i_0)^2+o\bigl((i-i_0)^2\bigr)=(i-i_0)^2\Bigl(\tfrac12S''(i_0)+o(1)\Bigr).
$$

Como $S''(i_0)>0$, existe $\varepsilon>0$ tal que $\tfrac12S''(i_0)+o(1)>0$ para $0<|i-i_0|<\varepsilon$, y entonces $S(i)>0$. $\blacksquare$

∎

Las condiciones 2 y 3 se leen con las medidas de este capítulo. Como $V_A(i_0)=V_L(i_0)=V$, dividir entre $V$ da: (2) $D^*_A=D^*_L$, es decir, igual duración; (3) $\operatorname{Conv}_A>\operatorname{Conv}_L$. Por la [Proposición 12.7](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-conv-disp), con igual duración eso quiere decir que los **plazos de los activos están más dispersos que los de los pasivos**. Es la intuición del teorema: dos fuerzas se compensan en primer orden (la duración), y en segundo orden la convexidad inclina la balanza a favor de quien tiene más.

**Ejemplo 12.11** (la meta de Emilia con dos bonos cupón cero). El pasivo de Emilia es un pago de 50 000 dólares en $t=10$, con valor actual $27\,919{,}74$ y duración 10. Los activos son dos bonos cupón cero, a 5 y a 20 años. Para que la duración sea 10 hacen falta pesos $w$ y $1-w$ con $5w+20(1-w)=10$, o sea $w=2/3$: dos tercios del valor actual en el bono a 5 años, $18\,613{,}16$ dólares, y un tercio en el de 20, $9\,306{,}58$. Esos valores actuales dan los nominales $18\,613{,}16\cdot1{,}06^5=24\,908{,}61$ y $9\,306{,}58\cdot1{,}06^{20}=29\,847{,}46$. La convexidad de los activos es $\dfrac{\frac23\cdot5\cdot6+\frac13\cdot20\cdot21}{1{,}06^2}=142{,}40$ y la del pasivo, $\dfrac{10\cdot11}{1{,}06^2}=97{,}90$: se cumplen las tres condiciones. El excedente es

$$
S(i)=24\,908{,}61\,(1+i)^{-5}+29\,847{,}46\,(1+i)^{-20}-50\,000\,(1+i)^{-10},
$$

y vale $70{,}08$ al 5 %, $0{,}00$ al 6 %, $55{,}18$ al 7 % y $196{,}42$ al 8 %: nunca negativo.

*Diagrama: **El balance de Emilia en la línea de tiempo.** Abajo, el pasivo: 50 000 dólares en el año 10 (valor actual $27\,919{,}74$). Arriba, los dos activos: un cupón cero a 5 años con nominal $24\,908{,}61$ (valor actual $18\,613{,}16$, dos tercios) y otro a 20 años con nominal $29\,847{,}46$ (valor actual $9\,306{,}58$, un tercio). El centro de gravedad de los valores actuales de los activos es $5\cdot\frac23+20\cdot\frac13=10$, el plazo del pasivo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-6))

*Diagrama: **El excedente en función de la tasa.** La curva verde es la cartera de dos bonos (5 y 20 años): toca cero en el 6 % y sube a los dos lados como una parábola. Si Emilia comprara solo el bono a 5 años (naranja punteada), el excedente cruzaría el cero y sería negativo si la tasa baja; solo el de 20 años (azul punteada), negativo si sube. Casar el valor y la duración es lo que asegura el mínimo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-7))

*Diagrama: **Cómo inmunizar en la tasa actual.** Tres preguntas, en orden. ¿Valen lo mismo los activos y los pasivos? Si no, ajustar los montos. ¿Tienen la misma duración? Si no, mover plazos o pesos. ¿Los activos tienen más convexidad? Si no, repartirlos en plazos más dispersos. Con los tres «sí», el excedente tiene un mínimo local en cero en la tasa actual.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-8))

> **Laboratorio interactivo: Ajusta dos activos para cubrir un pasivo y mira si el excedente queda positivo ante cualquier cambio de tasa**
>
> El pasivo es la meta de Emilia: 50 000 dólares en el año 10. Los activos son dos bonos cupón cero en los plazos $t_1$ y $t_2$ que tú eliges, con un reparto del valor actual que puedes igualar automáticamente a la duración del pasivo o fijar tú. Arriba, la línea de tiempo con el pasivo como flecha hacia abajo y los dos bonos hacia arriba; abajo, el excedente en función de la tasa, con un punto en la tasa que elijas. Con $t_1=5$, $t_2=20$ y reparto automático se obtiene la cartera del capítulo: excedente $70{,}08$; $0{,}00$; $55{,}18$ y $196{,}42$ a 5 %, 6 %, 7 % y 8 %.
>
> El pasivo es la meta de Emilia: 50 000 dólares dentro de 10 años, con valor actual 27 919,74 al 6 %. Los dos activos son bonos cupón cero que valen hoy lo mismo que el pasivo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-2

La segunda condición no es un detalle. Si la duración de los activos no coincide con la del pasivo, el excedente cruza el cero con pendiente distinta de cero, y un lado del cambio de tasa daña. La tercera tampoco: con igual duración pero menos convexidad, $S''<0$ y el mínimo se vuelve **máximo**; el excedente es negativo a ambos lados (el ejercicio 7 lo pide). El teorema de Redington es una condición suficiente, no necesaria, y solo da una protección **local**: no dice hasta dónde. Esa pregunta se responde en la sección siguiente.

## Inmunización completa

El teorema de Redington asegura el excedente en un vecindario de $i_0$, de tamaño desconocido. Para un pasivo **único** hay una versión que lo asegura para **cualquier** tasa y se demuestra con una desigualdad de convexidad.

**Teorema 12.12** (inmunización completa con un pasivo único). Sea un pasivo $L$ que vence en $t_0$ y activos con pagos $A_j\ge0$ en los plazos $t_j$ (no todos iguales a $t_0$). Si a la tasa $i_0$ 1. $V_A(i_0)=V_L(i_0)=V$, y 2. la duración de Macaulay de los activos es $t_0$, la del pasivo,

entonces $S(i)=V_A(i)-V_L(i)\ge0$ para **todo** $i>-1$, y $S(i)=0$ solo en $i=i_0$.

**Demostración · [Teorema 12.12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-completa).** Sea $r=(1+i_0)/(1+i)>0$ y $w_j=A_j(1+i_0)^{-t_j}/V$, pesos positivos que suman 1 por (1). Entonces

$$
V_A(i)=\sum_jA_j(1+i)^{-t_j}=\sum_jA_j(1+i_0)^{-t_j}\,r^{t_j}=V\sum_jw_j\,r^{t_j},\qquad V_L(i)=L(1+i)^{-t_0}=V\,r^{t_0},
$$

porque $L(1+i_0)^{-t_0}=V$. La condición (2) dice $\sum_jw_jt_j=t_0$. La función $g(x)=r^x=e^{x\ln r}$ es convexa en $x$ para cualquier $r>0$, y estrictamente convexa si $r\ne1$. La **desigualdad de Jensen** ([Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)) para esta media ponderada da

$$
\sum_jw_j\,g(t_j)\ \ge\ g\Bigl(\sum_jw_jt_j\Bigr)=g(t_0)=r^{t_0}.
$$

Multiplicando por $V$, $V_A(i)\ge V_L(i)$ para todo $i>-1$. La igualdad exige $r=1$ (es decir $i=i_0$) o que todos los $t_j$ sean iguales, que se excluyó. $\blacksquare$

∎

Dos cosas llaman la atención. Primero, **no hace falta pedir convexidad**: la tercera condición de Redington queda incluida, porque con un pasivo en un solo punto, los activos con la misma duración pero a los dos lados del pasivo ($t_j<t_0$ y $t_j>t_0$) tienen necesariamente más dispersión. Segundo, **vale para cualquier cambio de tasa plana**, no solo para los pequeños. La cartera de Emilia lo ilustra: con activos a 5 y 20 años, el excedente es positivo en 4 % (316,84), en 8 % (196,42) y hasta en 10 % (625,76).

*Diagrama: **El excedente de la cartera de Emilia.** Barras del excedente en dólares con la tasa plana en 4 %, 5 %, 6 %, 7 %, 8 % y 10 %: $316{,}84$; $70{,}08$; $0{,}00$; $55{,}18$; $196{,}42$ y $625{,}76$. Es cero solo en la tasa de partida y positivo en todas las demás.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-9))

Con varios pasivos, la idea se extiende por pares: se **cubre cada pasivo $L_s$ con su propio par de activos** que lo rodean, con el mismo valor y la misma duración; el excedente total es la suma de excedentes no negativos, y por tanto no es negativo. La cartera resultante es más cara de armar (tiene más flujos de los que parece necesitar), y por eso en la práctica se usan los resultados locales y se rebalancea. La alternativa más estricta es el **casamiento de flujos** (*cash-flow matching*): para cada pasivo, un activo que paga justo ese monto en esa fecha. El excedente es cero para cualquier tasa, sin condiciones, pero rara vez hay activos que calcen exactos.

**Observación 12.13** (la inmunización envejece). La duración de una cartera cambia con el paso del tiempo (cada día que pasa, los plazos son un día más cortos) y con cada cambio de tasa (por la [Proposición 12.4](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-relaciones), parte (d), la duración baja si la tasa sube). La cartera inmunizada hoy deja de estarlo mañana, y por eso se **rebalancea** periódicamente: se recalculan duraciones y convexidades y se compran o venden activos para volver a igualarlas.

## Los límites: tasa plana y desplazamientos paralelos (las curvas de tasas están en Finanzas cuantitativas)

Todo lo anterior descontó cada pago con **la misma tasa**, sea cual fuera su plazo: una **curva plana**. Y los cambios de tasa fueron **paralelos**: todos los plazos se mueven lo mismo. Es lo que permite resumir el riesgo en un solo número, la duración. En la realidad, cada plazo tiene su propia **tasa al contado** (*spot rate*), la **curva de tasas** (*yield curve*), y los plazos cortos y largos se mueven distinto: la curva se **inclina** o se **aplana** (*twist*). El estudio de la curva, sus modelos y sus derivados es de [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html); la medición del riesgo de tasa de una cartera, de [Matemática del riesgo financiero](https://aaramirez.github.io/mate-riesgo-financiero/temario.html). Aquí alcanza con ver que **el teorema falla** si el cambio no es paralelo.

**Ejemplo 12.14** (un giro de la curva y la cartera de Emilia). La tasa al contado es $r(t)=6\,\%+s+\tau\,(t-10)/10$: un desplazamiento paralelo $s$ más un **giro** $\tau$ alrededor del año 10, que deja fija la tasa a 10 años, baja $\tau/2$ en el año 5 y sube $\tau$ en el año 20. Con la cartera de Emilia (bonos a 5 y 20 años): - paralelo $s=+1$ punto, $\tau=0$: excedente $+55{,}18$ dólares, el de siempre; - giro $\tau=+1$ punto, $s=0$: la tasa a 5 años pasa a 5,5 %, a 10 años queda en 6 % y a 20 años sube a 7 %. Excedente **$-1\,148{,}16$** dólares.

Igualar duraciones no bastó: el bono a 5 años gana un poco porque su tasa baja, pero el de 20 años pierde mucho más porque su tasa sube y pesa 20 años por un tercio del valor, y el pasivo (con $t-10=0$) no cambia. En primer orden, $\Delta S\approx-\dfrac{\tau}{10(1+i)}\sum_tt(t-10)(A_t-L_t)v^t=-131\,697\,\tau$ dólares, que con $\tau=0{,}01$ da $-1\,317$.

*Diagrama: **Tres curvas de tasas.** La plana del 6 %, la desplazada en paralelo un punto (7 %) y la girada: 5,5 % a 5 años, 6 % a 10 y 7 % a 20. Con el paralelo, el excedente de la cartera de Emilia es $+55{,}18$ y Redington funciona; con el giro es $-1\,148{,}16$ y falla. Las marcas verticales señalan los plazos de los flujos.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-diagrama-10))

> **Laboratorio interactivo: Contraejemplo de Redington: con un cambio de tasas que no es paralelo, mira el excedente inmunizado volverse negativo**
>
> La cartera es la de Emilia (bonos a 5 y 20 años contra una meta de 50 000 dólares a 10 años). Mueve el desplazamiento paralelo $s$ y el giro $\tau$ de la curva. Arriba, la curva de tasas al contado frente a la plana del 6 %, con marcas en los plazos 5, 10 y 20; abajo, el excedente en función del giro. Con $\tau=0$ el excedente nunca es negativo; con $\tau=+1$ punto es $-1\,148{,}16$.
>
> La tasa al contado a t años es r(t) = 6 % + s + τ·(t − 10)/10: el giro pivota en el año 10 (la tasa del pasivo no se mueve con τ), baja τ/2 en el año 5 y sube τ en el año 20.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#12-lab-4

Hay más límites que el giro:

- **Pagos que dependen de la tasa.** Una hipoteca se paga por adelantado cuando la tasa baja, y un bono rescatable (*callable*) lo rescata el emisor; los flujos cambian con la tasa, y la convexidad puede volverse **negativa**: ni la duración ni la fórmula de este capítulo describen eso, y se usa la **duración efectiva** (*effective duration*), que se calcula repreciando el instrumento con un modelo.
- **Riesgo de crédito y de liquidez.** Un bono puede perder valor sin que cambie la tasa libre de riesgo, y vender un activo para rebalancear cuesta.
- **Los costos de rebalancear.** Rebalancear a menudo es caro; rebalancear poco deja la cartera desprotegida.
- **La duración por tramos.** Para que un giro no sorprenda, los gestores miden la sensibilidad a la tasa de **cada plazo clave** por separado (*key rate durations*, por ejemplo 2, 5, 10 y 30 años) en lugar de una sola duración, y la cartera se cubre en cada tramo. Es la extensión natural, y el tema de Finanzas cuantitativas.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula la duración de Macaulay del plan de ahorro de Emilia (10 pagos anuales de 3 600 dólares, al final de cada año, al 6 %) y su duración modificada.

**Pista.** $D=(Ia)_{\overline{10}|}/a_{\overline{10}|}$, con $(Ia)_{\overline{10}|}=36{,}962408$ y $a_{\overline{10}|}=7{,}360087$ del [cap. 8](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html) y el [cap. 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html).

**Solución.** $D=36{,}962408/7{,}360087=5{,}0220$ años y $D^*=5{,}0220/1{,}06=4{,}7377$. (La duración no depende de los 3 600: el monto se cancela en el cociente.)

**Ejercicio 12.2** ★☆☆. Un cupón cero a 10 años de 1 000 dólares se valora al 6 %. Estima con la duración y con la duración y convexidad el cambio de su precio si la tasa sube a 7 %, y compáralo con el exacto.

**Pista.** $D^*=10/1{,}06$ y $\operatorname{Conv}=10\cdot11/1{,}06^2$. El exacto es $(1{,}06/1{,}07)^{10}-1$.

**Solución.** $D^*=9{,}4340$ y $\operatorname{Conv}=97{,}8996$. Por duración: $-9{,}4340\cdot0{,}01=-9{,}434\,\%$. Con convexidad: $-9{,}434\,\%+\tfrac12\cdot97{,}8996\cdot0{,}0001=-8{,}944\,\%$. Exacto: $(1{,}06/1{,}07)^{10}-1=-8{,}962\,\%$. La convexidad corrige casi todo el error (queda $0{,}018$ puntos), y como la tasa sube, la segunda aproximación sobrestima ([Proposición 12.9](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-error)).

**Ejercicio 12.3** ★★☆. Demuestra que $\operatorname{Conv}\ge(D^2+D)/(1+i)^2$ y que la igualdad vale si y solo si todos los pagos caen en el mismo plazo.

**Pista.** Usa la [Proposición 12.7](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-conv-disp) y la varianza de los plazos con pesos $w_t$.

**Solución.** De [(12.6)](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#eq:mf12-conv-var), $\operatorname{Conv}=\bigl(D^2+D+\operatorname{Var}_w(t)\bigr)/(1+i)^2$ con $\operatorname{Var}_w(t)\ge0$, y la varianza es cero exactamente cuando todos los $t$ con peso positivo son iguales, es decir, cuando hay un solo plazo (un cupón cero).

**Ejercicio 12.4** ★★☆. Calcula la duración de una perpetuidad que paga 1 al final de cada año con tasa $i$, y comprueba con la [Proposición 12.4](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-relaciones) que $D$ baja cuando $i$ sube.

**Pista.** $\sum_{t\ge1}tv^t=v/(1-v)^2$ y $\sum_{t\ge1}v^t=v/(1-v)=1/i$.

**Solución.** $\sum tv^t=\dfrac v{(1-v)^2}=\dfrac{(1+i)^{-1}}{i^2/(1+i)^2}=\dfrac{1+i}{i^2}$, y $V=1/i$, así que $D=(1+i)/i=1+1/i$. Decrece con $i$, como dice la parte (d): al 6 %, $17{,}6667$ años; al 12 %, $9{,}3333$.

**Ejercicio 12.5** ★★☆. Emilia prefiere una cartera con dos bonos cupón cero a 4 y a 16 años en lugar de 5 y 20. Halla los pesos, los valores nominales, y el excedente a 5 % y a 8 %. Compáralo con el de la cartera de 5 y 20 años.

**Pista.** Duración: $4w+16(1-w)=10$. Cada valor actual es $w\cdot27\,919{,}74$ y el nominal es el valor actual por $1{,}06^t$.

**Solución.** $w=\tfrac12$: $13\,959{,}87$ dólares de valor actual en cada uno, con nominales $17\,624{,}01$ (a 4 años) y $35\,462{,}98$ (a 16 años). El excedente es $49{,}66$ al 5 % y $145{,}81$ al 8 %, menores que los $70{,}08$ y $196{,}42$ de la cartera 5 y 20: los plazos están menos dispersos, la convexidad de los activos es $129{,}94$ en lugar de $142{,}40$, y el excedente crece más despacio.

**Ejercicio 12.6** ★★★. Demuestra que $\dfrac{dD}{d\delta}=-\operatorname{Var}_w(t)$ derivando directamente los pesos $w_t(\delta)=F_te^{-\delta t}/V(\delta)$.

**Pista.** $D=\sum tw_t$ y $\dfrac{dw_t}{d\delta}=w_t\bigl(-t+D\bigr)$.

**Solución.** $\dfrac{d}{d\delta}\ln w_t=-t-\dfrac{V'}V=-t+D$, así que $\dfrac{dw_t}{d\delta}=w_t(D-t)$. Entonces $\dfrac{dD}{d\delta}=\sum tw_t(D-t)=D\sum tw_t-\sum t^2w_t=D^2-E_w(t^2)=-\operatorname{Var}_w(t)$.

**Ejercicio 12.7** ★★★. Demuestra que si $V_A=V_L$ y $V_A'=V_L'$ en $i_0$ pero $V_A''<V_L''$, entonces $S$ tiene un máximo local estricto en $i_0$ y $S(i)<0$ cerca de $i_0$. Da un ejemplo: un pasivo con pagos de igual valor actual en los años 1 y 19, y un activo que es un cupón cero a 10 años.

**Pista.** El mismo desarrollo de Taylor del [Teorema 12.10](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-redington) con $S''(i_0)<0$. Para el ejemplo, la desigualdad de Jensen de la [Teorema 12.12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html#mf12-completa) con los papeles cambiados.

**Solución.** Si $S(i_0)=S'(i_0)=0$ y $S''(i_0)<0$, entonces $S(i)=(i-i_0)^2\bigl(\tfrac12S''(i_0)+o(1)\bigr)<0$ cerca de $i_0$, y $i_0$ es un máximo local estricto. En el ejemplo, los pesos del pasivo son $\tfrac12$ y $\tfrac12$ en $t=1$ y $t=19$, con duración $\tfrac12\cdot1+\tfrac12\cdot19=10$, la del activo. Con $r=(1+i_0)/(1+i)$ y $V$ el valor común, $V_L(i)=V\bigl(\tfrac12r+\tfrac12r^{19}\bigr)\ge V\,r^{10}=V_A(i)$ por Jensen, con desigualdad estricta si $r\ne1$: el excedente es negativo para toda tasa distinta de $i_0$. El activo está menos disperso que el pasivo, y por eso pierde.

**Ejercicio 12.8** ★★★. Con $r(t)=6\,\%+\tau(t-10)/10$ y la cartera de Emilia, demuestra que el cambio del excedente es, en primer orden, $\Delta S\approx-\dfrac{\tau}{10(1+i)}\sum_tt(t-10)\bigl(A_t-L_t\bigr)v^t$, donde $A_t$ son los pagos de los activos y $L_t$ los del pasivo, y calcúlalo.

**Pista.** $\partial V_t/\partial r_t=-t\,F_t(1+r_t)^{-t-1}$ para el pago al plazo $t$. El pasivo tiene $t-10=0$.

**Solución.** El valor del pago en $t$ cambia $\Delta V_t\approx-tF_tv^t\,\Delta r_t/(1+i)$ y $\Delta r_t=\tau(t-10)/10$. Sumando sobre activos y restando los pasivos sale la fórmula. Solo cuentan los activos (el pasivo tiene $t-10=0$): $5\cdot(-5)\cdot18\,613{,}16+20\cdot10\cdot9\,306{,}58=1\,395\,987$, y $\Delta S\approx-\dfrac{\tau}{10\cdot1{,}06}\cdot1\,395\,987=-131\,697\,\tau$, que con $\tau=0{,}01$ es $-1\,317$ (el exacto, $-1\,148{,}16$, difiere por los términos de segundo orden).

## Con la IA

### Prompt para la IA: Revisa mi duración

```
Te voy a pasar los pagos de un bono (cupón, plazo, rendimiento y frecuencia) y mi cálculo de la duración de Macaulay, la modificada y la convexidad. Revisa que use los valores actuales como pesos, que el plazo esté en años, que divida la modificada entre $1+j$ con $j$ el rendimiento por período y que la convexidad tenga las unidades correctas. Señala el primer error sin darme el resultado.
```

### Prompt para la IA: ¿Está inmunizado?

```
Dame tres balances sencillos (un pasivo y dos activos cupón cero, con montos y plazos) y para cada uno pídeme que diga, sin calcular la curva completa, si cumple las tres condiciones de Redington. Después dime en cuáles el excedente es negativo ante un giro de la curva, y corrígeme con la fórmula de primer orden.
```

## La idea clave

La derivada del valor actual respecto de la tasa, dividida por el valor, es la duración modificada: cuánto cambia el valor, en porcentaje, por unidad de tasa. La duración de Macaulay es el plazo medio ponderado por valor actual, y la segunda derivada es la convexidad, que mide la dispersión de los plazos. Con las dos se aproxima el precio de un bono con un error que se calcula. Un balance con activos y pasivos del mismo valor y la misma duración, y activos más convexos, tiene un excedente que no baja de cero ante un cambio pequeño de la tasa (Redington); y con un pasivo único y activos a los dos lados, ante cualquier cambio de la tasa plana. El resultado depende de la tasa plana y de los cambios paralelos: un giro de la curva puede dañar el balance inmunizado. **La duración es la elasticidad del valor respecto a la tasa, y casar duraciones protege contra cambios pequeños.**

## Pruébate

### Pruébate

- **¿Qué es la duración modificada de un flujo?**
  Respuesta: $D^*=-V'(i)/V(i)$, el cambio relativo del valor por unidad de tasa.
- **¿Cómo se relacionan la duración de Macaulay y la modificada?**
  Respuesta: $D^*=D/(1+i)$, con $i$ el rendimiento por período del instrumento.
- **¿Cuál es la duración de un cupón cero a 10 años?**
  Respuesta: 10 años, igual a su plazo; la de un bono con cupones es menor que su plazo.
- **¿Por qué la aproximación por duración siempre subestima el precio?**
  Respuesta: Porque el valor es convexo en la tasa y la recta tangente queda por debajo de la curva.
- **¿Cuáles son las tres condiciones de Redington?**
  Respuesta: Igual valor actual, igual duración y mayor convexidad de los activos que de los pasivos.
- **¿Qué más dice la inmunización completa que la de Redington?**
  Respuesta: Que con un pasivo único y activos a ambos lados, el excedente es no negativo para todas las tasas, no solo cerca de la actual.
- **¿Qué cambio de la curva no protege la inmunización de Redington?**
  Respuesta: Un cambio no paralelo, como un giro: los plazos largos y cortos se mueven distinto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue lo que descubrió Frederick Macaulay en 1938 con la «duración» y por qué lo midió en años?
   Pista: busca «Macaulay duration 1938 Some theoretical problems suggested by the movements of interest rates».
2. ¿Cuántos contratos de futuros de bonos hacen falta para cubrir una cartera, y cómo sale esa razón de cobertura de los DV01 de la cartera y del futuro?
   Pista: busca «DV01 PV01 hedge ratio bond futures».
3. ¿Qué es la **duración de spread** (*spread duration*) y por qué un bono corporativo puede perder valor aunque la tasa libre de riesgo no se mueva?
   Pista: busca «spread duration credit spread DV01 corporate bond».
4. ¿Cómo se calcula la duración efectiva repreciando el instrumento con un modelo de prepago, con choques de tasa hacia arriba y hacia abajo?
   Pista: busca «effective duration formula prepayment model option-adjusted».
5. ¿Qué escenarios de choque de tasa prescribe el Comité de Basilea para medir el IRRBB y qué mide el cambio en el valor económico del capital (*economic value of equity*)?
   Pista: busca «Basel IRRBB prescribed interest rate shock scenarios EVE».

## Para saber más

### Para saber más

- [Bond duration](https://en.wikipedia.org/wiki/Bond_duration) · la duración de Macaulay, la modificada y su historia, en inglés
- [Convexity (finance)](https://en.wikipedia.org/wiki/Convexity_(finance)) · la convexidad de un bono y de una cartera, en inglés
- [Immunization (finance)](https://en.wikipedia.org/wiki/Immunization_(finance)) · la inmunización de Redington y sus variantes, en inglés
- [Key rate duration](https://en.wikipedia.org/wiki/Key_rate_duration) · la sensibilidad a cada plazo de la curva, en inglés
- [QuantLib](https://www.quantlib.org/) · la biblioteca de código abierto que calcula duración y convexidad de bonos, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · las funciones pv, npv y pmt de la práctica, en inglés
