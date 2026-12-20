---
titulo: "Interés simple y la función de acumulación"
curso: "Matemática financiera"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interés simple y la función de acumulación

*Un dólar de hoy no vale lo mismo que un dólar de dentro de cuatro meses, y por eso no se pueden sumar ni comparar montos que están en fechas distintas. Este capítulo construye la herramienta que lo resuelve: la **función de acumulación** $a(t)$, que dice en cuánto se convierte una unidad después de $t$ años. Con ella se define el interés simple, $a(t)=1+it$, y se demuestra que es la única forma de ganar el mismo interés en cualquier tramo de igual duración. Se cuentan los días con el año de 365 y con el de 360, se lleva un pago al pasado con el valor actual y se plantea la ecuación de valor. Allí aparece la sorpresa del interés simple: la respuesta depende de la fecha en que se comparan los pagos, y un contraejemplo numérico y un teorema dicen cuándo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toda operación financiera mueve dinero entre fechas distintas: se recibe un préstamo hoy y se devuelve dentro de cuatro meses, se cobra una factura a noventa días, se ahorra para pagar una matrícula. El dinero que está en fechas distintas no se puede sumar directamente, igual que no se suman metros con litros. Este capítulo da la primera herramienta para convertirlos a la misma unidad: una función que lleva el dinero de una fecha a otra.

**Observación 1.1** (Las finanzas de Emilia). **Emilia Tobar**, de 34 años, es diseñadora independiente y clienta de **Banco Ejemplo**. Su hija **Lara** tiene 8 años en 2027. El 1 de marzo de 2027 Emilia necesita dinero para comprar equipo antes de entregar un proyecto grande, y pide un **crédito puente** (*bridge loan*, un préstamo corto que cubre el tiempo hasta un cobro) de 5 000 dólares al 15 % de interés simple anual, que devolverá el 29 de junio de 2027. Este hilo la acompaña en todo el curso, siempre en dólares: del crédito puente pasa a un descuento de facturas, un ahorro para la universidad de Lara, una hipoteca y un bono. Todos los personajes y las cifras son ficticios.

## Capital, tiempo, tasa e interés: los factores de una operación

> **Imagínalo así.** Piensa en alquilar una bicicleta. Pagas un precio por cada día y por cada bicicleta: dos bicicletas durante tres días cuestan seis veces el precio de un día. El interés es el alquiler del dinero: depende de cuánto dinero se presta, durante cuánto tiempo y a qué precio por unidad de tiempo.

En una operación de interés intervienen cuatro cantidades. El **capital** (*principal*), $C$, es el dinero que se presta o se invierte al comienzo. El **tiempo** (*term*), $t$, es lo que dura la operación, medido en años o en fracciones de año. La **tasa de interés** (*interest rate*), $i$, es el precio del dinero por unidad de tiempo: el 15 % anual significa 15 centavos por cada dólar y por cada año. El **interés** (*interest*), $I$, es lo que se paga por el uso del dinero, y el **monto** o **valor final** (*accumulated value*), $M$, es el capital más su interés, lo que se devuelve al final.

**Definición 1.2** (interés y monto). Si se presta un capital $C$ durante $t$ años a la tasa anual $i$ y el interés es proporcional al capital, al tiempo y a la tasa, el **interés** es

$$
I=C\,i\,t\qquad\text{y el monto es}\qquad M=C+I=C\,(1+i\,t).\tag{1.1}
$$

La tasa y el tiempo deben estar en la misma unidad: una tasa anual se multiplica por años, una mensual por meses.

*Diagrama: **Los cuatro factores de una operación.** El 1-3-2027, hoy, Emilia recibe un capital $C=5\,000$ (barra hacia arriba: lo que ella recibe sube y lo que paga baja). Pasan 120 días a la tasa del 15 % anual; el 29-6-2027 paga el monto $M=5\,246{,}58$, que son los 5 000 más un interés $I=246{,}58$. Las dos fórmulas del centro resumen la figura.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-1))

El tiempo es la pieza que más errores causa, porque rara vez viene en años. Un plazo de 120 días es $120/365$ de año, o $120/360$, según la convención (la cuarta sección). Un plazo de seis meses es $6/12=0{,}5$ años. La regla práctica: antes de multiplicar, la unidad de la tasa y la del tiempo tienen que coincidir.

**Ejemplo 1.3** (el crédito puente de Emilia). Del 1-3-2027 al 29-6-2027 pasan 120 días. Con el año de 365 días, $t=120/365$ y

$$
I=5\,000\cdot0{,}15\cdot\tfrac{120}{365}=246{,}58,\qquad M=5\,246{,}58.
$$

Con el año de 360 días, $t=120/360=1/3$ y el interés es $250{,}00$. La diferencia de $3{,}42$ dólares es la razón de la cuarta sección.

> **Laboratorio interactivo: Línea de tiempo: arrastra un capital y la fecha focal y mira cómo cambian su valor final y su valor actual**
>
> Un capital está en una fecha, que arrastras con la flecha azul, y la fecha focal es la línea naranja punteada, que también arrastras (o mueves con los deslizadores). La curva muestra cuánto vale ese capital en cada fecha: una recta hacia adelante y una curva que baja hacia atrás. Con los datos de Emilia (5 000 en el día 0, focal en el día 120) la lectura da $5\,246{,}58$. Mueve primero la fecha del capital hasta pasar la focal y mira cómo el valor final se convierte en valor actual.
>
> Arrastra con el ratón o con el dedo la flecha del capital o la línea de la fecha focal; con el teclado usa los deslizadores. Año de 365 días.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-1

## La función de acumulación a(t) y la de monto

Cada modelo de interés responde la misma pregunta: si hoy se invierte 1 dólar, ¿cuánto hay dentro de $t$ años? Esa respuesta, como función de $t$, es todo lo que hace falta saber del modelo.

**Definición 1.4** (función de acumulación). Una **función de acumulación** (*accumulation function*) es una función $a:[0,\infty)\to\mathbb R$ con $a(0)=1$ y creciente. $a(t)$ es el valor en el instante $t$ de una unidad invertida en el instante 0. Para un capital inicial $A(0)$ cualquiera, la **función de monto** (*amount function*) es

$$
A(t)=A(0)\,a(t).\tag{1.2}
$$

Las dos condiciones tienen una razón. $a(0)=1$ dice que en el instante cero no se ha ganado nada. Que $a$ sea creciente dice que el dinero invertido no se encoge, algo razonable cuando el interés es positivo. Nada más se exige: la forma de $a$ la elige el modelo, como muestra la figura.

*Diagrama: **Tres funciones de acumulación.** Todas empiezan en $a(0)=1$ y crecen. La recta suma lo mismo cada año. La convexa suma cada vez más, porque el interés gana interés (el modelo compuesto del [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html)). La cóncava suma cada vez menos. El eje derecho traduce $a(t)$ a monto $A(t)$ para un capital de 5 000.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-2))

Con la función de monto se mide lo que pasa en cada período. El **interés del período** $n$, de $t=n-1$ a $t=n$, es lo que sube el monto en ese año, y la **tasa efectiva del período** es ese interés relativo al monto con que empezó.

**Definición 1.5** (interés y tasa efectiva del período n). Para $n=1,2,3,\dots$, el **interés del período** $n$ es $I_n=A(n)-A(n-1)$, y la **tasa efectiva del período** (*effective rate of interest for the period*) es

$$
i_n=\frac{I_n}{A(n-1)}=\frac{a(n)-a(n-1)}{a(n-1)}=\frac{a(n)}{a(n-1)}-1.\tag{1.3}
$$

Observa que $i_n$ no depende del capital: el cociente $a(n)/a(n-1)$ solo mira la función de acumulación.

*Diagrama: **La escalera de montos.** Con $A(0)=5\,000$ y montos $5\,600$; $6\,300$; $7\,200$ y $8\,400$, el interés de cada período es lo que sube un escalón ($600$; $700$; $900$; $1\,200$) y la tasa del período lo divide por el monto con que empezó el escalón: $12$ %; $12{,}5$ %; $14{,}29$ % y $16{,}67$ %. Una función convexa tiene tasas del período que suben.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-3))

## Interés simple: a(t) = 1 + it, una recta

El modelo más sencillo es el que paga el mismo interés cada año por cada dólar invertido.

**Definición 1.6** (interés simple). En el **interés simple** (*simple interest*) con tasa $i>0$, la función de acumulación es

$$
a(t)=1+i\,t,\qquad t\ge0,\tag{1.4}
$$

y la de monto, $A(t)=A(0)(1+it)$: una recta que sale de $(0,1)$ con pendiente $i$.

Un dólar crece $i$ centavos por cada año que pasa, y el interés ganado nunca se vuelve a invertir: solo el capital original produce intereses. De ahí el nombre.

*Diagrama: **El monto del crédito puente es una recta.** $A(t)=5\,000(1+0{,}15\,t)$ sube $750$ dólares por cada año. A los 120 días, con año de 365, vale $5\,246{,}58$ (punto naranja). La pendiente $C\cdot i=750$ es el interés de cada año.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-4))

**Proposición 1.7** (intereses y tasas del interés simple). Con $a(t)=1+it$ y $A(0)=C$: (a) el interés de cualquier tramo de $s$ a $s+t$ es $C\,i\,t$, sin importar $s$; en particular $I_n=C\,i$ para todo $n$; (b) la tasa efectiva del período $n$ es

$$
i_n=\frac{i}{1+i(n-1)},\tag{1.5}
$$

que decrece con $n$ y tiende a 0.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-in-simple).** (a) $A(s+t)-A(s)=C\bigl(1+i(s+t)\bigr)-C(1+is)=C\,i\,t$. Con $s=n-1$ y $t=1$ sale $I_n=Ci$. (b) Por [(1.3)](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#eq:mf01-in), $i_n=\dfrac{Ci}{C(1+i(n-1))}$, y el denominador crece con $n$ porque $i>0$. Cuando $n\to\infty$ el denominador tiende a infinito y $i_n\to0$. $\blacksquare$

∎

Esto es la paradoja del interés simple: el interés en dólares es constante, pero como el capital sobre el que se mide va subiendo (el monto crece), la tasa efectiva baja. Con 5 000 al 15 % el primer año rinde el 15 %, el segundo el $13{,}04$ %, el tercero el $11{,}54$ %, y el octavo el $7{,}32$ %.

*Diagrama: **Mismo interés, tasa que baja.** A la izquierda, el interés de cada año es $750$ dólares. A la derecha, la tasa efectiva del año $n$, $i/(1+i(n-1))$, cae de $15$ % en el primero a $7{,}32$ % en el octavo.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-5))

Una pregunta natural es por qué esta función y no otra. La respuesta es que el interés simple es la única función de acumulación que paga lo mismo por un tramo de cierta duración, sin importar cuándo empiece.

**Proposición 1.8** (caracterización del interés simple). Sea $a$ una función de acumulación (creciente, con $a(0)=1$). Si el interés de un tramo solo depende de su duración, es decir, si existe $g$ con $a(s+t)-a(s)=g(t)$ para todo $s,t\ge0$, entonces $a(t)=1+it$ con $i=a(1)-1$.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-caracterizacion).** Sea $h(t)=a(t)-1$. Con $s=0$, $g(t)=a(t)-a(0)=h(t)$, así que la hipótesis dice $a(s+t)-a(s)=h(t)$. Restando 1 en los dos lados, $h(s+t)=h(s)+h(t)$ para todo $s,t\ge0$: $h$ es **aditiva** (*additive*: la imagen de una suma es la suma de las imágenes).

*Racionales.* Por inducción, $h(nt)=n\,h(t)$ para todo entero $n\ge1$. Con $t=1/m$ resulta $h(1)=m\,h(1/m)$, o sea $h(1/m)=h(1)/m$, y de nuevo $h(p/m)=p\,h(1/m)=(p/m)\,h(1)$. Para todo racional $q\ge0$, $h(q)=q\,h(1)$.

*Reales.* Como $a$ es creciente, $h$ también. Dado $t\ge0$ real y dos racionales $q_1\le t\le q_2$, la monotonía da $q_1h(1)=h(q_1)\le h(t)\le h(q_2)=q_2h(1)$. Haciendo que $q_1$ y $q_2$ se acerquen a $t$, el único valor posible es $h(t)=t\,h(1)$.

Entonces $a(t)=1+h(1)\,t=1+it$, con $i=h(1)=a(1)-1$. $\blacksquare$

∎

*Diagrama: **Cada paso de la demostración.** De la hipótesis (el interés de un tramo no depende de cuándo empieza) se pasa a una función aditiva, de ahí a los racionales, de ahí a los reales con la monotonía y se llega a la recta. Abajo, el recíproco, inmediato.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-6))

El argumento es el mismo que más adelante, con productos en lugar de sumas, caracteriza al interés compuesto como la única función con $a(s+t)=a(s)\,a(t)$; el [cap. 3](https://aaramirez.github.io/mate-matematica-financiera/03-interes-compuesto.html) lo demuestra.

> **Laboratorio interactivo: Mismo préstamo con año de 360 y de 365 días: mira la diferencia de interés según el plazo**
>
> Capital, tasa y plazo en días. Arriba, el interés simple con año de 365 (azul) y de 360 (naranja, discontinuo) en función del plazo: casi se pegan. Abajo, la diferencia agrandada. Con los datos de Emilia (5 000, 15 %, 120 días) la lectura da $246{,}58$ y $250{,}00$. Cambia el plazo y comprueba que el cociente entre los dos intereses nunca cambia.
>
> Las dos rectas casi se tocan; la gráfica de abajo agranda la diferencia. Plazo de ejemplo: del 1-3-2027 al 29-6-2027 son 120 días.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-2

## Interés simple exacto y ordinario: el año de 365 y de 360 días

La fórmula $I=Cit$ pide $t$ en años, pero casi todos los plazos se pactan en días entre dos fechas. Para convertirlos hay que decidir dos cosas: cuántos días hay entre las fechas y de cuántos días es el año.

**Definición 1.9** (interés exacto y ordinario). Sea $n$ el número de días de la operación. El **interés exacto** (*exact simple interest*) usa los días reales y el año de 365 días: $I_{\text{ex}}=C\,i\,n/365$. El **interés ordinario** (*ordinary simple interest*, también «regla del banquero», *banker's rule*) usa los días reales y el año comercial de 360 días: $I_{\text{ord}}=C\,i\,n/360$.

Hay una tercera convención muy usada, la **30/360** (*30/360 day count*): cada mes vale 30 días, así que del 1-3 al 29-6 hay $3\cdot30+28=118$ días sobre 360. Para el crédito de Emilia da $245{,}83$.

*Diagrama: **Contar los días y elegir el año.** Arriba, del 1 de marzo al 29 de junio de 2027 hay $30+30+31+29=120$ días reales. Abajo, el interés del crédito de Emilia con tres convenciones: real/365 ($246{,}58$), 30/360 ($245{,}83$) y real/360 ($250{,}00$).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-7))

La relación entre las dos primeras no depende de los datos.

**Proposición 1.10** (ordinario y exacto). Para los mismos $C$, $i$ y $n$, $\;I_{\text{ord}}=\dfrac{365}{360}I_{\text{ex}}=\dfrac{73}{72}I_{\text{ex}}$. La diferencia es $I_{\text{ord}}-I_{\text{ex}}=C\,i\,n\left(\dfrac1{360}-\dfrac1{365}\right)=\dfrac{C\,i\,n}{26\,280}$.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-exacto-ordinario).** El cociente es $\dfrac{Cin/360}{Cin/365}=\dfrac{365}{360}=\dfrac{73}{72}$, porque $365=5\cdot73$ y $360=5\cdot72$. Y $\dfrac1{360}-\dfrac1{365}=\dfrac{365-360}{360\cdot365}=\dfrac{5}{131\,400}=\dfrac1{26\,280}$. $\blacksquare$

∎

El interés ordinario siempre supera al exacto en $1/72$, el $1{,}39$ %. Para el crédito de Emilia: $246{,}58\cdot\frac{73}{72}=250{,}00$ y la diferencia es $5\,000\cdot0{,}15\cdot120/26\,280=3{,}42$. Esa regla de tres es la razón por la que, entre dos bancos con la misma tasa nominal, cobra más quien usa el año de 360.

*Diagrama: **Cuánto más cobra el año de 360.** A la izquierda, el cociente fijo $73/72=1{,}0139$. A la derecha, la diferencia en dólares sobre 5 000 al 15 %, que crece con el plazo ($0{,}86$ a 30 días, $3{,}42$ a 120, $10{,}27$ a 360): la proporción no cambia, la cantidad sí.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-8))

> **En la práctica.** **Quién usa cada convención.** Un **sistema de tesorería** (*treasury system*) o un **core bancario** (*core banking*, el sistema central que lleva las cuentas) calcula cada noche el **interés devengado** (*accrued interest*, el ganado día a día aunque aún no se pague) de cada cuenta como saldo por tasa por días sobre la base que dice el contrato. Las bases más comunes se llaman *actual/365*, *actual/360* y *30/360*, y la biblioteca QuantLib las ofrece como contadores de días (`ql.Actual365Fixed`, `ql.Actual360`, `ql.Thirty360`). Las hojas de cálculo traen `DIAS` (*DAYS*), `DIAS360` (*DAYS360*) y `FRAC.AÑO` (*YEARFRAC*, con un argumento de base que elige la convención). La normativa de protección al consumidor financiero de cada país suele exigir informar el costo del crédito con una base definida, y por eso un simulador de la banca en línea suele mostrar «base 360» o «base 365» entre sus supuestos.

### Práctica (en la terminal): Cuenta los días con `datetime` y compara el interés exacto y el ordinario

Vas a crear la carpeta de trabajo de todo el curso, `matematica-financiera`, con su entorno virtual de Python, y a programar el crédito puente de Emilia. Necesitas Python 3.10 o más reciente. Los demás capítulos reutilizan esta carpeta.

1. Crea la carpeta, el entorno virtual y las bibliotecas del curso (NumPy, `numpy-financial`, SciPy, SymPy, Matplotlib y pandas):

```
# Windows
mkdir $HOME\matematica-financiera
cd $HOME\matematica-financiera
python -m venv .venv
.venv\Scripts\activate
pip install numpy numpy-financial scipy sympy matplotlib pandas

# macOS y Linux
mkdir ~/matematica-financiera
cd ~/matematica-financiera
python3 -m venv .venv
source .venv/bin/activate
pip install numpy numpy-financial scipy sympy matplotlib pandas
```

Si PowerShell bloquea `.venv\Scripts\activate` por la política de ejecución de scripts, corre antes `Set-ExecutionPolicy -Scope Process RemoteSigned`, que solo vale para esa ventana.

2. Guarda este programa como `interes_simple.py` dentro de `matematica-financiera`:

```
"""Interés simple exacto y ordinario del crédito puente de Emilia (US$ 5 000 al 15 % simple).

Uso: python interes_simple.py
"""
from datetime import date

import matplotlib.pyplot as plt

capital, tasa = 5000.0, 0.15
inicio, fin = date(2027, 3, 1), date(2027, 6, 29)
dias = (fin - inicio).days  # días reales entre las dos fechas

exacto = capital * tasa * dias / 365      # año de 365 días
ordinario = capital * tasa * dias / 360   # año de 360 días, con los días reales
print(f"Días entre {inicio} y {fin}: {dias}")
print(f"Interés exacto (365):    {exacto:9.2f}   monto {capital + exacto:9.2f}")
print(f"Interés ordinario (360): {ordinario:9.2f}   monto {capital + ordinario:9.2f}")
print(f"Diferencia: {ordinario - exacto:.2f}   cociente: {ordinario / exacto:.4f}   (365/360 = {365 / 360:.4f})")

# La misma comparación para otros plazos
plazos = list(range(30, 361, 30))
dif = [capital * tasa * n * (1 / 360 - 1 / 365) for n in plazos]
for n, d in zip(plazos, dif):
    print(f"{n:4d} días: el año de 360 cobra {d:5.2f} más")

fig, (a, b) = plt.subplots(1, 2, figsize=(9, 3.6))
a.bar(["exacto\n(365)", "ordinario\n(360)"], [exacto, ordinario], color=["#2a4fd6", "#d4492f"])
a.set_ylim(240, 252)
a.set_title(f"Interés a {dias} días (US$)")
b.bar([str(n) for n in plazos], dif, color="#d4492f")
b.set_title("Cuánto más cobra el año de 360 (US$)")
b.set_xlabel("plazo en días")
plt.tight_layout()
plt.savefig("interes_simple.png", dpi=120)
plt.show()
```

3. Ejecútalo:

```
python interes_simple.py
```

4. Mira la terminal y la figura `interes_simple.png`.

**Qué observar:** `datetime` resta las dos fechas y da 120 días. El interés exacto es $246{,}58$ y el ordinario $250{,}00$: el ordinario es mayor, y el cociente $1{,}0139$ es exactamente $365/360$. En la lista de plazos, la diferencia crece con el plazo ($0{,}86$ a 30 días, $10{,}27$ a 360) pero siempre es el $1{,}39$ % del interés exacto.

## Valor actual a interés simple

Hasta ahora se pregunta cuánto vale hoy un capital en el futuro. La pregunta contraria es igual de frecuente: cuánto vale hoy un monto que se recibirá dentro de $t$ años.

**Definición 1.11** (valor actual a interés simple). El **valor actual** (*present value*) a interés simple de un monto $M$ que se paga dentro de $t$ años, con tasa $i$, es el capital $C$ que invertido hoy lo produce:

$$
C=\frac{M}{1+i\,t}.\tag{1.6}
$$

Es la función inversa de la acumulación: $1/a(t)$ es el valor actual de una unidad.

Se llega despejando $C$ de $M=C(1+it)$. Para Emilia, $M=5\,246{,}58$ dentro de 120 días al 15 % (año de 365) tiene valor actual

$$
\frac{5\,246{,}58}{1+0{,}15\cdot120/365}=\frac{5\,246{,}58}{1{,}049315}=5\,000{,}00.
$$

El valor actual de un dólar, $1/(1+it)$, es una hipérbola: baja deprisa al principio y cada vez más despacio, y no llega nunca a cero. El [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html) la contrasta con otra manera de «descontar» que sí puede llegar a cero.

*Diagrama: **El valor actual y el camino que se toma.** A la izquierda, el valor actual de 1 000 dólares al 15 %: $869{,}57$ a un año, $769{,}23$ a dos, $689{,}66$ a tres. A la derecha, una advertencia: llevar 1 000 un año adelante (1 150) y luego otro año más (1 322,50) no da lo mismo que llevarlos de golpe dos años (1 300).* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-9))

Ese contraste de la derecha es una consecuencia del interés simple que hay que entender bien, porque explica la última sección.

**Proposición 1.12** (el interés simple no se compone). Para $i>0$, trasladar un capital dos veces, de 0 a $s$ y de $s$ a $s+t$, da más que trasladarlo de una vez: $(1+is)(1+it)>1+i(s+t)$.

**Demostración · [Proposición 1.12](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-no-transitiva).** Se desarrolla: $(1+is)(1+it)=1+i(s+t)+i^2st$, y $i^2st>0$ si $i,s,t>0$. $\blacksquare$

∎

Dicho de otra forma, «ser equivalentes» a interés simple (valer lo mismo) no es transitivo: 1 000 hoy son equivalentes a 1 150 en un año, y 1 150 en un año a 1 322,50 en dos, pero 1 000 hoy no son equivalentes a 1 322,50 en dos años. Para medir el traslado de un pago hay que decir siempre a qué fecha se lleva.

## La ecuación de valor y la fecha focal

Un deudor suele querer reemplazar varias deudas por un solo pago en otra fecha. Eso es posible si el pago nuevo **vale lo mismo** que las deudas, y para comparar hay que llevarlo todo a una fecha común.

**Definición 1.13** (ecuación de valor y fecha focal). Una **ecuación de valor** (*equation of value*) iguala el valor de un conjunto de pagos al de otro, comparados en una misma fecha, la **fecha focal** (*focal date*, también «fecha de comparación»). Para llevar un pago $P$ desde su fecha $t$ hasta la focal $F$, a distancia $d=|F-t|$ en años, a interés simple: si $F\ge t$, su valor es $P(1+i\,d)$; si $F<t$, es $P/(1+i\,d)$.

El procedimiento tiene cinco pasos: dibuja la línea de tiempo con cada pago; elige la fecha focal; traslada cada pago a esa fecha con su distancia; iguala el valor de lo que se paga con el de lo que se recibe; despeja la incógnita.

**Ejemplo 1.14** (las deudas de Emilia). Emilia debe 2 000 dólares dentro de 3 meses y 3 000 dentro de 9 meses. Quiere sustituirlas por un solo pago $x$ dentro de 6 meses, con interés simple del 15 % anual (un mes es $1/12$ de año).

*Fecha focal en 0.* Las deudas valen $\dfrac{2\,000}{1+0{,}15\cdot\frac3{12}}+\dfrac{3\,000}{1+0{,}15\cdot\frac9{12}}=1\,927{,}71+2\,696{,}63=4\,624{,}34$, y el pago, $\dfrac{x}{1+0{,}15\cdot\frac6{12}}=\dfrac{x}{1{,}075}$. Entonces $x=4\,624{,}34\cdot1{,}075=4\,971{,}17$.

*Fecha focal en 6.* El primer pago está 3 meses antes: vale $2\,000(1+0{,}15\cdot\frac3{12})=2\,075$; el segundo está 3 meses después: $\dfrac{3\,000}{1+0{,}15\cdot\frac3{12}}=2\,891{,}57$. Como el pago único está en la focal, vale $x$: $x=2\,075+2\,891{,}57=4\,966{,}57$.

*Fecha focal en 12.* Los tres pagos están antes: $2\,000(1+0{,}15\cdot\frac9{12})+3\,000(1+0{,}15\cdot\frac3{12})=2\,225+3\,112{,}50=5\,337{,}50$ y $x(1+0{,}15\cdot\frac6{12})=1{,}075\,x$, así que $x=4\,965{,}12$.

Tres fechas focales, tres respuestas: $4\,971{,}17$; $4\,966{,}57$ y $4\,965{,}12$. Ninguna es «la equivocada».

*Diagrama: **Las deudas de Emilia con tres fechas focales.** Todo lo que Emilia paga va hacia abajo: dos deudas (flechas azules) y el pago único $x$ (flecha verde) en el mes 6. La línea naranja es la fecha focal: en 0, en 6 o en 12. La respuesta cambia en el segundo decimal… y en el primero si el plazo o la tasa son mayores.* ([ver el diagrama](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-diagrama-10))

La diferencia es pequeña aquí, pero no es un error de redondeo: es un fenómeno propio del interés simple. Antes de explicarlo con un teorema, conviene apostar.

> **Laboratorio interactivo: Calculadora de la ecuación de valor: plantea deudas y pagos, elige la fecha focal y mira cada término trasladado y la incógnita despejada**
>
> Escribe hasta tres deudas (monto y mes), el mes del pago único y la tasa, y mueve la fecha focal con el deslizador o con los botones. La tabla da la distancia, el factor y el valor trasladado de cada deuda y despeja $x$. Con los datos de Emilia y la focal en 0 sale $4\,971{,}17$; con la focal en 6, $4\,966{,}57$; en 12, $4\,965{,}12$. La última línea compara las tres.
>
> Arrastra con el ratón o con el dedo la línea de la fecha focal; con el teclado usa el deslizador. Todo lo que Emilia paga va hacia abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-3

> **Laboratorio interactivo: Juego de predicción: a interés simple, ¿cambia el pago si mueves la fecha focal? Apuesta y compruébalo con la misma operación**
>
> Elige una operación y apuesta si el pago único cambia al mover la fecha focal; la página calcula $x$ en cada fecha focal y dibuja $x$ en función de la fecha. Hay un caso en que no cambia, aunque la tasa no sea cero, siempre que la fecha focal sea posterior a todos los pagos: no es casualidad, es el siguiente teorema.
>
> Se usa en la página: https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#01-lab-4

Para enunciarlo, sea una ecuación de valor con deudas $C_1,\dots,C_n$ en los tiempos $t_1,\dots,t_n$ (en años) y un pago único $x$ en el tiempo $t$, a interés simple. Se llama $x_F$ a la solución con fecha focal $F$.

**Teorema 1.15** (la fecha focal importa). Sea $F$ una fecha posterior a todos los pagos, $F\ge t_k$ para todo $k$ y $F\ge t$. Entonces

$$
x_F=\frac{\sum_kC_k\bigl(1+i(F-t_k)\bigr)}{1+i(F-t)}.\tag{1.7}
$$

Y dos fechas focales distintas $F\ne F'$ (ambas posteriores a todos los pagos) dan la misma solución si y solo si $x=\sum_kC_k$ y $t=\bar t$, donde $\bar t=\dfrac{\sum_kC_kt_k}{\sum_kC_k}$ es el promedio de las fechas ponderado por los montos.

**Demostración · [Teorema 1.15](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-focal).** La fórmula [(1.7)](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#eq:mf01-xF) sale de aplicar el traslado hacia adelante a cada deuda y al pago único. Escribe $S=\sum C_k$ y $T=\sum C_kt_k$. El numerador vale $S(1+iF)-iT$, y el denominador, $1+iF-it$. La ecuación para una fecha $F$ es

$$
S(1+iF)-iT=x\,(1+iF-it),
$$

que es de primer grado en $F$ en los dos lados. Si $x$ la resuelve para $F$ y para $F'$, se restan las dos ecuaciones: $iS(F-F')=i\,x\,(F-F')$, y como $i>0$ y $F\ne F'$, $x=S$. Con $x=S$, la ecuación queda $-iT=-iSt$, es decir, $t=T/S=\bar t$. Recíprocamente, con $x=S$ y $t=\bar t$ la ecuación se cumple para todo $F$. $\blacksquare$

∎

En el caso de Emilia, $S=5\,000$, $T=2\,000\cdot\frac3{12}+3\,000\cdot\frac9{12}=2\,750$ y $\bar t=0{,}55$ años, es decir, $6{,}6$ meses. Como el pago único está en 6 meses y no en 6,6, la respuesta depende de la fecha focal. Si lo pone en el mes 6,6, paga exactamente $5\,000$ con cualquier fecha focal posterior a todos los pagos. Es el caso de «No cambia» del laboratorio.

**Observación 1.16**. El teorema no dice que el interés simple esté «mal»; dice que una ecuación de valor a interés simple no tiene una respuesta única: depende de una convención. Por eso el contrato debe decir la fecha focal (en la práctica, la fecha del nuevo pago o la de hoy). A interés compuesto esto no ocurre: el [cap. 5](https://aaramirez.github.io/mate-matematica-financiera/05-descuento-compuesto.html) demuestra que la respuesta es la misma en cualquier fecha focal, y esa propiedad es lo que hace de la exponencial la función de acumulación natural.

El promedio $\bar t$ reaparece en el [cap. 2](https://aaramirez.github.io/mate-matematica-financiera/02-descuento-simple.html) con el nombre de **vencimiento medio** (*equated time*), y es el mismo promedio ponderado que la esperanza de una variable aleatoria ([Probabilidad, cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)): el centro de masa de los pagos.

> **En la práctica.** **Dónde se plantea una ecuación de valor.** Cada vez que un banco refinancia, reestructura una deuda o acepta un pago anticipado, el sistema reemplaza un flujo por otro que vale lo mismo en una fecha de comparación. En las hojas de cálculo, las funciones `VA` (*PV*) y `VF` (*FV*) llevan un pago al presente o al futuro, aunque con interés compuesto. A interés simple, el cálculo se programa con la fórmula del capítulo, como en `interes_simple.py`. La librería `numpy-financial` supone siempre interés compuesto, así que las de interés simple se escriben a mano.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula el interés exacto y el ordinario de un préstamo de 8 000 dólares al 12 % simple durante 200 días.

**Pista.** Usa $I=Cin/365$ y $I=Cin/360$ con $n=200$.

**Solución.** Exacto: $8\,000\cdot0{,}12\cdot200/365=526{,}03$. Ordinario: $8\,000\cdot0{,}12\cdot200/360=533{,}33$. El cociente es $533{,}33/526{,}03=1{,}0139=73/72$.

**Ejercicio 1.2** ★☆☆. ¿Cuánto vale hoy un pago de 10 000 dólares dentro de 150 días, al 9 % simple, con el año de 365 días y con el de 360?

**Pista.** $C=M/(1+it)$ con $t=150/365$ y con $t=150/360$.

**Solución.** Con 365: $10\,000/(1+0{,}09\cdot150/365)=9\,643{,}33$. Con 360: $10\,000/(1+0{,}09\cdot150/360)=9\,638{,}55$. El año de 360 da un valor actual menor, porque cuenta más años.

**Ejercicio 1.3** ★☆☆. Una inversión sigue $A(t)=2\,000(1+0{,}1\,t)$. Calcula el interés del tercer año y la tasa efectiva del tercer período.

**Pista.** $I_3=A(3)-A(2)$ y $i_3=I_3/A(2)$; compara con la fórmula [(1.5)](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#eq:mf01-in-simple).

**Solución.** $A(2)=2\,400$ y $A(3)=2\,600$, así que $I_3=200$ e $i_3=200/2\,400=8{,}33$ %. La fórmula: $0{,}1/(1+0{,}1\cdot2)=0{,}0833$.

**Ejercicio 1.4** ★★☆. Emilia debe 1 000 dólares dentro de 2 meses y 4 000 dentro de 10 meses y quiere pagarlo todo con un solo pago $x$ dentro de 6 meses, al 15 % simple. Calcula $x$ con fecha focal en 0, en 6 y en 12.

**Pista.** Traslada cada deuda con $1\pm i\,d$, con $d$ en años; la distancia al mes 6 es $4/12$ para las dos.

**Solución.** Focal 0: $\dfrac{1\,000}{1+0{,}15\frac2{12}}+\dfrac{4\,000}{1+0{,}15\frac{10}{12}}=975{,}61+3\,555{,}56=4\,531{,}17$ y $x=4\,531{,}17\cdot1{,}075=4\,871{,}00$. Focal 6: $1\,000(1+0{,}05)+\dfrac{4\,000}{1{,}05}=1\,050+3\,809{,}52=4\,859{,}52$. Focal 12: $1\,000(1+0{,}15\cdot\frac{10}{12})+4\,000(1+0{,}15\cdot\frac2{12})=1\,125+4\,100=5\,225$ y $x=5\,225/1{,}075=4\,860{,}47$.

**Ejercicio 1.5** ★★☆. Demuestra que si $h$ es aditiva ($h(s+t)=h(s)+h(t)$), entonces $h(n/m)=\frac nm\,h(1)$ para enteros $n\ge0$, $m\ge1$.

**Pista.** Primero $h(nt)=n\,h(t)$ por inducción; luego usa $t=1/m$.

**Solución.** Por inducción, $h(nt)=h((n-1)t+t)=(n-1)h(t)+h(t)=n\,h(t)$. Con $n=m$ y $t=1/m$: $h(1)=m\,h(1/m)$. Entonces $h(n/m)=n\,h(1/m)=\frac nm\,h(1)$.

**Ejercicio 1.6** ★★☆. ¿Desde qué plazo en días la diferencia entre el interés ordinario y el exacto de 5 000 dólares al 15 % supera 10 dólares?

**Pista.** Con la [Proposición 1.10](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-exacto-ordinario), la diferencia es $Cin/26\,280$.

**Solución.** $5\,000\cdot0{,}15\cdot n/26\,280>10$ da $n>350{,}4$: desde 351 días. Con un año completo de 360 días la diferencia es $10{,}27$.

**Ejercicio 1.7** ★★☆. En las deudas de Emilia (2 000 en el mes 3 y 3 000 en el mes 9, al 15 %), ¿en qué mes debe estar el pago único para que, con cualquier fecha focal posterior a todos los pagos, valga siempre lo mismo? ¿Cuánto vale entonces?

**Pista.** Aplica el [Teorema 1.15](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-focal).

**Solución.** En $\bar t=(2\,000\cdot3+3\,000\cdot9)/5\,000=6{,}6$ meses, y vale $x=2\,000+3\,000=5\,000$. Con focal en 9: $(2\,000\cdot1{,}075+3\,000)/(1+0{,}15\cdot2{,}4/12)=5\,150/1{,}03=5\,000$.

**Ejercicio 1.8** ★★★. Demuestra que la tasa efectiva del período $n$ del interés simple se reduce a la mitad de $i$ exactamente cuando $n=1+1/i$. ¿Qué año es, con $i=15$ %?

**Pista.** Resuelve $i/(1+i(n-1))=i/2$.

**Solución.** $1+i(n-1)=2$ da $n=1+1/i$. Con $i=0{,}15$, $n=7{,}67$: la tasa del año 7 es $7{,}89$ % (todavía mayor que $7{,}5$ %) y la del año 8 es $7{,}32$ %, que ya está por debajo.

**Ejercicio 1.9** ★★★. Demuestra el recíproco de la [Proposición 1.8](https://aaramirez.github.io/mate-matematica-financiera/01-interes-simple.html#mf01-caracterizacion): si $a(t)=1+it$, el interés de un tramo de duración $t$ es $it$ sin importar cuándo empieza, y explica por qué ese interés es $Cit$ aunque el monto ya haya crecido por encima de $C$.

**Pista.** Es una resta: $a(s+t)-a(s)$.

**Solución.** $a(s+t)-a(s)=1+i(s+t)-1-is=it$. El interés de un tramo de duración $t$ sobre un capital $C$ es $Cit$, aunque en ese momento el monto ya sea mayor que $C$: el interés simple no capitaliza lo ganado.

## Con la IA

### Prompt para la IA: Mi fecha focal

```
Te voy a dar una ecuación de valor a interés simple con dos o tres deudas y un pago único. Resuélvela con tres fechas focales distintas y muéstrame cada traslado. Luego dime, sin darme el resultado, cuál debería ser la fecha del pago único para que la respuesta no cambie de una fecha focal a otra, y explícame por qué.
```

### Prompt para la IA: Revisa mis días

```
Te voy a escribir dos fechas y una tasa. Calcula el interés exacto, el ordinario y el de 30/360, y dime qué base usaría una hoja de cálculo con `DIAS`, `DIAS360` y `FRAC.AÑO`. Señala si olvidé que el día inicial o el final no se cuenta.
```

## La idea clave

Una operación financiera mueve dinero entre fechas, y para compararlo hay que llevarlo a una misma fecha con una función de acumulación $a(t)$, con $a(0)=1$ y creciente. El interés simple es la recta $a(t)=1+it$, la única función que da el mismo interés a todo tramo de igual duración. Su interés en dólares es constante pero su tasa efectiva por período baja. El año de 360 días cobra siempre $73/72$ del interés del año de 365. El valor actual divide por $1+it$, y llevar un capital dos veces en pasos separados no es llevarlo una vez. En la ecuación de valor, la fecha focal cambia la respuesta, y el teorema dice cuándo no: con el pago único en el vencimiento medio y la fecha focal posterior a todos los pagos. **Comparar dinero en fechas distintas exige llevarlo a una misma fecha con una función de acumulación.**

## Pruébate

### Pruébate

- **¿Qué dos condiciones define una función de acumulación?**
  Respuesta: $a(0)=1$ y que sea creciente; $A(t)=A(0)a(t)$ da el monto para cualquier capital.
- **¿Por qué baja la tasa efectiva del período a interés simple si el interés en dólares es constante?**
  Respuesta: Porque se mide sobre un monto que crece: $i_n=i/(1+i(n-1))$.
- **Del 1-3-2027 al 29-6-2027, ¿cuántos días hay, y cuánto interés da el crédito de 5 000 al 15 % con año de 365 y con año de 360?**
  Respuesta: 120 días; $246{,}58$ y $250{,}00$.
- **¿Cuál es el cociente entre el interés ordinario y el exacto?**
  Respuesta: $365/360=73/72=1{,}0139$, para cualquier capital, tasa y plazo.
- **¿Qué caracteriza al interés simple entre las funciones de acumulación?**
  Respuesta: Que el interés de un tramo solo depende de su duración y no de cuándo empieza.
- **¿Por qué a interés simple la respuesta de una ecuación de valor depende de la fecha focal?**
  Respuesta: Porque trasladar dos veces no es trasladar una vez, $(1+is)(1+it)>1+i(s+t)$; solo coincide si el pago único está en el vencimiento medio y la fecha focal es posterior a todos los pagos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la convención actual/actual de la ISDA (*International Swaps and Derivatives Association*, asociación internacional de derivados) y por qué la usan los bonos del tesoro?
   Pista: busca «ISDA actual/actual day count convention».
2. ¿En qué se diferencian 30/360 de los Estados Unidos y 30E/360 europea en los meses de 31 días?
   Pista: busca «30/360 United States vs 30E/360 day count».
3. ¿Qué es la «regla del 78» con la que algunos prestamistas repartían el interés de un préstamo y por qué se prohibió en muchos países?
   Pista: busca «Rule of 78 loan interest allocation».
4. ¿Qué es la tasa efectiva anual que los reguladores obligan a publicar en un crédito y en qué se diferencia de la tasa nominal?
   Pista: busca «annual percentage rate vs effective annual rate disclosure».
5. ¿Cómo calcula una tarjeta de crédito el interés diario sobre el saldo promedio?
   Pista: busca «average daily balance credit card interest».

## Para saber más

### Para saber más

- [Day count convention](https://en.wikipedia.org/wiki/Day_count_convention) · las convenciones actual/365, actual/360 y 30/360 y dónde se usa cada una, en inglés
- [Time value of money](https://en.wikipedia.org/wiki/Time_value_of_money) · la idea de llevar dinero entre fechas y el valor actual, en inglés
- [YEARFRAC, función de Excel](https://support.microsoft.com/en-us/office/yearfrac-function-3844141e-c76d-4143-82b6-208454ddc6a8) · la fracción de año entre dos fechas con distintas bases, en inglés
- [datetime, documentación de Python](https://docs.python.org/3/library/datetime.html) · fechas y diferencias de días, en inglés
- [numpy-financial](https://numpy.org/numpy-financial/latest/) · las funciones financieras de NumPy, con interés compuesto, en inglés
