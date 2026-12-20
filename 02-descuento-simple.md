---
titulo: "Descuento simple y equivalencia de capitales"
curso: "Matemática financiera"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Descuento simple y equivalencia de capitales

*Una factura que se cobra dentro de tres meses se puede vender hoy a un banco por menos de lo que vale: la diferencia es el descuento. Hay dos maneras de calcularlo. El **descuento racional** es el interés simple sobre lo que se recibe hoy, y el **descuento comercial**, el que usan los bancos, es un porcentaje del valor que aparece escrito en el documento. Este capítulo las compara con las facturas de Emilia, demuestra que una tasa de descuento solo equivale a una tasa de interés para un plazo dado, y descubre por qué el descuento comercial deja de tener sentido cuando el plazo es largo: a la tasa del 18 % el documento llega a valer cero a los 2 000 días. Después se sustituyen varios pagarés por uno solo, con el vencimiento común y con el vencimiento medio, que resulta ser un promedio ponderado exacto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html) se llevó dinero hacia el futuro con $a(t)=1+it$ y de vuelta con $1/(1+it)$. Esta vez la pregunta nace del lado de quien tiene un cobro pendiente y necesita el dinero antes. Cobrar hoy un documento que vence después es descontarlo, y los bancos tienen una regla propia para calcular cuánto se queda cada uno.

**Observación 2.1** (Las finanzas de Emilia). Emilia Tobar, la diseñadora independiente del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), ya devolvió su crédito puente. Un cliente le debe **4 000 dólares** por un proyecto, en una factura que vence en **90 días**, pero ella necesita el dinero hoy. **Banco Ejemplo** se la descuenta al **18 %** anual, con año de 360 días. Más adelante, el mismo cliente le entrega tres **pagarés** (*promissory notes*, promesas escritas de pagar una suma en una fecha) que ella quiere cambiar por uno solo. Las cifras y los personajes son ficticios.

## Descontar: cobrar hoy un capital que vence después

> **Imagínalo así.** Es como vender un boleto de concierto de la semana próxima: quien lo compra te paga menos de lo que vale, porque se queda esperando hasta el día del concierto, y esa espera la cobra. Tú recibes dinero ahora; él recibe el valor completo después.

Descontar un documento es cambiarlo antes de su fecha de **vencimiento** (*maturity*, el día en que se cobra) por una suma menor, que el comprador cobra a cambio de esperar. Los términos son estos. El **valor nominal** (*face value*), $N$, es la cantidad escrita en el documento, la que se cobrará al vencimiento. El **valor descontado** o **valor efectivo** (*discounted value*), $V$, es lo que se paga hoy por él. El **descuento** (*discount*) es la diferencia, $D=N-V$. Y el **plazo** $t$ es el tiempo, en años, entre hoy y el vencimiento.

La diferencia con el interés del capítulo anterior es de punto de vista: en el interés se conoce el capital de hoy y se calcula el monto futuro; en el descuento se conoce lo futuro y se calcula lo de hoy.

*Diagrama: **Descontar es cambiar un cobro futuro por menos dinero hoy.** Lo que Emilia recibe va hacia arriba. La factura de 4 000 dólares es un cobro prometido a Emilia para dentro de 90 días (barra punteada). Hoy Banco Ejemplo le paga $V=3\,820$ (barra sólida) y, a los 90 días, es el banco quien cobra los 4 000 al cliente. La diferencia, $D=180$, es el descuento.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-1))

> **En la práctica.** **Dónde vive el descuento hoy.** El descuento de facturas y pagarés es el corazón del **factoring** (*factoring*, la compra de facturas) y del «financiamiento de **cuentas por cobrar**» (*accounts receivable*, lo que los clientes deben a la empresa). Las plataformas de factoring en línea y los sistemas de facturación electrónica permiten que una empresa suba una factura y reciba una oferta con la **tasa de descuento** (*discount rate*, el porcentaje que se descuenta por año) y el plazo. Un banco carga en su sistema de tesorería el valor nominal, la fecha de vencimiento y la tasa, y el módulo calcula el valor descontado y el descuento exactamente como en este capítulo. Una hoja de cálculo trae `TASA.DESC` (*DISC*) y `CANTIDAD.RECIBIDA` (*RECEIVED*) para los títulos que se descuentan así.

## Descuento racional y descuento comercial

Hay dos formas de decidir cuánto vale hoy el documento, y las dos se llaman «descuento simple».

**Definición 2.2** (descuento racional). En el **descuento racional** (*true discount*, o matemático) el valor descontado es el capital que, invertido hoy a interés simple con la tasa $i$, produce $N$ en el plazo $t$:

$$
V_r=\frac{N}{1+i\,t},\qquad D_r=N-V_r=\frac{N\,i\,t}{1+i\,t}=V_r\,i\,t.\tag{2.1}
$$

El descuento es el interés simple de $V_r$ durante el plazo.

Es el valor actual del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html): el interés se calcula sobre lo que se recibe.

**Definición 2.3** (descuento comercial). En el **descuento comercial** o **bancario** (*bank discount*) se aplica una **tasa de descuento** $d$ sobre el valor nominal $N$ durante el plazo $t$:

$$
D_c=N\,d\,t,\qquad V_c=N-D_c=N\,(1-d\,t).\tag{2.2}
$$

El factor $1-dt$ lleva un dólar que vence en $t$ al presente y se escribe $a^{-1}(t)=1-dt$.

Aquí el porcentaje se cobra sobre el nominal, y en el momento de la operación (por adelantado). Es lo que hacen los bancos con facturas, pagarés y letras.

**Ejemplo 2.4** (la factura de Emilia). $N=4\,000$, $t=90/360=0{,}25$ años, tasa del 18 %.

*Comercial.* $D_c=4\,000\cdot0{,}18\cdot0{,}25=180{,}00$ y $V_c=3\,820{,}00$. Emilia recibe $3\,820$.

*Racional.* $V_r=\dfrac{4\,000}{1+0{,}18\cdot0{,}25}=\dfrac{4\,000}{1{,}045}=3\,827{,}75$ y $D_r=172{,}25$. Emilia recibiría $3\,827{,}75$.

Con la misma tasa del 18 % y el mismo plazo, el descuento comercial cobra 7,75 dólares más.

*Diagrama: **Dos maneras de aplicar el 18 %.** Izquierda: el comercial cobra el 18 % sobre el nominal, $D_c=N\,d\,t=180$. Derecha: el racional lo cobra sobre lo que Emilia recibe, $D_r=V\,i\,t=172{,}25$. Una base más grande da un descuento más grande.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-2))

La brecha entre los dos tiene una forma exacta.

**Proposición 2.5** (comercial frente a racional). Con la misma tasa $r$ ($d=i=r$) y el mismo plazo, (a) $D_c=D_r(1+rt)$, así que $D_c>D_r$ y $V_c<V_r$; (b) $D_c-D_r=\dfrac{D_c\,D_r}{N}$.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-comparacion).** (a) $D_c=Nrt$ y $D_r=\dfrac{Nrt}{1+rt}$, de donde $D_c=D_r(1+rt)$. Como $rt>0$, $D_c>D_r$, y como $V=N-D$, $V_c<V_r$. (b) $D_c-D_r=D_r\,rt$ por (a), y $D_c\,D_r/N=Nrt\cdot D_r/N=D_r\,rt$. $\blacksquare$

∎

Con los datos de Emilia, $D_c-D_r=7{,}75=180\cdot172{,}25/4\,000$. Para un plazo corto casi no se nota; la diferencia crece con el plazo, como muestra la figura, y la sección 4 explica a dónde conduce.

*Diagrama: **El descuento frente al plazo.** Sobre 4 000 al 18 %, el comercial es una recta, $D_c=Ndt$, y el racional una curva **cóncava** (*concave*, se curva hacia abajo) que queda por debajo: $180$ contra $172{,}25$ a los 90 días, $720$ contra $610{,}17$ a los 360.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-3))

> **Laboratorio interactivo: Mueve el plazo y la tasa y compara el descuento racional con el comercial hasta ver el valor descontado comercial volverse negativo**
>
> Valor nominal, tasa y plazo en días. La gráfica muestra el valor descontado comercial (recta naranja) y el racional (curva azul) en función del plazo, con la zona negativa sombreada. Con los datos de Emilia (4 000, 18 %, 90 días) la lectura da $D_c=180{,}00$, $V_c=3\,820{,}00$, $D_r=172{,}25$ y $V_r=3\,827{,}75$. Lleva el plazo a la derecha: la recta cruza el cero y la lectura avisa.
>
> Año comercial de 360 días. Lleva el plazo hacia la derecha hasta que la recta cruce el cero; sube la tasa y mira acercarse ese cruce.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-1

## Equivalencia entre la tasa de interés y la tasa de descuento simple

Dos tasas son equivalentes si, para el mismo plazo, dan el mismo valor descontado. Eso permite comparar la oferta de un banco que habla de «tasa de descuento» con la de otro que habla de «tasa de interés».

**Definición 2.6** (tasas equivalentes). Una tasa de descuento comercial $d$ y una tasa de interés simple $i$ son **equivalentes para el plazo** $t$ (*equivalent rates*) si $N(1-dt)=\dfrac{N}{1+it}$, es decir, si la operación de descontar $N$ con $d$ deja la misma cantidad que la de descontarlo racionalmente con $i$.

**Teorema 2.7** (equivalencia entre d e i). Si $dt<1$, las tasas $d$ e $i$ son equivalentes para el plazo $t$ si y solo si

$$
i=\frac{d}{1-d\,t}\qquad\Longleftrightarrow\qquad d=\frac{i}{1+i\,t}.\tag{2.3}
$$

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-equiv-formula).** La igualdad $N(1-dt)=N/(1+it)$ equivale a $(1-dt)(1+it)=1$. Se desarrolla: $1+it-dt-d\,i\,t^2=1$, o sea $t\,(i-d-d\,i\,t)=0$. Como $t>0$, $i-d-d\,i\,t=0$, es decir, $i(1-dt)=d$, y de ahí $i=d/(1-dt)$ (posible porque $1-dt>0$). Despejando $d$ de la misma ecuación, $d(1+it)=i$. $\blacksquare$

∎

**Ejemplo 2.8** (la tasa de interés equivalente al 18 %). Con $d=0{,}18$: a 90 días, $t=0{,}25$ y $i=\dfrac{0{,}18}{1-0{,}045}=18{,}8482$ %; a 360 días, $t=1$ y $i=\dfrac{0{,}18}{0{,}82}=21{,}9512$ %. Comprobación para la factura de Emilia: con $i=18{,}8482$ %, $V=4\,000/(1+0{,}188482\cdot0{,}25)=3\,820$, igual que $4\,000\cdot(1-0{,}045)$. Es decir: cuando Banco Ejemplo dice «18 % de descuento a 90 días», le cobra a Emilia, en términos de interés, el $18{,}85$ %.

*Diagrama: **De la tasa de descuento a la de interés, y de vuelta.** Con el mismo plazo y el mismo valor descontado, $i=d/(1-dt)$ y $d=i/(1+it)$. Abajo, la tasa de interés simple equivalente al 18 % de descuento para cinco plazos: no es un número, es una función del plazo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-4))

> **Laboratorio interactivo: Tasa de interés equivalente: mueve el plazo y mira subir la tasa de interés que equivale a una misma tasa de descuento comercial**
>
> Elige la tasa de descuento (18 % al abrir) y mueve el plazo. La curva es $i(t)=d/(1-dt)$: con 90 días da $18{,}8482$ %; con 360, $21{,}9512$ %. Los botones llevan el plazo a 90, 360 y 1 000 días. Mira cómo la curva se va hacia arriba al acercarse a $1/d$ y qué dice la lectura si se pasa.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-3

### Práctica (en la terminal): La tasa de interés equivalente a una tasa de descuento, para varios plazos

Vas a programar la fórmula $i=d/(1-dt)$ del [Teorema 2.7](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-equiv-formula) y a graficarla. Trabaja en la carpeta `matematica-financiera` del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con el entorno activado:

```
# Windows
cd $HOME\matematica-financiera
.venv\Scripts\activate

# macOS y Linux
cd ~/matematica-financiera
source .venv/bin/activate
```

1. Guarda este programa como `descuento_equivalente.py` dentro de `matematica-financiera`:

```
"""Tasa de interés simple equivalente a una tasa de descuento comercial, según el plazo.

Uso: python descuento_equivalente.py
"""
import matplotlib.pyplot as plt
import numpy as np

d = 0.18           # tasa de descuento comercial anual (año de 360 días)
N = 4000.0         # valor nominal de la factura de Emilia

def i_equivalente(d, dias):
    """Interés simple i con N / (1 + i t) = N (1 - d t); no existe si d t >= 1."""
    t = dias / 360
    return d / (1 - d * t) if d * t < 1 - 1e-9 else np.nan

for dias in (30, 90, 180, 360, 720, 1000, 1900, 2000):
    t = dias / 360
    i = i_equivalente(d, dias)
    v_com = N * (1 - d * t)
    print(f"{dias:5d} días: i = {100 * i:9.4f} %   V comercial = {v_com:9.2f}   V racional con ese i = {N / (1 + i * t):9.2f}")

dias = np.arange(1, 2000, 5)
i = np.array([i_equivalente(d, x) for x in dias])
plt.figure(figsize=(7, 4.2))
plt.plot(dias, 100 * i, label="i equivalente")
plt.axhline(100 * d, color="gray", linestyle="--", label="d = 18 %")
plt.axvline(360 / d, color="tab:red", linestyle=":", label="1/d = 2 000 días")
plt.ylim(0, 100)
plt.xlabel("plazo en días")
plt.ylabel("tasa de interés simple equivalente (%)")
plt.legend()
plt.tight_layout()
plt.savefig("descuento_equivalente.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python descuento_equivalente.py
```

3. Mira la terminal y la figura `descuento_equivalente.png`.

**Qué observar:** la tasa equivalente depende del plazo: $18{,}2741$ % a 30 días, $18{,}8482$ % a 90, $21{,}9512$ % a 360, $36$ % a 1 000 y $360$ % a 1 900. Las dos columnas de valores coinciden en cada fila (el valor comercial con $d$ y el racional con esa $i$): esa es la definición de equivalencia. A los 2 000 días el programa imprime `nan`: ya no existe tasa de interés equivalente, y la curva de la figura sube hasta salirse del dibujo. La sección siguiente explica por qué.

## Por qué el descuento comercial no es consistente para plazos largos

La fórmula $V_c=N(1-dt)$ es lineal en $t$, y una recta que baja termina cruzando el cero. Eso tiene consecuencias.

**Proposición 2.9** (los defectos del descuento comercial). Sea $d>0$. (a) $V_c(t)=N(1-dt)$ se anula en $t=1/d$ y es negativo para $t>1/d$. (b) La tasa de interés equivalente $i(t)=d/(1-dt)$ es estrictamente creciente en $(0,1/d)$ y $i(t)\to\infty$ cuando $t\to1/d$. (c) Descontar en dos pasos no es descontar en uno: $N(1-dt_1)(1-dt_2)-N\bigl(1-d(t_1+t_2)\bigr)=N\,d^2t_1t_2>0$.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-inconsistente).** (a) $1-dt=0$ si y solo si $t=1/d$, y es negativo después. (b) La derivada es $i'(t)=\dfrac{d^2}{(1-dt)^2}>0$, y el denominador $1-dt$ tiende a 0 desde arriba, así que $i(t)\to+\infty$. (c) Se desarrolla el producto: $(1-dt_1)(1-dt_2)=1-d(t_1+t_2)+d^2t_1t_2$. $\blacksquare$

∎

La parte (a) tiene una lectura clara. A la tasa del 18 % el valor descontado de cualquier documento es cero a los $1/0{,}18=5{,}56$ años, es decir, 2 000 días de 360. Un banco descontando una factura a seis años «pagaría» un valor negativo: tendría que ser el vendedor quien le pague por llevársela. Ningún documento real se descuenta así, y esa es la razón de fondo para que el descuento comercial se use solo para plazos cortos, de pocos meses.

*Diagrama: **Dos maneras de bajar hacia cero.** El valor descontado de 4 000 al 18 %: la recta comercial llega a 0 a los 2 000 días y después es negativa; la curva racional baja siempre y nunca toca el cero (a los 2 600 días vale todavía $1\,739{,}13$).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-5))

La parte (b) dice que la tasa de interés equivalente se dispara. A los 1 000 días, un 18 % de descuento equivale a un 36 % de interés; a los 1 900, a un 360 %. Si el plazo es largo, «18 %» deja de ser un precio razonable del dinero.

*Diagrama: **La tasa de interés equivalente a un 18 % de descuento.** Sube de $18{,}27$ % a los 30 días a $21{,}95$ % a los 360, $36$ % a los 1 000 y sin límite al acercarse a los 2 000 días, el plazo $1/d$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-6))

La parte (c) es un defecto de coherencia. Una factura de 4 000 a 180 días vale 3 640 hoy si se descuenta de una sola vez, pero si el banco la descuenta 90 días y la recompra, y vuelve a descontarla otros 90, resulta 3 648,10. El descuento racional se equivoca en sentido contrario: 3 669,72 en un paso y 3 662,92 en dos. Con el interés compuesto del [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html), las dos maneras darán lo mismo.

*Diagrama: **Un paso de 180 días frente a dos de 90.** Arriba, con descuento comercial al 18 %: $3\,640{,}00$ en un paso y $3\,648{,}10$ en dos. Abajo, con racional: $3\,669{,}72$ y $3\,662{,}92$. Ningún descuento simple se «compone».* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-7))

> **En la práctica.** **Plazos cortos y tasas de interés.** Por eso los descuentos comerciales reales son de plazos de 30 a 180 días, y los bancos, y en muchos países las normas de protección al consumidor, suelen exigir informar un costo anualizado equivalente, para que el cliente compare un descuento de facturas con un préstamo de interés. En un simulador de factoring, el campo «tasa de descuento» y el campo «costo financiero anualizado» son d e i del teorema [Teorema 2.7](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-equiv-formula).

## Sustituir varios capitales por uno: vencimiento común

Cuando hay varios documentos, a menudo se quiere cambiarlos por uno solo, con una fecha que conviene a las dos partes. Es el mismo trabajo de la ecuación de valor del [cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html), con una regla de descuento en lugar del interés.

**Definición 2.10** (vencimiento común). Dados los capitales $N_1,\dots,N_n$ con vencimientos $t_1,\dots,t_n$ (en años desde hoy), el **vencimiento común** (*common due date*) es el vencimiento $t$ de un único capital $N$ que, descontado hoy con la misma regla, vale lo mismo que los $n$ juntos. A descuento comercial con tasa $d$, la fecha focal es hoy y

$$
N\,(1-dt)=\sum_kN_k\,(1-dt_k)\qquad\Longrightarrow\qquad N=\frac{\sum_kN_k\,(1-dt_k)}{1-dt}.\tag{2.4}
$$

La fecha focal es hoy, que es cuando el banco paga. El [teorema del cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html) advierte que con otra fecha focal la respuesta cambiaría; aquí la fecha de comparación es la del descuento.

**Ejemplo 2.11** (los tres pagarés). El cliente de Emilia le entrega tres pagarés: 1 000 a 30 días, 2 000 a 60 y 3 000 a 90. Ella los quiere cambiar por uno solo con vencimiento a los 75 días, descontados con el 18 % comercial (año de 360 días).

*Valor descontado hoy de cada uno.* $1\,000(1-0{,}18\cdot\frac{30}{360})=985{,}00$; $2\,000(1-0{,}18\cdot\frac{60}{360})=1\,940{,}00$; $3\,000(1-0{,}18\cdot\frac{90}{360})=2\,865{,}00$. En total, $5\,790{,}00$.

*Nominal único.* A los 75 días el factor es $1-0{,}18\cdot\frac{75}{360}=0{,}9625$, y $N=5\,790/0{,}9625=6\,015{,}58$.

Con descuento racional (al 18 %) los tres valen $5\,797{,}78$ y el nominal a 75 días es $5\,797{,}78\cdot1{,}0375=6\,015{,}20$.

El nominal único, $6\,015{,}58$, supera la suma de los tres, $6\,000$, porque vence más tarde que el promedio de los otros.

*Diagrama: **Tres pagarés por uno.** Los tres pagarés (azul) valen hoy $985$; $1\,940$ y $2\,865$, en total $5\,790$. El pagaré único a los 75 días (naranja) tiene el mismo valor descontado hoy cuando su nominal es $6\,015{,}58$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-8))

> **Laboratorio interactivo: Reemplaza tres pagarés por uno solo: arrastra la fecha y mira el monto equivalente**
>
> Los tres pagarés de 1 000, 2 000 y 3 000 a 30, 60 y 90 días son fijos. Arrastra la flecha verde por la línea de tiempo (o usa el deslizador) y la página calcula el nominal del pagaré único con la regla que elijas. A los 75 días, con descuento comercial al 18 %, la lectura da $6\,015{,}58$. La marca naranja es el vencimiento medio, el tema de la última sección.
>
> Arrastra el pagaré único (flecha verde) por la línea de tiempo, o usa el deslizador. La marca naranja es el vencimiento medio: ahí el pagaré único vale lo mismo que la suma, 6 000.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-2

## Vencimiento medio

Si en vez de elegir el vencimiento se elige el nominal, el problema es otro: ¿en qué fecha puede pagarse, de una sola vez, la suma de todos los capitales?

**Definición 2.12** (vencimiento medio). El **vencimiento medio** (*equated time*) de los capitales $N_1,\dots,N_n$ con vencimientos $t_1,\dots,t_n$ es la fecha $\bar t$ en que un único capital igual a la suma $\sum N_k$ vale hoy lo mismo que los $n$ capitales.

**Teorema 2.13** (el vencimiento medio comercial es el promedio ponderado). Con descuento comercial a cualquier tasa $d>0$, el vencimiento medio es

$$
\bar t=\frac{\sum_kN_k\,t_k}{\sum_kN_k},\tag{2.5}
$$

el promedio de los vencimientos ponderado por los nominales, y no depende de $d$.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-medio-teo).** Sea $S=\sum N_k$. La condición es $S\,(1-d\bar t)=\sum_kN_k(1-dt_k)$. El lado derecho vale $S-d\sum N_kt_k$ y el izquierdo, $S-dS\bar t$. Cancelando $S$ y dividiendo por $-d\ne0$ queda $S\bar t=\sum N_kt_k$. $\blacksquare$

∎

La demostración muestra por qué no depende de $d$: la tasa se cancela porque el descuento comercial es lineal en $t$.

**Ejemplo 2.14** (el vencimiento medio de los tres pagarés). $\bar t=\dfrac{1\,000\cdot30+2\,000\cdot60+3\,000\cdot90}{6\,000}=\dfrac{420\,000}{6\,000}=70$ días. Comprobación al 18 %: $6\,000\,(1-0{,}18\cdot\frac{70}{360})=5\,790=985+1\,940+2\,865$.

Este promedio ponderado es el mismo que apareció en el [teorema del cap. 1](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html): allí era la fecha del pago único para que la ecuación a interés simple diera lo mismo en cualquier fecha focal. Es también el **centro de masa** (*center of mass*, el punto de equilibrio) de los pagos, como la esperanza de una variable aleatoria con probabilidades proporcionales a los nominales ([Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)).

*Diagrama: **El vencimiento medio como punto de equilibrio.** Tres pesos de 1 000, 2 000 y 3 000 en los días 30, 60 y 90 de una regla: se equilibra en 70 días, el cociente 420 000 / 6 000.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-9))

Con el descuento racional el promedio ya no es exacto.

**Proposición 2.15** (vencimiento medio racional). Con descuento racional a la tasa $i$, el vencimiento medio $\bar t_r$ cumple $\dfrac{S}{1+i\bar t_r}=\sum_k\dfrac{N_k}{1+it_k}$, y $\bar t_r\le\bar t$: es menor o igual que el promedio ponderado, con igualdad si y solo si todos los vencimientos coinciden.

**Demostración · [Proposición 2.15](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-medio-racional).** La función $\varphi(t)=1/(1+it)$ es continua, estrictamente decreciente y estrictamente **convexa** (*convex*, se curva hacia arriba) para $t\ge0$, porque $\varphi''(t)=2i^2/(1+it)^3>0$; además $\varphi$ lleva $[0,\infty)$ sobre $(0,1]$, de modo que es una biyección. Con los pesos $w_k=N_k/S$, el número $\sum_kw_k\varphi(t_k)$ es un promedio de valores de $(0,1]$, así que está en $(0,1]$ y existe un único $\bar t_r\ge0$ con $\varphi(\bar t_r)=\sum_kw_k\varphi(t_k)$: el vencimiento medio racional existe. Ahora, la **desigualdad de Jensen** (*Jensen's inequality*; [Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)) da $\sum_kw_k\,\varphi(t_k)\ge\varphi(\sum_kw_kt_k)=\varphi(\bar t)$, con igualdad solo si todos los $t_k$ coinciden. El lado izquierdo es $\varphi(\bar t_r)$ por definición, así que $\varphi(\bar t_r)\ge\varphi(\bar t)$, y como $\varphi$ es decreciente, $\bar t_r\le\bar t$. $\blacksquare$

∎

Con los tres pagarés al 18 %, $\bar t_r=69{,}76$ días contra el promedio exacto de 70: una diferencia de un cuarto de día. Por eso en la práctica se usa el promedio ponderado como aproximación, y se calcula la fecha exacta solo cuando el contrato lo pide.

*Diagrama: **Qué regla usar según lo que se pregunta.** Un solo capital se descuenta con la regla comercial (la del banco) o con la racional (el valor actual puro). Varios capitales se sustituyen por uno: si fijas la fecha, el vencimiento común da el nominal; si fijas el nominal igual a la suma, el vencimiento medio da la fecha. En todos los casos conviene comprobar que $dt<1$.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-diagrama-10))

> **Laboratorio interactivo: Vencimiento medio paso a paso: pondera cada fecha por su monto y mira dónde cae la fecha única**
>
> Tres pagarés con nominales y fechas que puedes cambiar. «Siguiente paso» pondera cada fecha por su nominal, suma y divide. La regla muestra el punto de equilibrio. La lectura comprueba que con descuento comercial los tres pagarés valen lo mismo que uno de la suma en $\bar t$, y calcula también el vencimiento medio racional exacto. Con los valores iniciales sale 70 días y, con descuento racional, $69{,}7568$.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#02-lab-4

> **En la práctica.** **Un vencimiento medio en la tesorería.** Una empresa con varias cuentas por pagar, o un banco con muchas facturas descontadas de un mismo cliente, resume la cartera con su vencimiento medio, el promedio de plazos ponderado por los montos: es un indicador del plazo medio de cobro. En una hoja de cálculo basta `SUMAPRODUCTO` de montos por días, dividido entre `SUMA` de montos; en NumPy, `numpy.average(dias, weights=montos)`. Un banco compara ese plazo con el de sus depósitos para calzar activos y pasivos, una idea que el [cap. 12](https://aaramirez.github.io/mate-matematica-financiera/12-duracion-e-inmunizacion.html) llevará a la duración.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Un documento de 6 000 dólares vence en 120 días. Calcula el descuento y el valor descontado con descuento comercial al 15 % y con descuento racional al 15 % (año de 360).

**Pista.** Comercial: $D=Ndt$. Racional: $V=N/(1+it)$.

**Solución.** Comercial: $D_c=6\,000\cdot0{,}15\cdot\frac13=300{,}00$, $V_c=5\,700{,}00$. Racional: $V_r=6\,000/1{,}05=5\,714{,}29$, $D_r=285{,}71$. La diferencia $14{,}29=300\cdot285{,}71/6\,000$.

**Ejercicio 2.2** ★☆☆. Emilia descuenta una factura de 2 500 dólares a 60 días con el 21 % comercial (año de 360). ¿Cuánto recibe y cuánto cobra el banco?

**Pista.** $D=Ndt$ con $t=60/360$.

**Solución.** $D=2\,500\cdot0{,}21/6=87{,}50$ y recibe $2\,412{,}50$.

**Ejercicio 2.3** ★★☆. ¿Qué tasa de interés simple es equivalente a un descuento comercial del 12 % a 270 días (año de 360)?

**Pista.** $t=0{,}75$ y $i=d/(1-dt)$.

**Solución.** $i=\dfrac{0{,}12}{1-0{,}09}=\dfrac{0{,}12}{0{,}91}=13{,}1868$ %. Comprobación: $N(1-0{,}09)=0{,}91N$ y $N/(1+0{,}131868\cdot0{,}75)=N/1{,}0989=0{,}91N$.

**Ejercicio 2.4** ★★☆. Un banco descuenta al 24 %. ¿A qué plazo el valor descontado comercial es el 20 % del nominal? ¿Qué tasa de interés equivale ahí?

**Pista.** Resuelve $1-0{,}24\,t=0{,}2$ y usa $i=d/(1-dt)$.

**Solución.** $t=0{,}8/0{,}24=3{,}33$ años, 1 200 días. $i=0{,}24/0{,}2=120$ %. Un 24 % de descuento a ese plazo es un 120 % de interés.

**Ejercicio 2.5** ★★☆. Cambia dos pagarés, 1 500 a 45 días y 2 500 a 75 días, por uno solo con vencimiento a los 60 días, con descuento comercial del 20 % (año de 360). Calcula el nominal.

**Pista.** Usa [(2.4)](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#eq:mf02-comun).

**Solución.** $1\,500(1-0{,}2\cdot\frac{45}{360})+2\,500(1-0{,}2\cdot\frac{75}{360})=1\,462{,}50+2\,395{,}83=3\,858{,}33$. El factor a los 60 días es $1-0{,}2/6=0{,}96667$, y $N=3\,858{,}33/0{,}96667=3\,991{,}38$.

**Ejercicio 2.6** ★★☆. Demuestra que con descuento racional descontar en dos pasos, $t_1$ y luego $t_2$, da menos que descontar en un paso de $t_1+t_2$.

**Pista.** Compara $(1+it_1)(1+it_2)$ con $1+i(t_1+t_2)$.

**Solución.** En dos pasos el valor es $N/((1+it_1)(1+it_2))$ y en uno, $N/(1+i(t_1+t_2))$. Como $(1+it_1)(1+it_2)=1+i(t_1+t_2)+i^2t_1t_2>1+i(t_1+t_2)$, el denominador de dos pasos es mayor y el valor es menor. Con 4 000 a 180 días al 18 %: $3\,662{,}92<3\,669{,}72$.

**Ejercicio 2.7** ★★★. Demuestra que no existen una tasa de descuento comercial $d>0$ y una tasa de interés simple $i$ equivalentes para todos los plazos.

**Pista.** Mira cuánto vale $i$ equivalente a $d$ en $t$ y en $2t$, con la [Proposición 2.9](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#mf02-inconsistente).

**Solución.** Si $i$ fuera equivalente para todo $t$ con $dt<1$, $i=d/(1-dt)$ sería constante en $t$. Pero esa función es estrictamente creciente (derivada $d^2/(1-dt)^2>0$): a 90 días vale 18,85 % y a 360, 21,95 %. Una sola $i$ no sirve para dos plazos distintos.

**Ejercicio 2.8** ★★★. Demuestra que si el único capital $N=\sum N_k$ se sitúa en el vencimiento medio $\bar t$, la fórmula de vencimiento común [(2.4)](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#eq:mf02-comun) devuelve exactamente $N=\sum N_k$, y que en cualquier otra fecha da una cantidad distinta. ¿Más grande o más pequeña si la fecha es posterior?

**Pista.** Sustituye $t=\bar t$ y usa $\sum N_k t_k=S\bar t$.

**Solución.** El numerador de [(2.4)](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html#eq:mf02-comun) es $S-d\sum N_kt_k=S(1-d\bar t)$, así que con $t=\bar t$, $N=S(1-d\bar t)/(1-d\bar t)=S$. Para $t\ne\bar t$ el denominador cambia y el numerador no, así que $N\ne S$: si $t>\bar t$, $1-dt$ es menor y $N=S(1-d\bar t)/(1-dt)>S$ (con los tres pagarés, 6 015,58 contra 6 000 a los 75 días).

## Con la IA

### Prompt para la IA: Mi tasa de descuento

```
Te voy a dar el valor nominal, el plazo y la tasa de descuento de una factura. Calcula el descuento y el valor descontado comercial y racional, y la tasa de interés equivalente. Si el plazo es largo, dime desde qué plazo el valor comercial deja de tener sentido y qué tasa de interés equivalente corresponde. No me des los números hasta que yo diga mi respuesta.
```

### Prompt para la IA: Revisa mi vencimiento medio

```
Te voy a escribir tres o cuatro pagarés con sus nominales y días. Calcula el vencimiento medio con el promedio ponderado y con descuento racional exacto, y explícame por qué no coinciden. Señala si confundí vencimiento común con vencimiento medio.
```

## La idea clave

Descontar es cobrar hoy lo que vence después, y hay dos reglas: el descuento racional, que es el interés simple sobre lo que se recibe, y el comercial, que cobra la tasa $d$ sobre el nominal, $V=N(1-dt)$. A igual tasa, el comercial descuenta más: $D_c=D_r(1+rt)$. Una tasa de descuento equivale a una de interés solo para un plazo, $i=d/(1-dt)$, y esa equivalencia se dispara cuando el plazo se acerca a $1/d$, donde el valor comercial se anula; por eso se usa en plazos cortos. Varios capitales se sustituyen por uno con vencimiento común, y el vencimiento medio comercial es el promedio de las fechas ponderado por los nominales. **Dos tasas son equivalentes si producen el mismo valor, y a interés simple esa equivalencia depende del plazo.**

## Pruébate

### Pruébate

- **¿Cuánto recibe Emilia con descuento comercial y con racional del 18 % por una factura de 4 000 a 90 días?**
  Respuesta: $3\,820{,}00$ con el comercial ($D=180$) y $3\,827{,}75$ con el racional ($D=172{,}25$).
- **¿Cuál descuenta más a igual tasa y por qué?**
  Respuesta: El comercial, porque aplica la tasa sobre el valor nominal, que es mayor que el valor descontado: $D_c=D_r(1+rt)$.
- **¿Qué tasa de interés equivale a un descuento del 18 % a 90 días y a 360 días?**
  Respuesta: $18{,}8482$ % y $21{,}9512$ %: depende del plazo.
- **¿A qué plazo se anula el valor descontado comercial al 18 %?**
  Respuesta: A $1/d=5{,}56$ años, 2 000 días, y después es negativo.
- **¿Por qué el descuento comercial no se «compone»?**
  Respuesta: Porque $(1-dt_1)(1-dt_2)=1-d(t_1+t_2)+d^2t_1t_2$: descontar en dos pasos da un valor distinto del de un paso.
- **¿Cuál es el vencimiento medio de 1 000, 2 000 y 3 000 a 30, 60 y 90 días?**
  Respuesta: 70 días, el promedio ponderado $420\,000/6\,000$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre descontar una letra de cambio con recurso y sin recurso?
   Pista: busca «factoring with recourse and without recourse».
2. ¿Qué es una tasa de descuento «a la par» (*discount basis*) en las letras del tesoro y cómo se convierte a rendimiento?
   Pista: busca «Treasury bill bank discount yield bond equivalent yield».
3. ¿Qué es la deducción por pronto pago «2/10 neto 30» y cuál es su tasa de interés anual equivalente?
   Pista: busca «2/10 net 30 early payment discount annualized cost».
4. ¿Qué es la vida media ponderada (*weighted average life*, WAL) de un préstamo y en qué se parece y en qué se diferencia del vencimiento medio de varios pagarés?
   Pista: busca «weighted average life WAL of a loan».
5. ¿Por qué se llama «matemático» al descuento racional y «bancario» al comercial en distintos países?
   Pista: busca «descuento matemático descuento comercial bancario».

## Para saber más

### Para saber más

- [Discounting](https://en.wikipedia.org/wiki/Discounting) · el descuento como operación inversa del interés, en inglés
- [Bank discount](https://en.wikipedia.org/wiki/Bank_discount) · el descuento bancario y su tasa, en inglés
- [Factoring (finance)](https://en.wikipedia.org/wiki/Factoring_(finance)) · el negocio de comprar facturas con descuento, en inglés
- [Promissory note](https://en.wikipedia.org/wiki/Promissory_note) · el pagaré como documento, en inglés
- [numpy.average](https://numpy.org/doc/stable/reference/generated/numpy.average.html) · el promedio ponderado, en inglés
